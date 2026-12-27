**Deutsch** · [English](README.en.md)

<img src="bilder/logo.png" alt="Read & Write Logo" width="128" align="left">

# Read & Write

**Vorlesen und Diktieren mit einem Klick, in jedem Programm unter Windows.**

Ein kleiner schwebender Knopf am Bildschirmrand: Er liest kopierten Text mit natürlichen Stimmen vor und schreibt Gesprochenes direkt in das Textfeld, in das du geklickt hast. Ob Word, Browser, E-Mail oder Chat.

<br clear="left">

![Version](https://img.shields.io/badge/Version-5.9-black) ![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-black) ![Lizenz](https://img.shields.io/badge/Lizenz-MIT-black)

---

## Wofür?

- **Zuhören statt lesen:** lange Texte, Skripte, E-Mails oder Webseiten vorlesen lassen.
- **Sprechen statt tippen:** Berichte, Nachrichten und Notizen diktieren.
- **Hilfreich bei** Lese- oder Rechtschreibschwäche, müden Augen, beim Lernen und überall, wo es schnell gehen soll.

## So funktioniert es

| Knopf | Aufgabe |
|---|---|
| ⋮ Griff | Knopf an eine beliebige Stelle ziehen, auch auf einen zweiten Bildschirm |
| 🔊 Lautsprecher | Liest den kopierten Text vor (`Strg + C`, dann klicken) |
| 🎤 Mikrofon | In ein Textfeld klicken, aufs Mikrofon klicken, sprechen. Nochmal klicken beendet. |
| ⋯ Menü | Stimme, Tempo, Auto-Vorlesen, Diktier-Art, Darstellung hell, dunkel oder wie Windows |

Beim Vorlesen: 10 Sekunden zurück und vor, Pause, Stopp. Vier natürliche Stimmen (Katja, Seraphina, Conrad, Florian), Tempo von 70 bis 200 %. Satzzeichen beim Diktieren einfach ansagen: „Punkt“, „Komma“, „Fragezeichen“, „neue Zeile“.

## Online oder lokal?

Read & Write funktioniert mit und ohne Internet. Ist keine Verbindung da, schaltet es automatisch auf lokal um.

|  | Online | Lokal (offline) |
|---|---|---|
| **Diktieren** | Windows-Spracheingabe (wie `Windows + H`): sehr schnell und am genauesten | Läuft komplett auf deinem Rechner mit dem Sprachmodell Parakeet V3 (dasselbe wie im Programm Handy). Wörter erscheinen live, jeder Satz ist nach etwa einer halben Sekunde ausgebessert, auch Fachbegriffe. |
| **Vorlesen** | Natürliche Microsoft-Stimmen | Eingebaute Windows-Stimme, klingt einfacher |
| **Datenschutz** | Text bzw. Sprache geht an Microsoft | Nichts verlässt den Rechner |

**Empfehlung:** Lokal ist seit Version 5.9 schnell und genau genug für den Alltag und hält alles auf dem Rechner. Online lohnt sich bei sehr langen Diktaten auf schwachen Rechnern.

## Installieren

1. Im Ordner [`download`](download/) die Datei **`Read & Write Setup.exe`** öffnen und rechts oben auf den Download-Pfeil klicken.
2. Doppelklicken. Fragt Windows nach: **Weitere Informationen** → **Trotzdem ausführen**.
3. **Weiter** → **Installieren**. Adminrechte sind nicht nötig.

Beim ersten Mal dauert die Installation einige Minuten, weil Python, Stimmen und Sprachmodelle geladen werden. Dafür ist Internet nötig, danach läuft das lokale Diktieren auch offline.

**Voraussetzungen:** Windows 10 oder 11, Mikrofon zum Diktieren, rund 1 GB freier Speicher.

**Entfernen:** Windows-Einstellungen → Apps → Installierte Apps → „Read & Write“ → Deinstallieren.

## Für Entwickler

| Datei | Aufgabe |
|---|---|
| `Read-und-Write.ps1` | Der schwebende Knopf (PowerShell, WPF) |
| `speak.py` | Vorlese-Dienst (edge-tts), erzeugt Teile parallel für schnellen Start |
| `hoeren.py` | Diktier-Dienst: Vosk schreibt live, Parakeet V3 bessert jeden Satz aus (Whisper als Rückfall) |
| `Installieren.ps1` / `Deinstallieren.ps1` | Installation ohne Adminrechte, richtet bei Bedarf Python 3.12 ein |
| `Setup.cs`, `Starter.cs` | Setup- und Start-Datei mit Logo |
| `Setup-bauen.ps1` | Baut `Read & Write Setup.exe` mit dem C#-Compiler, der in Windows steckt |

Verwendete Bausteine (eigene Lizenzen): [edge-tts](https://github.com/rany2/edge-tts), [onnx-asr](https://github.com/istupakov/onnx-asr), [faster-whisper](https://github.com/SYSTRAN/faster-whisper), [Vosk](https://github.com/alphacep/vosk-api), [sounddevice](https://github.com/spatialaudio/python-sounddevice), [NumPy](https://numpy.org). Sprachmodell: NVIDIA Parakeet TDT 0.6B V3 (Lizenz CC BY 4.0), wird bei der Installation geladen und nicht mit diesem Projekt verteilt.

## Neu in 5.9

- Lokales Diktieren mit Parakeet V3 statt Whisper: in Tests etwa viermal so schnell und fehlerfrei bei Fachbegriffen.
- Fehlt Parakeet auf einem Rechner, springt automatisch Whisper ein.
- Seit 5.8: Darstellung hell, dunkel oder wie Windows.

## Über das Projekt

Entwickelt von **A.Pirzadeh** ([@Apirz-AI](https://github.com/Apirz-AI)).

Lizenz: [MIT](LICENSE). Frei nutzbar und veränderbar, auch kommerziell, mit Namensnennung. Ohne Gewähr.

---

<sub>English version: [README.en.md](README.en.md)</sub>
