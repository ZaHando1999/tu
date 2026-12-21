<div align="center">

<img src="logo.png" alt="tu. Logo" width="110" />

# tu.

**Desktop-App für das Studium an der TU Wien**  
TUWEL, TISS und Outlook in einer Anwendung, komplett lokal auf dem eigenen Rechner.

[![Release](https://img.shields.io/badge/Release-1.4.0-2f81f7?style=flat-square)](https://github.com/ZaHando1999/tu/releases/tag/v1.4.0)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=flat-square&logo=windows&logoColor=white)](https://github.com/ZaHando1999/tu/releases/download/v1.4.0/tu-Setup.exe)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20%2F%20Intel-8957e5?style=flat-square&logo=apple&logoColor=white)](https://github.com/ZaHando1999/tu/releases/download/v1.4.0/tu-clean.zip)
[![Sprache](https://img.shields.io/badge/Sprache-DE%20%2F%20EN-2ea44f?style=flat-square)](#-english)

[🇩🇪 Deutsch](#-deutsch) · [🇬🇧 English](#-english)

</div>

---

## 🇩🇪 Deutsch

**tu.** ist aus dem normalen TU-Wien-Alltag entstanden. Statt jeden Tag fünf verschiedene Tabs offen zu haben und sich ständig neu anzumelden, bündelt die App Kurse, Fristen, Termine, Noten und Mails an einem Ort.

Alle Daten werden direkt lokal auf dem eigenen Gerät verarbeitet. Es gibt keinen externen Server dazwischen.

> **Inoffizielles Studierenden-Projekt:** **tu.** ist ein privates Projekt und steht in keiner offiziellen Verbindung zur TU Wien. Die App läuft unter Windows und macOS. Falls Fehler auffallen oder etwas fehlt, können diese jederzeit gemeldet werden.

Vor dem Erstellen eines neuen Reports lohnt sich ein kurzer Blick in die bestehenden [Issues](https://github.com/ZaHando1999/tu/issues). Bei Fehlermeldungen hilft eine kurze Angabe zum Betriebssystem (Windows oder macOS) und an welcher Stelle das Problem auftritt.

[Download v1.4.0](https://github.com/ZaHando1999/tu/releases/latest) · [Einblick](#einblick) · [Installation](#installation) · [Hinweise für macOS](#hinweise-für-macos) · [Datenschutz & Updates](#funktionsweise-und-datenschutz)

> **Offizielle Downloads:** **tu.** sollte ausschließlich über die [Releases-Seite dieses Repositories](https://github.com/ZaHando1999/tu/releases) heruntergeladen werden.

---

### Einblick

#### Dashboard („Heute“)
<p align="center">
  <img src="dashboard.jpeg" alt="tu. Dashboard" width="90%" />
</p>

Die Startseite zeigt die aktuelle Woche auf einen Blick. Links stehen die nächsten Abgaben aus TUWEL, in der Mitte die kommenden Termine aus TISS. Unten wird der aktuelle ECTS-Fortschritt im Semester angezeigt. Oben rechts gibt es zusätzlich einen 25-Minuten-Fokus-Timer und einen kleinen Begleiter, der anzeigt, ob gerade etwas Dringendes ansteht.

#### Postfach (TU-Outlook)
<p align="center">
  <img src="postfach.jpeg" alt="tu. Postfach" width="90%" />
</p>

Hier landen alle TU-Outlook-Mails direkt in der App – inklusive vollständiger E-Mail-Ansicht mit lokalem Cache und Tracking-Schutz. Über die Filter (*Relevant*, *Kurse*, *Ungelesen*) gehen wichtige Nachrichten nicht zwischen den ganzen TUWEL-Meldungen unter. Auf Wunsch prüft die App das Postfach automatisch im Hintergrund und benachrichtigt bei neuen Mails. Zum Antworten lässt sich jede Mail mit einem Klick im normalen Outlook öffnen.

#### Weitere Funktionen
Neben Dashboard und Postfach sind noch ein paar weitere Bereiche eingebaut:
- **Windows-Autostart & System-Tray:** Auf Wunsch startet **tu.** automatisch (auch minimiert) mit Windows und läuft unauffällig im Hintergrund weiter.
- **Deutsch & Englisch:** Vollständige Unterstützung für beide Sprachen – wählbar direkt bei der Ersteinrichtung oder jederzeit in den Einstellungen.
- **Automatische Updates:** Beim Start prüft die App automatisch über GitHub Releases auf neue Versionen (inkl. SHA-256-Prüfung, Schritt-für-Schritt-Hilfe für macOS und Offline-Fallback).
- **Kurse und Aufzeichnungen:** Alle TUWEL-Kurse gesammelt mit Dateien, Bewertungen, direktem VoWi-Link und Zugriff auf Vorlesungsaufzeichnungen (inklusive Transkription zum Nachlesen).
- **Fristen, Kalender und Noten:** Eigene Ansichten für alle Deadlines, den Stundenplan und die bisherigen Zeugnisse.
- **Schnellsuche (`Strg + K`):** Direkter Sprung zu Kursen, Terminen oder einzelnen Bereichen der App.
- **Browser-Erweiterung (optional):** Verbindet die App bei Bedarf direkt mit Chrome, Brave, Edge, Arc oder Firefox.

---

### Installation

#### Windows
1. [`tu-Setup.exe`](https://github.com/ZaHando1999/tu/releases/download/v1.4.0/tu-Setup.exe) aus dem aktuellen Release herunterladen.
2. Die Datei per Doppelklick starten und dem Installer folgen.
3. Danach ist **tu.** ganz normal über das Startmenü erreichbar.

#### macOS
1. [`tu-clean.zip`](https://github.com/ZaHando1999/tu/releases/download/v1.4.0/tu-clean.zip) herunterladen und entpacken.
2. Den entpackten Ordner `tu` am besten nach **Dokumente** (`~/Documents/tu`) verschieben und nicht direkt aus dem `Downloads`-Ordner starten.
3. `tu..app` (oder `Start_Mac.command`) starten. Im Ordner liegt für den ersten Start außerdem die Datei `ZUERST LESEN (Mac).txt`.

---

### Hinweise für macOS

- **Erster Start (Gatekeeper / App Translocation):** Da die App nicht über einen kostenpflichtigen Apple-Developer-Account signiert ist, kann macOS den ersten Start blockieren oder melden, dass `tu..app` neben `desktop.py` liegen muss. Einmalig im Terminal die Quarantäne entfernen löst das Problem:
  ```bash
  xattr -dr com.apple.quarantine ~/Documents/tu/tu..app ~/Documents/tu/Start_Mac.command
  ```

---

### Funktionsweise und Datenschutz

- **Komplett lokal:** Zugangsdaten, Kurse, Noten, Mails und Dateien bleiben ausschließlich auf dem eigenen Gerät. Es gibt kein Tracking und keinen eigenen Server.
- **Update-Prüfung:** Beim Start ruft **tu.** lediglich die Datei `version.json` aus diesem GitHub-Repository ab, um zu prüfen, ob ein Update verfügbar ist. Ohne Internetverbindung startet die App ganz normal im Offline-Modus.

---

## 🇬🇧 English

**tu.** was built out of everyday student life at TU Wien. Instead of keeping five different tabs open and logging in over and over again, the app brings your courses, deadlines, schedule, grades, and emails together in one place.

All data is processed locally on your own device — there is no external server in between.

> **Unofficial Student Project:** **tu.** is a private project and is not officially affiliated with TU Wien. Available for Windows and macOS. If you run into bugs or miss a feature, feel free to open an [Issue](https://github.com/ZaHando1999/tu/issues) (please include your OS and where the issue occurs).

[Download v1.4.0](https://github.com/ZaHando1999/tu/releases/latest) · [Features](#features) · [Installation (EN)](#installation-en) · [Privacy & Updates](#privacy-and-updates)

---

### Features

- **Dashboard ("Today"):** Upcoming TUWEL deadlines, TISS schedule, semester ECTS progress, a 25-minute focus timer, and a study companion at a glance.
- **Inbox (TU Outlook):** Read full TU emails directly inside the app (with local cache, tracking protection, and smart filters: *Relevant*, *Courses*, *Unread*), plus optional automatic background checks with notifications. Open any email in Outlook with one click to reply.
- **Windows Autostart & System Tray:** Optionally launch **tu.** automatically with Windows (including minimized startup) and keep it running quietly in the background.
- **German & English:** Full bilingual interface — choose your language during onboarding or switch anytime in Settings.
- **Automatic Updates:** Automatically checks GitHub Releases on startup (with SHA-256 verification, step-by-step macOS guidance, and offline fallback).
- **Courses & Recordings:** All TUWEL courses with files, grades, direct VoWi links, and lecture recordings (including transcripts).
- **Quick Search (`Ctrl + K`):** Jump straight to any course, deadline, or section.
- **Browser Extension (optional):** Connects the app directly with Chrome, Brave, Edge, Arc, or Firefox.

---

### Installation (EN)

#### Windows
1. Download [`tu-Setup.exe`](https://github.com/ZaHando1999/tu/releases/download/v1.4.0/tu-Setup.exe) from the latest release.
2. Run the installer and follow the steps.
3. Launch **tu.** from the Start Menu.

#### macOS
1. Download and extract [`tu-clean.zip`](https://github.com/ZaHando1999/tu/releases/download/v1.4.0/tu-clean.zip).
2. Move the extracted `tu` folder to **Documents** (`~/Documents/tu`) instead of running it from `Downloads`.
3. Launch `tu..app` (or `Start_Mac.command`). If macOS blocks the first launch (Gatekeeper), remove the quarantine flag once via Terminal:
   ```bash
   xattr -dr com.apple.quarantine ~/Documents/tu/tu..app ~/Documents/tu/Start_Mac.command
   ```

---

### Privacy and Updates

- **Local-first:** Your credentials, courses, grades, emails, and files stay on your machine. No telemetry, no external backend.
- **Update Check:** On startup, **tu.** only fetches `version.json` from this GitHub repository to check for new versions. If you are offline, the app starts normally.
