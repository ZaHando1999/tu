<div align="center">

<img src="logo.png" alt="tu. Logo" width="110" />

Lokale Desktop-App für die TU Wien – TUWEL, TISS, Postfach und Vorlesungsvideos an einem Ort.

[![Release](https://img.shields.io/badge/Release-2.1.0-2f81f7?style=flat-square)](https://github.com/ZaHando1999/tu/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=flat-square&logo=windows&logoColor=white)](https://github.com/ZaHando1999/tu/releases/latest/download/tu-Setup.exe)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20%2F%20Intel-8957e5?style=flat-square&logo=apple&logoColor=white)](#installation)
[![Linux](https://img.shields.io/badge/Linux-64%20Bit-E95420?style=flat-square&logo=linux&logoColor=white)](#installation)
[![Sprache](https://img.shields.io/badge/DE%20%2F%20EN-2ea44f?style=flat-square)](#english)

[Deutsch](#deutsch) · [English](#english)

</div>

---

## Deutsch

**tu.** holt dir deine Kurse, Fristen, Noten, Mails und Vorlesungsaufzeichnungen in eine einzige App – lokal auf deinem Rechner, ohne Tracking und ohne zehn offene Browser-Tabs. Läuft für Bachelor, Master, Diplom und Doktorat an allen Fakultäten.

<p align="center">
  <img src="dashboard.jpeg" alt="tu. Dashboard" width="90%" />
</p>
<p align="center">
  <img src="postfach.jpeg" alt="tu. Postfach" width="90%" />
</p>

### Was drinsteckt

- **Startseite & Fristen:** Zeigt, was heute und als Nächstes fällig ist – inkl. Abgabestatus, Übungsblatt, TISS-Kalender und eigenen Fristen (auch direkt aus Mails). Mit `Strg+K` (Mac: `⌘K`) springst du von überall in jeden Kurs, jede Frist oder Note.
- **Vorlesungen lokal transkribieren:** Lädt Aufzeichnungen herunter, erstellt lokal Transkripte samt Folienbildern und macht alles durchsuchbar. Wichtige Stellen lassen sich merken und direkt als Anki-Karten exportieren.
- **Prüfungen & Noten:** Alle Unterlagen, gemerkten Stellen, alte Testauswertungen, Raum und Sitzplatz gebündelt pro Prüfung. Dazu Schnitt nach ECTS, Notensimulator und die Rechnung, wie viele Punkte dir noch auf eine positive Note fehlen.
- **Studienplanung & Kurse:** Alle TUWEL-Kursdateien auf einen Blick, eigene Kurznamen (z. B. „ADM“), LVAs fürs nächste Semester vormerken, Übungsgruppen testweise auf Überschneidungen prüfen und ECTS-Ziele planen.
- **Postfach & Login:** TU-Mails nach Kursen sortiert lesen. Auf Wunsch hält tu. deine Sitzung im Hintergrund aktiv – mit der Browser-Erweiterung auch direkt in Chrome, Edge, Firefox oder Safari.
- **Fokus-Timer & Begleiter:** Lernrunden (auf Wunsch pro Kurs), 7 Farbthemen und 23 Begleiter, die sich über Fokuszeit, erledigte Fristen und kleine Erfolge freischalten lassen.
- **KI-Anbindung (MCP):** Verbinde Claude, die ChatGPT-App oder andere MCP-Clients, um direkt Fragen zu deinen Kursen, Fristen und Transkripten zu stellen.

### Installation

**Windows 10/11**

1. [**tu-Setup.exe herunterladen**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-Setup.exe) und ausführen.
2. Bei der Windows-Warnung auf **Weitere Informationen → Trotzdem ausführen** klicken.

**macOS**

Im **Terminal** ausführen:

```bash
curl -fsSL [https://github.com/ZaHando1999/tu/releases/latest/download/install_mac.sh](https://github.com/ZaHando1999/tu/releases/latest/download/install_mac.sh) | bash
```

*(Falls du noch von Version 1.5.1 kommst: diese Zeile einmal ausführen, danach laufen Updates direkt über die App.)*

**Linux (64 Bit)**

Im **Terminal** ausführen:

```bash
curl -fsSL [https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh](https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh) | bash
```

Kein `curl` installiert? Dann:

```bash
wget -qO- [https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh](https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh) | bash
```

> **Hinweis:** Lade tu. nur über die [Releases-Seite dieses Repositories](https://github.com/ZaHando1999/tu/releases/latest).

<details>
<summary><b>Die fünf Dateien im Release</b></summary>

| Datei | Wofür |
|---|---|
| `tu-Setup.exe` | Windows: installieren und aktualisieren |
| `tu-clean.zip` | Programmpaket für Mac/Linux oder manuelle Installation unter Windows |
| `install_mac.sh` | Mac: installieren, aktualisieren, entfernen |
| `install_linux.sh` | Linux: installieren, aktualisieren, entfernen |
| `version.json` | Update-Prüfung und Integritäts-Check |

</details>

### Erste Schritte

1. **Mit TU anmelden** klicken und normal einloggen.
2. Unter **Kalender** den TISS-Kalender-Link einfügen.
3. Mit `Strg+K` / `⌘K` direkt loslegen.

Ausführliche Anleitung: [SETUP_TUTORIAL.md](SETUP_TUTORIAL.md) · Bug gefunden? [Issue aufmachen](https://github.com/ZaHando1999/tu/issues)

> Inoffizielles Studierendenprojekt ohne Verbindung zur TU Wien. Angaben ohne Gewähr – im Zweifel gelten immer TISS und TUWEL.

tu. ist ein kostenloses Hobbyprojekt. Wenn es dir im Semester hilft, kannst du es freiwillig [auf Ko-fi unterstützen](https://ko-fi.com/zahando1999).

### Details & FAQ

<details>
<summary><b>Updates, Beenden und Deinstallieren</b></summary>

- **Updates:** tu. prüft beim Start automatisch. Gibt es eine neue Version, reicht ein Klick auf **Jetzt updaten**. Einstellungen, Transkripte und Daten bleiben erhalten.
- **Fenster schließen:** Unter Windows bleibt tu. im Tray neben der Uhr aktiv (Rechtsklick → **Beenden**). Auf macOS beendet das Schließen die App direkt, unter Linux ebenfalls, falls kein Tray-Symbol angezeigt wird. Umstellbar unter **Einstellungen → Allgemein → Fenster & Start**.
- **Windows deinstallieren:** Windows-Einstellungen → Apps → **tu.** → Deinstallieren.
- **macOS deinstallieren:** `bash ~/Applications/tu/install_mac.sh --uninstall`
- **Linux deinstallieren:** `bash ~/.local/share/tu/install_linux.sh --uninstall`
- **App-Daten löschen:** Unter **Einstellungen → Erweitert → Datenschutz & Hinweise**. Transkripte, Folien, Backups und heruntergeladene Whisper-Modelle (0,5–1,6 GB in `~/.cache/huggingface`) bleiben dabei unangetastet. Die Browser-Erweiterung entfernst du direkt im Browser.

</details>

<details>
<summary><b>Windows: Details zum Setup & portable Nutzung</b></summary>

- Braucht keine Admin-Rechte und installiert nach `%LOCALAPPDATA%\Programs\tu`.
- Beim ersten Start werden rund 1 GB Abhängigkeiten geladen (mit NVIDIA-GPU mehr), das dauert ein paar Minuten.
- Windows SmartScreen meldet sich, weil das Setup kein bezahltes Code-Signing-Zertifikat hat.
- **Ohne Installer:** [`tu-clean.zip`](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip) in einen kurzen Pfad (z. B. `C:\tu`) entpacken und **`Start_Windows.bat`** starten.
- **Fehlersuche:** `Start_Windows.bat debug` zeigt die komplette Konsolenausgabe.

</details>

<details>
<summary><b>macOS: Details & Nutzung ohne Terminal</b></summary>

- Voraussetzung: macOS 13 (Intel) bzw. macOS 14 (Apple Silicon) oder neuer und ca. 3,5 GB freier Speicher.
- Das Skript lädt und prüft das Paket, installiert nach `~/Applications/tu` und braucht kein Passwort. Bei einem Fehler wird automatisch auf die vorherige Version zurückgerollt.
- **Aus dem ZIP:** `tu-clean.zip` entpacken, im Terminal `bash ` tippen, `install_mac.sh` ins Fenster ziehen und Enter drücken.
- **Ganz ohne Terminal:** Den entpackten Ordner `tu` in „Dokumente“ legen, **`tu..app`** doppelklicken und in **Systemeinstellungen → Datenschutz & Sicherheit → Dennoch öffnen** freigeben. Die App muss im Ordner `tu` bleiben.
- Fragt macOS nach Zugriff auf „Dokumente“: **Erlauben** (dort landen die Transkripte).
- **Fehlersuche:** `Start_Mac.command` zeigt alle Meldungen.

</details>

<details>
<summary><b>Linux: Systemvoraussetzungen & eigenes Fenster</b></summary>

- Läuft ab Ubuntu 20.04, Debian 11 oder Fedora 32 mit rund 3,5 GB freiem Speicher (mit NVIDIA-GPU ca. 6 GB).
- Das Skript installiert ohne `sudo` nach `~/.local/share/tu` und legt einen Eintrag im Anwendungsmenü an. Bei Fehlern bleibt die alte Version erhalten.
- **Eigenes App-Fenster:** Nutzt System-GTK und WebKit (mit Python 3.12, z. B. Ubuntu 24.04 oder Linux Mint 22):
  `sudo apt install python3-gi gir1.2-gtk-3.0 gir1.2-webkit2-4.1 gir1.2-ayatanaappindicator3-0.1`
  Fehlen die Pakete, öffnet sich tu. einfach im Standardbrowser.
- **Passwörter speichern:** Erfordert einen System-Schlüsselbund (z. B. `gnome-keyring` oder KWallet), sonst meldest du dich ganz normal im Login-Fenster an.
- **Logs:** `~/.tuwel-helper/start.log`

</details>

<details>
<summary><b>Automatischer Login & 2FA</b></summary>

1. **Einstellungen → Konto & Login** öffnen.
2. Unter **1** Benutzername und Passwort eintragen und speichern.
3. In Google Authenticator am Handy: **☰ → Konten übertragen → Konten exportieren**, nur TU Wien auswählen und den QR-Code mit einem zweiten Handy abfotografieren.
4. Unter **2** auf **Bild wählen …** und **2FA einrichten**. Wenn der Code mit dem Handy übereinstimmt, passt alles.

**Sicherheit:** Zugangsdaten und 2FA-Key landen ausschließlich im Passwortspeicher des Betriebssystems (Windows Anmeldeinformationsverwaltung, macOS-Schlüsselbund, Linux-Keyring) – niemals in Klartext-Dateien. tu. füllt sie nur auf `idp.zid.tuwien.ac.at` aus und macht pro Schritt maximal einen Versuch, um Kontosperren zu vermeiden.

> Da Passwort und 2FA-Schlüssel damit auf demselben Gerät liegen, nutze das Feature nur auf deinem eigenen, gesperrten Rechner. **Zugangsdaten löschen** entfernt alles wieder; deine Authenticator-App bleibt unberührt.

Auch ohne Auto-Login erneuert tu. deine Sitzung im Hintergrund, solange die TU das zulässt.

</details>

<details>
<summary><b>Browser-Erweiterung (Chrome, Edge, Firefox, Safari)</b></summary>

Solange tu. läuft, bleibst du damit auch im normalen Browser auf TUWEL und TISS eingeloggt.

**Einrichten:** **Einstellungen → Konto & Login** öffnen, bei **3** deinen Browser wählen und den drei Schritten folgen.

| Browser | Bleibt nach Neustart aktiv? |
|---|---|
| Chrome, Edge, Brave, Opera, Vivaldi | **Ja** (Entwicklermodus einfach anlassen). |
| Firefox | **Nein**, nach jedem Beenden in tu. neu aktivieren. |
| Safari | **Ja**, aber „Unsignierte Erweiterungen erlauben“ nach jedem Neustart wieder anhaken ([Anleitung](SETUP_TUTORIAL.md#safari-auf-dem-mac)). |

- Passwort und 2FA-Key verlassen tu. nie und werden nicht im Browser gespeichert.
- Bei einem TU-Fehler pausiert die Erweiterung 15 Minuten, nach manuellem Abmelden 30 Minuten (im Browser-Symbol jederzeit manuell fortsetzbar).
- Nach einem tu.-Update den Browser einmal neu starten.

</details>

<details>
<summary><b>Wie tu. Noten berechnet</b></summary>

- **Gesamtschnitt:** Aus deinen TISS-Zeugnissen, gewichtet nach ECTS. Einzelne LVAs lassen sich über **Was zählt?** ausblenden.
- **Kurs-Durchschnitt:** Entspricht dem TUWEL-Bewertungsbericht (nach Gewichtung, sonst nach Punkten).
- **0 Punkte zählen mit**, ein `-` in TUWEL bedeutet nur „noch nicht bewertet“.
- **Haupt- & Ersatztermin:** Es zählt die bessere Note.
- **Zusatzpunkte & 0-%-Einträge** werden nicht eingerechnet.
- **Zwischenstände unter 50 %** bleiben grau, solange noch Teilleistungen offen sind.
- **Standard-Notenschlüssel:** 1 ab 87,5 %, 2 ab 75 %, 3 ab 62,5 %, 4 ab 50 % (pro Kurs anpassbar).

</details>

<details>
<summary><b>Speicherort & Ordnerstruktur</b></summary>

Standardmäßig unter **Dokumente/TUWEL-Helper** (änderbar unter **Einstellungen → Allgemein → Speicherort**):

```text
TUWEL-Helper/
└── 202.654 Festigkeitslehre …/
    ├── UEBERSICHT.md                     alle Vorlesungen des Kurses
    ├── Dateien/                          PDFs und Unterlagen aus TUWEL
    └── 01 - 07.10. - Spannung, Dehnung/
        ├── INHALT.md                     Themen und Folien
        ├── transkript.txt                Text mit Zeitstempeln
        ├── bilder/                       Folien und Tafelbilder
        └── lernen/                       Lernkarten und Lernzettel
```

- Daneben liegen `_downloads/`, `Kalender/` (exportierte Fristen) und `tu-backup.json`.
- Videodateien löscht tu. nach fertiger Verarbeitung automatisch, um Speicherplatz zu sparen.
- Unterbrochene Downloads laufen nach einem Neustart einfach weiter.
- Lokal bearbeitete PDFs (z. B. mit eigenen Notizen) werden nicht überschrieben – neuere Versionen legt tu. daneben ab.

</details>

<details>
<summary><b>Transkription: Hardware & Einstellungen</b></summary>

tu. wählt je nach Hardware automatisch das passende Backend. Videos und Texte verlassen deinen Rechner nicht.

| Hardware | Backend | Modell |
|---|---|---|
| NVIDIA-GPU (ab ca. 4 GB VRAM) | `faster-whisper` (CUDA) | `large-v3-turbo` |
| Mac mit Apple Silicon | `mlx-whisper` | `whisper-large-v3-turbo` |
| Alle anderen | `faster-whisper` (CPU) | `small` |

- **Sprache:** Deutsch, Englisch oder automatisch (**Einstellungen → Erweitert → Transkripte**).
- **Erststart:** Lädt einmalig das Sprachmodell (0,5–1,6 GB).
- **Folienerkennung:** Speichert nur Bilder, wenn sich der Bildinhalt ändert und stabil bleibt (ohne Beamer wird die Kamera genutzt).
- **Umgebungsvariablen (optional):** `TUWEL_HELPER_DEVICE=cpu|cuda`, `TUWEL_HELPER_WHISPER_MODEL=<modell>`, `TUWEL_HELPER_OUTPUT=<ordner>` sowie Unterstützung für [whisper.cpp](SETUP_TUTORIAL.md#whispercpp).

</details>

<details>
<summary><b>KI-Apps verbinden (MCP)</b></summary>

1. In tu. unter **Einstellungen → KI & Apps** bei deiner App auf **Verbinden** klicken.
2. Die KI-App komplett schließen und neu starten.
3. Direkt fragen, z. B. *„Was muss ich diese Woche abgeben?“* oder *„In welcher Vorlesung kam der Satz von Bayes vor?“*

Unterstützt: Claude Desktop, Claude Code, ChatGPT-App (mit Codex), Antigravity, Cursor, Windsurf, Gemini CLI und Cline. Vor dem Eintragen wird automatisch ein Backup deiner App-Config erstellt; **Trennen** entfernt nur den tu.-Eintrag. Details dazu in der [Anleitung](SETUP_TUTORIAL.md#ki-apps-verbinden).

</details>

<details>
<summary><b>Datenschutz & Sicherheit</b></summary>

- **100 % lokal:** Keine Telemetrie, keine Analytics.
- **Netzwerkzugriffe** erfolgen nur für TU-Login, TUWEL, TISS, Vorlesungsvideos, dein Postfach (Outlook/IMAP), GitHub-Update-Checks und einmalige Downloads bei der Einrichtung.
- **Nur lesend:** tu. gibt nichts in TUWEL/TISS ab, sendet keine Mails und löscht dort nichts.
- **Login:** Läuft direkt auf der offiziellen TU-Seite. Ein Fenster öffnet sich nur, wenn du etwas eingeben musst. Die Sitzung liegt lokal in `~/.tuwel-helper` und wird beim Abmelden gelöscht.
- **Passwörter:** Werden nur bei aktiviertem Auto-Login gespeichert – ausschließlich im Betriebssystem-Keyring.
- **Externe KI / Cloud-Sync:** Bekommen nur das, was du explizit abfragst oder in deinen Cloud-Ordner synchronisieren lässt.

</details>

<details>
<summary><b>Problemlösung</b></summary>

- **„Sitzung abgelaufen“:** Noch einmal auf **Mit TU anmelden** klicken.
- **Leeres Fenster unter Windows:** „Microsoft Edge WebView2 Runtime“ installieren.
- **Auto-Login scheitert:** 2FA-Code mit dem Handy abgleichen, Systemuhr prüfen, nach Passwortänderung neu speichern.
- **TISS-Kalender leer:** In TISS einen neuen Kalender-Link generieren und neu eintragen.
- **Keine Videos:** Der Kurs hat keine Aufzeichnungen in TUWEL.
- **NVIDIA-GPU nicht erkannt (Windows):** Aktuellen NVIDIA-Treiber installieren und tu. neu starten.
- **Pfad zu lang (Windows):** tu. in einen kurzen Pfad wie `C:\tu` legen.
- **Fehlerbericht:** Unter **Einstellungen → Erweitert → Fehlerbericht** lässt sich ein anonymisierter Bericht ohne Namen, Noten und Passwörter erstellen. Logs liegen in `~/.tuwel-helper` (`*.log`).

Mehr dazu in [SETUP_TUTORIAL.md](SETUP_TUTORIAL.md#etwas-klappt-nicht).

</details>

<details>
<summary><b>Aktueller Teststand (Linux, Apple Silicon, Doppelstudium)</b></summary>

- **Linux:** Getestet in einer Ubuntu-24.04-VM (GNOME) ohne echte TU-Anmeldung. Andere Distributionen sind noch ungetestet.
- **Apple Silicon (M1 und neuer):** Bisher nur auf einem Intel-Mac in einer VM getestet.
- **Doppelstudium:** Noch nicht mit echten TISS-Daten getestet.

Falls dabei etwas hakt, mach bitte einfach ein [Issue](https://github.com/ZaHando1999/tu/issues) auf.

</details>

<details>
<summary><b>Drittanbieter & Lizenzen</b></summary>

- **UI-Schrift:** Manrope © 2018 The Manrope Project Authors (SIL OFL 1.1).
- **Schriften für Begleiter-Szenen** (unverändert von [Google Fonts](https://github.com/google/fonts), alle SIL OFL 1.1): Lemonada, Limelight, Creepster, Lobster, Cabin Sketch, Graduate, Bubblegum Sans, Kaushan Script, Emilys Candy, Courgette, Bangers, Audiowide, Press Start 2P, Berkshire Swash, Ranchers, Almendra.
- **Python-Abhängigkeiten** (werden bei der Einrichtung geladen, direkte Pakete):
  - MIT: FastAPI, faster-whisper, MCP, PyOTP, keyring, ONNX Runtime, Anthropic, mlx-whisper
  - BSD-3-Clause: Uvicorn, PyAV, pywebview, pypdf
  - Apache-2.0: Playwright, Requests, OpenCV · Apache-2.0 / BSD-3-Clause: cryptography
  - MIT-CMU: Pillow · BSD-3-Clause u. a.: NumPy
  - [LGPLv3: pystray](https://pypi.org/project/pystray/) · NVIDIA-Bedingungen: optionale CUDA-Bibliotheken ([cuBLAS](https://developer.nvidia.com/cuda-toolkit), [cuDNN](https://developer.nvidia.com/cudnn))
- Mitgelieferte Binaries wie FFmpeg sowie separat geladene Browser und Modelle unterliegen ihren jeweiligen Lizenzen.

</details>

---

## English

A local desktop app for TU Wien students. It brings TUWEL, TISS, your university inbox, and lecture recordings into one place – running completely on your own machine with no telemetry. Available for Windows, macOS, and Linux; switch the language on first launch or under **Settings → Appearance**.

### Install

**Windows 10/11:** Download and run [tu-Setup.exe](https://github.com/ZaHando1999/tu/releases/latest/download/tu-Setup.exe). If Windows SmartScreen appears, click **More info → Run anyway**.

**macOS:** Run in **Terminal**:

```bash
curl -fsSL [https://github.com/ZaHando1999/tu/releases/latest/download/install_mac.sh](https://github.com/ZaHando1999/tu/releases/latest/download/install_mac.sh) | bash
```

*(Updating from 1.5.1 on Mac? Run this once; future updates work from inside the app.)*

**Linux (64-bit):** Run in a terminal (use `wget -qO-` instead of `curl -fsSL` if `curl` isn't installed):

```bash
curl -fsSL [https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh](https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh) | bash
```

Opens in a native window if your system provides GTK/WebKit for Python 3.12 (e.g. Ubuntu 24.04), otherwise in your default browser. Uninstall with `bash ~/.local/share/tu/install_linux.sh --uninstall`.

tu. is a free, private hobby project. If you find it useful, you can optionally [support it on Ko-fi](https://ko-fi.com/zahando1999).

<details>
<summary><b>Overview & notes</b></summary>

- **Today & deadlines:** Upcoming deadlines, submission status, TISS calendar, custom deadlines, and `Ctrl+K` / `⌘K` quick search across everything.
- **Local lecture transcription:** Downloads recordings, transcribes them locally with slide captures, and lets you bookmark lines or export Anki cards.
- **Exams & grades:** Exam hub (materials, bookmarks, past reviews, room/seat), ECTS-weighted GPA, grade simulator, and points-needed-to-pass calculation.
- **Degree planning & files:** Bulk course file downloads, short course names, saved courses for next semester, exercise-group clash checks, and ECTS targets.
- **Focus & companions:** Study timer, 7 themes, and 23 companions unlocked via focus time, completed deadlines, and achievements.
- **Auto-login & browser extension:** Keeps sessions alive in the background (credentials stay strictly in your OS keyring). Note: Firefox drops the extension on exit; Safari requires re-enabling "Allow unsigned extensions" after restart.
- **MCP support:** Connect Claude, ChatGPT, and other MCP clients to query your courses, deadlines, and transcripts.
- **Not tested yet:** Linux distros other than Ubuntu 24.04 (tested in a VM), Apple Silicon Macs (tested on an Intel Mac VM), and double degrees with real TISS data.

Unofficial student project, not affiliated with TU Wien. In case of doubt, TISS and TUWEL are always authoritative.

</details>

---

## Copyright

**© ZaHando1999 – All Rights Reserved**

- **Erlaubt:** tu. privat und nicht-kommerziell kostenlos nutzen und den Link zum Release teilen.
- **Nur mit Zustimmung:** tu. oder Teile davon weitergeben, verändert veröffentlichen, kommerziell nutzen oder die Credits entfernen.
- Bausteine von Drittanbietern behalten ihre eigenen Lizenzen (siehe „Drittanbieter & Lizenzen“ oben). Vollständiger Text in [LICENSE](LICENSE).

You may use tu. for free for private, non-commercial purposes. Redistributing copies, publishing modified versions, commercial use, or removing credits requires permission.

Nutzung auf eigene Verantwortung. Beachte die Nutzungsbedingungen der TU Wien und das Urheberrecht: Aufzeichnungen, Transkripte und Folien sind nur für dein eigenes Studium bestimmt – nicht weitergeben oder veröffentlichen.
