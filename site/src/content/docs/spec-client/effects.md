---
title: "Client skill and missile effects (`Clt*` dispatch, local unit isolation and catalogue)"
sidebar:
  order: 5
---

## Purpose

When the client receives a skill start (`S2C 0x4C`/`0x4D`), an item/proc skill trigger (`S2C 0x99`/`0x9A`), a server missile spawn (`S2C 0x73`), an animation action frame, or a per-frame client state/missile tick, it runs client-only visual effects — spawning cosmetic client missiles, overlays, dynamic lights, sounds and camera shakes without touching server game logic. This spec defines all five client dispatch tables (`g_CltSkillStFuncs`, `g_CltSkillDoFuncs`, `g_CltStateEventFuncs`, `g_CltMissileDoFuncs`, `g_CltMissileHitFuncs`), the client-local unit ID sequence and bit-21 hash-table partition that prevent client cosmetic missiles from colliding with server unit IDs, the complete RNG isolation from D2Game server seeds, and the grouped + per-slot specification of **100%** of stock-referenced client skill and missile functions.

## Entry points

| When | Function | Tag |
|---|---|---|
| S2C `0x4C`/`0x4D` skill-cast start notification | `ClientSkillStartPacket`, `CltSkillStartTarget`, `CltSkillStartXY`, `CltSkillStart` | [C] dispatch, [I] wrappers/checks |
| Action frame or S2C `0x99`/`0x9A` skill/item do dispatch | `CltSkillDo`, `CltSkillTrigger`, `CltSkillTriggerUnit`, `CltSkillTriggerXY` | [C] bounds & `ItemCltEffect`, [I] trigger/sounds |
| Progressive charge-up & Assassin finisher client release | `CltSkillPrgSingle`, `CltSkillPrgFinisher` | [I] |
| Per-frame active state effect tick & state event register | `CltStateCltDoTick`, `CltStateRegisterEvent` | [C] tick, [I] register |
| Allocate local client unit ID & partition into local/server hash | `ClientUnitCreateLocal`, `ClientUnitHashInsert`, `ClientUnitRemoveLocal`, `ClientUnitRemoveServer` | [C] local alloc/insert/remove, [I] server remove |
| Create client missile (direct, sub-missile, lobbed) & pierce prediction | `ClientMissileCreate`, `ClientMissileCreateSub`, `ClientMissileCreateLob`, `ClientMissilePierceInit`, `ClientMissileFlicker` | [C] flicker, [I] create/pierce |
| Per-frame client missile tick and hit/end dispatch | `CltMissileDo`, `CltMissileHit`, `ClientMissileDestroy` | [C] do/hit dispatch, [I] destroy |
| Client viewport screen shake start / stop | `ClientScreenShake`, `ClientScreenShakeStop` | [I] |

## Inputs

### Tables

| Anchor | Used for |
|---|---|
| `Skills.txt:cltstfunc`, `Skills.txt:cltdofunc`, `Skills.txt:cltprgfunc1`, `Skills.txt:ItemCltEffect` | Client start (`+0xF2`), do (`+0xF4`), progressive charge (`+0xF6..+0xFA`), and item-proc override (`+0x16C`) function indices |
| `Skills.txt:cltmissile`, `Skills.txt:cltmissilea`, `Skills.txt:cltcalc1`, `Skills.txt:LineOfSight`, `Skills.txt:stsound`, `Skills.txt:dosound`, `Skills.txt:castoverlay`, `Skills.txt:tgtoverlay`, `Skills.txt:ItemCastSound`, `Skills.txt:ItemCastOverlay` | Client skill missiles (`+0xE8..+0xF0`), client calc formulas (`+0x114..+0x11C`), LOS/town gates, sounds and overlays |
| `Missiles.txt:pCltDoFunc`, `Missiles.txt:pCltHitFunc`, `Missiles.txt:CltSubMissile1`, `Missiles.txt:CltHitSubMissile1`, `Missiles.txt:HitSubMissile1`, `Missiles.txt:CltParam1`, `Missiles.txt:cHitPar1`, `Missiles.txt:CltCalc1`, `Missiles.txt:SHitCalc1`, `Missiles.txt:ProgOverlay`, `Missiles.txt:Light`, `Missiles.txt:Flicker`, `Missiles.txt:Town`, `Missiles.txt:Pierce` | Client missile tick/hit function indices (`+0x08`, `+0x0A`), sub-missiles, parameters, calcs (`CHitCalc1` unread), light flicker, town/pierce flags |
| `States.txt:cltactivefunc`, `States.txt:clteventfunc` | Per-frame client state effects (`+0x34` → `g_CltSkillDoFuncs[85..90]`) and client hit event (`+0x36` → `g_CltStateEventFuncs[1]`) |

### Runtime state

| State | Type | Source |
|---|---|---|
| `g_ClientLocalUnitIdSeq` | `u32` (init `1`) | Monotonic counter incremented by `ClientUnitCreateLocal` (wraps `0xFFFFFFFF → 0`) |
| `g_ClientLocalUnitHash` | `Unit*[6][128]` (`0xC00` B) | Hash table for client-local units (`unit.flags & 0x200000 ≠ 0`); `+0xE4` descending-GUID chains |
| `g_ClientServerUnitHash` | `Unit*[6][128]` (`0xC00` B) | Hash table for server-synced client units (`unit.flags & 0x200000 = 0`); same geometry |
| Client seeds (`caster+0x20`, `missile+0x20`, `clientRoom+0x6C`, `localPlr+0x20`, ephemeral stack seeds) | `Seed64` | Completely isolated from D2Game server seeds |

### Constants

#### Five client dispatch tables

| Table symbol | Base VA | Bound | Non-null | Stock IDs | Notable quirks | Tag |
|---|---|---:|---:|---:|---|---|
| `g_CltSkillStFuncs` | — | `70` | `53` | `51` (`50` + `1` OOB) | Stock skill `285` (`Baal Corpse Explode`) has `cltstfunc = 82 ≥ 70` (skipped); unused `10, 16, 43` | [I] (`g_CltSkillStFuncsCount`) |
| `g_CltSkillDoFuncs` | — | `130` | `96` | `87` skill + `6` state | Shared by `cltdofunc` (`74`), `cltprgfunc1..3` (`12`), `ItemCltEffect` (`10, 96`), `States.cltactivefunc` (`85..90`); unused `65, 80, 82` (`82` = orphaned skill `285`) | [C] bounds, [I] full table (`g_CltSkillDoFuncsCount`) |
| `g_CltStateEventFuncs` | — | `2` (imm `< 2`) | `1` | `1` (`chillingarmor`) | Slot `1` = `CltStateEvent01ChillingArmor` | [I] (`g_CltStateEventFuncs`) |
| `g_CltMissileDoFuncs` | — | `91` | `68` | `65` | **No null check before `jmp eax`** slots `0` and `69..90` are `NULL`; unused `12, 14, 67` | [C] dispatch, [I] full table (`g_CltMissileDoFuncsCount`) |
| `g_CltMissileHitFuncs` | — | `81` | `47` | `46` (`45` + `1` NULL) | Slot `11` (`desertfireball`) is `NULL` (safely skipped); row `568` `*16` (`-584`) rejected by `s16 > 0`; unused `4, 64` | [C] dispatch, [I] full table (`g_CltMissileHitFuncsCount`) |

Across all four main tables, all `264` non-null entries point to distinct functions (`0` shared pointers). [I] (`g_CltSkillStFuncs`, `g_CltSkillDoFuncs`, `g_CltMissileDoFuncs`, `g_CltMissileHitFuncs`)

#### Freezing Arrow / Glacial Spike shard tables

| Symbol | Value | Anchor | Tag |
|---|---|---|---|
| `g_FreezingShardDx` | `i32[8] = {0, 1, 1, 1, 0, -1, -1, -1}` | `CltMissHit14FreezingArrow` | [C] |
| `g_FreezingShardDy` | `i32[8] = {1, 1, 0, -1, -1, -1, 0, 1}` | `CltMissHit14FreezingArrow` | [C] |
| `g_FreezingShardPatterns` | `3 × 20` B: `{4, {0,1,4,5}}`, `{4, {0,2,4,6}}`, `{3, {0,3,5}}` | `CltMissHit14FreezingArrow` | [C] |

## Algorithm

### A. Client dispatch architecture and RNG seed isolation

```mermaid
flowchart TD
  S2C4C["S2C 0x4C / 0x4D"] --> StWrap["CltSkillStartTarget / XY"]
  StWrap --> CltSt["CltSkillStart"]
  CltSt --> StTbl["g_CltSkillStFuncs (bound 70)"]
  Anim["Anim action frame"] --> CltDo["CltSkillDo"]
  S2C99["S2C 0x99 / 0x9A"] --> Trig["CltSkillTrigger"]
  Trig --> CltDo
  Prg["CltSkillPrgSingle / Finisher"] --> DoTbl["g_CltSkillDoFuncs (bound 130)"]
  StTick["CltStateCltDoTick"] --> DoTbl
  CltDo --> DoTbl
  CltDo --> MissCreate["ClientMissileCreate"]
  S2C73["S2C 0x73 (MissileData)"] --> MissCreate
  MissCreate --> LocalAlloc["ClientUnitCreateLocal (g_ClientLocalUnitIdSeq, flags bits 21-22)"]
  LocalAlloc --> HashIns["ClientUnitHashInsert"]
  HashIns -->|"flags bit 21 == 1"| LocHash["g_ClientLocalUnitHash"]
  HashIns -->|"flags bit 21 == 0"| SrvHash["g_ClientServerUnitHash"]
  MissTick["Client missile tick"] --> MDo["CltMissileDo"]
  MDo --> MDoTbl["g_CltMissileDoFuncs (bound 91, no NULL check)"]
  MissEnd["Client missile hit / end"] --> MHit["CltMissileHit"]
  MHit --> MHitTbl["g_CltMissileHitFuncs (bound 81, NULL checked)"]
```

- A1. **Complete RNG isolation from D2Game server seeds.** Tracing the binary-wide call graph from all `264` non-null table functions plus `11` dispatchers and creators visits `2 233` reachable functions and `97` RNG-stepping functions, reaching **`0`** functions inside the D2Game server range. Every client RNG draw steps only (a) client `caster+0x20`, (b) client `missile+0x20`, (c) client `clientRoom+0x6C`, (d) client `localPlr+0x20`, or (e) an ephemeral stack seed initialized from a deterministic value (`caster.initSeed`, `caster.guid + target.guid`, `target.x`, or `pierce_idx`). [I] Across all live skill and missile dispatches (`4` `CltSkillStart`, `19` `CltSkillDo`, `385` `CltStateCltDoTick`, `838` `CltMissileDo`, `87` `CltMissileHit`), every dispatched unit had `pGame = 0`. [C]

### B. Client-local unit ID allocation, bit-21 hash partition and missile creation

```
B1. ClientUnitCreateLocal(unitType: i32, classId: i32, x: i32, y: i32, ...) → Unit*:
                                                                              [C] ID seq, wrap, flags; [I] init/register
  1. g_ClientLocalUnitIdSeq ← g_ClientLocalUnitIdSeq + 1                      ; u32 wrap: 0xFFFFFFFF → 0
     guid: u32 ← g_ClientLocalUnitIdSeq
  2. Allocate unit (ClientMonCreate for unitType = 1, else UNIT_Alloc).
  3. unit.flags ← unit.flags | (1 << 21) | (1 << 22)                          ; bit 21 = client-local, bit 22 = client-only cosmetic
  4. Initialize via UnitInit (seeds unit+0x20 from clientRoom+0x6C)
     and register via ClientUnitRegister → B2.

B2. ClientUnitHashInsert(unit: Unit*) → i32:                                  [C]
  1. tbl ← ((unit.flags >> 21) & 1) ≠ 0 ? g_ClientLocalUnitHash : g_ClientServerUnitHash
  2. head ← &tbl[unit.type][unit.guid & 0x7F]                                 ; 6 types × 128 buckets × 4 B = 0xC00 B
  3. Search chain via unit+0xE4 (ClientUnitHashLookup): if unit.guid already present, return 0.
  4. Insert unit into chain in strictly descending unit.guid order; return 1.
```

- B3. **Owner lookup and removal mirror bit 21.** `ClientUnitFindOwner` looks up `ownerType = 3` (missiles) in `g_ClientLocalUnitHash[3]` and all other owner types in `g_ClientServerUnitHash`. On missile destruction (`CltMissileHit` / `ClientMissileDestroy`), `(unit.flags >> 21) & 1 ≠ 0` routes to `ClientUnitRemoveLocal` (`868/868` live local missile removals, `0` server removals) and `0` routes to `ClientUnitRemoveServer`. [C] local removal split (`CltMissileHit`, `ClientUnitRemoveLocal`), [I] owner lookup & destroy helper (`ClientUnitFindOwner`, `ClientMissileDestroy`)
- B4. **Master client missile creation (`ClientMissileCreate`), pierce prediction and light flicker.**
  1. Calls `B1`, attaches owner (`+0x94/+0x98`, `flagsEx |= 0x400`), skill/level (`missileData+0x0A/+0x0C`), and lifetime `LevRange × level + Range` (or caller override).
  2. Velocity is `((VelLev × level) ÷ 8 + Vel) << 8`, scaled by Slow Missiles (state `87` stat `161`) if `CanSlow`, then multiplied by **`75 ÷ 100`** (matching the server `× 75 ÷ 100` factor).
  3. Calls `ClientMissilePierceInit`: if `Missiles.txt:Pierce` (`+0x04` bit 2) is set and owner is a player or monster, sums caster stats `166` (`skill_pierce`) and `156` (`item_pierce`), initializes an **ephemeral stack seed** via `RNG_SeedInit(&localSeed, baseStat328)` (where stat `328` `pierce_idx` is forced to `0` for remote players), rolls up to `4` times (`RNG_Range(&localSeed, 100) < chance`), and stores the predicted count in missile stat `328` without mutating any unit or game seed. On hit, `ClientMissilePierceConsume` decrements missile stat `328` and suppresses local destroy while `> 0`.
  4. Attaches light (`Light`, `Red`, `Green`, `Blue`), starts `TravelSound`, and if creation flag `0x2000` is set draws `RNG_Range(&missile.seed, 64)` for a random initial direction. (`S2C 0x73` `CltPkt73MissileData` additionally draws `RNG_RangeB(&missile.seed, maxFrameFp >> 8)` to randomize start frame.) [I] (`ClientMissileCreate`, `ClientMissilePierceInit`, `ClientMissilePierceConsume`)
  5. **`ClientMissileFlicker`:** whenever `missile.light ≠ NULL`, `rec.Flicker > 0`, and `(missile.frameFp & 0x300) = 0` (every 4th animation frame), updates light target radius via `LightSetTargetRadius(missile.light, rec.Light + RNG_RangeB(&missile.seed, rec.Flicker))` (`16/16` emulated; mask `0x100` mutation fails `1`). [C] up to `LightSetTargetRadius` (`ClientMissileFlicker`)

### C. Skill and missile dispatchers (`CltSkillStart`, `CltSkillDo`, `CltMissileDo`, `CltMissileHit`)

```
C1. CltSkillStart(caster: Unit*, skillId: i32, level: i32, ...) → i32:        [C] dispatch; [I] LOS/town/sounds
  1. Validate 0 ≤ skillId < SkillsCount.
  2. If LineOfSight (+0x18F) ∈ 1..5: run collision line test; any other non-zero value rejects.
  3. Check town legality (InTown +0x05 bit 0); set animation mode/sequence; clear prior skill state.
  4. stIdx: i32 ← (i16) Skills[skillId].cltstfunc                             ; +0xF2
     if 0 ≤ stIdx < g_CltSkillStFuncsCount (70) and g_CltSkillStFuncs[stIdx] ≠ NULL:
       ok ← g_CltSkillStFuncs[stIdx](caster, skillId, level)
       if ok = 0: clear used skill; if stsuccessonly (+0x05 bit 4), return 0.
  5. Play stsound (or ItemCastSound if itemGuid ≠ -1), optional weaponsnd, stsoundclass;
     spawn castoverlay (or ItemCastOverlay) mode 2; attach pre-cast light from cltmissile.

C2. CltSkillDo(caster: Unit*, skillId: i32, level: i32, isItemCast: i32) → i32:
                                                                              [C] bounds & ItemCltEffect override; [I] cltmissile/sounds/delay
  1. if skillId < 0 or skillId ≥ SkillsCount: return 0
  2. doIdx: i32 ← (i16) Skills[skillId].cltdofunc                             ; +0xF4
     if doIdx < 0 or doIdx ≥ g_CltSkillDoFuncsCount (130): return 0..
  3. if (i16) Skills[skillId].cltmissile > 0:                                 ; +0xE8
       spawn via ClientMissileCreateLob (if lob +0x04 bit 1) else CltSkillCreateMissile
       caster.flags ← caster.flags | 0x40
  4. itemEff: i32 ← (i16) Skills[skillId].ItemCltEffect                       ; +0x16C
     idx: i32 ← (isItemCast ≠ 0 and itemEff > 1) ? itemEff : doIdx            ; strict > 1 (not >= 1!)
  5. if 0 ≤ idx < 130 and g_CltSkillDoFuncs[idx] ≠ NULL:
       g_CltSkillDoFuncs[idx](caster, skillId, level)
     else:
       caster.flags ← caster.flags | 0x40
  6. Clear pre-cast light; play dosound, tgtsound; spawn tgtoverlay mode 2;
     apply local-player cast delay when EvalCalc(rec.delay) > 0.

C3. CltSkillPrgSingle / CltSkillPrgFinisher:                                  [I]
  1. CltSkillPrgSingle dispatches cltprgfunc1 (+0xF6) through g_CltSkillDoFuncs (< 130).
  2. CltSkillPrgFinisher releases Assassin progressive charges cltprgfunc1..3 (+0xF6..+0xFA):
     when prgstack (+0x04 bit 7) is set, the loop i = 0 ..< charges − 1 checks
     g_CltSkillDoFuncs[idx] ≠ NULL WITHOUT checking idx < 130;
     the final charge cltprgfunc[charges − 1] runs the full [0, 130) check plus cltmissile, sounds and overlays.

C4. CltMissileDo(missile: Unit*) → i32:                                       [C]
  1. ClientMissileFlicker(missile)
  2. if missile is in town and (Missiles[classId].flags & Town) = 0:          ; +0x05 bit 2
       CltMissileHit(missile, NULL); return 1                                 ; expire immediately in town
  3. id: i32 ← (i16) Missiles[classId].pCltDoFunc                             ; +0x08
  4. if id ≤ 0 or id ≥ g_CltMissileDoFuncsCount (91): return 0
  5. tail-jump g_CltMissileDoFuncs[id](missile)                               ; jmp eax — NO NULL CHECK!

C5. CltMissileHit(missile: Unit*, hitUnit: Unit*) → i32:                      [C] dispatch & bit-21 remove; [I] NextHit/pierce/sound
  1. Check NextHit (state 86) and ClientMissilePierceConsume (suppresses destroy if pierce count > 0).
  2. id: i32 ← (i16) Missiles[classId].pCltHitFunc                            ; +0x0A (row 568 '*16' = -584 rejected)
  3. if 0 < id < g_CltMissileHitFuncsCount (81) and g_CltMissileHitFuncs[id] ≠ NULL:
       g_CltMissileHitFuncs[id](missile, hitUnit)                             ; desertfireball id = 11 is NULL → skipped
  4. Play HitSound, spawn ExplosionMissile if configured, and remove missile via:
     ((missile.flags >> 21) & 1 ≠ 0) ? ClientUnitRemoveLocal(missile) : ClientUnitRemoveServer(missile)
```

### D. Emulated and live-verified representative handlers (`st[7]`, `mhit[1, 14, 19]`)

```
D1. CltSkillSt07Cloak(caster: Unit*, skillId: i32, level: i32) → i32:         [C]
  1. stateId: i32 ← Skills[skillId].aurastate                                 ; +0x80
  2. if UNIT_HasState(caster, stateId) ≠ 0: return 0                          ; refuse if already active
  3. return 1

D2. CltMissHit01Explode(missile: Unit*, hitUnit: Unit*):                      [C] hardcoded 0x109 live; [I] table value ignored
  1. if (i16) Missiles[missile.classId].CltHitSubMissile1 < 0: return         ; +0x2C gate only
  2. Spawn radial burst using HARDCODED missile ID 0x109 (265 fireexplosion2) and cHitPar2.

D3. CltMissHit14FreezingArrow(missile: Unit*, hitUnit: Unit*):                [C]
  1. if CltHitSubMissile1 ≥ 0: spawn CltHitSubMissile1 at impact.
  2. if CltHitSubMissile2 < 0: return
  3. seed1 ← LCG_Step(&missile.seed); pat: u32 ← (u32) seed1 mod 3            ; draw#1 (client missile+0x20, inline LCG)
  4. seed2 ← LCG_Step(&missile.seed); rot: u32 ← (u32) seed2 & 7              ; draw#2 (client missile+0x20, inline LCG)
  5. Let count, dirs[] ← g_FreezingShardPatterns[pat]                         ; 4, 4, or 3 shards
  6. For k in 0 ..< count:
       d ← (dirs[k] + rot) & 7
       spawn CltHitSubMissile2 at (x + g_FreezingShardDx[d], y + g_FreezingShardDy[d])

D4. CltMissHit19Blizzard(missile: Unit*, hitUnit: Unit*):                     [C]
  1. sub1: i32 ← (i16) rec.CltHitSubMissile1; sub2: i32 ← (i16) rec.CltHitSubMissile2
  2. if sub1 < 0: return
  3. if sub2 > sub1:
       pick: i32 ← sub1 + RNG_RangeB(&missile.seed, sub2 − sub1 + 1)          ; draw#1 (client missile+0x20, inclusive upper!)
     else:
       pick ← sub1
  4. ClientMissileCreateSub(missile, pick, ...)
```

### E. Complete `g_CltSkillStFuncs` catalogue (`51` stock + `3` unused)

All `53` non-null slots of `g_CltSkillStFuncs` plus stock OOB `id = 82` ([I] except `st[7]` I/O map [C] under emulation, and live dispatch of `st[31, 39, 48]`). No `cltstfunc` steps any server seed; only `st[42]` (`Mosquito`) steps RNG directly (on a stack seed initialized from `caster.guid + target.guid`).

- **Family A — Melee, weapon/ammo and multi-hit gates (`st[1, 2, 4, 6, 9, 11, 12, 13, 14, 27, 53]`):** `st[1, 2, 11, 12]` validate melee/thrown/ranged weapon; `st[4]` sets off-hand swing; `st[9, 27]` attach temporary attack-rate stat `68` (`st[27]` uses `cltcalc1`); `st[6, 13, 14, 53]` evaluate `calc1` (`+ calc3` in `st[13]`) and store hit/target queues. [I]
- **Family B — Target, corpse, state and open-cell gates (`st[3, 5, 7, 17, 20, 21, 22, 23, 24, 26, 28, 39, 50, 51]`):** `st[3]` verifies caster's own pet; `st[5]` validates target unit & room; `st[7]` checks `!HasState(aurastate)` (`D1`); `st[17, 22]` check open cell & room (`RoomAtSubtile`); `st[20, 21, 26, 28, 39, 50, 51]` verify corpse (or monster for `st[39]`) target; `st[23]` verifies metallic item; `st[24]` verifies revivable corpse and spawns `cltmissilea..c`. [I]
- **Family C — Movement, leap, burrow, shapeshift and teleport (`st[25, 29, 30, 31, 32, 33, 35, 36, 37, 38, 41, 45, 48]`):** `st[25, 29, 30, 31]` set up Charge / Leap / Leap Attack / Whirlwind paths, `COLL_PatternMark`, and `dosound`; `st[32, 33, 35, 36, 37, 38, 41]` handle Maggot/Nest/Swarm/Submerge/Emerge/DiabRun collision & draw flags; `st[45]` spawns `cltoverlaya`/`cltoverlayb` by `aurastate`; `st[48]` spawns departure `cltmissilea`. [I]
- **Family D — Channeled streams, pre-cast visuals and boss starts (`st[8, 15, 18, 19, 34, 40, 42, 44, 46, 47, 49, 52]`):** `st[8]` primes Blade Fury wind-up; `st[15]` spawns `prgoverlay` + `prgsound`; `st[18, 19]` spawn `cltmissilec`; `st[34]` saves aim vector; `st[40, 52]` evaluate beam duration (`cltcalc1` / `calc2`); `st[42]` draws `RNG_RangeB` on stack seed (`caster.guid + target.guid`); `st[44, 47]` set up Z-height falling/arcing missiles; `st[46]` plays `prgsound` + spawns `cltmissile`; `st[49]` spawns `cltmissilea`/`b` (`cltcalc1`). [I]
- **Family E — Unused slots (`st[10, 16, 43]`) and OOB `id = 82`:** `st[10]`, `st[16]`, `st[43]` have no stock caller; stock skill `285` (`Baal Corpse Explode`) sets `cltstfunc = 82 ≥ 70` and is skipped. [I]

| ID | Function | Stock skills (`Skills.txt`) | Key cols / RNG | Tag |
|---:|---|---|---|---|
| 1 | `CltSkillSt01Attack` | `Attack` | weapon; no RNG | [I] |
| 2 | `CltSkillSt02Throw` | `Throw`, `Left Hand Throw` | throw weapon; no RNG | [I] |
| 3 | `CltSkillSt03Unsummon` | `Unsummon` | pet owner check; no RNG | [I] |
| 4 | `CltSkillSt04LeftSwing` | `Left Hand Swing` | off-hand flag; no RNG | [I] |
| 5 | `CltSkillSt05PsychicFlight` | `Psychic Hammer`, `Dragon Flight` | target + room check; no RNG | [I] |
| 6 | `CltSkillSt06DragonTalon` | `Dragon Talon` | `calc1` kick count; no RNG | [I] |
| 7 | `CltSkillSt07Cloak` | `Cloak of Shadows` | `aurastate` gate; no RNG | [C] |
| 8 | `CltSkillSt08BladeFury` | `Blade Fury` | wind-up state; no RNG | [I] |
| 9 | `CltSkillSt09DragonTail` | `Dragon Tail` | stat `68` rate; no RNG | [I] |
| 10 | `CltSkillSt10Unused` | *(unused)* | target check; no RNG | [I] |
| 11 | `CltSkillSt11RangedAmmo` | `Fire Arrow`, `Cold Arrow`, `Multiple Shot` (+16 ama) | ranged ammo; no RNG | [I] |
| 12 | `CltSkillSt12Jab` | `Jab` | melee weapon; no RNG | [I] |
| 13 | `CltSkillSt13Strafe` | `Strafe` | `calc1`, `calc3`, ammo; no RNG | [I] |
| 14 | `CltSkillSt14Fend` | `Fend` | `calc1`, target list; no RNG | [I] |
| 15 | `CltSkillSt15Inferno` | `Inferno`, `Arctic Blast` | `prgoverlay`, `prgsound`; no RNG | [I] |
| 16 | `CltSkillSt16Unused` | *(unused)* | target/room gate; no RNG | [I] |
| 17 | `CltSkillSt17Hydra` | `Hydra` | cell/room check; no RNG | [I] |
| 18 | `CltSkillSt18Curse` | `Amplify Damage`, `Dim Vision`, `Weaken` (+10 curses) | `cltmissilec`; no RNG | [I] |
| 19 | `CltSkillSt19BoneCast` | `Teeth`, `Bone Spear` | `cltmissilec`; no RNG | [I] |
| 20 | `CltSkillSt20RaiseSkel` | `Raise Skeleton`, `Raise Skeletal Mage` | corpse target check; no RNG | [I] |
| 21 | `CltSkillSt21CorpseExpl` | `Corpse Explosion`, `Poison Explosion`, `NihlathakCorpseExplosion` | corpse target check; no RNG | [I] |
| 22 | `CltSkillSt22BoneWall` | `Bone Wall`, `Bone Prison` | cell/room check; no RNG | [I] |
| 23 | `CltSkillSt23IronGolem` | `IronGolem` | metal item target; no RNG | [I] |
| 24 | `CltSkillSt24Revive` | `Revive` | `cltmissilea..c`; no direct RNG | [I] |
| 25 | `CltSkillSt25Charge` | `Charge`, `SerpentCharge` | `dosound a`, charge path; no RNG | [I] |
| 26 | `CltSkillSt26CorpseBarb` | `Find Potion`, `Grim Ward` | corpse target check; no RNG | [I] |
| 27 | `CltSkillSt27DoubleSwing` | `Double Swing` | `cltcalc1` → stat `68`; no RNG | [I] |
| 28 | `CltSkillSt28FindItem` | `Find Item` | corpse target check; no RNG | [I] |
| 29 | `CltSkillSt29Leap` | `Leap` | `COLL_PatternMark`, leap arc; no RNG | [I] |
| 30 | `CltSkillSt30LeapAttack` | `Leap Attack` | `COLL_PatternMark`, leap target; no RNG | [I] |
| 31 | `CltSkillSt31Whirlwind` | `Whirlwind` | `dosound`, `COLL_PatternMark`; no RNG | [I] |
| 32 | `CltSkillSt32MagottUp` | `MagottUp` | `cltmissilea`, `COLL_PatternMark`; no direct RNG | [I] |
| 33 | `CltSkillSt33MagottDown` | `MagottDown` | `COLL_PatternUnmark`; no RNG | [I] |
| 34 | `CltSkillSt34AndarialSpray` | `AndrialSpray` | aim vector save; no RNG | [I] |
| 35 | `CltSkillSt35SwarmMove` | `Swarm Move` | swarm path init; no RNG | [I] |
| 36 | `CltSkillSt36NestSpawn` | `Nest`, `EvilHutSpawner` | `COLL_PatternMark`; no RNG | [I] |
| 37 | `CltSkillSt37Submerge` | `Submerge` | submerge draw flag; no RNG | [I] |
| 38 | `CltSkillSt38Emerge` | `Emerge`, `Self-resurrect` | emerge draw flag; no RNG | [I] |
| 39 | `CltSkillSt39Resurrect` | `Resurrect`, `Resurrect2` | target check; no RNG | [I] |
| 40 | `CltSkillSt40DiabLight` | `DiabLight` | `cltcalc1` beam frame count; no RNG | [I] |
| 41 | `CltSkillSt41DiabRun` | `DiabRun` | dash path init; no RNG | [I] |
| 42 | `CltSkillSt42Mosquito` | `Mosquito` | `calc1`, `calc2`; `RNG_RangeB` on stack seed (`caster+target guid`) | [I] |
| 43 | `CltSkillSt43Unused` | *(unused)* | `cltmissilea`; no RNG | [I] |
| 44 | `CltSkillSt44HellMeteor` | `HellMeteor` | falling meteor Z-setup; no direct RNG | [I] |
| 45 | `CltSkillSt45Shapeshift` | `Wearwolf`, `Wearbear`, `Delerium Change` | `aurastate`, `cltoverlaya`, `cltoverlayb`; no RNG | [I] |
| 46 | `CltSkillSt46BaalTaunt` | `Baal Taunt` | `prgsound`, `cltmissile`; no RNG | [I] |
| 47 | `CltSkillSt47Catapult` | `Catapult Charged/Spike/Blizzard/Plague/Meteor` (5) | `cltcalc1` Z-height; no direct RNG | [I] |
| 48 | `CltSkillSt48Teleport2` | `Teleport 2`, `Baal Teleport`, `Imp Teleport`, `Baal Clone Teleport` | `cltmissilea` departure burst; no direct RNG | [I] |
| 49 | `CltSkillSt49Vines` | `Vine Attack`, `CorpseCycler`, `VineCycler` | `cltmissilea`, `cltmissileb`, `cltcalc1`; no direct RNG | [I] |
| 50 | `CltSkillSt50MonDeathSentry` | `mon death sentry` | corpse target check; no RNG | [I] |
| 51 | `CltSkillSt51FenrisRage` | `fenris rage` | corpse target check; no RNG | [I] |
| 52 | `CltSkillSt52MonInfernoSentry` | `mon inferno sentry` | `calc2` duration; no RNG | [I] |
| 53 | `CltSkillSt53ZealFury` | `Zeal`, `Fury` | `calc1`, target list; no RNG | [I] |
| *(82)* | *(OOB `≥ 70`, skipped)* | `Baal Corpse Explode` (`id = 285`) | OOB quirk; see orphaned `do[82]` in § F | [I] |

### F. Complete `g_CltSkillDoFuncs` and `g_CltStateEventFuncs` catalogue (`96 + 1` entries)

Covers all `74` `cltdofunc`, `12` `cltprgfunc1..3`, `2` `ItemCltEffect` (`10`, `96`), `6` `States.cltactivefunc` (`85..90`), `3` unused (`65`, `80`, `82`), and `1` `States.clteventfunc`. All internal handler bodies are `[I]`; live dispatch of `do[25, 26, 28, 29, 45, 74]` (`19/19`) and `do[87]` (`385/385`) on `pGame = 0` client units is `[C]`.

- **Melee, throw and movement finishers (`do[1, 2, 4, 16, 20, 21, 34, 37, 39, 42..45]`):** `do[1, 2, 16, 39, 42]` deliver melee/throw hits and sounds; `do[4, 20, 21]` step multi-hit sequences; `do[34]` (`Sacrifice`) draws two `RNG_Range(&caster.seed, ...)` offsets (`cltcalc1`) for blood splatters; `do[37, 43, 44, 45]` advance Charge / Leap / Leap Attack / Whirlwind motion, collision unmark and looping sound stop. [I]
- **Assassin Martial Arts, Traps and progressive releases (`do[3, 5..15, 70, 83]`):** direct casts `do[3, 5..8, 70]` plus `cltprgfunc1..3` releases `do[9..15, 83]` (`do[10]` is shared with `ItemCltEffect = 10` for `Frost Nova`/`Nova`, calling the 64-spoke nova helper). [I]
- **Amazon, Necromancer, Paladin, Barbarian (`do[17..19, 22, 30..33, 35, 36, 38, 40, 41]`):** fan/homing/chain projectiles (`do[17..19, 22]`), curses & corpse skills (`do[30..33]`), Blessed Hammer / Fist of the Heavens / Find Potion / Find Item / Grim Ward (`do[35, 36, 38, 40, 41]`). [I]
- **Sorceress, Druid and shared elemental (`do[23..29, 67..69, 84, 91..93, 96]`):** `do[25]` (`14` skills) calls the `64`-spoke nova helper: when `missileId = 0xB0` (`176` `diabfire`), it **XORs flag `0x4000` (suppress light) on every alternate spoke**, and when `cltmissileb ≠ −1` in the spoke-spawn helper, each spoke steps an inline LCG on `caster+0x20` (`mod 6 = 0`) to substitute `cltmissileb`. `do[96]` is item-proc `Chain Lightning` starting from target unit. [I]
- **Monster & Act-Boss casts (`do[46..64, 66, 71..79, 81, 94, 95]`):** mode/burrow/stomp (`do[75]` calls `ClientScreenShake`) and streams/sprays (`do[54, 71]` step inline LCG on `caster+0x20`). [I]
- **`States.cltactivefunc` (`do[85..90]`) & `States.clteventfunc` (`ev[1]`):** ticked per frame by `CltStateCltDoTick` (`do[86, 87, 89]` step `caster+0x20`); `ev[1]` fires on missile hit under `chillingarmor`. [I]
- **Unused/orphaned (`do[65, 80, 82]`):** `do[82]` hardcodes skill `285` (`Baal Corpse Explode`, `285 × 0x23C = 0x27CCC`) and steps an inline LCG on `caster+0x20`, proving row `285` put `82` in `cltstfunc` by mistake. [I]

| ID | Function | Stock callers (`Skills.txt` / `States.txt`) | Key cols / RNG seed | Tag |
|---:|---|---|---|---|
| 1 | `CltSkillDo01Attack` | `Attack`, `Left Hand Swing` | melee delivery; no RNG | [I] |
| 2 | `CltSkillDo02Throw` | `Throw`, `Left Hand Throw` | weapon missile; no RNG | [I] |
| 3 | `CltSkillDo03PsychicHammer` | `Psychic Hammer` | target/room visual; no RNG | [I] |
| 4 | `CltSkillDo04DragonTalon` | `Dragon Talon` | anim rate scale; no RNG | [I] |
| 5 | `CltSkillDo05ShockField` | `Shock Field` | `cltmissilea` lob; no direct RNG | [I] |
| 6 | `CltSkillDo06BladeFury` | `Blade Fury` | `cltmissilea` + Z-height; no direct RNG | [I] |
| 7 | `CltSkillDo07DragonTail` | `Dragon Tail` | `cltmissilea` at target; no direct RNG | [I] |
| 8 | `CltSkillDo08MindBlast` | `Mind Blast` | `cltmissilea`, `cltmissileb`; no direct RNG | [I] |
| 9 | `CltSkillDo09ElemCharge` | `Fists of Fire[p2,p3]`, `Blades of Ice[p2,p3]` | charge-indexed missile at target; no direct RNG | [I] |
| 10 | `CltSkillDo10TargetNova` | `Claws of Thunder[p2]`, `ItemCltEffect`: `Frost Nova`, `Nova` | 64-spoke nova; no direct RNG | [I] |
| 11 | `CltSkillDo11ClawsBolts` | `Claws of Thunder[p3]` | 8-way `cltmissileb` burst; no direct RNG | [I] |
| 12 | `CltSkillDo12TigerStrike` | `Tiger Strike[p1..p3]` | `aurastate`, overlay + sound; no RNG | [I] |
| 13 | `CltSkillDo13CobraStrike` | `Cobra Strike[p1..p3]` | `aurastate`, overlay + sound; no RNG | [I] |
| 14 | `CltSkillDo14RoyalMeteor` | `Royal Strike[p1]` | `cltmissilea` meteor center; no direct RNG | [I] |
| 15 | `CltSkillDo15RoyalChaosIce` | `Royal Strike[p3]` | 16-way `cltmissilec`; no direct RNG | [I] |
| 16 | `CltSkillDo16Jab` | `Jab` | `dosound a`, `dosound b`; no RNG | [I] |
| 17 | `CltSkillDo17MultiShotFan` | `Multiple Shot`, `Teeth`, `PrimePoisonball`, `BaalNova` | `cltmissilea/b`, `calc1`, `calc2`; no direct RNG | [I] |
| 18 | `CltSkillDo18GuidedMissile` | `Guided Arrow`, `Bone Spirit`, `MonBoneSpirit` | homing `cltmissilea`; no direct RNG | [I] |
| 19 | `CltSkillDo19ChargedStrike` | `Charged Strike` | `calc1`, radial bolts; no direct RNG | [I] |
| 20 | `CltSkillDo20Strafe` | `Strafe` | `cltmissilea`, `cltmissileb`, target GUIDs; no direct RNG | [I] |
| 21 | `CltSkillDo21MultiMelee` | `Fend`, `Zeal`, `Fury` | queued target GUIDs + hit sound; no RNG | [I] |
| 22 | `CltSkillDo22LightStrike` | `Lightning Strike` | `calc1`, `calc2`, chain bolt; no direct RNG | [I] |
| 23 | `CltSkillDo23ChargedBolt` | `Charged Bolt`, `PrimeBolt`, `BoltSentry`, `TrapNova` | `calc1` bolt count; no direct RNG | [I] |
| 24 | `CltSkillDo24Inferno` | `Inferno`, `Arctic Blast` | stream emitter; no direct RNG | [I] |
| 25 | `CltSkillDo25SelfNova` | `Frost Nova`, `Nova`, `Poison Nova`, `DiabFire` (+10) | `cltcalc1`, 64-spoke nova (`0xB0` light toggle); `caster+0x20` if `cltmissileb` | [I] |
| 26 | `CltSkillDo26FireWall` | `Fire Wall`, `VampireFirewall`, `PrimeFirewall`, `Immolation` | `cltmissilea`, cell check; no direct RNG | [I] |
| 27 | `CltSkillDo27ChainLight` | `Chain Lightning` | `calc1` bounces; no direct RNG | [I] |
| 28 | `CltSkillDo28MeteorBliz` | `Meteor`, `Blizzard`, `VampireMeteor`, `MonBlizzard`, `CatapultBlizzard` | `cltmissilea` at cell; no direct RNG | [I] |
| 29 | `CltSkillDo29FrozenOrb` | `Frozen Orb` | `cltmissilea` orb; no direct RNG | [I] |
| 30 | `CltSkillDo30Curse` | `Amplify Damage`, `Dim Vision`, `Weaken` (+10 curses) | `cltmissilea` + light radius; no direct RNG | [I] |
| 31 | `CltSkillDo31RaiseSkel` | `Raise Skeleton`, `Raise Skeletal Mage` | `cltmissilea` rise flash; no direct RNG | [I] |
| 32 | `CltSkillDo32CorpseExpl` | `Corpse Explosion`, `NihlathakCorpseExplosion` | — | [I] |
| 33 | `CltSkillDo33PoisonExpl` | `Poison Explosion` | — | [I] |
| 34 | `CltSkillDo34Sacrifice` | `Sacrifice` | `cltmissilea`, `cltcalc1`; `RNG_Range(&caster.seed)` | [I] |
| 35 | `CltSkillDo35BlessedHammer` | `Blessed Hammer` | spiral `cltmissilea`; no direct RNG | [I] |
| 36 | `CltSkillDo36FistHeavens` | `Fist of the Heavens` | `cltmissilea` at target; no direct RNG | [I] |
| 37 | `CltSkillDo37Charge` | `Charge`, `SerpentCharge` | charge movement & hit; no RNG | [I] |
| 38 | `CltSkillDo38FindPotion` | `Find Potion` | mark corpse searched; no RNG | [I] |
| 39 | `CltSkillDo39DoubleSwing` | `Double Swing`, `Frenzy` | dual-hand melee sound/hit; no RNG | [I] |
| 40 | `CltSkillDo40FindItem` | `Find Item` | mark corpse searched; no RNG | [I] |
| 41 | `CltSkillDo41GrimWard` | `Grim Ward` | `cltmissilea..c` by corpse size; no direct RNG | [I] |
| 42 | `CltSkillDo42DoubleThrow` | `Double Throw` | dual thrown weapons; no RNG | [I] |
| 43 | `CltSkillDo43Leap` | `Leap` | leap arc tick; no RNG | [I] |
| 44 | `CltSkillDo44LeapAttack` | `Leap Attack` | leap attack landing & sound; no RNG | [I] |
| 45 | `CltSkillDo45Whirlwind` | `Whirlwind` | `dosound` stop, `COLL_PatternUnmark`; no RNG | [I] |
| 46 | `CltSkillDo46MaggotEgg` | `MaggotEgg` | mode transition; no RNG | [I] |
| 47 | `CltSkillDo47MagottDown` | `MagottDown` | burrow state flag; no RNG | [I] |
| 48 | `CltSkillDo48AndarialSpray` | `AndrialSpray` | `cltmissilea` fan spray; no direct RNG | [I] |
| 49 | `CltSkillDo49SwarmMove` | `Swarm Move` | `calc1`, `calc2` velocity; no RNG | [I] |
| 50 | `CltSkillDo50NestSpawn` | `Nest`, `EvilHutSpawner` | `COLL_PatternUnmark`; no RNG | [I] |
| 51 | `CltSkillDo51GargoyleTrap` | `GargoyleTrap` | `cltmissilea` bolt; no direct RNG | [I] |
| 52 | `CltSkillDo52Submerge` | `Submerge` | submerge state flag; no RNG | [I] |
| 53 | `CltSkillDo53FetishAura` | `FetishAura` | `cltmissilea`, `cltcalc1`; no direct RNG | [I] |
| 54 | `CltSkillDo54MonInferno` | `FetishInferno`, `Baal Inferno`, `MegademonInferno`, `DiabFire` | `cltmissilea/b`; inline LCG on `caster+0x20` | [I] |
| 55 | `CltSkillDo55PrimePoisonNova` | `PrimePoisonNova` | `cltmissilea`, `calc1`, `calc2` two-ring nova; no direct RNG | [I] |
| 56 | `CltSkillDo56DiabLight` | `DiabLight` | `cltmissilea`, `cltcalc1`; no direct RNG | [I] |
| 57 | `CltSkillDo57FingerSpider` | `FingerMageSpider` | `cltmissilea`, `calc1`; no direct RNG | [I] |
| 58 | `CltSkillDo58DiabWall` | `DiabWall` | `cltmissilea`, `calc1`; no direct RNG | [I] |
| 59 | `CltSkillDo59DiabRun` | `DiabRun` | `calc1`, `Param1..6` speed; no RNG | [I] |
| 60 | `CltSkillDo60DesertTurret` | `DesertTurret` | `cltmissilea`, `calc1`; no direct RNG | [I] |
| 61 | `CltSkillDo61ArcaneTower` | `ArcaneTower` | `cltmissilea`; no direct RNG | [I] |
| 62 | `CltSkillDo62Mosquito` | `Mosquito` | `dosound`, `Param1`; no RNG | [I] |
| 63 | `CltSkillDo63RegurgEat` | `RegurgitatorEat` | `cltmissilea`, `cltmissileb`; no direct RNG | [I] |
| 64 | `CltSkillDo64QueenDeath` | `QueenDeath` | visual state clear; no RNG | [I] |
| 65 | `CltSkillDo65Unused` | *(unused)* | `cltmissileb` at target `(x, y)`; no direct RNG | [I] |
| 66 | `CltSkillDo66MonMissile` | `MissileSkill1`, `HireableMissile`, `RogueMissile` | `cltmissilea` (or lob); no direct RNG | [I] |
| 67 | `CltSkillDo67Firestorm` | `Firestorm` | `calc1`; no direct RNG | [I] |
| 68 | `CltSkillDo68Twister` | `Twister` | `calc1`; no direct RNG | [I] |
| 69 | `CltSkillDo69Tornado` | `Tornado` | `calc1`; no direct RNG | [I] |
| 70 | `CltSkillDo70WakeSentry` | `Wake Of Destruction Sentry` | `cltmissilea` wake maker; no direct RNG | [I] |
| 71 | `CltSkillDo71ImpInferno` | `Imp Inferno` | `cltmissilea/b`, `cltcalc1/2`; `RNG_Range` + inline LCG on `caster+0x20` | [I] |
| 72 | `CltSkillDo72ImpFireball` | `Imp Fireball` | `cltcalc2` Z-offset; no direct RNG | [I] |
| 73 | `CltSkillDo73Teleport2` | `Teleport 2`, `Baal Teleport`, `Baal Clone Teleport` | `cltmissileb` arrival flash; no direct RNG | [I] |
| 74 | `CltSkillDo74ImpTeleport` | `Imp Teleport` | `cltmissileb` + overlay detach; no direct RNG | [I] |
| 75 | `CltSkillDo75SiegeStomp` | `Siege Beast Stomp` | `Param3`, `Param4` → `ClientScreenShake`; no RNG | [I] |
| 76 | `CltSkillDo76DeathMaul` | `DeathMaul` | `cltmissilea`, `cltmissileb`, `calc1`; no direct RNG | [I] |
| 77 | `CltSkillDo77MonInfSentry` | `mon inferno sentry` | `cltcalc1`, Z-height; no direct RNG | [I] |
| 78 | `CltSkillDo78MonDeathSentry` | `mon death sentry` | `cltmissilea`, `cltmissileb`, `prgsound`; no direct RNG | [I] |
| 79 | `CltSkillDo79FenrisRage` | `fenris rage` | `cltmissilea` at corpse; no direct RNG | [I] |
| 80 | `CltSkillDo80Unused` | *(unused)* | `calc1`, `calc2` fan; no direct RNG | [I] |
| 81 | `CltSkillDo81BaalCold` | `Baal Cold Missiles` | `cltmissile` wedge; no direct RNG | [I] |
| 82 | `CltSkillDo82BaalCorpseUnused` | *(unused — orphaned `Baal Corpse Explode` `id = 285`)* | hardcodes skill `285` `Param3/4`; inline LCG on `caster+0x20` | [I] |
| 83 | `CltSkillDo83RoyalChain` | `Royal Strike[p2]` | `cltmissileb` chain lightning; no direct RNG | [I] |
| 84 | `CltSkillDo84ThunderStorm` | `Thunder Storm[p1]` | `cltmissilea`, `prgoverlay`; no direct RNG | [I] |
| 85 | `CltSkillDo85StateOpenWounds` | `States`: `openwounds` (`62`) | periodic blood decal; no RNG | [I] |
| 86 | `CltSkillDo86StateSanctuary` | `States`: `sanctuary` (`47`) | aura sparkles; `RNG_RangeB` + `RNG_Range` on `caster+0x20` | [I] |
| 87 | `CltSkillDo87StateShiverArmor` | `States`: `shiverarmor` (`88`) | `cltcalc1..3` ice sparkles; `RNG_Range` on `caster+0x20` | [I] |
| 88 | `CltSkillDo88StateAttached` | `States`: `attached` (`143`) | syncs attached imp to tower; no RNG | [I] |
| 89 | `CltSkillDo89StateVineBeast` | `States`: `vine_beast` (`150`) | `cltmissilec`, `cltmissiled`, `cltcalc2`; `RNG_Range` on `caster+0x20` | [I] |
| 90 | `CltSkillDo90StateHurricane` | `States`: `hurricane` (`144`) | `prgsound`, `cltcalc1`, debris; no direct RNG | [I] |
| 91 | `CltSkillDo91Volcano` | `Volcano[p1]` | `cltmissilea`, `cltmissileb`; no direct RNG | [I] |
| 92 | `CltSkillDo92Armageddon` | `Armageddon[p1]`, `Diablogeddon[p1]` | `cltmissilea/b`, `cltcalc1..3` Z-motion; no direct RNG | [I] |
| 93 | `CltSkillDo93Cycler` | `CorpseCycler[p1]`, `VineCycler[p1]` | `cltmissileb`, corpse mark; no direct RNG | [I] |
| 94 | `CltSkillDo94DoomKnightMiss` | `DoomKnightMissile` | `cltmissilea` (or lob); no direct RNG | [I] |
| 95 | `CltSkillDo95NecromageMiss` | `NecromageMissile` | `cltmissilea` (or lob); no direct RNG | [I] |
| 96 | `CltSkillDo96ItemChainLight` | `ItemCltEffect`: `Chain Lightning` | `calc1`, item-proc chain bolt from target; no direct RNG | [I] |
| ev[1] | `CltStateEvent01ChillingArmor` | `States.clteventfunc = 1`: `chillingarmor` (`20`) | spawns visual return `cltmissilea` bolt on missile hit; no direct RNG | [I] |

### G. Complete `g_CltMissileDoFuncs` catalogue (`65` stock + `3` unused)

All `68` non-null slots (`1..68`) of `g_CltMissileDoFuncs` (slots `0` and `69..90` are `NULL`). `mdo[1]` (`511` stock rows) is the standard linear/parabolic stepper delegated to by most specialized handlers; `mdo[3]` is the **sole reader** of `Missiles.txt:CltCalc1` (`+0x84`). All handler bodies are `[I]`; live dispatch of `6` `pCltDoFunc` handlers across `838/838` calls (`flags & 0x200000 ≠ 0`, `pGame = 0`) is `[C]`.

| ID | Function | Stock missiles (`Missiles.txt`) | Key cols / RNG seed | Tag |
|---:|---|---|---|---|
| 1 | `CltMissDo01Linear` | `arrow`, `javelin`, `bighead1` (+508) | `InitSteps`, `LoopAnim`, `SubLoop`, `ClientCol`; no RNG | [I] |
| 2 | `CltMissDo02Blood` | `blood1`, `blood2`, `bigblood1` (+3) | gravity drop; no RNG | [I] |
| 3 | `CltMissDo03PoisonTrail` | `poisonjav`, `plaguejavelin`, `trap poison ball` (+2) | `CltSubMissile1`, `CltCalc1 (+0x84)` (sole reader); no direct RNG | [I] |
| 4 | `CltMissDo04Cloud` | `poisonjavcloud`, `corpsepoisoncloud` (+12) | `CltSubMissile1`, `CltParam2/3`; no direct RNG | [I] |
| 5 | `CltMissDo05FireLoop` | `blaze`, `firewall`, `firesmall` (+16) | `SubStart/Stop`; `RNG_RangeB(&missile.seed)` | [I] |
| 6 | `CltMissDo06FireMaker` | `firewallmaker`, `vampirefirewallmaker`, `firestormmaker` (+1) | `CltSubMissile1..3`, `CltParam1`; `RNG_Range(&missile.seed)` | [I] |
| 7 | `CltMissDo07Homing` | `guidedarrow`, `bonespirit`, `monbonespirit` | `CltParam1` re-aim cadence; no RNG | [I] |
| 8 | `CltMissDo08LightTrail` | `chainlightning`, `lightningbolt` (+14) | `CltSubMissile1`, `CltParam1`; `RNG_Range` | [I] |
| 9 | `CltMissDo09MeteorCenter` | `meteorcenter`, `vampiremeteorcenter`, `royalstrikemeteorcenter` | `CltSubMissile1/2`, `ProgSound`, `CltParam1..3`; no direct RNG | [I] |
| 10 | `CltMissDo10MonBliz` | `monblizcenter` | `CltSubMissile1/2`, `CltParam2/3`; `RNG_RangeB(&missile.seed)` | [I] |
| 11 | `CltMissDo11StaticExpl` | `corpseexplosion`, `poisoncorpseexplosion` (+14) | stationary animation; no RNG | [I] |
| 12 | `CltMissDo12Unused` | *(unused)* | `CltParam1/2` screen shake; no RNG | [I] |
| 13 | `CltMissDo13Blizzard` | `blizzardcenter` | `CltSubMissile1/2`; `RNG_RangeB(&missile.seed)` | [I] |
| 14 | `CltMissDo14Unused` | *(unused)* | `CltParam3/5` trail; no direct RNG | [I] |
| 15 | `CltMissDo15FingerSpider` | `fingermagespider` | `CltSubMissile1`, `CltParam1..3,5`; no direct RNG | [I] |
| 16 | `CltMissDo16DiabWall` | `diabwallmaker` | `CltSubMissile1/2`; `RNG_Range(&missile.seed)` | [I] |
| 17 | `CltMissDo17CurseCenter` | `cursecenter`, `mindblast center` | `CltSubMissile1`, `CltParam1`; no direct RNG | [I] |
| 18 | `CltMissDo18BoneSpear` | `bonespear`, `viper_bonespear` | `CltSubMissile1`, `CltParam1`, `InitSteps`; no direct RNG | [I] |
| 19 | `CltMissDo19FrozenOrb` | `frozenorb` | `CltSubMissile1`, `CltParam1/2` bolt emitter; no direct RNG | [I] |
| 20 | `CltMissDo20OrbNova` | `frozenorbnova` | `CltParam1/2`; no direct RNG | [I] |
| 21 | `CltMissDo21BrDeath` | `brdeathcontrol` | `CltSubMissile1/2`, `CltParam1`; `RNG_Range(&missile.seed)` | [I] |
| 22 | `CltMissDo22BrBolt` | `brdeathlightningbolt` | `CltSubMissile1/2`, `CltParam1`; inline LCG on `missile+0x20` | [I] |
| 23 | `CltMissDo23DenLight` | `denofevillight` | delegates to `mdo[1]`; no RNG | [I] |
| 24 | `CltMissDo24CairnStones` | `cairnstones` | `CltSubMissile1/2`, `CltParam1/2`; `RNG_Range(&missile.seed)` | [I] |
| 25 | `CltMissDo25TowerMist` | `towermist`, `orbmist` | `CltSubMissile1/2`, `CltParam1..3`; `RNG_RangeB(&missile.seed)` | [I] |
| 26 | `CltMissDo26MephDeath` | `mephistodeathcontrol` | `CltSubMissile1/2`, `CltParam1..3`; `RNG_Range(&missile.seed)` | [I] |
| 27 | `CltMissDo27BossWall` | `mephistofirewallmaker`, `andyfirewallmaker` | `CltSubMissile1/2`, `CltParam1`; inline LCG on `missile+0x20` | [I] |
| 28 | `CltMissDo28MephNoDraw` | `mephistodonotdraw` | `CltSubMissile1`, `CltParam1`; no direct RNG | [I] |
| 29 | `CltMissDo29AndyDeath` | `andycontrol0` | `CltSubMissile1..3`, `CltParam1/2`, shake; no direct RNG | [I] |
| 30 | `CltMissDo30ChestSpawn` | `towerchestspawner` | `CltSubMissile1/2`, `CltParam1..3`; `RNG_RangeB(&missile.seed)` | [I] |
| 31 | `CltMissDo31HoradricStaff` | `horadricstaff` | hardcoded `0x153/0x154`, shake; inline LCG on `missile+0x20` | [I] |
| 32 | `CltMissDo32Radament` | `radamentdeath` | hardcoded `0x15C`; no direct RNG | [I] |
| 33 | `CltMissDo33TaintedSun` | `taintedsuncontrol` | hardcoded `0x15F/0x160`; inline LCG on `missile+0x20` | [I] |
| 34 | `CltMissDo34TaintedBall` | `taintedsunball` | Z-arc; `RNG_Range` + inline LCG on `missile+0x20` | [I] |
| 35 | `CltMissDo35QueenDeath` | `queendeathcenter` | hardcoded `0x162`; inline LCG on `missile+0x20` | [I] |
| 36 | `CltMissDo36DurielDeath` | `durieldeathcontrol` | hardcoded `0x16C`, shake; inline LCG on `missile+0x20` | [I] |
| 37 | `CltMissDo37DiabloAppear` | `diablo appears` | `ClientScreenShake` + sound; no RNG | [I] |
| 38 | `CltMissDo38Hellforge` | `hfcontrol` | shake + fragments (`missile+0x20` inline LCG) | [I] |
| 39 | `CltMissDo39HfFrag12` | `hffragment1`, `hffragment2` | delegates to `mdo[1]`; no RNG | [I] |
| 40 | `CltMissDo40HfFrag3` | `hffragment3` | inline LCG on `missile+0x20` | [I] |
| 41 | `CltMissDo41HfSpirit` | `hfspirit1` | upward Z-drift; no RNG | [I] |
| 42 | `CltMissDo42IzualDeath` | `izual control` | hardcoded `0x17C/0x17E`; `RNG_Range(&missile.seed)` | [I] |
| 43 | `CltMissDo43GroundMark` | `blade creeper`, `catapult* on` (+4) | persistent owner-linked marker; no RNG | [I] |
| 44 | `CltMissDo44Distraction` | `distraction` | `CltSubMissile1`; no direct RNG | [I] |
| 45 | `CltMissDo45DistractFog` | `distraction fog` | `CltSubMissile1`, `CltParam2/3`; no direct RNG | [I] |
| 46 | `CltMissDo46LightJav` | `lightingtrailingjavalin`, `advlighttrailingjav` | `CltSubMissile1`, `CltParam1`; no direct RNG | [I] |
| 47 | `CltMissDo47MoltenBould` | `moltenboulder` | `ProgSound` + delegates to `mdo[6]` | [I] |
| 48 | `CltMissDo48Eruption` | `erruption center` | `CltSubMissile1/2`, `COLL_CellTestAt`; stack-seeded `RNG_RangeB` | [I] |
| 49 | `CltMissDo49Vines` | `vines`, `plague vines` | `CltSubMissile1`, `CltParam1`; no direct RNG | [I] |
| 50 | `CltMissDo50Volcano` | `volcano` | `CltSubMissile1/2`, `CltParam1..3,5`; stack-seeded `RNG_Range` | [I] |
| 51 | `CltMissDo51Recycler` | `recycler delay`, `vine recycler delay` | `CltSubMissile1/2`, `ProgSound`, `CltParam1..3`; `RNG_Range(&missile.seed)` | [I] |
| 52 | `CltMissDo52WakeMaker` | `wake of destruction maker`, `baal cold maker` | `CltSubMissile1` row wave; no direct RNG | [I] |
| 53 | `CltMissDo53TigerFury` | `tigerfury` | `CltSubMissile1` + delegates to `mdo[7]` | [I] |
| 54 | `CltMissDo54AnyaCenter` | `anya center` | hardcoded `0x255`, shake; inline LCG on `missile+0x20` | [I] |
| 55 | `CltMissDo55AncientDeath` | `ancient death center` | hardcoded `0x21E`; inline LCG on `missile+0x20` | [I] |
| 56 | `CltMissDo56BaalTaunt` | `baal taunt control` | `CltSubMissile1`, `CltParam1/2`; stack-seeded inline LCG | [I] |
| 57 | `CltMissDo57BladeShield` | `blade shield attachment` | `CltSubMissile1` owner orbit; no direct RNG | [I] |
| 58 | `CltMissDo58ChaosIce` | `royalstrikechaosice` | stack-seeded inline LCG path scatter | [I] |
| 59 | `CltMissDo59WsChip` | `world stone chip 1..4` | Z-gravity chip; no RNG | [I] |
| 60 | `CltMissDo60HurricaneOrb` | `hurricaneswoosh`, `hurricanecart`, `hurricanerock` (+3) | circular orbit around owner; no RNG | [I] |
| 61 | `CltMissDo61Overseer` | `overseercontrol` | — | [I] |
| 62 | `CltMissDo62Nihlathak` | `nehlithakcontrol` | / death swirl; no direct RNG | [I] |
| 63 | `CltMissDo63NihlOrbit` | `nehlithakswoosh`, `nehlithakdebris1..4` | circular orbit around Nihlathak; no RNG | [I] |
| 64 | `CltMissDo64BaalFx` | `baalfx control` | hardcoded `0x272` spirits + /; inline LCG on `missile+0x20` | [I] |
| 65 | `CltMissDo65BaalSpirit` | `baalfx spirit 1..5` | Z-arc; `RNG_Range` + inline LCG on `missile+0x20` | [I] |
| 66 | `CltMissDo66WsShake` | `worldstone shake` | `ClientScreenShake` + chips; inline LCG on `missile+0x20` | [I] |
| 67 | `CltMissDo67Unused` | *(unused)* | `CltSubMissile1..3`, `CltParam1..3`; no direct RNG | [I] |
| 68 | `CltMissDo68SucFireball` | `sucfireball` | `CltSubMissile1`, `CltParam1`; no direct RNG | [I] |

### H. Complete `g_CltMissileHitFuncs` catalogue (`46` stock + `2` unused)

All `47` non-null slots of `g_CltMissileHitFuncs` plus stock `NULL` slot `11` (`desertfireball`). Note: `Missiles.CHitCalc1 (+0x8C)` has **zero** client readers (`mhit[12]` evaluates `SHitCalc1 (+0x88)` instead); `mhit[26]` gates on server `HitSubMissile1 (+0x24) ≥ 0` before spawning `CltHitSubMissile1`; `mhit[46]` spawns server `HitSubMissile1 (+0x24)` directly.

| ID | Function | Stock missiles (`Missiles.txt`) | Key cols / RNG seed | Tag |
|---:|---|---|---|---|
| 1 | `CltMissHit01Explode` | `explodingarrow`, `fireball`, `vampirefireball` | gates `CltHitSubMissile1 ≥ 0`, hardcodes `0x109` (`fireexplosion2`), `cHitPar2` | [C] |
| 2 | `CltMissHit02GasRing` | `plaguejavelin`, `rancidgasepotion`, `chokinggaspoition` (+3) | `CltHitSubMissile1`, `cHitPar1..3`; no direct RNG | [I] |
| 3 | `CltMissHit03FirePot` | `oilpotion`, `explosivepotion`, `fulminatingpotion` (+1) | `CltHitSubMissile1..3`; `RandRangeIncl(&missile.seed)` | [I] |
| 4 | `CltMissHit04Unused` | *(unused)* | `CltHitSubMissile1`, `cHitPar1`; no direct RNG | [I] |
| 9 | `CltMissHit09HolyBolt` | `holybolt`, `fistoftheheavensbolt` | `CltHitSubMissile1`, `ProgOverlay`, `cHitPar1/2`; no RNG | [I] |
| 10 | `CltMissHit10ProgOvl` | `chargedbolt`, `nova`, `lightninghit` (+20) | `ProgOverlay` on target; no RNG | [I] |
| *(11)* | *(NULL slot — skipped)* | `desertfireball` (`id = 283`) | NULL-slot skip | [C] |
| 12 | `CltMissHit12Immolation` | `immolationarrow` | `CltHitSubMissile1..3`, `cHitPar1/2`, reads **`SHitCalc1 (+0x88)`** (not `CHitCalc1`) | [I] |
| 13 | `CltMissHit13Homing` | `guidedarrow`, `bonespirit`, `monbonespirit` | `CltHitSubMissile1`, clears homing target; no RNG | [I] |
| 14 | `CltMissHit14FreezingArrow` | `freezingarrow`, `glacialspike`, `monglacialspike` | `CltHitSubMissile1/2`; 2-step inline LCG on `missile+0x20` | [C] |
| 16 | `CltMissHit16ChainLight` | `chainlightning`, `lightningstrike`, `chainlightning2` | `ProgOverlay`, `cHitPar1` bounce; no direct RNG | [I] |
| 18 | `CltMissHit18Meteor` | `meteorcenter`, `vampiremeteorcenter`, `royalstrikemeteorcenter` | `CltHitSubMissile1..4`, `cHitPar1..3`, flash light; no direct RNG | [I] |
| 19 | `CltMissHit19Blizzard` | `monbliz1..3`, `blizzard1..4` (+4) | `CltHitSubMissile1..2`; inclusive `RNG_RangeB(&missile.seed)` | [C] |
| 24 | `CltMissHit24BoneSpear` | `bonespear`, `viper_bonespear` | `CltHitSubMissile1`; no direct RNG | [I] |
| 25 | `CltMissHit25LightFury` | `lightningfury` | `CltHitSubMissile1`, `cHitPar1/2` nearby-unit bolts; no direct RNG | [I] |
| 26 | `CltMissHit26FistHeavens` | `fistoftheheavensdelay` | gates `HitSubMissile1 (+0x24) ≥ 0`, spawns `CltHitSubMissile1`, `cHitPar1/2` | [I] |
| 28 | `CltMissHit28PantherPot` | `pantherpotgreen` | `CltHitSubMissile1`, `cHitPar1`; no direct RNG | [I] |
| 29 | `CltMissHit29GrimWard` | `grimwardsmall/medium/large*` (6) | `CltHitSubMissile1`, `cHitPar1`; no direct RNG | [I] |
| 30 | `CltMissHit30FrozenOrb` | `frozenorb` | `CltHitSubMissile1`, `cHitPar1` radial nova; no direct RNG | [I] |
| 31 | `CltMissHit31IceBreak` | `icebreaksmall/medium/large`, `catapult cold explosion` | `CltHitSubMissile1`; no direct RNG | [I] |
| 32 | `CltMissHit32Firehead` | `firehead` | `CltHitSubMissile1/2`, `ProgOverlay`, `cHitPar2`; no direct RNG | [I] |
| 33 | `CltMissHit33MephRock` | `mephistoflyingrocksbig` | `CltHitSubMissile1`, `cHitPar1`; `RNG_Range` + inline LCG on `missile+0x20` | [I] |
| 34 | `CltMissHit34MephNoDraw` | `mephistodonotdraw` | owner cleanup; no RNG | [I] |
| 36 | `CltMissHit36HellMeteor` | `hellmeteordown` | fire disc; no direct RNG | [I] |
| 37 | `CltMissHit37Radament` | `radamenthandofgod` | hardcoded `0x15D`; stack-seeded inline LCG | [I] |
| 38 | `CltMissHit38TaintedSun` | `taintedsunflash` | local unit lookup + burst; no direct RNG | [I] |
| 39 | `CltMissHit39QueenGlob` | `queendeathglob` | `CltHitSubMissile1`; inline LCG on `missile+0x20` | [I] |
| 40 | `CltMissHit40HealBolt` | `healingbolt` | ally heal check; no RNG | [I] |
| 41 | `CltMissHit41DurielRock` | `durieldeathrock` | impact debris; no direct RNG | [I] |
| 42 | `CltMissHit42HfFrag1` | `hffragment1` | hardcoded `0x177` (`hffragment2`); no direct RNG | [I] |
| 43 | `CltMissHit43HfFrag2` | `hffragment2` | hardcoded `0x178` (`hffragment3`); inline LCG on `missile+0x20` | [I] |
| 44 | `CltMissHit44AirLob` | `bomb in air`, `shock field in air`, `catapult spike in air` (+3) | `CltHitSubMissile1` on landing; no direct RNG | [I] |
| 46 | `CltMissHit46CatapultCharged` | `catapultchargedball` | spawns **`HitSubMissile1 (+0x24)`**, `cHitPar1/2`; no direct RNG | [I] |
| 47 | `CltMissHit47CatapultSpike` | `catapult spike ball` | `CltHitSubMissile1/2`, `cHitPar1/2`; no direct RNG | [I] |
| 48 | `CltMissHit48CatapultCold` | `catapult cold ball` | `CltHitSubMissile1`; inline LCG on `missile+0x20` | [I] |
| 50 | `CltMissHit50CatapultMeteor` | `catapult meteor ball` | `CltHitSubMissile1/2`, `cHitPar1/2`; no direct RNG | [I] |
| 51 | `CltMissHit51LightJav` | `lightingtrailingjavalin`, `advlighttrailingjav` | `CltHitSubMissile1`, `cHitPar1/2`; no direct RNG | [I] |
| 52 | `CltMissHit52MoltenBould` | `moltenboulder` | `CltHitSubMissile1..3`, `cHitPar1/2`; no direct RNG | [I] |
| 53 | `CltMissHit53MoltenEmerge` | `moltenboulderemerge` | `CltHitSubMissile1`, `cHitPar1..3` Z-launch; no direct RNG | [I] |
| 54 | `CltMissHit54VinesTrail` | `vines trail`, `plague vines trail` | `CltHitSubMissile1`; no direct RNG | [I] |
| 55 | `CltMissHit55VolcanoRock` | `volcano debris 2`, `armageddonrock`, `diablogeddonrock` | `CltHitSubMissile1..3`; no direct RNG | [I] |
| 56 | `CltMissHit56RecyclerVine` | `recycler vine` | `CltHitSubMissile1`; no direct RNG | [I] |
| 57 | `CltMissHit57BaalSpawn` | `baal spawn monsters` | `CltHitSubMissile1`, `cHitPar2`; no direct RNG | [I] |
| 60 | `CltMissHit60Nihl1` | `nihlithak1` | `CltHitSubMissile1/2`, `cHitPar1`; no direct RNG | [I] |
| 61 | `CltMissHit61WsShakeStop` | `worldstone shake` | calls `ClientScreenShakeStop`; no RNG | [I] |
| 62 | `CltMissHit62BaalLight` | `baal taunt lightning control` | `CltHitSubMissile1`, `cHitPar1`; stack-seeded `RNG_Range` | [I] |
| 63 | `CltMissHit63BaalPoison` | `baal taunt poison control` | `CltHitSubMissile1`, `cHitPar1`; no direct RNG | [I] |
| 64 | `CltMissHit64Unused` | *(unused)* | `CltHitSubMissile1`, `cHitPar1`; no direct RNG | [I] |

## Outputs

- **Client-local unit entries (`B1`, `B2`)**: monotonic GUIDs (`g_ClientLocalUnitIdSeq`) with `flags` bits 21–22 set (`(1 << 21) | (1 << 22)`) partitioned into `g_ClientLocalUnitHash`, never colliding with server unit IDs in `g_ClientServerUnitHash`. [C]
- **Client visual side effects (`C1..C5`, `E..H`)**: spawned local client missiles, attached unit overlays, dynamic light radius updates, sound playback requests, and viewport camera shake — with zero writes to any server game or unit seed. [C] dispatchers & verified handlers, [I] remaining catalogue bodies

## Worked example

1. **Bit-21 local vs server unit hash partition (&):**
   - When `CltVisSor` casts `Blizzard` and `Frozen Orb`, `ClientUnitCreateLocal` increments `g_ClientLocalUnitIdSeq` (`1 300/1 300` live calls) and sets `flags` bits 21–22 (`(1 << 21) | (1 << 22)`). `ClientUnitHashInsert` routes all `1 366` `bit-21 = 1` units to `g_ClientLocalUnitHash` and all `587` `bit-21 = 0` S2C server units to `g_ClientServerUnitHash`; on missile hit/expiry, `CltMissileHit` removes all `868` expired local missiles via `ClientUnitRemoveLocal`. Ignoring bit 21 fails all `1 366` live inserts (`6` emulated inserts). [C]
2. **Blizzard inclusive shard pick and Glacial Spike 2-step shard scatter:**
   - Across `61/61` live Blizzard shard hits, `CltMissHit19Blizzard` draws `sub1 + RNG_RangeB(&missile.seed, sub2 − sub1 + 1)` on client `missile+0x20` (`pGame = 0`); dropping `+ 1` fails `37/61` live hits (`9/17` emulated).
   - Across `4/4` live Glacial Spike hits against Eldritch's pack, `CltMissHit14FreezingArrow` steps `missile+0x20` twice (`pat = seed1 mod 3`, `rot = seed2 & 7`) into `g_FreezingShardPatterns`; a 1-step mutation fails `4/4` live hits (`12/13` emulated).
   - Across `2/2` live Fire Ball hits, `CltMissHit01Explode` spawns hardcoded missile ID `0x109` (`265` `fireexplosion2`). [C] (`CltMissHit19Blizzard`, `CltMissHit14FreezingArrow`, `CltMissHit01Explode`)

## Reimplementation notes

- **Client-local units are partitioned from server units by `flags (+0xC4)` bit 21 (`0x200000`), and `g_ClientLocalUnitIdSeq` wraps `0xFFFFFFFF → 0`.** `ClientUnitHashInsert` splits bit-21 `1` into `g_ClientLocalUnitHash` and `0` into `g_ClientServerUnitHash` with descending-GUID chains (`+0xE4`), and `CltMissileHit` splits removal on the same bit. [C] (`ClientUnitCreateLocal`, `ClientUnitHashInsert`, `CltMissileHit`)
- **`Baal Corpse Explode` (`id = 285`) has `cltstfunc = 82` (OOB `≥ 70`, skipped), while `g_CltSkillDoFuncs[82]` (`CltSkillDo82BaalCorpseUnused`) is its unreachable do-function.** It hardcodes skill `285`'s record offset (`0x27CCC`), proving row `285` placed `82` in `cltstfunc` instead of `cltdofunc`. [I]
- **`CltSkillDo` overrides `cltdofunc` with `ItemCltEffect` strictly when `isItemCast ≠ 0` and `ItemCltEffect > 1` (not `≥ 1`), and `CltSkillPrgFinisher` omits `< 130` inside its `prgstack` loop.** [C] `ItemCltEffect > 1` (`CltSkillDo`), [I] `prgstack` missing `< 130` (`CltSkillPrgFinisher`)
- **`CltMissileDo` dispatches via `jmp eax` with no `NULL` check (`slots 69..90` are `NULL`), whereas `CltMissileHit` checks `≠ NULL` and safely skips `desertfireball` (`pCltHitFunc = 11`) and row `568` (`*16` = `-584`).** [C] (`CltMissileDo`, `CltMissileHit`)
- **`Missiles.CHitCalc1` (`+0x8C`) has zero client readers.** `CltMissHit12Immolation` (`immolationarrow`, the sole stock row setting `CHitCalc1`) instead evaluates `SHitCalc1` (`+0x88`). [I] (`CltMissHit12Immolation`, `Missiles.txt:SHitCalc1`)
- **`CltMissHit01Explode` hardcodes `0x109` (`fireexplosion2`), and `mhit[26]`/`mhit[46]` read server `HitSubMissile1` (`+0x24`).** `CltMissHit01Explode` checks `CltHitSubMissile1 ≥ 0` only as a boolean gate and pushes `0x109` (`265`); `CltMissHit26FistHeavens` gates on server `HitSubMissile1 ≥ 0` before spawning `CltHitSubMissile1`, and `CltMissHit46CatapultCharged` spawns `HitSubMissile1` directly. [C] hardcoded `0x109` (`CltMissHit01Explode`), [I] `HitSubMissile1` reads (`CltMissHit26FistHeavens`, `CltMissHit46CatapultCharged`)
- **The 64-spoke nova helper XORs flag `0x4000` (suppress light) on every alternate spoke of `0xB0` (`diabfire`), and its spoke-spawn helper steps an inline LCG (`mod 6 = 0`) on `caster+0x20` when `cltmissileb ≠ −1`.** [I]
- **`ClientMissileFlicker` updates light radius only when `(frameFp & 0x300) = 0` (every 4 frames), and `ClientMissilePierceInit` predicts pierce on an ephemeral stack seed (forced `0` for remote players).** [C] flicker mask `0x300` (`ClientMissileFlicker`), [I] stack-seed pierce (`ClientMissilePierceInit`)
- **`CltMissHit19Blizzard` draws an inclusive range `[CltHitSubMissile1, CltHitSubMissile2]`, and `CltMissHit14FreezingArrow` advances `missile+0x20` by two inline LCG steps (`seed1 mod 3`, `seed2 & 7`).** [C] (`CltMissHit19Blizzard`, `CltMissHit14FreezingArrow`)
