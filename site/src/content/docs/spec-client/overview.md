---
title: "Client presentation, text layout, rendering, UI and audio"
sidebar:
  order: 1
---

## Purpose

The Client band specifies how `Game.exe` turns loaded game data, assets and server-to-client messages
 into bitmap text layout, layered unit visuals, overlays, client-only
skill/missile effects, isometric world draw lists, UI panel states, tooltips, automap tiles, local movement
prediction and audio/speech playback.

Every subsystem is specified up to the **engine boundary** — positioned blit descriptors, palette-shift indices, raw
input events and sound-buffer dispatch.
OS graphics and audio driver wrappers (Win32 windowing, GDI, DirectDraw, Direct3D, Glide, DirectSound),
`.wav` PCM/ADPCM codec internals, Bink/Smacker video streams (`d2video.mpq`, `d2xvideo.mpq`), wall-clock
vsync/sleep pacing, and online realm, account authentication and anti-cheat internals stay out of scope. This page is the band map;
each subsystem lives in its own spec file below.

## Files

| File | Status | Covers |
|---|---|---|
| [fonts.md](../fonts/) | reviewed | 14-font registry (`0..13`), language-to-charset dispatch, `Woo!` `.tbl` + `.dc6` loading, Latin vs binary-search glyph lookup and fallback, all four `ÿc` / `ÿm` escape parsers and `.pl2` text-shift mapping, pixel-width and height measurement, allowed-character bitmap, Latin and CJK word breaking, multi-line wrapping, truncation, tooltip auto-downsize (`Font16 → Font8 → Font6`), and `default.map` (`KAMAP`) |
| [compositing.md](../compositing/) | reviewed | dual 512-bucket COF caches (`g_CharCofCache` loose-only vs `g_ClientCofCache` `cmncof_a1..a4/a6.d2` + loose fallback), `DirRemap` and `DirSnap`, direction-major `CofOrderPtr` 16-layer walk (`S7`/`S8`), `compcode`/equipment tokens, COF `b1..b4` and `box0..box3`, `.pl2` sub-tables (`peFlags = 0x05`) and draw modes `0..7`, `RleBlit`, item colour shifts (`types 3/4 NULL`, `type 8` wrap), and monster `palshift.dat`/`randtransforms.dat`/`greenblood.dat` (`ClientMonCreate` `>= 30 → 2` clamp) |
| [overlays.md](../overlays/) | reviewed | `0xA8`-byte `OverlayNode` on `UnitGfxData.overlayList`, all 10 lifecycle modes (`0..9`), `OverlayCelFrames` vs unused `Overlay.Frames`, `PreDraw` before/after split, `Height1..4` (`OverlayHeight == 0 → +75`), `LightNode` (`1..18 × 8`), mode-8 50-tick state rotation, client-only RNG separation, S2C `0xA7`–`0xAA` / `States.*` / `Missiles.ProgOverlay` / `itemgleam` triggers, and the `Overlay.LocalBlood` dead-result bug |
| [effects.md](../effects/) | reviewed | all 5 client dispatch tables (`g_CltSkillStFuncs` 70, `g_CltSkillDoFuncs` 130, `g_CltStateEventFuncs` 2, `g_CltMissileDoFuncs` 91, `g_CltMissileHitFuncs` 81), client-local unit ID sequence and bit-21 hash-table partition (`g_ClientLocalUnitHash` vs `g_ClientServerUnitHash`), complete RNG isolation from D2Game server seeds, and 100% stock-referenced `cltstfunc` (51), `cltdofunc`/`cltprgfunc`/`ItemCltEffect`/`States.cltactivefunc`/`clteventfunc` (93), `pCltDoFunc` (65) and `pCltHitFunc` (46) functions |
| [renderer.md](../renderer/) | reviewed | backend dispatch (`-3dfx` Glide, `-w` GDI, fullscreen D3D) and `g_pGfxVtable` blit boundary, orthographic and 30°-pitch 3D perspective projection, viewport/panel modes `0..3` (`pm == 3` skip), camera centering and screen shake, `N × N` `DrawGrid` binning (`ty − 1` on tiles), 8-pass `WorldDraw`, single-pass `RoomUnitsSortByIsoY` bug, DT1 `flags16` (`0x0400 → 5` snow), preset Pop roof fade and `WallCutawayTest` (`0x400`, 2D snap vs 3D 500 ms lerp), ambient hierarchy (`Levels` vs `ActClockTables`), `48×48` subtile light grid, and weather (incl. Level `121` blizzard) |
| [audio.md](../audio/) | reviewed | audio MPQ precedence (`d2Xtalk` > `d2speech`, `patch_d2` > `d2exp`/`d2sfx`), text-only `Sounds.txt` (`4 699 × 0x8E` B) & `SoundEnviron.txt` (`50 × 0x58` B) load (`sounds.bin` unread), hardcoded `SoundBuildPath` index bands, client-seed `SoundGroupPick` & 7 overlapping runs, `Priority + 80` u8 wrap (`255 → 79`), 16-channel mixer & eviction, `Falloff` + 2D `6 dB`/doubling rolloff + `±400` px pan + centibel boundary, `MonSounds` combat/footsteps, `SoundEnviron` ambient/event RNG & `75`-tick `MusicTick` hysteresis (`Block 1..3` resume, `introedit.wav`), C2S `0x3F`/S2C `0x2C`, and `g_NpcSpeechTable` / `g_SpeechTblPairs` (dead `a1npc..a5npc.txt`) |
| [tooltips.md](../tooltips/) | reviewed | bottom-up item & `SkillDesc` tooltip assembly matching `FONT_DrawText`'s upward newline step, quality colours & hardcoded orange override (Runes/Essences/Organs/Keys), signed `i16` `descpriority` ascending sort, downward `dgrp` scan, all `28` `descfunc` arms (`10/21/25/26` unused, buggy `25/26` `neg edi`, `12` empty on `1`, `15` extra `0` for `%%`, `28` same-class `+3` cap), signed `i16` `Skills.lvlmana`, duration/radius helpers, all `75` `descline` arms (`62` stock + `13` unused), and character-screen `descdam` (`1..24`) / `descatt` (`1..5`) |
| [automap.md](../automap/) | reviewed | `AutoMap.txt` (`3 286` rows) linear scan per `levelType` with `0xFF` wildcards and dedicated static client RNG (stepped even when `nCels == 1`), `MacroTileToIsoPx / 10` (`orient >= 16` `y += 24`), static unit `(+1, -3)` offset, `20`-byte AVL tree with `49`-pair cel-group dedup, `.map` 4-slot ring & `.ma0`–`.ma3` `u32[100]` + `32` B chained headers (`list0..3`, `list2` gated on `act_misc_seed`), octagonal `> 79` reveal, dynamic markers, zoom/scroll/fade and HUD overlay |
| [ui.md](../ui/) | reviewed | all `38` panels (`0x00..0x25`, `5` dormant slots) & `38 × 38` mutual-exclusion matrix, `UiSetState` viewport shift & `UiCloseAll` (`UiOnPanelClose(0x21)` closing `0x15`), `g_InvResSet` (`640×480` vs `800×600`), HUD Life/Mana orbs, Stamina bar (`UNIT_HasStateFlag(0x18)` `stambarblue`), XP bar (`>> 7` at `0x0226B902`), belt hit-test & hotkeys `1..4` (`BeltClick`), inventory/click-to-C2S routing (`50/200` ms throttle), and `KeymapInit` rejecting MPQ v36 `default.key` for compiled-in v37 (`57` actions, mouse codes `0x0100..0x0104`, Classic Hotkey `9` quirk) |
| [prediction.md](../prediction/) | reviewed | `40` ms (`25` Hz) client tick loop & MP `ClientSkipCapFromFps`, single-player direct server-`Path` mirror (`ClientMirrorServerUnit`), shared `PathStep` (`g_CltStepFactor = 0`), no local stamina drain, local linear missile frame-1 double-step, `S2C 0x18`/`0x95`/`0x96` bit unpacking & asymmetric `DecodeVel8` (`0x80 → +128`), `ClientPosReconcile` (no smooth interpolation, ping-scaled Chebyshev thresholds, strict `distSq < 100` lookahead, local `C2S 0x5F`), and `S2C 0x15` unconditional hard teleport + `500` ms black fade-in |

## Data flow

```mermaid
flowchart LR
  str["data/strings +<br/>Woo! .tbl / .dc6"] --> fnt["client/fonts<br/>lookup, escapes, measure, wrap"]
  fnt --> tt["client/tooltips<br/>descfunc 1..28, SkillDesc 1..75"]
  fnt --> am["client/automap<br/>AutoMap.txt, AVL, .ma0-.ma3"]
  tt --> ui["client/ui<br/>38 panels, HUD, keymap, C2S"]
  am --> ui
  net["net/messages<br/>S2C 0x15/18/4C/4D/95/96/A7..AA"] --> pred["client/prediction<br/>25 Hz step, DecodeVel8, reconcile"]
  net --> eff["client/effects<br/>5 Clt* tables + bit-21 local hash"]
  net --> ovl["client/overlays<br/>OverlayNode modes 0..9 + LightNode"]
  eff --> ovl
  cof["COF / COF bundle<br/>pal.pl2 + colour .dat"] --> comp["client/compositing<br/>COF caches, DirRemap, 16-layer walk"]
  ovl --> comp
  dt1["drlg/room-tiles +<br/>sim/frame ActClock"] --> ren["client/renderer<br/>projection, 8-pass DrawGrid, fade, 48x48 light"]
  dt1 --> am
  pred --> ren
  comp --> ren
  ren --> drv["Engine draw boundary<br/>g_pGfxVtable"]
  ui --> drv
  fnt --> drv
  net --> aud["client/audio<br/>Sounds.txt, 16-ch mixer, 2D spatial, music &amp; speech"]
  aud --> snd["Audio buffer boundary<br/>SetVolume / SetPan / Play"]
```

- [I] **Font registry, lazy loading and `Woo!` field surface.** `FONT_Init` selects the charset
  directory (`Latin\`, `JPN\`, `KOR\`, `CHI\`, `LATIN2\`, `CYR\`, or `LATIN\` with Korean chat override),
  line-height ratios and glyph-lookup routine from `LNG_GetLanguageIndex`, and preloads font ID `1`
  (`Font16`); `FONT_SetFont` lazy-loads any of the 14 stock fonts (`g_FontNames`)
  and LRU-evicts idle `.dc6` atlases. Across the whole binary, `Game.exe` reads only five `Woo!` fields (header
  `count` and `height`; glyph `code`, `width` and `frame`) and never references the eight companion ASCII files
  (`default.tbl`, `fonter.tbl`, `readme.txt`, five `<font>.txt` lists).
- [C] **Dual glyph lookup and `tbl.width` precedence.** `FONT_LookupGlyphLatin` indexes `0..0xFF`
  directly and falls back to glyph `0` for `code > 0xFF`; `FONT_LookupGlyphBSearch` binary-searches
  `count` records (up to `1 001` iterations) and falls back to glyph `31` (`+0x1B2`). Every measurement and draw
  routine advances by `Woo!` glyph `+0x03` (`tbl.width`), even where `tbl.width > dc6.width` (6 shipped glyphs) or
  `tbl.width == 0` (5 glyphs in `fontexocet8`). ([fonts.md § B](../fonts/#b-glyph-lookup-and-missing-glyph-fallback))
- [C] **Four distinct `ÿ` (`0x00FF`) escape parsers.** `FONT_DrawText` parses case-sensitive
  `ÿc<codeByte>` with a signed `< 13` test that passes negative colour indices (`< '0'`) straight to
  `GFX_DrawFont`; `FONT_GetTextWidth` and `FONT_GetLineWidth` skip 3
  units on any `0x00FF` and add glyph `'m'` width on case-insensitive `ÿm`/`ÿM`; `FONT_GetTextWidthN`
  strips only `ÿc0..ÿc6` when `i + 3 < nChars`; `FONT_GetRawWidthN` and
  `FONT_GetRawWidth` strip nothing. ([fonts.md §§ C, D](../fonts/#c-ÿc--ÿm-escape-parsing-and-pl2-colour-mapping))
- [I] **2D `.pl2` text-shift indexing and tooltip auto-downsize.** In `DDRAW_DrawFont` and
  `GDI_DrawFont`, `color == 0` draws unshifted white, `1..12` indexes `text_shifts[color]` at
  `D2GfxPaletteTables + 0xD0 + color * 4`, and negative `color` reads backward out of bounds into
  `selected_shift`/`inv_color_vars`/`light_levels`. `FONT_DrawFramedPopup` steps
  `Font16 → Font8 → Font6` while `FONT_GetTextHeight > screen_h - 10`.
- [C] **Word breaking, wrapping, truncation and allowed-character bitmap.** `UNICODE_IsWordBreak`
  uses ASCII `_isspace` for Latin/KOR/POL/RUS and CJK kinsoku + alphanumeric rules for JPN/SIN/CHI (`lang ∈ {6, 8, 9}`);
  `FONT_WrapText` wraps backward with `FONT_GetTextWidthN` and trims one leading space;
  `TEXTBOX_TruncateToWidth` and `FONT_TruncateWithEllipsis` break at the first prefix
  with raw width `>= maxWidth`; `FONT_IsValidChar` accepts 192 byte values and rejects 64 (`0xFF`
  explicitly). ([fonts.md §§ F, G](../fonts/#f-word-breaking-multi-line-wrapping-and-truncation))
- [C] **`default.map` (`KAMAP`) lookup.** `UNICODE_MapToUnicode` passes `< 0x20` through and
  binary-searches `pairs[indices[mid]].src` (`14/14` over shipped `latin/default.map`). ([fonts.md § H](../fonts/#h-defaultmap-kamap-loading-and-dead-converters))
- [I] **`default.map` dead converters.** In `Game.exe`, `D2WinFont.cpp` never reads `default.map`; only
  `UNICODE_CharCount` / `UNICODE_IsWideByte` call into it at runtime, while all four
  ANSI↔UTF-16 converters reading `pairs`/`indices` have zero callers.
- [C] **Dual COF caches, direction-major layer compositing and palette transforms.** `UnitCofLoad` routes players to unbundled `g_CharCofCache` (loose `.cof` only) and monsters/objects to `g_ClientCofCache` (`cmncof_a1..a4/a6.d2` + loose fallback); `DirRemap` rounds `((facing + 32 ÷ D) × D ÷ 64) mod D`; `CofOrderPtr` walks direction-major back-to-front; `PALETTE_LoadAct` writes `peFlags = 0x05` onto `base_palette`; `ITEMGFX_GetShiftMap` rejects `gold`/`brown` (`3`/`4`) and `ITEMGFX_PackShiftCode` wraps type `8` mod 256; and `ClientMonCreate` clamps monster palshifts `>= 30` to `2`. ([compositing.md §§ A–F](../compositing/#a-cof-resolution-dual-512-bucket-caches-and-loose-cof-fallback))
- [I] **Software `.pl2` blend modes `0..7` and `RleBlit` quirks.** DirectDraw and GDI map modes `0..7` identically to `Pl2TableSet`, while `RleBlit` remaps literal pixel `0` and drops `shift` whenever both `light` and `blend` are non-null.
- [C] **Unit-attached `OverlayNode` lifecycle, cel frame counts and 50-tick state rotation.** `OverlayCreate` attaches `0xA8`-byte nodes to `UnitGfxData.overlayList`, takes `maxFrameFp` from `OverlayCelFrames` (`celFrames << 8`, ignoring `Overlay.Frames`), splits rendering around unit layers by `PreDraw`, enforces mode-6 `LoopWaitTime`, and rotates concurrent mode-8 states strictly upward in `stateId` every `50` ticks via `OverlayRotateState`. ([overlays.md §§ A–C](../overlays/#a-overlay-creation-gating-positioning-and-dynamic-light))
- [I] **`Overlay.LocalBlood` dead-result bug and S2C `0xA7`–`0xAA` triggers.** `UnitOverlayDraw` discards `GetGreenBloodMap`'s return in `EAX` and pushes `NULL`; S2C `0xA7`–`0xAA`, `States.cltactivefunc`/`cltendfunc`, `Missiles.ProgOverlay`, skills, objects and `itemgleam` drive all overlay creation.
- [C] **Five `Clt*` dispatch tables and bit-21 local unit hash isolation.** `ClientUnitCreateLocal` allocates monotonic client GUIDs (`g_ClientLocalUnitIdSeq`, wrapping `0xFFFFFFFF → 0`) with `flags` bits 21–22 set, and `ClientUnitHashInsert` partitions bit-21 `1` into `g_ClientLocalUnitHash` and `0` into `g_ClientServerUnitHash` so cosmetic client missiles never collide with server unit IDs; `CltSkillDo` (`ItemCltEffect > 1`), `CltMissileDo` (no `NULL` check), `CltMissileHit` (`NULL` slot `11` skipped), `CltMissHit19Blizzard` (inclusive), `CltMissHit14FreezingArrow` (2-step LCG) and `CltMissHit01Explode` (`0x109`) are corroborated. ([effects.md §§ A–D](../effects/#b-client-local-unit-id-allocation-bit-21-hash-partition-and-missile-creation))
- [C] **Complete `Clt*` stock coverage and RNG isolation.** All `51` `cltstfunc`, `87` skill + `6` state `g_CltSkillDoFuncs`, `1` `States.clteventfunc`, `65` `pCltDoFunc` and `46` `pCltHitFunc` stock IDs are indexed; every live dispatched unit has `pGame = 0` and the binary-wide call graph reaches `0` functions in D2Game.
- [C] **Isometric world projection, 8-pass `WorldDraw`, fade snaps and `48×48` subtile light grid.** All 7 orthographic transforms, `ScreenToWorldPick`, `D3dPerspInit`/`D3dPerspProject`, `800×600` panel modes `0..3` (`pm == 3` skips `WorldDraw`), `g_CamY = isoY − H/2 + 16`, `DrawGrid` `(tx, ty − 1)` tile binning, 8-pass `WorldDraw` order, the single-pass bubble-sort bug in `RoomUnitsSortByIsoY`, DT1 `0x0400 → 5` snow footstep material, preset Pop roof/wall 2D snaps (`0x400`), `WallCutawayTest` (`g_WallCutawayRegionMode = 1`, strict `<`), `Levels` vs `ActClockTables` ambient, `item_lightradius`, and `LightOctDist`/`LightApplyCircle`/`LightGridAccum`/`LightGridSample` are corroborated. ([renderer.md §§ A–E](../renderer/#a-backend-selection-and-abstract-blit-submission-boundary))
- [I] **Fullscreen 3D backends, `500 ms` fade ramps, LOS lighting and weather particles.** Fullscreen Direct3D (`6`) / Glide (`4`) selection (DirectDraw `3` unreachable from `GameMain`, OpenGL `5` `NULL`), `640×480` mode `0`, trapezoidal screen shake, `3 000`-node pool cap, `DrawGridAdd*` tail-skip insertion, `Levels.DrawEdges`/`FloorFilter`/`LOSDraw`, animated lava (`+= 0x50` mod `numFrames << 8`), 3D `500 ms` alpha lerp, quest ambient overrides, dynamic/static LOS shadowcasting, 2D roof uniform-ambient fill, and weather particles (ignoring `Levels.IsInside` so Level `121` runs permanent 256-flake blizzard snow, `WeatherUpdate`) are read from the code.
- [C] **Text-only audio tables, 16-channel 2D spatial mixer, `MonSounds`, `SoundEnviron` music and NPC speech.** `SoundTablesLoad` parses `Sounds.txt` (`4 699 × 0x8E` B) and `SoundEnviron.txt` (`50 × 0x58` B) into BSS heap pointers (`sounds.bin` unread); `SoundBuildPath` selects `.wav` directories by hardcoded index bands (`len ≥ 80` fatal assert); `SoundGroupPick` steps `[g_ClientPlayer + 0x20]` with `gs ≤ 3` history shrink and bleeds across all `7` overlapping runs; `SoundPlay` wraps local-player `Priority + 80` mod `256` (`255 → 79`); `SoundChannelAlloc` ignores distance/time at eviction; `SoundChannelUpdateSpatial`, `Sound3DTo2DPanVol` (strict `d < 2.0`, `6 dB`/doubling, `dx = ±400` px pan) and `SoundLinearToDb` compute DirectSound centibels; `SoundEnvTick`, `MusicTick` (`75`-tick hysteresis, `Block 1..3`), `MonSounds` cues/footsteps, C2S `0x3F`→S2C `0x2C`→`PlrVoiceEvent`, `SoundVariantPick` and `SpeechSoundFromTblKey` are corroborated. ([audio.md §§ A–F](../audio/#a-audio-mpq-precedence-text-only-table-load-and-wav-path-resolution))
- [I] **Unexercised audio branches, gameplay hooks and `.bik` boundary.** `d2Xtalk` (`3000`) > `d2speech` (`1000`) overlap on `ama_act4_free_izual.wav` (`MPQ_OpenGameArchives`), `SoundCacheTick`/`Evict`, `Compound`/`Defer Inst`/`Stop Inst`/`Duration`/`Tracking`, 3D/EAX modes, `MonSkillSoundById` `UMonSound` bypass (`MonSkillSoundById`), `ItemGetUseSound` `dropsound > 0` guard (`ItemGetUseSound`), `250`-tick day↔night crossfades, rain `64`, quest stingers, `g_MenuMusicTableExp` (`introedit.wav`), dead `a1npc..a5npc.txt`, and `PlayCinematic` `.bik` dispatch are read from the code.
- [C] **Bottom-up item & `SkillDesc` tooltips.** `ITEMDESC_BuildHoverTooltip` and `SKILLDESC_BuildTreeTooltip` append bottom-up; `ITEMSTATCOST_DescPriorityCmp` sorts signed `i16` ascending; `ITEMDESC_CheckDescGroup` scans downward; `10` `descfunc` arms (incl. `15` dummy `0` for `UNICODE_Sprintf` `%%`), `STAT_ByTimeValue` unpack, signed `i16` `Skills.lvlmana` (`Teleport = -1`), duration/radius helpers, `20` live `descline` IDs and `descatt` `1..5` dispatch are corroborated. ([tooltips.md §§ A–E](../tooltips/#a-bottom-up-item-tooltip-assembly-and-quality-colours))
- [I] **Unexercised tooltip formatters and builders.** The `18` `descfunc` arms outside `{1, 2, 3, 4, 6, 13, 14, 15, 19, 24}` (incl. unused `10/21/25/26`, buggy `25/26` `neg edi`, `12` empty on `1`, `28` same-class `+3` cap in `ITEMDESC_FormatStat`), hardcoded orange overrides, gamble/speedbar builders (`ITEMDESC_BuildGambleTooltip`, `SKILLDESC_BuildSpeedbarTooltip`), `56` unexercised `descline` bodies (`SKILLDESC_FormatDescLine`), and `descdam` `1..24` / `descatt` `1..5` bodies are read from the code.
- [C] **`AutoMap.txt` matching, AVL trees, `.map`/`.ma0`–`.ma3` and octagonal reveal.** `AutomapCellFind` scans per `levelType` with `0xFF` wildcards and steps the dedicated static automap RNG even when `nCels == 1`; `AutomapTileAdd` divides `MacroTileToIsoPx` by `10` (`orient >= 16` `y += 24`); `AUTOMAP_InsertCell` balances AVL trees with `49`-pair cel-group dedup; `2 291/2 291` `.ma0` persisted cells and `AUTOMAP_TickReveal` octagonal `> 79` distance are corroborated. ([automap.md §§ A–D](../automap/#a-automaptxt-loading-and-tile-to-cel-matching))
- [I] **Unexercised automap persistence and draw branches.** `AUTOMAP_AddUnitMarker` `list2` `(+1, -3)` offset, `.map` 4-slot eviction, chained `next_block_offset != 0` appends, `act_misc_seed` mismatch `list2` skip, town panorama `list3` extras, and live dynamic marker/fade/HUD rendering are read from the code.
- [C] **`38`-panel UI matrix, HUD gauges and v37 keymap.** `UiCanOpenPanel`, `UiSetState`, `ViewportSetPanelMode`, `UiGetWorldViewRect`, `UiCloseAll` (`UiOnPanelClose(0x21)` closing `0x15`), HUD Life/Mana/Stamina (`stambarblue` flag `0x18`)/XP (`>> 7` at `0x0226B902`), `BeltHitTest`, `BeltClick`, and `KeymapInit` (rejecting MPQ v36 `default.key` for compiled-in v37) are corroborated. ([ui.md §§ A–D](../ui/#a-all-38-ui-panels-0x000x25-mutual-exclusion-matrix-and-viewport-shift))
- [I] **Unexercised UI and keymap branches.** `HudSmoothStat` smoothing, `640×480` set `0`, `100` ms ESC/Chat cooldown, cursor warp, `ClientSendPacket` `50`/`200` ms throttle, wheel right-hand-only cycling, and Classic Skill Hotkey `9` are read from the code.
- [C] **Client prediction, `DecodeVel8` and non-interpolated reconciliation.** `40` ms (`25` Hz) cadence, `ClientSkipCapFromFps`, single-player `ClientMirrorServerUnit`, `CltMissDo01Linear` frame-1 double-step, `S2C 0x18`/`0x95`/`0x96` unpacking (`DecodeVel8` `0x80 → +128`), `ClientPosReconcile` (no smooth interpolation, ping-scaled Chebyshev thresholds, strict `distSq < 100` lookahead, local `C2S 0x5F`), and `CltPkt15Reassign` hard teleport + `500` ms fade-in are corroborated. ([prediction.md §§ A–C](../prediction/#a-25-hz-tick-loop-single-player-server-mirror-local-stepping-and-missiles))
- [I] **Unexercised client prediction branches.** `ClientCheckStaminaRun` (no local stamina drain), `ClientPlayerUnstuck`, live multiplayer `C2S 0x5F` / remote-snap / off-screen fallthrough, and `ClientAdvanceTimer` are read from the code.

## Glossary

Font metric tables, `KAMAP` font maps, string tables, COF descriptors, COF bundles, overlays and palette shift tables
are defined in [glossary.md](../../reference/glossary/) and the format docs.
