**English** · [中文](路线图)

> This is the maintainer's plan (@ZLHad) as of **2026-10-01**. It changes as work lands, and this page is edited to match. To suggest a change, open an [issue](https://github.com/ZLHad/OpenVideoHarness/issues). "Later" items are ideas, not promises.

What already works is on [Project Status](Project-Status); what changed in each version is in the [CHANGELOG](https://github.com/ZLHad/OpenVideoHarness/blob/main/CHANGELOG.md).

## Now: in progress

- [ ] **Genre-true soundtracks for all 28 swatches.** Every swatch already has a code-composed score. The aim is music that clearly belongs to its style, through an extended music engine with new instruments and a pattern language: 77 synthesised instruments in [PR #13](https://github.com/ZLHad/OpenVideoHarness/pull/13), and the 28 swatches are being re-scored on it.
- [ ] **Narration and music for showcase films 00–03**, which are silent today.
- [ ] **A README gallery of playable samples.** One sample per row: the video, a short note, the prompt that made it, and the suggested workflow.
- [x] **Research on similar projects** (agent video production, editing tools, sound studios): done on 2026-09-30. Its findings will land as small PRs.
- [x] **ElevenLabs word timing** ([PR #7](https://github.com/ZLHad/OpenVideoHarness/pull/7), merged): ElevenLabs' per-character timestamps are grouped into words, the same units `--align gemini` produces. Not yet tested against the live API.
- [ ] **Fixes from a second review** of everything merged since v0.2.0: [PR #14](https://github.com/ZLHad/OpenVideoHarness/pull/14) (narration: keep the take when alignment fails, `--resume`) and [PR #15](https://github.com/ZLHad/OpenVideoHarness/pull/15) (tools and docs).
- [x] **A one-picture overview in the README** ([PR #12](https://github.com/ZLHad/OpenVideoHarness/pull/12)).
- [x] **This wiki.**

## Next: v0.3

- [ ] Every swatch reaches all 7 review scores ≥ 8 (today none does; see [Style Library](Style-Library#honest-status)).
- [x] Tagged releases: [v0.1.0, v0.2.0 and v0.2.1](https://github.com/ZLHad/OpenVideoHarness/releases) are published. `v*` tags are protected by two rulesets: only admins create them, and nobody can move or delete them ([CONTRIBUTING.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/CONTRIBUTING.md)).
- [ ] 9:16 variants of the showcase films.
- [ ] A Chinese-narration variant of the intro film.
- [ ] A type doc for 3D and shader films. Today they follow the promo type plus playbook/08; the README roadmap calls this type 10.
- [ ] Linux install polish.
- [ ] Community style submissions: a submission template and a review process.

## Later: ideas

- More engines and video types as the community asks for them. One is already on the README roadmap: editing and talking-head videos (cutting existing footage, adding subtitles and B-roll).
- A hosted screening page for the samples.
- Packaging the whole workbench as an installable skill or plugin. Today's skill is a thin pointer that installs the repo on first use.
- Languages beyond Chinese and English.
- Two more items from the README roadmap: word-by-word highlighted subtitles (per-word timing already lands in `captions.json` when you use `--align gemini`), and English versions of the workflow docs.

## How to help

Pick an item, say so in an issue so work isn't duplicated, and follow [Contributing](Contributing).
