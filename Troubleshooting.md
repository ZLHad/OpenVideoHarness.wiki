**English** · [中文](排错)

Symptom, cause and fix for problems the repo documents. Start with `bin/vh doctor`. If you installed before 2026-09-30, run `git pull` first: several Linux and audio fixes are on `main` but not yet in a tagged release.

## Install and setup

| Symptom | Cause | Fix |
|---|---|---|
| `install.sh` stops with "✗ node is required" (or ffmpeg, or git) | a prerequisite is missing | Install git, Node.js ≥ 22 and FFmpeg, then re-run |
| The installer prints `skip <repo> (clone failed)` | an upstream reference repo was unreachable; it is skipped rather than aborting the install | Re-run `references/fetch.sh` later, or `references/fetch.sh <dir>` for a single repo |
| `npm ci` in `styles/_swatch` fails on `registry.npmmirror.com` | an older lockfile pinned that mirror | `git pull` (fixed), then `cd styles/_swatch && npm ci` |
| `doctor` shows "✗ chrome" | no Chrome or Chromium found | macOS: install Google Chrome. Linux: `sudo apt install chromium` or `npx playwright install chromium`. Or set `CHROME_PATH` |
| `doctor` shows "! no WebGL with the GPU flags" | headless Chrome has no usable GPU | Render with `node render.mjs --soft-gl` (software WebGL). If doctor reports no WebGL with `--soft-gl` either, WebGL scenes won't render on that machine |
| `doctor` shows "! AGENTS.md out of sync" | `CLAUDE.md` changed without regenerating `AGENTS.md` | `bin/vh sync-agents` |
| Asking for a video in another folder doesn't reach the harness | the agent hasn't reloaded its skills | Restart Claude Code or Codex after `bin/vh install-skill` |
| Linux: `bin/vh new … --effort studio` still writes `standard`; swatch renders die after rendering; the determinism check fails on `md5` | older versions used macOS-only `sed -i ''`, `stat -f` and `md5 -q` | `git pull`: fixed on `main` |

## Rendering

| Symptom | Cause | Fix |
|---|---|---|
| A HyperFrames render hangs with an empty log and no error | a CDN import (GSAP, three.js) with no network when the page loads | Install dependencies into the project (`npm i -D --save-exact`) and point the script tag or importmap at `node_modules`. `bin/vh hf-init` does this for GSAP and warns about other CDN links. Wrap long renders in a watchdog |
| `bin/vh new` prints "hyperframes init failed (offline?)" | the scaffold is fetched with npx | When online, re-run `bin/vh hf-init <project>` with `portrait`, `landscape` or `square` |
| HyperFrames skills appear in `~/.claude/skills` | its `init` and `skills update` install globally | `export HYPERFRAMES_SKIP_SKILLS=1` before any `npx hyperframes` command, and never run `npx hyperframes skills update`. `bin/vh hf-init` sets it for you |
| Every HyperFrames render is suddenly about 3× slower | HyperFrames switched this machine to a slower capture path | Set `HF_DE_PARALLEL_ROUTER=true` |
| A stretch of frames is stuck on the t=0 picture, yet the render "succeeded" | an exception inside `renderAt`, e.g. a `const` read before it is declared | Compare every frame with frame 0 (PSNR), or keep a time readout on screen in drafts; fix the exception |
| The first 1–2 frames of each worker's chunk are empty | frames captured before an async build finished | Register a ready promise synchronously in a classic `<script>` and resolve it after the first frame is drawn |
| Three.js video screens render black | the `VideoTexture` isn't updated | Set `texture.needsUpdate = true` every frame; seek the video by t and wait for the seek |
| Text goes soft after a camera push-in | `will-change: transform` rasterized it at the small size | Remove `will-change` from elements that get zoomed, or lay them out at the zoomed size |
| Monospace text renders proportional in the MP4, though snapshots looked right | `ui-monospace, monospace` passes lint but not the renderer | Declare the font with `@font-face` and `src: local("SF Mono"), local("Menlo")`; judge fonts on rendered frames |
| The picture is cut short, or the last frames go missing, when adding audio | ffmpeg's `-shortest` | Mux with `bin/vh mux`, which pads or trims the audio to the video |
| You review an old render by mistake | a stale output file | Delete old outputs before rendering, or check the file's modification time |
| `bin/vh check` flags black, frozen or silent stretches | dark backgrounds, deliberate holds and silent films trigger it by design | Look at each hit and decide |

## Determinism

| Symptom | Cause | Fix |
|---|---|---|
| The same frame differs between runs | `Math.random()`, `Date.now()`, CSS transitions or `@keyframes`, or state carried between frames | Use a seeded `hash(i)` and compute everything from t |
| With `--soft-gl`, frames differ on every launch (about 39 dB) | Chrome's canvas readback noise | Fixed on `main`; run `git pull` |
| Two renders compared as MP4s look non-deterministic (about 42 dB) | x264 amplifies tiny GPU rasterization differences | Compare lossless PNG frames: pixel-identical, or ≥ 45 dB PSNR with no visible difference, passes |
| Still objects jitter in a hand-drawn scene | a moving object shifted the shared random stream | Give each element its own `boilSeed()` |

## Fonts

| Symptom | Cause | Fix |
|---|---|---|
| Chinese characters on a canvas are missing or in a system font, although `document.fonts.ready` resolved | CJK web fonts arrive as subsets, fetched only when a character is first drawn | Call `document.fonts.load(…)` once per weight with every character the film uses, and fail loudly on a rejection, an empty result or a timeout |
| The first frame uses a fallback font and the layout jumps | the frame was captured before web fonts loaded | `await document.fonts.ready` before the first capture |
| HyperFrames lint rejects a Chinese font | Noto Sans SC isn't in its automatic font list | Add a Google Fonts `<link>`, or put the font file in `assets/` with an `@font-face` rule |

## Voice and mix

| Symptom | Cause | Fix |
|---|---|---|
| A short English line from `qwen` mumbles on for seconds | Qwen3-TTS 0.6B run-on, worst with the Ryan voice | Aiden is now the default. Add `--align gemini` to flag such lines, then re-run them, use a 1.7B model (`QWEN_TTS_MODEL`) or `gemini` |
| `say` or `qwen` fails on Linux | `say` is macOS-only; `qwen` needs Apple Silicon | Use `edge` or a cloud provider |
| `--align gemini` pauses for about a minute, then carries on | Gemini Tier 1 allows 10 transcriptions a minute (HTTP 429) | Nothing to do: it waits as the API asks and retries up to 5 times. A 429 asking for more than 90 s is a daily quota and fails at once |
| "set GEMINI_API_KEY" | the key isn't in the environment | `export GEMINI_API_KEY=…` in your shell, never in a file in the repo |
| `bin/vh tts <p> --provider edge` fails with "No such file or directory: 'edge-tts'" | older `bin/vh` chose dependencies only from the positional provider | `git pull` (fixed), or write the provider positionally: `bin/vh tts <p> edge` |
| `bin/vh qa` fails on digital silence mid-film | a dramatic stop made of true silence | Keep a bed (sub or pad), close the filter, drop the drums, swell into the next hit |
| `bin/vh qa` reports pumping, or the music drops out between lines | the ducker keyed on every SFX, or a high `duck_ratio` | Use the defaults (`duck=voice`, `duck_ratio=1.6`); with `duck=on` keep the ratio at 2–3. Pass `--voice voiceover.wav` to `qa` so the designed dip under narration isn't counted |
| `bin/vh qa` lists clicks | a machine can't tell a designed sharp attack from a fault | These are warnings: listen to the 10 worst by ear |
| `bin/vh mix` reports many limiter peaks | SFX or voice peaks are too hot | Lower `sfx_db` instead of leaning on the limiter |

Not listed here? Open an [issue](https://github.com/ZLHad/OpenVideoHarness/issues) with the command, its output and the result of `bin/vh doctor`.
