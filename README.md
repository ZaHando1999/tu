<div align="center">

<img src="logo.png" alt="tu. Logo" width="110" />

# tu.

**Dein TU-Wien-Studium auf einen Blick**  
Kurse, Fristen, Kalender, Noten, Postfach und Vorlesungsvideos in einer App – komplett lokal auf deinem Rechner.

[![Release](https://img.shields.io/badge/Release-1.7.0-2f81f7?style=flat-square)](https://github.com/ZaHando1999/tu/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=flat-square&logo=windows&logoColor=white)](https://github.com/ZaHando1999/tu/releases/latest/download/tu-Setup.exe)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20%2F%20Intel-8957e5?style=flat-square&logo=apple&logoColor=white)](#installieren)
[![Linux](https://img.shields.io/badge/Linux-64%20Bit-E95420?style=flat-square&logo=linux&logoColor=white)](#installieren)
[![Sprache](https://img.shields.io/badge/Sprache-DE%20%2F%20EN-2ea44f?style=flat-square)](#-english)

[🇩🇪 Deutsch](#-deutsch) · [🇬🇧 English](#-english)

</div>

---

## 🇩🇪 Deutsch

### Installieren

**Windows 10/11**

1. [**tu-Setup.exe laden**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-Setup.exe) und öffnen.
2. Warnt Windows: **Weitere Informationen → Trotzdem ausführen**.

**Mac**

Programm **Terminal** öffnen, diese Zeile einfügen und Enter drücken:

```bash
curl -fsSL https://github.com/ZaHando1999/tu/releases/latest/download/install_mac.sh | bash
```

**Schon Version 1.5.1 auf dem Mac?** Führe die Zeile **einmal** aus. Danach aktualisiert sich tu. selbst.

**Linux** (64 Bit)

1. **Terminal** öffnen, diese Zeile einfügen und Enter drücken:

   ```bash
   curl -fsSL https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh | bash
   ```

2. „curl“ fehlt? Dann nimm diese:

   ```bash
   wget -qO- https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh | bash
   ```

> **Offizielle Downloads:** Lade **tu.** ausschließlich über die [Releases-Seite dieses Repositories](https://github.com/ZaHando1999/tu/releases/latest) herunter.

**Die fünf Dateien im [neuesten Release](https://github.com/ZaHando1999/tu/releases/latest)**

| Datei | Wofür |
|---|---|
| `tu-Setup.exe` | Windows: installieren und aktualisieren |
| `tu-clean.zip` | Programmpaket für Mac und Linux und zum Selbst-Einrichten |
| `install_mac.sh` | Mac: installieren, aktualisieren, entfernen |
| `install_linux.sh` | Linux: installieren, aktualisieren, entfernen |
| `version.json` | daran erkennt tu. neue Versionen |

### Das kann tu.

| Bereich | Kurz gesagt |
|---|---|
| ⚡ **Schnellsuche** | `Strg+K` (Mac: `⌘K`), zwei Buchstaben, Enter: Kurs, Frist oder Note ist offen. |
| ⏳ **Als Nächstes** | Die Startseite zeigt groß, was zuerst dran ist, mit Countdown. |
| 🎓 **Noten & ECTS** | Schnitt, ECTS und bestandene LVAs auf einen Blick. |
| 🎯 **Schnitt simulieren** | Andere Note ausprobieren und den neuen Schnitt sofort sehen. |
| 📅 **Fristen & Kalender** | Abgaben, Prüfungen und TISS-Termine, auf Wunsch mit Erinnerung. |
| 🎥 **Vorlesungen** | tu. schreibt Videos mit, speichert die Folien und macht alles durchsuchbar. |
| 📁 **Kursdateien** | Alle Unterlagen eines Kurses sehen, einzeln oder auf einmal laden. |
| ⏱️ **Fokus-Runden** | 25 Minuten lernen, dein Begleiter zählt mit. Das Tagesziel wählst du. |
| ✉️ **Postfach** | TU-Mails lesen, sortiert nach deinen Kursen. |
| 🔐 **Angemeldet bleiben** | tu. meldet dich auf Wunsch selbst an, auch im Browser. |
| 🤖 **KI-Apps** | Claude oder die ChatGPT-App nach deinen Kursen und Fristen fragen. |

Für Bachelor, Master, Diplom und Doktorat an allen Fakultäten. Dazu 7 Farbthemen und 23 Begleiter.

### Einblick

<p align="center">
  <img src="dashboard.jpeg" alt="tu. Dashboard" width="90%" />
</p>
<p align="center">
  <img src="postfach.jpeg" alt="tu. Postfach" width="90%" />
</p>

### Loslegen

1. **Mit TU anmelden** anklicken und wie gewohnt anmelden.
2. Unter **Kalender** deinen TISS-Kalender verbinden, drei kurze Schritte.
3. `Strg+K` drücken und lostippen.

Alles Schritt für Schritt: [SETUP_TUTORIAL.md](SETUP_TUTORIAL.md) · Fehler melden: [Issues](https://github.com/ZaHando1999/tu/issues)

> Inoffizielles Studierendenprojekt ohne Verbindung zur TU Wien. Alles ohne Gewähr, im Zweifel gelten TISS und TUWEL.

tu. ist ein kostenloses, privates Hobbyprojekt. Du kannst es freiwillig [über Ko-fi unterstützen](https://ko-fi.com/zahando1999).

### Mehr erfahren

<details>
<summary><b>Updates, Beenden und Entfernen</b></summary>

- **Updates:** tu. schaut bei jedem Start nach. Gibt es eine neue Version, klickst du auf **Jetzt updaten**. Den Rest macht tu. selbst,
  ohne fremde Fenster. Deine Daten bleiben.
- **Fenster schließen:** Unter Windows läuft tu. im Hintergrund weiter, das Symbol sitzt rechts unten neben der Uhr.
  Rechtsklick darauf → **Beenden**. Auf dem Mac beendet das Schließen tu. ganz, unter Linux auch, wenn deine Leiste kein Symbol zeigt.
  Ändern kannst du das unter **Einstellungen → Allgemein → Fenster & Start**.
- **Entfernen unter Windows:** Windows-Einstellungen → Apps → **tu.** → Deinstallieren.
- **Entfernen auf dem Mac:** im Terminal `bash ~/Applications/tu/install_mac.sh --uninstall`
- **Entfernen unter Linux:** im Terminal `bash ~/.local/share/tu/install_linux.sh --uninstall`
- **Alle tu.-Daten löschen:** unter **Einstellungen → Erweitert → Datenschutz & Hinweise**. Transkripte, Folien, Sicherungen
  und die Sprachpakete für Transkripte (0,5 bis 1,6 GB in `~/.cache/huggingface`) bleiben. Die Browser-Erweiterung entfernst du im Browser.

</details>

<details>
<summary><b>Windows: was das Setup macht und wie es ohne geht</b></summary>

- Das Setup braucht keine Administratorrechte und installiert nach `%LOCALAPPDATA%\Programs\tu`.
- Beim ersten Mal lädt es rund 1 GB nach, mit NVIDIA-Grafikkarte mehr. Das dauert ein paar Minuten.
- Windows warnt, weil das Setup keine gekaufte Signatur hat.
- **Ohne Setup:** [`tu-clean.zip`](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip) laden, in einen
  kurzen Pfad wie `C:\tu` entpacken und **`Start_Windows.bat`** doppelklicken.
- **Startet tu. nicht?** `Start_Windows.bat debug` zeigt alle Meldungen.

</details>

<details>
<summary><b>Mac: was die Zeile macht und wie es ohne Terminal geht</b></summary>

- Du brauchst macOS 13 (Intel) oder macOS 14 (Apple-Chip) oder neuer und rund 3,5 GB freien Speicher.
- Die Zeile lädt tu., prüft die Datei, legt alles nach `~/Applications/tu` und startet. Sie braucht kein Passwort und lässt
  deine Daten in Ruhe. Geht etwas schief, kommt die alte Version zurück.
- **Aus dem ZIP:** `tu-clean.zip` entpacken, im Terminal `bash ` tippen, die Datei `install_mac.sh` ins Fenster ziehen, Enter.
- **Ganz ohne Terminal:** den Ordner `tu` nach „Dokumente“ ziehen und darin **`tu..app`** doppelklicken. Dann
  **Systemeinstellungen → Datenschutz & Sicherheit → „Dennoch öffnen“**. Die App muss im Ordner `tu` bleiben.
- Fragt der Mac nach Zugriff auf „Dokumente“: **Erlauben**. Dort landen deine Transkripte.
- **Startet tu. nicht?** `Start_Mac.command` zeigt alle Meldungen.

</details>

<details>
<summary><b>Linux: was die Zeile macht und was dein System braucht</b></summary>

- Es klappt ab Ubuntu 20.04, Debian 11 oder Fedora 32 mit rund 3,5 GB freiem Speicher, mit NVIDIA-Grafikkarte 6 GB.
- Die Zeile lädt tu., prüft die Datei, legt alles nach `~/.local/share/tu`, trägt tu. ins Anwendungsmenü ein und startet. Sie braucht
  kein `sudo` und lässt deine Daten in Ruhe. Geht etwas schief, kommt die alte Version zurück.
- **Eigenes Fenster:** tu. nutzt dafür GTK und WebKit deines Systems. Das klappt, wenn dort Python 3.12 läuft, zum Beispiel auf Ubuntu
  24.04 oder Linux Mint 22: `sudo apt install python3-gi gir1.2-gtk-3.0 gir1.2-webkit2-4.1`. Sonst öffnet sich tu. in deinem Browser.
- **Passwörter merken:** Dafür braucht dein System einen Schlüsselbund, zum Beispiel `gnome-keyring` oder KWallet. Ohne ihn meldest du dich
  im Anmeldefenster selbst an.
- **Startet tu. nicht?** In `~/.tuwel-helper/start.log` stehen alle Meldungen.

</details>

<details>
<summary><b>Automatisch anmelden, auch mit 2FA</b></summary>

1. **Einstellungen → Konto & Login** öffnen.
2. Bei **1** Benutzername und Passwort eintragen → **Speichern**.
3. Am Handy in Google Authenticator: **☰ → Konten übertragen → Konten exportieren**, nur TU Wien anhaken.
   Den QR-Code mit einem zweiten Handy fotografieren.
4. Bei **2** auf **Bild wählen …**, dann **2FA einrichten**. Zeigt tu. denselben Code wie dein Handy, passt alles.

**Ist das sicher?** Benutzername, Passwort und 2FA-Schlüssel liegen nur im Passwortspeicher von Windows
(Anmeldeinformationsverwaltung), macOS oder Linux (Schlüsselbund), nie in Dateien. tu. trägt sie nur auf der offiziellen
TU-Anmeldeseite `idp.zid.tuwien.ac.at` ein und versucht es pro Schritt nur einmal, damit dein Konto nicht gesperrt wird.

> Passwort und 2FA-Schlüssel liegen damit auf demselben Gerät. Nutze das nur auf deinem eigenen Rechner mit
> Bildschirmsperre. **Zugangsdaten löschen** entfernt alles wieder, deine Authenticator-App funktioniert weiter.

Ohne automatische Anmeldung bleibst du auch lange angemeldet: tu. erneuert die Anmeldung im Hintergrund, solange die TU das zulässt.

</details>

<details>
<summary><b>Browser-Erweiterung: Chrome, Edge, Firefox, Safari</b></summary>

Mit der Erweiterung bist du auch in deinem normalen Browser auf TUWEL und TISS schon angemeldet, solange tu. läuft.

**Einrichten:** in tu. **Einstellungen → Konto & Login** öffnen, bei **3** auf **In Chrome einrichten**, **In Edge einrichten**
oder **In Firefox einrichten** klicken und den drei Schritten im Browser folgen. Den Rest erledigt tu.

| Browser | Bleibt sie nach dem Schließen? |
|---|---|
| Chrome, Edge, Brave, Opera, Vivaldi | **Ja.** Lass nur den **Entwicklermodus** eingeschaltet. |
| Firefox | **Nein.** Nach jedem Beenden in tu. neu einrichten. |
| Safari | **Ja,** aber „Unsignierte Erweiterungen erlauben“ nach jedem Beenden wieder einschalten. [So geht’s](SETUP_TUTORIAL.md#safari-auf-dem-mac) |

- Passwort und Codes speichert der Browser nicht. Der 2FA-Schlüssel verlässt tu. nie.
- Meldet die TU einen Fehler, macht die Erweiterung 15 Minuten Pause. Meldest du dich selbst ab, sind es 30 Minuten.
  Im tu.-Symbol des Browsers kannst du sofort weitermachen.
- Nach einem tu.-Update den Browser einmal neu starten.

</details>

<details>
<summary><b>So rechnet tu. deine Noten</b></summary>

- **Notenschnitt:** aus deinen TISS-Zeugnissen, nach ECTS gewichtet. Mit **Was zählt?** nimmst du einzelne LVAs heraus.
- **Ø je Kurs:** wie in TUWEL, mit den Gewichten aus dem TUWEL-Bewertungsbericht. Ohne Gewichte zählt tu. nach Punkten.
- **0 Punkte zählen mit.** Ein „-“ heißt in TUWEL nur: noch nicht bewertet.
- **Termin und Ersatztermin:** Die bessere Note zählt.
- **Zusatzpunkte und Einträge mit 0 % Gewicht** zählen nicht mit.
- **Zwischenstände unter 50 %** bleiben grau, solange noch Bewertungen fehlen.
- **Farben:** Sehr gut ab 87,5 %, Gut ab 75 %, Befriedigend ab 62,5 %, Genügend ab 50 %. Hat deine LVA andere Grenzen,
  änderst du den Notenschlüssel je Kurs.

</details>

<details>
<summary><b>Wo liegen meine Dateien?</b></summary>

Im Ordner **Dokumente/TUWEL-Helper**. Ändern kannst du das unter **Einstellungen → Allgemein → Speicherort**.

```
TUWEL-Helper/
└── 202.654 Festigkeitslehre …/
    ├── UEBERSICHT.md                     alle Vorlesungen des Kurses
    ├── Dateien/                          PDFs und Unterlagen aus TUWEL
    └── 01 - 07.10. - Spannung, Dehnung/
        ├── INHALT.md                     Themen und Folien
        ├── transkript.txt                Text mit Zeitangaben
        ├── bilder/                       Folien und Tafelbilder
        └── lernen/                       Lernkarten und Lernzettel
```

- Daneben liegen `_downloads/` (Updates und von der KI gespeicherte Dateien), `Kalender/` (exportierte Fristen) und deine
  Sicherung `tu-backup.json`.
- Videos löscht tu., sobald Text und Folien fertig sind. Das spart viel Platz.
- Pausierte und unterbrochene Downloads gehen dort weiter, wo sie waren, auch nach einem Neustart.
- Hast du eine Kursdatei verändert, zum Beispiel mit Notizen im PDF, bleibt sie so. Eine neue Fassung legt tu. daneben.

</details>

<details>
<summary><b>Transkripte: Tempo und Genauigkeit</b></summary>

tu. erkennt deinen Rechner und nimmt automatisch das Passende. Aufnahmen und Texte verlassen den Rechner dabei nicht.

| Rechner | Programm | Modell |
|---|---|---|
| NVIDIA-Grafikkarte ab etwa 4 GB | `faster-whisper` auf der Grafikkarte | `large-v3-turbo` |
| Mac mit Apple-Chip | `mlx-whisper` | `whisper-large-v3-turbo` |
| alle anderen | `faster-whisper` auf dem Prozessor | `small` |

- **Sprache:** Deutsch, Englisch oder automatisch, unter **Einstellungen → Erweitert → Transkripte**.
- **Erstes Mal:** tu. lädt einmalig ein Sprachpaket (0,5 bis 1,6 GB).
- **Folien:** tu. speichert ein Bild nur, wenn sich der Inhalt ändert und stehen bleibt. Ist der Beamer aus, nimmt es die Kamera.
- **Formeln und Fachbegriffe** versteht die Spracherkennung manchmal falsch. Die Folie zur selben Stelle hilft weiter.
- **Für Profis:** `TUWEL_HELPER_DEVICE=cpu|cuda`, `TUWEL_HELPER_WHISPER_MODEL=<modell>` und `TUWEL_HELPER_OUTPUT=<ordner>`
  als Umgebungsvariablen, dazu [whisper.cpp](SETUP_TUTORIAL.md#whispercpp).

</details>

<details>
<summary><b>KI-Apps verbinden: Claude, ChatGPT und Co.</b></summary>

1. **Einstellungen → KI & Apps** öffnen und bei deiner App auf **Verbinden** klicken.
2. Die KI-App ganz beenden und neu starten.
3. Fragen, zum Beispiel: *„Was muss ich diese Woche abgeben?“* oder *„Wo kam in den Vorlesungen der Satz von Bayes vor?“*

Das geht mit Claude Desktop, Claude Code, der ChatGPT-App mit Codex, Antigravity, Cursor, Windsurf, Gemini CLI und Cline.
Vorher sichert tu. die Einstellungen der KI-App, **Trennen** entfernt nur den Eintrag von tu.
Was die KI lesen darf, steht in der [Anleitung](SETUP_TUTORIAL.md#ki-apps-verbinden).

</details>

<details>
<summary><b>Datenschutz und Sicherheit</b></summary>

- **Alles läuft auf deinem Rechner.** tu. sammelt keine Nutzungsdaten.
- **Internet braucht tu.** nur für TU-Anmeldung, TUWEL, TISS, Vorlesungsvideos, Outlook oder deinen Mailanbieter, die Suche nach
  Updates auf GitHub und einmalige Downloads bei der Einrichtung.
- **Nur lesen:** tu. gibt in TUWEL und TISS nichts ab, verschickt keine Mails und löscht dort nichts.
- **Anmelden** passiert auf der offiziellen TU-Seite in einem eigenen Browserfenster. Die Anmeldung merkt sich tu. nur auf diesem
  Rechner, im Ordner `~/.tuwel-helper`. **Abmelden** löscht sie.
- **Passwörter** speichert tu. nur, wenn du die automatische Anmeldung einrichtest, und nur im Passwortspeicher des Systems.
- **KI im Internet** bekommt nur, was du ihr gibst: die Inhalte, die du verarbeiten oder abfragen lässt.
- **Cloud-Ordner:** Schaltest du ihn ein, lädt dein Cloud-Programm die Kopien ins Internet.

</details>

<details>
<summary><b>Etwas klappt nicht?</b></summary>

- **„Sitzung abgelaufen“:** noch einmal **Mit TU anmelden** klicken.
- **Fenster bleibt leer (Windows):** „Microsoft Edge WebView2 Runtime“ installieren.
- **Automatische Anmeldung klappt nicht:** den Code in tu. mit dem Handy vergleichen. Die Uhr des Rechners muss stimmen. Nach
  einer Passwortänderung neu speichern.
- **TISS-Kalender bleibt leer:** in TISS einen neuen Link erzeugen und in tu. eintragen.
- **Keine Aufzeichnungen:** Der Kurs hat keine Videos in TUWEL.
- **Grafikkarte wird nicht genutzt (Windows):** aktuellen NVIDIA-Treiber installieren und tu. neu starten.
- **Pfad zu lang (Windows):** tu. in einen kurzen Ordner wie `C:\tu` legen.
- **Fehler melden:** unter **Einstellungen → Erweitert → Fehlerbericht** eine Datei ohne Namen, Noten und Passwörter speichern.
  Protokolle liegen in `~/.tuwel-helper` (Endung `.log`).

Mehr Hilfe: [SETUP_TUTORIAL.md](SETUP_TUTORIAL.md#etwas-klappt-nicht)

</details>

<details>
<summary><b>Noch nicht getestet: Linux-Desktop, Apple-Chip und Doppelstudium</b></summary>

- **Linux:** Installation und alle Ausweichwege sind mit Nachbauten geprüft, noch nicht auf einem echten Linux-Desktop.
- **Macs mit Apple-Chip (M1 und neuer):** Geprüft ist tu. auf einem Intel-Mac in einer virtuellen Maschine.
- **Doppelstudium:** Mit echten TISS-Daten ist das noch nicht geprüft.

Stimmt etwas nicht, schreib bitte ein [Issue](https://github.com/ZaHando1999/tu/issues).

</details>

<details>
<summary><b>Drittanbieter & Hinweise</b></summary>

- **Schrift:** Manrope © 2018 The Manrope Project Authors (SIL OFL 1.1).
- **Python-Pakete** (werden bei der Einrichtung geladen, direkte Abhängigkeiten):
  - MIT: FastAPI, faster-whisper, MCP, PyOTP, keyring, ONNX Runtime, Anthropic und mlx-whisper
  - BSD-3-Clause: Uvicorn, PyAV, pywebview und pypdf
  - Apache-2.0: Playwright, Requests und OpenCV · Apache-2.0 / BSD-3-Clause: cryptography
  - MIT-CMU: Pillow · BSD-3-Clause u. a.: NumPy
  - [LGPLv3: pystray](https://pypi.org/project/pystray/) · NVIDIA-Bedingungen: optionale Bibliotheken ([cuBLAS](https://developer.nvidia.com/cuda-toolkit), [cuDNN](https://developer.nvidia.com/cudnn))
- Für mitgelieferte Programmteile wie FFmpeg sowie separat geladene Browser und Modelle gelten eigene Lizenzen.

</details>

---

## 🇬🇧 English

**Your TU Wien studies at a glance:** courses, deadlines, calendar, grades, inbox and lecture recordings in one free app for
Windows, Mac and Linux. Switch the language on first start or under **Settings → Appearance**.

**Windows 10/11:** Download and open [tu-Setup.exe](https://github.com/ZaHando1999/tu/releases/latest/download/tu-Setup.exe).
If Windows warns you, choose **More info → Run anyway**.

**Mac:** Open **Terminal**, paste this line and press Enter.

```bash
curl -fsSL https://github.com/ZaHando1999/tu/releases/latest/download/install_mac.sh | bash
```

Coming from version 1.5.1 on a Mac? Run this line **once**. After that, tu. updates itself.

**Linux (64-bit):** Open a terminal, paste this line and press Enter. No `curl`? Use `wget -qO-` instead of `curl -fsSL`.

```bash
curl -fsSL https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh | bash
```

tu. opens in its own window where your system offers GTK and WebKit for Python 3.12 (for example Ubuntu 24.04), otherwise in your browser.
To remove it, run `bash ~/.local/share/tu/install_linux.sh --uninstall`.

tu. is a free, private hobby project. You can [support it on Ko-fi](https://ko-fi.com/zahando1999) if you like.

<details>
<summary><b>What tu. does and what to know</b></summary>

- **Quick search:** press `Ctrl+K` (Mac: `⌘K`), type two letters, press Enter.
- **Up next:** Today shows your next deadline or exam with a countdown.
- **Grades:** weighted average, ECTS and passed courses. **Simulate average** shows what a different grade would change.
- **Lectures:** tu. turns recordings into text and slides on your own computer. Pause any time and continue later, even after a restart.
- **Course files:** see everything a course offers, get single files or all new ones at once.
- **Focus rounds:** study for 25 minutes, your companion keeps count. The daily goal is up to you.
- **Signed in:** tu. can sign you in, in your browser too. Passwords stay in your system’s password store.
- **Firefox** removes the extension when it quits, so set it up again in tu. In **Safari**, turn “Allow unsigned extensions” back on
  after each time you quit.
- **Not tested yet:** a real Linux desktop, Macs with Apple silicon, and double degrees with real TISS data.

Unofficial student project, not affiliated with TU Wien. If in doubt, TISS and TUWEL apply.

</details>

---

## Copyright

**© ZaHando1999 – All Rights Reserved**

- **Erlaubt:** tu. privat und nicht-kommerziell kostenlos nutzen und den Link zum Release teilen.
- **Nur mit Zustimmung:** tu. oder Teile davon weitergeben, verändert veröffentlichen, kommerziell nutzen oder die Credits entfernen.
- Bausteine von anderen behalten ihre eigenen Lizenzen, siehe „Drittanbieter & Hinweise“ oben. Der volle Text steht in [LICENSE](LICENSE).

You may use tu. for free for private, non-commercial purposes. Sharing copies, publishing changed versions, commercial use or removing
the credits needs permission.

Nutzung auf eigene Verantwortung. Beachte die Nutzungsbedingungen der TU Wien und das Urheberrecht: Aufzeichnungen, Transkripte und
Folien sind nur für dein eigenes Studium bestimmt. Gib sie nicht weiter und veröffentliche sie nicht.
