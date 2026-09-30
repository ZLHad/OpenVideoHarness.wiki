**English** · [中文](声音与配音)

An agent can't hear, so sound here is built to be computed and measured. Narration and music are made **first**, and their measured timings drive the picture. Every command reads and writes plain files in the project's `audio/` folder; dependencies are fetched per command with `uv`, never installed globally. The full reference is [playbook/04-audio.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/04-audio.md) (in Chinese).

## The chain at a glance

```bash
bin/vh tts projects/<p> qwen Serena zh        # audio/script.txt → voiceover.zh.wav + timeline.zh.json
bin/vh captions projects/<p> zh               # captions.zh / en / bi .srt + captions.json
bin/vh music --example > projects/<p>/audio/score.json                   # a starter score (--example zh: Chinese instruments)
bin/vh music projects/<p>/audio/score.json projects/<p>/audio/music.wav  # + music.beats.json
bin/vh sfx lib projects/<p>/audio/sfx          # write the 15 built-in effects into the project
bin/vh sfx place projects/<p>/audio/events.json projects/<p>/audio/sfx.wav 45 --lib projects/<p>/audio/sfx
bin/vh mix projects/<p>/audio/mix.wav voice=… music=… sfx=…
bin/vh qa projects/<p>/audio/mix.wav projects/<p>/audio/music.beats.json projects/<p>/audio/events.json
bin/vh mux projects/<p>/out/final.mp4 projects/<p>/audio/mix.wav projects/<p>/out/final-av.mp4 \
           projects/<p>/audio/captions.zh.srt projects/<p>/audio/captions.en.srt   # soft subtitle tracks
```

## Voices

| Provider | What it is | Needs | Use it for | Tested |
|---|---|---|---|---|
| `qwen` (default) | Local open-source Qwen3-TTS via mlx-audio. Chinese: Serena, Vivian, Uncle_Fu, Dylan (Beijing), Eric (Sichuan). English: Aiden (default), Ryan | Apple Silicon; about 2 GB download on first use | free, offline narration on a Mac | yes, zh + en |
| `say` | macOS built-in voices | macOS | instant drafts | yes |
| `edge` | Microsoft Edge online voices through the unofficial `edge-tts` | network | free narration away from a Mac; may break at any time | yes, English |
| `dashscope` | Qwen3-TTS on Alibaba Cloud Model Studio | `DASHSCOPE_API_KEY` | a cloud voice hosted in China | not yet |
| `elevenlabs` | ElevenLabs multilingual voices | `ELEVENLABS_API_KEY`, a voice id | if you already use ElevenLabs | not yet |
| `gemini`, `gemini-lite` | Google Gemini 3.8 Flash TTS and Flash-Lite TTS; 30 studio voices (default Kore), each speaks Chinese too | `GEMINI_API_KEY`; free and paid tiers | expressive narration, per-line direction, two-speaker dialogue; `gemini-lite` for bulk single-voice narration | `gemini`: yes, zh + en |

**Known issue:** the default Qwen3-TTS 0.6B model sometimes keeps mumbling after a short English line. Check every take with `--align gemini` (below), or at least look at the durations in `timeline.<lang>.json`; re-run a flagged line, switch to a 1.7B model (`QWEN_TTS_MODEL`), or use `gemini`. Aiden became the default English voice because Ryan went wrong far more often.

Gemini audio carries an inaudible SynthID watermark: note AI narration in `NOTES.md` and label it where a platform requires it. The free tier's content may be used to improve Google's products. Prices and limits are in playbook/04.

## Writing the script

`audio/script.txt` holds one line per caption:

```text
@hook [like sharing an amazing find with a friend, quick, rising at the end] 一句话，能做出一支片子吗？ || One sentence. Can it make a film?
@yes:downbeat [land the answer, short and bright] 能！ || It can.
```

- `中文 || English` keeps both languages. `--lang` picks the side that is spoken; both sides go into the timeline for captions. A script with no Chinese is spoken in English.
- `@id` names a line. `[direction]` directs that line only and never reaches the captions; the overall tone is the fifth argument of `bin/vh tts` (`--instruct`).
- Tags like `<short pause>`, `<breath>` and `<laugh>` are performed by `gemini` only and removed everywhere else, captions included.
- Who follows directions: `gemini` best; local `qwen` only with a 1.7B instruct model; `say` and `edge` just read.
- Default delivery per video type (a knowledge short: curious, keywords stressed, 4.5–5.5 Chinese characters a second) is tabled in playbook/04.

## Riding the beat

Narration for motion pieces, launch films, MVs and memes rides the music:

```bash
bin/vh tts projects/<p> gemini Kore zh --beats projects/<p>/audio/music.beats.json --snap beat
```

Each line starts on the next grid point (`--snap beat|half|downbeat`; `--lead` sets the earliest start), and `@id:downbeat` pins one line, say the answer on the drop. The loop: sketch the score, snap the narration, read where each line landed in the timeline, adjust section lengths in the score, then build the picture from the timeline. In a live test at 120 BPM the lines landed at exactly 0.50, 4.00, 5.00 and 10.00 s.

## Word timing and script check: `--align gemini`

This works with any provider. Each line is transcribed by `gemini-3.5-transcribe` for word timestamps and compared with the script. A line is flagged when similarity falls below `--min-sim` (default 0.85) or there is more than 1 s of sound before the first word or after the last, which catches the Qwen run-on and skipped words. Timestamps come in 0.1 s steps. Gemini's Tier 1 allows 10 transcriptions a minute: on a 429 the tool waits as long as the API asks and retries, while a 429 that asks for more than 90 s (a daily quota) fails at once.

## Dialogue and joined takes

```text
@speakers A=Kore B=Puck
@q1 A: [curious] 你猜这支片子手写了几行代码？ || Guess how many lines of this film were written by hand?
@a1 B: [lower, teasing] 一行都没有。 |嗯？| 全是它自己写的。 || Not a single one. |huh?| It wrote all of them.
```

Only labels declared in `@speakers` count as speakers. `|嗯？|` is the other speaker's backchannel, voiced only in a Gemini dialogue. A Gemini dialogue goes out as one conversational request per block (at most 2 speakers, library voices). `--join block|all` does the same for narration: the delivery flows across lines, but a line inside a block can't be re-run or beat-snapped on its own.

## Captions

`bin/vh captions <project> [zh|en] [zh-max]` writes `captions.zh.srt`, `captions.en.srt`, a two-line `captions.bi.srt`, and `captions.json` for engines. For vertical video pass `11` as `zh-max` (at most 11 Chinese characters per line). With word timings, `captions.json` also holds per-word times, and `captions.<lang>.lines.srt` shows each wrapped line when its first word is spoken. Burn captions into the picture (drawn from `captions.json`, still a pure function of t), or add them as switchable tracks with `bin/vh mux`.

## Music

`bin/vh music score.json music.wav` renders a score written in JSON: tempo, key and mode; sections with chords, layers (kick, clap, hats, bass, pad, arp, lead, plus bell, zheng, dizi and taiko for Chinese colour) and energy; section effects `riser`, `impact`, `fill` and `bend`; and `meters` for changes of time signature. The same score always gives the same audio, and `music.beats.json` lists the exact sections, beats, downbeats and hits for the picture to land on. Choose tempos where one beat is a whole number of frames (at 30 fps: 90, 100, 112.5, 120, 150 or 180 BPM).

Sources, in order: a track you own or licensed (`bin/vh beats` finds its beats, hits, kicks and snares); a local music model you have checked actually runs; code composition. Don't download background music of unknown origin or lift music from a reference video. Songs with vocals come from a service such as Suno; ElevenLabs Music and local song models are reserved interfaces.

A richer instrument engine for `bin/vh music` is in review ([PR #13](https://github.com/ZLHad/OpenVideoHarness/pull/13); see the [Roadmap](Roadmap)).

## Sound effects

`audio/events.json` lists `{t, sfx, gain_db, pan, dist}`, and `bin/vh sfx place` positions each sound so it lands on the action's frame. The 15 built-in effects are original and synthesized in code: click, tick, pop, toggle, typing, whoosh, swish_rev, riser, impact, boom, ding, success, error, glitch, shutter. Work out `pan` from the picture, `pan = 2·x / width − 1`, scaled by 0.7–0.8. Licensed recordings come first; log their source and license in `NOTES.md`.

## Mix

`bin/vh mix` combines voice, music and SFX into one stereo track at −14 LUFS (true peak −1.5 dBTP). It applies a single static gain so a cinematic score keeps its dynamics, and adds a true-peak limiter only when needed.
- Default `duck=voice`: the music makes way under narration. With no voice bus the default is `duck=off`.
- Default `duck_ratio=1.6`. In a listening test with 0.25 s pauses between lines, ratios of 6 and 3 made the music drop out between lines; 1.6 didn't, and sounded best.
- In motion pieces the music carries the rhythm: duck lightly (`music_db=-5 duck=voice` with `duck_ratio` at 1.5–2) or not at all.
- `duck=on` also lets SFX push the music down; keep the ratio at 2–3 or the music pumps on every hit.

## QA

`bin/vh qa <mix> [beats.json] [events.json]` runs on the **final** mix and exits 1 on failure:
- **digital silence**: every channel below −60 dBFS for 20 ms or more, anywhere mid-film;
- **dropouts**: 0.1 s windows 12 dB below their section's median;
- **pumping**: dips over 4 dB lasting 60 ms or more (pass `--voice voiceover.wav` so the designed dip under narration doesn't count);
- **clicks**: a warning only; listen to the 10 worst by ear;
- **cue check**: every beat-map hit and SFX event must have an onset within one frame.

A dramatic stop is a held breath: keep a low bed, close the filter, drop the drums, swell into the next hit.

## Keys

API keys live only in environment variables: `GEMINI_API_KEY`, `ELEVENLABS_API_KEY`, `DASHSCOPE_API_KEY`, and for generative video for example `FAL_KEY`. Nothing is written to the repo, and `LOCAL.md` lists variable names, never values. When a key is missing, the tool tells you which one it needs.
