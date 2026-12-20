---
title: "Item and `SkillDesc` tooltips"
sidebar:
  order: 8
---

## Purpose

Given a hovered item unit (normal, magic, rare, unique, set, runeword, gem/rune, potion, book/tome, quest item or gamble/vendor item) or a skill on the skill tree, speed-bar or HUD button, the client tooltip subsystem evaluates display stat values, merges `dgrp` stat groups, coalesces range damages, orders magic properties by `ItemStatCost` `descpriority`, formats every `descfunc` (`1..28`) and `SkillDesc` `descline` (`1..75`, using `skilldesccode.bin` bytecode), dispatches character-screen `descdam` (`1..24`) and `descatt` (`1..5`), and concatenates all lines **bottom-to-top** into one UTF-16 string carrying `ÿc<digit>` colour escapes for `FONT_DrawText`.

This specification stops at the assembled UTF-16 tooltip string and character-screen numeric output handed to the font engine.

## Entry points

| When | Function | Tag |
|---|---|---|
| Hover over an item in inventory, stash, cube, vendor, ground or equipment | `ITEMDESC_BuildHoverTooltip`, `ITEMDESC_BuildSetTooltip`, `ITEMDESC_BuildBookTooltip`, `ITEMDESC_BuildGambleTooltip` | [C] `BuildHoverTooltip`, `BuildSetTooltip`, `BuildBookTooltip`; [I] `BuildGambleTooltip` |
| Format item stat block, evaluate stat value, check `dgrp`, format one stat | `ITEMDESC_BuildStatLines`, `ITEMDESC_BuildMergedPropBlock`, `ITEMDESC_EvalStatVal`, `ITEMDESC_CheckDescGroup`, `ITEMDESC_FormatStat` | [C] `EvalStatVal`, `CheckDescGroup`, `FormatStat`; [I] `BuildStatLines`, `BuildMergedPropBlock` |
| Load-time `ItemStatCost` `descpriority` sort | `ITEMSTATCOST_Load`, `ITEMSTATCOST_DescPriorityCmp` | [C] `DescPriorityCmp` I/O map; [I] `ITEMSTATCOST_Load` sort table build |
| UTF-16 formatting and colour-escape helper | `UNICODE_Sprintf`, `CLIENT_PrependColorCode` | [C] |
| Hover over a skill on the skill tree, speed-bar or HUD button | `SKILLDESC_BuildTreeTooltip`, `SKILLDESC_BuildHudTooltip`, `SKILLDESC_BuildSpeedbarTooltip`, `SKILLDESC_FormatDescLine` | [C] `BuildTreeTooltip`, `BuildHudTooltip`, `FormatDescLine`; [I] `BuildSpeedbarTooltip` |
| Character-screen skill damage and attack rating readout | `SKILLDESC_CharScreenDrawDamage`, `SKILLDESC_CharScreenGetAR` | [C] `CharScreenGetAR` `descatt` `1..5` dispatch; [I] `CharScreenDrawDamage` and handler bodies |

## Inputs

### Tables and formats

| Anchor | Used for |
|---|---|
| `ItemStatCost.txt:descpriority`, `ItemStatCost.txt:descfunc`, `ItemStatCost.txt:descval`, `ItemStatCost.txt:descstrpos`, `ItemStatCost.txt:descstrneg`, `ItemStatCost.txt:descstr2`, `ItemStatCost.txt:dgrp`, `ItemStatCost.txt:dgrpfunc`, `ItemStatCost.txt:dgrpval`, `ItemStatCost.txt:dgrpstrpos`, `ItemStatCost.txt:dgrpstrneg`, `ItemStatCost.txt:dgrpstr2`, `ItemStatCost.txt:ValShift`, `ItemStatCost.txt:op` (`op param`, `op base`), `ItemStatCost.txt:stuff` | `359` stat rows (`207` with `descfunc != 0`, `23` distinct `descfunc` IDs, `2` `dgrpfunc` IDs `1`/`19`, `2` `dgrp` groups across `8` rows), priority ordering, stat evaluation, `dgrp` merging and `skillShift`/`skillMask` packing |
| `SkillDesc.txt:descline1`, `SkillDesc.txt:dsc2line1`, `SkillDesc.txt:dsc3line1`, `SkillDesc.txt:descdam`, `SkillDesc.txt:descatt`, `SkillDesc.txt:SkillPage`, `SkillDesc.txt:IconCel` | `221` skill description rows (`1 135` non-blank line slots across `62` distinct `descline` IDs in `1..73`, `24` `descdam` handlers, `5` `descatt` handlers) plus `skilldesccode.bin` bytecode |
| `Skills.txt:mana`, `Skills.txt:lvlmana`, `Skills.txt:minmana`, `Skills.txt:manashift`, `Skills.txt:charclass` | Skill mana cost formula (including signed `i16` `lvlmana`), class restriction (`descfunc 28` `+3` cap), and skill-level calc evaluation |
| `Gems.txt:name`, `SetItems.txt:index`, `CharStats.txt:class`, `MonStats.txt:Id`, `MonType.txt:type`, `Missiles.txt:Missile` | Gem/rune Weapons/Armor/Helms/Shields blocks, set bonus flags, class/tab/only strings, reanimate monster names, vs-`MonType` plurals, and missile range/duration lookups |
| tbl.md | UTF-16 string lookup by `.tbl` index (`STRTABLE_GetByIndex`, [data/strings](../../spec-data/strings/)) |

### Runtime state

| State | Type | Source |
|---|---|---|
| Viewer player unit | `Unit*` | `ClientPlayerGet`; supplies viewer level, stats (`op 2..5` base), class (`descfunc 28`), and skill levels |
| `DataTables+0xBD8` / `+0xBDC` | `i16*`, `i32` | Sorted stat-ID array (`207` entries in stock) ascending by signed `i16` `descpriority`, built at load time by `ITEMSTATCOST_Load` |
| `DataTables+0xC6C` / `+0xC70` | `u32`, `u32` | `skillShift` (`6` in stock, from `ItemStatCost[0].stuff` clamped to `1..8` else `6`) and `skillMask` (`(1 << skillShift) - 1 = 0x3F`) |
| `g_pClientAct` & act time-of-day | `Act*`, `u32` | `ActTimeOfDay`; selects current period/value for `descfunc 17`/`18` |

### Constants

| Name | Value | Anchor | Tag |
|---|---|---|---|
| Colour-escape prefix `.tbl` index | `0x0F9A` (`"ÿc"`) followed by `u16(color + '0')` | `CLIENT_PrependColorCode` | [C] |
| Blank `.tbl` string sentinel | `0x1506` (`5 382`); `descstr2` substitutes `0x2B53` (`"(Based on Character Level)"`) | `ITEMDESC_FormatStat`, `SKILLDESC_FormatDescLine` | [C] |
| Hardcoded orange (`8`) override items | Item type `0x4A` (`74`, Rune) and 4-char codes `"ceh "`, `"bet "`, `"tes "`, `"fed "`, `"toa "` (Respec Essences / Token), `"dhn "`, `"bey "`, `"mbr "` (Uber Organs), `"pk1 "`, `"pk2 "`, `"pk3 "` (Pandemonium Keys) | `ITEMDESC_BuildHoverTooltip` | [I] |
| `SkillDesc` element string IDs (`1..6`) | `1 → 0x10A1`, `2 → 0x10A3`, `3 → 0x10C3`, `4 → 0x10A2`, `5 → 0x10A4`, `6 → 0x0DC4`, else `0` | `SKILLDESC_GetElemStrId` | [C] |
| `SkillDesc` element colour indices (`1..5`) | `1 → 1` (red), `2 → 9` (yellow), `3 → 3` (blue), `4 → 3` (blue), `5 → 2` (green), else `0` | `SKILLDESC_GetElemColor` | [C] |
| `descfunc` / `descline` switch bounds | `descfunc` `1..28`; `descline` `1..75`; `descdam` `1..24`; `descatt` `1..5` | `ITEMDESC_FormatStat`, `SKILLDESC_FormatDescLine`, `SKILLDESC_CharScreenDrawDamage`, `SKILLDESC_CharScreenGetAR` | [C] `descatt` dispatch / `descfunc` & `descline` bounds; [I] `descdam` table & unreached arms |

## Algorithm

### A. Bottom-up item tooltip assembly and quality colours

```mermaid
flowchart TD
  H["ITEMDESC_BuildHoverTooltip"] --> SP{"Special item?"}
  SP -->|"Gamble / hidden"| G["ITEMDESC_BuildGambleTooltip"]
  SP -->|"Book / Tome (type 0x12)"| B["ITEMDESC_BuildBookTooltip"]
  SP -->|"Identified Set"| S["ITEMDESC_BuildSetTooltip"]
  SP -->|"Standard item"| L1["1. Price / Unrepairable / Untradeable (bottom)"]
  L1 --> L2["2. Ethereal / Socketed (N)"]
  L2 --> L3["3. Magic properties sorted ascending descpriority"]
  L3 --> L4["4. Base stats: Req Lvl/Str/Dex, Qty/Dur, Block, Def, Smite/Kick, Dmg, Speed"]
  L4 --> L5["5. Socketed rune letters & Gem/Rune slot bonuses"]
  L5 --> L6["6. Quality colour escape + Item Name (renders at TOP)"]
```

```
A1. Bottom-up buffer concatenation:                                                       [C]
  1. Because FONT_DrawText decrements y on every '\n' (client/fonts), every item and
     skill tooltip builder appends lines bottom-to-top: the first line appended renders
     at the bottom of the popup and the name/header appended last renders at the top.
     (Live: 18/18 item tooltips across normal/gem/potion/magic/rare/unique/set/book/
     live-formed Stealth runeword.)
  2. Gamble/hidden items dispatch to ITEMDESC_BuildGambleTooltip ("???" / gamble price)   [I]
     before standard assembly.

A2. Quality colour selection and hardcoded overrides:                                     [I]
  1. Base colour from item quality:
       4 (Magic)    → 3 (blue)      5 (Set)      → 2 (green)
       6 (Rare)     → 9 (yellow)    7 (Unique)   → 4 (gold)
       8 (Crafted)  → 8 (orange)    9 (Tempered) → 10 (dark green)
       default (1..3 Normal) → 5 (grey) if (flags & 0x800) != 0 or ((flags >> 22) & 1) != 0
                               else 0 (white)
  2. Unidentified ((flags & 0x10) == 0) in vendor/gamble store modes 1..9 → force 0 (white).
  3. Broken/unusable ((flags & 0x100) != 0) → force 1 (red).
  4. Quest items (Items+0x12A != 0, excluding Wirt's Leg "leg ") → force 4 (gold),
     append "Right Click to Read" (0x089D) for "bkd " or "Right Click to Open" (0x089C)
     for "box ".
  5. Hardcoded orange (8) override: item type 0x4A (Rune) or codes "ceh ", "bet ", "tes ",
     "fed ", "toa ", "dhn ", "bey ", "mbr ", "pk1 ", "pk2 ", "pk3 " → unconditionally 8.
  6. CLIENT_PrependColorCode(buf, color) prepends STRTABLE(0x0F9A) ("ÿc") followed by     [C]
     u16(color + '0').

A3. Standard bottom-to-top sub-line builders:                                             [I]
  1. Price / trade / repair line (ITEMDESC_AppendPriceLine).
  2. Ethereal / Socketed line (ITEMDESC_AppendEthSocketLine): emits
     "Ethereal (Cannot be Repaired)", "Socketed (N)", or both joined by ", ".
  3. Magic property block (ITEMDESC_BuildStatLines; § B below).
     For identified Set items (ITEMDESC_BuildSetTooltip): also inserts green
     partial set bonuses (ITEMDESC_AppendPartialSetBonuses, states 0xA5..0xAA,
     per-item setitems+0x87 == 1 vs count-based == 2 via popcount table),
     gold full-set bonuses (ITEMDESC_AppendFullSetBonuses), and
     green/red set member list.
  4. Requirements (red colour 1 if unmet by viewer):
       - Required Level (ITEMDESC_AppendReqLevelLine)
       - Required Strength / Dexterity (ITEMDESC_AppendReqStrLine,
         ITEMDESC_AppendReqDexLine): apply stat 0x5B (item_req_percent) via
         MulDiv(req, 100 + reqPct, 100), then subtract 10 if ethereal ((flags >> 22) & 1 != 0).
  5. Quantity, Durability (ITEMDESC_AppendDurabilityLine,
     omitted on throwables/indestructible), Chance to Block capped at 75% (0x4B)
     (ITEMDESC_AppendBlockLine), Defense (ITEMDESC_AppendDefenseLine,
     blue if enhanced), Smite/Kick damage (ITEMDESC_AppendSmiteKickLine),
     Weapon 1H/2H/Throw/Potion damage (ITEMDESC_AppendWeaponDamage,
     blue if enhanced), class-relative Weapon Speed (ITEMDESC_AppendWeaponSpeedLine),
     and special item hints (Items+0xB4 ∈ 1..4, ITEMDESC_AppendItemSpecialDesc).
  6. Socketable gem/rune lines (type 0x35: ITEMDESC_AppendSocketableLines →
     ITEMDESC_FormatGemRuneMods for Weapons 0x2B43 / Armor 0x2B44 / Helms
     0x2B41 / Shields 0x2B42 from Gems.txt) and socketed rune letters in '...'
     (ItemDescRuneLetters).
  7. Top name line via ClientItemNameBuild (ClientFormatArgs
     %0/%1/%2 + grammatical tags [ms]/[fs]/[pl]; personalization
     when (flags & 0x1000000) != 0).
```

### B. `descpriority` sorting, property merging, `dgrp` scan and stat evaluation

```mermaid
flowchart LR
  Load["ITEMSTATCOST_Load<br/>collect descfunc != 0 (207 rows)<br/>qsort ascending s16 descpriority"] --> Merge["ITEMDESC_BuildMergedPropBlock<br/>merge item + state 0xAB + sockets"]
  Merge --> Coalesce["Blunt +50% Undead<br/>Range-damage coalescing"]
  Coalesce --> Loop["Loop i = 0 .. count-1<br/>(lowest descpriority first → bottom)"]
  Loop --> Eval["ITEMDESC_EvalStatVal<br/>op 2..5, sar ValShift, blunt +50"]
  Eval --> Dgrp["ITEMDESC_CheckDescGroup<br/>scan downward → emit only on lowest statId"]
  Dgrp --> Fmt["ITEMDESC_FormatStat<br/>descfunc 1..28 / dgrpfunc"]
```

```
B1. Load-time descpriority sort and skill-param packing:
  1. ITEMSTATCOST_DescPriorityCmp(a, b) compares {i16 statId, i16 descpriority} as        [C]
     signed i16 ascending: (a.prio < b.prio) ? -1 : ((a.prio != b.prio) ? 1 : 0).
     (8/8 emulated cases; unsigned mutation fails 4.)
  2. ITEMSTATCOST_Load collects all rows with descfunc != 0 (207 stock rows of 359,       [I]
     ItemStatCost.txt:descfunc), sorts with _qsort(..., ITEMSTATCOST_DescPriorityCmp),
     and writes the sorted i16 stat IDs to DataTables+0xBD8 (count at +0xBDC). It reads
     ItemStatCost[0].stuff (+0x140, stock 6, clamped to 1..8 else 6) into DataTables+0xC6C
     (skillShift = 6) and sets DataTables+0xC70 (skillMask = (1 << skillShift) - 1 = 0x3F).

B2. Property block merging and range-damage coalescing:                                   [I]
  1. ITEMDESC_BuildStatLines routes potions (type 0x0B) to ITEMDESC_FormatPotionProps
     (6-entry descriptor table) and all other items
     to ITEMDESC_BuildMergedPropBlock.
  2. ITEMDESC_BuildMergedPropBlock merges the item's own StatList, state 0xAB (socketed /
     runeword bonuses), and all socketed gem/rune StatLists into one temporary list, then:
       a. If item is a blunt weapon (type 0x39) and stat 0x7A == 0, emits "+50% Damage to
          Undead".
       b. Calls ITEMDESC_CollectRangeDamages and ITEMDESC_FormatRangeDamage to coalesce
          paired damage stats: 0x11/0x12 (ED% 0x2727), 0x15..0x18 (phys min/max 0x0E27),
          0x30/0x31 (fire 0x0E1D/0x0E1C), 0x32/0x33 (ltng 0x0E21/0x0E20), 0x34/0x35
          (magic 0x0E23/0x0E22), 0x36/0x37 (cold 0x0E1F/0x0E1E), and 0x39/0x3A/0x3B
          (poison: len ← poisonlength ÷ max(1, stat 0x146 poison_count), secs ← len ÷ 25,
          minTot ← (min × len + 128) >> 8, maxTot ← (max × len + 128) >> 8, 0x0E25/0x0E24).
       c. Iterates DataTables+0xBD8 from index 0 to count - 1 (lowest descpriority first,
          so highest descpriority ends up at the top of the bottom-up buffer), suppressing
          stat 0x17 when 0x15 != 0 and stat 0x18 when 0x16 != 0, and calling
          ITEMDESC_FormatStat for each stat/param pair.
       d. Appends "Indestructible" (0x52F8) fallback when nodurability == 0 && durability
          != 0 && stat 0x98 < 1 && maxDurability == 0.

B3. ITEMDESC_EvalStatVal(rawVal: i32, rec: ItemStatCost*, item: Unit*, statId: i32) → i32:
  1. val: i32 ← rawVal                                                                    [C]
  2. if rec.op ∈ 2..5 then:                                                               [C]
       if rec.op_base out of ItemStatCost bounds then return 0
       base: i32 ← STATLIST_GetUnitStatSigned(ClientPlayerGet(), rec.op_base, 0)
       val ← (rawVal × (base >> baseRec.ValShift)) >> rec.op_param                        ; arithmetic right shift; live stat_no_op_scale fails 4
  3. val ← val >> rec.ValShift                                                            [C]; arithmetic sar; live stat_no_valshift fails 6
  4. if statId = 0x7A (122) and item ≠ NULL and item.type = 4 then:                       [C]
       if ITEMS_UnitIsType(item, 0x39) then val ← val + 50                                ; blunt +50% undead; live 69/69 matched
  5. return val

B4. ITEMDESC_CheckDescGroup(item, statList, statId, evalVal, rec, pIsFirst) → i32:        [C]
  1. if rec.dgrp = 0 then return 0
  2. for i ← statCount - 1 down to 0:                                                     ; downward scan! upward mutation fails 4
       if ItemStatCost[i].dgrp = rec.dgrp then:
         pIsFirst[0] ← (i = statId) ? 1 : 0                                               ; overwritten every match → 1 iff lowest statId
         v ← ITEMDESC_EvalStatVal(statList[i, param=0], ItemStatCost[i], item, i)
         if v ≠ evalVal then return 0
  3. return 1
     ; Stock groups: dgrp=1 (All Attributes → emits only on statId 0 strength),
     ; dgrp=2 (All Resistances → emits only on statId 39 fireresist).
```

### C. All `28` `ItemStatCost` `descfunc` arms (`1..28`)

Pre-switch path of `ITEMDESC_FormatStat` (`[C]` up to `_vsnprintf` boundary, `9/9` emulated cases; full end-to-end string output `[C]` for `10` live-exercised arms `{1, 2, 3, 4, 6, 13, 14, 15, 19, 24}`, `69/69` live cases):

```
C1. Pre-switch setup and descval/descstr2 tail:
  1. Validate 0 <= statId < statCount and compute val ← ITEMDESC_EvalStatVal(...).        [C]
  2. Run dgrpHit ← ITEMDESC_CheckDescGroup(..., &isFirst).
     If dgrpHit = 1 and isFirst = 0 then return 0 (suppress higher group member;
     live item_emit_all_dgrp fails 9).
  3. Select active descriptor fields: dgrpfunc/dgrpval/dgrpstrpos/dgrpstrneg/dgrpstr2
     when dgrpHit = 1, else descfunc/descval/descstrpos/descstrneg/descstr2.
     Choose strKey ← (val >= 0) ? strpos : strneg and str ← STRTABLE_GetByIndex(strKey).
  4. Format vbuf via _vsnprintf(vbuf, 10, "%d", val).
  5. Switch on u32(df - 1) <= 0x1B (28 arms); out of 1..28 returns 0.                     [C]
  6. descval (dv) placement across standard arms:
       dv = 1 → "<vbuf> <str>"     dv = 2 → "<str> <vbuf>"     dv = 0 → "<str>" only
  7. Post-switch descstr2 tail for df ∈ {6, 7, 8, 9, 10, 21}:                             [C] df=6 (item_no_descstr2 fails 4); [I] df ∈ {7, 8, 9, 10, 21}
       append " " + STRTABLE(descstr2 != 0x1506 ? descstr2 : 0x2B53)
       ; 0x2B53 = "(Based on Character Level)"
```

All `28` `descfunc` arms (`23` used in stock `descfunc`, `2` in stock `dgrpfunc` `{1, 19}`, **`4` unused in both: `10, 21, 25, 26`**):

| ID | Stock use | Exact behaviour | Tag & anchors |
|---:|---|---|---|
| `1` | `descfunc`, `dgrpfunc` | `vbuf = (val > 0 ? "+" : "") + "%d"`; emit per `dv` (`0/1/2`) | [C] |
| `2` | `descfunc` | `vbuf = "%d%"`; emit per `dv` (`0/1/2`) | [C] |
| `3` | `descfunc` | `vbuf = "%d"`; emit per `dv` (`0/1/2`) | [C] |
| `4` | `descfunc` | `vbuf = (val > 0 ? "+" : "") + "%d%"`; emit per `dv` (`0/1/2`) | [C] |
| `5` | `descfunc` | `pct: i32 ← (val × 100) ÷ 128` (truncating); `vbuf = "%d%"`; emit per `dv` | [I] |
| `6` | `descfunc` | Same as `1`, plus `" " + descstr2` tail (`0x1506 → 0x2B53`) | [C] |
| `7` | `descfunc` | Same as `2`, plus `" " + descstr2` tail | [I] |
| `8` | `descfunc` | Same as `4`, plus `" " + descstr2` tail | [I] |
| `9` | `descfunc` | Same as `3`, plus `" " + descstr2` tail | [I] |
| `10` | **Unused** | Same as `5`, plus `" " + descstr2` tail | [I] |
| `11` | `descfunc` | Self-repair: `val ≤ 0` → `UNICODE_Sprintf(0x52F9, 25)`; else `t ← 2500 ÷ val`, if `t ≤ 30` → `0x52F9(1)` else `0x52FA(1, (t + 12) ÷ 25)` | [I] |
| `12` | `descfunc` | Same as `1`, **except when `val == 1`**: `vbuf` stays `""` (empty), still inserting the `" "` separator for `dv = 1/2` | [I] |
| `13` | `descfunc` | Class skills: returns `0` if `val == 0` or `CHARSTATS_GetRecord(param) == NULL`; `vbuf = (val > 0 ? "+" : "") + "%d"` with `CharStats+0x52` (`StrAllSkills`) per `dv` | [C] (`CHARSTATS_GetRecord`) |
| `14` | `descfunc` | Skill tab: `classId ← param >> 3`, `tab ← param & 7` (returns `0` if `tab > 2` or invalid class); `UNICODE_Sprintf(CharStats.StrSkillTab[tab], val) + " " + CharStats.StrClassOnly` | [C] live `param = 2`; [I] general `tab > 2` rejection |
| `15` | `descfunc` | Chance to cast: `skillId ← param >> skillShift`, `slvl ← param & skillMask` (returns `0` if `skillId ≤ 0` or OOB); calls `UNICODE_Sprintf(out, descstrpos, val, 0, slvl, skillName)` — the extra dummy `0` compensates for `UNICODE_Sprintf` advancing `va_list` on `%%` | [C] (`UNICODE_Sprintf`) |
| `16` | `descfunc` | Aura when equipped: resolves `skillName` from `param`, calls `UNICODE_Sprintf(out, str, val, skillName)` | [I] |
| `17` | `descfunc` | Time-of-day flat: unpacks `period ← val & 3`, `minVal ← ((val >> 2) & 0x3FF) − 256`, `maxVal ← ((val >> 12) & 0x3FF) − 256` via `STAT_ByTimeValue` (and `ActTimeOfDay` if `g_pClientAct != NULL`, else `minVal`), prepends `STRTABLE(timePeriodStrIds[clamp(period, 0, 3)])` (`0x52F3/0x52F5/0x52F2/0x52F4`) + `"\n"`, then `(+/-)curVal` + `str` per `dv` (sign check tests original packed `val < 0`) | [C] `STAT_ByTimeValue` unpack (`STAT_ByTimeValue`); [I] post-unpack formatting |
| `18` | `descfunc` | Same as `17`, appending `"%"` after the numeric value | [C] `STAT_ByTimeValue` unpack (`STAT_ByTimeValue`); [I] post-unpack formatting |
| `19` | `dgrpfunc` only | `UNICODE_Sprintf(out, str, val)` | [C] |
| `20` | `descfunc` | Negates `val` (`-val`), re-formats `"%d"`, appends `"%"`, emits per `dv` | [I] |
| `21` | **Unused** | Same as `20`, plus `" " + descstr2` tail (`0x1506 → 0x2B53`) | [I] |
| `22` | `descfunc` | vs `MonType` (lookup by `param`): `(+/-)val%` + `str` per `dv`, then `"vs "` (`0x0F9D` + `0x0F9B`) + `MonType+0x0A` (`strplur`) | [I] |
| `23` | `descfunc` | Reanimate (`MONSTATS_GetRecord(param)`): `val%` + `str` per `dv`, then `" "` + `MonStats+0x06` (`NameStr`) | [I] (`MONSTATS_GetRecord`) |
| `24` | `descfunc` | Charges: `skillId ← param >> skillShift`, `slvl ← param & skillMask`, `cur ← val & 0xFF`, `max ← val >> 8`; emits `STRTABLE(0x5301 "Level") + " " + slvl + " " + skillName + " " + UNICODE_Sprintf(str, cur, max)` | [C] |
| `25` | **Unused** | **Buggy:** negates `val` in place without re-formatting `vbuf`, then jumps into arm `1`, so `+5` prints `"5"` (missing `"-"`) and `-5` prints `"+-5"`; no `descstr2` tail | [I] |
| `26` | **Unused** | Identical jump target and bug as `25`; neither appends `"%"` nor `descstr2` | [I] |
| `27` | `descfunc` | Class-restricted `+N to <skill> (<Class> Only)`: returns `0` if `val == 0`; gets class via skill-class lookup + `CHARSTATS_GetRecord(classId)+0x5A` | [I] (`CHARSTATS_GetRecord`) |
| `28` | `descfunc` | `oskill` `+N to <skill>`: looks up `SKILLS_GetRecord(param)`, compares `Skills.charclass` (`+0x0C`) against viewer class (`item` if `type == 0` else `ClientPlayerGet()`); if equal and `val > 3`, **clamps `val ← 3`**, re-formats `val`, emits `(+/-)val to <skillName>` | [I] (`SKILLS_GetRecord`) |

### D. `SkillDesc` tooltip builders, core helpers and all `75` `descline` arms

```mermaid
flowchart TD
  BT["SKILLDESC_BuildTreeTooltip"] --> S3["Bottom: dsc3line7..1 (slots 16..10 at slvl+1)"]
  S3 --> SN["Next/First Level: descline1..6 (slots 0..5 at slvl+1)"]
  SN --> SC["Current Skill Level (if slvl > 0): descline1..6 (slots 0..5 at slvl)"]
  SC --> S2["dsc2line1..4 (slots 6..9 at slvl+1)"]
  S2 --> SH["Top: str long + str name + prereq / item-granted headers"]

  FD["SKILLDESC_FormatDescLine"] --> CA["calca = SKILLS_EvalDescCalc(unit, +0x98+slot*4, skillId, slvl)"]
  CA --> CB["calcb = SKILLS_EvalDescCalc(unit, +0xDC+slot*4, skillId, slvl)"]
  CB --> SW["switch u8 SkillDesc[+0x42 + slot] (1..75)"]
```

```
D1. Three SkillDesc tooltip builders (bottom-up concatenation):
  1. SKILLDESC_BuildTreeTooltip (skill tree hover): appends dsc3line7..1 (slots 16..10    [C]
     at slvl + 1), "Next Level"/"First Level" (descline1..6 at slvl + 1), "Current Skill
     Level: N" (descline1..6 at slvl, when slvl > 0), dsc2line1..4 (slots 6..9 at slvl + 1),
     str long, str name, and prereq/item-granted headers (12 live tree tooltips).
  2. SKILLDESC_BuildHudTooltip (left/right HUD button): emits only slots 0..9             [C]
     (descline1..6 + dsc2line1..4, never dsc3line), Assassin Attack "Finishing Move - "
     (0x5722), str short, and str name (5 live HUD tooltips).
  3. SKILLDESC_BuildSpeedbarTooltip (speedbar / unlearned): adds Required Level           [I]
     (reqlevel + slvl) or Max Level (20) lines.

D2. SKILLDESC_FormatManaLine(skillRec, out, skillId, slvl, calca):                        [C]
  1. Read mana: i16 (+0x18A), lvlmana: i16 (+0x18C, SIGNED — Teleport = -1; unsigned
     mutation sd_lvlmana_unsigned fails 2 live), minmana: u16, manashift: u8.
  2. if mana = 0 and lvlmana = 0 then return 0
  3. if skill is charge-granted (charges != 0) then dispatch charge display helper
  4. cost: i32 ← max(((slvl - 1) × i32(lvlmana) + i32(mana)) << manashift, i32(minmana) << 8)
  5. Fractional display iff manashift ≠ 8 and (i32(lvlmana) << manashift) ≤ 256 and cost ≤ 6400:
       - if calca ≤ 10 → format (cost ÷ 256, ((cost mod 256) × 10) ÷ 256) via fixed-point tenths helper
         (e.g., Fire Bolt "Mana Cost: 2.5")
       - if calca > 10 → format scaled by calca via scaled fixed-point helper
     Else → format integer cost >> 8 via integer-line helper.
     (9/9 emulated up to helper boundaries + 21 live.)

D3. Duration and radius math helpers:
  1. SKILLDESC_FormatDuration(frames: i32, strId, bPlus):                                 [C]
       secs: i32 ← frames ÷ 25                                                            ; C truncating divide
       tenths: i32 ← ((frames mod 25) × 10) ÷ 25
       if secs = 0 and tenths = 0 then return 0
       if tenths = 0 then formatInt(secs) else formatTenths(secs, tenths)
     Post-call appends " second" (0x10AB) iff secs = 1 and tenths = 0, else " seconds"    [I]
     (0x10AC).
  2. SKILLDESC_FormatRadiusFull(val: i32, strId):                                         [C]
       q: i32 ← (val × 20) ÷ 3
       whole ← max(1, q ÷ 10)
       tenths ← q mod 10
  3. SKILLDESC_FormatRadiusHalf(val: i32, strId):                                         [C]
       q: i32 ← (val × 10) ÷ 3
       whole ← max(1, q ÷ 10)
       tenths ← q mod 10
     Post-call appends " yard" (0x10C0) iff whole = 1, else " yards" (0x10B6).            [I]

D4. SKILLDESC_FormatDescLine(unit, skillId, slvl, slot, out):                             [C]
  1. Resolve SkillDesc record via SkillDescRec.
  2. Evaluate calca ← SKILLS_EvalDescCalc(unit, +0x98 + slot×4, skillId, slvl) and
     calcb ← SKILLS_EvalDescCalc(unit, +0xDC + slot×4, skillId, slvl) (data/calc).
  3. Read texta ← u16 at sd+0x54+slot×2, textb ← u16 at sd+0x76+slot×2,
     lineId ← u8 at sd+0x42+slot.
  4. If u32(lineId - 1) > 0x4A (i.e. lineId = 0 or lineId > 75) then return 0.
     Otherwise dispatch through the 75-arm descline jump table (arms 1..75 below).
     (284/284 live across 20 IDs {0, 1, 2, 3, 7, 8, 9, 10, 11, 12, 18, 19, 22, 23, 27,
     28, 29, 30, 40, 63}; 17/17 emulated including 4, 5, 6, 37, 57, 60, 61, 73 & OOB.)
```

Complete `descline` switch (`1..75`; `ca = calca`, `cb = calcb`, `ta = texta`, `tb = textb`; `62` stock-used in `1..73` + **`13` unused-in-stock** marked **(unused)**). Live dispatch & formatting is `[C]` on `{1, 2, 3, 7, 8, 9, 10, 11, 12, 18, 19, 22, 23, 27, 28, 29, 30, 40, 63}`, emulated dispatch is `[C]` on `{1..7, 12, 19, 37, 57, 60, 61, 73}`, and unexercised arm bodies are `[I]`:

| ID | Handler / behaviour | Tag |
|---:|---|---|
| `1` | `SKILLDESC_FormatManaLine(skillRec, out, skillId, slvl, ca)` | [C] |
| `2` | Percent formatter (`ca, ta, tb, bPlus=1`): `<ta> +<ca>% <tb>` | [C] |
| `3` | Percent formatter (`ca, ta, tb, bPlus=0`): `<ta> <ca>% <tb>` | [C] |
| `4` | Integer suffix formatter (`ca, ta, bPlus=1`): `<ta> +<ca>` | [C] dispatch; [I] body |
| `5` | Integer suffix formatter (`ca, ta, bPlus=0`): `<ta> <ca>` | [C] dispatch; [I] body |
| `6` | Integer prefix formatter (`ca, ta, bPlus=1`): `+<ca> <ta>` | [C] dispatch; [I] body |
| `7` | Integer prefix formatter (`ca, ta, bPlus=0`): `<ca> <ta>` | [C] |
| `8` | Optional `<ta><tb>` + Attack Rating `+%d%%` from `Skills` | [C] live; [I] body |
| `9` | Optional `<ta><tb>` + skill elemental/physical damage range (`unit, out, skillId, cb`) | [C] live; [I] body |
| `10` | Optional `<ta><tb>` + standard skill elemental damage (`unit, out, skillRec, 0`) | [C] live; [I] body |
| `11` | Optional `<ta><tb>` + missile/skill duration (`out, skillRec`) | [C] live; [I] body |
| `12` | Optional `<tb>` + `SKILLDESC_FormatDuration(ca, ta, bPlus=0)` | [C] |
| `13` | Summon monster life `base + base×ca÷100 + cb` (`0x10C6`) | [I] |
| `14` | Optional `<ta><tb>` + poison damage over duration (`unit, out, skillRec`) | [I] |
| `15` | **(unused)** `<ta> + "vs " + <tb>` (`0x0F9D`, `0x0F9B`) | [I] |
| `16` | Duration in seconds (`ca` frames, `0x10B0`) | [I] |
| `17` | Optional `<tb>` + range formatter (`out, ca, cb, bPlus=0`): `<ta> <ca>-<cb> <tb>` (collapses to single value if `ca == cb`) | [I] |
| `18` | `<ta>`, optionally prefixed with `CLIENT_PrependColorCode(ca)` if `ca > 0` | [C] live |
| `19` | Optional `<tb>` + `SKILLDESC_FormatRadiusFull(ca, ta)` | [C] |
| `20` | **(unused)** Signed `%` range/value with `0x10B3` (`ta, 0x10B3, tb, bPlus=1`) | [I] |
| `21` | **(unused)** Unsigned `%` range/value with `0x10B3` (`ta, 0x10B3, tb, bPlus=0`) | [I] |
| `22` | Average fire damage per second (Blaze / Fire Wall / Inferno) | [C] live; [I] body |
| `23` | Missile duration (missile rec lookup) → `SKILLDESC_FormatDuration(frames, ta, 0)` | [C] live |
| `24` | Optional `<tb>` + elemental damage with custom label `<ta>` (`unit, out, skillRec, ta`) | [I] |
| `25` | `<ta><tb>`, optionally prefixed with `CLIENT_PrependColorCode(ca)` if `ca > 0` | [I] |
| `26` | Optional `<ta><tb>` + average elemental damage per second (`out, skillRec`) | [I] |
| `27` | Optional `<ta><tb>` + average damage per second variant (`unit, out`) | [C] live; [I] body |
| `28` | Missile range (`missile+0x38`) → `SKILLDESC_FormatRadiusFull(range, 0x10AE)` | [C] live |
| `29` | Missile range → integer prefix formatter (`range, 0x10B6, 0`) | [C] live |
| `30` | Missile duration → `SKILLDESC_FormatDuration(frames, ta, 0)` | [C] live |
| `31` | Difficulty-scaled duration → `SKILLDESC_FormatDuration(..., ta, 0)` | [I] |
| `32` | `<ta>` + percent formatter (`ca, tb, 0x10B3, bPlus=1`) | [I] |
| `33` | Emits `<ta><tb>` only when `slvl >= 2` (returns `1` without output if `slvl < 2`) | [I] |
| `34` | Summon monster damage (`unit, out, skillId, skillRec, slvl`) | [I] |
| `35` | `<ta> + "vs " + "%d-%d"(ca, cb)` | [I] |
| `36` | `ca/256` integer range or single value (`ta, tb, 0`) | [I] |
| `37` | `SKILLDESC_FormatRadiusHalf(ca, ta)` | [C] |
| `38` | Range formatter (`out, ca, cb, bPlus=0`): `<ta> <ca>-<cb> <tb>` | [I] |
| `39` | Vengeance / multi-element weapon damage (`unit, out, skillId, slvl`) | [I] |
| `40` | `UNICODE_Sprintf(ta, tb)` (returns `0` if `ta == 0x1506`), coloured if `ca > 0` | [C] live |
| `41` | Elemental damage scaled by `ca`/`cb` (`out, skillRec, ca, cb`) | [I] |
| `42` | `ca/256` to `cb/256` damage range (`tb, 1, 0`) | [I] |
| `43` | Signed 256th fixed-point `ca` (`out, ta, tb, cb`) | [I] |
| `44` | **(unused)** Unsigned 256th fixed-point `ca` (`out, ta, tb, cb`) | [I] |
| `45` | **(unused)** Summon monster Attack Rating / Defense line | [I] |
| `46` | **(unused)** Same as `40`, returning `0` if `cb == 0` | [I] |
| `47` | Range formatter (`out, bPlus=0`): `<ta> <ca>-<cb>` | [I] |
| `48` | Skill-specific weapon/kick damage (`out, skillId, skillRec`) | [I] |
| `49` | Skill min/max physical damage → signed range formatter (`out, bPlus=1`) | [I] |
| `50` | Elemental damage with custom header (`unit, out, ta`) | [I] |
| `51` | Skill name / synergy string lookup from `ca` | [I] |
| `52` | Range formatter (`out, ca, cb, bPlus=1`): `<ta> +<ca>-<cb> <tb>` | [I] |
| `53..56` | Skill-tree/synergy stat helpers `1..4` (`ta`, / / /) → synergy formatter | [I] |
| `57` | `SKILLDESC_FormatDuration(ca, ta, bPlus=1)`: signed duration | [C] dispatch |
| `58` | **(unused)** Signed range formatter (`out, bPlus=1`): `<ta> +<ca>-<cb> <tb>` | [I] |
| `59` | Optional `<tb>` + skill elem-type damage line (using `u8` `skillRec+0x1DC`) | [I] |
| `60` | **(unused)** Signed `ca/256` fixed-point (`ta, tb, cb ? cb : 10`) | [C] dispatch; [I] body |
| `61` | Unsigned `ca/256` fixed-point (`ta, tb, cb ? cb : 10`) | [C] dispatch; [I] body |
| `62` | Unsigned range formatter (`out, bPlus=0`): `<ta> <ca>-<cb> <tb>` | [I] |
| `63` | Synergy/bonus signed percentage (`tb, 1, 1`) | [C] live; [I] body |
| `64` | **(unused)** Signed bonus line with `ca` (`tb, ca, 1`) | [I] |
| `65` | **(unused)** Synergy/summon stat line | [I] |
| `66` | Synergy string from `ca` | [I] |
| `67` | Synergy/bonus unsigned percentage (`tb, 1, 0`) | [I] |
| `68` | Value-prefix formatter (`ta, tb, 0`): `<ca> <ta> <tb>` | [I] |
| `69` | **(unused)** Unsigned synergy/stat line (`tb, 0, 0`) | [I] |
| `70` | `<ta>` + integer suffix formatter (`ca, tb, bPlus=1`) | [I] |
| `71` | `UNICODE_Sprintf(tb, ca)` (returns `0` if `ta == 0x1506` or `tb == 0x1506`), then `<ta> + "vs " + formatted` | [I] |
| `72` | Returns `0` if `ca == 0 |  | cb <= 0`; formats `+<ca>/<cb> <ta>` (`STRTABLE(4000)` `"/"`) | [I] |
| `73` | Returns `0` if `ca == 0 |  | cb <= 0`; formats `<ca>/<cb> <ta>` (`STRTABLE(4000)` `"/"`) | [C] zero-guard; [I] formatting |
| `74` | **(unused)** `UNICODE_Sprintf(ta, ca)` (returns `0` if `ta == 0x1506`) | [I] |
| `75` | **(unused)** `UNICODE_Sprintf(ta, ca, cb)` (returns `0` if `ta == 0x1506`) | [I] |

### E. Character-screen `descdam` (`1..24`) and `descatt` (`1..5`) dispatch

```
E1. SKILLDESC_CharScreenDrawDamage:                                                       [I]
  1. Reads u16 descdam (SkillDesc+0x12), checks <= 0x8F (36-entry dispatch table
     holding 24 non-null handlers at indices 1..24, all 24 stock-used):
       1: Attack/WW/Maul                         13: Double Throw
       2: Kick                                   14: Hunger
       3: Throw                                  15: Dragon Talon/Flight
       4: Left Hand Throw                        16: Dragon Tail
       5: 57 std spells/arrows                   17: Charged/Ltng Strike
       6: Expl/Imm/Freez Arrow                   18: Phoenix/Royal Strike
       7: 15 skills (Jab/Strafe..)               19: Double Swing/Frenzy/DClaw
       8: Inferno/Arctic/Sentry                  20: FoF/CoT/BoI
       9: Blaze/FireWall/Firestorm               21: Lightning Bolt
      10: Smite                                  22: Psn/Plague Jav/Ltng Fury
      11: Vengeance                              23: Rabies
      12: Blessed Hammer                         24: Blade Fury

E2. SKILLDESC_CharScreenGetAR:                                                            [C] dispatch (SKILLDESC_CharScreenGetAR); [I] handler bodies
  1. Fetches left or right skill from unit+0xA8, resolves
     SkillDesc, checks u16 descatt < 0x48 and descattTable[descatt] != NULL,
     computes slvl ← SKILL_GetLevel(unit, skill, 1), and calls:
       1 → standard melee/bow AR (28 skills)     4 → Left Hand Throw AR
       2 → weapon/skill AR variant (16 skills)   5 → ClientAttackRating (Dragon Talon/
       3 → Throw AR                                  Tail/Flight)
     (8/8 emulated cases.)
```

## Outputs

- One bottom-up UTF-16 tooltip string with `ÿc<digit>` colour escapes, ready for `FONT_DrawText` (`[C]`).
- Character-screen damage text and integer Attack Rating for the active left/right skills (`[I]`; `[C]` `descatt` dispatch).

## Worked example

Live capture trace for seed `8031`, lv 80 Expansion Sorceress `UiTestSor` (`0` mismatches):

1. **`descfunc 15` (`UNICODE_Sprintf` `%%` extra `0` arg):** Magic Cap `stat 201` (`param = 2437`: `skillId = 2437 >> 6 = 38` Charged Bolt, `slvl = 2437 & 0x3F = 5`, `raw = 14`) calls `UNICODE_Sprintf(out, descstrpos, 14, 0, 5, "Charged Bolt")` → `"14% Chance to cast level 5 Charged Bolt when struck"`. Omitting the extra `0` fails control `item_ctc_no_pct_adv` (`[C]`).
2. **`descfunc 14` (`+N to <tab>`):** Magic Large Charm `stat 188` (`param = 2`: `classId = 0` Amazon, `tab = 2`, `raw = 1`) → `"+1 to Javelin and Spear Skills (Amazon Only)"` (`[C]`).
3. **`dgrp` suppression and `dgrpfunc 1` / `19`:** On `Harlequin Crest` (`stat 0 = 2`, `dgrp = 1` across stats `0..3`), `ITEMDESC_CheckDescGroup` scans downward and returns `(dgrp_ret=1, is_first=1)` only on `stat 0`, emitting `"+2 to all Attributes"` (`dgrpfunc = 1`) while suppressing stats `1..3`. On `Skin of the Vipermagi` (`stat 39 = 35`, `dgrp = 2`), only `stat 39` emits `"All Resistances +35"` (`dgrpfunc = 19`) (`[C]`).
4. **`descfunc 24` (charges):** `Arachnid Mesh` `stat 204` (`param = 17795`: `skillId = 278` Venom, `slvl = 3`; `raw = 2827 = (11 << 8) | 11`) → `"Level 3 Venom (11/11 Charges)"` (`[C]`).
5. **Signed `i16` `Skills.lvlmana` on `Teleport` (`skill 54`):** `mana = 24`, `lvlmana = -1`, `minmana = 1`, `manashift = 8`. At `slvl = 23`: `((23 - 1) × (-1) + 24) << 8 = 2 << 8` → `"Mana Cost: 2\n"`; at `slvl = 22`: `"Mana Cost: 3\n"`. Concatenated bottom-up in `SKILLDESC_BuildTreeTooltip`, the buffer ends `"Mana Cost: 2\nNext Level\n\nMana Cost: 3\n"` so `Current Level` (`3`) renders above `Next Level` (`2`). Treating `lvlmana` as unsigned fails control `sd_lvlmana_unsigned` (`[C]`).

## Reimplementation notes

- `[C]` **Bottom-up tooltip assembly matches `FONT_DrawText`'s upward newline advance.** Every item and skill tooltip builder appends lines from bottom to top so the name/header added last draws at the top (`ITEMDESC_BuildHoverTooltip`, `SKILLDESC_BuildTreeTooltip`, `FONT_DrawText`).
- `[C]` **`ItemStatCost` `descpriority` compares as signed `i16` ascending.** `ITEMSTATCOST_DescPriorityCmp` uses signed `i16` comparison (`a.prio < b.prio`) so iterating index `0..count-1` into the bottom-up buffer places the highest priority at the top (`ITEMSTATCOST_DescPriorityCmp`).
- `[C]` **`dgrp` merges only on the lowest stat ID because the group scan runs downward.** `ITEMDESC_CheckDescGroup` loops `i = statCount - 1` down to `0` overwriting `*pIsFirst = (i == statId)`; scanning upward emits on the highest stat ID instead (`ITEMDESC_CheckDescGroup`).
- `[C]` **`descfunc 15` passes an extra dummy `0` argument to `UNICODE_Sprintf` for `%%`.** Because `UNICODE_Sprintf` advances `va_list` even when formatting literal `%%`, `ITEMDESC_FormatStat` passes `(val, 0, slvl, skillName)` (`ITEMDESC_FormatStat`, `UNICODE_Sprintf`).
- `[I]` **`descfunc 12` omits the numeric value when `val == 1`.** The value buffer stays empty while `descval = 1/2` still emits the space separator (`ITEMDESC_FormatStat`).
- `[I]` **Unused `descfunc 25` and `26` negate the value in place without re-formatting the value buffer.** Both share the same arm (negating the value) and jump into arm `1`, causing `+5` to render `"5"` (missing `"-"`) and `-5` to render `"+-5"` (`ITEMDESC_FormatStat`).
- `[I]` **`descfunc 28` (`oskill`) clamps displayed `+N` to `3` for a viewer of the same class.** Whenever `Skills.charclass == viewer.class` and `val > 3`, `ITEMDESC_FormatStat` overwrites `val ← 3` before formatting (`ITEMDESC_FormatStat`).
- `[I]` **Hardcoded orange (`8`) override bypasses item quality colours.** Runes (`type 0x4A`), Respec Essences/Token (`ceh `, `bet `, `tes `, `fed `, `toa `), Uber Organs (`dhn `, `bey `, `mbr `), and Pandemonium Keys (`pk1 `..`pk3 `) force colour `8` in `ITEMDESC_BuildHoverTooltip` (`ITEMDESC_BuildHoverTooltip`).
- `[C]` **`Skills.bin` `lvlmana` (`+0x18C`) is signed `i16` in `SKILLDESC_FormatManaLine`.** Negative per-level deltas (`Teleport = -1`) decrease mana cost per level down to `minmana << 8`; an unsigned read wraps `-1` to `65 535` (`SKILLDESC_FormatManaLine`, `Skills.txt:lvlmana`).
- `[C]` **`SKILLDESC_FormatRadiusFull` and `SKILLDESC_FormatRadiusHalf` floor whole yards at `1` while keeping `q mod 10` tenths.** Both compute `q = (val × 20) ÷ 3` (full) or `(val × 10) ÷ 3` (half), clamp `whole = max(1, q ÷ 10)`, and keep `tenths = q mod 10` (`SKILLDESC_FormatRadiusFull`, `SKILLDESC_FormatRadiusHalf`).

## Evidence

- Table docs: ItemStatCost.md, SkillDesc.md.
