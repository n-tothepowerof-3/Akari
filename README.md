# Akari

## Akari Home

Akari keeps you company on your Windows desktop. You can chat with her, plan
your week, set limits for distracting sites and take regular breaks.

**[Read the Akari Home guide](home/README.md)** for setup, shortcuts, focus
sessions, voice options and updates. See [what stays on your PC and what goes to
Groq](docs/PRIVACY.md) before you start.

- **Using the ZIP?** Extract it and run `Akari Home.exe`. The ZIP includes
  Python, Kokoro, Whisper and still stickers.
- **Working from this checkout?** Run `python -m home.app` with the project's
  Python 3.12 environment or open `Start Akari Home.bat`. For text-only
  replies, run `python -m home.app --voice none`.
- **Preparing a release?** On the configured Windows build machine, run
  `python -m home.package`. It rebuilds `dist/Akari Home/` and writes
  `dist/Akari Home.zip`. Keep any personal data outside the build folder.
  Share the ZIP, since a used copy can contain a Groq key and chat history.

## Akari on stream

An AI streamer that runs on this laptop with no GPU. It reacts to chat at once (a face plus "Ooh!"), answers in her
own persona, and speaks with a voice whose mouth timings drive the avatar. Two painting skills come from our painter AI:
- **people from words:** `!paint a person with pink hair in a blue shirt` (painted live in the viewer: a plan from
  the words, then the copy painter; RUNBOOK.md);
- **copying your pictures:** the **Picture...** button (Ctrl+O), or drop files into `data/inbox/`. The redraw AI repaints it stroke by stroke, and she tells you her real score.

Two options, side by side (details and honest expectations: [docs/DESIGN.md](docs/DESIGN.md); measured results:
[docs/LOG.md](docs/LOG.md)):
1. **Built on open-source / free parts.** llama.cpp + Qwen2.5-1.5B for the brain; the Live2D model in VTube Studio,
   moved by our own motion director (`avatar/motion.py`); Piper for the voice (Windows' voice as a fallback).
2. **Trained by us.** First step done: our own lip-sync model (sound → mouth shapes), trained on this CPU in minutes
   ([lipsync/RULES.md](lipsync/RULES.md)). Next: a personality fine-tune, our own voice.

## Run it

Use the project Python: `%LOCALAPPDATA%\Programs\Python\Python312\python.exe`, from this folder.

```bash
python vtuber.py
```

- With no model server running, she uses a stand-in brain with a few fixed lines (honest placeholder).
- With VTube Studio's API off, she uses the drawn placeholder face.
- `python vtuber.py --demo 30` sends a few test messages and quits after 30 s.
- **Which voice (2026-11-27):** at home (no `--twitch` / `--youtube`) with at least 3 GB of free memory, she speaks with **GPT-SoVITS**, the voice closest to her Qwen voice (voice/sovits_voice.py). It is slow: about 2 s of work per second of speech, so a 3 s answer waits ~7 s. It also holds ~2 GB of RAM and starts in ~40 s; her mouth then follows the lip-sync model. On a stream, or with less free memory, she uses Kokoro (below), which answers fast. If GPT-SoVITS fails to start, Kokoro takes over and the log says why. The log's "voice choice:" line says which voice she uses and why. She keeps one voice per run: switching between lines would sound like two people. `--voice sovits` or `--voice kokoro` forces one.
- **Her voice:** Kokoro-82M, blend "E" (your pick, 2026-11-21: 30% af_heart + 35% jf_alpha + 35% jf_tebukuro, pitch 1.2, a little slower; voice/kokoro_voice.py). More natural than Piper, but each sentence takes ~2-5 s to make on this laptop, so answers start later; short fixed lines ("Ehehe.") are cached and instant. `--voice amy` (Piper, fast), `--voice kristin`, `--voice windows` (Zira, instant), `--pitch 1.15`. Her mood changes the speed and pitch a little (sad = slower and lower, surprised = faster and higher). `python -m voice.make_samples` puts the same line in every voice and pitch into `data/voice_samples/`.
- **She remembers viewers** between streams (`data/viewers.json`, this laptop only): what they like, their pets, favorite things, what they said last time, how many times they've come. A viewer types `!forget` to be forgotten.
- **Talking as her creator:** the name box starts with your name from `brain/persona.txt` (`creator: N`). With that name (or your microphone, or your own Twitch channel) she knows it's you, and you're always answered first. Type another name to test as a viewer.
- **While she paints** she makes a soft comment or two about what's really on the canvas ("now the red shirt...").
- **Several "hi"s at once** get one greeting ("Hi Kai, Mira and Sam!").
- **Long-term memory** (brain/long_memory.py): she remembers past chat between streams and what N teaches her with `!remember ...`; filtered chats are saved for her to learn from later (RUNBOOK.md, "Her memory and learning").
- **Talks like a person, not a program** (brain/natural.py): answers don't all start with the same "Oh,", assistant phrases and emoji are never said, short chat gets a short answer and "why" gets a longer one, a slow answer gets "Mm, let me think..." instead of silence, and she stops talking when N writes.
- **Busy chat:** she answers what a streamer would (her name, questions, newcomers first) and skips "lol", spam and messages older than 45 s. The log shows what was skipped.
- **Her mouth** follows Piper's own sound timings (exact: lips close on p/b/m), resting in pauses. `--mouth model` uses *our own* lip-sync model instead (option 2), which only hears the sound.
- **She chooses movements herself:** a tag like `[nod]`, `[shake]`, `[tilt]`, `[bounce]`, `[look_away]`, `[look_at_chat]`, `[finger_up]` or `[hand_on_chest]` in her answer (never spoken). `--movement words` lets her words pick them by rules instead (yes -> nod, no -> shake).
- **Check her movements on the real model:** with VTube Studio open (her app closed), `python -m avatar.check_moves` measures how far each chosen movement really moves her head.
- **Check how she talks on the real model:** `python -m brain.check_talk` gives her brain the same 12 chat messages with the old and the new talk rules, side by side (about 8 minutes on a free CPU; answers in `data/talk_check.txt`).
- **Mouth timing:** press **F9** (mouth earlier) or **F10** (later) in her window while she talks; the log says which `--audio-delay` to keep.
- **Her movement** (Live2D only): drifting that never repeats, eye jumps with blinks, nods on stressed syllables, a tilt on questions, a posture per mood, a glance at chat, her own hand gestures. To see it without VTube Studio: `python -m avatar.motion_preview` draws 30 s of it into `data/motion_preview.png`.
- **Mic** switch (Ctrl+M) in the window: she hears you through Windows' offline recognizer (no download; weak, see docs/DESIGN.md).
- **Her window** (ui/look.py): opens maximized; the top bar shows what works (brain, voice, avatar, chat, painting
  viewer: green ok, yellow starting/reconnecting, grey off); the chat is colored by who wrote it, and her notes
  (timings, skipped messages) can be hidden with "Show notes". Keys: Enter send, Esc clear, Ctrl+O picture, Ctrl+M mic.
- **Live chat:** the **Chat...** button (or `--twitch CHANNEL` / `--youtube LINK`) reads your stream's chat. Only the
  channel that streams counts as her creator (N). Read-only: she never writes in chat.
  - **Twitch:** no account. Tried on real Twitch 2026-11-17 (63 messages from 4 live channels in 40 s).
  - **YouTube chat:** needs a free YouTube API key, made once with your Google account: console.cloud.google.com
    -> make a project -> APIs & Services -> Library -> turn on "YouTube Data API v3" -> Credentials -> Create
    credentials -> API key. Paste it in the Chat... window (saved in `data/youtube_key.txt`, not in git, sent only to
    Google). She reads chat every 8 s (Google's free quota: about 4.4 hours of stream a day). NOT tried on real
    YouTube yet; if Google answers "forbidden", reading needs a Google sign-in instead (more setup).

- **Backups** (`backup.py`): her memories and tastes are zipped to `Documents\Akari backups` each time she closes
  (and with the Back up button); `python backup.py --restore` puts one back (RUNBOOK.md, "Back her up").

**Waiting for your OK:** every download and the Kaggle run, with sizes, in [docs/DOWNLOADS.md](docs/DOWNLOADS.md).
- Logs go to `data/app_log.txt`, with how fast she answered each message.

**Her own 3D model:** VRoid -> VRM (`models/akari.vrm`, the white Akari), drawn by her own web stage in an OBS
Browser source (avatar/web_stage.py + avatar/web/, three.js + three-vrm) or shown in VSeeFace (VMC protocol). Her
whole body moves (avatar/body.py: breathing, weight shifts, talking hands, a stance per mood, gestures: wave, cheer,
shrug, bow, point, finger up, hand on chest, stretch). RUNBOOK.md, "Her own 3D model on her own stage".
**Her brain in the cloud:** Groq's free API (brain/cloud.py) with the local model as backup; your own key: `python -m brain.cloud --key gsk_...` (RUNBOOK.md).
**Her dark side:** `--side dark`: the same Akari, cheeky and teasing (brain/persona_dark.txt, brain/sides.py), her black model, her own memory. Sticker prompt: docs/stickers/STICKER_PROMPT.md.

## Set up the Live2D model (once)
1. Install **VTube Studio** from Steam (free) and start it once.
2. Run `python -m avatar.install_vts_model`. It copies `downloads/deepseek-chan/.../DeepSeek` into VTube Studio's model folder, keeping the Chinese file names intact.
3. In VTube Studio, pick DeepSeek-chan, then go to Settings → **Start API (allow plugins)** (port 8001).
4. Run `python vtuber.py` and click **Allow** in VTube Studio's popup (only the first time).

Credits when you stream or post: DeepSeek-chan, illustration & PSD by Kamiya Ryoko (神宫凉子), Live2D rigging by
霓虹猫_NeonNeko. Never re-upload the model files.

## Her brain
Installed (2026-11-12): llama.cpp + Qwen2.5-1.5B. Double-click **`start_brain.bat`**, wait until it says
"listening on http://127.0.0.1:8080" (~30 s the first time), then `python vtuber.py`. Close its window to free the
memory (~1.3 GB). It's slow while other heavy programs run (docs/LOG.md).

Any other local OpenAI-compatible server works too:
- llama.cpp's `llama-server -m MODEL.gguf --port 8080`, then `python vtuber.py`
- Ollama: `python vtuber.py --server http://127.0.0.1:11434 --model NAME`
- LM Studio: `python vtuber.py --server http://127.0.0.1:1234`

Size advice for this laptop is in docs/DESIGN.md, "The brain".

## Check everything
```bash
python run_tests.py
```
One PASS/FAIL line per check: drawing, mouth timings, text cutting, safety, reactions, the brain client (against a
fake model server), the Windows voice, and the VTube Studio connection (against a fake VTube Studio).

## Map
| Folder | What's there |
|---|---|
| `vtuber.py` | the app: window, chat box, threads, painting replay |
| `brain/` | persona (`persona.txt`), instant reactions, safety filter, sentence cutter, stand-in brain, local-model client |
| `voice/` | Windows voice helper (C#, compiled on first use) + the young-voice pitch trick |
| `avatar/` | VTube Studio plugin (`websocket.py`, `vtube_studio.py`, `live2d_avatar.py`, `models/*.json`), the placeholder face |
| `painter_bridge/` | `painter_helper.py` runs painter-ai's models as their own program (people from words; redraw AI + guard for pictures); `bridge.py` talks to it |
| `lipsync/` | option 2, step 1: data maker, features, model, training, evaluation, `RULES.md` |
| `finetune/` | option 2, next: her personality as a LoRA fine-tune (seed chats, rules, drafting, Kaggle script) |
| `stream/` | Twitch and YouTube chat readers (read-only) |
| `ui/` | how her window looks (colors, status bar, chat view, Chat... window) |
| `downloads/` | files from the internet (untrusted; not in git) |
| `data/`, `models/` | made by the programs (not in git) |
