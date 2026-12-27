[Deutsch](README.md) · **English**

<img src="bilder/logo.png" alt="Read & Write logo" width="128" align="left">

# Read & Write

**Read aloud and dictate with one click, in any program on Windows.**

A small floating button at the edge of your screen: it reads copied text aloud with natural voices and types what you say straight into the text field you clicked. Word, browser, email or chat, it works everywhere.

<br clear="left">

![Version](https://img.shields.io/badge/Version-5.9-black) ![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-black) ![License](https://img.shields.io/badge/License-MIT-black)

> **Language note:** The program's buttons, menu and guide are in German. Reading aloud works for any text, and dictation is tuned for German. Online dictation uses Windows voice typing and follows your Windows language.

---

## What for?

- **Listen instead of reading:** long texts, scripts, emails or web pages.
- **Speak instead of typing:** reports, messages and notes.
- **Helpful with** dyslexia, tired eyes, studying, and whenever things need to go fast.

## How it works

| Button | What it does |
|---|---|
| ⋮ Grip | Drag the button anywhere, also onto a second screen |
| 🔊 Speaker | Reads the copied text aloud (`Ctrl + C`, then click) |
| 🎤 Microphone | Click into a text field, click the microphone, speak. Click again to stop. |
| ⋯ Menu | Voice, speed, auto-read, dictation mode, appearance (light, dark or like Windows) |

While reading: 10 seconds back and forward, pause, stop. Four natural German voices (Katja, Seraphina, Conrad, Florian), speed from 70 to 200 %. When dictating, say punctuation out loud: "Punkt", "Komma", "Fragezeichen", "neue Zeile".

## Online or local?

Read & Write works with and without internet. Without a connection it switches to local mode by itself.

|  | Online | Local (offline) |
|---|---|---|
| **Dictation** | Windows voice typing (like `Windows + H`) | Runs entirely on your PC with the speech model Parakeet V3 (the same model the app Handy uses). Words appear live, each sentence is polished in about half a second, technical terms included. |
| **Reading aloud** | Natural Microsoft voices | Built-in Windows voice, sounds simpler |
| **Privacy** | Text or speech goes to Microsoft | Nothing leaves your PC |

**Recommendation:** Since version 5.9, local dictation is fast and accurate enough for everyday use and keeps everything on your PC.

## Install

1. In the [`download`](download/) folder, open **`Read & Write Setup.exe`** and click the download arrow at the top right.
2. Double-click it. If Windows asks: **More info** → **Run anyway**.
3. **Weiter** (Next) → **Installieren** (Install). No admin rights needed.

The first installation takes a few minutes because Python, voices and speech models are downloaded. This needs internet once, after that local dictation also works offline.

**Requirements:** Windows 10 or 11, a microphone for dictation, about 1 GB of free space. Windows must allow desktop apps to use the microphone (Settings → Privacy & security → Microphone).

**Uninstall:** Windows Settings → Apps → Installed apps → "Read & Write" → Uninstall.

## For developers

| File | Purpose |
|---|---|
| `Read-und-Write.ps1` | The floating button (PowerShell, WPF) |
| `speak.py` | Read-aloud service (edge-tts), creates parts in parallel for a fast start |
| `hoeren.py` | Dictation service: Vosk types live, Parakeet V3 polishes each sentence (Whisper as fallback) |
| `Installieren.ps1` / `Deinstallieren.ps1` | Install without admin rights, sets up Python 3.12 if needed |
| `Setup.cs`, `Starter.cs` | Setup and launcher with logo |
| `Setup-bauen.ps1` | Builds `Read & Write Setup.exe` with the C# compiler built into Windows |

Building blocks (own licenses): [edge-tts](https://github.com/rany2/edge-tts), [onnx-asr](https://github.com/istupakov/onnx-asr), [faster-whisper](https://github.com/SYSTRAN/faster-whisper), [Vosk](https://github.com/alphacep/vosk-api), [sounddevice](https://github.com/spatialaudio/python-sounddevice), [NumPy](https://numpy.org). Speech model: NVIDIA Parakeet TDT 0.6B V3 (license CC BY 4.0), downloaded during installation and not distributed with this project.

## New in 5.9

- Local dictation with Parakeet V3 instead of Whisper: in tests about four times faster and error-free on technical terms.
- If Parakeet is missing on a PC, Whisper steps in automatically.
- Since 5.8: appearance light, dark or like Windows.

## About

Developed by **A.Pirzadeh** ([@Apirz-AI](https://github.com/Apirz-AI)).

License: [MIT](LICENSE). Free to use and modify, also commercially, with attribution. No warranty.
