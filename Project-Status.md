**English** · [中文](项目状态)

As of 2026-10-01. The latest version is **v0.2.1** (2026-09-30), and `main` carries further unreleased changes. Every change is listed in [CHANGELOG.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/CHANGELOG.md); plans are on the [Roadmap](Roadmap).

## Works and has been tested

| Area | State |
|---|---|
| Workflow | The `CLAUDE.md` router, 8 type docs, playbook 00–08, 7 templates, the 20-item checklist and the 7-dimension scored review. All five showcase films were made by agents reading only these docs. |
| CLI | `bin/vh` and the commands listed in `bin/vh help`. `tools/ci.sh` runs on each pull request on Linux and macOS: shell, Python and JS syntax, a ban on commands that exist on only one platform, docs checked against the CLI, and smoke tests of `help`, `types`, `effort`, `style list`, `new`, `install-skill`, `tts` dependency selection, `mux` and `gif`. |
| Voice | Tested end to end: `qwen` (Chinese and English), `say`, `edge` (English), `gemini` (Chinese and English, live on 2026-09-30, including dialogue, joined takes and designed voices), and `--align gemini`. `gemini-lite` uses the same API but has no separate live test on record. |
| Captions, music, SFX, mix, mux, QA | Tested end to end. The intro film's final mix passed `bin/vh qa` with 180 of 180 cues within one frame. |
| Styles | 28 presets, each with a rendered swatch, audio QA and a determinism check. |
| Determinism | ClaudeAnimationBase frames are pixel-identical across launches and render orders, checked with `--soft-gl` and on a Mac GPU. Swatches pass a lossless-frame comparison across worker counts. |

## Experimental or not yet tested live

- **`dashscope` and `elevenlabs` voices**: written from the official docs, not yet run against the live APIs. ElevenLabs word timing now groups its per-character timestamps into words ([PR #7](https://github.com/ZLHad/OpenVideoHarness/pull/7), merged); that is not live-tested either.
- **Songs with vocals**: ElevenLabs Music and local song models are reserved interfaces. Songs are imported from a service such as Suno.
- **Generative video + code** ([playbook/05](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/05-hybrid-genvideo.md)): the plan for the rotoscoping route (mode D) is synthesized from community cases and hasn't been tested here.
- **3D and shader films**: no type doc yet, one worked example (showcase 04).
- **Linux**: covered by CI, with a round of fixes from an Ubuntu 24.04 setup that are on `main` but not in a tagged release yet. No local voice on Linux.

## Known limitations

- **Swatch scores.** No swatch has all seven review scores ≥ 8 yet; the median lowest score is about 6 ([styles/README.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/styles/README.md)).
- **Qwen3-TTS 0.6B on short English lines.** It can keep mumbling for seconds after the words. Mitigations: Aiden is now the default English voice (Ryan went wrong on 9 of 40 lines across 8 runs, Aiden on none of 25); provider silence at line edges is trimmed; `--align gemini` flags run-on lines. Re-run a flagged line, use a 1.7B model, or switch to `gemini`.
- **Audio QA blind spots.** The pumping check misses long, shallow dips (only the −12 dB dropout check catches them); the cue check normalizes to the loudest onset, so one huge onset can make a weak cue look missed; clicks are warnings for a human ear.
- **Beat detection.** `bin/vh beats` can report half the real BPM on syncopated music, and plucked bass in the kick range is counted as kicks.
- **Two built-in SFX.** `whoosh` peaks about 34 ms after its landing point; `swish_rev` lands at the end of the sound, with its energy about 280 ms earlier.
- **Gemini quotas.** Tier 1 allows 10 transcriptions a minute, so long scripts wait on 429s, and a spent daily quota stops the run.
- **Docs language.** The workflow docs are Chinese-first. The README, CHANGELOG and showcase notes are in English.
- **Windows** isn't covered: the requirements list macOS or Linux, and CI runs only those two.

## Platforms

CI runs `tools/ci.sh` on `ubuntu-latest` and `macos-latest` for every pull request; on macOS it runs `bin/vh` under the system `/bin/bash` 3.2 that Macs ship with. Both checks must pass before anything merges into `main`.

## Versions

| Version | Date | Highlights |
|---|---|---|
| v0.1.0 | 2026-09-29 | First public release: a router over 8 video types, three review gates, playbook 00–08, 7 templates including the 20-item checklist, 11 case studies, the audio tools (voice, captions, music, 15 SFX, mix), `bin/vh`, the installer, showcase films 00–03 |
| v0.2.0 | 2026-09-29 | Effort levels; the intro film; the style library (26 presets with swatches); the 7-dimension scored review; `bin/vh qa`; Gemini TTS; 30 reference repos |
| v0.2.1 | 2026-09-30 | Directed, beat-snapped narration; `--align gemini`; two-speaker dialogue; `bin/vh voices`; `bin/vh readcheck`; 28 styles |
| Unreleased | on `main` | Linux fixes; fixes from a full review of v0.2.1; CI and branch rules; camera language for video models; mix and narration defaults settled on a Mac; ElevenLabs word timing; community files and a plain MIT license; a one-picture README overview |

Each version is a [GitHub Release](https://github.com/ZLHad/OpenVideoHarness/releases) with a `v*` tag; its notes are the version's CHANGELOG section.

## How releases work

- Every change reaches `main` through a squash-merged pull request, so each PR is one commit on `main`.
- A PR with a user-visible change adds a line under **Unreleased** in the CHANGELOG.
- A release turns Unreleased into a version heading with its date.
- Each release gets a `v*` tag, protected by two rulesets: only admins create tags, and nobody can move or delete one. The steps are in [CONTRIBUTING.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/CONTRIBUTING.md).
