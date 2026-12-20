---
title: "Network layer: offline LAN wire framing and in-game messages"
sidebar:
  order: 1
---

## Purpose

The network subsystem covers two layers: the offline LAN TCP/IP port-4000 wire framing, static Huffman compression, and pre-game join / `.d2s` transfer handshake, and the decompressed **in-game message layer**. Once a client has joined a game, every player action reaches the server as a client-to-server (C2S) message in `0x01..0x66` (`103` table slots `0x00..0x66` in `g_SrvPacketTable`), and every world, unit, item, stat, state, quest, or roster update reaches the client as a server-to-client (S2C) message in `0x00..0xAE` (`175` table slots in `g_ClientPktHandlers`). The C2S table defines the server simulation's complete external input surface between ticks; the S2C side defines the framing, wire codecs, and two-stage dispatch that a compatible client or replay decoder consumes.

This page is the subsystem map; the wire framing and handshake live in [framing.md](../framing/) and the full in-game catalogues live in [messages.md](../messages/).

## Files

| File | Covers |
|---|---|
| [framing.md](../framing/) | Offline LAN TCP/IP port-4000 listener and joiner reachability probe; static 256-symbol canonical Huffman codec; `0xF0`-threshold 1-/2-byte S2C outer framing, raw bypasses (`AF 01`, loopback, `flags == 2`) and raw uncompressed C2S; queue-0 C2S (`0x67..0x70`) and system S2C (`0xAF..0xB4`); `.d2s` upload (`0x6C`) and save-back (`0xB3`), `0xB4` refusal codes, `client->state` `0→1→2→3→4` hand-off and `C2S 0x69` clean leave |
| [messages.md](../messages/) | C2S sizing, framing, queue-1 drain and mode-gated dispatch (`0x00..0x66`, 103 slots); S2C `0x208`-byte batching, flushing, loopback/stream framing and two-stage `f0`/`f2` client dispatch (`0x00..0xAE`, 175 slots); bit-packed and variable-length wire codecs (`0x16`, `0x18`, `0x26`, `0x3E`, `0x4F`, `0x5B`, `0x94`, `0x95`, `0x96`, `0x9C`, `0x9D`, `0xA8`, `0xAA`, `0xAC`); worked examples and reimplementation notes |

Not covered here: what each server handler or client subsystem does after message dispatch (owned by the target specs
linked per opcode in [messages.md §§ B, D](../messages/#b-complete-c2s-message-catalogue-0x000x66-103-slots)), and
how the item bitstream inside `S2C 0x9C`/`0x9D` encodes individual item properties ([save/d2s § I](../../spec-save/d2s/#i-one-item),
`items/properties`).

## Data flow

```mermaid
flowchart TD
  subgraph C2S ["Client to server (0x00..0x66)"]
    c_in["Client bytes"] --> s_fr["SrvPacketFrame + SrvPacketGetSize<br/>g_SrvPacketSizes, cap 516 B"]
    s_fr -->|"0x01..0x66"| q1["Server queue 1 (FIFO)"]
    q1 --> dr["SrvDrainMessages (between ticks, 512 B pop)<br/>-> SrvProcessClientMessage"]
    dr --> s_dp["SrvPacketDispatch: g_SrvPacketTable<br/>mode gate (85 alive, 5 exempt, 1 dead)"]
    s_dp --> s_own["Owning server specs"]
  end
  subgraph S2C ["Server to client (0x00..0xAE)"]
    s_bld["D2Game S2C builders"] --> bq["ClientQueuePacket<br/>0x208 B batch nodes (cap 0x200 B)"]
    bq --> fl["ClientFlushPackets -> NetSendToClient"]
    fl --> c_fr["CltLoopbackFrame / CltStreamFrame<br/>+ CltPacketGetSize (g_CltPacketSizes, cap 516 B)"]
    c_fr -->|"0x00..0xAE"| gq["g_CltGameQueueHead"]
    gq --> st1["Stage 1: CltPacketDispatch<br/>g_ClientPktHandlers[op].f0(pkt)"]
    st1 -->|"f2 != NULL (26 B slot stride)"| st2["Stage 2: CltDeferredUnitDispatch<br/>per-unit f2(unit, slot)"]
  end
```

- [C] **C2S sizing, framing and between-tick dispatch (`0x00..0x66`).** `SrvPacketFrame`
  sizes inbound messages with `SrvPacketGetSize` over `g_SrvPacketSizes`
  (`87` fixed byte counts, `3` variable `-1` rules, `13` disabled `0` entries across `0x00..0x66`) and routes
  `0x01..0x66` to server queue 1 (`178` in-game packets across `46` opcodes, `0` sizer
  mismatches) and `0x67..0x70` to pre-game queue 0 (`60` packets). Between server ticks,
  `SrvDrainMessages` and `SrvProcessClientMessage` lock the
  client's game and invoke `SrvPacketDispatch` on `g_SrvPacketTable` (`12`
  null slots and `91` distinct handlers: `85` alive-gated via `PlayerModeAllowed`, `5`
  mode-exempt `0x14`/`0x15`/`0x3C`/`0x43`/`0x66`, and `1` dead-only `0x41`).
- [I] **Unexercised C2S framing boundaries and dead table metadata.** Remote stream assembly, the
  `> 516`-byte (`0x0204`) disconnect return (`4`), the `512`-byte drain pop buffer's `508`-byte payload truncation on
  overlong variable packets, dead-only `0x41` live dispatch, and `SrvProcessClientMessage` discarding non-zero handler
  return codes (`1..3`) were not reached in single-client capture; the second column `g_SrvPacketTable[op].flag`
  (`+0x04`) has zero readers anywhere in `Game.exe`.
- [C] **S2C batching, flushing and loopback framing (`0x00..0xAE`).** Server builders append packets via
  `ClientQueuePacket` (`EDI = client`) into `<= 0x200`-byte (`512`-byte) batches drained by
  `ClientFlushPackets` into `NetSendToClient` (`2,482` queue
  calls framing into `2,563` packets / `34,519` bytes across `88` opcodes, and `697` flushed batches). On local loopback, `CltLoopbackFrame` splits batches with
  `CltPacketGetSize` over `g_CltPacketSizes` (`126` fixed lengths, `12`
  variable `-1` rules, `37` disabled `0` entries across `0x00..0xAE`, agreeing `138/138` with
  `g_ClientPktHandlers` on enabled slots) and queues `0x00..0xAE` onto
  `g_CltGameQueueHead`.
- [C] **Two-stage client S2C dispatch (`f0` immediate vs `f2` per-unit queue).** In Stage 1,
  `CltPacketDispatch` sizes each packet (`2,562` dispatches),
  pushes any `f2 != NULL` packet onto its target client unit's `26`-byte-stride queue
  (`CltUnitQueueGrow`, `CltUnitQueuePush`), and calls
  `row.f0(pkt)`. In Stage 2, during each client unit's tick, `CltDeferredUnitDispatch`
  drains queued unit packets through `row.f2(unit, slot)` (`469/469` deferred packets across `11` met `f2` opcodes, `0` mismatches).
- [I] **Local-server and open-server S2C symmetry.** Zero in-game S2C opcodes (`0x00..0xAE`) are built exclusively by
  the client-side local-server loop (`ClientMainFrame`, modes `0`/`1`) versus
  `OpenServerThread`: both run the identical drain–tick–flush sequence, zero S2C builders
  live in `D2Client`, and only pre-game/system save-stream `0xB3` (`SendSaveStreamB3`) and
  `ClientFlushPackets`'s `3`-batch per-flush cap (`Game+0x6A` in `{1, 2}` vs unbounded in `0`) branch on game
  type, while networked mode swaps `CltLoopbackFrame` for Huffman compression and `CltStreamFrame`
  on `g_NetMode`.
- [C] **Stream-critical wire padding in `S2C 0x3E`.** `SendItemStat3E`
  frames `pkt[1]` bytes (`7..16`) for its 5-field bitstream yet always pushes `34` bytes to `ClientQueuePacket`,
  emitting `34 - pkt[1]` trailing 1-byte `0x00` no-op packets (`3` calls + `81` trailing `0x00` packets).
- [C] **Offline LAN TCP/IP wire framing, static Huffman compression, and port-4000 handshake.** Over TCP port `4000`,
  `NetSendToClient` sends initial `{0xAF, 0x01}` raw and wraps every subsequent S2C batch in
  a 1-byte (`< 0xF0`, `2..239`) or 2-byte big-endian (`>= 0xF0`, `241..1034`; `240` never emitted) length header plus
  MSB-first static 256-symbol canonical Huffman compression (`g_NetHuffBitLens`, no EOS symbol), while
  C2S travels raw (`396/396` S2C frames / `12,170` wire B and `99` C2S packets / `3,854` wire B decoded with `0` errors
). Pre-game queue-0 (`0x67..0x70`) and system S2C (`0xAF..0xB4`) handle the joiner's
  empty TCP reachability probe, game creation/join, `.d2s` chunk upload (`0x6C`) and save-back (`0xB3`), `client->state`
  `0→1→2→3→4` hand-off, and clean exit (`0x69`: `0xB3 → 0xB0 → 0x05 0x06 → DISC`).
- [I] **Registry-gated `S2C 0x16` trailing pad.** When `"PlayerPos"` (`g_SrvSendPlayerPosFlag`) is
  enabled, `SendUnitsCoords16` sets `u16(pkt+1) = 9 × count + 13`, embedding
  `9` zeroed trailing pad bytes inside the `0x16` frame itself.

## Glossary

Unit types (`0..5`), modes, storage pages, `ilvl`, `StatList`, and `.d2s` item bitstreams are defined in
[glossary.md](../../reference/glossary/).
