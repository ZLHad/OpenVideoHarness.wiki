**English** · [中文](术语表)

Terms used across the repo and this wiki, with the Chinese term the docs use.

| Term | Meaning |
|---|---|
| **animatic** (animatic，灰盒预演) | A full-length grey-box preview at 960×540 with real or placeholder audio. It judges pacing only (does every read have time to land?) and goes into gate ②. Optional at `standard`, required at `studio`. |
| **beat map** (节拍表) | `music.beats.json`: sections, beats, downbeats, hits, and bars when the meter changes. `bin/vh music` writes it exactly; `bin/vh beats` measures it from outside music. Narration, cuts and SFX snap to it. |
| **contact sheet** (联系表) | A grid of rendered frames with timestamps (`bin/vh sheet`). Shows composition and the overall shape of a film at a glance. |
| **crop** | A full-resolution detail (a face, a hand, a glow) for what a sheet is too small to show. |
| **cue check** | Checking that every beat-map hit and SFX event has an audible onset in the final mix within one frame. Part of `bin/vh qa`. |
| **determinism** (确定性) | The same t always gives the same frame. Tested on lossless PNG frames: pixel-identical, or ≥ 45 dB PSNR with no visible difference. |
| **digital silence** (数字静音) | Every channel below −60 dBFS for 20 ms or more. Mid-film it fails QA, because viewers hear it as the player stalling. |
| **duck, ducking** (让位，ducking) | Lowering the music while someone speaks (side-chain compression). `bin/vh mix` defaults to `duck=voice` with `duck_ratio=1.6`. |
| **effort** (努力程度) | `quick`, `standard` (default) or `studio`: how many gates, review rounds and how much polish a film gets. |
| **foley** (拟音) | Sound effects tied to on-screen actions, placed on the action's frame and panned from its position on screen. |
| **fresh-context reviewer** (独立 reviewer) | A new agent session that reviews and scores a draft from frames alone, without the author's notes. |
| **gate** (关卡) | One of the three points where the agent stops for your approval: outline, storyboard, first draft. |
| **held breath** (屏息) | How a dramatic pause is made: a low bed keeps playing and the camera drifts slowly, so nothing goes dead. The opposite of digital silence. |
| **hook** | What makes a viewer stop in the first 2 seconds; one of the 7 scored dimensions. |
| **look-dev** | When feedback is vague: 2–3 variants of one 10–20 s segment that differ in a single preset variable (for example effects intensity A, B or C). You pick a direction instead of describing it. |
| **LUFS** | Loudness units relative to full scale. Mixes are brought to −14 LUFS integrated, with true peak at or below −1.5 dBTP. |
| **preset** (风格预设) | A style in `styles/<slug>/`: `STYLE.md`, `tokens.json` and a swatch. Applied with `--style`. |
| **pumping** (抽吸) | The music level dipping again and again as a ducker reacts. `bin/vh qa` flags dips over 4 dB lasting 60 ms or more. |
| **reads** (reads) | The things a viewer must understand in a shot, in order, each with a start and end time. They set the shot's length; two important reads never overlap; a read gets at least 0.5 s (12 frames at 24 fps). |
| **scored review** (打分层) | A fresh-context reviewer scores the draft on 7 dimensions from 1 to 10; each one must reach 8. |
| **strip** | Consecutive frames at a fixed step (0.1–0.15 s) across a key motion or a cut, read left to right the way a viewer would. Shows timing. |
| **swatch** (样片) | The 5-second sample rendered for each style preset. All 28 show the same content. |
| **timeline** (时间表) | `timeline.<lang>.json`: the measured start and end of every narration line, plus word timings when `--align gemini` is used. |
