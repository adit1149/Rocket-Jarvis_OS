# Rocket

Rocket is a voice-and-text assistant for your own laptop (Windows, RTX 3050 Laptop GPU, 3.4 GB of video memory). It can use the computer: open apps, type, click, send WhatsApp messages, fill in logins from an encrypted vault, read the web for hours or days and write a report, take dictation into any app, and chat about anything.

Two kinds of "brain" live side by side, and you should know which is which:

- **Free engines (installed for you, work from the first minute).** An open-source chat model (Qwen2.5-3B) answers free questions and plans commands Rocket's rules don't know, an open-source speech model (Whisper small) turns your voice into text, and the Windows voice speaks. They are other people's models, not written by me or you.
- **Rocket's own models (written from scratch, trained on your laptop).** Every network in this project is written from scratch in PyTorch. They start untrained. The training launcher trains them over days to weeks. Until then the free engines do the work; afterwards you can switch Rocket's own models on (Powers > Voice and chat engines).

That mix is a departure from "everything from scratch", made so Rocket is useful today. If you would rather run only your own models, leave the free engines off (`Rocket_Setup.bat` is the only thing that installs them).

Other files: `INTERFACES.md` is for programmers, `hud_ui/API.md` describes the window's local API, `BUILD_STATE_LEDGER.json` is the build log.

---

## 1. Install: double-click one file

You need: Windows 10 or 11, internet, about 16 GB free on drive **D:** (it uses about 7 GB). Nothing is installed on C:.

1. Put **`Rocket_Setup.bat`** anywhere (the Desktop is fine).
2. **Double-click it.**
3. Windows may show a blue box, "Windows protected your PC". The file is new and unsigned, so Windows is cautious about it. Click **More info**, then **Run anyway**.
4. A black window opens and tells you each step. It takes 30 to 60 minutes, mostly downloading. You can use the PC meanwhile. **Do not close the window.** If you do, or the internet drops, double-click `Rocket_Setup.bat` again: it continues where it stopped and never re-downloads what it already has.
5. Windows may ask "Do you want to allow this app to make changes?" once, if the Microsoft C++ runtime (needed by the chat engine) is missing. It is Microsoft's own installer from `aka.ms`. Click **Yes**. If you click No, the chat engine falls back to a slower mode or says what to do.
6. At the end it tests the chat, the speech recognition and the voice, puts **Rocket** and **Rocket training** on your Desktop, and opens the Rocket window.

Everything lands in `D:\JARVIS_OS_ROOT`.

**What the installer downloads, and from where:** Python 3.12 (python.org, only if you have no Python 3.10 to 3.13), the llama.cpp chat engine (github.com, release files), the chat model and speech model (huggingface.co), PyTorch (download.pytorch.org) and a few Python packages (pypi.org). Files are size-checked, and SHA-256-checked where the site publishes a checksum.

**What it does not do:** it does not need administrator rights (except that one optional Microsoft runtime above), does not change any Windows security setting, does not add antivirus or firewall exclusions, does not touch the registry apart from Python's own per-user entry, and does not open anything to the network: the chat engine listens on `127.0.0.1` only (your own machine).

**Start with Windows:** the installer puts "Rocket (background)" in your Startup folder so hotkeys work after every sign-in. To remove it: press `Win + R`, type `shell:startup`, Enter, delete "Rocket (background)".

**Remove Rocket completely:** delete the `D:\JARVIS_OS_ROOT` folder and the two Desktop shortcuts. (Optional: Settings > Apps > "Python 3.12" is Rocket's own copy.)

## 2. First five minutes

1. Rocket opens with a **Welcome** card. Press **Allow everything** (you said you want everything on), or **I will choose myself** and use Powers. The little light at the top says **Free chat is waking up** for up to a minute the first time, then **Free chat and dictation ready**. You can type meanwhile.
2. **Powers** lists the eight things Rocket may do (microphone, control the desktop, see the screen, fill in saved logins, phone link, long research, call notes, learn from your actions). **Panic** at the top switches all of them off and stops whatever Rocket is doing, instantly.
3. **Vault and files**: create the vault with a long passphrase (it cannot be recovered), then add secrets by name. For WhatsApp locked chats add one called `whatsapp_locked_chat_code`.
4. Type in the box on **Talk**, or use the hotkeys below.

Closing the window does not stop Rocket: hotkeys and research keep running in the background. **Quit Rocket** (top bar) stops it. The Desktop shortcut reopens the window on the running Rocket.

## 3. Talking to it from any app (like Wispr Flow)

| Keys | What happens |
|---|---|
| Hold **Ctrl + Win**, speak, let go | What you said is typed into the app you are in (dictation). |
| Press **Ctrl + Alt + Space**, speak, press again | What you said goes to Rocket as a command or question. |
| **Esc** while recording | Cancel. |

Change the keys in **Powers > Talk to Rocket from any app**. The Microphone switch must be on, and Windows must allow desktop apps to use the microphone (Settings > Privacy & security > Microphone). Rocket never types if you switched windows while talking.

If you ask by voice, Rocket answers out loud. If you type, it answers in writing only; turn on **Read every answer aloud** under Powers > Voice and chat engines to change that. The Windows voice is robotic and English-only; it is a placeholder for Rocket's own voice model once trained.

## 4. What you can say

Simple: "open notepad", "open chrome and search for acoustic levitation", "take a screenshot", "scroll down", "close notepad", "turn on desktop control".
Hinglish works: "chrome kholo aur youtube pe lofi search karo", "notepad mein likho kal 5 baje meeting hai".
Several steps: "open notepad, type hello, then open calculator" (up to 12 steps).
WhatsApp: "message Ravi Sharma on whatsapp saying I'll be late", "Mom, Priya aur Ravi Sharma ko whatsapp karo happy diwali" (one confirmation lists everyone), "open my locked chats with Secret Friend and tell them see you at 5".
Research: "research solid-state batteries for 3 days". It reads the web politely (robots.txt, rate limits), saves what it finds, and writes a report you open from **Work**. Needs the Long research switch.
Free chat: anything else, such as "explain how a Fourier transform works" or "draft a reply to this email".
Unusual commands: "put a note called groceries in a text file and save it" is not in Rocket's rules, so the chat model turns it into steps. Rocket then shows the steps in plain words and asks before doing anything. The question defaults to **Don't allow**, and a model-made plan can never fill in a password or flip a power switch.

## 5. Training Rocket's own models

Double-click **Rocket training** (or run `launch_training.ps1`). It runs, in order: tokenizer, language-model pre-training, instruction tuning with distillation, reinforcement learning (GRPO) against verifiers that check answers by running or recomputing them, then the audio models, the screen-reading model and the small world/memory/classical-ML models. It is **resumable**: close the window any time and start it again; it continues from its last checkpoint. Logs: `D:\JARVIS_OS_ROOT\_data\logs\training_laptop.log`. Models: `D:\JARVIS_OS_ROOT\_data\checkpoints\rocket\laptop`. Rocket loads them on its next start.

- **The graphics card is shared.** While training runs, the free chat engine is stopped on the GPU and runs on the processor instead (slower, still works). Chat returns to the GPU after training finishes.
- **Data.** The corpus is generated and checked by code (math, code, logic, dates, units, Hinglish commands) so every answer has a verifier. You can add more: harvested answers from open-weight models you run locally or official APIs with your own keys (`data_engine/teacher_harvester.py`), open datasets (`data_engine/stream_open_corpus.py`), and your own recordings (Learn-from-my-actions switch). Pass extra files with `-Extra file1.jsonl,file2.jsonl`.
- **How long.** The laptop profile is sized in days to weeks. I have not measured its speed on your GPU. Lower the step counts in `training_pipeline/profiles.py` to finish sooner; a shorter run gives a weaker model, not a broken one.
- **Memory.** The brain is about 340 to 367 million parameters. Training keeps the full-precision copy and optimizer state in RAM (about 2 GB) and only 16-bit weights and gradients on the GPU (about 1.4 GB). Checked on a CPU stand-in only, never on the GPU.
- **What to expect.** A few hundred million parameters trained on one laptop will be good at what the verifiers teach (arithmetic, short code, command plans, Hinglish commands) and weak as a general chat model. It will not match a large model. That is the honest ceiling of the hardware, and the reason the free engines are installed.

## 6. Safety model

- Eight switches, all off at the start, checked again on **every** action. Panic turns them all off.
- Loopback only: the window and the chat engine talk over `127.0.0.1`. The window uses a random per-run token; other web pages cannot call it.
- The vault is AES-256-GCM with an Argon2id key. Secrets are typed by Rocket, never shown, logged, put in events or spoken. Typed text and WhatsApp bodies are logged as "content not logged".
- Calls are only transcribed with the switch on, and a notice appears first, every time.
- The web crawler obeys robots.txt and rate limits and does not disguise itself. It never drives logged-in consumer chat sites.
- Any plan written by a language model needs your yes, in plain words, before it runs.

## 7. Folder map

```
Rocket_Setup.bat        (the file you double-click; it holds this whole folder)
install_rocket.py       what Rocket_Setup runs after unpacking: downloads, checks, shortcuts
config/                 where files go (D:), VRAM limits, persona and safety gates
native_core/            C++17 / Win32 / CUDA (optional; Rocket uses Python fallbacks without it)
nn_core/                tokenizer, attention, Mamba-2, mixture-of-experts, 8-bit optimizer, losses, VRAM pager
models/                 the 8 networks (wake word, ears, speaker id, voice, eyes, brain, world simulator, memory) + classical ML
data_engine/            synthetic data, verifiers, teacher harvester, open-corpus streamer, activity recorder
training_pipeline/      train_01 ... train_07, profiles (ci / dev / laptop), checkpoints
os_runtime_and_agents/  permission kernel, vault, desktop operator, hotkeys, planner, free engines, research daemon, call notes, phone bridge, swarm, file hub
polymath_invention_lab/ physics / electronics / mechanics / materials / biotech solvers, each checked against closed forms
hud_ui/                 the window (offline HTML/CSS/JS), desktop window launcher, mock server, icon
main_jarvis_os.py       the daemon: python main_jarvis_os.py --open
tests/                  run_all.py runs everything
_tools/engines/         (created by setup) chat engine, chat model, speech model, engines.json
_data/  _cache/         (created by setup) your vault, logs, checkpoints, downloads
```

## 8. Tests

`python tests\run_all.py` runs every module self-test and test file. `python tests\test_hud_browser.py` drives the real window in headless Chromium. Every file also runs on its own with `python <file>`. These need the extra packages in `requirements_dev.txt`.

## 9. What I could not check (read this)

I built and tested this in a Linux cloud container with no GPU, no Windows and a restricted internet. So:

- **Never run on Windows:** `Rocket_Setup.bat` and `install_rocket.py` on a real PC, the Python installer step, the Microsoft runtime step, the desktop shortcuts, the training launcher, the keyboard hook behind the hotkeys, typing and clicking through the real Windows APIs, the window launcher, the Windows voice, the foreground-window check. Their logic is tested against fakes (fake download servers, fake chat server, PowerShell 7 on Linux), but the first real run may need a fix. If a step fails it names the step and says what to do; `D:\JARVIS_OS_ROOT\_data\logs\setup.log` has the details.
- **Never downloaded for real:** the real llama.cpp release files, the real Qwen and Whisper files, the real PyTorch wheels. Setup finds the right files by asking GitHub and Hugging Face, with a known-good fallback; if a site changed its layout, setup stops with a clear message.
- **Never run on a GPU:** CUDA kernels, the CUDA llama.cpp build (it needs an NVIDIA driver from about 2024 onward; otherwise setup uses the processor build automatically), bf16 on the card, the VRAM pager's CUDA streams, real memory use.
- **Free chat quality:** the 3-billion-parameter chat model is decent for everyday questions and simple plans, not a large hosted model. Its plans for unusual commands may be wrong; that is why each one is shown and confirmed first. Hindi speech may come out in Devanagari or Roman letters depending on the sentence.
- **No always-listening wake word:** voice goes through the hotkeys. **No tray icon.**
- **Phone link, call notes and the agent swarm** are written and tested on samples, but are not yet connected to the running Rocket; their switches exist and do nothing yet.
- **WhatsApp:** tested against a simulated WhatsApp. The button labels in the real app ("Locked chats", "Type a message") are assumptions and differ by version and language; they are configurable.
- **Measured training result (small stand-in model, 6.2M parameters, 3,000 + 3,000 steps on 2 CPU cores, 192 held-out problems that code can check):** pass rate 20.8% after pretraining, **32.3% after instruction tuning**, 29.7% after 120 GRPO steps. The first gain is real; the GRPO change is inside the noise, so I have **no evidence yet that GRPO helps** at this size. Whether it helps the 340M brain on your laptop is untested.
- **Rocket's own models** were trained here only on small synthetic data to prove each pipeline learns. Real quality comes from the long training on your laptop.
- **Planner:** the rule-based parser is measured at 99.9% on commands made from its own vocabulary, not on real speech recognition output, which will make mistakes.
- **Research:** tested only against a simulated web. "research X for 30 minutes" is read as 1 hour (the parser knows hours, days and weeks).

## 10. Troubleshooting

- *Setup stopped*: read the red message, fix what it says (usually: internet, disk space, drive D: missing), double-click `Rocket_Setup.bat` again. Details: `D:\JARVIS_OS_ROOT\_data\logs\setup.log`.
- *Windows will not run the .bat*: right-click it > Properties > tick **Unblock** at the bottom > OK, then double-click again.
- *Chat light stays orange, or says "not working"*: Powers > Voice and chat engines shows the reason. Run `Rocket_Setup.bat` again to repair. Chat engine log: `D:\JARVIS_OS_ROOT\_tools\engines\llama-server.log`.
- *The window says "Rocket is not answering"*: it stopped. Start it from the Desktop shortcut; see `D:\JARVIS_OS_ROOT\_cache\rocket_state\rocket.log`.
- *Hotkeys do nothing in other apps*: Rocket must be running (not just the window), the Microphone switch must be on, Windows must allow microphone access for desktop apps, and the line under Powers should say hotkeys are on in every app.
- *Out of memory while training*: lower `batch` or `max_len` in `profiles.py`, close other GPU programs.
- *Start over with training*: delete the stage's folder under `_data\checkpoints\rocket\laptop`; completed stages are skipped, a deleted one is redone.
