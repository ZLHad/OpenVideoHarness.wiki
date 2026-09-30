**English** · [中文](参与贡献)

Thanks for helping. [CONTRIBUTING.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/CONTRIBUTING.md) (in Chinese) is the authority; this page is the short version. The same rules apply to people and to coding agents, with a few extra ones for agents.

## Two kinds of contribution

- **Using the harness**, that is, making videos. Your projects live in `projects/` and are never committed. What you can give back: a finished film for `showcase/`, a breakdown for `cases/`, a general lesson for `playbook/` or a type doc's checks.
- **Changing the harness**: `bin/vh`, `tools/`, engines, docs, styles. That goes through a pull request.

## The workflow

1. **Branch.** One topic per branch and per PR. People name branches `<name>/<topic>`; agents use `claude/<topic>` or `codex/<topic>`. Nobody pushes to `main`, the maintainer included; the `main-via-pr` ruleset enforces it.
2. **Check before you push.** `tools/ci.sh --committed` checks your committed HEAD in a clean checkout, exactly what CI will see. On a Mac, `VH_BASH=/bin/bash tools/ci.sh` also runs the checks under the system bash 3.2.
3. **Open a draft PR.** Say what changed, why, and how you verified it. For a bug fix, reproduce it first and show before and after.
4. **Merge.** After a person has looked, the draft becomes a ready PR and is squash-merged once both CI checks (Linux, macOS) pass, the branch is up to date with `main`, and review threads are resolved. Auto-merge can do the waiting.
5. **Don't rewrite pushed history.** No rebase, amend or force-push on a branch you've pushed; merge `main` into your branch instead.

Along the way:
- For anything users will notice, add a line under **Unreleased** in `CHANGELOG.md`.
- If you edit `CLAUDE.md`, run `bin/vh sync-agents` to regenerate `AGENTS.md`; CI checks that the two match.
- Never commit API keys, `LOCAL.md`, `projects/` or render output. If a test re-rendered a tracked swatch in `styles/<slug>/media/`, restore it before pushing.

Agents also follow a few stricter rules: they push only their own branch, never touch tags, always open drafts, and merge only when a person explicitly asks.

## Proposing a style

Follow the six steps in [styles/README.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/styles/README.md) ("加一个新风格"): break down 1–3 works with [playbook/07](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/07-reverse-engineer.md); write `STYLE.md` (from `_TEMPLATE.md`) and `tokens.json`; write `swatch.js` from the demo, plus `score.json` for sound; iterate with `bin/vh style <slug> --draft --hud`, then render with `bin/vh style <slug>`; run `bin/vh style check <slug>`; rebuild the gallery with `bin/vh style gallery --mp4` and add a row to the table. Keep to the library's rules: learn the grammar without copying works, treat cultural subjects accurately, use local fonts only. A lighter template and review process for community styles is planned for v0.3 ([Roadmap](Roadmap)).

## Proposing a case study

Break the film down with [playbook/07-reverse-engineer.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/07-reverse-engineer.md): get frames, take it apart layer by layer, reverse-engineer the brief, and write it up like the existing cases (what it did, how it was made, why it works, what to borrow). Add it as a file in `cases/` and a row in [cases/README.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/README.md). Respect the platform's terms and the film's copyright when you grab frames: the breakdown is for learning, so don't republish the original's frames. Note the source's license.

## Sharing a film

Add a folder to `showcase/`, named like the existing ones, with `BRIEF.md`, `STORYBOARD.md`, `NOTES.md`, `LESSONS.md`, the source, `media/final.mp4`, a preview made with `bin/vh gif`, and a README in the same shape as the others.

## Ideas for a first contribution

These aren't filed as issues yet; open one before you start so work isn't duplicated.
- Run the `dashscope` or `elevenlabs` voice against the live API and report what breaks (you need your own key).
- Install on your Linux distribution and report or fix the rough edges.
- Translate one workflow doc (a type doc or a playbook page) into English.
- Write a case study of a public film made with code.
- Pick an item from the "已知局限" (known limitations) list in [playbook/04](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/04-audio.md) and propose a fix.

Questions, bugs and proposals go to [issues](https://github.com/ZLHad/OpenVideoHarness/issues).
