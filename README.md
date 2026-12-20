<div align="center">

<img src="logo.png" alt="tu. Logo" width="110" />

# tu.

**Desktop-App für das Studium an der TU Wien**  
TUWEL, TISS und Outlook in einer Anwendung, komplett lokal auf dem eigenen Rechner.

[![Release](https://img.shields.io/badge/Release-1.2.0-2f81f7?style=flat-square)](https://github.com/ZaHando1999/tu/releases/tag/v1.2.0)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=flat-square&logo=windows&logoColor=white)](https://github.com/ZaHando1999/tu/releases/download/v1.2.0/tu-Setup.exe)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20%2F%20Intel-8957e5?style=flat-square&logo=apple&logoColor=white)](https://github.com/ZaHando1999/tu/releases/download/v1.2.0/tu-clean.zip)

</div>

**tu.** ist aus dem normalen TU-Wien-Alltag entstanden. Statt jeden Tag fünf verschiedene Tabs offen zu haben und sich ständig neu anzumelden, bündelt die App Kurse, Fristen, Termine, Noten und Mails an einem Ort.

Alle Daten werden direkt lokal auf dem eigenen Gerät verarbeitet. Es gibt keinen externen Server dazwischen.

> **Inoffizielles Studierenden-Projekt:** **tu.** ist ein privates Projekt und steht in keiner offiziellen Verbindung zur TU Wien. Die App läuft unter Windows und macOS. Falls Fehler auffallen oder etwas fehlt, können diese jederzeit gemeldet werden.

Vor dem Erstellen eines neuen Reports lohnt sich ein kurzer Blick in die bestehenden [Issues](https://github.com/ZaHando1999/tu/issues). Bei Fehlermeldungen hilft eine kurze Angabe zum Betriebssystem (Windows oder macOS) und an welcher Stelle das Problem auftritt.

[Download v1.2.0](https://github.com/ZaHando1999/tu/releases/latest) · [Einblick](#einblick) · [Installation](#installation) · [Hinweise für macOS](#hinweise-für-macos) · [Datenschutz](#funktionsweise-und-datenschutz) · [FAQ](#faq)

> **Offizielle Downloads:** **tu.** sollte ausschließlich über die [Releases-Seite dieses Repositories](https://github.com/ZaHando1999/tu/releases) heruntergeladen werden.

---

## Einblick

### Dashboard („Heute“)
<p align="center">
  <img src="dashboard.jpeg" alt="tu. Dashboard" width="90%" />
</p>

Die Startseite zeigt die aktuelle Woche auf einen Blick. Links stehen die nächsten Abgaben aus TUWEL, in der Mitte die kommenden Termine aus TISS. Unten wird der aktuelle ECTS-Fortschritt im Semester angezeigt. Oben rechts gibt es zusätzlich einen 25-Minuten-Fokus-Timer und einen kleinen Begleiter, der anzeigt, ob gerade etwas Dringendes ansteht.

### Postfach (TU-Outlook)
<p align="center">
  <img src="postfach.jpeg" alt="tu. Postfach" width="90%" />
</p>

Hier landen alle TU-Outlook-Mails direkt in der App. Über die Filter (*Relevant*, *Kurse*, *Ungelesen*) gehen wichtige Nachrichten nicht zwischen den ganzen TUWEL-Meldungen unter. Zum Antworten lässt sich jede Mail mit einem Klick im normalen Outlook öffnen.

### Weitere Funktionen
Neben Dashboard und Postfach sind noch ein paar weitere Bereiche eingebaut:
* **Kurse und Aufzeichnungen:** Alle TUWEL-Kurse gesammelt mit Dateien, Bewertungen, direktem VoWi-Link und Zugriff auf Vorlesungsaufzeichnungen (inklusive Transkription zum Nachlesen).
* **Fristen, Kalender und Noten:** Eigene Ansichten für alle Deadlines, den Stundenplan und die bisherigen Zeugnisse.
* **Schnellsuche (`Strg + K`):** Direkter Sprung zu Kursen, Terminen oder einzelnen Bereichen der App.
* **Browser-Erweiterung (optional):** Verbindet die App bei Bedarf direkt mit Chrome, Brave, Edge, Arc oder Firefox.

---

## Installation

### Windows
1. [`tu-Setup.exe`](https://github.com/ZaHando1999/tu/releases/download/v1.2.0/tu-Setup.exe) aus dem aktuellen Release herunterladen.
2. Die Datei per Doppelklick starten und dem Installer folgen.
3. Danach ist **tu.** ganz normal über das Startmenü erreichbar.

### macOS
1. [`tu-clean.zip`](https://github.com/ZaHando1999/tu/releases/download/v1.2.0/tu-clean.zip) herunterladen und entpacken.
2. Den entpackten Ordner `tu` am besten nach **Dokumente** (`~/Documents/tu`) verschieben und nicht direkt aus dem `Downloads`-Ordner starten.
3. `tu..app` (oder `Start_Mac.command`) starten. Im Ordner liegt für den ersten Start außerdem die Datei `ZUERST LESEN (Mac).txt`.

---

## Hinweise für macOS

* **Erster Start (Gatekeeper / App Translocation):** Da die App nicht über einen kostenpflichtigen Apple-Developer-Account signiert ist, kann macOS den ersten Start blockieren oder melden, dass `tu..app` neben `desktop.py` liegen muss. Einmalig im Terminal die Quarantäne entfernen löst das Problem:
  ```bash
  xattr -dr com.apple.quarantine ~/Documents/tu/tu..app ~/Documents/tu/Start_Mac.command
