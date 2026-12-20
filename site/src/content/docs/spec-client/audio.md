---
title: "Client audio, spatial mixer, `MonSounds`, `SoundEnviron` music and NPC speech"
sidebar:
  order: 11
---

## Purpose

Given loaded audio archives (`d2sfx`, `d2speech`, `d2music`, `d2xmusic`, `d2xtalk`, `d2exp`, `patch_d2`), text tables
(`Sounds.txt`, `SoundEnviron.txt`), compiled `monsounds.bin`, client unit animations, gameplay hooks and S2C `0x2C` /
C2S `0x3F` packets, the client audio subsystem resolves `.wav` archive paths, picks group and NPC greeting variants on
the client player RNG seed (`[g_ClientPlayer + 0x20]`, isolated from all D2Game server seeds), manages a `200`-slot
sound request list and `16`-channel priority mixer (`4` stereo + `12` mono/2D/3D/EAX), computes linear `Falloff`
attenuation, 2D `6 dB`/doubling rolloff, stereo pan and DirectSound centibels, drives `MonSounds` combat/footstep cues
and the `SoundEnviron` ambient/music/stinger state machine, and pairs NPC dialogue `.tbl` keys with speech `.wav`
streams.

Scope stops at abstract sound-buffer submission (`SoundBufLoadPcm`, `SoundBufPlay`, `SoundBufPlayStream`, `SoundBufSetVolume`, `SoundBufSetPan`) and the Bink cinematic filename dispatch boundary (`PlayCinematic`): OS audio driver backends (DirectSound COM mixing, waveOut, hardware 3D/EAX APIs), RIFF WAVE PCM/ADPCM codec internals, and Bink/Smacker video decoders (`d2video.mpq`, `d2xvideo.mpq`) stay out of scope.

## Entry points

| When | Function | Tag |
|---|---|---|
| Startup DirectSound init (skipped under `-ns`) & table/mixer init | `SoundStart`, `ClientSoundInit`, `SoundTablesLoad`, `SoundMixerInit` | [C] `SoundTablesLoad`, `SoundMixerInit`; [I] `SoundStart`, `ClientSoundInit` |
| Per-frame audio driver (env → music → cache → active list) | `ClientSoundTick`, `SoundEnvTick`, `MusicTick`, `SoundCacheTick`, `SoundListTick` | [C] `SoundEnvTick`, `MusicTick`; [I] `ClientSoundTick`, `SoundCacheTick`, `SoundListTick` |
| Queue sound request, position clamp, group pick, path build & channel start | `SoundPlay`, `SoundSetPos`, `SoundGroupPick`, `SoundBuildPath`, `SoundChannelStart` | [C] |
| Channel allocation/eviction, spatial volume/pan & centibel submission | `SoundComparePriority`, `SoundChannelAlloc`, `SoundChannelUpdateSpatial`, `Sound3DTo2DPanVol`, `SoundBufSetVolume`, `SoundBufSetPan`, `SoundLinearToDb` | [C] |
| Monster mode/combat/neutral/footstep cues (`MonSounds`) | `UnitModeSoundDispatch`, `UnitAttackSound`, `UnitHitDeathSound`, `UnitNeutralAndObjTick`, `UnitFootstepTick`, `UnitFootstepSoundSlot` | [C] `UnitAttackSound`, `UnitHitDeathSound`, `UnitFootstepSoundSlot`; [I] mode dispatch, neutral, footstep cadence |
| Skill, missile, item, state & UI sound hooks | `CltSkillStart`, `CltSkillDo`, `ClientMissileCreate`, `CltMissileHit`, `ItemDropGroundSound`, `ItemGetUseSound`, `StateAddClient`, `StateRemoveClient` | [I] |
| Numpad C2S `0x3F` & S2C `0x2C` unit voice/event dispatch | `HotkeyVoice0`, `Pkt3FSoundPhrase`, `CltPkt2CPlaySound`, `CltUnitPlaySoundEvent`, `PlrVoiceEvent` | [C] `Pkt3FSoundPhrase`, `CltPkt2CPlaySound`, `PlrVoiceEvent` (`0x19..0x20`); [I] hotkey thunks, other `0x2C` cases |
| Town NPC greetings/goodbyes, scrolling `.tbl` dialogue & `.bik` boundary | `NpcSpeechEntryGet`, `SoundVariantPick`, `SpeechSoundFromTblKey`, `NpcSpeechOpen`, `QuestSpeechOpen`, `MenuMusicUpdate`, `PlayCinematic` | [C] `NpcSpeechEntryGet`, `SoundVariantPick`, `SpeechSoundFromTblKey`; [I] dialogue boxes, menu playlist, `.bik` |

## Inputs

### Tables and formats

| Anchor | Used for |
|---|---|
| `Sounds.txt` (`FileName`, `Volume`, `Group Size`, `Loop`, `Fade In`, `Fade Out`, `Defer Inst`, `Stop Inst`, `Duration`, `Compound`, `Reverb`, `Falloff`, `Cache`, `Async Only`, `Priority`, `Stream`, `Stereo`, `Tracking`, `Solo`, `Music Vol`, `Block 1`, `Block 2`, `Block 3`) | All `23` runtime-parsed columns of `4 699` rows (`Sounds.txt` text-only; `Sound` and `Index` are not parsed; `sounds.bin` is never read; 1.14d has no `Channel` or `Vary` column) |
| `SoundEnviron.txt` (`Song`, `Day Ambience`, `Night Ambience`, `Day Event`, `Night Event`, `Event Delay`, `Indoors`, `Material 1`, `Material 2`) | `50` rows parsed as text (`Handle` and `Index` unread) plus `13` EAX `s32` parameters (`+0x24..+0x54`) |
| `MonSounds.txt:Id`, `MonSounds.txt:Attack1`, `MonSounds.txt:Weapon1`, `MonSounds.txt:HitSound`, `MonSounds.txt:DeathSound`, `MonSounds.txt:Skill1`, `MonSounds.txt:Footstep`, `MonSounds.txt:FootstepLayer`, `MonSounds.txt:Neutral`, `MonSounds.txt:Init`, `MonSounds.txt:Taunt`, `MonSounds.txt:Flee`, `MonSounds.txt:CvtMo1` | Compiled `monsounds.bin` (`141 × 148 B`); 1.14d has no `Fidget`, `InitDelay`, `HitPrb`, `DeaPrb`, or `Fs1..4` columns |
| `Levels.txt:SoundEnv` | Level-to-`SoundEnviron` row index (`+0x21C`, `0..49`) |
| `MonStats.txt:MonSound`, `MonStats.txt:UMonSound`, `SuperUniques.txt:MonSound` | Monster `MonSounds` row selection (`+0x14`, `+0x16`, `+0x18`) |
| `Skills.txt:stsound`, `Skills.txt:stsoundclass`, `Skills.txt:dosound`, `Skills.txt:tgtsound`, `Skills.txt:ItemCastSound`, `Missiles.txt:TravelSound`, `Missiles.txt:HitSound`, `States.txt:onsound`, `States.txt:offsound` | Skill, missile and state audio IDs |
| `Weapons.txt:dropsound`, `Weapons.txt:usesound`, `Armor.txt:dropsound`, `Armor.txt:usesound`, `Misc.txt:dropsound`, `Misc.txt:usesound` | Item drop and consumption sound IDs (plus Unique/Set overrides) |
| mpq.md, tbl.md | Audio MPQ archive paths (`4 989` unique `.wav` across `6` trees) and `.tbl` string index lookup for scrolling NPC dialogue |

### Runtime state

| State | Type | Source |
|---|---|---|
| `g_SoundsTable`, `g_SoundsCount` | `SoundHdr*`, `i32` | Heap-allocated `4 699 × 0x8E`-byte `SoundHdr` array (`0` bytes on disk in `.data` BSS) |
| `g_SoundEnvTable`, `g_SoundEnvCount` | `SoundEnviron*`, `i32` | Heap-allocated `50 × 0x58`-byte `SoundEnviron` array |
| `g_MusicResumeOffsets` | `u32*` | Heap array of `(g_MaxSongId − g_MinSongId + 1)` sample-frame resume offsets (`4 657..4 684`) |
| `g_SoundList`, `g_SoundListActive`, `g_SoundTick` | `SoundNode*`, `i32`, `u32` | Active/pending linked list over `200`-slot static pool (`0x59` B each) and monotonic tick counter |
| `g_SoundChannels`, `g_SoundMixer` | `SoundChannel[16]`, `i32` | `16 × 0x20`-byte mixer channel slots (`0..3` stereo, `4..15` mono/2D/3D/EAX) |
| `g_SoundDevice`, `g_SoundMode` | `void*`, `i32` | DirectSound handle (`0` under `-ns`) and mode (`0` 2D, `1` 3D, `2` EAX) |
| `g_SoundMasterVol`, `g_SoundSfxVol`, `g_SoundMusicVol`, `g_Sound3DBias` | `i32` | Master (`0..255`), SFX (`0..100`), Music (`0..100`), and 3D/2D bias (`0..100`, neutral `50`) sliders |
| `g_SoundMenuDuck`, `g_SoundSoloDuck` | `i32` | Menu/ESC ducker (`0..100`, `±5`/tick) and `Solo` speech ducker (`70..100`, `±2`/tick) |
| `g_ClientPlayer` (`+0x20` `Seed64`) | `Unit*`, `Seed64` | Client-local player seed used by all audio RNG draws (`ClientPlayerRange*`) |
| `g_CurAmbId`, `g_CurEventId`, `g_LastEnvLevelId`, `g_CurrentSongId`, `g_MusicLevelEnterTick` | `i32`, `u32` | `SoundEnviron` ambient/event/pinning state and `MusicTick` hysteresis state |
| `g_LastNeutralFrame`, `g_LastMonVoiceFrame`, `g_NextNeutralDelay` | `u32` | Global monster vocal cooldown and `Neutral` cadence state |
| `g_SoundCacheLimit`, `g_SoundCacheBytes`, `g_SpeechEnabled` | `u32` | Sample cache byte budget/usage and dialogue `.wav` enable flag |

### Constants

| Name | Value | Anchor | Tag |
|---|---|---|---|
| `Falloff` `0..4` distance curves `(minDist, maxDist)` | `0: (60, 400)`, `1: (60, 700)`, `2: (200, 1000)`, `3: (400, 1500)`, `4: (2000, 2000)` | `SoundGetMinDist`, `SoundGetMaxDist` | [C] |
| 2D coordinate scale & rolloff constants | `scale = 0.0031250000465661287` (`(f64)(f32)(1/320)`), `d_skip < 2.0`, `d_cap = 100.0`, `6.0 dB / doubling`, `ln(2) = 0.6931471824645996`, `pan_div = 1.25` (`dx = ±400` px) | `SoundChannelUpdateSpatial`, `Sound3DTo2DPanVol` | [C] |
| `SoundBuildPath` index bands & length cap | `2 934..4 656` (`DATA\LOCAL\SFX\`), `4 657..4 698` (`DATA\GLOBAL\MUSIC\`), else `DATA\GLOBAL\SFX\`; fatal assert on `len ≥ 80` | `SoundBuildPath` | [C] |
| `g_PlayerVoiceTable` | `7` per-class voice & footstep base structs (`2 720` light / `2 768` medium / `2 816` heavy; numpad base at `+0x20`, quest base at `+0x24`) | `g_PlayerVoiceTable`, `PlrVoiceEvent`, `UnitFootstepSoundSlot` | [C] |
| `g_NpcSpeechTable` | `29 × 0x18`-byte town NPC speech structs (`greet1, greet2, todBase, goodbye, lastPicked, lastTick`) mapped from `35` NPC class IDs | `g_NpcSpeechTable`, `NpcSpeechEntryGet` | [C] |
| `g_SpeechTblPairs` | `864 × 8`-byte `{ i32 soundId, i32 tblKey }` table (first `(3488, 14)`, last `(4611, 20175)`) | `g_SpeechTblPairs`, `SpeechSoundFromTblKey` | [C] |
| `g_MenuMusicTable`, `g_MenuMusicTableExp` | Two `8`-track Classic / Expansion title & chat playlists (`options.wav` / `introedit.wav` first) | `g_MenuMusicTable`, `g_MenuMusicTableExp`, `MenuMusicUpdate` | [I] |
| `g_CinematicTable` | `8 × 12`-byte act-transition `.bik` filename entries | `g_CinematicTable`, `PlayCinematic` | [I] |

## Algorithm

### A. Audio MPQ precedence, text-only table load and `.wav` path resolution

```mermaid
flowchart LR
  MPQ["Global Storm priority list<br/>patch_d2 (5000) &gt; d2Xtalk/d2Xmusic/d2exp (3000) &gt; d2music/d2speech/d2sfx/d2data (1000)"] --> Load["SoundTablesLoad<br/>parse Sounds.txt &amp; SoundEnviron.txt as text"]
  Load --> Post["Post-pass: baseSoundId, GroupSize 0-&gt;1,<br/>numBlocks, g_MusicResumeOffsets"]
  Post --> Path["SoundBuildPath<br/>hardcoded index bands -&gt; prefix + FileName"]
  Path --> Open["Cached PCM (SoundLoadSample)<br/>or Stream (SoundBufPlayStream)"]
```

```
A1. Audio archive precedence:
  1. Storm opens game archives into one priority-sorted list:                             [C]
       patch_d2 (5000) > d2Xvideo / d2Xtalk / d2Xmusic / d2exp (3000, newer first)
       > d2music / d2char / d2kfixup / d2delta / d2speech / d2sfx / d2data (1000).
     Loose files on disk win over every archive only under -direct.
  2. All audio opens (cached sync SoundLoadSample, async, streamed             [I]
     SoundBufPlayStream) query this global Storm list:
       - data\local\sfx\act4\amazon\ama_act4_free_izual.wav: in Expansion mode
         (d2Xtalk opened at 3000), d2Xtalk's 79 584 B copy beats d2speech's
         106 752 B copy (1000); in Classic-only mode (d2Xtalk not opened), d2speech wins.
       - data\global\sfx\item\gem.wav: patch_d2 (5000) beats d2exp (3000) and d2sfx
         (1000); patch_d2 and d2sfx hold identical 31 370 B payloads.

A2. SoundTablesLoad():                                                                    [C]
  1. Called once from ClientSoundInit when g_SoundDevice ≠ 0; fatal assert if
     g_SoundsTable or g_SoundEnvTable is already non-NULL ([I]).
  2. Parse DATA\GLOBAL\EXCEL\sounds.txt via FILE_LoadWhole + EXCEL_ParseTxt into
     heap buffer g_SoundsTable (4 699 × 0x8E B; 23 columns FileName..Block 3;
     Sound and Index columns unread; sounds.bin is NEVER read).
  3. Parse DATA\GLOBAL\EXCEL\soundenviron.txt into heap buffer g_SoundEnvTable
     (50 × 0x58 B; 22 columns Song..EAX Air Absorb; Handle and Index unread).
  4. Post-pass over i in 1 ..< g_SoundsCount (init groupStart: i32 ← 0, groupSize: i32 ← 1):
       if groupStart = 0 or i < groupStart or i ≥ groupStart + groupSize then
         row[i].baseSoundId ← i
       else
         row[i].baseSoundId ← groupStart
       if row[i].groupSize = 0 then
         row[i].groupSize ← 1
       else
         groupSize ← row[i].groupSize
         groupStart ← i
       nb: u8 ← 0
       while nb < 3 and row[i].block[nb] ≠ -1 do nb ← nb + 1
       row[i].numBlocks ← nb
  5. Scan all 50 SoundEnviron rows for minSong (4 657) and maxSong (4 684) among
     positive Song values; allocate zeroed u32[maxSong − minSong + 1] at
     g_MusicResumeOffsets.

A3. SoundBuildPath(soundId: i32, outBuf: char[80]):                                       [C]
  1. if (u32)(soundId − 2934) < 1723 then prefix ← "DATA\LOCAL\SFX\"                     ; rows 2 934..4 656
     else if (u32)(soundId − 4657) < 42 then prefix ← "DATA\GLOBAL\MUSIC\"               ; rows 4 657..4 698
     else prefix ← "DATA\GLOBAL\SFX\"                                                    ; rows 0..2 933
  2. if strlen(prefix) + strlen(g_SoundsTable[soundId].FileName) ≥ 80 then
       fatal_assert(0x3AB)                                                               ; len 79 OK, len 80 aborts
  3. outBuf ← prefix + g_SoundsTable[soundId].FileName
```

Notes for § A:
- `[C]` Across all `4 699` rows of `Sounds.txt`, `4 508` resolve cleanly (`2 777` `data/global/sfx/`, `1 689` `data/local/sfx/`, `42` `data/global/music/`), `157` hold placeholder `none.wav`, and `34` name missing `.wav` paths; `SoundLoadSample` marks missing or invalid `.wav` files with `loadFailed = 1` (`+0x81`) to prevent retries (`Sounds.txt:FileName`, `SoundLoadSample`).
- `[C]` Because A2 step 4 assigns `baseSoundId` *before* checking `row[i].groupSize ≠ 0` and never truncates the earlier group leader's `groupSize`, all **7 overlapping `Group Size` runs** in `Sounds.txt` (`133→134→138`, `986→991`, `1136→1139`, `1198→1201`, `1284→1288`, `2061→2065`) leave the outer leader spanning into the inner group (`SoundTablesLoad`).

### B. Client-seed RNG, group variant picking and active sound lifecycle

```mermaid
flowchart TD
  Play["SoundPlay<br/>Compound merge, alloc SoundNode,<br/>local player Priority + 80 (mod 256)"] --> Tick["SoundListTick<br/>sort, Tracking, occlusion slew, fades"]
  Tick --> Gate{"Start gate:<br/>startTick &lt;= tick, vol != 0,<br/>distSq &lt;= maxDist^2"}
  Gate -->|yes| Inst["Defer Inst / Stop Inst check<br/>Resume offset or Fade In"]
  Inst --> Start["SoundChannelStart<br/>SoundGroupPick, 2-tick dedup,<br/>update lastPlayed[0..1]"]
  Start --> Alloc["SoundChannelAlloc<br/>4 stereo + 12 mono slots"]
```

```
B1. ClientPlayerRange(n: u32) → u32:                                                      [C]
  1. Steps [g_ClientPlayer + 0x20] with the standard D2 64-bit LCG (rng spec):
       prod: u64 ← (u64)seed.lo × 0x6AC690C5 + (u64)seed.hi
       seed.lo ← (u32)prod;  seed.hi ← (u32)(prod >> 32)
  2. return (n & (n − 1) = 0) ? (seed.lo & (n − 1)) : (seed.lo mod n)                     ; unsigned mod
  3. Helpers: ClientPlayerRangeLoHi(lo, hi) = lo + ClientPlayerRange(hi − lo + 1);
     ClientPlayerRangeSym(n) = ClientPlayerRange(2×n + 1) − n.
     Never touches any D2Game server seed.

B2. SoundGroupPick(soundId: i32) → i32:                                                   [C]
  1. if g_SoundsTable = NULL then return soundId
  2. hdr ← &g_SoundsTable[soundId];  gs: u8 ← hdr.groupSize
  3. if gs ≤ 1 then return soundId
  4. histLen: i32 ← min((i32)gs − 1, 2)
  5. if gs ≤ 3 and ClientPlayerRange(gs + 1) = 0 then                                     ; draw#1 (only when gs ∈ {2, 3})
       histLen ← histLen − 1
  6. loop:
       pick: i32 ← soundId + (i32)ClientPlayerRange(gs)                                   ; draw#2+ (rejection loop)
       if pick ∉ hdr.lastPlayed[0 ..< histLen] then return pick

B3. SoundPlay(soundId: i32, unit: Unit*, delayTicks: u32, flags: u32, startOffset: u32):  [I]
  1. if g_SoundListActive = 0 or soundId < 1 or g_SoundsTable[soundId].Volume = 0 then return 0
  2. Compound merge: if hdr.Compound ≠ 0, search g_SoundList for a non-stopping node
     with same baseSoundId where Compound < 0 or (u32)(g_SoundTick − node.startTick) ≤ (u32)Compound.
     On hit: attach unit to node.unitList, and if unit = g_ClientPlayer apply step 5; return handle.
  3. Allocate one 0x59-byte SoundNode from the 200-slot pool:
       node.soundId ← soundId;  node.startTick ← g_SoundTick + delayTicks;  node.vol ← 255
       node.flags ← flags (bit 0 = skip SoundGroupPick, bit 1 = skip Fade In)
       node.startOffset ← startOffset;  node.priority ← hdr.Priority                      ; u8 at node+0x3C
  4. Position & occlusion:
       - unit = NULL: SoundSetPos(node, 0.0, 0.0, 320.0)                                  [C]
       - unit ≠ NULL: SoundComputeDelta(unit) → dx = target.x − player.x,
         dy = 2.0 × (target.y − player.y), dz = 640.0 (special river line projection
         for soundId = 0xA27); SoundSetPos(node, dx, dy, dz);..
         node.occlusion ← SoundOcclusionFactor (0.0 for Falloff = 4; 0.5 if indoors
         for thunder baseSoundId = 0xCA or LOS blocked, else 0.0)                         [I]
  5. Local-player priority boost (UNSIGNED 8-BIT WRAP, NO CLAMP):                         [C]
       if unit = g_ClientPlayer then
         node.priority ← (u8)(node.priority + 80)                                         ; 255 + 80 = 79 (mod 256)

B4. SoundListTick() & SoundChannelStart():                                                [I]
  1. Bubble-sort g_SoundList descending by SoundComparePriority(checkDist=1, checkTime=1).
  2. Stop pass: nodes with stopping ≠ 0 and no active fade-to-zero transition to state 2.
  3. Main walk over g_SoundList:
       a. If hdr.Tracking ≠ 0 and node.unitList ≠ NULL: update (dx, dy, dz) from closest
          attached unit, average occlusion across attached units, slew node.occlusion by ±0.05/tick.
       b. If fadeActive ≠ 0: linearly interpolate node.vol over [fadeStartTick, fadeEndTick].
       c. Start gate (state = 0, startTick ≤ g_SoundTick, vol ≠ 0, distSq ≤ maxDist²):
            - Defer Inst / Stop Inst: find oldest playing node of same baseSoundId
              (same unit if 1 attached unit; for local speech 2 934..4 656 with 1 unit,
              SoundFindPlayingSpeech matches ANY playing speech line).
              If conflict (and Defer Inst = 0 or unit-attached): Stop Inst ≠ 0 stops old
              node; Stop Inst = 0 marks new node stopping.
            - Resume / Fade In: if evicted resume offset (node+0x41) ≠ 0, restore
              startOffset and arm 3-tick fade-in from 0; else if hdr.Fade In ≠ 0 and
              (node.flags & 2) = 0, arm hdr.Fade In-tick fade-in from 0.
            - SoundChannelStart: unless (node.flags & 1), pick ← SoundGroupPick(soundId),
              drop if same concrete pick started within 2 ticks (SoundFindPlayingChan),
              shift prePickHdr.lastPlayed[1] ← lastPlayed[0]; lastPlayed[0] ← pick.
              Route Stream = 1 → SoundBuildPath → SoundBufPlayStream;                     [C]
              Stream = 0 → SoundLoadSample (sync unless Async Only = 1) → SoundBufPlay
              (setting loop-start Block 1 × 2 bytes when numBlocks = 1).
       d. Playing check (state = 1): stop if (Duration ≠ 0 and tick − startTick > Duration)
          or SFX/Music slider = 0 or distSq > maxDist²; else SoundChannelUpdateSpatial.
  4. Global duckers (once per tick advance):                                              [C]
       - g_SoundMenuDuck steps −5 toward 0 while menu/ESC UI is open, else +5 toward 100.
       - g_SoundSoloDuck steps −2 toward 70 while any non-fading-out node has Solo ≠ 0,
         else +2 toward 100.
  5. Sample cache maintenance (SoundCacheTick, every 25 ticks over rows 1..2 933):        [I]
       completes pending async loads (SoundAsyncFinish), prefetches pinCount ≠ 0 or
       Cache ≠ 0 (max 15 concurrent async handles, 250-tick backoff), and LRU-evicts
       with 750-tick grace when g_SoundCacheBytes + fileSize > g_SoundCacheLimit.
```

### C. 16-channel mixer, priority eviction, 2D spatial math and DirectSound boundary

```mermaid
flowchart LR
  Alloc["SoundChannelAlloc<br/>1. free slot matching flags<br/>2. worst victim by (prio, distSq, tick, ptr)<br/>3. evict iff incoming &gt; victim on (prio, ptr)"] --> Vol["SoundChannelUpdateSpatial<br/>Music/SFX sliders, Menu/Solo duck, 3D bias,<br/>Falloff linear atten, row.Volume/255"]
  Vol --> PanVol["2D (flags == 0): Sound3DTo2DPanVol<br/>scale / 320, cap d &lt;= 100, d &lt; 2 skip else 6 dB/doubling,<br/>pan = clamp(sx*127/1.25 + 128, 0, 255)"]
  PanVol --> DSB["Audio Buffer Boundary<br/>SoundBufSetPan<br/>SoundBufSetVolume<br/>SoundLinearToDb"]
```

```
C1. SoundMixerInit():                                                                     [C] flags [1,1,1,1,0..0]; [I] 3D/EAX flags {2, 6}
  1. Allocates 16 × 0x20-byte slots at g_SoundChannels:
       - Slots 0..3:  flags ← 1 (reserved for Stereo ≠ 0: music, stereo ambient loops)
       - Slots 4..15: flags ← 0 (g_SoundMode = 0, 2D), 2 (mode 1, 3D), or 6 (mode 2, EAX)

C2. SoundComparePriority(a, b, checkDist: bool, checkTime: bool) → bool:                  [C]
  1. if a.priority ≠ b.priority then return a.priority > b.priority                       ; u8
  2. if checkDist and a.distSq ≠ b.distSq then return a.distSq < b.distSq                 ; f32, closer wins
  3. if checkTime and a.startTick ≠ b.startTick then return a.startTick > b.startTick     ; u32, newer wins
  4. return (u32)addr(a) > (u32)addr(b)

C3. SoundChannelAlloc(wantFlags: u32, incoming: SoundNode*) → SoundChannel*:              [C]
  1. Scan slots 0..15: return first slot with slot.node = NULL and slot.flags = wantFlags
     and not SoundBufIsPlaying(slot.buf).
  2. Find worst occupied matching slot victim (updating victim ← cand whenever
     SoundComparePriority(victim.node, cand.node, checkDist=1, checkTime=1) = true).
  3. Eviction threshold IGNORES distance and start time:
       if not SoundComparePriority(incoming, victim.node, checkDist=0, checkTime=0) then
         return NULL                                                                      ; refused
  4. Save victim stream offset (SoundBufGetPos → victim.node+0x41), stop buffer
, detach victim.node (state ← 2), return victim.

C4. SoundSetPos(node, dx: f32, dy: f32, dz: f32):                                         [C]
  1. node.pos ← (dx, dy, dz)
  2. cx ← clamp(dx, −2000.0, +2000.0);  cy ← clamp(dy, −2000.0, +2000.0)
  3. node.distSq ← cx × cx + cy × cy

C5. SoundChannelUpdateSpatial(chan: SoundChannel*):                                       [C]
  1. vol: i32 ← node.vol                                                                  ; 0..255, signed truncating ÷
  2. if hdr.MusicVol ≠ 0 then vol ← (g_SoundMusicVol × vol) ÷ 100
  3. vol ← (g_SoundSfxVol × vol) ÷ 100
  4. if g_SoundMenuDuck ≠ 100 and id ∉ [1..15] and id ∉ [52..71] and id ∉ [4657..4698] then
       vol ← (g_SoundMenuDuck × vol) ÷ 100
  5. if g_SoundSoloDuck ≠ 100 and hdr.Solo = 0 then
       vol ← (g_SoundSoloDuck × vol) ÷ 100
  6. if g_SoundMixer ≠ 0 and g_SoundMode ∈ {1, 2} and g_Sound3DBias ≠ 50 then             ; [C] emulated, [I] live
       b: i32 ← (g_Sound3DBias × 2 − 100) ÷ 3
       if chan.buf ≠ NULL and b > 0 then vol ← ((255 − (b × 255) ÷ 50) × vol) ÷ 255
       if (chan.flags & 2) ≠ 0 and b < 0 then vol ← (((b × 255) ÷ 50 + 255) × vol) ÷ 255
  7. Dirty check: if (vol, node.occlusion, dx, dy, dz) all match chan's cached values, return.
  8. dist: f32 ← sqrt(dx × dx + dy × dy)
     if dist > minDist(hdr.Falloff) then
       vol ← (i32)(((maxDist(hdr.Falloff) − dist) × vol) ÷ (maxDist − minDist))           ; trunc toward 0
  9. vol ← (vol × hdr.Volume) ÷ 255
  10. Scale: (sx, sy, sz) ← (dx, dy, dz) × 0.0031250000465661287                          ; (f64)(f32)(1/320)
  11. If chan.flags = 0 (2D):
        (attenVol, pan) ← Sound3DTo2DPanVol(sx, sy, sz)
        SoundBufSetPan(chan.buf, pan)
        vol ← (vol × attenVol) ÷ 255
      Else if (chan.flags & 2) ≠ 0 (3D/EAX): submit (sx, sy, sz) to SoundBufSet3DPos.
  12. SoundBufSetOcclusion(chan.buf, node.occlusion);  SoundBufSetVolume(chan.buf, vol)

C6. Sound3DTo2DPanVol(sx: f32, sy: f32, sz: f32) → (attenVol: i32, pan: i32):             [C]
  1. d: f32 ← min(sqrt(sx² + sy² + sz²), 100.0)
  2. if d < 2.0 then attenDb: f64 ← 0.0                                                   ; strict < (d = 2.0 enters log)
     else attenDb ← (ln(d × 0.5) ÷ 0.6931471824645996) × 6.0                              ; 6 dB per doubling
  3. attenVol ← clamp((i32)(255.0 ÷ 10^(attenDb ÷ 20.0)), 0, 255)
  4. pan ← clamp((i32)(sx × 127.0 ÷ 1.25 + 128.0), 0, 255)                                ; dx = ±400 px → full L/R

C7. Centibel conversion & DirectSound submission boundary:                                [C]
  1. SoundLinearToDb(lo: f32, hi: f32, v: f32) → f64:
       if v ≤ lo + 1e-4 then return −10000.0
       if v ≥ hi − 1e-4 then return 0.0
       return −2000.0 × log10((hi − lo) ÷ (v − lo))
  2. SoundBufSetVolume(buf, vol: i32):
       v: i32 ← (g_SoundMasterVol × vol) ÷ 255
       if not ((buf.flags & 4) ≠ 0 and eaxVer = 2) then                                   ; [I] EAX2 hardware occlusion bypass
         v ← (i32)((1.0 − buf.occlusion) × v)
       submit IDirectSoundBuffer::SetVolume((i32)SoundLinearToDb(0.0, 255.0, v))          ; [-10000..0] centibels
  3. SoundBufSetPan(buf, pan: i32):
       if pan = 128 then db ← 0
       else if pan > 128 then db ← −(i32)SoundLinearToDb(0.0, 127.0, 255 − pan)           ; positive = right
       else db ← +(i32)SoundLinearToDb(0.0, 127.0, pan)                                   ; negative = left
       submit IDirectSoundBuffer::SetPan(db)                                              ; [-10000..+10000] centibels
```

### D. `MonSounds` animation/combat cues and gameplay hooks

```
D1. MonSounds row lookup & mode dispatch:                                                 [I]
  1. UnitGetMonSounds(mon): SuperUniques.MonSound (+0x18) if SuperUnique, else
     MonStats.UMonSound (+0x16) if Champion/Unique and > 0, else MonStats.MonSound (+0x14).
     QUIRK: MonSkillSoundById reads MonStats.MonSound directly, bypassing
     SuperUnique and UMonSound.
  2. UnitModeSoundDispatch(unit, mode):
       - Monsters: test convert triples (CvtMo1..3, CvtSk1..3, CvtTgt1..3) in order;
         replace mode ← CvtTgt ONLY when mode = CvtMo AND CvtSk < 0 (−1). Then route:
           0 (DT), 3 (GH), 13 (KN) → UnitHitDeathSound
           4 (A1), 5 (A2)          → UnitAttackSound(useDelay = 1)
           8..11 (S1..S4)          → MonSkillSound (25-tick per-unit cooldown on ID 0xA84)
           12 (SQ)                 → MonStopActiveSounds (stops all active MonSounds on unit)
       - Players: 0, 4, 19 → UnitHitDeathSound; 7, 8 (+ 15 Bar, 16 Asn) → UnitAttackSound(1);
         9 (block) → block sound handler; 12 (kick/throw) → SoundPlay (delay 4 for Asn, else 0).

D2. UnitAttackSound, UnitHitDeathSound, Neutral/Init/Taunt/Flee & Footsteps:
  1. UnitAttackSound(unit, mode, useDelay):                                               [C]
       Mode 4 selects Attack1/Weapon1; else Attack2/Weapon2.
       - Voice (AttPrb/15-tick gate unperturbed live): if AttPrb < 100, requires          [I]
         (clientFrame − g_LastMonVoiceFrame) ≥ 15 and not IsSpeechPlaying; if
         ClientPlayerRange(100) < AttPrb, fades Neutral (6 ticks) and queues Attack
         with delay (useDelay ? AttDel : 0).
       - Weapon (5/5 live): queues Weapon with delay                                      [C]
         ((WeaDel << 8) + 128) ÷ max(u32(u16(unit.animSpeed)), 1) and initial vol WeaVol.
  2. UnitHitDeathSound(unit, mode):                                                       [C] monster Hit/Death; [I] hitClass/freeze/0x2E9/player
       Skips monsters with state 0x92. Decodes unit+0xB0 hitClass (low nibble physical,
       high nibble elemental). On death (mode = 0), calls MonStopActiveSounds and unpins
       cached sounds. Suppresses vocal if frozen (state 1) or shatter (hitClass & 0xF0 = 0xA0).
       Queues HitSound/HitDelay (requires !IsSpeechPlaying) or DeathSound/DeaDelay
       (special case DeathSound = 0x2E9 queues two follow-ups at delays 106 and 193).
       Players use g_PlayerVoiceTable[classId] (hurt delay 2, death delay 1).
  3. Neutral / Init / Taunt / Flee:                                                       [C] Neutral live fires; [I] timers, Init, Taunt, Flee, object table
       Neutral fires outside town within 700 px (distSq < 490 000) when global and per-unit
       NeuTime timers elapse; Init plays on spawn if alive and neutral timer = 0; Taunt
       (0x2C event 0x10) and Flee (0x2C event 0x11, 4-tick cooldown, delay 6 + rng(3)).
  4. Footsteps:                                                                           [C] slot formula materials 1..3 & walk/run; [I] cadence, materials 4..6, FootstepLayer
       Material starts from SoundEnviron.Material 1 (fallback 1), overridden by DT1
       FloorTileMaterial (client/renderer § C: 0x20→1 dirt, 0x08→2 wood, 0x10→3 stone,
       0x40→4 water, 0x400→5 snow, 0x80→6 mud).
       Slot: base + (material ∈ [2..6] ? 4 × (material − 1) : 0) + (running ? 24 : 0),
       where base is g_PlayerVoiceTable[classId][+0x28] (2 720 / 2 768 / 2 816) or
       MonSounds.Footstep. Cadence uses CircularDist(curFrame, FsOff, totalFrames ÷ FsCnt);
       vol starts at 255 (local player) or 200 (others), scaled ×160÷255 on slow steps,
       followed by FootstepLayer when ClientPlayerRange(100) < FsPrb.

D3. Skill, missile, item, state and UI hooks:                                             [I]
  1. Skills: CltSkillStart plays stsound (or ItemCastSound), optional weapon swing, and
     stsoundclass (when class matches Skills.charclass); CltSkillDo plays dosound & tgtsound.
  2. Missiles: ClientMissileCreate plays TravelSound (≥ 0); CltMissileHit plays HitSound
     (≥ 0) and stops TravelSound on the missile.
  3. Items: ground drop plays 0xD8 (item_flippy) plus ItemGetDropSoundAndFrame delayed by
     dropsfxframe (default 12) at vol 180. QUIRK: ItemGetUseSound guards usesound reads
     on dropsound > 0 at every tier (base, Unique, Set), returning 0 when dropsound ≤ 0.
  4. States & UI: StateAddClient / StateRemoveClient play States.onsound / offsound;
     UI clicks (IDs 1..15, exempt from menu ducking) call SoundPlay(id, NULL, 0, 0, 0).
```

### E. `SoundEnviron` ambience, `MusicTick` hysteresis and menu playlists

```mermaid
stateDiagram-v2
  [*] --> LevelEnter: "levelId != g_MusicLastLevelId"
  LevelEnter --> Hysteresis: "g_MusicLevelEnterTick = soundTick"
  Hysteresis --> Playing: "tick - enterTick > 74 OR muted OR song == 0"
  Playing --> Playing: "every 125 ticks: advance Block 1..3 resume offset"
  Playing --> Stinger: "MusicStingerStart (11 quest events)"
  Stinger --> Playing: "duration elapsed -> resume at saved Block offset"
  Playing --> LevelEnter: "levelId changes"
```

```
E1. SoundEnvTick():                                                                       [C] ambient switches, pinning & event RNG; [I] 250-tick crossfade, rain 64, EAX
  1. envId ← Levels[SoundGetPlayerLevelId()].SoundEnv;  env ← g_SoundEnvTable[envId]
  2. tod ← TimeOfDayPhase(g_ClientAct): (u32)(tod − 1) < 3 selects Day Ambience / Day Event,
     else Night Ambience / Night Event.
  3. Ambient loop switch: if newAmb ≠ g_CurAmbId:
       - Same-zone day↔night ({newAmb, g_CurAmbId} = {DayAmb, NightAmb}): 250-tick crossfade.
       - Level/env change: stop ambient loops (52..71) and one-shots (72..201) outside
         target pair, then start newAmb.
  4. Rain loop (soundId = 64): slews volume ±6/tick toward GetRainIntensity; stops at 0.
  5. EAX: when g_SoundMode = 2, SoundSetEaxEnv submits env+0x24..+0x54.
  6. Random ambient event RNG (exact client-seed draw order):                             [C] (10/10 live)
       - On eventSound ≠ g_CurEventId:
           delay ← env.EventDelay + ClientPlayerRangeSym(env.EventDelay ÷ 3)              ; draw#1
           lastTick ← soundTick − ClientPlayerRange(delay)                                ; draw#2
           g_CurEventId ← eventSound
       - When (u32)(soundTick − lastTick) ≥ delay and SoundPlay(eventSound, NULL, 0, 0, 0) ≠ 0:
           sign ← ClientPlayerRange(2) ? +1 : −1                                          ; draw#1
           x ← sign × ClientPlayerRangeLoHi(450, 750)                                     ; draw#2
           y ← ClientPlayerRangeSym(100)                                                  ; draw#3
           SoundSetPosByHandle(h, x, y, 0)
           delay ← env.EventDelay + ClientPlayerRangeSym(env.EventDelay ÷ 3)              ; draw#4
  7. Footstep pinning (on levelId ≠ g_LastEnvLevelId): clear pins across 2 720..2 876
     (step 4), then PinFootstepMaterial for non-zero Material 1 and Material 2 (6 groups each).

E2. MusicTick(), Stingers & Menu playlists:                                               [C] 75-tick hysteresis & Block 1..3; [I] stingers, AreaEnterVoiceCheck, menu playlists
  1. On levelId change, record g_MusicLevelEnterTick ← soundTick.
  2. Update g_CurrentSongId ← env.Song (zeroed outside [4 657, 4 684]) only when
     soundTick − g_MusicLevelEnterTick > 74 (75 ticks = 3.0 s), OR SFX/Music vol = 0,
     OR g_CurrentSongId = 0.
  3. Every 125 ticks (> 0x7D) while playing, read stream frame pos = bytePos >> 2 and
     set g_MusicResumeOffsets[song − 4657] to the next Block boundary:
       0 ≤ pos < Block1 → Block1; Block1 ≤ pos < Block2 → Block2;
       Block2 ≤ pos < Block3 → Block3; else 0.
     When starting a song, pass startOffset = g_MusicResumeOffsets[song − 4657] and set
     flags = 2 (skip Fade In) iff no music was playing and startOffset = 0.
  4. MusicStingerStart (11 quest events in PlrVoiceEvent) saves Block[blockIdx], stops
     music, queues stinger + hero voice, and suppresses level music until duration elapses
     (MusicStingerUpdate on S2C 0x2C event 0x5C can extend by +50 frames).
  5. AreaEnterVoiceCheck runs once per level enter after 62 ticks (> 0x3D) against
     the static area-voice table...
  6. Title/chat menu music (MenuMusicUpdate) streams 8-track g_MenuMusicTable (Classic,
     options.wav first) or g_MenuMusicTableExp (Expansion, introedit.wav first).
```

### F. Network voice (`0x3F` / `0x2C`), NPC speech and `.bik` cinematic boundary

```
F1. Numpad voice C2S 0x3F → S2C 0x2C → PlrVoiceEvent:                                     [C]
  1. 8 hotkey thunks (..[I]) send 3-byte C2S 0x3F <u16 id> for
     id ∈ 0x19..0x20. Server Pkt3FSoundPhrase validates 0x19 ≤ id ≤ 0x20 and
     !(dwFlags1 & 0x400), stores id at player+0x6E, and sets dwFlags1 |= 0x400 to
     broadcast 8-byte S2C 0x2C. (!-chat goes via C2S 0x14, [I].)
  2. CltPkt2CPlaySound forwards (unitType, guid, eventId) to CltUnitPlaySoundEvent ([I]):
       - 0x10 Taunt, 0x11 Flee, 0x12 town NPC ambient (SoundVariantPick mode 1),
         0x54..0x57 hireling lines, 0x5C MusicStingerUpdate, else player → PlrVoiceEvent.
  3. PlrVoiceEvent looks up g_PlayerVoiceTable[classId]:
       - 0x19..0x20 numpad phrases ([C] 10/10 live): if !IsSpeechPlaying, play
         classStruct[+0x20] + 2 × (eventId − 0x19) (each phrase is a Group Size = 2 pair).
       - 0x21..0x53 quest/area lines ([I]): classStruct[+0x24] + (eventId − 0x21)
         (11 trigger MusicStingerStart; others delay 0 or 12 + VoiceCaptionShow for CJK).
       - 0x13..0x18 refusals ([I]): classStruct offsets +0x08..+0x1C with 75-tick cooldown.

F2. Town NPC greeting / ambient / goodbye (SoundVariantPick):                             [C]
  1. entry ← NpcSpeechEntryGet(npcClassId) (maps 35 town NPCs to 29 rows; NULL → 0).
  2. Mode 2 (goodbye, [C] emulated): return entry.goodbye immediately (no RNG, no lastPicked write).
  3. Modes 0 (greeting) and 1 (ambient): tod ← TimeOfDayPhase(g_ClientAct). Loop ≤ 20 times:
       sid ← entry.greet1
       if mode = 0 and ClientPlayerRange(2) = 0 then sid ← entry.greet2                   ; draw#1
       if (ClientPlayerRange(3) = 0 or sid = 0) and entry.todBase ≠ 0 then                ; draw#2
         todOff ← (tod = 1) ? 0 : ((tod ∈ {2, 3}) ? 1 : 2)
         sid ← entry.todBase + todOff
       pick ← SoundGroupPick(sid)                                                         ; draw#3+
       if pick ≠ entry.lastPicked then break
     entry.lastPicked ← pick;  return pick

F3. Scrolling .tbl dialogue & SpeechSoundFromTblKey:                                      [C] lookup & delay=5; [I] UI scroll/CJK/dead a1npc
  1. SpeechSoundFromTblKey(tblKey: u16) → i32:
       if g_SpeechEnabled = 0 then return 0
       linearly scan 864-entry g_SpeechTblPairs ({soundId, tblKey}) → matching soundId or 0.
  2. NpcSpeechOpen / QuestSpeechOpen fade previous speech (4 ticks), open scrolling text
     via STRTABLE_GetByIndex(tblKey), and if soundId ≠ 0 queue SoundPlay(soundId,
     g_ClientPlayer, delay=5, 0, 0) (box stays open until both audio and scroll finish).
  3. a1npc.txt..a5npc.txt have 0 references in Game.exe (dead authoring artefacts).

F4. Act-transition .bik cinematic boundary (PlayCinematic):                               [I]
  1. Stops audio, calls MusicReset, closes game MPQs, opens d2video or
     d2Xvideo (entries 6..7, or chained after 5), resolves g_CinematicTable[0..7]
     (d2_promo.bik, d2intro%s.bik, ACT02START%s..ACT04END%s.BIK, D2X_INTRO_%s / OUT_%s.BIK;
     %s = "640x146" or "640x292"), and invokes the Bink playback boundary.
```

## Outputs

- **Resolved `.wav` archive paths** (`DATA\{LOCAL,GLOBAL}\{SFX,MUSIC}\<FileName>`) and loaded PCM / stream handles `[C]` (`SoundBuildPath`, `SoundChannelStart`).
- **Abstract buffer submissions** across the engine audio boundary: channel slot (`0..3` stereo, `4..15` mono/2D), loop flag, stream resume offset, DirectSound volume centibels (`−10 000..0`) and stereo pan centibels (`−10 000..+10 000`) `[C]` (`SoundBufSetVolume`, `SoundBufSetPan`).
- **Updated client-local audio state**: `SoundHdr.lastPlayed[0..1]`, `g_NpcSpeechTable[i].lastPicked`, `g_MusicResumeOffsets[]`, `g_SoundMenuDuck`, `g_SoundSoloDuck`, and stepped client player seed `[g_ClientPlayer + 0x20]` `[C]`.

## Worked example

1. **Local-player `Priority + 80` unsigned byte wrap:**
   - Tick `158`: Sorceress presses numpad phrase `0x19` → S2C `0x2C` → `PlrVoiceEvent` queues `sid = 3 249` (`sor_help`, `Priority = 255`) on `g_ClientPlayer` (`is_plr = 1`). `SoundPlay` executes `(u8)(255 + 80) = 79`.
   - Tick `428`: Talking to Warriv opens `.tbl` key `0` → `SpeechSoundFromTblKey(0) = 4 336` (`war_act1_intro`, `Priority = 255`), queued on `g_ClientPlayer` with `delay = 5` → `post_prio = 79`.
2. **2D spatial rolloff, stereo pan and centibel conversion:**
   - Scaled delta `(sx, sy, sz) = (−0.65, −0.5, 2.0)` → `d = sqrt(0.4225 + 0.25 + 4.0) = 2.1615966 ≥ 2.0`.
   - `attenDb = (ln(1.0807983) / 0.6931471824645996) × 6.0 = 0.67258 dB` → `attenVol = (i32)(255 / 10^(0.67258 / 20)) = 235`.
   - `pan = (i32)(−0.65 × 127 / 1.25 + 128) = 61` → `SoundBufSetPan(61) = SoundLinearToDb(0, 127, 61) = −636` centibels.
   - `SoundBufSetVolume(vol = 110, master = 227, occl = 0)`: `v = (227 × 110) ÷ 255 = 97` → `SoundLinearToDb(0, 255, 97) = −839` centibels.
3. **`MusicTick` `75`-tick hysteresis & `Block 1..3` resume:**
   - Player crosses from Rogue Encampment (`level 1`, `Song = 4 673`) into Blood Moor (`level 2`, `Song = 4 679`) at `enter_tick = 7 204`.
   - `g_CurrentSongId` stays `4 673` through tick `7 278` (`7 278 − 7 204 = 74`), then switches to `4 679` at tick `7 279` (`75` ticks).
   - At `pos = 109 368` frames (`< Block1 = 3 457 024`, `Block2 = 6 755 328`), `g_MusicResumeOffsets[4679 − 4657]` stores `3 457 024`.

## Reimplementation notes

- **`Sounds.txt` and `SoundEnviron.txt` are loaded as text into BSS heap pointers; `sounds.bin` is never read at runtime.** `SoundTablesLoad` parses `DATA\GLOBAL\EXCEL\sounds.txt` (`4 699 × 0x8E` B) and `soundenviron.txt` (`50 × 0x58` B) into heap buffers at `g_SoundsTable` and `g_SoundEnvTable` (both zero-initialized BSS pointers on disk); `Sound`, `Index` and `Handle` columns are unread, and `sounds.bin` (`2 B`/row) is compiled only under `-txt` and never read (`[C]`, `SoundTablesLoad`, `g_SoundsTable`, `g_SoundEnvTable`).
- **Hardcoded `SoundBuildPath` index bands with fatal `len ≥ 80` assert, and `d2Xtalk` beats `d2speech` on overlap.** `SoundBuildPath` never probes archives across directories: rows `2 934..4 656` use `DATA\LOCAL\SFX\`, rows `4 657..4 698` use `DATA\GLOBAL\MUSIC\`, all others use `DATA\GLOBAL\SFX\`, and `strlen(prefix) + strlen(FileName) ≥ 80` triggers a fatal assertion (`[C]`, `SoundBuildPath`). On the two archive overlaps, `d2Xtalk` (`3000`) overrides `d2speech` (`1000`) for `ama_act4_free_izual.wav` in expansion mode (`79 584 B` vs `106 752 B`), while `patch_d2` (`5000`) overrides `d2exp`/`d2sfx` for `gem.wav` (`[I]`, `MPQ_OpenGameArchives`).
- **Seven overlapping `Group Size` runs in `Sounds.txt` bleed across sound groups.** `SoundTablesLoad` assigns `baseSoundId` before checking `row[i].groupSize ≠ 0` and never shortens the earlier leader's `groupSize`, so `SoundGroupPick` on any of the `7` overlapping leaders (`133→134→138`, `986→991`, `1136→1139`, `1198→1201`, `1284→1288`, `2061→2065`) draws variants from the adjacent group (e.g., `ironwolf_death_1` can play `izual_attack_1`) (`[C]`, `SoundTablesLoad`, `SoundGroupPick`).
- **`SoundGroupPick` shrinks repeat-avoidance history when `groupSize ≤ 3` and reads `lastPlayed` from the pre-pick leader row.** When `gs ∈ {2, 3}`, a `1/(gs + 1)` roll on the client player seed decrements `histLen = min(gs − 1, 2)` by `1` before the rejection loop; `SoundChannelStart` shifts `lastPlayed[0..1]` on the pre-pick leader row, never on the picked variant row (`[C]` shrink & pick, `SoundGroupPick`; `[I]` `lastPlayed` shift site, `SoundChannelStart`).
- **Local-player `Priority + 80` wraps unsigned 8-bit without clamping, dropping `Priority = 255` sounds to `79`.** In `SoundPlay`, sounds attached to `g_ClientPlayer` execute `add byte [node+0x3C], 0x50` mod `256`, wrapping all `1 790` `Priority = 255` rows (including numpad phrases and NPC dialogue) down to `79` (`[C]`, `SoundPlay`).
- **Channel eviction selects the victim by `(priority, distSq, startTick, ptr)` but tests replacement by `(priority, ptr)` only.** `SoundChannelAlloc` chooses the worst occupied matching slot using distance and age, then calls `SoundComparePriority(incoming, victim, checkDist=0, checkTime=0)` to decide eviction — so a closer or newer sound of equal priority only evicts if its `SoundNode` pool address is higher (`[C]`, `SoundChannelAlloc`, `SoundComparePriority`).
- **2D rolloff uses strict `d < 2.0`, caps `d` at `100.0`, and saturates stereo pan at `dx = ±400` px.** `Sound3DTo2DPanVol` skips `6 dB`/doubling rolloff only for strict `d < 2.0` (`d = 2.0` enters the `log` branch), caps `d` at `100.0`, and scales `sx = dx × 0.0031250000465661287` through `sx × 127.0 / 1.25 + 128.0` so `dx = +400` px hits `255` and `dx ≤ −404` px hits `0` (`[C]`, `Sound3DTo2DPanVol`, `SoundChannelUpdateSpatial`).
- **Menu ducking exempts hardcoded ID ranges `1..15`, `52..71` and `4 657..4 698`, while `Solo` ducking floors non-solo sounds at `70/100`.** `SoundChannelUpdateSpatial` tests raw `soundId` ranges rather than table flags for menu ducking (`g_SoundMenuDuck` `0..100`, `±5`/tick), and `g_SoundSoloDuck` (`70..100`, `±2`/tick) attenuates every `Solo = 0` sound whenever any non-fading-out `Solo ≠ 0` node is active (`[C]`, `SoundChannelUpdateSpatial`, `g_SoundMenuDuck`, `g_SoundSoloDuck`).
- **`MonSkillSoundById` bypasses `SuperUniques.MonSound` and `MonStats.UMonSound`, and `CvtMo`/`CvtTgt` rules fire only when `CvtSk < 0`.** Monster skill-ID sound lookups read `MonStats.MonSound` directly rather than `UnitGetMonSounds`, and `UnitModeSoundDispatch` ignores any convert triple whose `CvtSk ≥ 0` (`[I]`, `MonSkillSoundById`, `UnitModeSoundDispatch`).
- **`ItemGetUseSound` gates `usesound` on `dropsound > 0` at every tier.** Base, Unique and Set branches each test `dropsound > 0` before reading `usesound`, returning `0` whenever `dropsound ≤ 0` even if `usesound > 0` (`[I]`, `ItemGetUseSound`).
- **`MusicTick` enforces a `75`-tick zone-switch hysteresis and advances `Block 1..3` resume offsets every `125` ticks; `introedit.wav` lives in `g_MenuMusicTableExp`.** Zone music switches only after `soundTick − enterTick > 74` (unless muted or `g_CurrentSongId = 0`), advancing `g_MusicResumeOffsets` every `125` ticks (`[C]`, `MusicTick`, `g_MusicResumeOffsets`); the unreferenced `d2xmusic.mpq` file `introedit.wav` is track `0` of the static Expansion menu playlist (`[I]`, `MenuMusicUpdate`, `g_MenuMusicTableExp`).
- **`a1npc.txt`..`a5npc.txt` are dead; all `864` `.tbl`-to-speech pairings and `29` town NPC greeting tables are static code-image arrays.** `SpeechSoundFromTblKey` scans `g_SpeechTblPairs` (`864` entries) and `SoundVariantPick` uses `g_NpcSpeechTable` (`29` rows for `35` NPCs, `20`-retry repeat avoidance) (`[C]`, `SpeechSoundFromTblKey`, `SoundVariantPick`, `g_SpeechTblPairs`, `g_NpcSpeechTable`), while `a1npc.txt`..`a5npc.txt` have `0` references in `Game.exe` (`[I]`).
