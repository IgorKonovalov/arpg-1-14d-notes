---
title: "Offline LAN TCP/IP wire framing, static Huffman compression and port-4000 join handshake"
sidebar:
  order: 3
---

## Purpose

Over an offline local TCP/IP connection on port `4000`, `Game.exe` wraps every server-to-client (S2C) batch from
[net/messages](../messages/) in a 1- or 2-byte outer length header and a fixed 256-symbol canonical Huffman stream
(after an initial uncompressed 2-byte `S2C 0xAF 0x01` handshake), while client-to-server (C2S) bytes travel raw with no
compression and no outer length framing. Before in-game opcode dispatch (`C2S 0x00..0x66`, `S2C 0x00..0xAE`) starts,
host and joiner complete a pre-game handshake over TCP port `4000` (`C2S 0x67..0x70`, `S2C 0xAF..0xB4`) that checks
reachability, negotiates compression, creates or joins the game, uploads the joining character's [`.d2s`](../../spec-save/d2s/)
save in `<= 255`-byte chunks, transitions `client->state` through `0 → 1 → 2 → 3 → 4`, streams updated `.d2s` bytes back
during play and on exit, and closes the socket cleanly on `C2S 0x69`.

This specification covers strictly offline LAN TCP/IP port-4000 framing, static Huffman compression, and the pre-game
`.d2s` join/save-back handshake. No RNG draw occurs
anywhere in this subsystem.

## Overview

```mermaid
flowchart LR
  subgraph Server
    fl["ClientFlushPackets / direct senders"] --> ns["NetSendToClient (cap 516 B)"]
    ns -->|"NetIsLoopback (mode 1 or 2)"| lb["CltLoopbackFrame (raw)"]
    ns -->|"TCP raw: (flags==0 && b0==0xAF) || flags==2"| fsend["FogServerSend (TCP:4000)"]
    ns -->|"TCP compressed"| hc["HuffmanCompress + 1B/2B 0xF0 hdr"] --> fsend
  end
  fsend -->|"TCP port 4000 S2C"| rx["CltRecvThread"]
  rx -->|"comp == 0 (before 0xAF 0x01)"| csf["CltStreamFrame"]
  rx -->|"comp == 1 (after 0xAF 0x01)"| hd["1B/2B hdr + HuffmanDecompress"] --> csf
  csend["ClientSendMsg"] -->|"NetIsLoopback"| lq["Loopback push -> SrvPacketFrame"]
  csend -->|"TCP C2S (uncompressed raw)"| ts["CltTcpSend"] -->|"TCP port 4000 C2S"| fr["FogServerRecvFrame -> SrvPacketFrame"]
```

## Entry points

| When | Function | Tag |
|---|---|---|
| Startup Huffman init | `HuffmanInit` → `HuffmanBuildTables` | [C] I/O map, [I] live call site |
| Pre-compression byte telemetry | `HuffmanRecordStats` | [C] |
| S2C Huffman compress / decompress | `HuffmanCompress`, `HuffmanDecompress` | [C] |
| Server S2C transport send & framing | `NetSendToClient` → `FogServerSend` | [C] |
| Client TCP receive loop & S2C stream framer | `CltRecvThread` → `CltStreamFrame` | [C] |
| Client raw C2S send | `ClientSendMsg` → `CltTcpSend` | [C] |
| Server raw C2S recv & frame | `FogSelectServerThread` → `FogServerRecvFrame` → `SrvPacketFrame` | [C] |
| Transport init (host listener & client connect) | `CltInitNetTransport`, `NetServerInit`, `FogServerCreate`, `FogSelectServerStart`, `NetClientInit`, `CltConnectThread` | [C] |
| TCP accept (`AF 01`) & disconnect (`Q0 0x70`) | `SrvOnClientConnect`, `SrvOnClientDisconnect` | [C] |
| Server queue-0 dispatch (`C2S 0x67..0x70`) | `SrvClientMsgDispatch` | [C] |
| Client system S2C dispatch (`S2C 0xAF..0xB4`) | `CltSysPacketDispatch` | [C] |
| Client `.d2s` upload (`0x6C`) & server save-back (`0xB3`) | `CltSendSaveUpload6C`, `SrvHandleSaveUpload6C`, `SendSaveStreamB3`, `CltRecvSaveChunkB3` | [C] |
| Client state transition & clean exit (`0x69`) | `ClientSetState`, `SrvLeaveGame69` | [C] |

## Inputs

### Tables

| Anchor | Used for |
|---|---|
| `g_NetHuffBitLens` | 256 `u8` bit lengths (`1..11`, Kraft sum `2048/2048 = 1.0`, no EOS symbol `256`) |
| `g_NetHuffBitMasks` | 16 `u32` bitmasks `(1u << k) - 1` for `k = 0..15` |
| `g_SrvPacketSizes` | Pre-game C2S sizes `0x67..0x70`: `[46, 37, 1, 1, 1, -1, 13, 1, 0, 1]` |
| `g_CltPacketSizes` | System S2C sizes `0xAF..0xB4`: `[-1, 1, 0, 53, -1, 5]` |

### Runtime state

| State | Type | Source |
|---|---|---|
| `g_NetHuffCodes` | `u8[256]` | Runtime canonical codewords (`0x00..0x8B`), built by `HuffmanBuildTables` |
| `g_NetHuffDecPtrs` | `u8*[256]` | 8-bit prefix pointers into `g_NetHuffDecPool` |
| `g_NetHuffDecPool` | `u8[768]` | 2-level decode node pool (`342` B populated for stock table) |
| `g_NetMode` | `u32` | `0` = TCP/IP, `1` = single-player loopback, `2` = 500 ms simulated-lag loopback |
| `g_GameType` | `u32` | `0` = SP, `6`/`7` = Open host/join, `8` = LAN TCP/IP host, `9` = LAN TCP/IP joiner |
| `g_CltStreamBuf` | `StreamBuf*` | `0x7BC` B client S2C buffer (`u8 data[0x7B8]` + `u32 used` at `+0x7B8`) |
| `g_CltSocket` | `SOCKET` | Client TCP socket connected to host port `4000` |
| `g_CltConnected` | `u32` | `1` while client TCP socket is connected, `0` after close/error |
| `client->state` (`client+0x04`) | `u32` | Server client handshake phase `0 → 1 → 2 → 3 → 4` |
| `game->game_type` (`game+0x6A`) | `u8` | `3` = SP, `1` = Open host, `2` = LAN TCP/IP host |

### Constants

| Name | Value | Anchor | Tag |
|---|---|---|---|
| TCP listener port | `4000` (`0x0FA0`) | `NetServerInit`, `FogSelectServerStart` | [C] |
| S2C 1-byte / 2-byte header switch threshold | `0xF0` (`240`) | `NetSendToClient`, `CltRecvThread` | [C] |
| Max S2C input payload to `NetSendToClient` | `0x204` (`516` B) | `NetSendToClient` | [C] |
| S2C stack compression buffer capacity | `0x408` (`1 032` B) | `NetSendToClient` | [C] |
| Max `.d2s` upload size (`C2S 0x6C`) | `< 0x2000` (`8 192` B) | `SrvClientMsgDispatch` | [I] |
| `.d2s` chunk payload cap (`C2S 0x6C`, `S2C 0xB3`) | `255` (`0xFF`) B | `CltSendSaveUpload6C`, `SendSaveStreamB3` | [C] |
| `C2S 0x68` 1.14d `game_version` | `0x0E` (`14`) | `SrvJoinPreCheck` | [C] |
| `C2S 0x68` `mode_const1` (Expansion / Classic) | `50 CC 5D ED` / `D6 ED 85 21` (LE `u32`) | — | [C]/[I] |
| `C2S 0x68` `mode_const2` | `B6 19 A5 91` (LE `u32`) | `CltSendJoinGame68` | [C] |
| Max players per LAN game / `listen` backlog | `8` clients / `listen(25)` | `CltInitNetTransport`, `SrvJoinPreCheck`, `FogSelectServerStart` | [I] |

## Algorithm

### A. Static Huffman table construction (`HuffmanInit` and `HuffmanBuildTables`)

At startup, `HuffmanInit` zeroes the telemetry counters and invokes `HuffmanBuildTables` on the 256-byte bit-length table `g_NetHuffBitLens`. There is **no** 257th EOS symbol.

```
HuffmanBuildTables(bit_lens: u8[256]) → bool:                                    [C] I/O map
  1. for s: u32 in 0 ..< 256:                                                    [C]
       if bit_lens[s] = 0 or bit_lens[s] >= 16:
         return false
  2. Stable-sort symbols 0..255 by descending bit_lens[s] (15 down to 1),        [C]
     breaking ties by ascending symbol value (0x00..0xFF), into:
       sorted_sym[0..255]: u8, sorted_len[0..255]: u8
     Copy bit_lens[0..255] into g_NetHuffBitLens[0..255].
  3. g_NetHuffCodes[sorted_sym[0]] ← 0                                           [C]
     for i: u32 in 0 ..< 255:
       shift: u8 ← sorted_len[i] - sorted_len[i + 1]   ; in 0..10
       g_NetHuffCodes[sorted_sym[i + 1]] ←
         (u8)((g_NetHuffCodes[sorted_sym[i]] + 1) >> shift)
  4. pool_pos: u32 ← 0                                                           [C]
     for idx: i32 from 255 down to 0:
       sym: u8 ← sorted_sym[idx]
       len: u8 ← sorted_len[idx]
       code: u8 ← g_NetHuffCodes[sym]
       if len <= 8:
         node_ptr ← &g_NetHuffDecPool[pool_pos]
         g_NetHuffDecPool[pool_pos] ← 0          ; extra = 0
         g_NetHuffDecPool[pool_pos + 1] ← sym
         pool_pos ← pool_pos + 2
         span: u32 ← 1 << (8 - len)
         base: u32 ← (u32)code << (8 - len)
         for k: u32 in 0 ..< span:
           g_NetHuffDecPtrs[base + k] ← node_ptr
       else:                                      ; len in 9..11 for stock table
         extra: u8 ← len - 8
         n: u32 ← 1 << extra
         if (code & (n - 1)) = 0:                 ; lowest codeword in this 8-bit prefix bucket
           node_ptr ← &g_NetHuffDecPool[pool_pos]
           g_NetHuffDecPool[pool_pos] ← extra
           pool_pos ← pool_pos + 1
           ; walk sorted_sym forward from idx, filling n sub-slots:
           ; each symbol s with length slen replicates 1 << (len - slen) times
           fill n bytes in g_NetHuffDecPool[pool_pos ..< pool_pos + n]
           pool_pos ← pool_pos + n
           g_NetHuffDecPtrs[code >> extra] ← node_ptr
  5. return true
```

- [C] **Stock table properties (`g_NetHuffBitLens`).** All 256 symbols have lengths in `1..11` (histogram `{1:1, 4:1, 6:5, 7:15, 8:14, 9:26, 10:86, 11:108}`, Kraft sum `2048/2048 = 1.0`). Because the longest code starts at `0`, every canonical codeword fits in a `u8` (`0x00..0x8B`, max `139` at `0xF8`, length `10`) with `max(0, len - 8)` implicit leading zero bits: `sorted_sym[0] = 0x2F` has 11-bit codeword `00000000000₂`, and `sorted_sym[255] = 0x00` has 1-bit codeword `1₂`. The decode pool consumes exactly `342` bytes of the `768`-byte `g_NetHuffDecPool`. All `256` codes, `256` pointers, and `342` pool bytes matched bit-for-bit under emulation and live memory digests.

### B. Huffman stream compression and decompression

Both codec routines pack and unpack bits **MSB-first**.

```
HuffmanCompress(out: u8*, out_cap: u32, in: u8*, in_len: u32) → u32:             [C]
  1. written: u32 ← 0, cur: u8 ← 0, free_bits: i32 ← 8
  2. for pos: u32 in 0 ..< in_len:
       sym: u8 ← in[pos]
       rem: i32 ← (i32)g_NetHuffBitLens[sym]      ; 1..11
       code: u32 ← (u32)g_NetHuffCodes[sym]       ; implicit leading 0s for rem > 8
       while rem >= free_bits:
         rem ← rem - free_bits
         if out_cap = 0: return 0                 ; output overflow
         out_cap ← out_cap - 1
         out[written] ← cur | (u8)(code >> rem)   ; MSB-first (shr)
         written ← written + 1
         free_bits ← 8
         cur ← 0
       if rem > 0:
         free_bits ← free_bits - rem
         cur ← cur | (u8)(code << free_bits)      ; (shl)
  3. if free_bits < 8:
       if out_cap = 0: return 0                   ; output overflow
       out[written] ← cur                         ; trailing 1..7 LSBs are 0
       written ← written + 1
  4. return written                               ; returns 0 when in_len = 0

HuffmanDecompress(out: u8*, out_cap: u32, in: u8*, in_len: u32) → u32:           [C]
  1. written: u32 ← 0, pos: u32 ← 0
     acc: u32 ← 0, free_bits: i32 ← 32
  2. loop:
       while free_bits >= 8 and pos < in_len:
         free_bits ← free_bits - 8
         acc ← acc | ((u32)in[pos] << free_bits)  ; MSB-aligned (shl)
         pos ← pos + 1
       node: u8* ← g_NetHuffDecPtrs[acc >> 24]    ; top 8 bits
       extra: u32 ← (u32)node[0]                  ; 0..3
       sub: u32 ← (acc >> (24 - extra)) & g_NetHuffBitMasks[extra]
       sym: u8 ← node[1 + sub]
       blen: u32 ← (u32)g_NetHuffBitLens[sym]     ; 1..11
       free_bits ← free_bits + (i32)blen
       if free_bits > 32:
         return written                           ; clean EOF on 0..7 trailing 0 bits
       if out_cap = 0: return 0                   ; output overflow
       out_cap ← out_cap - 1
       out[written] ← sym
       written ← written + 1
       acc ← acc << blen                          ; (shl)
```

- [C] **Trailing zero-bit termination without an EOS symbol.** When all `in_len` input bytes have been consumed, `acc` holds only `0..7` trailing zero padding bits in its high positions, which match the all-zeros prefix of symbol `0x2F` (`blen = 11`). Adding `11` pushes `free_bits` from `25..32` to `36..43 > 32`, exiting without emitting a byte. Conversely, any non-zero `1` bit in the trailing padding matches symbol `0x00` (`1₂`, `blen = 1`) and emits a spurious `0x00` byte. Verified across all `8` bit-alignment residues (`mod 0..7`), `68` direct codec emulation cases, and `25/25` live `HDEC` client decompressions.

### C. S2C outer framing (`NetSendToClient`), client receive loop (`CltRecvThread`) and raw C2S

```
FrameS2C / NetSendToClient(flags: u8, client_id: u32, buf: u8*, len: u32) → u32:  [C]
  1. Assert len <= 0x204 (516 B); fatal exit if exceeded.                        [C]
  2. if NetIsLoopback() != 0:                     ; g_NetMode in {1, 2}          [C] mode 1; [I] mode 2 live
       CltLoopbackFrame(buf, len)
       return len
  3. if flags = 0 and buf[0] = 0xAF:                                             [C]
       ok ← FogServerSend(g_NetCtx, client_id, buf, len)   ; raw AF 01, no stats
       return ok ? len : 0
  4. HuffmanRecordStats(buf, len)                                                [C]
  5. if flags = 2:                                ; queue-2 host msgs only       [C] I/O map; [I] live LAN
       ok ← FogServerSend(g_NetCtx, client_id, buf, len)   ; raw bypass
       return ok ? len : 0
  6. stack_buf: u8[0x40A]                         ; 2 B header headroom + 0x408 B [C]
     comp_len: u32 ← HuffmanCompress(&stack_buf[2], 0x408, buf, len)
     Assert comp_len != 0; fatal exit if 0.
  7. total: u32 ← comp_len + 1                                                   [C]
     if total < 0xF0:                             ; comp_len <= 238, total in 2..239
       stack_buf[1] ← (u8)total
       ok ← FogServerSend(g_NetCtx, client_id, &stack_buf[1], total)
     else:                                        ; comp_len >= 239, total in 241..1034
       total ← total + 1                          ; total = comp_len + 2 (240 never emitted)
       stack_buf[0] ← (u8)((total >> 8) | 0xF0)
       stack_buf[1] ← (u8)(total & 0xFF)
       ok ← FogServerSend(g_NetCtx, client_id, &stack_buf[0], total)
     return ok ? total : 0
```

```
CltRecvThread_UnframeLoop(raw_buf: u8[0x9C0], pending: u32, comp_on: bool):      [C]
  1. When comp_on = false:                                                       [C]
       recv raw bytes directly into g_CltStreamBuf.data + g_CltStreamBuf.used
       comp_on ← CltStreamFrame()                 ; returns true on 0xAF with pkt[1] != 0
  2. When comp_on = true:                                                        [C]
       recv raw TCP bytes into raw_buf + pending (up to 0x5B4 B per recv)
       pos: u32 ← 0
       while pending >= 2:
         b0: u8 ← raw_buf[pos]
         if b0 < 0xF0:
           frame_len: u32 ← (u32)b0
         else:
           frame_len ← (((u32)(b0 & 0x0F)) << 8) + (u32)raw_buf[pos + 1]
         if pending < frame_len:
           break                                  ; wait for more TCP bytes
         hdr_len: u32 ← (frame_len < 0xF0) ? 1 : 2
         decomp_len: u32 ← HuffmanDecompress(
           &g_CltStreamBuf.data[g_CltStreamBuf.used],
           0x7B8 - g_CltStreamBuf.used,
           &raw_buf[pos + hdr_len],
           frame_len - hdr_len)
         g_CltStreamBuf.used ← g_CltStreamBuf.used + decomp_len
         pos ← pos + frame_len
         pending ← pending - frame_len
       CltStreamFrame()                           ; slices S2C 0x00..0xAE vs 0xAF..0xB4
       if pending > 0:
         memmove(&raw_buf[0], &raw_buf[pos], pending)
```

- [C] **Live S2C framing parity.** Across `396/396` `NetSendToClient` → `FogServerSend` TCP sends, `3` raw `AF 01` frames, `376` 1-byte headers (`< 0xF0`), and `17` 2-byte headers (`>= 0xF0`, including `F0 F8` = 248 B, `F0 F9` = 249 B, `F0 FA` = 250 B, `F0 FF` = 255 B, `F1 00` = 256 B) compressed `18,307` uncompressed bytes into `12,170` wire bytes (`0.665` ratio) and decoded into `942` S2C packets across `62` opcodes with `0` framing, bit-remainder, or unaccounted-byte errors.
- [C] **C2S TCP traffic is never compressed and never length-framed.** When `NetIsLoopback() == 0`, `ClientSendMsg` calls `CltTcpSend` (`send(g_CltSocket, buf, len, 0)` raw bytes), and the server feeds raw `ws2_32!recv` bytes straight through `FogServerRecvFrame` → `SrvPacketFrame` (`3,854` raw C2S wire bytes / `99` packets across `16` opcodes decoded with `0` unaccounted bytes).
- [I] **Unexercised `CltRecvThread` and `CltStreamFrame` edge paths.** `CltRecvThread` polls with `select()` timeout `100,000` µs (`0x186A0`..) and clears `g_CltConnected = 0` under the client network critical section on `recv <= 0`. A malformed `b0 == 0` byte would pass `frame_len - hdr_len = 0 - 1 = 0xFFFFFFFF` to `HuffmanDecompress`, and a malformed 2-byte header encoding `frame_len < 0xF0` would compute `hdr_len = 1`. In `CltStreamFrame`, if `S2C 0xAF` ever arrived with `pkt[1] == 0x81`, it attempts to unpack 128 bytes into 256 4-bit nibbles (`nibble + 1`) and rebuild the Huffman table via `HuffmanBuildTables`, but reads from `pkt + 1` instead of `pkt + 2` — consuming the `0x81` flag byte itself and dropping byte `129`; stock 1.14d servers always send `{0xAF, 0x01}`.

### D. TCP port-4000 listener, client connect and reachability probe

```mermaid
sequenceDiagram
  participant C as Joining Client (TCP)
  participant S as Hosting Server (TCP:4000)
  Note over C,S: Phase A: IP-box OK reachability probe (cid=2)
  C->>S: TCP connect(host_ip, 4000)
  S-->>C: Raw S2C 0xAF 0x01 (2 B)
  C->>S: TCP close (0 C2S bytes -> server injects Q0 0x70)
  Note over C,S: Phase B: Character-select OK join connection (cid=3)
  C->>S: TCP connect(host_ip, 4000)
  S-->>C: Raw S2C 0xAF 0x01 (enables S2C Huffman)
  C->>S: C2S 0x68 (37 B) JoinGame [or Host: C2S 0x67 (46 B)]
  C->>S: C2S 0x6C (7 + chunk_len B, repeated) .d2s upload
  S-->>C: S2C 0x01 GameFlags, 0x00 GameLoading, 0x02 LoadSuccess (state = 1)
  C->>S: C2S 0x6B (1 B) EnterGame
  S-->>C: Initial player state + S2C 0x03 LoadAct (state = 2)
  S-->>C: Room and unit sync (state = 3)
  S-->>C: S2C 0x04 LoadComplete (state = 4 -> net/messages loop)
  loop In-game play (state == 4)
    C->>S: C2S 0x00..0x66 + C2S 0x6D Ping (13 B)
    S-->>C: S2C 0x00..0xAE + S2C 0x8F Pong (33 B) + throttled S2C 0xB3
  end
  C->>S: C2S 0x69 (1 B) LeaveGame
  S-->>C: S2C 0xB3 chunks -> S2C 0xB0 (03 20 80) -> flushed S2C 0x05 0x06 (03 61 08)
  Note over S: Sleep(100 ms) then close TCP socket (Q0 0x70)
```

1. **Transport init (`CltInitNetTransport`).**
   - [C] **LAN TCP/IP Host (`g_GameType == 8`):** calls `NetServerInit` (`net_mode = 0, force_select = 1`) and then starts the local host's own client socket to `127.0.0.1:4000` via `NetClientInit` (`net_mode = 0, host_ip`).
   - [C] **LAN TCP/IP Joiner (`g_GameType == 9`):** skips `NetServerInit` and calls `NetClientInit(net_mode = 0, target_ip)` directly.
   - [I] **Open modes (`g_GameType` `6`/`7`) and per-game cap:** Open host/join follow the same server/client branches; `CltInitNetTransport` sets the per-game client cap to `8`.
2. **Server listener (`FogServerCreate` → `FogSelectServerStart`).**
   - [C] `NetServerInit` calls `FogServerCreate` with `net_mode = 0`, `worker_count = 3`, `port = 4000` (`0x0FA0`), `force_select = 1`, and callbacks `SrvPacketFrame`, `SrvOnClientConnect`, `SrvOnClientDisconnect`, `SrvOnLoopbackSend`. Because `force_select == 1`, `NetCtx+0x00` (`use_iocp`) is forced to `0` and `FogSelectServerStart` starts `FogSelectServerThread` (`SRVSTART port=4000 netmode=0`). On `accept()`, `SrvOnClientConnect` immediately sends raw `{0xAF, 0x01}`; on `recv <= 0` / close, `SrvOnClientDisconnect` injects a synthetic 1-byte queue-0 packet `{0x70}` (`CONN`/`DISC` on `cid=1, 2, 3`).
   - [I] `FogSelectServerStart` creates `socket(AF_INET, SOCK_STREAM, 0)`, sets `TCP_NODELAY`, `SO_KEEPALIVE`, `SO_REUSEADDR`, and non-blocking `FIONBIO`, binds `INADDR_ANY:4000`, and calls `listen(s, 25)`. Across the entire `.text` section, all `5` genuine `ws2_32!socket` call sites pass `SOCK_STREAM` (zero `SOCK_DGRAM` UDP sockets).
3. **Joiner TCP reachability probe (`cid=2`) and connect wait.**
   - [C] When a remote joiner enters the host IP and clicks OK, it opens an initial TCP connection (`cid=2`) to port `4000`, receives raw `AF 01` (`2` B), sends **`0` C2S bytes**, and immediately closes (`DISC`, synthetic `Q0 0x70`) before presenting character select; clicking OK on character select opens the actual join connection (`cid=3`). On each connection, `CltConnectThread` connects `g_CltSocket` to port `4000`, `CltPollConnect` → `CltWaitConnectStartRecv` sets `g_CltConnected = 1` and spawns `CltRecvThread`, and `CltWaitInitAF` pumps `CltSysQueuePop` → `CltSysPacketDispatch` until `S2C 0xAF` sets the client-initialized flag to `1` (`10,000` ms timeout `[I]`).

### E. Pre-game C2S (`0x67..0x70`) and system S2C (`0xAF..0xB4`) opcodes

#### E1. Pre-game C2S opcodes (queue 0, raw uncompressed TCP)

`SrvPacketFrame` routes C2S opcodes `0x67..0x70` to server queue 0, drained by `SrvDrainMessages` into `SrvClientMsgDispatch` (10-entry jump table).

| Opcode | Len (B) | Sender | Server handler | Semantics | Tag |
|---|---:|---|---|---|---|
| `0x67` | `46` | `ClientGameCreateMsg` | `SrvValidateCreate67`, `GameCreate` | **CreateGame** (host/SP). See § E2. | [C] |
| `0x68` | `37` | `CltSendJoinGame68` ([I]) | `SrvJoinPreCheck`, `SrvValidateJoin68`, `SrvJoinGame68` | **JoinGame** (remote joiner). See § E3. | [C] |
| `0x69` | `1` | `CltSendLeaveGame69` | — | **LeaveGame** (Save and Exit). See § G3. | [C] |
| `0x6A` | `1` | `CltSendGameListQuery6A` (`0` callers) | `SrvHandleGameList6A` → `SrvSendGameListB2` | **QueryGameList**: replies 53-byte `S2C 0xB2` per game + sentinel `game_id = 0xFFFF`. Dead in 1.14d client. | [I] |
| `0x6B` | `1` | `CltSendEnterGame6B` | — | **EnterGame**: loads `.d2s`, spawns player (`state 1 → 2 → 3 → 4`). See § G1. | [C] |
| `0x6C` | `7 + pkt[1]` | `CltSendSaveUpload6C` | `SrvHandleSaveUpload6C` → `ClientAppendSaveChunk` | **SaveUploadChunk**: `.d2s` upload in `<= 255` B chunks + 1 pad byte. See § F1. | [C] |
| `0x6D` | `13` | `CltSendPing6D` | — | **Ping**: `+1 u32 tick`, `+5 u32 delay_div2`, `+9 u32 opaque_param`; server replies 33 B `S2C 0x8F` Pong (`45` pairs). | [C] |
| `0x6E` | `1` | *(none)* | `SrvHandleDrop6E` → | **Drop/Timeout**: cleans up dropped client. | [I] |
| `0x6F` | `0` | *(none)* | — | Disabled (`SrvPacketGetSize` returns `0`). | [I] |
| `0x70` | `1` | *(server-internal synthetic)* | — | **DisconnectNotify**: injected locally into queue 0 by `SrvOnClientDisconnect` on socket close; never sent on wire (`cid=2, 3, 1`). | [C] |

#### E2. `C2S 0x67` (`CreateGame`, 46 B) layout

- [C] **Wire layout (`ClientGameCreateMsg`).** Confirmed live on host `cid=1` (`name=''`, `type=2`, `class=1`, `char='MpNovaHost'`, `flags = (1 << 20) | (1 << 2)`, `locale=0`); refusal branches in `SrvValidateCreate67` stay `[I]`.

| Offset | Size | Type | Field | Semantics |
|---:|---:|---|---|---|
| `+0` | 1 | `u8` | `opcode` | `0x67` |
| `+1` | 16 | `char[16]` | `game_name` | NUL-terminated (`""` for local TCP/IP host; server checks NUL within 16 B `[I]`) |
| `+17` | 1 | `u8` | `game_type` | From `g_GameType`: `0` (SP) → `3`, `6` (Open Host) → `1` `[I]`, `8` (LAN Host) → `2` `[C]`, other → `0` `[I]`. Stored at `game+0x6A`. |
| `+18` | 1 | `u8` | `char_class` | `0..6` (server validates `< 7` `[I]`) |
| `+19` | 1 | `u8` | `arena_template` | From client game-config struct `+0x20D` |
| `+20` | 1 | `u8` | `arena_unk_210` | From client game-config struct `+0x210` |
| `+21` | 16 | `char[16]` | `char_name` | NUL-terminated character name (server checks NUL within 16 B `[I]`) |
| `+37` | 2 | `u16 LE` | `arena_flags` | From client game-config struct `+0x207` |
| `+39` | 4 | `u32 LE` | `game_flags` | Defaults to `(1 << 20) | (1 << 2)` (`1,048,580`) if `0`; server requires `(game_flags & 0x6) != 0` `[I]`. Bit 11 (`0x800`) = Hardcore, bits 12..14 = difficulty (`0..2`), bit 20 (`0x100000`) = Expansion, bit 21 (`0x200000`) = Ladder. |
| `+43` | 1 | `u8` | `cfg_20e` | From client game-config struct `+0x20E` |
| `+44` | 1 | `u8` | `cfg_20f` | From client game-config struct `+0x20F` |
| `+45` | 1 | `u8` | `locale` | From `LNG_GetLanguageIndex`; server validates `<= 0x0E` `[I]` |

#### E3. `C2S 0x68` (`JoinGame`, 37 B) layout and pre-checks

- [C] **Wire layout (`CltSendJoinGame68`).** Confirmed live on joiner `cid=3` (`token=1`, `ver=0x0E`, `mode_const1 = 50 CC 5D ED` LE, `mode_const2 = B6 19 A5 91` LE, `class=1`, `char='MpTankJoin'`, `locale=0`); Classic `mode_const1` (`D6 ED 85 21` LE), client sender `CltSendJoinGame68`, and server refusal branches stay `[I]`.

| Offset | Size | Type | Field | Semantics |
|---:|---:|---|---|---|
| `+0` | 1 | `u8` | `opcode` | `0x68` |
| `+1` | 4 | `u32 LE` | `game_hash` | `0` in local LAN join |
| `+5` | 2 | `u16 LE` | `game_token` | Must be `1` for local LAN host |
| `+7` | 1 | `u8` | `char_class` | `0..6` |
| `+8` | 4 | `u32 LE` | `game_version` | `0x0E` (`14`) in 1.14d |
| `+12` | 4 | `u32 LE` | `mode_const1` | LE bytes `50 CC 5D ED` (`3 982 347 344`, Expansion `[C]`; Classic `562 425 302` plus `3 419 922 042` mod `2^32`); LE bytes `D6 ED 85 21` (`562 425 302`, Classic `[I]`) |
| `+16` | 4 | `u32 LE` | `mode_const2` | Constant LE bytes `B6 19 A5 91` (`2 443 516 342`) |
| `+20` | 1 | `u8` | `locale` | From `LNG_GetLanguageIndex` (`0` observed live) |
| `+21` | 16 | `char[16]` | `char_name` | NUL-terminated character name (trailing bytes after NUL carry uninitialized client stack bytes, observed live) |

```
SrvHandleJoinGame68(cid: u32, pkt: u8[37]):
  1. Pre-check (SrvJoinPreCheck):                                                [I]
       if pkt.game_token != 1 or no active game: reject(cid, 0x06); return
       if pkt.game_version != 0x0E:              reject(cid, 0x10); return
       if game.num_clients >= 8:                 reject(cid, 0x0F); return
       if pkt.char_name[0] = 0 or pkt.char_name[1] = 0
          or duplicate char_name in game:        reject(cid, 0x06); return
  2. Validate fields (SrvValidateJoin68):                                        [I]
       verify NUL within 16 B, locale < 0x0E, char_class < 7, name alphabet;
       on failure: reject and disconnect.
  3. Accept (SrvJoinGame68):                                                     [C]
       ClientCreate(cid)                          ; client.state = 0
       queue S2C 0x01 GameFlags (8 B)
       queue S2C 0x00 GameLoading (1 B)
       ClientSetState(client, 1)                  ; client.state = 1
       queue S2C 0x02 GameLogonSuccess (1 B)
```

#### E4. System S2C opcodes (`0xAF..0xB4`)

`CltStreamFrame` routes S2C opcodes `>= 0xAF` into the client system queue (`CltSysQueuePop` → `CltSysPacketDispatch`).

| Opcode | Len (B) | Server sender | Client handler | Semantics | Tag |
|---|---:|---|---|---|---|
| `0xAF` | `2` | `SrvOnClientConnect` (`{0xAF, 0x01}` raw on TCP `[C]`); `CltSendLoopbackInitAF` (`{0xAF, 0x00}` loopback `[I]`) | — | **CompressionNegotiate**: `pkt[1] != 0` enables TCP S2C Huffman decompression in `CltStreamFrame` (`3` live `AF 01` frames). | [C] |
| `0xB0` | `1` | `SendGameEndB0` | — | **GameEnd**: server disconnect signal (`2` live compressed frames `03 20 80`). | [C] |
| `0xB1` | `0` | *(none)* | No-op | Disabled (`CltPacketGetSize` returns `0`). | [I] (`g_CltPacketSizes`) |
| `0xB2` | `53` | `SendJoinInfoB2` | — | **GameListEntry**: `+1 char[16] game_name`, `+17 u8[32] uninitialized stack`, `+49 u16 player_count`, `+51 u16 game_id` (`0xFFFF` end sentinel). Unused. | [I] |
| `0xB3` | `7 + pkt[1]` | `SendSaveStreamB3` | `CltRecvSaveChunkB3` → `CltWriteSavedD2S` | **SaveStreamChunk**: `.d2s` save-back (`18` chunks / `3` complete save-backs). See § F2. | [C] |
| `0xB4` | `5` | `SendJoinRejectB4` | `CltHandleJoinRejectB4` | **JoinReject**: `{0xB4, u32 LE reason}`. See § G2. | [I] |

### F. Character `.d2s` upload (`C2S 0x6C`) and save-back (`S2C 0xB3`)

#### F1. Client `.d2s` upload (`C2S 0x6C`)

- [C] **Immediate send before `S2C 0x02`.** Immediately after transmitting `C2S 0x67` or `C2S 0x68`, before pumping `S2C 0x01`/`0x02`, the join launcher calls `CltSendSaveUpload6C` with argument `1` whenever `g_GameType` is `8` or `9` (`6`/`7` Open modes `[I]`). Because TCP is FIFO and `C2S 0x6B` is sent only after `CltSendSaveUpload6C` returns and `S2C 0x02` is pumped, every `0x6C` chunk arrives before `0x6B` (interleaved `0x6D` pings may appear between chunks).

| Offset | Size | Type | Field | Notes |
|---:|---:|---|---|---|
| `+0` | 1 | `u8` | `opcode` | `0x6C` |
| `+1` | 1 | `u8` | `chunk_len` | `0xFF` (`255`) for each full chunk; final chunk has `total_size mod 255` |
| `+2` | 4 | `u32 LE` | `total_size` | Total `.d2s` byte length |
| `+6` | `chunk_len` | `u8[]` | `data` | Slice of `.d2s` bytes |
| `+6 + chunk_len` | 1 | `u8` | `pad` | **1 uninitialized stack pad byte** (`SrvPacketGetSize` and `CltSendSaveUpload6C` both use `chunk_len + 7`; live values `0xBA`/`0x67` observed) |

```
CltSendSaveUpload6C(d2s_bytes: u8*, total_size: u32):                            [C] non-zero rem; [I] rem == 0 trailing chunk
  1. full_chunks: u32 ← total_size ÷ 255
     rem: u32 ← total_size mod 255
  2. for i: u32 in 0 ..< full_chunks:
       send raw { 0x6C, 0xFF, u32_le(total_size), d2s_bytes[i*255 ..< (i+1)*255], pad_byte }
  3. send raw { 0x6C, (u8)rem, u32_le(total_size), d2s_bytes[full_chunks*255 ..< total_size], pad_byte }
     ; note: sends a 7-byte packet with chunk_len = 0 even when rem = 0 [I]

SrvHandleSaveUpload6C(client, pkt: u8*):
  1. if pkt.total_size >= 0x2000: fail assertion / reject upload                 [I]
  2. if client.upload_buf = NULL (client+0x17C):                                 [C]
       allocate client.upload_buf[pkt.total_size]
       client.upload_total (client+0x180) ← pkt.total_size
       client.upload_rcvd  (client+0x188) ← 0
  3. copy pkt[6 ..< 6 + pkt.chunk_len] to client.upload_buf[client.upload_rcvd]  [C]
     ; ignores trailing pad byte at pkt[6 + pkt.chunk_len]
     client.upload_rcvd ← client.upload_rcvd + pkt.chunk_len
     verify client.upload_rcvd <= client.upload_total
  4. if client.upload_rcvd = client.upload_total:                                [C]
       client.flags (client+0x3D4) ← client.flags | 0x08
       client.save_tag (client+0x18C) ← ComputeSaveHeaderTag(client.upload_buf)
```

#### F2. Server `.d2s` save-back (`S2C 0xB3`)

- [C] **Save-back wire layout (`SendSaveStreamB3`).** In LAN TCP/IP games (`game+0x6A == 2` `[C]`; Open `== 1` `[I]`), the server serializes updated `.d2s` bytes and sends them directly via `NetSendToClient(flags=0)` in `<= 255`-byte chunks (`chunk_len + 7` bytes total; `18` chunks / `3` complete save-backs matched `out-host.d2s` and `out-join.d2s` byte-for-byte).

| Offset | Size | Type | Field | Notes |
|---:|---:|---|---|---|
| `+0` | 1 | `u8` | `opcode` | `0xB3` |
| `+1` | 1 | `u8` | `chunk_len` | `min(255, remaining)` (`1..255`); total packet length = `chunk_len + 7` |
| `+2` | 1 | `u8` | `is_first` | `1` when `offset == 0`, else `0` |
| `+3` | 4 | `u32 LE` | `total_size` | Total `.d2s` byte length |
| `+7` | `chunk_len` | `u8[]` | `data` | Slice of serialized `.d2s` bytes |

- [C] **Throttled play streaming vs exit drain.** During play, `ClientFlushPackets` calls `SendSaveStreamB3` to interleave `<= 255`-byte chunks with game flushes (`6` chunks observed interleaved on host `cid=1` after joiner exit; exact `client+0x184 = 5` 6-flush reload counter `[I]`). On `C2S 0x69` exit, the exit save-drain helper (called) drains all remaining `0xB3` chunks back-to-back (`6` chunks for `cid=3` and `6` for `cid=1`). Client `CltRecvSaveChunkB3` resets its reassembly buffer when `is_first != 0`, appends `chunk_len` bytes, and on `offset == total_size` writes `<save_dir><char_name>.d2s` via `CltWriteSavedD2S` (`< 8` B / bad-magic refusal `[I]`).
- [I] **Send-failure client drop.** Consecutive `NetSendToClient` failures in `SendSaveStreamB3` increment `client+0x1C4`; reaching `>= 3` drops the client.

### G. `C2S 0x6B` validation, `S2C 0xB4` refusals, `client->state` hand-off and `C2S 0x69` leave

```mermaid
stateDiagram-v2
  [*] --> State0: C2S 0x67 or 0x68 accepted (ClientCreate)
  State0 --> State1: Queue S2C 0x01, 0x00 -> SetState(1) -> Queue S2C 0x02
  State1 --> State2: C2S 0x6B + .d2s valid -> Queue initial state + S2C 0x03 -> SetState(2)
  State1 --> Closed: C2S 0x6B validation fails -> S2C 0xB4 + disconnect
  State2 --> State3: PlayerPlaceInAct + room/unit sync -> SetState(3)
  State3 --> State4: Next tick ClientsRoomSync -> Queue S2C 0x04 -> SetState(4)
  State4 --> Closed: C2S 0x69 (B3 -> B0 -> 05 06 -> Sleep -> DISC) or socket drop (Q0 0x70)
  Closed --> [*]
```

#### G1. `C2S 0x6B` → `ClientAddPlayerToGame` and `client->state` `0 → 1 → 2 → 3 → 4`

```
CltOnS2C02_LoadSuccess():                                                        [C]
  1. CltPkt02LoadDone tail-jumps to CltSendEnterGame6B,
     sending 1-byte raw C2S 0x6B.

SrvHandleEnterGame6B(client):
  1. Verify client.state = 1.                                       [C]
  2. ClientAddPlayerToGame validation checks:
     2a. if game.is_expansion = 0 (game+0x70) and char_class >= 5:               [I]
           return reject 0x18
     2b. Load uploaded .d2s via PlayerLoad → PlayerLoadFromClient → D2S_ReadSave:
         - Valid upload path (client+0x17C loaded into player unit).             [C]
         - If client+0x17C = NULL or incomplete → return 0x0E                    [I]
           if D2S_ReadSave returns err != 0 → return err
           on success in game_type 1/2, free client+0x17C.
     2c. Check .d2s status word (client+0x0A):                                   [I]
         - (status & 0x20) != 0 and game.is_expansion = 0  → return 0x18
         - (status & 0x20) = 0  and game.is_expansion != 0 → return 0x17
         - (status & 0x04) != 0 and (status & 0x08) != 0   → return 0x15
         - (status & 0x04) != 0 and (game_flags & 0x800)=0 → return 0x14
         - (status & 0x04) = 0  and (game_flags & 0x800)!=0 → return 0x13
     2d. On any non-zero reason: SendJoinRejectB4(cid, reason), remove client,   [I]
         close TCP socket; return.
  3. State progression to in-game net/messages loop (all 4 transitions observed  [C]
     on both host cid=1 and joiner cid=3):
     3a. Queue initial character state (0x59/0x76/0x94/0x22/0x23/0x5E/0x28/0x29/
         0x0B/0x5F/0x1D..0x1F/0x9C/0x9D); SrvLoadClientAct queues
         12-byte S2C 0x03 LoadAct and sets client.state ← 2.
     3b. PlayerPlaceInAct places unit, queues map/unit sync
         (0x07/0x15/0x51/0x59/0x5B/...) and sets client.state ← 3.
     3c. Next tick: ClientsRoomSync queues 1-byte S2C 0x04
         LoadComplete and sets client.state ← 4 (enters net/messages loop).
```

#### G2. `S2C 0xB4` refusal codes and client error mapping

- [I] **Refusal code table (`CltHandleJoinRejectB4`).** `SendJoinRejectB4` sends 5 bytes `{0xB4, u32 LE reason}`. `CltHandleJoinRejectB4` maps `reason` via its jump table (`1..26`, default `0x09`) into client UI error screen IDs passed to the UI error-screen setter.

| `0xB4` `reason` | Client error ID | Server trigger |
|---:|---:|---|
| `0x01..0x05` | `0x00..0x04` | `.d2s` loader error codes |
| `0x06` | `0x05` | `SrvJoinPreCheck`: `game_token != 1`, no active game, bad/duplicate `char_name` |
| `0x07..0x0D` | `0x0A..0x10` | `.d2s` loader / server error codes |
| `0x0E` (`14`) | `0x11` | `PlayerLoadFromClient`: missing or incomplete `.d2s` upload buffer |
| `0x0F` (`15`) | `0x12` | `SrvJoinPreCheck`: game full (`num_clients >= 8`) |
| `0x10` (`16`) | `0x13` | `SrvJoinPreCheck`: `game_version != 0x0E` |
| `0x11..0x12` | `0x14..0x15` | `.d2s` / difficulty error codes |
| `0x13` (`19`) | `0x16` | `ClientAddPlayerToGame`: Softcore character in Hardcore game |
| `0x14` (`20`) | `0x17` | `ClientAddPlayerToGame`: Hardcore character in Softcore game |
| `0x15` (`21`) | `0x18` | `ClientAddPlayerToGame`: Dead Hardcore character |
| `0x16` (`22`) | `0x09` (default) | Unmapped slot in jump table → falls through to default `0x09` |
| `0x17` (`23`) | `0x19` | `ClientAddPlayerToGame`: Classic character in Expansion game |
| `0x18` (`24`) | `0x1A` | `ClientAddPlayerToGame`: Expansion character or class `>= 5` in Classic game |
| `0x19..0x1A` | `0x1B..0x1C` | Jump-table arms (non-LAN / ladder / flag error) |
| `0` or `> 0x1A` | `0x09` (default) | Default handler |

#### G3. Clean game leave (`C2S 0x69`) and exact S2C wire order

```
SrvLeaveGame69(client):                                                          [C]
  1. Verify client.state = 4.
  2. Save all active clients, serializing updated .d2s buffers
     (also queuing throttled 0xB3 save-backs for remaining peers).
  3. ClientQueuePacket(client, { 0x05 })          ; UnloadComplete (buffered)
  4. if game.game_type in {1, 2}:                 ; == 2 [C], == 1 [I]
       drain all remaining S2C 0xB3 chunks immediately via direct
       NetSendToClient(flags = 0) calls
  5. ClientQueuePacket(client, { 0x06 })          ; GameExitSuccess (buffered behind 0x05)
  6. SendGameEndB0(cid)                           ; direct NetSendToClient(flags = 0):
                                                  ; compressed wire 03 20 80
  7. ClientFlushPackets(client, forceAll = 1)     ; flushes buffered {0x05, 0x06}:
                                                  ; compressed wire 03 61 08
  8. Broadcast S2C 0x5C (PlayerLeftGame) and S2C 0x5A (EventMessage) to peers.
  9. Sleep(100 ms) [I]; close TCP socket → DISC → Q0 0x70.
```

- [C] **Actual S2C wire order on `C2S 0x69`.** Because `0x05` and `0x06` are buffered in the client batch queue while `0xB3` and `0xB0` are transmitted directly via `NetSendToClient(flags=0)` prior to the final `ClientFlushPackets`, the actual S2C TCP wire sequence is **`S2C 0xB3` (all chunks) → `S2C 0xB0` (`03 20 80`) → flushed `S2C 0x05 0x06` (`03 61 08`) → `DISC` (`Q0 0x70`)**, confirmed on both joiner `cid=3` and host `cid=1`.

## Outputs

- **S2C TCP wire stream:** initial uncompressed 2-byte `{0xAF, 0x01}`, followed by concatenated 1-byte (`2..239`) or 2-byte (`0xF0F1..0xF40A`) length-prefixed MSB-first static Huffman frames carrying S2C batches (`0x00..0xAE`, `0xB0`, `0xB3`, `0xB4`). [C] (`NetSendToClient`)
- **C2S TCP wire stream:** raw uncompressed, unframed C2S packets (`0x67`, `0x68`, `0x6C`, `0x6B`, `0x6D`, `0x69`, and in-game `0x01..0x66`). [C] (`CltTcpSend`, `FogServerRecvFrame`)
- **Client/server session state:** validated `.d2s` player unit loaded into the act, `client->state == 4` hand-off into [net/messages](../messages/), and updated `<save_dir><char_name>.d2s` written on client from `S2C 0xB3`. [C] (`ClientSetState`, `CltWriteSavedD2S`)

## Worked examples

### Example 1: `S2C 0x02` (`GameLogonSuccess`) → wire `02 5C`

Traced in both emulation (`tcp_comp_1b_0x02_is_025c`) and live LAN capture.

1. Input batch: 1 byte `{ 0x02 }` (`S2C 0x02`, `GameLogonSuccess`). [C]
2. `g_NetHuffBitLens[0x02] = 6`, `g_NetHuffCodes[0x02] = 0x17` (`010111₂`). Packing MSB-first into one byte and zero-padding the 2 trailing LSBs gives `01011100₂ = 0x5C` (`comp_len = 1`). [C] (`g_NetHuffBitLens`, `HuffmanCompress`)
3. `total = comp_len + 1 = 2 < 0xF0` → 1-byte header `0x02`, producing the 2-byte TCP frame **`02 5C`** (refuting community claims that `0x5C` is an uncompressed `D2GS_STARTGAME` opcode). [C] (`NetSendToClient`)

### Example 2: `0xF0` header boundary and 2-byte big-endian frames

Traced in both emulation (`netsend_tcp`) and `17` live 2-byte headers.

- `comp_len = 238` → `total = 239 < 0xF0` → 1-byte header `EF` (`239` wire bytes total). [C] (`NetSendToClient`)
- `comp_len = 239` → `comp_len + 1 = 240 >= 0xF0` → `total = 241` (`0x00F1`) → 2-byte header **`F0 F1`** (`241` wire bytes; `240` is never emitted). [C] (`NetSendToClient`)
- Live frames: `F0 F8` (`total = 248` B), `F0 FF` (`total = 255` B), `F1 00` (`total = 256` B). [C]
- Worst-case max input `len = 516` (`0x204`) bytes of `0x2F` (`11` bits each): `comp_len = ceil(516 × 11 ÷ 8) = 710` (`0x2C6`) → `total = 712` (`0x2C8`) → 2-byte header **`F2 C8`**. [C] (`NetSendToClient`)

### Example 3: `1,430`-byte `.d2s` upload (`C2S 0x6C`) and save-back (`S2C 0xB3`)

Two `1,430`-byte character saves (`MpNovaHost.d2s`, `MpTankJoin.d2s`) traced across join and exit.

1. `1,430 = 5 × 255 + 155`: `CltSendSaveUpload6C` emits `6` raw C2S `0x6C` packets with `chunk_len` values `[255, 255, 255, 255, 255, 155]` and wire lengths `[262, 262, 262, 262, 262, 162]` (`chunk_len + 7`, including the 1-byte uninitialized stack pad `0xBA`/`0x67`), totaling `1,472` C2S bytes. Reassembling `pkt[6 ..< 6 + chunk_len]` matches both `in-host.d2s` and `in-join.d2s` byte-for-byte. [C] (`CltSendSaveUpload6C`, `ClientAppendSaveChunk`)
2. On joiner `C2S 0x69` exit, the server saves both clients, drains `6` `S2C 0xB3` chunks `[255, 255, 255, 255, 255, 155]` directly to `cid=3` (followed by `03 20 80` = `0xB0` and `03 61 08` = `0x05 0x06`) matching `out-join.d2s` (`951fe6d0…`), and streams `6` throttled `S2C 0xB3` chunks to host `cid=1` during play (plus `6` more on host exit) matching `out-host.d2s` (`5ab1aca7…`) byte-for-byte. [C] (`SendSaveStreamB3`, `SrvLeaveGame69`)

## Reimplementation notes

- [C] **S2C outer header switches at `0xF0` (`240`), not `0x80` (`128`), and `240` is never emitted.** `NetSendToClient` emits a 1-byte header `comp_len + 1` for `comp_len <= 238` (`total` in `2..239`) and a 2-byte big-endian header `((total >> 8) | 0xF0), total & 0xFF` with `total = comp_len + 2` for `comp_len >= 239` (`total` in `241..1034`). Using `0x80` breaks every S2C frame of `128..239` bytes. (`NetSendToClient`, `CltRecvThread`)
- [C] **No 257th EOS symbol; trailing zero-bit safety depends on `0x2F = 00000000000₂` and `0x00 = 1₂`.** `g_NetHuffBitLens` stores exactly `256` symbols (`1..11` bits, descending-length canonical codes). `HuffmanDecompress` stops on `free_bits > 32` using the outer frame byte length `in_len`: `1..7` trailing `0` pad bits match the 11-bit all-zeros prefix of `0x2F` (`free_bits` becomes `36..42 > 32`), whereas any trailing `1` bit decodes a spurious `0x00` byte. (`g_NetHuffBitLens`, `HuffmanBuildTables`, `HuffmanDecompress`)
- [C] **C2S TCP traffic is never compressed or length-framed, and S2C `AF 01` is sent raw.** Only S2C traffic after the initial uncompressed 2-byte `{0xAF, 0x01}` uses outer length headers and Huffman compression; C2S packets travel raw on TCP port `4000` (`3,854` B / `99` packets). (`NetSendToClient`, `CltTcpSend`, `FogServerRecvFrame`)
- [C] **Joiner IP-box OK opens an empty TCP reachability probe before character select.** On IP-box OK, a joining client connects to TCP port `4000`, receives raw `AF 01`, sends `0` C2S bytes, and disconnects (`Q0 0x70`); a compatible server must accept and cleanly discard empty probe connections without tearing down the game. (`SrvOnClientConnect`, `SrvOnClientDisconnect`)
- [C] **`C2S 0x6C` appends 1 uninitialized stack pad byte (`chunk_len + 7`) and is sent before `S2C 0x02`.** Both `CltSendSaveUpload6C` and `SrvPacketGetSize` size `0x6C` as `pkt[1] + 7` instead of `pkt[1] + 6`, placing 1 unread pad byte after `data` (`0xBA`/`0x67` live); the client sends all `0x6C` chunks immediately after `0x67`/`0x68` without waiting for `S2C 0x02`. (`CltSendSaveUpload6C`, `SrvPacketGetSize`, `ClientAppendSaveChunk`)
- [I] **`C2S 0x6C` emits a 7-byte `chunk_len == 0` trailing packet when `total_size mod 255 == 0`.** Because `CltSendSaveUpload6C` always sends the remainder packet unconditionally after the `total_size ÷ 255` full chunks, an exact multiple of `255` bytes produces a trailing 7-byte packet with `chunk_len = 0` plus its 1 pad byte. (`CltSendSaveUpload6C`)
- [C] **On `C2S 0x69` exit, `S2C 0xB3` and `0xB0` arrive on the wire before `S2C 0x05 0x06`.** `SrvLeaveGame69` buffers `0x05` and `0x06` in the batch queue while sending `0xB3` and `0xB0` directly via `NetSendToClient(flags=0)` before the final `ClientFlushPackets`, so the wire order is `0xB3` → `0xB0` (`03 20 80`) → `0x05 0x06` (`03 61 08`) → `DISC`. (`SrvLeaveGame69`, `SendGameEndB0`)
- [I] **Dead `S2C 0xAF 0x81` custom-table branch has an off-by-one read at `pkt + 1`.** In `CltStreamFrame`, the unused `pkt[1] == 0x81` branch unpacks 128 nibble bytes from `pkt + 1` instead of `pkt + 2`, consuming the `0x81` flag byte as symbol `0`/`1` and ignoring byte `129`; stock 1.14d servers never send `0xAF 0x81`. (`CltStreamFrame`)
- [I] **Dead or server-only pre-game/system opcodes (`0x6A`, `0x6E`, `0x6F`, `0xB1`, `0xB2`) and unmapped `0xB4` reason `0x16`.** In 1.14d, `C2S 0x6A` (`CltSendGameListQuery6A`, `0` callers), `0x6E`, `0x6F` (size `0`), `S2C 0xB1` (size `0`), and `0xB2` (ignored by client, 32 B uninitialized stack) are unused; `S2C 0xB4` reason `0x16` (`22`) is unmapped in the rejection jump table and falls through to default UI error `0x09`. (`CltSendGameListQuery6A`, `SrvHandleDrop6E`, `SendJoinInfoB2`, `CltHandleJoinRejectB4`)

## Evidence

- NetHuffmanTable: verified 256-symbol bit-length table and 16-dword bitmask rule (gate survey `net_huffman`).
