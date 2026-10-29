**English** · [中文](参与贡献)

Thanks for helping. [CONTRIBUTING.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/CONTRIBUTING.md) (in Chinese) is the authority; this page is the short version. The same rules apply to people and to coding agents, with a few extra ones for agents.

## Two kinds of contribution

- **Using the harness**, that is, making videos. Your projects live in `projects/` and are never committed. What you can give back: a finished film for `showcase/`, a breakdown for `cases/`, a shot recipe for `recipes/`, a general lesson for `playbook/` or a type doc's checks.
- **Changing the harness**: `bin/vh`, `tools/`, engines, docs, styles. That goes through a pull request.

## The workflow

1. **Branch.** One topic per branch and per PR. People name branches `<name>/<topic>`; agents use `claude/<topic>` or `codex/<topic>`. Nobody pushes to `main`, the repository owner included; the `main-via-pr` ruleset enforces it.
2. **Check before you push.** `tools/ci.sh --committed` checks your committed HEAD in a clean checkout, exactly what CI will see (changes you haven't committed don't count). On a Mac, `VH_BASH=/bin/bash tools/ci.sh` also runs the checks under the system bash 3.2. What the checks catch is in the table below.
3. **Open a draft PR.** Say what changed, why, and how you verified it. For a bug fix, reproduce it first and show before and after.
4. **Merge.** After a person has looked, the draft becomes a ready PR and is squash-merged once both CI checks (Linux, macOS) pass, the branch is up to date with `main`, and review threads are resolved. The branch is deleted after the merge. Auto-merge can do the waiting.
5. **Don't rewrite pushed history.** No rebase, amend or force-push on a branch you've pushed; merge `main` into your branch instead. The one exception: after your PR is merged, a branch you want to keep using is restarted from the latest `main` and pushed with `--force-with-lease`.

Along the way:
- For anything users will notice, add a line under **Unreleased** in `CHANGELOG.md`.
- If you edit `CLAUDE.md` or `tools/commands.json`, run `bin/vh sync-agents`: it rewrites the command line in `CLAUDE.md` from the command table and regenerates `AGENTS.md`; CI checks that they match.
- Never commit API keys, `LOCAL.md`, `projects/` or render output. If a test re-rendered a tracked swatch in `styles/<slug>/media/`, restore it before pushing. Videos stay out of git too (the style swatches' `swatch.mp4` excepted): CI rejects video files and anything over 8 MB.
- If you change the code sketch of a recipe, re-render its contact sheet with `bin/vh recipes sample <id> --draft`: `bin/vh recipes check`, which CI also runs, wants every recipe with a sketch to carry a sheet whose `sketch_sha` matches the sketch.
- Before writing "everything else is fine" in a PR description, run every subcommand the change touches, and for a wording-only change read each sentence for a change in behaviour.

Agents also follow a few stricter rules: they push only their own branch, never delete branches or touch tags, always open drafts, and merge only when a person explicitly asks. If the person says "merge once the checks pass", the agent reviews the diff, turns the draft into a ready PR and may turn on auto-merge (squash), so GitHub merges when the required checks pass. The ruleset lets repository admins "bypass rules and merge" in a PR; that switch is for people only.

## What the checks catch

`tools/ci.sh` is the script CI runs, and it takes a few seconds. Without shellcheck and pyflakes on your machine those two checks are skipped locally but still run in CI; with `uv` you can run them without installing (CONTRIBUTING.md has the command). Each group of checks answers a kind of problem found in an earlier review:

| Check | What it guards against |
|---|---|
| shell syntax, shellcheck | syntax errors, unquoted variables, ffmpeg swallowing stdin inside a `while read` loop |
| commands that exist on one platform only | `sed -i ''`, `stat -f`, `md5 -q` (macOS only: on Linux they break swatch rendering and project creation) and `stat -c`, `readlink -f`, `grep -P` (Linux only) |
| Python and JS syntax, pyflakes | syntax errors, undefined names |
| docs and the command line agree | the command table `tools/commands.json`, the command line in `CLAUDE.md` and the commands `bin/vh` really dispatches disagree; an entry missing its sentence, stage or usage; a doc naming a `bin/vh` subcommand that doesn't exist; `AGENTS.md` out of sync |
| the outside-module table | `tools/modules.json` naming a command or adapter file that doesn't exist, or a field it doesn't know; a probe that isn't https or puts a key in a URL; the pinned HyperFrames version differing between `bin/vh`, `styles/_swatch/package.json` and the table; `bin/vh doctor` printing a key's value |
| numbers and links in the READMEs and the homepage | counts (commands, styles, recipes …) that don't match the repo (`python3 tools/readme.py` lists the current ones); links or images pointing at files that don't exist, `#anchors` that aren't headings of that page; the two READMEs with different section counts or linked files; the homepage's style list not matching the repo's styles, a text on it written in only one language, or the page loading fonts, scripts or images from another site |
| `bin/vh` smoke tests | a mistyped command still exiting 0; `--effort` or `--style` not written into the project; the subtitle language guessed from the folder name; audio cut short when it is shorter than the picture; a wrong gif output name |

CI also prints a reading-load table (`tools/readpath.py`): how much an agent reads before starting each kind of film. It doesn't fail on the numbers, only if a file or section it counts has gone missing.

## Adding a command, a module or a doc

- **A command.** Every `bin/vh` command is registered in `tools/commands.json`: name, one sentence, when to use it, what it reads and writes, which stage (0–9) of the table in playbook/01 it belongs to, usage and subcommands. `bin/vh -h`, `bin/vh <command> -h`, `bin/vh commands` and the command line in `CLAUDE.md` are generated from it. To add one, add a branch to the dispatch at the end of `bin/vh`, add its entry to the table and run `bin/vh sync-agents`; CI checks that the three agree. New commands come in groups with subcommands (like `assets add|list|check`) rather than as new top-level verbs, their parameters are described only in `-h` and `--json`, and new state goes into machine-readable files (JSON, or JSONL for appended records), not new markdown. A new kind of problem reported by `bin/vh check` gets one or two ways out in `tools/remedies.json`.
- **A command that goes online.** Downloading footage, calling a generation service or reading platform data must be testable without a network or a bill: a recorded response, and an `--offline <folder>` mode that answers from it. CI tests only the parsing, the ledger entries and the licence classification; live services are probed by `bin/vh doctor --probe`. A paid call is wrapped in the budget check, which refuses it when there is no budget or the call would go over.
- **An outside module.** Something others maintain and we only call (a program, an npm or Python package, a model, an online service, an agent) is registered in `tools/modules.json` in the first PR that has a command use it: what it is for, its version (pinned, minimum or tested), its licence and what it needs. `bin/vh doctor` reports from that table.
- **A doc.** Only four things change how every film is made: the docs the agent must read, the fields a template requires, the shape of the process (where it stops, what it hands over) and the scoring rubric. Change one on its own and say why. Recipes, styles, cases and tool defaults are cards that only matter when used, and adding more is cheap.

## Releases and tags

Version tags (`v*`) are protected by two rulesets: creating one is limited to repository admins, and nobody can move or delete one afterwards, admins and their agents included. The tagged releases are v0.1.0, v0.2.0 and v0.2.1; everything since is under **Unreleased** in `CHANGELOG.md`. A new version is cut by the maintainer: Unreleased becomes `## vX.Y.Z — date` in a pull request, and after the merge the maintainer creates the Release on that commit. A wrong tag is fixed with a new patch version, not by moving it. The `media` release is not a version: it holds the showcase and gallery videos, and its tag doesn't move either.

## Proposing a style

Follow the six steps in [styles/README.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/styles/README.md) ("加一个新风格"): break down 1–3 works with [playbook/07](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/07-reverse-engineer.md); write `STYLE.md` (from `_TEMPLATE.md`) and `tokens.json`; write `swatch.js` from the demo (or a Blender scene, `swatch.py`, when the style needs path-traced light and real depth of field; `tabletop-miniature` is the example), plus `score.json` for sound; iterate with `bin/vh style <slug> --draft --hud`, then render with `bin/vh style <slug>`; run `bin/vh style check <slug>`; rebuild the gallery with `bin/vh style gallery --readme` and add a row to the table. The style count then changes in several places (`styles/README.md`, both READMEs, the homepage's style list and its thumbnail, `docs/assets/overview.*.svg`): `python3 tools/readme.py` lists the current numbers and CI says which line is off. The gallery videos stay out of git: the maintainer uploads a new `styles-gallery-vN.mp4` to the `media` release, and your pull request updates `tools/media.txt` and the links. Keep to the library's rules: learn the grammar without copying works, treat cultural subjects accurately, use local fonts only. Write the preset as a reference a concept can borrow from, not as a template. A `.py` that imports bpy carries a GPL-3.0-or-later SPDX header; CI checks the header and runs on every Blender scene the same static scan the renderer runs before Blender starts. A lighter template and review process for community styles is planned for v0.3 ([Roadmap](Roadmap)).

## Proposing a shot recipe

A recipe says how one shot or seam moves: phases in frames, a parameter table with the critical values marked, pitfalls, the frames to check, and a canvas sketch that a style's tokens can skin. Copy [recipes/_TEMPLATE.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/recipes/_TEMPLATE.md), fill it in, add it to the index in [recipes/README.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/recipes/README.md) (`bin/vh recipes list --md` prints index rows) and run `bin/vh recipes check`; CI runs it too. If the recipe has a sketch, render its contact sheet with `bin/vh recipes sample <id> --draft` (it needs the swatch renderer: `npm ci` in `styles/_swatch`, plus ffmpeg, uv and Chrome; `bin/vh doctor` says which is missing). Mark the status honestly: a recipe is `battle-tested` only when a film made in this repo used it and a person judged the result. If you adapt someone else's recipe, name the source, say what you changed, and keep their licence notice (the Apache-2.0 ones are listed in [recipes/NOTICE.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/recipes/NOTICE.md)).

## Proposing a case study

Break the film down with [playbook/07-reverse-engineer.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/07-reverse-engineer.md): get frames, take it apart layer by layer, reverse-engineer the brief, and write it up like the existing cases (what it did, how it was made, why it works, what to borrow). Add it as a file in `cases/` and a row in [cases/README.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/README.md); the case count in the READMEs is checked by `python3 tools/readme.py`. Respect the platform's terms and the film's copyright when you grab frames: the breakdown is for learning, so don't republish the original's frames. Note the source's license.

## Sharing a film

Add a folder to `showcase/`, named like the existing ones, with `BRIEF.md`, `STORYBOARD.md`, `NOTES.md`, `LESSONS.md`, the source and a README in the same shape as the others. The video goes into the `media` release rather than git. Uploading to that release is the maintainer's job, so say in the pull request that you have a video to add; the PR registers the file's path, name and sha256 in `tools/media.txt`, and `tools/fetch_media.sh` downloads from that list. A short clip for a README player goes in as a GitHub attachment link instead (under 10 MB each). When a video is replaced, it gets a new file name and the old one stays until the change is merged. The showcase count in the READMEs changes too (`python3 tools/readme.py`).

## Ideas for a first contribution

These aren't filed as issues yet; open one before you start so work isn't duplicated.
- Cut a real talking-head film with the experimental [type 09](Video-Types), import the result into an editor, and say where its thresholds and rules were wrong: it has only been calibrated on synthetic material.
- Run the smoke-test items still open in [engines/blender.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/engines/blender.md) and write the results back: EEVEE's memory over a 300-frame command-line render, Cycles determinism on Metal (`-f N` against `-a`, adaptive sampling on and off), OIDN flicker on still areas, rigid-body caches rendered out of order, whether HyperFrames' `<video>` keeps alpha, whether PNG metadata carries fields that change a file's hash, and the guide's own commands on 5.2. Blender 5.2.2 has run the rest.
- Run the `dashscope` or `elevenlabs` voice against the live API and report what breaks (you need your own key).
- Install on your Linux distribution and report or fix the rough edges.
- Translate one workflow doc (a type doc or a playbook page) into English.
- Write a case study of a public film made with code.
- Pick an item from the [Roadmap](Roadmap) and say in an issue that you're taking it.

Questions, bugs and proposals go to [issues](https://github.com/ZLHad/OpenVideoHarness/issues).
