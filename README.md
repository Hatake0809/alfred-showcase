# Alfred

A Turkish voice assistant I built for my Windows PC and Android phone. Say "Alfred, sesi kıs" ("Alfred, turn it down") and it does.

![Alfred's main window: a purple black hole with the letter A inside](images/desktop.jpg)

This repository is a showcase. The source code is private because Alfred is tied to my own computer and accounts. Screenshots use sample data.

## What it does

- Wakes to its name, or listens while a key is held down
- Controls music, apps, volume, browser tabs, timers and the calendar
- Answers questions in Turkish, out loud or silently
- Reads and drafts email, and asks before sending anything
- Opens PC apps from the phone with one tap, and shows and controls the PC screen

## Problems and solutions

| Problem | Solution |
|---|---|
| Used 639 MB of RAM while idle | Trained a small wake word model. Large models load only after it hears its name. With its window closed, idle use is now 27 MB. |
| Speech recognition had to be fast | faster-whisper runs on the GPU. A known command finishes about one second after I stop talking. |
| Most mistakes were in understanding, not hearing | Rules handle clear commands. Claude interprets the unclear ones, or Alfred asks. |
| Acted on other people's voices | Speaker verification with 3D-Speaker CAM++, tuned with real Turkish speech. It is a filter, not a lock. |
| I did not want to switch windows for an answer | A black hole opens at the top of the screen, writes the answer below it and never takes focus from a game. |
| The phone only worked on the home network | Tailscale connects it from anywhere, with no server in between. |
| Text from the web could act as a command | Text from web pages, the screen and notes cannot trigger actions. |

## Screenshots

**An answer over real work**

![A black hole opens over a code page and shows an answer](images/overlay.jpg)

**Thinking**

![The letter A dissolves into orbiting particles while Alfred thinks](images/thinking.jpg)

**How it understood a sentence**

![Time spent listening, transcribing and understanding, drawn as a path into the black hole](images/trace.jpg)

**On the phone**

<img src="images/phone-listening.jpg" width="200" alt="Alfred listening on Android"> <img src="images/phone-apps.jpg" width="200" alt="PC apps in orbit, opened with one tap"> <img src="images/phone-screen.jpg" width="200" alt="The PC screen on the phone"> <img src="images/phone-sound.jpg" width="200" alt="PC sound dial on the phone">

## Built with

- **Interface:** GLSL shaders shared by the PC, the overlay and the phone
- **PC:** Python, PySide6, faster-whisper, Silero VAD, 3D-Speaker, Pocket TTS
- **Phone:** Kotlin, Jetpack Compose, ONNX Runtime
- **Connection:** TLS, QR pairing, Tailscale
- **Reasoning:** Claude

More than 1,700 automated tests cover the PC side. I wrote the code together with Claude Code.
