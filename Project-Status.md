**English** · [中文](项目状态)

As of 2026-10-01, with everything merged through PR #33. The latest version is **v0.2.1** (2026-09-30), and `main` carries a long list of unreleased changes. Every change is listed in [CHANGELOG.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/CHANGELOG.md); plans are on the [Roadmap](Roadmap).

## Works and has been tested

| Area | State |
|---|---|
| Workflow | The `CLAUDE.md` router, 9 type docs (09 experimental), playbook 00–11, 11 templates, the 20-item checklist, the 7-dimension scored review, director mode with decision-first review pages, and 24 shot recipes. All five showcase films were made by agents reading only these docs. |
| CLI | `bin/vh` and the commands listed in `bin/vh help`. `tools/ci.sh` runs on each pull request on Linux and macOS: shell, Python and JS syntax, a ban on commands that exist on only one platform, docs checked against the CLI, and smoke tests of `help`, `types`, `effort`, `style list`, `new`, `install-skill`, `tts` dependency selection, `mux`, `gif`, `recipes`, `storyboard`, `review` and `readcheck` (storyboard pages must come out byte-identical on a second run). |
| Voice | Tested end to end: `qwen` (Chinese and English), `say`, `edge` (English), `gemini` (Chinese and English, live on 2026-09-30, including dialogue, joined takes and designed voices), and `--align gemini`. `gemini-lite` uses the same API but has no separate live test on record. |
| Captions, music, SFX, mix, mux, QA | Tested end to end. The four showcase films 00–03 and the 28 swatches are mixed with profiles and pass the QA gates on the WAV and on the mp4: no digital silence, every cue within one frame, −14 LUFS and under −1.5 dBTP after the AAC encode, the same bytes on every rebuild. The intro film's final mix passed `bin/vh qa` with 180 of 180 cues within one frame. |
| Music engine | Instrument parts, motifs, dynamics and the plucked-string models are deterministic, and each engine change was checked to leave existing scores rendering the same bytes. Checked by measurement: pitch, level, damping, repeatability. |
| Styles | 28 presets, each with a rendered swatch and a soundtrack of its own, audio QA and a determinism check. |
| Determinism | ClaudeAnimationBase frames are pixel-identical across launches and render orders, checked with `--soft-gl` and on a Mac GPU. Swatches render on the CPU with a single-threaded encode and come out byte-identical across runs and worker counts (checked on nine of them). |
| Colour | Delivered mp4s are limited-range BT.709 with all four colour tags, the hand-drawn engine included. An audit on 2026-10-01 found two showcase films off that rule (01 and 03) and re-encoded them. |

## Experimental or not yet tested live

- **Type 09, editing your own footage** ([video-types/09](https://github.com/ZLHad/OpenVideoHarness/blob/main/video-types/09-editing-talking-head.md)): written from a survey of similar projects. Its thresholds were calibrated on synthetic material only; no real footage has been cut and no export opened in an editor. The tools its docs describe (gap probe, seam metrics, edit-list compiler) don't exist yet; `transcript-cut.mjs` is the quick route.
- **Blender guide** ([engines/blender.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/engines/blender.md)): Blender isn't installed on the maintainer's Mac, so no Blender command in it has been run. The ffmpeg, colour and sandbox statements were run and are marked as such.
- **Generative video + code** ([playbook/05](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/05-hybrid-genvideo.md)): reorganised by task, with dated market and ledger pages checked against the official pages on 2026-10-01, and three helper tools (`tools/motion.py`, `tools/match_grade.py`, `tools/grain_est.py`) checked on synthetic clips. No video model has been called yet, so every threshold about real generated footage is a guess until a first real project.
- **`dashscope` and `elevenlabs` voices**: written from the official docs, not yet run against the live APIs. ElevenLabs word timing groups its per-character timestamps into words ([PR #7](https://github.com/ZLHad/OpenVideoHarness/pull/7), merged); that is not live-tested either.
- **Songs with vocals**: ElevenLabs Music and local song models are reserved interfaces. Songs are imported from a service such as Suno.
- **3D and shader films**: no type doc yet, one worked example (showcase 04).
- **Linux**: covered by CI, with a round of fixes from an Ubuntu 24.04 setup that are on `main` but not in a tagged release yet. No local voice on Linux.

## Known limitations

- **Swatch scores.** No swatch has all seven review scores ≥ 8 yet; the median lowest score is about 6 ([styles/README.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/styles/README.md)).
- **The final mixes haven't been judged by ear.** Agents can't hear, so the 28 new swatch scores and the four film mixes were measured. The maintainer heard first candidate mixes of the films, not the final profile mixes, and no per-pair listening verdicts were recorded for the swatches. The seven-feature distance between soundtracks can't hear a melody or a harmony.
- **Word timings for showcase films 02 and 03** are pending: Gemini's daily transcription quota ran out before they were done.
- **Qwen3-TTS 0.6B on short English lines.** It can keep mumbling for seconds after the words. Mitigations: Aiden is now the default English voice (Ryan went wrong on 9 of 40 lines across 8 runs, Aiden on none of 25); provider silence at line edges is trimmed; `--align gemini` flags run-on lines. Re-run a flagged line, use a 1.7B model, or switch to `gemini`.
- **Audio QA blind spots.** The pumping check misses long, shallow dips (only the −12 dB dropout check catches them); the cue check normalizes to the loudest onset and can't tell whose onset it found, so a cue can pass on the score's own onset or on a second note of the same sound; clicks are warnings for a human ear.
- **Mix profiles level toward the middle.** Each effect moves half way to its class's range, so a badly designed `gain_db` still shows; a low-frequency hit needs a 1–4 kHz layer, not gain; and the music's own room (reverb, width) isn't wired into `bin/vh music` yet.
- **Beat detection.** `bin/vh beats` can report half the real BPM on syncopated music, and plucked bass in the kick range is counted as kicks.
- **Two built-in SFX.** `whoosh` peaks about 34 ms after its landing point; `swish_rev` lands at the end of the sound, with its energy about 280 ms earlier.
- **Gemini quotas.** Tier 1 allows 10 transcriptions a minute and about 100 a day, so long scripts wait on 429s, and a spent daily quota stops the run (`--resume` continues it later).
- **Docs language.** The workflow docs are Chinese-first. The README, CHANGELOG, showcase notes and research notes are in English.
- **Windows** isn't covered: the requirements list macOS or Linux, and CI runs only those two.

## Platforms

CI runs `tools/ci.sh` on `ubuntu-latest` and `macos-latest` for every pull request; on macOS it runs `bin/vh` under the system `/bin/bash` 3.2 that Macs ship with. Both checks must pass before anything merges into `main`.

## Versions

| Version | Date | Highlights |
|---|---|---|
| v0.1.0 | 2026-09-29 | First public release: a router over 8 video types, three review gates, playbook 00–08, 7 templates including the 20-item checklist, 11 case studies, the audio tools (voice, captions, music, 15 SFX, mix), `bin/vh`, the installer, showcase films 00–03 |
| v0.2.0 | 2026-09-29 | Effort levels; the intro film; the style library (26 presets with swatches); the 7-dimension scored review; `bin/vh qa`; Gemini TTS; 30 reference repos |
| v0.2.1 | 2026-09-30 | Directed, beat-snapped narration; `--align gemini`; two-speaker dialogue; `bin/vh voices`; `bin/vh readcheck`; 28 styles |
| Unreleased | on `main` | Director mode, decision tools, shot recipes, three new playbook docs, mix profiles, a larger music engine, sound for every swatch and film, type 09 and the Blender guide, install and mirror docs, research notes (table below); also Linux fixes, fixes from a full review of v0.2.1, CI and branch rules, camera language for video models, ElevenLabs word timing, community files and a plain MIT license |

Each version is a [GitHub Release](https://github.com/ZLHad/OpenVideoHarness/releases) with a `v*` tag; its notes are the version's CHANGELOG section.

### What is on `main` and not yet released

| Area | What landed | PR |
|---|---|---|
| Director mode | `own` / `review` / `delegate` for ten decisions, checkpoints E0–E5, `bin/vh review` pages, `DECISIONS.md`, templates for script, character and packaging | [#19](https://github.com/ZLHad/OpenVideoHarness/pull/19) |
| Decision tools | `bin/vh storyboard`, `rhythm`, `style compare` and `apply`, `cover-preview`, `music --roll` and `--length`, `readcheck --budget` and HyperFrames timing, `new --aspect` and `--dir` | [#25](https://github.com/ZLHad/OpenVideoHarness/pull/25) |
| Shot recipes | 24 recipes, three pacing skeletons, `bin/vh recipes list` and `check` | [#27](https://github.com/ZLHad/OpenVideoHarness/pull/27) |
| Playbook | 09 narrative, 10 hooks and packaging, 11 composition | [#23](https://github.com/ZLHad/OpenVideoHarness/pull/23) |
| Music | instrument parts, patterns and buses; plucked-string models; motifs, dynamics and stops | [#13](https://github.com/ZLHad/OpenVideoHarness/pull/13), [#16](https://github.com/ZLHad/OpenVideoHarness/pull/16), [#20](https://github.com/ZLHad/OpenVideoHarness/pull/20), [#24](https://github.com/ZLHad/OpenVideoHarness/pull/24) |
| Mix | profiles, the mix report, a harder cue check | [#21](https://github.com/ZLHad/OpenVideoHarness/pull/21) |
| Media | 28 swatch soundtracks; sound for films 00–03; BT.709 for the hand-drawn engine, 01 and 03 | [#31](https://github.com/ZLHad/OpenVideoHarness/pull/31), [#32](https://github.com/ZLHad/OpenVideoHarness/pull/32), [#28](https://github.com/ZLHad/OpenVideoHarness/pull/28) |
| Rendering | swatches render on the CPU and come out byte-identical | [#17](https://github.com/ZLHad/OpenVideoHarness/pull/17) |
| Experimental | type 09, the Blender guide, generated clips by task with market and ledger pages and three tools | [#30](https://github.com/ZLHad/OpenVideoHarness/pull/30), [#29](https://github.com/ZLHad/OpenVideoHarness/pull/29), [#26](https://github.com/ZLHad/OpenVideoHarness/pull/26) |
| Docs | what gets downloaded, mirrors for mainland China, a HyperFrames primer; five research notes | [#22](https://github.com/ZLHad/OpenVideoHarness/pull/22), [#33](https://github.com/ZLHad/OpenVideoHarness/pull/33) |

## How releases work

- Every change reaches `main` through a squash-merged pull request, so each PR is one commit on `main`.
- A PR with a user-visible change adds a line under **Unreleased** in the CHANGELOG.
- A release turns Unreleased into a version heading with its date.
- Each release gets a `v*` tag, protected by two rulesets: only admins create tags, and nobody can move or delete one. The steps are in [CONTRIBUTING.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/CONTRIBUTING.md).
