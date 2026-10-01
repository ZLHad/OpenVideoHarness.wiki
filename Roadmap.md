**English** · [中文](路线图)

> This is the maintainer's plan (@ZLHad) as of **2026-10-01**. It changes as work lands, and this page is edited to match. To suggest a change, open an [issue](https://github.com/ZLHad/OpenVideoHarness/issues). "Later" items are ideas, not promises.

What already works is on [Project Status](Project-Status); what changed in each version is in the [CHANGELOG](https://github.com/ZLHad/OpenVideoHarness/blob/main/CHANGELOG.md).

## Now: in progress

- [ ] **Remake the intro film (v5).** In planning. The current cut still shows what was true when it was made, 8 video workflows and 9 playbook docs on screen; the repo now has 9 types, 12 playbook docs, director mode and a new sound chain.
- [ ] **Word timings for the narration of showcase films 02 and 03.** Gemini's daily transcription quota ran out on both days it was tried, so `--align gemini` hasn't run on them yet. Once it has, they get per-word caption timing and a word-by-word check of the mix.
- [ ] **A README gallery of playable samples.** One sample per row: the video, a short note, the prompt that made it, and the suggested workflow.
- [ ] **Try the experimental pieces on the real thing.** Type 09 has never cut real footage and nothing it exports has been opened in an editor; the Blender guide has never met Blender; no video model has been called for the generated-clip route. A first real run of each will correct their numbers.
- [ ] **Listen to the new sound.** The 28 swatch scores and the soundtracks of films 00–03 pass every measurement the agents can make. A person hasn't yet judged the final mixes by ear.

## Done recently

- [x] **Genre-true soundtracks for all 28 swatches**, on a new music engine: 77 synthesised instruments, a pattern language, stereo and reverb buses ([#13](https://github.com/ZLHad/OpenVideoHarness/pull/13)), plucked strings as physical models ([#20](https://github.com/ZLHad/OpenVideoHarness/pull/20)), motifs and dynamics ([#24](https://github.com/ZLHad/OpenVideoHarness/pull/24)), and the re-scored, re-rendered swatches ([#31](https://github.com/ZLHad/OpenVideoHarness/pull/31)).
- [x] **Sound for showcase films 00–03**: scores, sound effects, and Chinese and English narration for 02 and 03 ([#32](https://github.com/ZLHad/OpenVideoHarness/pull/32)).
- [x] **Mix profiles and the mix report** ([#21](https://github.com/ZLHad/OpenVideoHarness/pull/21)): the level hierarchy between voice, music and effects, and a harder cue check.
- [x] **Director mode and decision-first review pages** ([#19](https://github.com/ZLHad/OpenVideoHarness/pull/19)), and the pictures to decide from: storyboard pages, a rhythm map, style comparison, cover preview, a piano roll ([#25](https://github.com/ZLHad/OpenVideoHarness/pull/25)).
- [x] **Shot recipes**: 24 recipes, three pacing skeletons, `bin/vh recipes` ([#27](https://github.com/ZLHad/OpenVideoHarness/pull/27)).
- [x] **Three new playbook docs** (narrative, hooks and packaging, composition; [#23](https://github.com/ZLHad/OpenVideoHarness/pull/23)). The playbook now runs 00–11.
- [x] **Type 09, editing your own footage** (experimental; [#30](https://github.com/ZLHad/OpenVideoHarness/pull/30)), **the Blender guide** (experimental; [#29](https://github.com/ZLHad/OpenVideoHarness/pull/29)) and **generated clips reorganised by task** ([#26](https://github.com/ZLHad/OpenVideoHarness/pull/26)).
- [x] **Research on similar projects** (agent video production, editing tools, sound studios): done on 2026-09-30. Its findings have been landing as small PRs; type 09 was written from it.
- [x] **Install docs**: what gets downloaded and how much, mirror settings for mainland China ([#22](https://github.com/ZLHad/OpenVideoHarness/pull/22)).
- [x] **Research notes**: five lab notes on things measured along the way ([#33](https://github.com/ZLHad/OpenVideoHarness/pull/33)).
- [x] **Swatch renders are byte-identical** again ([#17](https://github.com/ZLHad/OpenVideoHarness/pull/17)).
- [x] **ElevenLabs word timing** ([#7](https://github.com/ZLHad/OpenVideoHarness/pull/7)): per-character timestamps are grouped into words, the same units `--align gemini` produces. Not yet tested against the live API.
- [x] **Fixes from a second review** of everything merged since v0.2.0 ([#14](https://github.com/ZLHad/OpenVideoHarness/pull/14), [#15](https://github.com/ZLHad/OpenVideoHarness/pull/15)).
- [x] **A one-picture overview in the README** ([#12](https://github.com/ZLHad/OpenVideoHarness/pull/12)).
- [x] **This wiki**, refreshed on 2026-10-01 to match `main`.

## Next: v0.3

- [ ] A release that carries what has piled up on `main` since v0.2.1: the CHANGELOG's Unreleased section is long.
- [ ] Every swatch reaches all 7 review scores ≥ 8 (today none does; see [Style Library](Style-Library#honest-status)).
- [x] Tagged releases: [v0.1.0, v0.2.0 and v0.2.1](https://github.com/ZLHad/OpenVideoHarness/releases) are published. `v*` tags are protected by two rulesets: only admins create them, and nobody can move or delete them ([CONTRIBUTING.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/CONTRIBUTING.md)).
- [ ] 9:16 variants of the showcase films.
- [ ] A Chinese-narration variant of the intro film.
- [ ] The tools type 09's docs describe but that don't exist yet: a gap probe, seam metrics, an edit-list compiler.
- [ ] A type doc for 3D and shader films. Today they follow the promo type plus playbook/08, and the experimental Blender guide covers path-traced shots; the README roadmap calls this type 10.
- [ ] Linux install polish. CI covers Ubuntu and a first round of fixes is in; the install has been tried on Ubuntu 24.04 only.
- [ ] Community style submissions: a submission template and a review process.

## Later: ideas

- More engines and video types as the community asks for them. Editing your own footage is already started as type 09.
- A tempo map for `bin/vh music` (ritardando, accelerando).
- A hosted screening page for the samples.
- Packaging the whole workbench as an installable skill or plugin. Today's skill is a thin pointer that installs the repo on first use.
- Languages beyond Chinese and English.
- Two more items from the README roadmap: word-by-word highlighted subtitles (per-word timing already lands in `captions.json` when you use `--align gemini`), and English versions of the workflow docs.

## How to help

Pick an item, say so in an issue so work isn't duplicated, and follow [Contributing](Contributing).
