---
title: "Client overlays (`Overlay.txt`): attachment, lifecycle modes, lights and triggers"
sidebar:
  order: 4
---

## Purpose

Given a client unit and an `Overlay.txt` row index, lifecycle mode (`0..9`), optional state/chain parameters, and jitter bounds, the overlay subsystem attaches an `0xA8`-byte `OverlayNode+0x00` to `unit+0x54->overlayList`, optionally creates a dynamic `LightNode+0x00`, ticks animation frames and mode transitions per unit update (including 50-tick cycling of concurrent state overlays and `LoopWaitTime` pauses), and draws active overlays before (`PreDraw = 1`) or after (`PreDraw = 0`) the unit's sprite layers.

Every overlay lives on a unit's `UnitGfxData.overlayList` (there is no standalone world-coordinate overlay list), and all randomness (`1ofN` variant selection, mode-6 start phase, start-frame jitter and rate jitter) steps only client unit seeds (`unit+0x20` or `localPlr+0x20`), never server seeds.

## Entry points

| When | Function | Tag |
|---|---|---|
| Attach a new overlay to a unit | `OverlayCreate` | [C] |
| Read overlay cel frame count (`celFrames << 8`) | `OverlayCelFrames` | [C] |
| Per-unit overlay tick (modes `0..9`) | `OverlayTick` | [C] |
| Rotate active mode-8 state overlay (50-tick cycle) | `OverlayRotateState`, `OverlayInitStateSlot` | [C] rotate, [I] init |
| Delete / clear unit overlays and free attached lights | `OverlayDelete`, `UnitRemoveOverlayId`, `UnitClearOverlays`, `UnitRemoveOverlayVariants` | [I] |
| Draw unit overlays (`PreDraw = 1` / `0`) and HUD charge icons | `UnitOverlayDraw`, `OverlayDrawSingle`, `HudChargeOverlaysDraw` | [C] unit draw, [I] HUD/single |
| Dynamic light source creation, target radius and free | `LightCreate`, `LightSetTargetRadius`, `LightFree` | [I] |
| S2C state packet overlay triggers (`0xA7`–`0xAA`) | `CltPktA7DelayedState`, `CltPktA8SetState`, `CltPktA9EndState`, `CltPktAAStateList` | [I] |
| Client state overlay apply / remove / custom handlers | `StateAddClient`, `StateApplyOverlays`, `StateRemoveClient`, `StateRunCltActive`, `StateRunCltEnd` | [I] |

## Inputs

### Tables

| Anchor | Used for |
|---|---|
| `Overlay.txt:Filename`, `Overlay.txt:version`, `Overlay.txt:PreDraw`, `Overlay.txt:1ofN` | Sprite path (`DATA\GLOBAL\OVERLAYS\<Filename>.dcc/.dc6`), expansion gate (`>= 100`), draw pass (`1` before / `0` after unit), random variant span |
| `Overlay.txt:Xoffset`, `Overlay.txt:Yoffset`, `Overlay.txt:Height1`, `Overlay.txt:AnimRate`, `Overlay.txt:LoopWaitTime` | Screen-space anchor offset, height table (`Height1..4` at `+0x5C..+0x68`), `8.8` fixed-point frame delta (`AnimRate << 4`), mode-6 pause in milliseconds |
| `Overlay.txt:InitRadius`, `Overlay.txt:Radius`, `Overlay.txt:Red`, `Overlay.txt:Green`, `Overlay.txt:Blue`, `Overlay.txt:Trans`, `Overlay.txt:NumDirections`, `Overlay.txt:LocalBlood` | Dynamic light radius & RGB, `.pl2` draw mode (`0..7`), direction count, greenblood flag (unread result bug) |
| `States.txt:overlay1`, `States.txt:overlay2`, `States.txt:overlay3`, `States.txt:overlay4`, `States.txt:castoverlay`, `States.txt:removerlay`, `States.txt:pgsvoverlay`, `States.txt:colorpri`, `States.txt:colorshift`, `States.txt:cltactivefunc`, `States.txt:cltendfunc` | State start/loop/end/HUD overlays, unit hue-shift priority/index, multi-tier state overlay handlers |
| `MonStats2.txt:OverlayHeight`, `MonStats2.txt:noOvly` | Monster height-slot selector (`OverlayHeight − 1`) and overlay suppression flag (`+0x004` bit 2) |
| `Missiles.txt:ProgOverlay`, `Skills.txt:castoverlay`, `Skills.txt:tgtoverlay`, `Skills.txt:cltoverlaya`, `Skills.txt:cltoverlayb` | Missile hit and skill cast/target/effect overlay triggers |

### Runtime state

| State | Type | Source |
|---|---|---|
| `g_pOverlay`, `g_nOverlay` | `OverlayRec*`, `i32` | Loaded `Overlay.txt` table (`293` stock rows, `0x84` B stride, `OverlayLoad`) |
| `unit+0x54->overlayList` (`UnitGfxData+0x2C`) | `OverlayNode+0x00` pointer | Singly-linked list of active `0xA8`-byte overlay nodes (`next` at `+0xA4`) |
| Global light list | `LightNode+0x00` pointer | Linked list of active `0x34`-byte dynamic lights |
| `unit+0x20`, `localPlr+0x20` | `Seed64` | Client unit seed (`1ofN` rolls) and local player client seed (mode-6 phase, `startJitter`, `rateJitter`) |
| `GetTickCount()` | `u32` (ms) | Same-ms double-tick guard (`node.lastTickMs`) and mode-6 `LoopWaitTime` elapsed-ms wait (`node.waitStartMs`) |

### Constants

| Name | Value | Anchor | Tag |
|---|---|---|---|
| Stackable overlay IDs (skip same-ID replacement) | `0x8C` (`bonearmor_cast`), `0x8D` (`bonearmor_front`), `0x8E` (`bonearmor_back`), `0x9E` (`handofgod`) | — | [I] |
| `OverlayHeight == 0` Y-offset fallback | `+0x4B` (`+75` px) | — | [I] |
| `LightNode` radius clamp & scale | `clamp(r, 1, 18) × 8` (`InitRadius < 1` returns `NULL`) | — | [C] `1..13 × 8`, [I] clamp bounds `1..18` |
| Mode-8 state-overlay rotation interval | `50` ticks (`0x32`) | `OverlayTick`, `OverlayRotateState` | [C] |
| Mode-7 Bone Armor transition IDs | hardcoded `p1 = 0x8D` (`bonearmor_front`), `p2 = 0x8E` (`bonearmor_back`) | `OverlayTick` | [I] |
| Ground item gleam (`itemgleam`) parameters | mode `6`, `LoopWaitTime = 4 000` ms, `startJitter = 8` | `OverlayCreate` | [C] |

## Algorithm

### A. Overlay creation, gating, positioning and dynamic light

```mermaid
flowchart TD
  Call["OverlayCreate(u, id, mode, startJitter, p1, p2, p3, rateJitter)"] --> Guard{"id in bounds,<br/>expansion ok,<br/>!flags2&0x40000, !noOvly?"}
  Guard -->|no| Ret["Return (no node)"]
  Guard -->|yes| Dedup{"mode == 8 and<br/>UnitHasOverlayId?"}
  Dedup -->|yes| Ret
  Dedup -->|no| Rep{"id not in {0x8C..0x8E, 0x9E}?"}
  Rep -->|yes| Rm["UnitRemoveOverlayId(u, id)"]
  Rep -->|no| Alloc["AllocZero(0xA8) OverlayNode"]
  Rm --> Alloc
  Alloc --> Celf["maxFrameFp = OverlayCelFrames(u, node)<br/>(celFrames #lt;#lt; 8, NOT Overlay.Frames)"]
  Celf --> ModeInit["mode==2: p1=1; mode==6: frameFp=RNG(localPlr)<br/>else: p1,p2,p3"]
  ModeInit --> Pos["xOffset, yOffset + Height1..4 (or +75)<br/>optional LightCreate / LightSetTargetRadius"]
  Pos --> Link["Prepend to UnitGfxData.overlayList<br/>mode==8: OverlayInitStateSlot"]
  Link --> Jitter["Optional startJitter / rateJitter on localPlr+0x20<br/>animRate = AnimRate #lt;#lt; 4 (+ jitter)"]
```

```
A1. OverlayCreate(u: Unit*, id: i32, mode: i32, startJitter: i32,
                  p1: i32, p2: i32, p3: i32, rateJitter: i32):                [C] creation, celFrames, height, light, mode-6 RNG; [I] guards, stack exemptions, OverlayHeight==0, rateJitter
  1. if id < 0 or id ≥ g_nOverlay: return
  2. rec: OverlayRec* ← &g_pOverlay[id]                                       ; 0x84-byte record
  3. if HasExpansionMpq() = 0 and rec.version ≥ 100: return                   ; +0x42 u16
  4. if u ≠ NULL:
       if (u.flags2 & 0x40000) ≠ 0: return
       if u.type = 1 and MonStats2FlagTest(u.classId, 2) ≠ 0: return          ; noOvly (+0x004 bit 2)
  5. if mode = 8 and UnitHasOverlayId(u, id) ≠ 0: return                      ; deduplicate mode-8 state overlay
  6. if not (0x8C ≤ id ≤ 0x8E or id = 0x9E):                                  ; Bone Armor / Hand of God may stack
       UnitRemoveOverlayId(u, id)                                             ; replace existing same id
  7. n: OverlayNode* ← AllocZero(0xA8)
     n.mode ← mode; n.overlayId ← id
  8. n.maxFrameFp ← OverlayCelFrames(u, n)                                    ; celFrames << 8 (or 1 on load fail), NOT Overlay.Frames!
  9. if mode = 2:      n.param1 ← 1
     else if mode = 6: n.frameFp ← RNG_RangeB(&localPlr.seed, n.maxFrameFp)   ; draw#1 (client localPlr+0x20)
     else:             n.param1 ← p1; n.param2 ← p2; n.param3 ← p3
 10. hIdx: i32 ← UnitOverlayHeight(u)                                         ; 1 player, MonStats2.OverlayHeight − 1 monster, 0 other
     hAdj: i32 ← (hIdx = -1) ? 0x4B : rec.Height[hIdx]                        ; +75 px for OverlayHeight == 0, else Height1..4 (+0x5C..+0x68)
     n.xOffset ← rec.Xoffset                                                  ; +0x54
     n.yOffset ← rec.Yoffset + hAdj                                           ; +0x58
 11. if rec.Radius ≠ 0:                                                       ; +0x74
       n.light ← LightCreate(u, lightType, rec.InitRadius, 0xFF, rec.Red, rec.Green, rec.Blue)
       if rec.Radius ≠ rec.InitRadius:
         LightSetTargetRadius(n.light, rec.Radius)                            ; clamp(r, 1, 18) × 8
 12. n.preDraw ← (u32) rec.PreDraw                                            ; +0x48 read as u8
     n.next ← u.gfxData.overlayList; u.gfxData.overlayList ← n                ; prepend to list (+0x2C)
 13. if mode = 8:
       n.stateId ← p1; OverlayInitStateSlot(u.gfxData, n)
 14. if startJitter ≠ 0:
       n.frameFp ← RNG_RangeB(&localPlr.seed, startJitter << 8)               ; draw#2 (client localPlr+0x20)
 15. n.animRate ← rec.AnimRate << 4                                           ; +0x6C
     if rateJitter ≠ 0:
       n.animRate ← n.animRate + RNG_RangeB(&localPlr.seed, rateJitter << 4)  ; draw#3 (client localPlr+0x20)
 16. n.loopWaitMs ← rec.LoopWaitTime                                          ; +0x78
```

- A2. **`OverlayCelFrames` reads the sprite file, never `Overlay.Frames`.** `OverlayCelFrames` builds a `GfxCelDesc+0x00` with `unitType = 6` (`DATA\GLOBAL\OVERLAYS\<Filename>.dcc/.dc6`, including subdirectories such as `Expansion\PsyHammerOverlay` for row `192`), loads the cel header, and returns `celFrames << 8` (or `1` on failure). Live sessions verified `108/108` calls and separated `celFrames << 8` from `Overlay.Frames << 8` on `21/108` calls across `7` stock rows (`[33, 57, 58, 66, 68, 81, 149]`, e.g., `ice_cast_3` `16` vs `15`, `fire_hit` `12` vs `8`, `battlecry` `20` vs `15`). [C] (`OverlayCelFrames`) `Overlay.Frames (+0x44)` is referenced only by a dead getter (`0` callers); `Overlay.Dir (+0x50)`, `Open (+0x51)`, and `Beta (+0x52)` have no reader in creation, ticking or drawing, whereas `Overlay.txt:NumDirections` (`+0x80`) is read by `OverlayNumDirs`. [I] (`OverlayNumDirs`)

### B. Per-frame ticking, lifecycle modes `0..9` and mode-8 state rotation

```mermaid
flowchart TD
  Tick["OverlayTick (per ClientUnitUpdate)"] --> Guard{"node.lastTickMs == GetTickCount()?"}
  Guard -->|yes| Next["Next node"]
  Guard -->|no| Pre["Pre-advance check (modes 0, 1, 2, 6, 8)"]
  Pre -->|"expired"| Del["OverlayDelete -> restart list walk"]
  Pre -->|"mode 6 waiting"| Next
  Pre -->|"active"| Adv["frameFp += animRate"]
  Adv --> Wrap{"frameFp >= maxFrameFp?"}
  Wrap -->|no| Next
  Wrap -->|yes| Post["Post-wrap action (modes 1..9)"]
  Post --> Next
```

```
B1. OverlayTick(u: Unit*):                                                    [C] modes 2, 3, 4, 6, 8, 9 over 6 542 live ticks; [I] modes 0, 1, 5, 7 and same-ms guard
  1. now: u32 ← GetTickCount()
  2. Walk node through u.gfxData.overlayList (restarting from head after any OverlayDelete):
     2a. if node.lastTickMs = now: continue                                   ; same-ms double-tick guard
         node.lastTickMs ← now
     2b. Run pre-advance check by node.mode (table below):
         - if expired: OverlayDelete(u, node); restart walk
         - if mode = 6 and param1 = 0 and (now − waitStartMs < loopWaitMs): continue
         - if mode = 6 and param1 = 0 and (now − waitStartMs ≥ loopWaitMs): param1 ← 1
     2c. node.frameFp ← node.frameFp + node.animRate
     2d. if node.frameFp ≥ node.maxFrameFp:
           run post-wrap transition by node.mode (table below)
```

| Mode | Pre-advance check | On `frameFp ≥ maxFrameFp` | Typical producer | Tag |
|---:|---|---|---|---|
| `0` | delete if `UnitGfxMode(u) ≠ param1` | none (stops drawing once `frameFp >> 8 ≥ maxFrameFp >> 8`) | mode-locked effects | [I] |
| `1` | decrement `param1`; delete if old `param1 = 0` | `frameFp ← frameFp − maxFrameFp` (loop) | timed overlays | [I] |
| `2` | delete if `param1 = 0` | `param1 ← 0` (deleted next tick) | one-shot casts, `ProgOverlay`, hit/bleed | [C] |
| `3` | none | `frameFp ← frameFp − maxFrameFp` (infinite loop) | non-cycling state/object/aura loops | [C] |
| `4` | none | delete self; spawn mode `3` for `param1` and `param2` (each if `≠ −1`) | `castoverlay → overlay1/2`, `removerlay` (`p1 = p2 = −1`) | [C] |
| `5` | none | `animRate ← 0; frameFp ← maxFrameFp − 1; param1 ← 1` (freeze last frame) | Anya `ice_cage`, Duriel death | [I] |
| `6` | if `param1 = 0`: wait until `now − waitStartMs ≥ loopWaitMs`, then `param1 ← 1` | `frameFp ← frameFp − maxFrameFp; param1 ← 0; waitStartMs ← now` | ground `itemgleam` (`4 000` ms) | [C] |
| `7` | none | delete self; spawn mode `4` with hardcoded `p1 = 0x8D`, `p2 = 0x8E` | Bone Armor tier spawn (`StateCltBoneArmor`) | [I] |
| `8` | delete if `not UNIT_HasState(u, stateId)`; if `isShowing ≠ 0`, `param1 += 1` and at `50` call `OverlayRotateState` | `frameFp ← frameFp − maxFrameFp` (loop) | cycling state auras/curses (`StateApplyOverlays`) | [C] |
| `9` | none | delete self; if `UNIT_HasState(u, param3)`, spawn mode `8` (`stateId = param3`) for `param1` and `param2` (each if `≠ −1`) | cycling state `castoverlay → overlay1/2` (`StateApplyOverlays`) | [C] |

- B2. **Mode-8 50-tick state-overlay rotation (`OverlayRotateState`).** When multiple cycling states are active on a unit, all mode-8 nodes sharing a `stateId` share `isShowing` (`+0x3C`) and tick counter `param1` (`+0x08`); only one `stateId` has `isShowing = 1` at any time. On tick `50`, `OverlayRotateState` sets `param1 ← −1, isShowing ← 0` on all nodes of the current `stateId`, finds the smallest `stateId > current` present in `overlayList` (wrapping to the smallest `stateId` overall), and activates all mode-8 nodes with that `stateId` (`4/4` live rotations matched `32 → 51 → 26 → 32`, `ov_rot_reverse` fails `4/4`). [C] (`OverlayRotateState`) `OverlayInitStateSlot` assigns the initial slot on creation, and `OverlayDelete` frees any attached `LightNode` (`LightFree`) and rotates mode-8 if the deleted node was active. [I] (`OverlayInitStateSlot`, `OverlayDelete`, `LightFree`)
- B3. **Removal matches pending chained IDs (`UnitRemoveOverlayId`).** Removing an `overlayId` deletes the first node whose `node.overlayId = id` **or** whose mode is `4` or `9` with pending `param1 = id` or `param2 = id`; `UnitClearOverlays` deletes every node and frees every light on the unit. [I] (`UnitRemoveOverlayId`, `UnitClearOverlays`)

### C. Rendering (`PreDraw`, `Trans` and HUD charge icons)

- C1. **Two-pass `PreDraw` draw split (`UnitOverlayDraw`).** `CompositeUnitDraw` calls `UnitOverlayDraw` with `preDraw = 1` before the COF layer walk and `preDraw = 0` after (`4 696/4 696` live draws verified). Each walk skips a node if `(node.preDraw = 0) = (preDraw ≠ 0)`, or `mode = 6 and param1 = 0` (waiting in `LoopWaitTime`), or `mode = 8 and isShowing = 0` (rotated out), or `(frameFp >> 8) ≥ (maxFrameFp >> 8)`. Otherwise it submits `GfxCelDesc` (`unitType = 6`, `overlayId = node.overlayId`, `frame = frameFp >> 8`, `direction = UnitGetDirection(u)`) to `DrvDrawCel` at `(x + node.xOffset, y + node.yOffset)` with `draw_mode = rec.Trans (+0x7C)` and `shift = NULL`. [C] pass ordering, `Trans`, `shift = NULL` (`UnitOverlayDraw`, `CompositeUnitDraw`, `Overlay.txt:PreDraw`, `Overlay.txt:Trans`)
- C2. **Anchor offsets and perspective fix.** Screen `(x, y)` comes from the unit's screen anchor (or perspective projection + `y + 16`), adjusted by client offsets (//) and `y − 8` when `localPlayerPerspectiveFix ≠ 0`; ground items (`type = 4`) draw `itemgleam` at `(overrideX, overrideY)` when provided. Non-composite units run a single overlay pass. [I] (`UnitOverlayDraw`)
- C3. **`Overlay.LocalBlood` dead-result bug**. When `Overlay.txt:LocalBlood` (`+0x81`) `≠ 0` and `GetLocalBloodFlag` returns non-zero, `UnitOverlayDraw` calls `GetGreenBloodMap` into `EAX`, immediately overwrites `EAX` with `node` (`mov eax, [ebp-0x8]`), and pushes a literal `0` (`NULL`) as the shift-map argument to `DrvDrawCel`. All four stock `LocalBlood = 1` overlay rows (`durieldead_fwd`, `durieldead_rear`, `tentacleheadbloodripple`, `suicide_death`) therefore never receive `greenblood.dat`. [I]
- C4. **Assassin HUD charge-up overlays (`States.pgsvoverlay`).** `HudChargeOverlaysDraw` scans the progressive-state table (`g_DataTables + 0x16C`, count `+0x170`) and, for each active state on the local player with charge stat `1..3`, calls `OverlayDrawSingle` at the bottom-right HUD slot (drawing both `preDraw = 0` and `preDraw = 1` passes with fixed light `0x80` and `shift = NULL`). [I] (`HudChargeOverlaysDraw`, `OverlayDrawSingle`, `States.txt:pgsvoverlay`)

### D. Triggers: S2C state packets (`0xA7`–`0xAA`), missiles, skills, objects and items

```mermaid
flowchart LR
  Pkt["S2C 0xA7 / 0xA8 / 0xAA"] --> Add["StateAddClient<br/>bit + UnitUpdateStateColor + StateApplyOverlays"]
  Add --> Act["StateRunCltActive<br/>BoneArmor / CycloneArmor / ChargeOverlay"]
  PktEnd["S2C 0xA9 (EndState)"] --> EndFn["StateRunCltEnd"]
  EndFn --> Rem["StateRemoveClient<br/>removerlay 1ofN + remove overlay1/2 variants"]
  Add --> Ovl["OverlayCreate"]
  Act --> Ovl
  Rem --> Ovl
  Miss["Missiles.ProgOverlay / Skills.* /<br/>Objects.IsOverlay / Ground itemgleam"] --> Ovl
```

```
D1. StateApplyOverlays(u: Unit*, stateId: i32):                               [I]
  1. if (States[stateId].flags & 0x08) ≠ 0: return                            ; no_overlay (+0x14 bit 3)
  2. castId: i32 ← States[stateId].castoverlay                                ; +0x0A
     ov1:    i32 ← States[stateId].overlay1                                   ; +0x02
     ov2:    i32 ← States[stateId].overlay2                                   ; +0x04
  3. For each id in [castId, ov1, ov2] (in that exact order), if id ≥ 0:
       n: i32 ← OverlayGet1ofN(id)                                            ; +0x4C (default 1)
       id ← id + RNG_RangeB(&u.seed, n)                                       ; draw#1..#3 (client unit+0x20)
  4. cycling: bool ← StateIsCycling(stateId)
     if cycling and UnitHasAnotherCyclingState(u, stateId):
       castId ← -1                                                            ; suppress castoverlay when already cycling
  5. if castId ≠ -1:
       OverlayCreate(u, castId, cycling ? 9 : 4, 0, ov1, ov2, stateId, 0)
     else:
       if ov1 ≠ -1: OverlayCreate(u, ov1, cycling ? 8 : 3, 0, stateId, 0, 0, 0)
       if ov2 ≠ -1: OverlayCreate(u, ov2, cycling ? 8 : 3, 0, stateId, 0, 0, 0)
```

- D2. **S2C state packets `0xA7`–`0xAA` and `States.cltactivefunc`/`cltendfunc`.**
  - `0xA7` (`CltPktA7DelayedState`) calls `StateAddClient` then `StateRunCltActive`; `0xA8` (`CltPktA8SetState`) and `0xAA` (`CltPktAAStateList`, looping 8-bit `stateId < 0xFF`) insert the 9-bit stat delta decode between `StateAddClient` and `StateRunCltActive`.
  - `StateAddClient` skips dead units when `States.hide_dead` (`+0x14` bit 7) is set, sets the client state bit, updates `unit+0x6C` (`colorshift`) via `UnitUpdateStateColor` when `States.colorshift ≠ 0`, and runs `D1`.
  - `StateRunCltActive` dispatches `States.txt:cltactivefunc`, driving `StateCltBoneArmor` (tiers `1..3` from stats `132`/`133` using `overlay1..4`/`castoverlay`, spawning modes `7` and `4`), `StateCltCycloneArmor` (tiers `1..3` over `overlay1..3`, mode `3`), and `StateCltChargeOverlay` (Maul/Feral Rage ranges `[overlay1..overlay2]` and `[overlay3..overlay4]`, mode `3`).
  - `0xA9` (`CltPktA9EndState`) runs `StateRunCltEnd`, then `StateRemoveClient` clears the state bit, refreshes `unit+0x6C`, spawns `States.txt:removerlay` (`+0x0C`) as mode `4` (`p1 = p2 = −1`) after rolling `1ofN` on `u.seed`, and removes `overlayId .. overlayId + 1ofN − 1` of `overlay1`/`overlay2` via `UnitRemoveOverlayVariants`. [I]
- D3. **Missile, skill, object, item and monster triggers.**
  - **Missiles (`Missiles.txt:ProgOverlay`, `+0x36`):** client hit handlers (Holy Bolt ally heal, Chain Lightning, firehead) attach `ProgOverlay` to the hit unit as mode `2` when `ProgOverlay > 0`.
  - **Skills:** spawns `ItemCastOverlay` (`+0x124`) / `Skills.castoverlay` as mode `2`; // spawn `Skills.txt:tgtoverlay` (`+0x108`) on target as mode `2`; / spawn `cltoverlaya`/`cltoverlayb` as mode `2`.
  - **Objects & ground items:** / spawn mode-`3` looping overlays on `Objects.IsOverlay` (`+0x1B5`) shrine/portal/torch classes; spawns mode-`6` `itemgleam` (`LoopWaitTime = 4 000` ms, `startJitter = 8`) on ground items (mode `3` or landing `5 → 3`); spawns mode-`2` elemental hit overlays on damage/death; spawns class-specific monster overlays on client creation. [I]

## Outputs

- **Attached `OverlayNode` (`A1`)**: prepended `0xA8`-byte node on `UnitGfxData.overlayList` with `maxFrameFp`, `animRate`, `(xOffset, yOffset)`, `preDraw`, `loopWaitMs`, and optional `LightNode` (`curRadius`, `targetRadius`, RGB). [C] (`OverlayCreate`)
- **Per-tick animation state (`B1`, `B2`)**: updated `frameFp`, mode transitions (`4 → 3`, `7 → 4`, `9 → 8`), mode-6 sleep/wake cycle, and active mode-8 `stateId`. [C] modes `2, 3, 4, 6, 8, 9`, [I] modes `0, 1, 5, 7`
- **Overlay cel submissions (`C1`)**: `DrvDrawCel` calls before (`PreDraw = 1`) and after (`PreDraw = 0`) unit layers with `draw_mode = Overlay.Trans` and `shift = NULL`. [C] (`UnitOverlayDraw`)

## Worked example

Observed in live single-player Normal sessions:

1. **`OverlayCelFrames` vs `Overlay.Frames` (`108/108` live, `21` separating hits):** On `Battle Cry` (`OV[149]`, `battlecry`), the cel header has `20` frames (`maxFrameFp = 20 << 8 = 5 120`), whereas `Overlay.txt` `Frames = 15` (`3 840`); `OverlayCreate` stores `5 120`. Likewise `ice_cast_3` uses `16 << 8` vs table `15`, and `fire_hit` uses `12 << 8` vs table `8`. [C] (`OverlayCelFrames`)
2. **Mode-6 `itemgleam` RNG and `4 000 ms` cycle:** Dropping a Town Portal scroll in Act IV town invokes `OverlayCreate` with `mode = 6`, `startJitter = 8`, `LoopWaitTime = 4 000` ms. It draws `RNG_RangeB(&localPlr.seed, maxFrameFp)` at step 9 and overwrites `frameFp` with `RNG_RangeB(&localPlr.seed, 8 << 8)` at step 14 (stepping `localPlr+0x20` twice). Once `frameFp` wraps past `maxFrameFp`, `OverlayTick` sets `param1 ← 0` and `waitStartMs ← tickMs`, suppressing draws until `tickMs − waitStartMs ≥ 4 000`. [C] (`OverlayCreate`, `OverlayTick`)
3. **Mode-8 50-tick rotation (`4/4` live):** Casting `Shout` (`stateId = 26`), `Battle Orders` (`32`), and `Battle Command` (`51`) on `CltVisBar` attaches all three via mode `9` (`castoverlay`) → mode `8`. Every `50` ticks, `OverlayRotateState` advances strictly upward in `stateId` and wraps: `32 → 51 → 26 → 32`. [C] (`OverlayRotateState`)

## Reimplementation notes

- **`Overlay.Frames` (`+0x44`) is unused at runtime; frame count always comes from the cel file.** `OverlayCelFrames` returns `celFrames << 8` (`1` on load failure), differing from `Overlay.Frames` on `21/108` live creations across `7` stock rows; `Overlay.Dir`, `Open`, and `Beta` likewise have no runtime reader in overlay lifecycle or draw code. [C] `celFrames << 8`, [I] dead getter / unused columns
- **`Overlay.LocalBlood = 1` never applies `greenblood.dat` due to a register overwrite bug.** `UnitOverlayDraw` calls `GetGreenBloodMap` into `EAX`, immediately overwrites `EAX` with `node`, and pushes literal `0` (`NULL`) to `DrvDrawCel`. [I]
- **`OverlayCreate` replaces any existing overlay with the same ID except Bone Armor (`0x8C..0x8E`) and Hand of God (`0x9E`), and mode-6 with `startJitter != 0` steps `localPlr+0x20` twice.** Mode 6 draws an initial `frameFp` from `localPlr+0x20` at step 9 and then overwrites it with a second `localPlr+0x20` draw when `startJitter ≠ 0` at step 14 (e.g., `itemgleam` `startJitter = 8`). [C] mode-6 double draw, [I] stack exemptions
- **`MonStats2.OverlayHeight = 0` adds `+75` px (`+0x4B`), not `Height1`.** `UnitOverlayHeight` returns `OverlayHeight − 1`, so `0` maps to `-1` (`+0x4B`) while `1..4` index `Height1..4`; players always use index `1` (`Height2`) and items/other units use `0` (`Height1`). [C] players/items/monsters `1..4`, [I] `OverlayHeight == 0 → +0x4B`
- **`OverlayTick` guards against same-millisecond double ticks via `GetTickCount()`, and mode-8 rotates in ascending `stateId` order every `50` ticks.** When a mode-6 wait expires and wraps on the same tick, `param1` resets to `0` and `waitStartMs ← tickMs` immediately. [C] mode-6 wrap & mode-8 50-tick ascending rotation (`OverlayTick`, `OverlayRotateState`), [I] same-ms `GetTickCount()` guard
- **Mode `7` hardcodes Bone Armor overlay IDs `0x8D` and `0x8E` on wrap**, ignoring its node's `param1`/`param2`. [I] (`OverlayTick`)
