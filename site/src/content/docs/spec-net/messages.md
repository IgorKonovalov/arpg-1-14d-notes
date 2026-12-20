---
title: "In-game message catalogue: framing, dispatch, wire codecs, C2S 0x00..0x66 and S2C 0x00..0xAE"
sidebar:
  order: 2
---

## Purpose

This specification defines the complete in-game message layer of Diablo II: Lord of Destruction 1.14d in both directions: how client-to-server (C2S) requests `0x00..0x66` (`103` slots of `g_SrvPacketTable`) are sized, framed, queued, drained between server ticks, mode-gated, and validated; how server-to-client (S2C) updates `0x00..0xAE` (`175` slots of `g_ClientPktHandlers`) are packed into `0x208`-byte batches, flushed, framed, and dispatched in two stages (`f0` immediate and `f2` per-unit deferred); and the exact bit-level wire layouts of every variable-length and bit-packed message.

```mermaid
flowchart LR
  c_req["Client action"] --> s_fr["SrvPacketFrame + SrvPacketGetSize<br/>(<= 516 B, 0x01..0x66 -> queue 1)"]
  s_fr --> s_dr["SrvDrainMessages (512 B pop)<br/>-> SrvProcessClientMessage"]
  s_dr --> s_dp["SrvPacketDispatch<br/>(g_SrvPacketTable, mode gate)"]
  s_dp --> sim["Server subsystems & GameTick"]
  sim --> s_q["ClientQueuePacket<br/>(0x208 B batches, cap 512 B)"]
  s_q --> s_fl["ClientFlushPackets -> NetSendToClient"]
  s_fl --> c_fr["CltLoopbackFrame / CltStreamFrame<br/>+ CltPacketGetSize (<= 516 B)"]
  c_fr --> c_s1["Stage 1: CltPacketDispatch (f0)"]
  c_s1 -->|"f2 != NULL (stride 26 B)"| c_s2["Stage 2: CltDeferredUnitDispatch (f2)"]
```

## Entry points

| When | Function | Tag |
|---|---|---|
| Inbound C2S bytes pushed locally or assembled from a network stream | `SrvPacketFrame` → `SrvPacketGetSize` | [C] local push (`238` `CSZ` calls, `0` mismatches); [I] remote stream caller |
| Each host loop pass before `ServerGamesFrame`, or inside `ClientWaitDrain` | `SrvDrainMessages` → `SrvProcessClientMessage` → `SrvPacketDispatch` | [C] queue-1 unpack, game lock and dispatch (`178` in-game packets across `46` opcodes); [I] `512` B stack pop truncation |
| Per-frame `ServerGamesFlush` or client-leave teardown | `ClientFlushPackets` → `NetSendToClient` | [C] (`697` flushed batches, `34,506` B); [I] `3`-batch cap in game types `1`/`2`, `5000` ms keepalive `SendKeepalive02`, and `"PlayerPos"` `0x16` flush `FlushSendPlayerPos16` |
| Direct unbatched server send (`0x06` abnormal exit or system `0xAF..0xB4`) | `SendDirectExit06`, `SendGameEndB0` → `NetSendToClient` | [C] `0xAF` (`3` batches) and `SendGameEndB0` (`1` batch); [I] `SendDirectExit06` and `0xB2..0xB4` |
| Inbound S2C batch on local loopback or decompressed network stream | `CltLoopbackFrame` (`local`) / `CltStreamFrame` (`stream`) → `CltPacketGetSize` | [C] `CltLoopbackFrame` (`701` batches); [I] `CltStreamFrame` |
| Client unit tick Stage-2 per-unit queue drain | `CltDeferredUnitDispatch` | [C] (`469/469` deferred unit dispatches across `11` `f2` handlers, `stride = 26`) |

## Inputs

### Tables

The framing, sizing, batching, and dispatch loops read no Excel table of their own; individual handlers and bitstream
codecs read the columns below (full semantics belong to each opcode's owning spec). [I]

| Anchor | Used for |
|---|---|
| `Skills.txt` | `g_pDataTables->nSkills` (`+0xBA0`) skill ID bound on `C2S 0x3C`, `0x3B`, `0x51` and `S2C 0x21..0x23`, `0x7B`, `0x94` |
| `ItemStatCost.txt` | `Send Bits` (`+0x008`) and `Send Param Bits` (`+0x009`) bit widths in `S2C 0xA8` and `0xAA` state stat-list bitstreams; item bitstream widths in `S2C 0x9C`/`0x9D` |
| `BodyLocs.txt` | Equipment slot indices `1..10` (`C2S 0x1A..0x1E`) and alternate swap slots `11..12` (`S2C 0x9C`/`0x9D`) |
| `MonStats.txt`, `MonStats2.txt`, `MonUMod.txt` | NPC interaction flags (`+0x0D`) and class count (`+0xA80`) in `C2S 0x4D`, `0x59`; optional component bytes and boss `umod` byte list in `S2C 0xAC` (`MonUnitPacketBuild`) |
| `Misc.txt:Transmogrify` | `Transmogrify` (`+0x139`), `TMogType` (`+0xC8`), `TMogMin` (`+0x13A`), `TMogMax` (`+0x13B`) in dormant `C2S 0x4C` |
| `Runes.txt` | `288`-byte (`0x120`) record array patched by uncalled `S2C 0xA6` client handler |

### Runtime state

| State | Type | Owner / address | Role |
|---|---|---|---|
| game type & expansion flag | `u8`, `u32` | `Game+0x6A`, `Game+0x70` | `gameType` (`0` single-player, `1`/`2` open/TCP) caps `ClientFlushPackets` at `3` batches; `bExpansion == 0` refuses `C2S 0x60..0x62` |
| frame counter & party lock | `i32`, ptr | `Game+0xA8`, `Game+0x1D28` | Tick stamp read by between-tick C2S handlers; `(+0x1D28)+8` bit `16` locks `C2S 0x5D`/`0x5E` |
| client message & flush stamps | `u32`, `u32` | `Client+0x3D8`, `Client+0x1B8` | `GetTickCount()` of last drained C2S packet and last S2C batch flush (`>= 5000` ms triggers `0x02` keepalive) |
| client S2C batch chain & free list | ptrs | `Client+0x1C0` | Active and recycled `0x208`-byte S2C batch nodes (`+0x00 u32 used`, `+0x04 u8 payload[0x200]`, `+0x204 next`) |
| client `0x16` unit-coord ring | `55 × 9` B | `Client+0x1CC` (`..+0x3BC`) | Queued `{u8 type, u32 guid, u16 x, u16 y}` entries flushed by `SendUnitsCoords16` when `g_SrvSendPlayerPosFlag != 0` |
| client legacy guild metadata | `u16`, `char[4]`, `char[28]` | `Client+0x45E` (`..+0x464`) | `guild_flags`, `guild_tag`, and `guild_name` copied into `S2C 0x5B` `+32..` (empty strings in single-player/TCP) |
| player unit mode, flags & seed | `u32`, `u32`, `Seed64` | `Unit+0x10`, `+0xC4`/`+0xC8`, `+0x20` | `dwMode` (`0` dying, `0x11` dead) for `SrvPacketDispatch` mode gate; `seed` drawn only by owning handlers (and dormant `0x4C` / type-0 `0x5F` spam penalty) |
| player interaction & cooldown words | fields | `PlayerData+0x4C`, `+0x60`, `+0x6C`, `+0x94` | Act-change busy flag (`0x48`), NPC intro bits (`0x4D`), last gambled GUID (`0x37`), last waypoint tick (`0x49`, `10,000` ms) |
| transport mode & `PlayerPos` flag | `u32`, `u32` | `g_NetMode`, `g_SrvSendPlayerPosFlag` | Selects `CltLoopbackFrame` vs Huffman socket send in `NetSendToClient`; registry `"Diablo II"\"PlayerPos"` (default `0`) gates `S2C 0x16` |
| client inbound packet queues | ptr, ptr | `g_CltGameQueueHead`, `g_CltSysQueueHead` | FIFO lists of `0x210`-byte framed S2C nodes for in-game (`0x00..0xAE`) and system (`0xAF..0xB4`) packets |
| client deferred slot stride & last op | `u32`, `u32` | — | Lazy-computed `26`-byte per-unit deferred packet stride (`max(f2 size) + 5`); last Stage-1 opcode dispatched |

### Constants

| Name | Value | Anchor | Tag |
|---|---|---|---|
| `g_SrvPacketSizes` | `113 × i32` (`0x00..0x70`, `452` B): `0x00..0x66` in § B (`87` fixed, `3` `-1`, `13` `0`); pre-game `0x67..0x70` = `46, 37, 1, 1, 1, -1, 13, 1, 0, 1` | `g_SrvPacketSizes` | [C] (`verify-c2s`, `238` `CSZ` calls) |
| `g_SrvPacketTable` | `103 × {u32 handler, u32 flag}` (`0x00..0x66`, `824` B): `12` null + `91` distinct handlers; `+0x04` `flag` (`49` zeros, `54` ones) has `0` readers | `g_SrvPacketTable` | [C] handlers (`verify-c2s`); [I] `+0x04` `0` readers |
| `g_CltPacketSizes` | `181 × i32` (`0x00..0xB4`, `724` B): `0x00..0xAE` in § D (`126` fixed, `12` `-1`, `37` `0`); system `0xAF..0xB4` = `-1, 1, 0, 53, -1, 5` | `g_CltPacketSizes` | [C] (`verify-s2c`) |
| `g_ClientPktHandlers` | `175 × {u32 f0, i32 size, u32 f2}` (`0x00..0xAE`, `2,100` B): `138/138` enabled `size` fields equal `g_CltPacketSizes`; `2` disabled discrepancies (`0x17` `-1`, `0x80` `4`) | `g_ClientPktHandlers` | [C] table & `138/138` agreement (`verify-s2c`); [I] `0x17`/`0x80` dead discrepancies |
| framer packet cap | `0x0204` (`516` B) maximum framed message size in both directions | — | [I] |
| `0x66` / `0xAE` payload cap | `0x01FD` (`509` B); `u16(buf+1) > 509` clamps payload length to `0` (`3..512` B total) | — | [I] |
| server queue-1 node & pop buffer | `0x5C0`-byte node (`+0x00 u32 client_id`, `+0x04` payload, `+0x5B4 u32 len`); `SrvDrainMessages` pops into `0x200` (`512` B = `4 + 508` B) stack buffer | `NetQueuePop` | [I] |
| S2C batch node & payload cap | `0x208` B (`+0x00 u32 used`, `+0x04 u8 data[0x200]`, `+0x204 next`); `0x200` (`512` B) payload cap | `ClientQueuePacket`, `ClientEnsureBatchSpace` | [C] `<= 512` B flushed batches; [I] `0x208` node layout |
| S2C flush batch limit & keepalive | `3` batches (`1,536` B) per `ClientFlushPackets` call in `gameType ∈ {1, 2}` (unbounded in `0`); `5000` ms (`0x1388`) idle `0x02` keepalive | `ClientFlushPackets`, `SendKeepalive02` | [C] unbounded drain in type `0`; [I] `3`-batch cap & `5000` ms keepalive |
| client deferred unit slot stride | `26` B (`max(f2 row.size) + 5 = 21 + 5`), grown by `+5` slots per reallocation | `CltUnitQueueGrow` | [C] (`469` `CDU` events) |
| `S2C 0x3E` fixed queue push | `0x22` (`34` B) zeroed stack buffer pushed to `ClientQueuePacket` regardless of `pkt[1] ∈ 7..16` | `SendItemStat3E` | [C] (`3` calls -> `3` `0x3E` + `81` `0x00` pkts) |
| `S2C 0x16` frame length bias | `+13` (`u16(pkt+1) = 9 × count + 13` for `4 + 9 × count` active bytes, leaving `9` zero pad bytes) | `SendUnitsCoords16` | [I] |

## Algorithm

### A. Client-to-server sizing, framing, drain and dispatch

```mermaid
flowchart TD
  in["Inbound client buffer (buf, avail)"] --> sz["A1. SrvPacketGetSize(buf, avail)<br/>via g_SrvPacketSizes[op]"]
  sz --> c1{"op > 0x70 and op != 0xFF,<br/>or u16(outSize) > 516?"}
  c1 -->|yes| d4["Return 4: disconnect client"]
  c1 -->|no| c2{"ret == 0 or<br/>i32(u16(outSize)) > i32(avail)?"}
  c2 -->|yes| d3["Return 3: wait / drop"]
  c2 -->|no| route{"Opcode range"}
  route -->|"0x01..0x66"| q1["Return 1 -> Server queue 1"]
  route -->|"0x67..0x70"| q0["Return 2 -> Pre-game queue 0"]
  route -->|"0xFF"| q2["Return 0 -> Host queue 2"]
  q1 --> pop["A3. SrvDrainMessages: 512 B pop (client_id + <=508 B)<br/>-> SrvProcessClientMessage (lock game, resolve player)"]
  pop --> gate{"A4. SrvPacketDispatch mode gate"}
  gate -->|"0x14, 0x15, 0x3C, 0x43, 0x66"| hdl["g_SrvPacketTable[op].handler(game, player, pkt, len)"]
  gate -->|"0x41: player.dwMode == 0x11"| hdl
  gate -->|"other 85 handlers: PlayerModeAllowed != 0"| hdl
  gate -->|"refused"| r0["Return 0 (0 RNG draws)"]
```

```
A1. SrvPacketGetSize(buf: u8[], avail: u32) → (ret: i32, outSize: i32):   [C] fixed rules & 0x15 (238 CSZ calls, 0 mismatches); [I] 0x14, 0x66, 0x6C, 0xFF, negative extra & 0-returns
      if avail < 1: return (0, 0)                                         ; *out_size untouched
      op: u8 ← buf[0]
      if op = 0xFF: return (1, 16)                                        ; [I] host control packet
      if op ≥ 0x71: return (0, 0)                                         ; [I] out-of-range opcode
      sz: i32 ← g_SrvPacketSizes[op]                                      ; g_SrvPacketSizes
      outSize ← sz
      if sz = 0: return (0, 0)                                            ; [I] 13 disabled slots in 0x00..0x66 + 0x6F
      if sz > 0: return (sz, sz)                                          ; [C] 87 fixed C2S sizes in {1,3,5,6,7,9,13,17}
      switch op:                                                          ; sz = -1
        case 0x14, 0x15:..
          if (i32) avail < 3: return (0, sz)
          L0: i32 ← SStrLen(buf + 3)                                      ; unbounded scan to first NUL
          if (i32) avail < L0 + 4: return (0, sz)
          L1: i32 ← SStrLen(buf + 4 + L0)
          if (i32) avail < L0 + L1 + 5: return (0, sz)
          extra: i32 ← (i8) buf[5 + L0 + L1]                              ; [I] signed movsx (0 in stock play)
          total: i32 ← L0 + L1 + 6 + extra
          if (i32) avail < total: return (0, sz)
          return (total, total)
        case 0x66:                                                        ; [I]..
          if avail < 3 (unsigned): return (0, sz)
          payLen: u16 ← u16_le(buf + 1)
          if payLen > 0x01FD: payLen ← 0                                  ; > 509 clamped to 0 → 3..512 B
          total: i32 ← (i32) payLen + 3
          return (total, total)
        case 0x6C:                                                        ; [I] pre-game character save chunk, queue 0
          if avail < 6 (unsigned): return (0, sz)
          total: i32 ← (i32) buf[1] + 7
          return (total, total)

A2. SrvPacketFrame(buf: u8[], avail: u32) → (code: u32, framedLen: u16):  [C] codes 1 & 2 (178 queue-1 + 60 queue-0 pkts); [I] codes 0, 3, 4
      (ret, outSize) ← SrvPacketGetSize(buf, avail)
      framedLen ← (u16) outSize
      op: u8 ← buf[0]                                                     ; when avail ≥ 1
      if (op > 0x70 and op ≠ 0xFF) or framedLen > 0x0204: return (4, framedLen)   ; [I] > 516 B or negative-extra wrap → disconnect
      if ret = 0 or (i32) framedLen > (i32) avail: return (3, framedLen)  ; [I] incomplete or size_rule = 0 → wait / drop
      if op = 0xFF: return (0, 16)                                        ; [I] queue 2
      if op < 0x67: return (1, framedLen)                                 ; [C] 0x01..0x66 → in-game queue 1
      return (2, framedLen)                                               ; [C] 0x67..0x70 → pre-game/system queue 0

A3. SrvDrainMessages() → SrvProcessClientMessage(raw: u8[], unclippedLen: u32):   [C] queue-1 lock & dispatch; [I] 512 B pop clip & discarded rc
      ; Queue-0 drain runs first, then queue 1, then queue 2 (sim/frame § C1)
      while NetQueuePop(queue: 1, stackBuf512, maxBytes: 0x200) → (ok, unclippedLen):
        ; stackBuf512 holds u32 client_id (+0..3) and min(unclippedLen, 508) payload bytes (+4..511)  [I]
        clientId: u32 ← u32_le(stackBuf512 + 0)
        pkt: u8[] ← stackBuf512 + 4
        game ← LockClientGame(clientId)                                   ; dropped if client in no game [I]
        client.lastMsgTick ← GetTickCount()                               ; Client+0x3D8
        player ← ClientGetPlayer(client, 0)
        if player ≠ NULL and player.dwUnitType = 0:
          _ ← SrvPacketDispatch(game, player, pkt, unclippedLen)          ; return code 0..3 discarded [I]
        UnlockGame(game)

A4. SrvPacketDispatch(game, player, pkt: u8[], len: u32) → u32:           [C] bounds, mode gate & 46 live handlers; [I] remaining 45 handlers, IsBadCodePtr & +0x1DC4 refresh
      op: u8 ← pkt[0]
      if op = 0 or op ≥ 0x67: return 3
      fn ← g_SrvPacketTable[op].handler                                   ; g_SrvPacketTable (+0x04 flag unread)
      if fn = NULL: return 3
      if op ∈ {0x14, 0x15, 0x3C, 0x43, 0x66}:
        pass                                                              ; 5 mode-exempt opcodes
      else if op = 0x41:
        if player = NULL or player.dwMode ≠ 0x11: return 0                ; dead-only gate
      else:
        if PlayerModeAllowed(game, player, 1, 0, 0) = 0: return 0         ; 85 alive-gated opcodes (0 RNG draws on refusal)
      if IsBadCodePtr(fn) ≠ 0: FatalError()                               ; [I]
      if game.dispatchCount > 1: RefreshPerfCounter()                     ; [I] Game+0x1DC4
      return fn(game, player, pkt, len)                                   ; game in ECX, player in EDX
```

- A1–A2. [I] **Negative `extra_len` wrap on `0x14`/`0x15`.** Because `SrvPacketGetSize` sign-extends `buf[5 + L0 + L1]`
  (`movsx`), a crafted negative `extra` that reduces `total` to `<= 0` passes `(i32) avail >= total`:
  `total == 0` returns `ret == 0` (code `3`), while `total < 0` truncates to `framedLen = (u16) total` in `0xFF80..0xFFFF`
  (`> 0x0204`), causing `SrvPacketFrame` to return disconnect code `4`.
- A3. [I] **`516`-byte frame cap vs `508`-byte drain payload buffer.** `SrvPacketFrame` admits packets up to `516` bytes,
  whereas `SrvDrainMessages` pops queue-1 nodes into a `512`-byte stack buffer (`4` B `client_id` + `508` B
  payload) while forwarding the unclipped `[node+0x5B4]` length in `EDX`. Fixed C2S packets are `<= 17` B and `0x14` is
  capped at `275` B, so only an overlong `0x15` (`509..516` B) or `512`-byte `0x66` stub packet loses its
  trailing `1..8` bytes at byte `508`.
- A4. [C] **Mode-gate verification.** Emulation confirmed all `103` `0x00..0x66`
  dispatch branches of `SrvPacketDispatch` (including `0x00` and null-slot `rc = 3`, the `5`
  exempt opcodes, `0x41`'s `dwMode == 0x11` check as the code's map, and `PlayerModeAllowed`
  refusing modes `0` `DT`, `0x11` `DD`, and town-portal state `54` with `0` RNG steps) up to the `IsBadCodePtr` boundary;
  live single-client capture confirmed full handler entry and `rc = 0` return across `46`
  distinct handlers (`178` packets, including mode-exempt `0x15` and `0x3C`, plus `0x4F`).
  Live separation of `0x41` while dead and `SrvProcessClientMessage`'s handling of `rc ∈ {1, 2, 3}` remain `[I]`.

### B. Complete C2S message catalogue (0x00..0x66, 103 slots)

#### B1. Master table of `g_SrvPacketTable` and `g_SrvPacketSizes` (`0x00..0x66`)

Across the `103` slots `0x00..0x66` (`g_SrvPacketTable`, `g_SrvPacketSizes`):
- **By handler kind:** `12` null slots (`0x00`, `0x2B`, `0x4A`, `0x4E`, `0x55..0x57`, `0x5A..0x5C`, `0x64..0x65`, all with `Len = 0`), `5` two-instruction `mov eax, 3; ret 8` stubs (`0x2C`, `0x2D`, `0x39`, `0x45`, `0x52`, where `0x2C` also has `Len = 0` and is unreachable past framing), `4` two-instruction `xor eax, eax; ret 8` no-op stubs (`0x2E`, `0x42`, `0x43`, `0x66`), and `82` multi-instruction handlers (`91` distinct non-null function addresses). [C] (`verify-c2s`); [I] stub bodies not reached live.
- **By `Len` (`g_SrvPacketSizes[op]`):** `0` (`13`), `var` = `-1` (`3`: `0x14`, `0x15`, `0x66`), `1` (`11`), `3` (`8`), `5` (`20`), `6` (`1`: `0x5E`), `7` (`2`: `0x4F`, `0x5D`), `9` (`32`), `13` (`6`), `17` (`7`). [C] (`g_SrvPacketSizes`)

| Op | Name | Len | Flag | Gate | Handler | Wire fields after `u8 op` (little-endian) | Owning spec | Tag |
|---|---|---:|---:|---|---|---|---|---|
| `0x00` | `C2S_0x00_NULL` | 0 | 0 | `none` | `NULL` (`g_SrvPacketTable`) | — (rejected by `g_SrvPacketSizes` and `op == 0` check) | none (null slot) | [C] |
| `0x01` | `WalkXY` | 5 | 0 | `alive` | `Pkt01WalkXY` | `+1 u16 x, +3 u16 y` | [anim/movement](../../spec-anim/movement/), [path/search](../../spec-path/search/) | [C] |
| `0x02` | `WalkToUnit` | 9 | 0 | `alive` | `Pkt02WalkToUnit` | `+1 u32 unit_type, +5 u32 unit_guid` | [anim/movement](../../spec-anim/movement/), [path/search](../../spec-path/search/) | [I] |
| `0x03` | `RunXY` | 5 | 0 | `alive` | `Pkt03RunXY` | `+1 u16 x, +3 u16 y` | [anim/movement](../../spec-anim/movement/), [path/search](../../spec-path/search/) | [C] |
| `0x04` | `RunToUnit` | 9 | 0 | `alive` | `Pkt04RunToUnit` | `+1 u32 unit_type, +5 u32 unit_guid` | [anim/movement](../../spec-anim/movement/), [path/search](../../spec-path/search/) | [C] |
| `0x05` | `LeftSkillXY` | 5 | 0 | `alive` | `Pkt05LeftSkillXY` | `+1 u16 x, +3 u16 y` | [skills/dispatch](../../spec-skills/dispatch/) | [C] |
| `0x06` | `LeftSkillUnit` | 9 | 0 | `alive` | `Pkt06LeftSkillUnit` | `+1 u32 unit_type, +5 u32 unit_guid` | [skills/dispatch](../../spec-skills/dispatch/) | [I] |
| `0x07` | `LeftSkillUnitNoWalk` | 9 | 0 | `alive` | `Pkt07LeftSkillUnitNoWalk` | `+1 u32 unit_type, +5 u32 unit_guid` | [skills/dispatch](../../spec-skills/dispatch/) | [C] |
| `0x08` | `LeftSkillXYHold` | 5 | 0 | `alive` | `Pkt08LeftSkillXYAlt` | `+1 u16 x, +3 u16 y` | [skills/dispatch](../../spec-skills/dispatch/) | [I] |
| `0x09` | `LeftSkillUnitHold` | 9 | 0 | `alive` | `Pkt09LeftSkillUnitAlt` | `+1 u32 unit_type, +5 u32 unit_guid` | [skills/dispatch](../../spec-skills/dispatch/) | [I] |
| `0x0A` | `LeftSkillUnitNoWalkHold` | 9 | 0 | `alive` | `Pkt0ALeftSkillUnitAlt2` | `+1 u32 unit_type, +5 u32 unit_guid` | [skills/dispatch](../../spec-skills/dispatch/) | [I] |
| `0x0B` | `SkillUnknown0BNoop` | 1 | 0 | `alive` | `Pkt0BNoop` | (none) | [skills/dispatch](../../spec-skills/dispatch/) | [I] |
| `0x0C` | `RightSkillXY` | 5 | 0 | `alive` | `Pkt0CRightSkillXY` | `+1 u16 x, +3 u16 y` | [skills/dispatch](../../spec-skills/dispatch/) | [C] |
| `0x0D` | `RightSkillUnit` | 9 | 0 | `alive` | `Pkt0DRightSkillUnit` | `+1 u32 unit_type, +5 u32 unit_guid` | [skills/dispatch](../../spec-skills/dispatch/) | [I] |
| `0x0E` | `RightSkillUnitNoWalk` | 9 | 0 | `alive` | `Pkt0ERightSkillUnitNoWalk` | `+1 u32 unit_type, +5 u32 unit_guid` | [skills/dispatch](../../spec-skills/dispatch/) | [I] |
| `0x0F` | `RightSkillXYHold` | 5 | 0 | `alive` | `Pkt0FRightSkillXYAlt` | `+1 u16 x, +3 u16 y` | [skills/dispatch](../../spec-skills/dispatch/) | [C] |
| `0x10` | `RightSkillUnitHold` | 9 | 0 | `alive` | `Pkt10RightSkillUnitAlt` | `+1 u32 unit_type, +5 u32 unit_guid` | [skills/dispatch](../../spec-skills/dispatch/) | [I] |
| `0x11` | `RightSkillUnitNoWalkHold` | 9 | 0 | `alive` | `Pkt11RightSkillUnitAlt2` | `+1 u32 unit_type, +5 u32 unit_guid` | [skills/dispatch](../../spec-skills/dispatch/) | [I] |
| `0x12` | `ClearInfernoState` | 1 | 0 | `alive` | `Pkt12ClearInfernoState` | (none) | [stats/states](../../spec-stats/states/), [skills/dispatch](../../spec-skills/dispatch/) | [I] |
| `0x13` | `UnitInteract` | 9 | 1 | `alive` | `Pkt13UnitInteract` | `+1 u32 unit_type, +5 u32 unit_guid` | [items/inventory](../../spec-items/inventory/), [items/trade](../../spec-items/trade/), [items/vendors](../../spec-items/vendors/), [objects](../../spec-objects/overview/), [drlg/warps](../../spec-drlg/warps/), [player/creation](../../spec-player/creation/) | [C] |
| `0x14` | `OverheadChat` | var | 0 | `exempt` | `SrvPkt14OverheadChat` | `+1 u8 unused, +2 u8 style, +3 zstr msg (<=255), zstr unused_target, i8 extra_len, u8[extra_len]` (`len` `4..275`) | [sim/frame](../../spec-sim/frame/) (timer event 6; chat text UI out of scope) | [I] |
| `0x15` | `ChatMessage` | var | 0 | `exempt` | `Pkt15ChatMessage` | `+1 u8 unused, +2 u8 style, +3 zstr msg (<=255), zstr target (<=15), i8 extra_len, u8[extra_len]` (`len <= 516`) | none (in-game chat/whisper UI; squelch test touches [player/party](../../spec-player/party/)) | [C] |
| `0x16` | `UnitActionPickup` | 13 | 1 | `alive` | `Pkt16UnitAction` | `+1 u32 unit_type, +5 u32 unit_guid, +9 u32 pickup_to_cursor` | [items/inventory](../../spec-items/inventory/), [items/trade](../../spec-items/trade/), [items/vendors](../../spec-items/vendors/), [objects](../../spec-objects/overview/), [drlg/warps](../../spec-drlg/warps/), [player/creation](../../spec-player/creation/) | [C] |
| `0x17` | `CursorDrop` | 5 | 1 | `alive` | `Pkt17CursorDrop` | `+1 u32 item_guid` | [items/inventory](../../spec-items/inventory/) | [C] |
| `0x18` | `CursorToPage` | 17 | 1 | `alive` | `Pkt18CursorToPage` | `+1 u32 item_guid, +5 u32 x, +9 u32 y, +13 u32 page` | [items/inventory](../../spec-items/inventory/), [items/trade](../../spec-items/trade/), [items/cube](../../spec-items/cube/) | [C] |
| `0x19` | `PageToCursor` | 5 | 1 | `alive` | `Pkt19PageToCursor` | `+1 u32 item_guid` | [items/inventory](../../spec-items/inventory/), [items/trade](../../spec-items/trade/), [items/cube](../../spec-items/cube/) | [C] |
| `0x1A` | `EquipCursor` | 9 | 1 | `alive` | `Pkt1AEquip` | `+1 u32 item_guid, +5 u8 body_loc, +6 u8[3] unused` | [items/inventory](../../spec-items/inventory/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0x1B` | `EquipSlotCursor` | 9 | 1 | `alive` | `Pkt1BEquipSlotCursor` | `+1 u32 item_guid, +5 u8 body_loc, +6 u8[3] unused` | [items/inventory](../../spec-items/inventory/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0x1C` | `BodyToCursor` | 3 | 1 | `alive` | `Pkt1CBodyToCursor` | `+1 u16 body_loc` | [items/inventory](../../spec-items/inventory/), [items/trade](../../spec-items/trade/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0x1D` | `BodySwap` | 9 | 1 | `alive` | `Pkt1DBodySwap` | `+1 u32 item_guid, +5 u8 body_loc, +6 u8[3] unused` | [items/inventory](../../spec-items/inventory/), [items/trade](../../spec-items/trade/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0x1E` | `BodySwapTwoHand` | 9 | 1 | `alive` | `Pkt1EBodySwap2` | `+1 u32 item_guid, +5 u8 body_loc, +6 u8[3] unused` | [items/inventory](../../spec-items/inventory/), [items/trade](../../spec-items/trade/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0x1F` | `PageSwap` | 17 | 1 | `alive` | `Pkt1FPageSwap` | `+1 u32 cursor_item_guid, +5 u32 page_item_guid, +9 u32 x, +13 u32 y` | [items/inventory](../../spec-items/inventory/), [items/cube](../../spec-items/cube/) | [C] |
| `0x20` | `UseInvItem` | 13 | 1 | `alive` | `Pkt20UseInvItem` | `+1 u32 item_guid, +5 u32 x, +9 u32 y` | [items/use](../../spec-items/use/) | [C] |
| `0x21` | `StackItems` | 9 | 1 | `alive` | `Pkt21Stack` | `+1 u32 src_item_guid, +5 u32 dst_item_guid` | [items/inventory](../../spec-items/inventory/) | [C] |
| `0x22` | `UnstackItem` | 5 | 1 | `alive` | `Pkt22Unstack` | `+1 u32 item_guid` | [items/inventory](../../spec-items/inventory/) | [C] |
| `0x23` | `CursorToBelt` | 9 | 1 | `alive` | `Pkt23CursorToBelt` | `+1 u32 item_guid, +5 u32 belt_slot` | [items/inventory](../../spec-items/inventory/) | [C] |
| `0x24` | `BeltToCursor` | 5 | 1 | `alive` | `Pkt24BeltToCursor` | `+1 u32 item_guid` | [items/inventory](../../spec-items/inventory/), [items/trade](../../spec-items/trade/) | [C] |
| `0x25` | `BeltSwap` | 9 | 1 | `alive` | `Pkt25BeltSwap` | `+1 u32 cursor_item_guid, +5 u32 belt_item_guid` | [items/inventory](../../spec-items/inventory/) | [C] |
| `0x26` | `UseBeltItem` | 13 | 1 | `alive` | `Pkt26UseBeltItem` | `+1 u32 item_guid, +5 u32 shift_to_merc, +9 u8[4] unused` | [items/use](../../spec-items/use/), [hirelings](../../spec-hirelings/overview/) | [C] |
| `0x27` | `ItemOnItem` | 9 | 1 | `alive` | `Pkt27ItemOnItem` | `+1 u32 target_item_guid, +5 u32 used_item_guid` | [items/use](../../spec-items/use/) | [C] |
| `0x28` | `SocketInsert` | 9 | 1 | `alive` | `SOCK_PacketInsert` | `+1 u32 plug_item_guid, +5 u32 host_item_guid` (9 B layout & dispatch confirmed; refusal guards `[I]`) | [items/sockets-runewords](../../spec-items/sockets-runewords/) | [C] |
| `0x29` | `ScrollToTome` | 9 | 1 | `alive` | `Pkt29ScrollToTome` | `+1 u32 scroll_item_guid, +5 u32 tome_item_guid` | [items/inventory](../../spec-items/inventory/), [items/use](../../spec-items/use/) | [C] |
| `0x2A` | `ItemToCube` | 9 | 1 | `alive` | `Pkt2AItemToCube` | `+1 u32 item_guid, +5 u32 cube_item_guid` | [items/inventory](../../spec-items/inventory/), [items/cube](../../spec-items/cube/) | [C] |
| `0x2B` | `C2S_0x2B_NULL` | 0 | 0 | `none` | `NULL` (`g_SrvPacketTable`) | — (rejected by `g_SrvPacketSizes`) | none (null slot) | [I] |
| `0x2C` | `Stub2C` | 0 | 0 | `alive` | `Pkt2CStub` | — (`size == 0` in `g_SrvPacketSizes`; 2-insn stub returning `3`) | none (stub) | [I] |
| `0x2D` | `Stub2D` | 1 | 0 | `alive` | `Pkt2DStub` | (none; 2-insn stub returning `3`) | none (stub) | [I] |
| `0x2E` | `Noop2E` | 3 | 1 | `alive` | `Pkt2ENoop` | `+1 u8[2] unused` (2-insn stub returning `0`) | none (stub) | [I] |
| `0x2F` | `NpcInit` | 9 | 1 | `alive` | `Pkt2FNpcInit` | `+1 u32 unused_unit_type, +5 u32 npc_guid` | [items/vendors](../../spec-items/vendors/), [quests/progression](../../spec-quests/progression/) | [C] |
| `0x30` | `NpcCancel` | 9 | 0 | `alive` | `Pkt30NpcCancel` | `+1 u32 unused_unit_type, +5 u32 npc_guid` | [items/vendors](../../spec-items/vendors/) | [C] |
| `0x31` | `NpcQuestMessage` | 9 | 0 | `alive` | `Pkt31NpcMessage` | `+1 u32 npc_guid, +5 u16 msg_id, +7 u8[2] unused` | [quests/progression](../../spec-quests/progression/) | [C] |
| `0x32` | `NpcBuy` | 17 | 1 | `alive` | `Pkt32NpcBuy` | `+1 u32 npc_guid, +5 u32 item_guid, +9 u32 tab_and_flags, +13 u32 cost` | [items/vendors](../../spec-items/vendors/), [items/economy](../../spec-items/economy/) | [C] |
| `0x33` | `NpcSell` | 17 | 1 | `alive` | `Pkt33NpcSell` | `+1 u32 npc_guid, +5 u32 item_guid, +9 u16 sell_mode, +11 u8[2] unused, +13 u32 cost` | [items/economy](../../spec-items/economy/), [items/vendors](../../spec-items/vendors/) | [C] |
| `0x34` | `CainIdentify` | 5 | 1 | `alive` | `Pkt34CainIdentify` | `+1 u32 npc_guid` | [items/economy](../../spec-items/economy/), [quests/progression](../../spec-quests/progression/) | [I] |
| `0x35` | `NpcRepair` | 17 | 1 | `alive` | `Pkt35NpcRepair` | `+1 u32 npc_guid, +5 u32 item_guid, +9 u16 tab, +11 u8[2] unused, +13 u32 repair_flags` | [items/economy](../../spec-items/economy/) | [C] |
| `0x36` | `NpcHireMerc` | 9 | 1 | `alive` | `Pkt36NpcHire` | `+1 u32 npc_guid, +5 u16 merc_slot, +7 u8[2] unused` | [hirelings](../../spec-hirelings/overview/), [items/economy](../../spec-items/economy/) | [I] |
| `0x37` | `GambleIdentify` | 5 | 1 | `alive` | `Pkt37GambleIdentify` | `+1 u32 item_guid` | [items/vendors](../../spec-items/vendors/) | [C] |
| `0x38` | `NpcMenuAction` | 13 | 1 | `alive` | `Pkt38NpcMenuAction` | `+1 u32 action, +5 u32 npc_guid, +9 u32 arg` | [items/vendors](../../spec-items/vendors/), [hirelings](../../spec-hirelings/overview/), [quests/travel](../../spec-quests/travel/), [quests/progression](../../spec-quests/progression/), [items/quality](../../spec-items/quality/), [items/sockets-runewords](../../spec-items/sockets-runewords/) | [C] |
| `0x39` | `Stub39` | 5 | 0 | `alive` | `Pkt39Stub` | `+1 u8[4] unused` (2-insn stub returning `3`) | none (stub) | [I] |
| `0x3A` | `SpendStatPoint` | 3 | 0 | `alive` | `Pkt3ASpendStat` | `+1 u8 stat_id, +2 u8 count_minus_1` | [player/creation](../../spec-player/creation/) | [C] |
| `0x3B` | `SpendSkillPoint` | 3 | 0 | `alive` | `Pkt3BSpendSkill` | `+1 u16 skill_id` | [player/creation](../../spec-player/creation/), [skills/dispatch](../../spec-skills/dispatch/) | [C] |
| `0x3C` | `SelectSkill` | 9 | 0 | `exempt` | `Pkt3CSelectSkill` | `+1 u32 skill_and_hand, +5 u32 owner_item_guid` | [skills/dispatch](../../spec-skills/dispatch/), [player/creation](../../spec-player/creation/) | [C] |
| `0x3D` | `ToggleDoor` | 5 | 1 | `alive` | `Pkt3DToggleDoor` | `+1 u32 object_guid` | [objects](../../spec-objects/overview/), [drlg/collision](../../spec-drlg/collision/) | [I] |
| `0x3E` | `ActivateQuestItem` | 5 | 0 | `alive` | `Pkt3EActivateQuestItem` | `+1 u32 item_guid` | [quests/progression](../../spec-quests/progression/) | [I] |
| `0x3F` | `SoundPhrase` | 3 | 0 | `alive` | `Pkt3FSoundPhrase` | `+1 u16 phrase_id` | none (voice/taunt audio UI) | [I] |
| `0x40` | `RequestQuestData` | 1 | 0 | `alive` | `Pkt40RequestQuestData` | (none) | [quests/progression](../../spec-quests/progression/) | [C] |
| `0x41` | `Resurrect` | 1 | 1 | `dead` | `Pkt41Resurrect` | (none) | [quests/travel](../../spec-quests/travel/), [player/creation](../../spec-player/creation/) | [I] |
| `0x42` | `Noop42` | 1 | 1 | `alive` | `Pkt42Noop` | (none; 2-insn stub returning `0`) | none (stub) | [I] |
| `0x43` | `Noop43` | 1 | 1 | `exempt` | `Pkt43Noop` | (none; mode-exempt 2-insn stub returning `0`) | none (stub) | [I] |
| `0x44` | `StaffOrificeItem` | 17 | 1 | `alive` | `Pkt44StaffOrificeItem` | `+1 u32 unused_unit_type, +5 u32 object_guid, +9 u32 item_guid, +13 u16 state, +15 u8[2] unused` | [quests/progression](../../spec-quests/progression/), [objects](../../spec-objects/overview/) | [I] |
| `0x45` | `Stub45` | 9 | 1 | `alive` | `Pkt45Stub` | `+1 u8[8] unused` (2-insn stub returning `3`) | none (stub) | [I] |
| `0x46` | `MercInteract` | 13 | 0 | `alive` | `Pkt46MercInteract` | `+1 u32 merc_guid, +5 u32 target_guid, +9 u32 target_unit_type` | [hirelings](../../spec-hirelings/overview/), [monsters/ai/machinery](../../spec-monster-ai/machinery/) | [I] |
| `0x47` | `MercMove` | 13 | 0 | `alive` | `Pkt47MercMove` | `+1 u32 merc_guid, +5 u16 x, +7 u8[2] unused, +9 u16 y, +11 u8[2] unused` | [hirelings](../../spec-hirelings/overview/), [monsters/ai/machinery](../../spec-monster-ai/machinery/) | [I] |
| `0x48` | `ActChangeClear` | 1 | 1 | `alive` | `Pkt48ActChangeClear` | (none) | [quests/travel](../../spec-quests/travel/) | [I] |
| `0x49` | `WaypointTravel` | 9 | 0 | `alive` | `Pkt49WaypointTravel` | `+1 u32 waypoint_obj_guid, +5 u16 dest_level_id, +7 u8[2] unused` | [quests/travel](../../spec-quests/travel/) | [C] |
| `0x4A` | `C2S_0x4A_NULL` | 0 | 1 | `none` | `NULL` (`g_SrvPacketTable`) | — (rejected by `g_SrvPacketSizes`) | none (null slot) | [I] |
| `0x4B` | `RequestUnitUpdate` | 9 | 0 | `alive` | `Pkt4BRequestUnitUpdate` | `+1 u32 unit_type, +5 u32 unit_guid` | [sim/frame](../../spec-sim/frame/) | [C] |
| `0x4C` | `TransmogrifyItem` | 5 | 1 | `alive` | `Pkt4CTransmogrifyItem` | `+1 u32 item_guid` | none (dormant `Transmogrify`/`TMogType` item replacement) | [I] |
| `0x4D` | `ClearNpcIntro` | 3 | 0 | `alive` | `Pkt4DClearNpcIntro` | `+1 u16 npc_class_id` | [save/d2s](../../spec-save/d2s/) | [I] |
| `0x4E` | `C2S_0x4E_NULL` | 0 | 1 | `none` | `NULL` (`g_SrvPacketTable`) | — (rejected by `g_SrvPacketSizes`) | none (null slot) | [I] |
| `0x4F` | `InteractButton` | 7 | 1 | `alive` | `Pkt4FButton` | `+1 u16 button_id` (7 B, `0x17` & `0x18` confirmed), `+3 u16 param_hi, +5 u16 param_lo` (big-word swap `[I]`) | [items/trade](../../spec-items/trade/), [items/cube](../../spec-items/cube/), [items/economy](../../spec-items/economy/) | [C] |
| `0x50` | `DropGold` | 9 | 1 | `alive` | `Pkt50DropGold` | `+1 u32 player_guid, +5 u32 gold_amount` | [items/economy](../../spec-items/economy/) | [C] |
| `0x51` | `BindHotkey` | 9 | 0 | `alive` | `Pkt51BindHotkey` | `+1 u16 skill_and_hand, +3 u16 hotkey_slot, +5 u32 owner_item_guid` | [save/d2s](../../spec-save/d2s/) | [C] |
| `0x52` | `Stub52` | 5 | 1 | `alive` | `Pkt52Stub` | `+1 u8[4] unused` (2-insn stub returning `3`) | none (stub) | [I] |
| `0x53` | `WalkToRun` | 1 | 0 | `alive` | `Pkt53WalkToRun` | (none) | [anim/movement](../../spec-anim/movement/) | [I] |
| `0x54` | `RunToWalk` | 1 | 0 | `alive` | `Pkt54RunToWalk` | (none) | [anim/movement](../../spec-anim/movement/) | [I] |
| `0x55` | `C2S_0x55_NULL` | 0 | 1 | `none` | `NULL` (`g_SrvPacketTable`) | — (rejected by `g_SrvPacketSizes`) | none (null slot) | [I] |
| `0x56` | `C2S_0x56_NULL` | 0 | 1 | `none` | `NULL` (`g_SrvPacketTable`) | — (rejected by `g_SrvPacketSizes`) | none (null slot) | [I] |
| `0x57` | `C2S_0x57_NULL` | 0 | 1 | `none` | `NULL` (`g_SrvPacketTable`) | — (rejected by `g_SrvPacketSizes`) | none (null slot) | [I] |
| `0x58` | `QuestLogSeen` | 3 | 0 | `alive` | `Pkt58QuestSeen` | `+1 u16 quest_id` | [quests/progression](../../spec-quests/progression/), [save/d2s](../../spec-save/d2s/) | [C] |
| `0x59` | `AttractTownNpc` | 17 | 0 | `alive` | `Pkt59AttractTownNpc` | `+1 u32 unit_type, +5 u32 unit_guid, +9 u32 x, +13 u32 y` | [monsters/ai/machinery](../../spec-monster-ai/machinery/), [items/vendors](../../spec-items/vendors/) | [C] |
| `0x5A` | `C2S_0x5A_NULL` | 0 | 1 | `none` | `NULL` (`g_SrvPacketTable`) | — (rejected by `g_SrvPacketSizes`) | none (null slot) | [I] |
| `0x5B` | `C2S_0x5B_NULL` | 0 | 1 | `none` | `NULL` (`g_SrvPacketTable`) | — (rejected by `g_SrvPacketSizes`) | none (null slot) | [I] |
| `0x5C` | `C2S_0x5C_NULL` | 0 | 1 | `none` | `NULL` (`g_SrvPacketTable`) | — (rejected by `g_SrvPacketSizes`) | none (null slot) | [I] |
| `0x5D` | `PlayerRelation` | 7 | 0 | `alive` | `Pkt5DPlayerRelation` | `+1 u8 action, +2 u8 toggle, +3 u32 target_player_guid` | [player/party](../../spec-player/party/) | [I] |
| `0x5E` | `PartyButton` | 6 | 0 | `alive` | `Pkt5EPartyButton` | `+1 u8 action, +2 u32 target_player_guid` | [player/party](../../spec-player/party/) | [I] |
| `0x5F` | `UpdatePlayerPos` | 5 | 0 | `alive` | `SrvPkt5FPlayerPos` | `+1 u16 x, +3 u16 y` | [path/search](../../spec-path/search/), [anim/movement](../../spec-anim/movement/) | [I] |
| `0x60` | `SwapWeapons` | 1 | 1 | `alive` | `SwapWeaponsReq` | (none) | [items/inventory](../../spec-items/inventory/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0x61` | `MercEquipOrFeed` | 3 | 1 | `alive` | `Pkt61MercItem` | `+1 u16 merc_body_loc` | [items/use](../../spec-items/use/), [hirelings](../../spec-hirelings/overview/) | [C] |
| `0x62` | `ResurrectMerc` | 5 | 1 | `alive` | `Pkt62ResurrectMerc` | `+1 u32 npc_guid` | [hirelings](../../spec-hirelings/overview/), [items/economy](../../spec-items/economy/) | [I] |
| `0x63` | `ShiftItemToBelt` | 5 | 1 | `alive` | `SrvPacket63Handler` | `+1 u32 item_guid` | [items/inventory](../../spec-items/inventory/) | [C] |
| `0x64` | `C2S_0x64_NULL` | 0 | 0 | `none` | `NULL` (`g_SrvPacketTable`) | — (rejected by `g_SrvPacketSizes`) | none (null slot) | [I] |
| `0x65` | `C2S_0x65_NULL` | 0 | 0 | `none` | `NULL` (`g_SrvPacketTable`) | — (rejected by `g_SrvPacketSizes`) | none (null slot) | [I] |
| `0x66` | `LegacyClientReplyNoop` | var | 0 | `exempt` | `Pkt66Noop` | `+1 u16 payload_len (<=509 else clamped to 0), +3 u8[payload_len] unused` (`3..512` B; 2-insn stub returning `0`) | none (legacy client-reply no-op stub) | [I] |

#### B2. Per-family C2S validation, refusal rules and callee hand-offs

- **Movement and position resync (`0x01..0x04`, `0x53`, `0x54`, `0x5F`).** `0x01` (`WalkXY`, mode `2`) and `0x03` (`RunXY`, mode `3`) require `len == 5` (else `3`) and `!PktPosFar(player, x, y, 50)` via `PktReadXY` (else `1`) before `PlayerModeCmd`; `0x02` (`WalkToUnit`, mode `2`) and `0x04` (`RunToUnit`, mode `3`) require `len == 9` (else `3`), `unit_type <= 5` (else `2`), and same-act target within `PktPosFar(50)` via `PktReadUnit` (else `1`) before `PLAYER_ModeCmdUnit`. `0x53` (`WalkToRun`) and `0x54` (`RunToWalk`) require `len == 1` (else `3`) and flip `dwMode` `2 -> 3` (if `stat 10 stamina != 0`) or `3 -> 2`, else returning `0`. `0x5F` (`PlayerPosSync`, `len == 5` else `3`) returns `0` unless alive, `!PlayerIsBusy`, neutral mode, and `UnitDistance >= 5`; at distance `[15, 45]` without state `0x6C`, `PlrReachTest` either teleports to `(x, y)` (drawing once on `player.seed` in `gameType == 0` when spamming above rate table) or emits `S2C 0x15` reassign, and outside `[15, 45]` issues `PlayerModeCmd`. [I] (`0x01`, `0x03`, `0x04` wire layout & `rc = 0` dispatch `[C]`; refusal arms, `0x02`, `0x53`, `0x54`, `0x5F` `[I]`, `Pkt01WalkXY`, `Pkt53WalkToRun`, `SrvPkt5FPlayerPos`; [anim/movement](../../spec-anim/movement/), [path/search](../../spec-path/search/))
- **Skills, channel cancel, active skill and hotkeys (`0x05..0x12`, `0x3C`, `0x51`).** `0x05`/`0x08` (`LeftSkillXY`/Hold) and `0x0C`/`0x0F` (`RightSkillXY`/Hold) validate `PktReadXY` (`len == 5`, radius `50`) and call `PLRMSG_SkillAtXY` (incrementing stat `328` on non-hold `0x05`/`0x0C`); `0x06`/`0x09` (`walk = 1`), `0x07`/`0x0A` (`walk = 0`), `0x0D`/`0x10` (`walk = 1`), and `0x0E`/`0x11` (`walk = 0`) validate `PktReadUnit` (`len == 9`, `unit_type <= 5`, radius `50`) and call `PLRMSG_SkillAtUnit`. `0x0B` checks `len == 1` (else `3`) and returns `0`; `0x12` checks `len == 1` (else `3`) and clears state `12` (`STATE_Set(player, 12, 0)`). Mode-exempt `0x3C` (`len == 9` else `3`) unpacks `skill_id = u32(pkt+1) & 0x7FFFFFFF` (`< nSkills` and `SKILLS_GetSkillLevel(player, sk, 1) > 0`, else `3`), `is_left = u32(pkt+1) >> 31`, and `+5 u32 owner_item_guid` (`0xFFFFFFFF` innate) for `PlayerSetSkill`. `0x51` (`len == 9` else `3`) unpacks `slot = u16(pkt+3)` (`<= 15`, else `3`), `is_left = (u16(pkt+1) >> 15) & 1`, and `skill_id = u16(pkt+1) & 0x7FFF` (`0x7FFF` clears slot; missing `SkillFindByOwner` returns `2`). [I] (`0x05`, `0x07`, `0x0C`, `0x0F`, `0x3C`, `0x51` wire layout & `rc = 0` `[C]`; refusal arms and remaining skill opcodes `[I]`, `Pkt0BNoop`, `Pkt12ClearInfernoState`, `Pkt3CSelectSkill`, `Pkt51BindHotkey`; [skills/dispatch](../../spec-skills/dispatch/), [save/d2s](../../spec-save/d2s/))
- **NPC interaction, vendor transactions, points and quests (`0x2F..0x38`, `0x3A..0x3B`, `0x3E`, `0x40..0x41`, `0x48..0x49`, `0x4D`, `0x58..0x59`).** `0x2F` (`NpcInit`) and `0x30` (`NpcCancel`) require `len == 9` (else `3`), ignore `+1..4`, hardcode `unit_type = 1` in `GameFindUnit`, and require `MonsterData+0x30 != 0` in the same act (`0x2F` also checking `PktPosFar(10)`, `[I]`; live `rc = 0` `[C]`). `0x31` (`+7..8` unread), `0x32` (`fill_stack = bit 31`, `tab = bits 30..16`, `buy_mode = bits 15..0`), `0x33` (`+11..12` unread), `0x35` (`+9 u16 tab`, `+11..12` unread, `+13 u32 repair_flags` bit `31` repair-all), `0x37` (`PlayerData+0x6C` match), and `0x38` (`NPC_MenuAction`, `PktPosFar(50)`) are `[C]` on wire layout and `rc = 0` (`0x35` bit 31 also, `0x38` also), while `0x34` (`CainIdentify`, `len == 5`), `0x36` (`NpcHireMerc`, `len == 9`, `+7..8` unread), `0x4D` (`ClearNpcIntro`, `npc_class_id < nMonStats`), and refusal branches remain `[I]`. `0x3A` (`SpendStatPoint`, `[C]` single-point `rc = 0`; `[I]` `stat_id < 16` and `count_minus_1 < 100` else `3`, looping `count_minus_1 + 1` spends) and `0x3B` (`SpendSkillPoint`, `[C]` `rc = 0`; `[I]` prereq check) hand off to [player/creation](../../spec-player/creation/). `0x3E` (`ActivateQuestItem`, `len == 5`, `PktPosFar(10)` if unowned -> `QuestsItemUseCode`, `[I]`), `0x40` (`RequestQuestData`, `[C]` 1 B -> `S2C 0x28`/`0x50`/`0x52`), `0x41` (`Resurrect`, dead-only `dwMode == 0x11`, hardcore `(client+0x0A) & 4` disconnect, `[I]`), `0x48` (`ActChangeClear`, `len == 1` -> `PlayerActChangeClear`, `[I]`), `0x49` (`WaypointTravel`, `[C]` 9 B `+7..8` unread, `dest_level_id == 0` close & travel dispatch; `[I]` `10,000` ms `PlayerData+0x94` cooldown & `WaypointTravelCheck`), `0x58` (`QuestLogSeen`, `[C]` `quest_id < 42` sets quest bit `12`; `>= 42 -> 2` `[I]`), and `0x59` (`AttractTownNpc`, `[C]` 17 B `rc = 0`; `[I]` `unit_type <= 5` & radius `50`) hand off to [quests/progression](../../spec-quests/progression/) and [quests/travel](../../spec-quests/travel/).

### C. Server-to-client batching, flushing, framing and two-stage client dispatch

```mermaid
flowchart TD
  b["D2Game S2C builders"] --> q["C1. ClientQueuePacket (EDI = client)<br/>0x208 B batch nodes (cap 0x200 B)"]
  q --> fl["C2. ClientFlushPackets<br/>opt 0x16 + 5000 ms 0x02 + <=3 batches (types 1/2) or all (type 0)"]
  dir["Direct sends: 0x06 + system 0xAF..0xB4"] --> ns["NetSendToClient on g_NetMode"]
  fl --> ns
  ns -->|"local"| lf["C4. CltLoopbackFrame + CltPacketGetSize"]
  ns -->|"remote"| sf["C4. CltStreamFrame + CltPacketGetSize"]
  lf --> gq["g_CltGameQueueHead (0x00..0xAE) / g_CltSysQueueHead (0xAF..0xB4)"]
  sf --> gq
  gq --> s1["C5. Stage 1: CltPacketDispatch<br/>if f2 != NULL: CltUnitQueuePush (26 B stride)<br/>call f0(pkt)"]
  s1 --> s2["C5. Stage 2: CltDeferredUnitDispatch<br/>per-unit tick: f2(unit, slot), zero & reset"]
```

```
C1. ClientQueuePacket(client, pkt: u8[], len: u32):                       [C] live batch packing (2,482 calls, 0 null, 697 batches <= 512 B); [I] 0x208 node internals & >512 B absence of guard
      if client = NULL: return
      batch ← ClientEnsureBatchSpace(client, len)                         ; pops/allocs 0x208 B node when batch.used + len > 0x200 (or > 510 B overflow flush) [I]
      copy pkt[0 ..< len] into batch.payload[batch.used ..< batch.used + len]
      batch.used ← batch.used + len

C2. ClientFlushPackets(client, forceAll: u32):                            [C] unbounded drain in gameType 0 & leave flush (697 batches); [I] steps 1, 2 & 3-batch cap
      if client.state ≠ 4: return
  1   if g_SrvSendPlayerPosFlag ≠ 0: FlushSendPlayerPos16(client)         ; [I] g_SrvSendPlayerPosFlag
  2   if GetTickCount() − client.lastFlushTick ≥ 0x1388 (unsigned):
        SendKeepalive02(client)                                           ; [I] 5000 ms idle → 1-byte 0x02
  3   sentCount: u32 ← 0
      while (batch ← PopCompletedBatch(client)) ≠ NULL:
        NetSendToClient(queue: 1, client.id, batch.payload, batch.used)   ; CltLoopbackFrame locally, Huffman + socket remotely
        client.lastFlushTick ← GetTickCount()                             ; Client+0x1B8
        RecycleBatchNode(client, batch)                                   ; Client+0x1C0
        sentCount ← sentCount + 1
        if forceAll = 0 and game.gameType ∈ {1, 2} and sentCount ≥ 3: break   ; [I] 1,536 B/tick cap in types 1/2

C3. CltPacketGetSize(buf: u8[], avail: u32) → (ok: bool, outSize: i32):   [C] boolean 1 return, 78 fixed + 10 variable cases (3,732 calls, 0 mismatches); [I] 0x16, 0xA6, 0xAE, 0xB3 & false returns
      if avail < 1 or buf[0] ≥ 0xB5: return (false, 0)
      sz: i32 ← g_CltPacketSizes[buf[0]]                                  ; g_CltPacketSizes
      outSize ← sz
      if sz = 0: return (false, 0)                                        ; 37 disabled in-game slots + 0xB1
      if sz > 0: return (true, sz)                                        ; 126 fixed in-game slots + 0xB0, 0xB2, 0xB4
      switch buf[0]:                                                      ; 14-case jump table
        case 0x16: if avail < 13: return (false, sz);  return (true, (i32) u16_le(buf + 1))                 ; [I]
        case 0x26:                                                        ; signed (i32) avail checks!
          if (i32) avail < 10: return (false, sz)
          L0: i32 ← SStrLen(buf + 10);  if (i32) avail < L0 + 11: return (false, sz)
          L1: i32 ← SStrLen(buf + 11 + L0);  total: i32 ← L0 + L1 + 12
          if (i32) avail < total: return (false, sz);  return (true, total)
        case 0x3E: if avail < 2:  return (false, sz);  return (true, (i32) buf[1])
        case 0x5B: if avail < 34: return (false, sz);  return (true, (i32) u16_le(buf + 1))
        case 0x94: if avail < 9:  return (false, sz);  return (true, 3 × ((i32) buf[1] + 2))
        case 0x9C, 0x9D: if avail < 3: return (false, sz);  return (true, (i32) buf[2])
        case 0xA6: if avail < 4:  return (false, sz);  return (true, (i32) u16_le(buf + 2))                 ; [I]
        case 0xA8, 0xAA: if avail < 7: return (false, sz);  return (true, (i32) buf[6])
        case 0xAC: if avail < 13: return (false, sz);  return (true, (i32) buf[12])
        case 0xAE:                                                        ; [I]
          if avail < 3: return (false, sz)
          pay: u16 ← u16_le(buf + 1);  if pay > 0x01FD: pay ← 0
          return (true, (i32) pay + 3)
        case 0xAF: if avail < 2:  return (false, sz);  return (true, buf[1] = 0 ? 2 : (i32) buf[1] + 1)
        case 0xB3: if avail < 8:  return (false, sz);  return (true, (i32) buf[1] + 7)                      ; [I]

C4. CltLoopbackFrame / CltStreamFrame(buf: u8[], avail: u32):             [C] CltLoopbackFrame (701 batches); [I] CltStreamFrame & >516 B rejection
      pos: u32 ← 0
      while pos < avail:
        (ok, sz) ← CltPacketGetSize(buf + pos, avail − pos)
        if not ok or sz > 0x0204 or (u32) sz > avail − pos: break         ; stream waits for more bytes or rejects > 516 B [I]
        node ← AllocCltQueueNode(buf[pos ..< pos + sz], (u32) sz, GetTickCount())   ; 0x210 B node
        if buf[pos] < 0xAF: AppendFIFO(g_CltGameQueueHead, node)          ; g_CltGameQueueHead
        else:               AppendFIFO(g_CltSysQueueHead, node)           ; g_CltSysQueueHead (0xAF..0xB4)
        pos ← pos + (u32) sz

C5. CltPacketDispatch(batchBuf: u8[], batchLen: u32) & CltDeferredUnitDispatch(unit):   [C] 2,562 Stage-1 CPD & 469/469 Stage-2 CDU dispatches; [I] missing-unit drop & fatal asserts
      ; Stage 1 — per popped g_CltGameQueueHead node:
      pkt ← batchBuf;  rem ← batchLen
      while rem > 0:
        (ok, sz) ← CltPacketGetSize(pkt, rem)
        op: u8 ← pkt[0];  row ← g_ClientPktHandlers[op]                   ; g_ClientPktHandlers
        assert ok and op < 0xAF and (row.size = −1 or (u16) sz = row.size)
        if row.f2 ≠ NULL:
          if 0x67 ≤ op ≤ 0x6D: (uType, uGuid) ← (1, u32_le(pkt + 1))
          else:                (uType, uGuid) ← (pkt[1], u32_le(pkt + 2))
          u ← ClientFindUnit(uGuid, uType)
          if u ≠ NULL: CltUnitQueuePush(u, pkt, (u16) sz)                 ; stride 26 B
        ; vestigial 4-case pre-switch on {0x0D, 0x18, 0x95, 0x96} writes unread locals
        if row.f0 ≠ NULL: row.f0(pkt)
        g_LastCltOpcode ← op
        pkt ← pkt + (u16) sz;  rem ← rem − (u16) sz

      ; Stage 2 — per active client unit tick:
      for i in 0 ..< unit.pktQueue.count:
        slot ← unit.pktQueue.buf + 26 × i
        (ok, sz) ← CltPacketGetSize(slot, 26)
        row ← g_ClientPktHandlers[slot[0]]
        row.f2(unit, slot)
      ZeroMemory(unit.pktQueue.buf, 26 × unit.pktQueue.count)
      unit.pktQueue.count ← 0
```

- C2. [I] **Local-server vs open-server S2C symmetry (open question).** Both `ClientMainFrame`
  (modes `0`/`1`) and `OpenServerThread` run `SrvDrainMessages -> ServerGamesFrame(1) -> ServerGamesFlush`;
  zero S2C builders exist in `D2Client`, and no in-game S2C opcode (`0x00..0xAE`) is gated on `Game+0x6A` (`gameType`).
  Only pre-game/system `.d2s` stream `0xB3` (`SendSaveStreamB3`, sent in types
  `1`/`2` while type `0` saves to disk directly) and `ClientFlushPackets`'s `3`-batch per-flush limit branch on `gameType`.
- C2a. [C] **Post-final-flush `0x7A` on client leave.** During `SrvLeaveGame` (`6103-combat_exit` frame `1412`), the server queues `0x05` (1 B) and `0x06` (1 B), sends direct `0xB0` (1 B), flushes `05 06`
  via `ClientFlushPackets`, and *after* that final flush destroys the player's active mercenary pet
  (-> `SendSummonChange7A`), leaving one 13-byte `0x7A` packet unflushed in
  `client`'s batch node when `client` is freed (`2,563` queued packets vs `2,562` `CPD` dispatches).
- C3. [I] **`0x94` 9-byte sizer threshold vs 6-byte 0-skill packet.** `CltPacketGetSize` requires
  `avail >= 9` on `0x94` before returning `3 × (buf[1] + 2)`, even though `count == 0` is `6` bytes; a 0-skill `0x94`
  alone at the end of a buffer with `< 3` trailing bytes waits in `CltStreamFrame` or halts `CltLoopbackFrame`.


### D. Complete S2C message catalogue (0x00..0xAE, 175 slots)

Across the `175` in-game slots `0x00..0xAE` (`g_ClientPktHandlers`, `g_CltPacketSizes`, `127` distinct client handlers = `107` `f0` + `20` disjoint `f2`, and `120` distinct `D2Game` builders across `128` opcodes):
- **`37` sizer-disabled slots (`Len = 0`, `Stage = disabled`):** `35` `{CltPktNoop, 0, NULL}` rows (three of which — `0x83`, `0x84`, `0x88` — retain uncalled `D2Game` builders `SendDisabled83`, `SendDisabled84`, `SendDisabled88`) plus `2` table-discrepancy rows (`0x17` `{CltPktNoop, -1, CltPkt17Unreachable}` omitted from `CltPacketGetSize`'s switch, and `0x80` `{NULL, 4, NULL}`). [C] table values (`verify-s2c`); [I] uncalled builders & `0x17` unreachable handler (`CltPkt17Unreachable`).
- **`138` framing-enabled slots (`126` fixed lengths in `1..103` + `12` `var` = `-1`, agreeing `138/138` with `g_ClientPktHandlers[op].size` `[C]`, `g_CltPacketSizes`, `g_ClientPktHandlers`):**
  - `121` active server-sent opcodes: `106` `immediate` (`f0`), `14` `deferred_unit` (`f2`: `0x0C..0x10`, `0x4C..0x4D`, `0x67..0x6D`, all with `f0 = CltPktNoop`), and `1` `noop` (`0x00`, `f0 = CltPktNoop`);
  - `13` client no-op `ret` stubs (`0` server builders `[I]`): `8` `noop` (`0x12..0x14`, `0x24..0x25`, `0x45`, `0x54`, `0x66`) and `5` 1-byte `deferred_unit` (`0x6E..0x72`).

| Op | Name | Len | Stage | Server builder(s) | Client handler | Wire fields after `u8 op` (little-endian) | Send condition | Owning spec | Tag |
|---|---|---:|---|---|---|---|---|---|---|
| `0x00` | `GameLoading` | 1 | `noop` | `SendBytePacket` | `f0`: `CltPktNoop` | (none) | Join init after `0x01`, and `34 - pkt_len` trailing zero bytes queued by `0x3E` | [sim/frame](../../spec-sim/frame/) | [C] |
| `0x01` | `GameFlags` | 8 | `immediate` | `SendGameFlags01` | `f0`: `CltPkt01GameFlags` | `+1 u8 difficulty`, `+2 u32 arena_flags`, `+6 u8 is_expansion`, `+7 u8 is_ladder` | Client join/enter game | [player/creation](../../spec-player/creation/), [sim/frame](../../spec-sim/frame/) | [C] |
| `0x02` | `LoadSuccessful` | 1 | `immediate` | `SendBytePacket`, `SendKeepalive02` (`[I]`) | `f0`: `CltPkt02LoadDone` | (none) | Join load completion and `>= 5000` ms flush keepalive | [sim/frame](../../spec-sim/frame/) | [C] |
| `0x03` | `LoadAct` | 12 | `immediate` | `SendLoadAct03` | `f0`: `PktLoadAct` | `+1 u8 act`, `+2 u32 map_seed`, `+6 u16 town_level_id`, `+8 u32 act_misc_seed` | Act DRLG attach on join and act transition (dispatch to `ClientActLoad` `[C]`) | [rng/seeds](../../spec-rng/seeds/), [drlg/lifecycle](../../spec-drlg/lifecycle/), [quests/travel](../../spec-quests/travel/) | [C] |
| `0x04` | `LoadComplete` | 1 | `immediate` | `SendBytePacket` | `f0`: `CltPkt04LoadActDone` | (none) | `ClientsRoomSync` when initial act room load completes | [drlg/lifecycle](../../spec-drlg/lifecycle/), [sim/frame](../../spec-sim/frame/) | [C] |
| `0x05` | `UnloadComplete` | 1 | `immediate` | `SendBytePacket` | `f0`: `CltPkt05UnloadDone` | (none) | Act change (`PlayerChangeAct`) and client leave/disconnect | [drlg/lifecycle](../../spec-drlg/lifecycle/), [quests/travel](../../spec-quests/travel/) | [C] |
| `0x06` | `GameExitSuccess` | 1 | `immediate` | `SendDirectExit06` (`[I]`), `SendBytePacket` | `f0`: `CltPkt06GameExit` | (none) | Client leave teardown (after optional `0xB3` save stream) or direct disconnect | [sim/frame](../../spec-sim/frame/), [save/d2s](../../spec-save/d2s/) | [C] |
| `0x07` | `MapRevealRoom` | 6 | `immediate` | `SendRoomLoad07` | `f0`: `CltPkt07MapAdd` | `+1 u16 room_x`, `+3 u16 room_y`, `+5 u8 level_id` | `RoomClientEnter` when a DRLG room enters client's near-room window | [drlg/lifecycle](../../spec-drlg/lifecycle/) | [C] |
| `0x08` | `MapHideRoom` | 6 | `immediate` | `SendRoomUnload08` | `f0`: `CltPkt08MapRemove` | `+1 u16 room_x`, `+3 u16 room_y`, `+5 u8 level_id` | `RoomClientLeave` when a DRLG room leaves client's near-room window | [drlg/lifecycle](../../spec-drlg/lifecycle/) | [C] |
| `0x09` | `AssignLevelWarp` | 11 | `immediate` | `SendAssignWarp09` | `f0`: `CltPkt09AssignWarp` | `+1 u8 unit_type`, `+2 u32 warp_guid`, `+6 u8 warp_id`, `+7 u16 x`, `+9 u16 y` | Room unit sync / `RoomClientEnter` for type-5 warp units in near rooms | [drlg/warps](../../spec-drlg/warps/), [drlg/lifecycle](../../spec-drlg/lifecycle/) | [I] |
| `0x0A` | `RemoveGroundUnit` | 6 | `immediate` | `ClientSendUnitPacket6`, `ClientSendRoomRemovals` | `f0`: `CltPkt0ARemoveUnit` | `+1 u8 unit_type`, `+2 u32 unit_guid` | `ClientsRoomSync` -> `ClientSendRoomRemovals` per room removal note and explicit unit removal (type `3` skipped) | [drlg/lifecycle](../../spec-drlg/lifecycle/), [sim/frame](../../spec-sim/frame/) | [C] |
| `0x0B` | `GameHandshake` | 6 | `immediate` | `SendUnitPacket6` | `f0`: `CltPkt0BHandshake` | `+1 u8 unit_type`, `+2 u32 unit_guid` | `ClientAddPlayerToGame` (->) binding client's player unit | [player/creation](../../spec-player/creation/), [sim/frame](../../spec-sim/frame/) | [C] |
| `0x0C` | `NpcGetHit` | 9 | `deferred_unit` | `SendNpcHit0C` | `f2`: `CltPkt0CNpcHit` (`f0`: `CltPktNoop`) | `+1 u8 unit_type`, `+2 u32 unit_guid`, `+6 u8 anim_mode`, `+7 u8 hit_class`, `+8 u8 life_and_flag` | Monster hit-recovery / knockback / death mode broadcast | [combat/damage](../../spec-combat/damage/), [monsters/stats](../../spec-monsters/stats/), [anim/timing](../../spec-anim/timing/) | [C] |
| `0x0E` | `SetObjectState` | 12 | `deferred_unit` | `SendObjectState0E` | `f2`: `CltPkt0EObjectState` (`f0`: `CltPktNoop`) | `+1 u8 unit_type`, `+2 u32 object_guid`, `+6 u8 cmd_kind`, `+7 u8 portal_or_back_flag`, `+8 u32 target_mode` | Object mode change / door / chest / shrine operation | [objects](../../spec-objects/overview/), [drlg/collision](../../spec-drlg/collision/) | [C] |
| `0x0F` | `PlayerMove` | 16 | `deferred_unit` | `SendPlayerMove0F` | `f2`: `CltPkt0FPlayerMove` (`f0`: `CltPktNoop`) | `+1 u8 unit_type`, `+2 u32 player_guid`, `+6 u8 move_mode`, `+7 u16 target_x`, `+9 u16 target_y`, `+11 u8 unused_11`, `+12 u16 cur_x`, `+14 u16 cur_y` | Player walk/run ground-target broadcast (`PlayerModeCmd`) | [anim/movement](../../spec-anim/movement/), [path/search](../../spec-path/search/) | [I] |
| `0x10` | `PlayerMoveToTarget` | 16 | `deferred_unit` | `SendPlayerToTarget10` | `f2`: `CltPkt10PlayerToTarget` (`f0`: `CltPktNoop`) | `+1 u8 unit_type`, `+2 u32 player_guid`, `+6 u8 move_mode`, `+7 u8 target_type`, `+8 u32 target_guid`, `+12 u16 cur_x`, `+14 u16 cur_y` | Player walk/run unit-target pursuit broadcast (`PLAYER_ModeCmdUnit`) | [anim/movement](../../spec-anim/movement/), [path/search](../../spec-path/search/) | [I] |
| `0x11` | `ReportKill` | 8 | `immediate` | `SendReportKill11` | `f0`: `CltPkt11ReportKill` | `+1 u8 unit_type`, `+2 u32 unit_guid`, `+6 u16 anim_mode` | Unit death/corpse mode report to nearby clients | [combat/damage](../../spec-combat/damage/), [anim/timing](../../spec-anim/timing/) | [C] |
| `0x12` | `S2C_0x12_ClientNoop` | 26 | `noop` | none (`0` builders) | `f0`: `CltPkt12Noop` | `+1 u8[25] unused_1` | Never sent (`0` server builders in `Game.exe`; client no-op `ret` stub) | none (client stub) | [I] |
| `0x13` | `S2C_0x13_ClientNoop` | 14 | `noop` | none (`0` builders) | `f0`: `CltPkt13Noop` | `+1 u8[13] unused_1` | Never sent (`0` server builders in `Game.exe`; client no-op `ret` stub) | none (client stub) | [I] |
| `0x14` | `S2C_0x14_ClientNoop` | 18 | `noop` | none (`0` builders) | `f0`: `CltPkt14Noop` | `+1 u8[17] unused_1` | Never sent (`0` server builders in `Game.exe`; client no-op `ret` stub) | none (client stub) | [I] |
| `0x15` | `ReassignUnit` | 11 | `immediate` | `SendReassign15` | `f0`: `CltPkt15Reassign` | `+1 u8 unit_type`, `+2 u32 unit_guid`, `+6 u16 x`, `+8 u16 y`, `+10 u8 snap_mode` | Teleport, warp, knockback, town respawn, or failed C2S `0x5F` reach test | [anim/movement](../../spec-anim/movement/), [path/search](../../spec-path/search/), [quests/travel](../../spec-quests/travel/) | [C] |
| `0x16` | `MultipleUnitCoords` | var | `immediate` | `SendUnitsCoords16`, `FlushSendPlayerPos16` | `f0`: `CltPkt16UnitsCoords` | `+1 u16 pkt_len`, `+3 u8 count`, `+4 u8[...] entries_raw`, `u8[...] trailing_pad` (unread on client) | `ClientFlushPackets` -> -> only when `g_SrvSendPlayerPosFlag` (`PlayerPos` reg key) `!= 0` and `count > 0` | [sim/frame](../../spec-sim/frame/), [anim/movement](../../spec-anim/movement/) | [I] |
| `0x17` | `S2C_0x17_DISABLED` | 0 | `disabled` | none (`0` builders) | `f2`: `CltPkt17Unreachable` (`f0`: `CltPktNoop`) | — (`g_CltPacketSizes[0x17] == 0`, `g_ClientPktHandlers[0x17].size == -1`, omitted from `CltPacketGetSize` switch) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x18` | `PlayerLifeManaStamBits` | 15 | `immediate` | `SendLifeManaStam18` | `f0`: `CltPkt18LifeManaStam` | `+1 u8[14] packed_bits` | Per-frame player stat/position sync when life/mana/stamina/regen and position all require full 15 B update | [stats/aggregate](../../spec-stats/aggregate/), [anim/movement](../../spec-anim/movement/), [sim/frame](../../spec-sim/frame/) | [C] |
| `0x19` | `GoldToInvByte` | 2 | `immediate` | `SendByteOrGoldStat` | `f0`: `CltPkt191FPlayerStat` | `+1 u8 gold_delta` | Inventory gold (stat `14`) positive delta `< 256` | [items/economy](../../spec-items/economy/), [stats/aggregate](../../spec-stats/aggregate/) | [I] |
| `0x1A` | `AddExpByte` | 2 | `immediate` | `SendExpGain1A1C` | `f0`: `CltPkt191FPlayerStat` | `+1 u8 exp_delta` | Player experience (stat `13`) positive delta `< 256` | [player/creation](../../spec-player/creation/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0x1B` | `AddExpWord` | 3 | `immediate` | `SendExpGain1A1C` | `f0`: `CltPkt191FPlayerStat` | `+1 u16 exp_delta` | Player experience (stat `13`) positive delta `256..65535` | [player/creation](../../spec-player/creation/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0x1C` | `SetExpDword` | 5 | `immediate` | `SendExpGain1A1C` | `f0`: `CltPkt191FPlayerStat` | `+1 u32 experience` | Player experience (stat `13`) full set when delta `>= 65536`, `< 0` (death loss), or initial sync | [player/creation](../../spec-player/creation/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0x1D` | `BaseAttributeByte` | 3 | `immediate` | `SendBaseAttr1D1F`, `SendByteOrGoldStat` (`[I]`) | `f0`: `CltPkt191FPlayerStat` | `+1 u8 stat_id`, `+2 u8 value` | Local player base stat sync when unsigned value `< 256` | [stats/aggregate](../../spec-stats/aggregate/), [player/creation](../../spec-player/creation/) | [C] |
| `0x1E` | `BaseAttributeWord` | 4 | `immediate` | `SendBaseAttr1D1F`, `SendByteOrGoldStat` (`[I]`) | `f0`: `CltPkt191FPlayerStat` | `+1 u8 stat_id`, `+2 u16 value` | Local player base stat sync when unsigned value `256..65535` | [stats/aggregate](../../spec-stats/aggregate/), [player/creation](../../spec-player/creation/) | [C] |
| `0x1F` | `BaseAttributeDword` | 6 | `immediate` | `SendBaseAttr1D1F`, `SendByteOrGoldStat` | `f0`: `CltPkt191FPlayerStat` | `+1 u8 stat_id`, `+2 u32 value` | Local player base stat sync when value `>= 65536` or negative, and bank/inv gold full sync | [stats/aggregate](../../spec-stats/aggregate/), [player/creation](../../spec-player/creation/), [items/economy](../../spec-items/economy/) | [C] |
| `0x20` | `PlayerAttributeNotification` | 10 | `immediate` | `SendPlayerAttrDelta20` | `f0`: `CltPkt20AttrDelta` | `+1 u32 player_guid`, `+5 u8 stat_id`, `+6 u32 value` | Player attribute / level-up (stat `12`) broadcast to near-room clients | [stats/aggregate](../../spec-stats/aggregate/), [player/creation](../../spec-player/creation/) | [I] |
| `0x21` | `UpdateUnitSkill` | 12 | `immediate` | `SendUnitSkill21` | `f0`: `CltPkt21UnitSkill` | `+1 u8 unit_type`, `+2 u8 grant_flag`, `+3 u32 unit_guid`, `+7 u16 skill_id`, `+9 u8 base_level`, `+10 u8 unused_bonus` (unread on client), `+11 u8[1] uninit_11` (unread on client) | Single skill level grant or update on unit | [skills/dispatch](../../spec-skills/dispatch/), [player/creation](../../spec-player/creation/) | [C] |
| `0x22` | `UpdatePlayerItemSkillCount` | 12 | `immediate` | `SendItemSkillCount22` | `f0`: `CltPkt22ItemSkillCount` | `+1 u8 unit_type` (unread on client), `+2 u8[1] uninit_2` (unread on client), `+3 u32 player_guid`, `+7 u16 skill_id`, `+9 u8 amount`, `+10 u8[1] uninit_10` (unread on client), `+11 u8 skip_flag` | Item-provided / tome / scroll skill quantity change on player | [items/use](../../spec-items/use/), [skills/dispatch](../../spec-skills/dispatch/) | [C] |
| `0x23` | `AssignActiveSkill` | 13 | `immediate` | `SendSetSkill23` | `f0`: `CltPkt23SetSkill` | `+1 u8 unit_type` (unread on client), `+2 u32 player_guid`, `+6 u8 is_left`, `+7 u16 skill_id`, `+9 u32 owner_item_guid` | Active left/right hand skill selection on join, C2S `0x3C`, weapon swap, or equip | [skills/dispatch](../../spec-skills/dispatch/), [player/creation](../../spec-player/creation/) | [C] |
| `0x24` | `S2C_0x24_ClientNoop` | 90 | `noop` | none (`0` builders) | `f0`: `CltPktNoop` | `+1 u8[89] unused_1` | Never sent (`0` server builders in `Game.exe`; client no-op `ret` stub) | none (client stub) | [I] |
| `0x25` | `S2C_0x25_ClientNoop` | 90 | `noop` | none (`0` builders) | `f0`: `CltPktNoop` | `+1 u8[89] unused_1` | Never sent (`0` server builders in `Game.exe`; client no-op `ret` stub) | none (client stub) | [I] |
| `0x26` | `ChatMessage` | var | `immediate` | `SendChatMsg26` | `f0`: `CltPkt26ChatMsg` | `+1 u8 chat_kind`, `+2 u8 lang_id`, `+3 u8 unit_type`, `+4 u32 unit_guid`, `+8 u8 color`, `+9 u8 sub_type`, `+10 zstr sender_name`, `zstr message` | C2S `0x15` room chat / whisper / echo and C2S `0x14` overhead bubble broadcast | [sim/frame](../../spec-sim/frame/) | [C] |
| `0x27` | `NpcSpeechInfo` | 40 | `immediate` | `SendNpcInfo27` | `f0`: `CltPkt27NpcInfo` | `+1 u8 unit_type`, `+2 u32 unit_guid`, `+6 u8 count`, `+7 u8 unused_7` (unread on client), `+8 u8[32] entries` | NPC dialogue greeting / quest speech menu or monster countdown overhead | [quests/progression](../../spec-quests/progression/) | [C] |
| `0x28` | `UpdateQuestInfo` | 103 | `immediate` | `SendQuestRecord` | `f0`: `CltPkt28NpcQuestRecord` | `+1 u8 sync_kind`, `+2 u32 npc_guid`, `+6 u8 timer_ticks`, `+7 u8[96] quest_flags` | NPC interaction quest sync, C2S `0x40` quest request, and quest state transitions | [quests/progression](../../spec-quests/progression/), [save/d2s](../../spec-save/d2s/) | [C] |
| `0x29` | `UpdateGameQuestLog` | 97 | `immediate` | `SendGameQuestInfo29` | `f0`: `CltPkt29GameQuestInfo` | `+1 u8[96] game_quest_flags` | Initial game-level quest history sync on join | [quests/progression](../../spec-quests/progression/) | [C] |
| `0x2A` | `NpcTransactionResult` | 15 | `immediate` | `SendNpcTransact2A` | `f0`: `CltPkt2ANpcTransact` | `+1 u8 trade_type`, `+2 u8 result_code`, `+3 u8[4] uninit_3` (unread on client), `+7 u32 npc_guid`, `+11 u32 player_gold` | Completion or refusal of vendor buy, sell, repair, Cain identify, gamble, or merc hire/resurrect (`16` callers) | [items/vendors](../../spec-items/vendors/), [items/economy](../../spec-items/economy/), [hirelings](../../spec-hirelings/overview/) | [C] |
| `0x2B` | `S2C_0x2B_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x2C` | `PlayUnitSound` | 8 | `immediate` | `SendPlaySound2C` | `f0`: `CltPkt2CPlaySound` | `+1 u8 unit_type`, `+2 u32 unit_guid`, `+6 u16 sound_id` | Server-triggered unit voice/quest sound (->) | none (audio UI out of scope) | [C] |
| `0x2D` | `S2C_0x2D_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x2E` | `S2C_0x2E_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x2F` | `S2C_0x2F_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x30` | `S2C_0x30_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x31` | `S2C_0x31_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x32` | `S2C_0x32_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x33` | `S2C_0x33_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x34` | `S2C_0x34_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x35` | `S2C_0x35_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x36` | `S2C_0x36_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x37` | `S2C_0x37_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x38` | `S2C_0x38_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x39` | `S2C_0x39_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x3A` | `S2C_0x3A_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x3B` | `S2C_0x3B_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x3C` | `S2C_0x3C_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x3D` | `S2C_0x3D_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x3E` | `UpdateItemStat` | var | `immediate` | `SendItemStat3E` | `f0`: `CltPkt3EItemStat` | `+1 u8 pkt_len`, `+2 u8[...] bitstream` | Single item stat mutation (stack quantity, durability, charges) queued to owner client (padded to 34 B) | [items/inventory](../../spec-items/inventory/), [items/use](../../spec-items/use/), [items/economy](../../spec-items/economy/) | [C] |
| `0x3F` | `UseStackableItem` | 8 | `immediate` | `SendUseStackable3F` | `f0`: `CltPkt3FUseStackable` | `+1 u8 cursor_spell_icon`, `+2 u32 item_guid`, `+6 u16 skill_id` | Targetable scroll/tome identify or dormant transmogrify cursor spell arm/cancel | [items/use](../../spec-items/use/) | [C] |
| `0x40` | `SetItemFlagsLegacy` | 13 | `immediate` | `SendItemFlags40` (uncalled) | `f0`: `CltPkt40ItemFlags` | `+1 u32 item_guid`, `+5 u32 flags_mask`, `+9 u32 set_flag` | Never sent in 1.14d (`0` callers/xrefs; superseded by `0x7D`) | [items/inventory](../../spec-items/inventory/) | [I] |
| `0x41` | `S2C_0x41_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x42` | `ClearCursor` | 6 | `immediate` | `SendClearCursor42` | `f0`: `CltPkt42ClearCursor` | `+1 u8 unit_type`, `+2 u32 unit_guid` | Server clears/consumes player cursor item | [items/inventory](../../spec-items/inventory/), [items/trade](../../spec-items/trade/) | [C] |
| `0x43` | `S2C_0x43_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x44` | `S2C_0x44_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x45` | `S2C_0x45_ClientNoop` | 13 | `noop` | none (`0` builders) | `f0`: `CltPkt45Noop` | `+1 u8[12] unused_1` | Never sent (`0` server builders in `Game.exe`; client no-op `ret` stub) | none (client stub) | [I] |
| `0x46` | `S2C_0x46_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x47` | `Relator1` | 11 | `immediate` | `SendRelator1_47` | `f0`: `CltPkt47Relator1` | `+1 u8 unit_type`, `+2 u8[1] zero_2` (unread on client), `+3 u32 unit_guid`, `+7 u8[4] zero_7` (unread on client) | Unit inventory/equipment relator refresh | [stats/aggregate](../../spec-stats/aggregate/), [items/inventory](../../spec-items/inventory/) | [C] |
| `0x48` | `Relator2` | 11 | `immediate` | `SendRelator2_48` | `f0`: `CltPkt48Relator2` | `+1 u8 unit_type`, `+2 u8 param_flag` (unread on client), `+3 u32 unit_guid`, `+7 u8[4] zero_7` (unread on client) | Parameterized unit relator refresh | [stats/aggregate](../../spec-stats/aggregate/), [items/inventory](../../spec-items/inventory/) | [C] |
| `0x49` | `S2C_0x49_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x4A` | `S2C_0x4A_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x4B` | `S2C_0x4B_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x4C` | `UnitSkillOnTarget` | 16 | `deferred_unit` | `SendSkillCastUnit4C99` | `f2`: `CltPkt4CSkillCastUnit` (`f0`: `CltPktNoop`) | `+1 u8 unit_type`, `+2 u32 caster_guid`, `+6 u16 skill_id`, `+8 u8 skill_level`, `+9 u8 target_type`, `+10 u32 target_guid`, `+14 u16 flags_or_zero` (unread on client) | Unit skill cast on target unit when `triggered == 0` | [skills/dispatch](../../spec-skills/dispatch/), [anim/timing](../../spec-anim/timing/) | [C] |
| `0x4D` | `UnitCastSkillXY` | 17 | `deferred_unit` | `SendSkillCastXY4D9A`, `SendSkillCastUnit4C99` (`[I]`) | `f2`: `CltPkt4DSkillCastXY` (`f0`: `CltPktNoop`) | `+1 u8 unit_type`, `+2 u32 caster_guid`, `+6 u32 skill_id`, `+10 u8 skill_level`, `+11 u16 x`, `+13 u16 y`, `+15 u16 flags_or_zero` (unread on client) | Unit skill cast at `(x, y)` when `triggered == 0` (or with null target) | [skills/dispatch](../../spec-skills/dispatch/), [anim/timing](../../spec-anim/timing/) | [C] |
| `0x4E` | `MercForHire` | 7 | `immediate` | `SendMercForHire4E` | `f0`: `CltPkt4EMercForHire` | `+1 u16 merc_slot_id`, `+3 u32 merc_seed` | Hireling vendor roster entry stream during C2S `0x38` hire menu (->) | [hirelings](../../spec-hirelings/overview/) | [I] |
| `0x4F` | `MercForHireListStart` | 1 | `immediate` | `SendBytePacket` | `f0`: `CltPkt4FMercListDone` | (none) | Hireling vendor roster reset header before `0x4E` loop for NPC classes `150`, `198`, `252`, `515` | [hirelings](../../spec-hirelings/overview/) | [I] |
| `0x50` | `QuestMessage` | 15 | `immediate` | `SendQuestMessage50` | `f0`: `CltPkt50QuestMsg` | `+1 u16 msg_type`, `+3 u16 arg0`, `+5 u16 arg1`, `+7 u16 arg2`, `+9 u16 arg3`, `+11 u16 arg4`, `+13 u16 arg5` | Quest progress/counter update (`6` quest callbacks + C2S `0x40`) | [quests/progression](../../spec-quests/progression/) | [C] |
| `0x51` | `AssignObject` | 14 | `immediate` | `SendAssignObject51` | `f0`: `CltPkt51AssignObject` | `+1 u8 unit_type`, `+2 u32 object_guid`, `+6 u16 object_class_id`, `+8 u16 x`, `+10 u16 y`, `+12 u8 object_mode`, `+13 u8 interact_type` | Room unit sync / object creation for type-2 world objects in near rooms | [objects](../../spec-objects/overview/), [drlg/lifecycle](../../spec-drlg/lifecycle/), [quests/travel](../../spec-quests/travel/) | [C] |
| `0x52` | `QuestLogInfo` | 42 | `immediate` | `SendQuestLogInfo52` | `f0`: `CltPkt52QuestLog` | `+1 u8[41] quest_log_bytes` | C2S `0x40` quest-log open (`QUESTS_SendPlayerQuestInfo` ->) | [quests/progression](../../spec-quests/progression/) | [C] |
| `0x53` | `ActLightClock` | 10 | `immediate` | `ClientSendActClock` | `f0`: `CltPkt53ActClock` | `+1 u32 period_index`, `+5 u32 tick_in_period`, `+9 u8 eclipse_flag` | `ActsClockPass` on act light period change, eclipse transition, and act entry | [sim/frame](../../spec-sim/frame/), [quests/progression](../../spec-quests/progression/) | [C] |
| `0x54` | `S2C_0x54_ClientNoop` | 3 | `noop` | none (`0` builders) | `f0`: `CltPkt54Noop` | `+1 u8[2] unused_1` | Never sent (`0` server builders in `Game.exe`; client no-op `ret` stub) | none (client stub) | [I] |
| `0x55` | `S2C_0x55_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x56` | `S2C_0x56_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x57` | `MonsterUniqueEnchants` | 14 | `immediate` | `SendUniqueEnchants57` | `f0`: `CltPkt57UniqueEnchants` | `+1 u32 mon_guid`, `+5 u8 mon_flag_type`, `+6 u16 name_seed`, `+8 u8 umod_0`, `+9 u8 umod_1`, `+10 u16 umod_2`, `+12 u16 minion_or_champ_flag` | Boss/unique monster enchant sync in near rooms | [monsters/special](../../spec-monsters/special/) | [I] |
| `0x58` | `OpenUiPanel` | 7 | `immediate` | `SendOpenUi58` | `f0`: `CltPkt58OpenUi` | `+1 u32 target_guid`, `+5 u8 ui_id`, `+6 u8 param` | Open stash, Horadric Cube, Charsi imbue, Larzuk socket, Anya personalize, or orifice UI (`14` callers) | [items/cube](../../spec-items/cube/), [items/vendors](../../spec-items/vendors/), [items/quality](../../spec-items/quality/), [items/sockets-runewords](../../spec-items/sockets-runewords/), [objects](../../spec-objects/overview/) | [I] |
| `0x59` | `AssignPlayer` | 26 | `immediate` | `SendAssignPlayer59` | `f0`: `CltPkt59AssignPlayer` | `+1 u32 player_guid`, `+5 u8 char_class`, `+6 u8[16] char_name`, `+22 u16 x`, `+24 u16 y` | Assign local or remote player unit into client world on join or near-room entry | [player/creation](../../spec-player/creation/), [drlg/lifecycle](../../spec-drlg/lifecycle/) | [C] |
| `0x5A` | `EventMessage` | 40 | `immediate` | `SendEvent5A` | `f0`: `CltPkt5AEventMsg` | `+1 u8 event_type`, `+2 u8 color`, `+3 u32 arg`, `+7 u8 arg_type`, `+8 u8[16] name1`, `+24 u8[16] name2` | Join/drop/hostility/party/squelch/trade/quest event banners (trade sends logged) | [player/party](../../spec-player/party/), [items/trade](../../spec-items/trade/), [quests/progression](../../spec-quests/progression/) | [C] |
| `0x5B` | `PlayerInGame` | var | `immediate` | `SendPlayerInGame5B` | `f0`: `CltPkt5BPlayerInGame` | `+1 u16 pkt_len`, `+3 u32 player_guid`, `+7 u8 char_class`, `+8 u8[16] char_name_fixed`, `+24 u16 char_level`, `+26 u16 party_id`, `+28 u16 unused_28`, `+30 u16 unused_30`, `+32 u16 guild_flags`, `+34 zstr guild_tag_zstr`, `zstr guild_name_zstr` | Player join broadcast and existing-roster dump to joining client | [player/party](../../spec-player/party/), [player/creation](../../spec-player/creation/) | [C] |
| `0x5C` | `PlayerLeftGame` | 5 | `immediate` | `SendPlayerLeft5C` | `f0`: `CltPkt5CPlayerLeft` | `+1 u32 player_guid` | Player leave/disconnect broadcast to remaining clients | [player/party](../../spec-player/party/) | [I] |
| `0x5D` | `QuestItemState` | 6 | `immediate` | `SendQuestStatus5D` | `f0`: `CltPkt5DQuestStatus` | `+1 u8 quest_id`, `+2 u8 alert_flags`, `+3 u8 filter_status`, `+4 u16 extra_count` | Quest state filter / remaining-monster counter / quest icon update (`18` quest callers ->) | [quests/progression](../../spec-quests/progression/) | [I] |
| `0x5E` | `GameQuestAvailability` | 38 | `immediate` | `SendGameQuestAvail5E` | `f0`: `CltPkt5EGameQuestAvail` | `+1 u8[37] quest_avail_bytes` | Join quest availability summary (->) | [quests/progression](../../spec-quests/progression/) | [C] |
| `0x5F` | `PlayerClear` | 5 | `immediate` | `SendDwordPacket` | `f0`: `CltPkt5FPlayerClear` | `+1 u32 value` | `ClientAddPlayerToGame` (->) player-data word sync | [player/creation](../../spec-player/creation/) | [C] |
| `0x60` | `TownPortalState` | 7 | `immediate` | `SendTownPortalState60` | `f0`: `CltPkt60TownPortalState` | `+1 u8 state_flags`, `+2 u8 dest_level_id`, `+3 u32 portal_obj_guid` | Town-portal object creation / destination level state update | [quests/travel](../../spec-quests/travel/), [objects](../../spec-objects/overview/) | [C] |
| `0x61` | `CanGoToAct` | 2 | `immediate` | `SendCanGoAct61` | `f0`: `CltPkt61CanGoAct` | `+1 u8 max_act` | Act-transition eligibility unlock on quest completion / join | [quests/travel](../../spec-quests/travel/), [quests/progression](../../spec-quests/progression/) | [I] |
| `0x62` | `MakeUnitTargetable` | 7 | `immediate` | `SendQuestIntroFlag62` | `f0`: `CltPkt62QuestIntroFlag` | `+1 u8 unit_type`, `+2 u32 unit_guid`, `+6 u8[1] zero_6` (unread on client) | Quest monster targetable flag (sets bit `0x2` on `unit->dwFlags1` when `unit_type == 1`) | [quests/progression](../../spec-quests/progression/), [monsters/ai/machinery](../../spec-monster-ai/machinery/) | [I] |
| `0x63` | `OpenWaypointMenu` | 21 | `immediate` | `SendWaypointMenu63` | `f0`: `CltPkt63WaypointMenu` | `+1 u32 waypoint_guid`, `+5 u8[16] waypoint_bitmask` | Operating a waypoint object (->) | [quests/travel](../../spec-quests/travel/), [save/d2s](../../spec-save/d2s/), [objects](../../spec-objects/overview/) | [C] |
| `0x64` | `S2C_0x64_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x65` | `PlayerKillCount` | 7 | `immediate` | `SendPlayerKillCount65` | `f0`: `CltPkt65PlayerKillCount` | `+1 u32 player_guid`, `+5 u16 kill_count` | Player kill-counter increment in arena mode | [combat/damage](../../spec-combat/damage/) | [C] |
| `0x66` | `S2C_0x66_ClientNoop` | 7 | `noop` | none (`0` builders) | `f0`: `CltPkt66Noop` | `+1 u8[6] unused_1` | Never sent (`0` server builders in `Game.exe`; client no-op `ret` stub) | none (client stub) | [I] |
| `0x67` | `NpcMove` | 16 | `deferred_unit` | `SendMonMove67`, `SendMonMoveXY67` (`[I]`) | `f2`: `CltPkt67MonMove` (`f0`: `CltPktNoop`) | `+1 u32 mon_guid`, `+5 u8 move_type`, `+6 u16 x`, `+8 u16 y`, `+10 u8 anim_param`, `+11 u8 dir_or_flag`, `+12 u8 vel_mode`, `+13 i16 vel_override`, `+15 u8 extra_flag` | Monster walk/run to `(x, y)` broadcast | [monsters/ai/machinery](../../spec-monster-ai/machinery/), [anim/movement](../../spec-anim/movement/), [path/search](../../spec-path/search/) | [C] |
| `0x68` | `NpcMoveToTarget` | 21 | `deferred_unit` | `SendMonMoveTarget68`, `SendMonMoveTargetXY68` (`[I]`) | `f2`: `CltPkt68MonMoveTarget` (`f0`: `CltPktNoop`) | `+1 u32 mon_guid`, `+5 u8 move_type`, `+6 u16 cur_x`, `+8 u16 cur_y`, `+10 u8 target_type`, `+11 u32 target_guid`, `+15 u8 anim_param`, `+16 u8 dir_or_flag`, `+17 u8 vel_mode`, `+18 i16 vel_override`, `+20 u8 extra_flag` | Monster walk/run toward target unit broadcast | [monsters/ai/machinery](../../spec-monster-ai/machinery/), [anim/movement](../../spec-anim/movement/), [path/search](../../spec-path/search/) | [C] |
| `0x69` | `SetNpcMode` | 12 | `deferred_unit` | `SendMonState69` | `f2`: `CltPkt69MonState` (`f0`: `CltPktNoop`) | `+1 u32 mon_guid`, `+5 u8 mon_mode`, `+6 u16 x`, `+8 u16 y`, `+10 u8 life_pct_128`, `+11 u8 anim_param` | Monster mode change (neutral, death, corpse, knockback, revive) broadcast | [monsters/ai/machinery](../../spec-monster-ai/machinery/), [anim/timing](../../spec-anim/timing/), [monsters/stats](../../spec-monsters/stats/) | [C] |
| `0x6A` | `NpcModeTarget` | 12 | `deferred_unit` | `SendMonStateUnk6A` | `f2`: `CltPkt6AMonStateUnk` (`f0`: `CltPktNoop`) | `+1 u32 mon_guid`, `+5 u8 mon_mode`, `+6 u8 target_type`, `+7 u32 target_guid`, `+11 u8 anim_param` | Monster targeted mode transition broadcast | [monsters/ai/machinery](../../spec-monster-ai/machinery/), [anim/timing](../../spec-anim/timing/) | [I] |
| `0x6B` | `NpcActionXY` | 16 | `deferred_unit` | `SendMonActionXY6B` | `f2`: `CltPkt6BMonActionXY` (`f0`: `CltPktNoop`) | `+1 u32 mon_guid`, `+5 u8 action_mode`, `+6 u16 target_x`, `+8 u16 target_y`, `+10 u8 hit_or_flag`, `+11 u8 anim_param`, `+12 u16 cur_x`, `+14 u16 cur_y` | Monster attack/skill action at `(x, y)` broadcast | [monsters/ai/machinery](../../spec-monster-ai/machinery/), [combat/delivery](../../spec-combat/delivery/), [anim/timing](../../spec-anim/timing/) | [C] |
| `0x6C` | `NpcAttackTarget` | 16 | `deferred_unit` | `SendMonAttackUnit6C` | `f2`: `CltPkt6CMonAttackUnit` (`f0`: `CltPktNoop`) | `+1 u32 mon_guid`, `+5 u8 attack_mode`, `+6 u8 target_type`, `+7 u32 target_guid`, `+11 u8 hit_or_flag`, `+12 u16 cur_x`, `+14 u16 cur_y` | Monster attack/skill action on target unit broadcast | [monsters/ai/machinery](../../spec-monster-ai/machinery/), [combat/delivery](../../spec-combat/delivery/), [anim/timing](../../spec-anim/timing/) | [C] |
| `0x6D` | `NpcStop` | 10 | `deferred_unit` | `SendMonStop6D` | `f2`: `CltPkt6DMonStop` (`f0`: `CltPktNoop`) | `+1 u32 mon_guid`, `+5 u16 x`, `+7 u16 y`, `+9 u8 life_pct_128` | Monster stop / position resync broadcast | [monsters/ai/machinery](../../spec-monster-ai/machinery/), [anim/movement](../../spec-anim/movement/), [monsters/stats](../../spec-monsters/stats/) | [C] |
| `0x6E` | `S2C_0x6E_DeferredStub` | 1 | `deferred_unit` | none (`0` builders) | `f2`: `CltPkt6ENoop` (`f0`: `CltPktNoop`) | (none) | Never sent (`0` server builders in `Game.exe`; client no-op `ret` stub) | none (client stub) | [I] |
| `0x6F` | `S2C_0x6F_DeferredStub` | 1 | `deferred_unit` | none (`0` builders) | `f2`: `CltPkt6FNoop` (`f0`: `CltPktNoop`) | (none) | Never sent (`0` server builders in `Game.exe`; client no-op `ret` stub) | none (client stub) | [I] |
| `0x70` | `S2C_0x70_DeferredStub` | 1 | `deferred_unit` | none (`0` builders) | `f2`: `CltPkt70Noop` (`f0`: `CltPktNoop`) | (none) | Never sent (`0` server builders in `Game.exe`; client no-op `ret` stub) | none (client stub) | [I] |
| `0x71` | `S2C_0x71_DeferredStub` | 1 | `deferred_unit` | none (`0` builders) | `f2`: `CltPkt71Noop` (`f0`: `CltPktNoop`) | (none) | Never sent (`0` server builders in `Game.exe`; client no-op `ret` stub) | none (client stub) | [I] |
| `0x72` | `S2C_0x72_DeferredStub` | 1 | `deferred_unit` | none (`0` builders) | `f2`: `CltPkt72Noop` (`f0`: `CltPktNoop`) | (none) | Never sent (`0` server builders in `Game.exe`; client no-op `ret` stub) | none (client stub) | [I] |
| `0x73` | `SpawnServerMissile` | 32 | `immediate` | `SendMissileData73` | `f0`: `CltPkt73MissileData` | `+1 u32 unused_1` (unread on client), `+5 u16 missile_class_id`, `+7 u32 x`, `+11 u32 y`, `+15 u32 target_x`, `+19 u32 target_y`, `+23 u16 start_frame`, `+25 u8 owner_type`, `+26 u32 owner_guid`, `+30 u8 skill_level`, `+31 u8 pierce_idx` | Server-authoritative missile spawn notification (->) | [skills/missiles](../../spec-skills/missiles/) | [I] |
| `0x74` | `PlayerCorpseAssign` | 10 | `immediate` | `SendCorpseAssign74` | `f0`: `CltPkt74CorpseAssign` | `+1 u8 assign_flag`, `+2 u32 owner_player_guid`, `+6 u32 corpse_guid` | Player corpse unit creation / cleanup link to owner player | [player/creation](../../spec-player/creation/), [items/inventory](../../spec-items/inventory/) | [I] |
| `0x75` | `PartyPlayerInfo` | 13 | `immediate` | `SendPartyPlayerInfo75` | `f0`: `CltPkt75PartyPlayerInfo` | `+1 u32 player_guid`, `+5 u16 party_id`, `+7 u16 char_level`, `+9 u16 relation_flags`, `+11 u16 in_my_party` | Periodic / event party roster level & flags update | [player/party](../../spec-player/party/) | [C] |
| `0x76` | `PlayerInProximity` | 6 | `immediate` | `SendUnitPacket6` | `f0`: `CltPkt76PlayerOverfull` | `+1 u8 unit_type`, `+2 u32 unit_guid` | Inventory overfull / drop notification (with `DL = 0x76`) | [items/inventory](../../spec-items/inventory/) | [C] |
| `0x77` | `TradeButtonAction` | 2 | `immediate` | `SendTrade77` | `f0`: `CltPkt77TradeUi` | `+1 u8 trade_action` | Player trade / cube / stash UI state action (trade actions logged) | [items/trade](../../spec-items/trade/), [items/cube](../../spec-items/cube/) | [C] |
| `0x78` | `StartPlayerTrade` | 21 | `immediate` | `SendTrade78` | `f0`: `CltPkt78TradeOpen` | `+1 u8[16] partner_name`, `+17 u32 partner_guid` | Open player-to-player trade window | [items/trade](../../spec-items/trade/) | [I] |
| `0x79` | `GoldInTrade` | 6 | `immediate` | `SendGold79` | `f0`: `CltPkt79GoldInTrade` | `+1 u8 is_my_gold`, `+2 u32 gold_amount` | Update gold offer on trade screen (logged) | [items/trade](../../spec-items/trade/) | [I] |
| `0x7A` | `SummonAction` | 13 | `immediate` | `SendSummonChange7A` | `f0`: `CltPkt7ASummonChange` (`[I]`, post-final-flush) | `+1 u8 is_add`, `+2 u8 skill_tree_or_pet_type`, `+3 u16 pet_class_id`, `+5 u32 player_guid`, `+9 u32 pet_guid` | Pet / minion / summon added or removed on player | [skills/catalogue](../../spec-skills/catalogue/), [hirelings](../../spec-hirelings/overview/) | [C] |
| `0x7B` | `AssignSkillHotkey` | 8 | `immediate` | `SendAssignHotkey7B` | `f0`: `CltPkt7BAssignHotkey` | `+1 u8 hotkey_slot`, `+2 u16 skill_and_hand`, `+4 u32 owner_item_guid` | Initial hotkey table dump on join | [save/d2s](../../spec-save/d2s/), [skills/dispatch](../../spec-skills/dispatch/) | [C] |
| `0x7C` | `UseSpecialScroll` | 6 | `immediate` | `SendUnitPacket6` | `f0`: `CltPkt7CUseSpecialItem` | `+1 u8 scroll_kind`, `+2 u32 item_guid` | Using Scroll of Inifuss / Malah's Potion (with `DL = 0x7C`) | [quests/progression](../../spec-quests/progression/), [items/use](../../spec-items/use/) | [C] |
| `0x7D` | `SetItemFlags` | 18 | `immediate` | `SendSetItemFlags7D` | `f0`: `CltPkt7DSetItemFlags` | `+1 u8 owner_unit_type`, `+2 u32 owner_unit_guid`, `+6 u32 item_guid`, `+10 u32 flags_mask`, `+14 u32 set_flag` | Item flag mutation (identify, break, repair, socket, personalize, runeword) | [items/inventory](../../spec-items/inventory/), [items/economy](../../spec-items/economy/), [items/sockets-runewords](../../spec-items/sockets-runewords/), [items/quality](../../spec-items/quality/) | [I] |
| `0x7E` | `CMncfLogonCheck` | 5 | `immediate` | `SendLogonCheck7E` | `f0`: `CltPkt7ELogonCheck` | `+1 u8[4] uninit_1` (unread on client) | Initial logon check during client join | [sim/frame](../../spec-sim/frame/) | [C] |
| `0x7F` | `PartyMemberLoc` | 10 | `immediate` | `ClientSendPartyUnit` | `f0`: `CltPkt7FPartyMemberLoc` | `+1 u8 is_player`, `+2 u16 life_pct`, `+4 u32 unit_guid`, `+8 u16 level_id` | Periodic `ClientSendPartyUnit` when cached life percent or level ID changed | [player/party](../../spec-player/party/), [sim/frame](../../spec-sim/frame/) | [C] |
| `0x80` | `S2C_0x80_DISABLED` | 0 | `disabled` | none (`0` builders) | `NULL` (`g_ClientPktHandlers`) | — (`g_CltPacketSizes[0x80] == 0`, `g_ClientPktHandlers[0x80] = {NULL, 4, NULL}`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x81` | `AssignMerc` | 20 | `immediate` | `SendMercAssign81` | `f0`: `CltPkt81MercAssign` | `+1 u8 merc_kind`, `+2 u16 merc_class_id`, `+4 u32 owner_player_guid`, `+8 u32 merc_guid`, `+12 u32 merc_seed`, `+16 u32 name_or_wseed` | Hireling creation, load, resurrection, or owner rebind | [hirelings](../../spec-hirelings/overview/) | [C] |
| `0x82` | `PortalOwnership` | 29 | `immediate` | `SendPortalOwner82` | `f0`: `CltPkt82PortalOwner` | `+1 u32 owner_guid`, `+5 u8[16] owner_name`, `+21 u32 local_portal_guid`, `+25 u32 remote_portal_guid` | Town portal spawn/link ownership broadcast | [quests/travel](../../spec-quests/travel/), [objects](../../spec-objects/overview/), [player/party](../../spec-player/party/) | [C] |
| `0x83` | `S2C_0x83_DISABLED` | 0 | `disabled` | `SendDisabled83` (uncalled) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`); uncalled builder has `0` callers in 1.14d | none (disabled) | [I] |
| `0x84` | `S2C_0x84_DISABLED` | 0 | `disabled` | `SendDisabled84` (uncalled) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`); uncalled builder has `0` callers in 1.14d | none (disabled) | [I] |
| `0x85` | `S2C_0x85_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x86` | `S2C_0x86_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x87` | `S2C_0x87_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |
| `0x88` | `S2C_0x88_DISABLED` | 0 | `disabled` | `SendDisabled88` (uncalled) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`); uncalled builder has `0` callers in 1.14d | none (disabled) | [I] |
| `0x89` | `SpecialQuestEvent` | 2 | `immediate` | `SendSpecialQuest89` | `f0`: `CltPkt89SpecialQuest` | `+1 u8 event_id` | Quest special cinematic/weather/sound trigger (->) | [quests/progression](../../spec-quests/progression/) | [I] |
| `0x8A` | `NpcWantsToInteract` | 6 | `immediate` | `SendNpcWantsInteract8A` | `f0`: `CltPkt8ANpcWantsInteract` | `+1 u8 unit_type`, `+2 u32 unit_guid` | Quest NPC wants-to-interact exclamation update (->) | [quests/progression](../../spec-quests/progression/) | [C] |
| `0x8B` | `PlayerPartyStatus` | 6 | `immediate` | `SendPartyStatus8B` | `f0`: `CltPkt8BPartyStatus` | `+1 u32 player_guid`, `+5 u8 party_status` | Party invitation / membership status change | [player/party](../../spec-player/party/) | [I] |
| `0x8C` | `PlayerRelationship` | 11 | `immediate` | `SendPlayerRelation8C`, `BroadcastRelation8C` | `f0`: `CltPkt8CPlayerRelation` | `+1 u32 subject_player_guid`, `+5 u32 object_player_guid`, `+9 u16 relation_mask` | Pairwise player relation change (hostility, corpse loot, squelch, party) | [player/party](../../spec-player/party/) | [I] |
| `0x8D` | `AssignPlayerToParty` | 7 | `immediate` | `SendPlayerParty8D` (`[I]`), `BroadcastParty8D` | `f0`: `CltPkt8DPlayerParty` | `+1 u32 player_guid`, `+5 u16 party_id` | Party join / leave assignment | [player/party](../../spec-player/party/) | [C] |
| `0x8E` | `AssignCorpseToPlayer` | 10 | `immediate` | `SendCorpseRelation8E`, `BroadcastCorpseRel8E` | `f0`: `CltPkt8ECorpseRelation` | `+1 u8 assign_flag`, `+2 u32 player_guid`, `+6 u32 corpse_guid` | Corpse ownership / loot relation update | [player/party](../../spec-player/party/), [player/creation](../../spec-player/creation/) | [I] |
| `0x8F` | `Pong` | 33 | `immediate` | `SendPong8F` | `f0`: `CltPkt8FPong` | `+1 u8[32] zero_echo` | Pong reply from queue-0 `0x6D` ping handler (->) | [sim/frame](../../spec-sim/frame/) | [C] |
| `0x90` | `PartyMemberCoords` | 13 | `immediate` | `ClientSendPartyUnit` | `f0`: `CltPkt90PartyMemberXY` | `+1 u32 unit_guid`, `+5 u32 x`, `+9 u32 y` | Periodic `ClientSendPartyUnit` automap `(x, y)` for a player member with `UnitEdgeDistance > 50` subtiles | [player/party](../../spec-player/party/), [sim/frame](../../spec-sim/frame/) | [I] |
| `0x91` | `NpcGossipList` | 26 | `immediate` | `SendNpcGossipList91` | `f0`: `CltPkt91NpcGossipList` | `+1 u8 act`, `+2 u8[24] npc_monstats_ids` | Act entry quest NPC gossip roster (->) | [quests/progression](../../spec-quests/progression/) | [I] |
| `0x92` | `RemoveUnitDisplay` | 6 | `immediate` | `SendUnitPacket6` | `f0`: `CltPkt92RemoveTradeObj` | `+1 u8 unit_type`, `+2 u32 unit_guid` | Trade container unit display clear (with `DL = 0x92`) | [items/trade](../../spec-items/trade/), [items/inventory](../../spec-items/inventory/) | [I] |
| `0x93` | `UnknownPlayerAction93` | 8 | `immediate` | `SendUnknown93` (uncalled) | `f0`: `CltPkt93Unknown` | `+1 u32 player_guid`, `+5 u8 signed_arg`, `+6 u8 arg2`, `+7 u8 arg3` | Never sent in 1.14d (`0` callers/xrefs) | none (uncalled in 1.14d) | [I] |
| `0x94` | `BaseSkillLevels` | var | `immediate` | `SendBaseSkills94` | `f0`: `CltPkt94BaseSkills` | `+1 u8 count`, `+2 u32 player_guid`, `+6 u8[...] skills_raw` | Full learned base-skill array dump on join / skill reset | [player/creation](../../spec-player/creation/), [skills/dispatch](../../spec-skills/dispatch/), [save/d2s](../../spec-save/d2s/) | [C] |
| `0x95` | `PlayerLifeManaBits` | 13 | `immediate` | `SendLifeMana95` | `f0`: `CltPkt95LifeMana` | `+1 u8[12] packed_bits` | Per-frame player life, mana, stamina and position sync when regen rates are unchanged | [stats/aggregate](../../spec-stats/aggregate/), [anim/movement](../../spec-anim/movement/), [sim/frame](../../spec-sim/frame/) | [C] |
| `0x96` | `WalkVerifyBits` | 9 | `immediate` | `SendWalkVerify96` | `f0`: `CltPkt96WalkVerify` | `+1 u8[8] packed_bits` | Per-frame player walk/run stamina and position verification when life/mana are unchanged | [anim/movement](../../spec-anim/movement/), [stats/aggregate](../../spec-stats/aggregate/), [sim/frame](../../spec-sim/frame/) | [C] |
| `0x97` | `WeaponSwitch` | 1 | `immediate` | `SendWeaponSwitch97` | `f0`: `CltPkt97WeaponSwitch` | (none) | Weapon-set swap confirmation during C2S `0x60` `PlayerSwapWeapons` | [items/inventory](../../spec-items/inventory/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0x98` | `UpdateEvilUrnValue` | 7 | `immediate` | `SendEvilUrnState98` | `f0`: `CltPkt98EvilUrnState` | `+1 u32 mon_guid`, `+5 u16 value` | Monster `MonsterData+0x40` state word sync (Evil Urn / monster link) | [monsters/ai/catalogue](../../spec-monster-ai/catalogue/) | [I] |
| `0x99` | `SkillTriggeredOnUnit` | 16 | `immediate` | `SendSkillCastUnit4C99` | `f0`: `CltPkt99SkillTrigUnit` | `+1 u8 caster_type`, `+2 u32 caster_guid`, `+6 u16 skill_id`, `+8 u8 skill_level`, `+9 u8 target_type`, `+10 u32 target_guid`, `+14 u16 flags` | Item/proc-triggered skill on target unit (`triggered != 0` branch) | [skills/dispatch](../../spec-skills/dispatch/), [combat/delivery](../../spec-combat/delivery/) | [I] |
| `0x9A` | `SkillTriggeredAtXY` | 17 | `immediate` | `SendSkillCastXY4D9A`, `SendSkillCastUnit4C99` | `f0`: `CltPkt9ASkillTrigXY` | `+1 u8 caster_type`, `+2 u32 caster_guid`, `+6 u16 skill_id`, `+8 u8[2] zero_8` (unread on client), `+10 u8 skill_level`, `+11 u16 x`, `+13 u16 y`, `+15 u16 flags` | Item/proc-triggered skill at `(x, y)` (`triggered != 0` branch of /) | [skills/dispatch](../../spec-skills/dispatch/), [combat/delivery](../../spec-combat/delivery/) | [I] |
| `0x9B` | `MercDeadInfo` | 7 | `immediate` | `SendMercDeadInfo9B` | `f0`: `CltPkt9BMercDeadInfo` | `+1 u16 merc_name_id`, `+3 u32 revive_cost` (client reads low `u16` at `+3`; `+5..6` unread) | Dead mercenary name ID and resurrection cost sync on join or merc death | [hirelings](../../spec-hirelings/overview/), [items/economy](../../spec-items/economy/) | [I] |
| `0x9C` | `WorldItemAction` | var | `immediate` | `SendWorldItemAction9C` | `f0`: `CltPkt9CWorldItem` | `+1 u8 action`, `+2 u8 pkt_len`, `+3 u8 category`, `+4 u32 item_guid`, `+8 u8[...] item_bitstream` | Ground, inventory, belt, stash, cube, or vendor item spawn/move/remove bitstream | [items/inventory](../../spec-items/inventory/), [items/quality](../../spec-items/quality/), [items/affixes](../../spec-items/affixes/), [items/uniques-sets](../../spec-items/uniques-sets/), [items/properties](../../spec-items/properties/), [items/sockets-runewords](../../spec-items/sockets-runewords/), [items/vendors](../../spec-items/vendors/), [save/d2s](../../spec-save/d2s/) | [C] |
| `0x9D` | `OwnedItemAction` | var | `immediate` | `SendOwnedItemAction9D` | `f0`: `CltPkt9DOwnedItem` | `+1 u8 action`, `+2 u8 pkt_len`, `+3 u8 category`, `+4 u32 item_guid`, `+8 u8 owner_unit_type`, `+9 u32 owner_unit_guid`, `+13 u8[...] item_bitstream` | Body-equipped, socketed, mercenary, or trade-slot owned item bitstream | [items/inventory](../../spec-items/inventory/), [items/sockets-runewords](../../spec-items/sockets-runewords/), [items/trade](../../spec-items/trade/), [hirelings](../../spec-hirelings/overview/), [save/d2s](../../spec-save/d2s/) | [C] |
| `0x9E` | `MercStatByte` | 7 | `immediate` | `SendMercStat9EA0` | `f0`: `CltPkt9EA2MercStat` | `+1 u8 stat_id`, `+2 u32 merc_guid`, `+6 u8 value` | Mercenary/pet base stat set when unsigned value `< 256` | [hirelings](../../spec-hirelings/overview/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0x9F` | `MercStatWord` | 8 | `immediate` | `SendMercStat9EA0` | `f0`: `CltPkt9EA2MercStat` | `+1 u8 stat_id`, `+2 u32 merc_guid`, `+6 u16 value` | Mercenary/pet base stat set when unsigned value `256..65535` | [hirelings](../../spec-hirelings/overview/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0xA0` | `MercStatDword` | 10 | `immediate` | `SendMercStat9EA0`, `SendMercStatDeltaA0A2` (`[I]`) | `f0`: `CltPkt9EA2MercStat` | `+1 u8 stat_id`, `+2 u32 merc_guid`, `+6 u32 value` | Mercenary/pet base stat set (`>= 65536` or `< 0`) or large delta fallback | [hirelings](../../spec-hirelings/overview/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0xA1` | `MercStatAddByte` | 7 | `immediate` | `SendMercStatDeltaA0A2` | `f0`: `CltPkt9EA2MercStat` | `+1 u8 stat_id`, `+2 u32 merc_guid`, `+6 u8 delta` | Mercenary/pet base stat positive delta `< 256` | [hirelings](../../spec-hirelings/overview/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0xA2` | `MercStatAddWord` | 8 | `immediate` | `SendMercStatDeltaA0A2` | `f0`: `CltPkt9EA2MercStat` | `+1 u8 stat_id`, `+2 u32 merc_guid`, `+6 u16 delta` | Mercenary/pet base stat positive delta `256..65535` | [hirelings](../../spec-hirelings/overview/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0xA3` | `AuraStatEffect` | 24 | `immediate` | `SendAuraSkillA3` | `f0`: `CltPktA3AuraSkill` | `+1 u8 aura_state_idx`, `+2 i16 skill_id`, `+4 i16 skill_level`, `+6 u8 unit_type`, `+7 u32 unit_guid`, `+11 u8 target_type`, `+12 u32 target_guid`, `+16 u32 target_x`, `+20 u32 target_y` | Aura, curse, or client-side skill visual trigger | [skills/catalogue](../../spec-skills/catalogue/), [stats/states](../../spec-stats/states/) | [C] |
| `0xA4` | `MonsterSpecialKill` | 3 | `immediate` | `SendMonSpecialKillA4` | `f0`: `CltPktA4MonSpecialKill` | `+1 u16 mon_class_id` | Quest/special monster class kill broadcast | [quests/progression](../../spec-quests/progression/), [monsters/special](../../spec-monsters/special/) | [I] |
| `0xA5` | `StateSkillCharge` | 8 | `immediate` | `SendChargeSkillStateA5` | `f0`: `CltPktA5ChargeSkillState` | `+1 u8 unit_type`, `+2 u32 unit_guid`, `+6 u16 skill_id` | Progressive charge-up skill visual state on unit | [skills/catalogue](../../spec-skills/catalogue/), [stats/states](../../spec-stats/states/) | [I] |
| `0xA6` | `RunesTxtPatchDormant` | var | `immediate` | `SendUnknownA6` (uncalled) | `f0`: `CltPktA6Unknown` | `+1 u8 must_be_zero`, `+2 u16 pkt_len`, `+4 u16 runes_txt_size`, `+6 u8[...] runes_payload` | Never sent in 1.14d (`0` callers/xrefs; dormant `Runes.txt` row patcher) | none (uncalled in 1.14d) | [I] |
| `0xA7` | `DelayedState` | 7 | `immediate` | `SendDelayedStateA7` | `f0`: `CltPktA7DelayedState` | `+1 u8 unit_type`, `+2 u32 unit_guid`, `+6 u8 state_id` | Single state bit set without stat list (e.g. `SKILLS_SetDelayState`) | [stats/states](../../spec-stats/states/), [skills/dispatch](../../spec-skills/dispatch/) | [C] |
| `0xA8` | `SetState` | var | `immediate` | `BuildSetStateA8`, `SendStatePacketRaw` | `f0`: `CltPktA8SetState` | `+1 u8 unit_type`, `+2 u32 unit_guid`, `+6 u8 pkt_len`, `+7 u8 state_id`, `+8 u8[...] stat_bitstream` | Active state + bit-packed state `StatList` delta on unit (->) | [stats/states](../../spec-stats/states/), [stats/aggregate](../../spec-stats/aggregate/) | [C] |
| `0xA9` | `EndState` | 7 | `immediate` | `SendEndStateA9` | `f0`: `CltPktA9EndState` | `+1 u8 unit_type`, `+2 u32 unit_guid`, `+6 u8 state_id` | Active state clear on unit | [stats/states](../../spec-stats/states/) | [C] |
| `0xAA` | `AddUnitStates` | var | `immediate` | `BuildStateListAA`, `SendStatePacketRaw` | `f0`: `CltPktAAStateList` | `+1 u8 unit_type`, `+2 u32 unit_guid`, `+6 u8 pkt_len`, `+7 u8[...] state_bitstream` | Full unit active-state bitmap + state `StatList` bitstream on near-room sync (->) | [stats/states](../../spec-stats/states/), [stats/aggregate](../../spec-stats/aggregate/), [drlg/lifecycle](../../spec-drlg/lifecycle/) | [C] |
| `0xAB` | `NpcHeal` | 7 | `immediate` | `SendNpcHealAB` | `f0`: `CltPktABNpcHeal` | `+1 u8 unit_type`, `+2 u32 unit_guid`, `+6 u8 life_pct_128` | NPC / town healer unit life refill | [monsters/stats](../../spec-monsters/stats/), [items/vendors](../../spec-items/vendors/) | [C] |
| `0xAC` | `AssignMonster` | var | `immediate` | `MonUnitPacketBuild` | `f0`: `ClientMonAssign` | `+1 u32 mon_guid`, `+5 u16 mon_class_id`, `+7 u16 x`, `+9 u16 y`, `+11 u8 life_pct_128`, `+12 u8 pkt_len`, `+13 u8[...] mon_bitstream` | Room unit sync / monster spawn in near rooms (client name-seed low-byte roll `[C]`) | [monsters/spawn](../../spec-monsters/spawn/), [monsters/special](../../spec-monsters/special/), [monsters/stats](../../spec-monsters/stats/), [drlg/lifecycle](../../spec-drlg/lifecycle/) | [C] |
| `0xAD` | `S2C_0xAD_DISABLED` | 0 | `disabled` | none (`0` builders) | `f0`: `CltPktNoop` | — (rejected by `g_CltPacketSizes`) | Disabled (`g_CltPacketSizes == 0`) | none (disabled) | [I] |

### E. Bit-packed and variable-length wire codecs

All bit-packed S2C payloads (`0x18`, `0x3E`, `0x95`, `0x96`, `0x9C`, `0x9D`, `0xA8`, `0xAA`, `0xAC`) use the engine's little-endian LSB-first bit writer `BITBUF_Write` and unsigned bit reader `BITBUF_ReadUnsigned`: bit `0` of a field comes from bit `(bitPos mod 8)` of byte `(bitPos ÷ 8)`, advancing `bitPos` by `nBits`, with unused high bits of the final byte zeroed. [C]

#### E1. `BitWriteVarU32` and `S2C 0x3E` (`UpdateItemStat`) 34-byte queue write

```mermaid
flowchart LR
  h["u8 op = 0x3E<br/>u8 pkt_len = bitBytes + 2 (7..16)"] --> b["5 LSB-first bitfields at +2 (28..112 bits):<br/>1. item_guid (VarU32: 1+8 / 2+16 / 2+32)<br/>2. flag (1b)   3. stat_id (9b)<br/>4. value (VarU32)   5. stat_param (1+8 / 1+16)"]
  b --> pad["Zero tail bytes +pkt_len .. +33<br/>ClientQueuePacket(34 B fixed) -> (34 - pkt_len) x 0x00 no-op pkts"]
```

```
E1. BitReadVarU32(br) → u32:                                              [C] writer & reader match + 3 live 0x3E pkts
      if br.ReadUnsigned(1) = 0: return br.ReadUnsigned(8)                ; prefix 0 → 8-bit unsigned (9 bits)
      if br.ReadUnsigned(1) = 0: return br.ReadUnsigned(16)               ; prefix 0b01 (read LSB-first: 1 then 0) → 16-bit (18 bits)
      return br.ReadUnsigned(32)                                          ; prefix 0b11 (1 then 1) → 32-bit (34 bits)

E2. SendItemStat3E / CltPkt3EItemStat:                                    [C] 5-field codec, pkt[1] = 7..16 & 34 B write → 34 - pkt[1] trailing 0x00 pkts
      buf[0 ..< 34] ← 0                                                   ; 0x22-byte zeroed stack buffer
      bw ← LsbBitWriter(buf + 2)
  1   BitWriteVarU32(bw, itemGuid)
  2   bw.Write(flagBit, 1)
  3   bw.Write(statId, 9)
  4   BitWriteVarU32(bw, value)
  5   if statParam < 256: bw.Write(0, 1);  bw.Write(statParam, 8)         ; 9 bits
      else:               bw.Write(1, 1);  bw.Write(statParam, 16)        ; 17 bits
      bitBytes: u8 ← (u8) ((bw.bitPos + 7) ÷ 8)                           ; 28..110 bits → 4..14 B (with header: 7..16 B)
      buf[0] ← 0x3E;  buf[1] ← bitBytes + 2
      ClientQueuePacket(client, buf, len: 34)                             ; ALWAYS pushes 34 B!
```

- E2. [C] Because `CltPacketGetSize` frames `buf[1]` (`7..16`) bytes for `0x3E` and `g_CltPacketSizes[0x00] == 1`,
  the remaining `34 − buf[1]` (`18..27`) zero bytes in the batch node frame as `34 − buf[1]` individual 1-byte `0x00`
  packets (`CltPktNoop`), verified across `3` 7-byte `0x3E` calls + `81` (`3 × 27`) trailing `0x00` packets. Non-quantity `flagBit` add-vs-set and `statParam > 0` branches for `buf[1] > 7` remain `[I]`.


#### E2. Player life, mana, stamina and walk-verify bitstreams (`S2C 0x18`, `0x95`, `0x96`)

```mermaid
packet-beta
  0-7: "op = 0x18 (8b)"
  8-22: "hp >> 8 (15b)"
  23-37: "mp >> 8 (15b)"
  38-52: "stamina >> 8 (15b)"
  53-59: "hp_regen (7b)"
  60-66: "mp_regen (7b)"
  67-82: "x (16b)"
  83-98: "y (16b)"
  99-106: "vx_raw (8b)"
  107-114: "vy_raw (8b)"
  115-119: "pad = 0 (5b)"
```

```
E3. DecodeVel8(v: u8) → i32:                                              [I] asymmetric 0x80 sign boundary
      if v > 0x80: return (i32) v − 0x100                                 ; 0x81..0xFF → -127..-1
      return (i32) v                                                      ; 0x00..0x80 → 0..+128 (0x80 stays +128!)

E4. Unpack 0x18 (15 B = 120 bits), 0x95 (13 B = 104 bits), 0x96 (9 B = 72 bits):   [C] bit widths & live decode across 2 + 75 + 13 = 90 pkts; [I] Q8 stat writes & DecodeVel8
      br ← LsbBitReader(pkt)
      op: u8 ← (u8) br.ReadUnsigned(8)
      if op ∈ {0x18, 0x95}:
        hp: u32 ← br.ReadUnsigned(15) << 8                                ; stat 6 (Q8 fixed-point, 0..32767 whole points)
        mp: u32 ← br.ReadUnsigned(15) << 8                                ; stat 8
      stam: u32 ← br.ReadUnsigned(15) << 8                                ; stat 10
      if op = 0x18:
        hpRegen: u32 ← br.ReadUnsigned(7)                                 ; stat 74 (0x4A)
        mpRegen: u32 ← br.ReadUnsigned(7)                                 ; stat 26 (0x1A)
      x: u16 ← (u16) br.ReadUnsigned(16)
      y: u16 ← (u16) br.ReadUnsigned(16)
      vx: i32 ← DecodeVel8((u8) br.ReadUnsigned(8))
      vy: i32 ← DecodeVel8((u8) br.ReadUnsigned(8))
      ; trailing zero pad bits: 5 bits (0x18), 3 bits (0x95), 1 bit (0x96)
```

#### E3. Variable-length S2C payloads (`0x16`, `0x26`, `0x5B`, `0x94`, `0x9C`, `0x9D`, `0xA6`, `0xA8`, `0xAA`, `0xAC`, `0xAE`)

- **`0x16` (`MultipleUnitCoords`, `22..508` B).** [I] `SendUnitsCoords16` packs `count ∈ 1..55`
  9-byte `{+0 u8 unit_type, +1 u32 unit_guid, +5 u16 x, +7 u16 y}` entries at `+4 ..< 4 + 9 × count`, writes `+3 u8 count`,
  and computes `+1 u16 pkt_len = 9 × count + 13` (`lea eax, [ebx+ebx*8+0xd]`), appending **`9` trailing
  zero pad bytes** at `+4 + 9 × count ..< pkt_len` inside the frame (`CltPacketGetSize` reads `u16(pkt+1)`;
  `CltPkt16UnitsCoords` iterates `count` entries and ignores the `9` pad bytes).
- **`0x26` (`ChatMessage`, `>= 12` B).** [C] Fixed 10-byte header (`+1 u8 chat_kind`, `+2 u8 lang_id`, `+3 u8 unit_type`,
  `+4 u32 unit_guid`, `+8 u8 color`, `+9 u8 sub_type`) followed at `+10` by NUL-terminated `sender_name` (`L0 + 1` B) and
  NUL-terminated `message` (`L1 + 1` B), total `12 + L0 + L1` B with no `extra_len` byte (`2` packets of `23` and `37` B
).
- **`0x5B` (`PlayerInGame`, `>= 36` B).** [C] `+1 u16 pkt_len`, `+3 u32 player_guid`, `+7 u8 char_class`, `+8 u8[16] char_name`
  (fixed 16 B NUL-padded), `+24 u16 char_level`, `+26 u16 party_id`, `+28 u16 unused_28`, `+30 u16 unused_30`, `+32 u16 guild_flags`,
  followed at `+34` by NUL-terminated `guild_tag` (`<= 3` chars + NUL) and `guild_name` (`<= 27` chars + NUL) copied from
  `client+0x45E..+0x464` (both `""` in stock single-player/TCP games, giving `36` B across `3`
  packets; non-empty guild strings `[I]`).
- **`0x94` (`BaseSkillLevels`, `6 + 3 × count` B).** [C] `+1 u8 count`, `+2 u32 player_guid`, followed at `+6` by `count`
  3-byte `{+0 u16 skill_id, +2 u8 base_level}` records (`3` packets of `72` B = `22` skills).

- **`0x9C` (`WorldItemAction`, `>= 8` B) and `0x9D` (`OwnedItemAction`, `>= 13` B).** [C] Both store total byte length in
  `+2 u8 pkt_len` (`<= 252` / `255` B): `0x9C` carries `+1 u8 action, +2 u8 pkt_len, +3 u8 category, +4 u32 item_guid`
  and `+8 u8[pkt_len - 8]` item bitstream (`244` packets of `20..40` B); `0x9D` adds
  `+8 u8 owner_unit_type, +9 u32 owner_unit_guid` before `+13 u8[pkt_len - 13]` item bitstream (`74` packets of `25..54` B
). The trailing LSB-first item bitstream is produced by `ITEMS_Serialize` using the common and
  extended item bit layout specified in [save/d2s § I](../../spec-save/d2s/#i-one-item).
- **`0xA8` (`SetState`, `>= 8` B) and `0xAA` (`AddUnitStates`, `>= 7` B).** [C] Both store total byte length in
  `+6 u8 pkt_len` after `+1 u8 unit_type, +2 u32 unit_guid` (`17` `0xA8` packets of `10..17` B and `67` `0xAA` packets of
  `10..12` B). `0xA8` writes `+7 u8 state_id` followed at `+8` by an LSB-first stat list where
  each entry packs a `9`-bit `stat_id`, optional `Send Param Bits` parameter, and `Send Bits` value from
  `ItemStatCost.txt`, terminated by `9`-bit sentinel `0x1FF` (`511`); `0xAA` packs the unit's active-state bitmap and
  per-state `0x1FF`-terminated stat lists starting at `+7` (`[I]` on unexercised multi-word state bitmaps and signed/param
  stat rows).
- **`0xAC` (`AssignMonster`, `>= 13` B).** [C] `MonUnitPacketBuild` writes a 13-byte header
  (`+1 u32 mon_guid, +5 u16 mon_class_id, +7 u16 x, +9 u16 y, +11 u8 life_pct_128, +12 u8 pkt_len`) followed at `+13` by
  an LSB-first bitstream unpacked by `ClientMonAssign` (`64` packets of `14..25` B): `4`-bit monster mode, optional `MonStats2.txt` component indices, and (when the monster has
  special flags/mods or `Unit+0xC4` bit `9`) `1` bit each for boss flags `0x04`, `0x08`, `0x02`, `0x10`, `0x40`, a `16`-bit
  superunique ID when `0x02` is set, the `MonUMod.txt` IDs as bytes terminated by `0x00`, and the `16`-bit `nameSeed`
  — of which `ClientMonAssign` keeps only the **low 8 bits** (`movzx cx, al`, seeding client unique names
  from `Init(nameSeed & 0xFF)`, `[C]`; unexercised flag/component
  branches `[I]`, [monsters/special § I](../../spec-monsters/special/#i-names)).

#### E4. Word-swapped and bit-packed integer fields (`C2S 0x32`, `0x3A`, `0x3C`, `0x4F`, `0x51` and `S2C 0x7B`)

```
E5. UnpackPkt4F(pkt: u8[7]) → (buttonId: u16, param: u32):                [C] 7 B header & buttonId; [I] big-word swap on non-zero param
      buttonId ← u16_le(pkt + 1)
      paramHi: u32 ← (u32) u16_le(pkt + 3)
      paramLo: u32 ← (u32) u16_le(pkt + 5)
      param ← (paramHi << 16) | paramLo                                   ; big-word order, NOT u32_le(pkt + 3)!
```

- E5a. [I] **Skill-hand bit masks across `C2S 0x3C`, `C2S 0x51` and `S2C 0x7B`.** `C2S 0x3C` packs `u32 skill_and_hand`
  at `+1` (`bit 31` `is_left`, `bits 30..0` `skill_id`); `C2S 0x51` packs `u16 skill_and_hand` at `+1` (`bit 15` `is_left`,
  `bits 14..0` `skill_id`, `0x7FFF` = unbound); and `S2C 0x7B` packs `u16 skill_and_hand` at `+2` (`bit 15` `is_left`,
  `bits 11..0` `skill_id` masked with `0x0FFF`, `0x0FFF` = unbound). `C2S 0x32` packs `+9 u32 tab_and_flags` (`bit 31`
  `fill_stack`, `bits 30..16` `tab`, `bits 15..0` `buy_mode`), and `C2S 0x3A` encodes `spend_count = pkt[2] + 1` (`1..100`).


## Outputs

- **C2S (`SrvDrainMessages` → `SrvPacketDispatch`):** between server ticks, each valid queue-1 packet stamps
  `client+0x3D8 = GetTickCount()` and invokes `g_SrvPacketTable[op].handler(game, player, pkt, len)`, mutating server
  simulation state in place before tick `N + 1` runs and discarding
  the handler's `0..3` return value (`178/178` packets decoded with `0` unaccounted bytes and `rc = 0`). [C]
- **S2C (`ClientQueuePacket` → `ClientFlushPackets` → `CltPacketDispatch` / `CltDeferredUnitDispatch`):** contiguous
  `<= 512`-byte batch payloads delivered to `CltLoopbackFrame` (or Huffman socket send + `CltStreamFrame`), framed with
  `0` unread bytes into `g_CltGameQueueHead`, and executed in Stage 1 (`f0(pkt)`) and Stage 2 (`f2(unit, slot)`,
  `26`-byte slot stride) (`2,482` queue writes -> `2,563` packets / `34,519` B, `2,562` `CPD` and `469/469` `CDU`
  dispatches). [C]

## Worked examples

### Example 1: `S2C 0x3E` (`UpdateItemStat`) 34-byte write → 7-byte packet + 27 `0x00` packets

frame `914`, `S2C 474` (after `C2S 0x29` `ScrollToTome` raised Tome of Identify GUID `10` quantity to `11`): `SendItemStat3E` passed `34` bytes `3e 07 14 1a b1 00 00` + `27 × 00` to `ClientQueuePacket`. [C]

| Bit range (at `+2`) | Raw bits (LSB-first) | Field | Decoded value |
|---|---|---|---|
| `0` | `0` | `item_guid` width prefix | `0` → 8-bit `item_guid` |
| `1..8` | `00001010` (`0x0A`) | `item_guid` | `10` |
| `9` | `1` | `flag_bit` | `1` |
| `10..18` | `001000110` (`0x046`) | `stat_id` (9b) | `70` (`quantity`) |
| `19` | `0` | `value` width prefix | `0` → 8-bit `value` |
| `20..27` | `00001011` (`0x0B`) | `value` | `11` |
| `28` | `0` | `stat_param` width prefix | `0` → 8-bit `stat_param` |
| `29..36` | `00000000` (`0x00`) | `stat_param` | `0` |
| `37..39` | `000` | byte-align pad | `0` (`5` bitstream B + `2` header B = `pkt[1] = 7` B) |

`CltLoopbackFrame` and `CltPacketDispatch` framed bytes `0..6` as one 7-byte `0x3E` packet and bytes `7..33` as **`27`
consecutive 1-byte `0x00` (`CltPktNoop`) packets** (`28` `CPD` dispatches from `1` `ClientQueuePacket` call, `0` unread bytes). [C]

### Example 2: `S2C 0x95` (`PlayerLifeManaBits`) 104-bit unpack and signed velocity decode

frame `14`, `S2C 224`: `95 a0 0f fe 85 33 01 77 62 76 02 77 16` (`13` bytes = `104` bits). [C]

| Bit range | Width | Raw unsigned | Decoded effect |
|---|---:|---:|---|
| `0..7` | `8` | `0x95` | opcode `PlayerLifeManaBits` |
| `8..22` | `15` | `4000` (`0x0FA0`) | `hp_q8 = 4000 << 8 = 1,024,000` (stat `6`) |
| `23..37` | `15` | `3068` (`0x0BFC`) | `mp_q8 = 3068 << 8 = 785,408` (stat `8`) |
| `38..52` | `15` | `1230` (`0x04CE`) | `stamina_q8 = 1230 << 8 = 314,880` (stat `10`) |
| `53..68` | `16` | `5048` (`0x13B8`) | subtile `x = 5048` |
| `69..84` | `16` | `5043` (`0x13B3`) | subtile `y = 5043` |
| `85..92` | `8` | `184` (`0xB8 > 0x80`) | `vx = 184 − 256 = −72` |
| `93..100` | `8` | `179` (`0xB3 > 0x80`) | `vy = 179 − 256 = −77` |
| `101..103` | `3` | `0` | zero pad bits |

### Example 3: `S2C 0x0C` (`NpcGetHit`) Stage-1 enqueue → Stage-2 `CDU` per-unit dispatch

frame `406`, `S2C 520` → `CPD 520` → `CDU 110`: `0c 01 01 00 00 00 13 2d 7e` (`9` bytes). In Stage 2 (`CltDeferredUnitDispatch`, `CDU 110`), `CltPkt0CNpcHit` unpacked `+6 u8 anim_mode = 0x13` (`19`), `+7 u8 hit_class = 0x2D` (`45`), and `+8 u8 life_and_flag = 0x7E` (`flag = 0`, `life_pct_128 = 126` out of `128`). [C]

### Example 4: `C2S 0x15` (`ChatMessage`) two-string + `extra_len` sizing

frame `346`, `CSZ 10` → `C2S 5`: `15 01 00 68 69 00 00 00` (`8` bytes). `SrvPacketGetSize` found `g_SrvPacketSizes[0x15] == -1`, scanned `L0 = SStrLen("hi") = 2` at `+3..5`, scanned `L1 = SStrLen("") = 0` at `+6`, sign-extended `extra = (i8) pkt[7] = 0`, and returned `total = 2 + 0 + 6 + 0 = 8` B; mode-exempt `Pkt15ChatMessage` ignored `pkt[1] = 0x01`, read `style = 0`, broadcast `S2C 0x26` (`23` B, `sender = "NetMsgSor"`, `message = "hi"`), and returned `rc = 0`. [C]

## Reimplementation notes

- **`S2C 0x3E` (`UpdateItemStat`) is variable-length (`pkt[1]` = `7..16` B) yet always pushes `34` bytes to `ClientQueuePacket`, emitting `34 − pkt[1]` trailing `0x00` 1-byte no-op packets.** Do not frame `0x3E` as a fixed 34-byte packet (a remote server or tool emitting only `pkt[1]` bytes would otherwise consume the next `34 − pkt[1]` stream bytes), and do not strip the `34`-byte server write if matching stock loopback batch boundaries (`3` 7-byte `0x3E` calls + `81` trailing `0x00` packets). [C]
- **`S2C 0x16` (`MultipleUnitCoords`) writes `u16(pkt+1) = 9 × count + 13`, embedding `9` trailing zero pad bytes inside every frame.** `CltPacketGetSize` advances by `u16(pkt+1)` (`22..508` B), not `4 + 9 × count`, so omitting the `+9` bias desynchronizes the S2C stream by `9` bytes whenever `"PlayerPos"` (`g_SrvSendPlayerPosFlag`) is non-zero. [I]
- **`S2C 0x18`, `0x95` and `0x96` decode 8-bit `vx`/`vy` with `v > 0x80 ? v − 0x100 : v`, so `0x80` is `+128`, not `−128`.** Casting `vx_raw` or `vy_raw` to two's-complement `i8` flips the sign at `0x80`. [I]
- **`C2S 0x4F` (`InteractButton`) word-swaps its 32-bit parameter: `param = ((u32) u16(pkt+3) << 16) | (u32) u16(pkt+5)`.** Reading `+3` as a standard little-endian `u32` (or community `(u32, u16)` layout) swaps the high and low 16-bit words of trade gold offers (`button_id = 8`) and stash gold transfers (`0x13`/`0x14`) whenever `param >= 65536` or `param != 0`. [I]
- **`C2S 0x14` and `0x15` sign-extend `extra_len` in `SrvPacketGetSize` and reject `0xFF` bytes in `message`.** `SrvPacketGetSize` adds `(i8) buf[5 + L0 + L1]` to `L0 + L1 + 6` (wrapping negative totals through `(u16) outSize > 516` into `SrvPacketFrame`'s disconnect return `4`), and `SrvPkt14OverheadChat` and `Pkt15ChatMessage` drop any message containing `0xFF` (`rc = 2`), so pre-1.10 `0xFF 0x63` overhead chat color escapes fail in 1.14d. [I]
- **`SrvPacketFrame` admits `516`-byte C2S frames, whereas `SrvDrainMessages` copies at most `508` payload bytes.** `NetQueuePop` writes into a `512`-byte stack buffer (`4`-byte `client_id` + `508` payload bytes) while passing the unclipped `[node+0x5B4]` length to `SrvProcessClientMessage`, truncating bytes `508..515` of an overlong `509..516`-byte `0x15` or `512`-byte `0x66` packet. [I]
- **`C2S 0x35` (`NpcRepair`) carries the repair-all flag in bit 31 (`0x80000000`) of `+13 u32 repair_flags`, not in `+9`.** `NpcRepair` branches on `repair_flags & 0x80000000` (`0` single item vs `0x80000000` repair-all; `35 16000000 00000000 0000 0000 00000080` captured live), contradicting community schemas that mark `+13` unused. [C]
- **`C2S 0x35` (`NpcRepair`) reads `+9` as `u16 tab` (ignoring `+11..12`), not as a `bRepairOne` boolean.** `Pkt35NpcRepair` zero-extends the 16-bit store tab word at `+9` and forwards it to `NpcRepair`. [I]
- **`C2S 0x4C` (`TransmogrifyItem`) targets a type-`4` item (`UNIT_ITEM` or `0xFFFFFFFF` cancel) for dormant `Misc.txt:Transmogrify`, not an object or quest reward.** Charsi imbue, Larzuk socket, and Anya personalize all enter through `C2S 0x38` (`NPC_MenuAction` action `0`), not `0x4C`. [I]
- **`S2C 0x1C` (`SetExpDword`) carries and sets the full `u32` experience (stat `13`) via `STATS_SetUnitStat`, whereas `0x1A` (`u8`) and `0x1B` (`u16`) add positive deltas.** Both `SendExpGain1A1C` (`3` initial-sync packets) and `CltPkt191FPlayerStat` treat `0x1C +1` as the absolute stat-`13` value rather than an additive `u32` delta. [C]
- **`S2C 0x40` (`ItemFlags`, uncalled in 1.14d) sets flags when `+9 u32 set_flag != 0` and clears when `0`.** `SendItemFlags40` has `0` callers in 1.14d (superseded by 18-byte `0x7D`), and `CltPkt40ItemFlags -> ITEMS_SetFlag` uses non-zero-means-set polarity, opposite to community `bRemove` documentation. [I]
- **`S2C 0x6B` (`NpcActionXY`) and `0x6C` (`NpcAttackTarget`) carry live target coordinates, GUIDs and attack modes across `+5..11`, not padding.** Both builders and Stage-2 `f2` handlers actively write and read `+6 u16 target_x, +8 u16 target_y, +10 u8 hit_or_flag, +11 u8 anim_param` in `0x6B` and `+5 u8 attack_mode, +6 u8 target_type, +7 u32 target_guid, +11 u8 hit_or_flag` in `0x6C`. [C]
- **`SrvLeaveGame` queues pet-teardown `S2C 0x7A` (`SendSummonChange7A`) after its final `ClientFlushPackets` call.** On client exit, `0x05` and `0x06` flush before mercenary cleanup queues `0x7A`, leaving `13` unflushed bytes in `client`'s batch buffer when `client` is freed (`1` unflushed `0x7A` packet). [C]
- **Unread wire padding slots carry live uninitialized server stack bytes (`S2C 0x21`, `0x22`, `0x2A`, `0x7E`) and narrow handler reads (`C2S 0x1A..0x1E`).** `SendUnitSkill21` (`+10..11`), `SendItemSkillCount22` (`+2`, `+10`), `SendNpcTransact2A` (`+3..6`), and `SendLogonCheck7E` (`+1..4`) emit non-zero stack bytes on the wire, and 9-byte `C2S 0x1A`/`0x1B`/`0x1D`/`0x1E` read only `u8` at `+5` (`+6..8` unread); decoders must ignore unread slots rather than asserting zero padding. [C]
- **`S2C 0x9B` (`MercDeadInfo`) writes `+3 u32 revive_cost` on the server while the client reads only the low `u16` at `+3`.** `CltPkt9BMercDeadInfo` executes `movzx edx, word ptr [ecx+3]` (leaving `+5..6` unread), so any resurrection cost above `65,535` truncates mod `65,536` on the client UI (stock revive cost caps at `50,000`). [I]
