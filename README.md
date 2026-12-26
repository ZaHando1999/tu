<div align="center">

<img src="logo.png" alt="tu. Logo" width="110" />

# tu.

**Dein Studium an der TU Wien. An einem Ort.**

TUWEL, TISS, Postfach, Fristen, Noten und Vorlesungsaufzeichnungen – in einer lokalen Desktop-App für Windows, macOS und Linux.

[![Release](https://img.shields.io/badge/Release-2.1.0-2f81f7?style=flat-square)](https://github.com/ZaHando1999/tu/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=flat-square&logo=windows&logoColor=white)](#windows)
[![macOS](https://img.shields.io/badge/macOS-Intel%20%2F%20Apple%20Silicon-8957e5?style=flat-square&logo=apple&logoColor=white)](#macos)
[![Linux](https://img.shields.io/badge/Linux-64--Bit-E95420?style=flat-square&logo=linux&logoColor=white)](#linux)
[![Sprache](https://img.shields.io/badge/DE%20%2F%20EN-2ea44f?style=flat-square)](#english)

[Download](#download-tu) · [Deutsch](#deutsch) · [English](#english) · [Installationsanleitung](SETUP_TUTORIAL.md) · [Alle Releases](https://github.com/ZaHando1999/tu/releases)

</div>

---

<a id="download-tu"></a>
## Download tu.

**Wähle dein Betriebssystem und lade genau die passende Datei herunter.** Du brauchst kein GitHub-Konto und musst den Quellcode nicht herunterladen.

| Dein Gerät | Richtiger Download | Danach |
|---|---|---|
| **Windows 10 / 11** | [**tu-Setup.exe herunterladen**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-Setup.exe) | Datei im Download-Ordner öffnen und den Installationsassistenten durchlaufen. |
| **macOS (Intel / Apple-Chip)** | [**tu-clean.zip herunterladen**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip) | ZIP entpacken. Am einfachsten installierst du anschließend mit einem einzigen Terminal-Befehl – siehe [macOS](#macos). |
| **Linux (64 Bit)** | [**tu-clean.zip herunterladen**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip) | Empfohlen: ein Installationsbefehl im Terminal – siehe [Linux](#linux). Das ZIP ist die manuelle Alternative. |

**Noch einfacher:** [Alle Downloads der neuesten Version öffnen](https://github.com/ZaHando1999/tu/releases/latest). Die Links oben führen direkt zu den benötigten Dateien. Auf GitHub musst du nicht auf **Code → Download ZIP** klicken: Das wäre der Quellcode, nicht das fertige Programm.

> **Wichtig:** Für macOS und Linux gibt es derzeit keinen separaten `.dmg`-, `.deb`- oder `.AppImage`-Installer. Verwende dort das ZIP-Paket oder den beschriebenen Installationsbefehl.

---

## Deutsch

**tu.** bündelt deinen Studienalltag: Kurse, Abgaben, Noten, Prüfungen, Mails und Vorlesungsaufzeichnungen. Die App läuft auf deinem eigenen Rechner. Sie enthält keine Telemetrie oder Analytics und ist ein inoffizielles Studierendenprojekt – keine offizielle Anwendung der TU Wien.

<p align="center">
  <img src="dashboard.jpeg" alt="tu. Dashboard mit Fristen und Studienübersicht" width="90%" />
</p>
<p align="center">
  <img src="postfach.jpeg" alt="tu. Postfach" width="90%" />
</p>

### Was du mit tu. machen kannst

- **Startseite und Fristen:** Sieh, was heute und als Nächstes wichtig ist. Dazu gehören Abgabestatus, Übungsblätter, dein TISS-Kalender und eigene Fristen – auch direkt aus Mails. Mit `Strg+K` (macOS: `⌘K`) findest du Kurse, Fristen, Prüfungen, Noten und vieles mehr.
- **Vorlesungen lokal transkribieren:** Lade TUWEL-Aufzeichnungen herunter, erstelle lokal durchsuchbare Transkripte und erfasse Folienbilder. Merke wichtige Stellen mit Notizen und exportiere sie als Anki-Karten.
- **Prüfungen und Noten:** Sammle Unterlagen, gemerkte Stellen, frühere Testauswertungen, Prüfungsraum, erlaubte Hilfsmittel und Sitzplatz an einem Ort. Berechne deinen ECTS-gewichteten Schnitt, simuliere Noten und lass dir ausrechnen, wie viele Punkte dir noch auf eine positive Note fehlen.
- **Studienplanung und Kurse:** Lade Kursdateien gesammelt herunter, vergib Kurznamen wie „ADM“, merke dir LVAs für das nächste Semester, prüfe Übungsgruppen auf Überschneidungen und plane ECTS-Ziele.
- **Postfach und Login:** Lies TU-Mails nach Kursen sortiert. tu. kann deine TU-Sitzung im Hintergrund aktiv halten. Mit der Browser-Erweiterung bleibst du auch in Chrome, Edge, Firefox oder Safari angemeldet.
- **Fokus und Begleiter:** Nutze den Fokus-Timer – auf Wunsch je Kurs –, wähle aus 7 Farbthemen und schalte 23 Begleiter durch Fokuszeit, erledigte Fristen und Erfolge frei.
- **KI-Anbindung (MCP):** Verbinde unterstützte KI-Apps, um Fragen zu deinen Kursen, Fristen und Transkripten zu stellen.

---

## Installation

Die Downloads oben sind die direkten Links zu den fertigen Dateien. Hier steht Schritt für Schritt, was du nach dem Download machen musst.

### Windows

**Windows 10 / 11 – empfohlen: Setup-Datei**

1. Klicke auf [**tu-Setup.exe herunterladen**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-Setup.exe).
2. Öffne deinen Ordner **Downloads** und doppelklicke auf `tu-Setup.exe`.
3. Folge dem Installationsassistenten: **Weiter → Installieren → Fertigstellen**.
4. Beim allerersten Start lädt tu. noch benötigte Komponenten herunter. Das sind ungefähr 1 GB; mit einer NVIDIA-Grafikkarte kann es mehr sein. Lass den Vorgang vollständig abschließen.
5. Starte tu. über das Startmenü oder das Desktop-Symbol.

**Windows zeigt „Windows protected your PC“ / „Der Computer wurde durch Windows geschützt“?**

Prüfe zuerst, dass du die Datei über den direkten Link oben oder die [offizielle Release-Seite](https://github.com/ZaHando1999/tu/releases/latest) geladen hast. Wenn Windows den üblichen SmartScreen-Reputationshinweis zeigt, kannst du **Weitere Informationen → Trotzdem ausführen** wählen. Auf verwalteten Geräten oder bei aktivierter Smart App Control kann Windows die App trotzdem blockieren. Deaktiviere dafür weder SmartScreen noch den Virenschutz.

<details>
<summary><b>Alternative: Windows ohne Installer (ZIP)</b></summary>

1. Lade [**tu-clean.zip herunterladen**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip).
2. Klicke mit der rechten Maustaste auf die ZIP-Datei und wähle **Alle extrahieren**. Entpacke sie vollständig in einen kurzen Ordner, zum Beispiel `C:\tu` oder `D:\Uni\tu`. Starte die App nicht direkt aus dem ZIP-Archiv.
3. Öffne den entpackten Ordner und doppelklicke auf `Start_Windows.bat`.
4. Beim ersten Start lädt tu. die benötigten Komponenten und – falls vorhanden – NVIDIA-Bibliotheken herunter.

Der Installer installiert normalerweise ohne Administratorrechte nach `%LOCALAPPDATA%\Programs\tu`.

</details>

<details>
<summary><b>Windows: Wenn tu. nicht startet</b></summary>

- Starte `Start_Windows.bat` im Programmordner mit dem Zusatz `debug`, um die Konsolenausgabe zu sehen.
- Bei einem leeren App-Fenster prüfe die [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
- Bei einem SmartScreen-Hinweis prüfe die Downloadquelle. Eine vollständige Sperre durch Smart App Control oder eine Geräteverwaltung lässt sich nicht durch „Trotzdem ausführen“ umgehen.

</details>

### macOS

**Intel und Apple Silicon**

Voraussetzungen: macOS 13 oder neuer auf Intel-Macs, macOS 14 oder neuer auf Macs mit Apple-Chip (M1 oder neuer) und ungefähr 3,5 GB freier Speicherplatz.

**Empfohlen: mit einem Terminal-Befehl installieren**

1. Öffne **Terminal**. Drücke `⌘ + Leertaste`, tippe `Terminal` und drücke Enter.
2. Kopiere die vollständige Zeile unten, füge sie in Terminal ein und drücke Enter:

   ```bash
   curl -fsSL https://github.com/ZaHando1999/tu/releases/latest/download/install_mac.sh | bash
   ```

3. Warte, bis Download und Einrichtung abgeschlossen sind. Das Skript lädt das aktuelle Paket, prüft den Download, installiert tu. unter `~/Applications/tu` und startet die App.
4. Fragt macOS nach Zugriff auf **Dokumente**, wähle **Erlauben**. Dort kann tu. Studienunterlagen und Transkriptionsdateien ablegen.

Das Skript benötigt kein `sudo` und sollte kein Administratorpasswort verlangen. Bei einem fehlgeschlagenen Update wird die vorherige Version wiederhergestellt. Einstellungen und Studieninhalte bleiben bei einem normalen Update erhalten.

**Du aktualisierst von Version 1.5.1 oder älter?** Führe den Befehl oben einmal aus. Ab Version 1.6.0 kannst du Updates direkt in tu. starten.

<details>
<summary><b>Alternative: macOS ohne Terminal aus dem ZIP starten</b></summary>

1. Lade [**tu-clean.zip herunterladen**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip).
2. Öffne die ZIP-Datei im Ordner **Downloads**. macOS entpackt sie.
3. Lege den entpackten Ordner `tu` zum Beispiel in **Dokumente**.
4. Öffne den Ordner `tu` und doppelklicke auf **`tu..app`**.
5. Blockiert macOS den Start mit dem Hinweis, dass der Entwickler nicht verifiziert werden kann, öffne **Systemeinstellungen → Datenschutz & Sicherheit**. Wähle im Sicherheitsbereich **Dennoch öffnen** / **Open Anyway**, sofern macOS diese Option anbietet. Bestätige die Rückfrage und öffne `tu..app` erneut.
6. Lass die App im Ordner `tu`. Du kannst einen Alias im Programme-Ordner anlegen, aber verschiebe die App selbst nicht aus ihrem Ordner.

**Sicherheitshinweis:** Hebe die Gatekeeper-Sperre nur auf, wenn du das ZIP direkt aus den offiziellen Releases dieses Repositories geladen hast und der Quelle vertraust. Deaktiviere Gatekeeper nicht systemweit und entferne nicht pauschal Quarantäneattribute. Die Schaltfläche **Dennoch öffnen** wird erst nach einem blockierten Startversuch angezeigt und ist nicht bei jeder Art von Fehlermeldung verfügbar. Siehe Apples [Anleitung zum sicheren Öffnen von Apps](https://support.apple.com/en-us/102445).

</details>

<details>
<summary><b>macOS: Wenn die App nicht startet oder „Dennoch öffnen“ fehlt</b></summary>

1. Versuche `tu..app` einmal zu öffnen und lies den vollständigen Wortlaut der Warnung.
2. Öffne unmittelbar danach **Systemeinstellungen → Datenschutz & Sicherheit** und prüfe den Sicherheitsbereich. Wenn **Dennoch öffnen** nicht angeboten wird, kann es sich um einen anderen Fehler handeln – etwa eine beschädigte oder unvollständige App.
3. Prüfe, ob das Paket aus den offiziellen Releases stammt und vollständig entpackt wurde. Entferne nicht blind Sicherheitsattribute und deaktiviere Gatekeeper nicht.
4. Für eine Diagnose kannst du diese Befehle im Terminal ausführen:

   ```bash
   APP="$HOME/Applications/tu/tu..app"
   xattr -lr "$APP"
   spctl --assess --type execute --verbose=4 "$APP"
   codesign --verify --deep --strict --verbose=2 "$APP"
   ```

   Diese Befehle prüfen Dateiattribute, Gatekeeper-Bewertung und Signatur. Sie ändern keine Sicherheitseinstellungen. Bei einer ZIP-Installation musst du `APP` auf den tatsächlichen Pfad zu `tu..app` setzen.
5. Wenn `Start_Mac.command` vorhanden ist, kannst du die Startausgabe so protokollieren (den ersten Pfad bei Bedarf an deinen Installationsort anpassen):

   ```bash
   cd "$HOME/Applications/tu"
   bash -x ./Start_Mac.command 2>&1 | tee "$HOME/Desktop/tu-start-debug.log"
   ```

6. Hänge den genauen Warntext und – falls vorhanden – `tu-start-debug.log` an ein [GitHub-Issue](https://github.com/ZaHando1999/tu/issues) an. Entferne vorher persönliche Pfade oder private Informationen aus Logs.

</details>

### Linux

**64 Bit**

Voraussetzungen: Ubuntu 20.04, Debian 11 oder Fedora 32 beziehungsweise neuer (64 Bit) und rund 3,5 GB freier Speicherplatz. Mit NVIDIA-Grafikkarte solltest du ungefähr 6 GB einplanen.

**Empfohlen: mit einem Terminal-Befehl installieren**

1. Öffne **Terminal**.
2. Kopiere den Befehl unten vollständig, füge ihn ins Terminal ein und drücke Enter:

   ```bash
   curl -fsSL https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh | bash
   ```

3. Wenn `curl: command not found` erscheint, verwende stattdessen:

   ```bash
   wget -qO- https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh | bash
   ```

4. Wenn dein System nach dem Passwort für den **Schlüsselbund** fragt, gib es ein. Dort können Zugangsdaten sicher gespeichert werden.

Nach der Installation findest du tu. im Anwendungsmenü. Das Skript installiert ohne `sudo` nach `~/.local/share/tu`, prüft den Paketdownload und lässt bei einem Fehler die vorherige Version bestehen.

<details>
<summary><b>Alternative: Installation aus dem ZIP</b></summary>

1. Lade [**tu-clean.zip herunterladen**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip) und entpacke die Datei.
2. Öffne Terminal und wechsle in den entpackten Ordner `tu`.
3. Starte das Installationsskript:

   ```bash
   bash install_linux.sh
   ```

</details>

<details>
<summary><b>Eigenes App-Fenster statt Browser</b></summary>

Für ein natives Fenster benötigt tu. die GTK- und WebKit-Bindings deines Systems. Auf **Ubuntu 24.04** und **Linux Mint 22** kannst du sie so installieren:

```bash
sudo apt update
sudo apt install python3-gi gir1.2-gtk-3.0 gir1.2-webkit2-4.1 gir1.2-ayatanaappindicator3-0.1
```

Fehlen diese Pakete oder verwendest du eine andere Distribution, öffnet sich tu. im Standardbrowser. Bei Chrome, Chromium, Edge und Brave kann die Oberfläche als eigenes Fenster ohne Adressleiste erscheinen. Die Funktionen bleiben ansonsten gleich.

</details>

<details>
<summary><b>Linux: Schlüsselbund, Beenden und Deinstallation</b></summary>

- **Passwörter speichern:** Dafür braucht Linux einen System-Schlüsselbund, zum Beispiel GNOME Keyring oder KWallet. Ohne verfügbaren Schlüsselbund kannst du dich weiterhin normal im Login-Fenster anmelden; lediglich das sichere Speichern der Zugangsdaten steht dann nicht zur Verfügung.
- **Beenden:** Schließe das Fenster. Wenn deine Desktop-Umgebung ein tu.-Symbol im Infobereich anzeigt, kann die App dort weiterlaufen. Über Rechtsklick → **Beenden** schließt du sie vollständig.
- **Kein Symbol sichtbar?** GNOME zeigt AppIndicator-Symbole standardmäßig nicht immer an. Eine AppIndicator-Erweiterung kann das ergänzen.
- **Deinstallieren:**

  ```bash
  bash ~/.local/share/tu/install_linux.sh --uninstall
  ```

  Einstellungen und Transkripte bleiben erhalten.
- **Protokoll:** `~/.tuwel-helper/start.log`

</details>

---

## Welche Datei ist wofür?

| Datei | Zweck |
|---|---|
| `tu-Setup.exe` | Windows: fertiger Installer. Für die meisten Windows-Nutzer die richtige Datei. |
| `tu-clean.zip` | Komplettes Programmpaket für macOS und Linux sowie manuelle Installation unter Windows. |
| `install_mac.sh` | macOS: installieren, aktualisieren und entfernen. |
| `install_linux.sh` | Linux: installieren, aktualisieren und entfernen. |
| `version.json` | Versionsinformationen und Prüfdaten für Update- und Integritätsprüfungen. Nicht selbst öffnen oder ausführen. |

**Nicht herunterladen:** `Source code (zip)` und `Source code (tar.gz)` sind automatisch von GitHub erzeugte Quellcode-Archive. Sie sind nicht die fertige App.

## Erste Schritte

Für den Start reichen die ersten zwei Schritte:

1. Klicke auf **Mit TU anmelden** und melde dich wie gewohnt über die offizielle TU-Anmeldeseite an. Beim ersten Mal öffnet sich dafür ein eigenes Fenster.
2. Öffne in tu. den Bereich **Kalender** und füge deinen TISS-Kalenderlink ein.
3. Drücke `Strg+K` (macOS: `⌘K`), um Kurse, Fristen, Noten und weitere Inhalte direkt zu finden.

Die Sprache und das Aussehen kannst du beim ersten Start oder später unter **Einstellungen → Aussehen** ändern. Die übrigen Einrichtungsoptionen kannst du überspringen und später nachholen.

**Ausführliche Schritt-für-Schritt-Anleitung:** [SETUP_TUTORIAL.md](SETUP_TUTORIAL.md)

---

## Updates, Schließen und Deinstallieren

- **Updates:** tu. prüft beim Start automatisch auf eine neue Version. Wenn ein Update bereitsteht, klicke auf **Jetzt updaten**. Einstellungen, Anmeldung und Transkripte bleiben bei normalen Updates erhalten.
- **Windows:** tu. kann nach dem Schließen des Fensters im Infobereich neben der Uhr weiterlaufen. Rechtsklick auf das Symbol → **Beenden**.
- **macOS:** Standardmäßig beendet das Schließen des Fensters tu. vollständig. Das Verhalten lässt sich unter **Einstellungen → Allgemein → Fenster & Start** ändern. Mit `⌘Q` beendest du die App.
- **Linux:** Das Verhalten hängt davon ab, ob deine Desktop-Umgebung ein Tray-/AppIndicator-Symbol anzeigt. Über dieses Symbol kannst du tu. vollständig beenden.
- **Windows deinstallieren:** **Windows-Einstellungen → Apps → Installierte Apps → tu. → Deinstallieren**. Wenn Windows fragt, ob persönliche Daten gelöscht werden sollen, beachte, dass Transkripte und Downloads separat gespeichert bleiben.
- **macOS deinstallieren:**

  ```bash
  bash ~/Applications/tu/install_mac.sh --uninstall
  ```

- **Linux deinstallieren:**

  ```bash
  bash ~/.local/share/tu/install_linux.sh --uninstall
  ```

Die Deinstallation der App löscht nicht automatisch alle Studieninhalte. App-Daten kannst du in tu. unter **Einstellungen → Erweitert → Datenschutz & Hinweise** verwalten. Transkripte, Folien, Backups und heruntergeladene Whisper-Modelle können separat erhalten bleiben. Die Browser-Erweiterung entfernst du direkt in den Einstellungen des jeweiligen Browsers.

---

## Automatischer Login und Zwei-Faktor-Authentifizierung

1. Öffne **Einstellungen → Konto & Login**.
2. Trage unter **1** deinen TU-Benutzernamen und dein Passwort ein und speichere sie.
3. Exportiere in Google Authenticator am Handy unter **Menü → Konten übertragen → Konten exportieren** nur das TU-Wien-Konto.
4. Fotografiere den QR-Code mit einem zweiten Gerät. Screenshots können von Google Authenticator blockiert werden.
5. Wähle in tu. unter **2** die Option **Bild wählen …** und anschließend **2FA einrichten**. Vergleiche den angezeigten Code mit dem Code in deiner Authenticator-App.
6. Lösche anschließend alle Fotos des QR-Codes.

**Sicherheit:** Benutzername, Passwort und 2FA-Schlüssel werden ausschließlich im Passwortspeicher des Betriebssystems abgelegt – Windows-Anmeldeinformationsverwaltung, macOS-Schlüsselbund oder Linux-Keyring – und nicht in Klartextdateien, Logs oder Backups gespeichert. tu. trägt Zugangsdaten nur auf `idp.zid.tuwien.ac.at` ein und versucht jeden Anmeldeschritt höchstens einmal.

**Wichtig:** Da Passwort und 2FA-Schlüssel auf demselben Gerät liegen, solltest du das nur auf deinem eigenen, durch eine Bildschirmsperre geschützten Rechner verwenden. Mit **Zugangsdaten löschen** entfernst du die gespeicherten Angaben wieder; deine Authenticator-App bleibt davon unberührt.

Auch ohne automatischen Login versucht tu. deine Sitzung im Hintergrund zu erneuern, solange die TU das zulässt.

---

## Browser-Erweiterung

Solange tu. läuft, kann die Erweiterung dich auch im normalen Browser auf TUWEL und TISS angemeldet halten.

**Einrichten:** Richte zuerst den automatischen Login ein. Öffne danach **Einstellungen → Konto & Login**, wähle unter **3** deinen Browser und folge den angezeigten Schritten.

| Browser | Verhalten nach dem Beenden des Browsers |
|---|---|
| Chrome, Edge, Brave, Opera, Vivaldi | Bleibt eingerichtet. Den Entwicklermodus eingeschaltet lassen und den Erweiterungsordner nicht verschieben. |
| Firefox | Temporäre Erweiterungen gehen beim Beenden verloren. Nach jedem Neustart von Firefox in tu. erneut aktivieren. |
| Safari | Bleibt eingerichtet. Safari verlangt jedoch, dass **Unsignierte Erweiterungen erlauben** nach jedem Beenden erneut aktiviert wird. Siehe [Safari-Anleitung](SETUP_TUTORIAL.md#safari-auf-dem-mac). |

- Passwort und 2FA-Schlüssel werden nicht dauerhaft im Browser gespeichert.
- Nach einem TU-Fehler pausiert die Erweiterung für 15 Minuten, nach einer manuellen Abmeldung für 30 Minuten. Du kannst sie über das Browser-Symbol wieder aktivieren.
- Nach einem tu.-Update solltest du den Browser einmal neu starten.

---

## Noten und Berechnungen

- **Gesamtschnitt:** Aus deinen TISS-Zeugnissen, gewichtet nach ECTS. Über **Was zählt?** kannst du einzelne LVAs ausblenden.
- **Kursdurchschnitt:** Entspricht dem TUWEL-Bewertungsbericht – nach Kategorien und Gewichtungen, falls vorhanden, ansonsten nach Punkten.
- **0 Punkte zählen mit.** Ein `–` in TUWEL bedeutet nur, dass eine Leistung noch nicht bewertet wurde.
- **Haupt- und Ersatztermin:** Es zählt die bessere Note.
- **Zusatzpunkte und Einträge mit 0 % Gewichtung** werden nicht eingerechnet.
- **Zwischenstände unter 50 %** bleiben grau, solange noch Teilleistungen offen sind.
- **Standard-Notenschlüssel:** Note 1 ab 87,5 %, Note 2 ab 75 %, Note 3 ab 62,5 %, Note 4 ab 50 %. Der Schlüssel lässt sich pro Kurs anpassen.

Die Berechnungen sind eine Orientierungshilfe. Maßgeblich bleiben die offiziellen Angaben in TUWEL und TISS.

---

## Speicherort und Dateien

Standardmäßig speichert tu. Studienunterlagen unter **Dokumente/TUWEL-Helper**. Den Speicherort kannst du unter **Einstellungen → Allgemein → Speicherort** ändern.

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

Daneben können `_downloads/`, `Kalender/` und `tu-backup.json` liegen. Fertig verarbeitete Videodateien werden automatisch entfernt, um Speicherplatz zu sparen. Unterbrochene Downloads können nach einem Neustart fortgesetzt werden. Lokal bearbeitete PDFs werden nicht überschrieben; neuere Fassungen legt tu. daneben ab.

---

## Lokale Transkription: Hardware und Einstellungen

tu. wählt abhängig von der verfügbaren Hardware automatisch ein Transkriptions-Backend. Die heruntergeladenen Vorlesungsvideos und die daraus erzeugten Transkripte werden lokal verarbeitet.

| Hardware | Backend | Modell |
|---|---|---|
| NVIDIA-GPU (ab ungefähr 4 GB VRAM) | `faster-whisper` (CUDA) | `large-v3-turbo` |
| Mac mit Apple Silicon | `mlx-whisper` | `whisper-large-v3-turbo` |
| Andere Systeme | `faster-whisper` (CPU) | `small` |

- **Sprache:** Deutsch, Englisch oder automatische Erkennung unter **Einstellungen → Erweitert → Transkripte**.
- **Erster Start:** Das benötigte Sprachmodell wird einmalig heruntergeladen (je nach Auswahl ungefähr 0,5–1,6 GB).
- **Folienerkennung:** tu. speichert Folienbilder, wenn sich der Bildinhalt ändert und stabil bleibt. Ohne Beamer kann die Kamera verwendet werden.
- **Optionale Umgebungsvariablen:** `TUWEL_HELPER_DEVICE=cpu|cuda`, `TUWEL_HELPER_WHISPER_MODEL=<modell>` und `TUWEL_HELPER_OUTPUT=<ordner>`. Außerdem gibt es Unterstützung für [whisper.cpp](SETUP_TUTORIAL.md#whispercpp).

---

## KI-Apps verbinden (MCP)

1. Öffne in tu. **Einstellungen → KI & Apps**.
2. Klicke bei der gewünschten Anwendung auf **Verbinden**.
3. Schließe die KI-App vollständig und starte sie neu.
4. Stelle anschließend Fragen zu deinen Kursen, Fristen oder Transkripten.

Unterstützt werden unter anderem Claude Desktop, Claude Code, die ChatGPT-App (mit Codex), Antigravity, Cursor, Windsurf, Gemini CLI und Cline. Vor einer Änderung an der jeweiligen App-Konfiguration wird automatisch ein Backup erstellt. **Trennen** entfernt nur den von tu. hinzugefügten Eintrag.

Mehr dazu: [KI-Apps verbinden](SETUP_TUTORIAL.md#ki-apps-verbinden).

---

## Datenschutz und Sicherheit

- **Keine Telemetrie oder Analytics.** tu. enthält keine Nutzungsanalyse.
- **Netzwerkzugriffe:** Für TU-Login, TUWEL, TISS, Vorlesungsvideos, dein Postfach (Outlook/IMAP), GitHub-Updateprüfungen und einmalige Downloads für die Einrichtung.
- **Lesender Zugriff auf TUWEL und TISS:** tu. lädt Informationen herunter, übermittelt dort aber keine Abgaben, sendet keine Mails und löscht keine TU-Inhalte.
- **Anmeldung:** Die Anmeldung erfolgt über die offizielle TU-Seite. Ein Fenster öffnet sich, wenn eine Eingabe nötig ist. Die Sitzung wird lokal gespeichert und beim Abmelden entfernt.
- **Passwörter:** Werden nur bei aktiviertem automatischem Login im sicheren Passwortspeicher deines Betriebssystems abgelegt.
- **Externe KI und Cloud-Synchronisierung:** Eine verbundene KI-App erhält die Informationen, die du ihr über MCP zur Verfügung stellst. Cloud-Dienste erhalten Dateien nur, wenn du selbst einen entsprechenden synchronisierten Speicherort verwendest.
- **Studienunterlagen:** Beachte die Nutzungsbedingungen der TU Wien und das Urheberrecht. Aufzeichnungen, Transkripte und Folien sind für dein eigenes Studium bestimmt und dürfen nicht ohne entsprechende Rechte weitergegeben oder veröffentlicht werden.

---

## Problemlösung

| Problem | Was du versuchen kannst |
|---|---|
| **„Sitzung abgelaufen“** | Klicke erneut auf **Mit TU anmelden**. |
| **Leeres Fenster unter Windows** | Prüfe die Installation der [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/), starte tu. danach neu. |
| **SmartScreen blockiert den Installer** | Prüfe die Downloadquelle. Bei einem normalen SmartScreen-Reputationshinweis: **Weitere Informationen → Trotzdem ausführen**. Bei einer vollständigen Sperre durch Smart App Control oder eine Geräteverwaltung kann nur die zuständige Administration helfen. |
| **macOS blockiert den Start** | Lies den vollständigen Warntext. Bei einem Gatekeeper-Hinweis kann **Systemeinstellungen → Datenschutz & Sicherheit → Dennoch öffnen** verfügbar sein. Siehe [macOS-Fehlerdiagnose](#macos). |
| **Auto-Login scheitert** | Vergleiche den 2FA-Code mit deinem Handy, prüfe Datum und Uhrzeit und speichere nach einer Passwortänderung die Zugangsdaten neu. |
| **TISS-Kalender bleibt leer** | Erzeuge in TISS einen neuen Kalenderlink und füge ihn in tu. erneut ein. Behandle den Link vertraulich. |
| **Keine Vorlesungsvideos** | Prüfe, ob der betreffende Kurs Aufzeichnungen in TUWEL bereitstellt. |
| **NVIDIA-GPU wird unter Windows nicht erkannt** | Installiere einen aktuellen NVIDIA-Treiber und starte tu. neu. |
| **Pfad unter Windows zu lang** | Bei der ZIP-Version einen kurzen Ordner wie `C:\tu` verwenden. |
| **Linux: natives Fenster fehlt** | Installiere die passenden GTK-/WebKit-Pakete oder verwende tu. im Browser. |

Unter **Einstellungen → Erweitert → Fehlerbericht** kannst du einen anonymisierten Fehlerbericht erstellen. Er enthält laut App keine Namen, Noten oder Passwörter. Linux-Startprotokolle liegen unter `~/.tuwel-helper/start.log`.

Weitere Hilfe: [SETUP_TUTORIAL.md – Etwas klappt nicht?](SETUP_TUTORIAL.md#etwas-klappt-nicht) · [GitHub-Issues](https://github.com/ZaHando1999/tu/issues)

---

## Teststand und bekannte Einschränkungen

- **Windows:** Installer- und ZIP-Installation sind dokumentiert.
- **Linux:** In einer Ubuntu-24.04-VM mit GNOME getestet, jedoch ohne echte TU-Anmeldung. Andere Distributionen und Desktop-Umgebungen sind noch nicht umfassend getestet.
- **macOS:** Auf einem Intel-Mac in einer virtuellen Maschine geprüft. Macs mit Apple Silicon (M1 und neuer) sind derzeit noch nicht getestet.
- **Doppelstudium:** Noch nicht mit echten TISS-Daten geprüft.

Wenn du einen Fehler findest oder eine der genannten Umgebungen testest, ist ein [GitHub-Issue](https://github.com/ZaHando1999/tu/issues) hilfreich. Bitte gib Betriebssystem, Version, Installationsweg und eine genaue Fehlerbeschreibung an. Teile keine Passwörter, 2FA-Codes oder persönlichen Kalenderlinks.

---

## Drittanbieter und Lizenzen

- **UI-Schrift:** Manrope © 2018 The Manrope Project Authors (SIL OFL 1.1).
- **Schriften für Begleiter-Szenen** (unverändert von [Google Fonts](https://github.com/google/fonts), alle SIL OFL 1.1): Lemonada, Limelight, Creepster, Lobster, Cabin Sketch, Graduate, Bubblegum Sans, Kaushan Script, Emilys Candy, Courgette, Bangers, Audiowide, Press Start 2P, Berkshire Swash, Ranchers und Almendra.
- **Python-Abhängigkeiten** (direkte Pakete, werden bei der Einrichtung geladen):
  - MIT: FastAPI, faster-whisper, MCP, PyOTP, keyring, ONNX Runtime, Anthropic, mlx-whisper.
  - BSD-3-Clause: Uvicorn, PyAV, pywebview, pypdf.
  - Apache-2.0: Playwright, Requests, OpenCV; cryptography unter Apache-2.0 / BSD-3-Clause.
  - MIT-CMU: Pillow; BSD-3-Clause unter anderem NumPy.
  - [LGPLv3: pystray](https://pypi.org/project/pystray/). Optionale CUDA-Bibliotheken unterliegen den [NVIDIA-Bedingungen](https://developer.nvidia.com/cuda-toolkit) (unter anderem cuBLAS und cuDNN).
- Mitgelieferte Programme wie FFmpeg sowie separat heruntergeladene Browser und Modelle unterliegen ihren jeweiligen Lizenzen.

---

## English

### Download tu.

Choose your operating system and use the direct download link. You do not need a GitHub account or any programming tools.

| Your device | Download | Next step |
|---|---|---|
| **Windows 10 / 11** | [**Download tu-Setup.exe**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-Setup.exe) | Open the file and follow the setup wizard. |
| **macOS (Intel / Apple silicon)** | [**Download tu-clean.zip**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip) | Extract it and follow the [macOS installation steps](#macos-1). |
| **Linux (64-bit)** | [**Download tu-clean.zip**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip) | Use the [Linux installation steps](#linux-1), or install with one Terminal command. |

[**See all files in the latest release**](https://github.com/ZaHando1999/tu/releases/latest). Do not click **Code → Download ZIP**: that downloads source code, not the app. There is currently no separate `.dmg`, `.deb` or `.AppImage` installer.

**tu.** brings your TU Wien student life together: courses, deadlines, grades, exams, university mail and lecture recordings in one desktop app. It runs on your computer without telemetry or analytics. This is an independent student project and is not affiliated with TU Wien.

<p align="center">
  <img src="dashboard.jpeg" alt="tu. dashboard" width="90%" />
</p>

### Features

- **Home and deadlines:** See what is due today and what is coming up, including submission status, exercise sheets, your TISS calendar and custom deadlines. Use `Ctrl+K` (`⌘K` on macOS) to search across courses, deadlines, exams and grades.
- **Local lecture transcription:** Download TUWEL recordings, create searchable transcripts locally, capture slides, bookmark important passages and export them to Anki.
- **Exams and grades:** Keep course materials, bookmarks, past test reviews, exam rooms, permitted aids and your seat together. Calculate your ECTS-weighted GPA, simulate grades and see how many points you still need to pass.
- **Degree planning:** Download course files in batches, use short course names, save courses for the next semester, check exercise-group clashes and plan ECTS targets.
- **Inbox and sign-in:** Read university emails by course. tu. can keep your TU session active in the background. The browser extension can also keep you signed in to TUWEL and TISS.
- **Focus and companions:** Use the focus timer, choose from 7 themes and unlock 23 companions through focus time, completed deadlines and achievements.
- **MCP integrations:** Connect supported AI apps to ask questions about your courses, deadlines and transcripts.

---

## Download & installation

Choose your operating system and download the file shown below. You do not need a GitHub account, Git or programming tools.

| Your device | Correct download | What to do next |
|---|---|---|
| **Windows 10 / 11** | [**Download tu-Setup.exe**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-Setup.exe) | Open the file in Downloads and follow the setup wizard. |
| **macOS (Intel / Apple silicon)** | [**Download tu-clean.zip**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip) | Extract the ZIP. The recommended installer uses one Terminal command; see [macOS](#macos-1). |
| **Linux (64-bit)** | [**Download tu-clean.zip**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip) | The recommended installer uses one Terminal command; see [Linux](#linux-1). The ZIP is the manual alternative. |

[**Open all downloads for the latest version**](https://github.com/ZaHando1999/tu/releases/latest). The links above go straight to the required files. Do not choose **Code → Download ZIP** on the repository page: that is source code, not the ready-to-use app.

There is currently no separate `.dmg`, `.deb` or `.AppImage` installer. macOS and Linux use the shared ZIP package or the installation command below.

### Windows

**Windows 10 / 11 – recommended: setup file**

1. Click [**Download tu-Setup.exe**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-Setup.exe).
2. Open your **Downloads** folder and double-click `tu-Setup.exe`.
3. Follow the installer: **Next → Install → Finish**.
4. On first launch, tu. downloads its required components. This is about 1 GB and may be larger when an NVIDIA GPU is present. Let it finish.
5. Start tu. from the Start menu or desktop shortcut.

**Windows SmartScreen warning**

First make sure the file came from the direct link above or the [official Releases page](https://github.com/ZaHando1999/tu/releases/latest). For the usual SmartScreen reputation warning, select **More info → Run anyway** only if you trust the download. Managed devices or Windows Smart App Control may still block the app. Do not disable SmartScreen or antivirus protection.

<details>
<summary><b>Alternative: Windows ZIP installation</b></summary>

1. Download [**tu-clean.zip**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip).
2. Right-click the ZIP file, choose **Extract All**, and extract it completely to a short folder such as `C:\tu` or `D:\Uni\tu`. Do not run the app from inside the ZIP.
3. Open the extracted folder and double-click `Start_Windows.bat`.
4. On first launch, tu. downloads the required components and, when applicable, NVIDIA libraries.

The installer normally requires no administrator rights and installs to `%LOCALAPPDATA%\Programs\tu`.

</details>

### macOS

**Intel and Apple silicon**

Requirements: macOS 13 or later on Intel Macs; macOS 14 or later on Macs with an Apple chip (M1 or later); about 3.5 GB of free disk space.

**Recommended: install with one Terminal command**

1. Open **Terminal**. Press `⌘ + Space`, type `Terminal`, then press Enter.
2. Copy the complete command below, paste it into Terminal and press Enter:

   ```bash
   curl -fsSL https://github.com/ZaHando1999/tu/releases/latest/download/install_mac.sh | bash
   ```

3. Wait for setup to finish. The script downloads the latest package, checks the download, installs tu. into `~/Applications/tu` and starts the app.
4. When macOS asks for access to **Documents**, select **Allow**. tu. can store study materials and transcription files there.

The script does not use `sudo` and should not ask for an administrator password. If an update fails, the previous version is restored. Normal updates preserve your settings and study data.

**Updating from version 1.5.1 or earlier?** Run the command above once. From version 1.6.0 onwards, you can start updates from inside tu.

<details>
<summary><b>Alternative: start from the ZIP without Terminal</b></summary>

1. Download [**tu-clean.zip**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip).
2. Open the ZIP file in **Downloads**. macOS extracts it.
3. Move the extracted `tu` folder to **Documents**, for example.
4. Open the `tu` folder and double-click **`tu..app`**.
5. If macOS blocks the app because the developer cannot be verified, open **System Settings → Privacy & Security**. Under Security, select **Open Anyway**, if macOS offers it. Confirm and open `tu..app` again.
6. Keep the app inside the `tu` folder. You can create an alias in Applications, but do not move the app bundle itself out of its folder.

Only override Gatekeeper if the ZIP came directly from this repository's official Releases page and you trust the source. Do not disable Gatekeeper globally or remove quarantine attributes indiscriminately. **Open Anyway** appears after a blocked launch attempt and is not available for every kind of error. See Apple's guide to [safely opening apps on Mac](https://support.apple.com/en-us/102445).

</details>

<details>
<summary><b>macOS troubleshooting</b></summary>

1. Try to open `tu..app` once and read the complete warning.
2. Immediately check **System Settings → Privacy & Security**. If **Open Anyway** is not offered, the problem may be a different error, such as a damaged or incomplete app.
3. Make sure the package came from the official release and was fully extracted. Do not blindly remove security attributes or disable Gatekeeper.
4. For diagnosis, run these commands in Terminal:

   ```bash
   APP="$HOME/Applications/tu/tu..app"
   xattr -lr "$APP"
   spctl --assess --type execute --verbose=4 "$APP"
   codesign --verify --deep --strict --verbose=2 "$APP"
   ```

   These commands inspect file attributes, Gatekeeper assessment and the code signature. They do not change security settings. For a ZIP installation, set `APP` to the actual path of `tu..app`.
5. If `Start_Mac.command` is present, capture its output (adjust the folder path if you installed somewhere else):

   ```bash
   cd "$HOME/Applications/tu"
   bash -x ./Start_Mac.command 2>&1 | tee "$HOME/Desktop/tu-start-debug.log"
   ```

6. Attach the exact warning and, if available, `tu-start-debug.log` to a [GitHub issue](https://github.com/ZaHando1999/tu/issues). Remove personal paths or private information from logs first.

</details>

### Linux

**64-bit**

Requirements: Ubuntu 20.04, Debian 11 or Fedora 32 and later (64-bit), with about 3.5 GB free disk space. Allow around 6 GB when using an NVIDIA GPU.

**Recommended: install with one Terminal command**

1. Open a terminal.
2. Copy the complete command below, paste it into the terminal and press Enter:

   ```bash
   curl -fsSL https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh | bash
   ```

3. If `curl: command not found` appears, use this instead:

   ```bash
   wget -qO- https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh | bash
   ```

4. If your system asks for the password for the **keyring**, enter it. tu. can use it to store credentials securely.

After installation, tu. appears in your application menu. The installer does not use `sudo`; it installs into `~/.local/share/tu`, verifies the package download and preserves the previous version if an update fails.

<details>
<summary><b>Alternative: install from the ZIP</b></summary>

1. Download [**tu-clean.zip**](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip) and extract it.
2. Open a terminal and change into the extracted `tu` folder.
3. Run the installer:

   ```bash
   bash install_linux.sh
   ```

</details>

<details>
<summary><b>Native app window instead of browser</b></summary>

A native window requires your system's GTK and WebKit bindings. On **Ubuntu 24.04** and **Linux Mint 22**, install them with:

```bash
sudo apt update
sudo apt install python3-gi gir1.2-gtk-3.0 gir1.2-webkit2-4.1 gir1.2-ayatanaappindicator3-0.1
```

If these packages are missing, or you use another distribution, tu. opens in your default browser. In Chrome, Chromium, Edge and Brave it can appear as an app-like window without an address bar. The features are otherwise the same.

</details>

<details>
<summary><b>Linux: keyring, quit and uninstall</b></summary>

- **Saving passwords:** Linux needs a system keyring such as GNOME Keyring or KWallet. Without one, you can still sign in through the normal login window, but secure credential storage is unavailable.
- **Quit:** Close the window. If your desktop environment displays a tu. tray/AppIndicator icon, the app may keep running there. Right-click the icon and select **Quit** to exit completely.
- **No tray icon?** GNOME does not always display AppIndicator icons by default. An AppIndicator extension can add support.
- **Uninstall:**

  ```bash
  bash ~/.local/share/tu/install_linux.sh --uninstall
  ```

  Your settings and transcripts are kept.
- **Startup log:** `~/.tuwel-helper/start.log`

</details>

---

## Which release file should I download?

| File | Purpose |
|---|---|
| `tu-Setup.exe` | Windows: the ready-to-run installer. The correct choice for most Windows users. |
| `tu-clean.zip` | Complete application package for macOS and Linux, and manual installation on Windows. |
| `install_mac.sh` | macOS: install, update and uninstall. |
| `install_linux.sh` | Linux: install, update and uninstall. |
| `version.json` | Version and integrity data used by update checks. You do not need to open or run it. |

**Do not download:** `Source code (zip)` and `Source code (tar.gz)` are source archives generated by GitHub. They are not the ready-to-use app.

## Updates, quit and uninstall

- **Updates:** tu. checks for updates on startup. When an update is available, click **Update now**. Normal updates preserve settings, sign-in and transcripts.
- **Windows:** tu. may keep running in the system tray after the window is closed. Right-click its icon and select **Quit**.
- **macOS:** By default, closing the window quits tu. Change this under **Settings → General → Window & Startup**. `⌘Q` quits the app.
- **Linux:** Behaviour depends on whether your desktop environment displays a tray/AppIndicator icon. Use that icon to quit completely.
- **Uninstall on Windows:** **Windows Settings → Apps → Installed apps → tu. → Uninstall**. If Windows asks whether to delete personal data, note that transcripts and downloads are stored separately.
- **Uninstall on macOS:**

  ```bash
  bash ~/Applications/tu/install_mac.sh --uninstall
  ```

- **Uninstall on Linux:**

  ```bash
  bash ~/.local/share/tu/install_linux.sh --uninstall
  ```

Uninstalling the app does not automatically delete all study files. Manage app data under **Settings → Advanced → Privacy & Notices**. Transcripts, slides, backups and downloaded Whisper models may remain separately. Remove the browser extension through the relevant browser's extension settings.

---

## Automatic sign-in and two-factor authentication

1. Open **Settings → Account & Sign-in**.
2. Under **1**, enter your TU username and password and save them.
3. In Google Authenticator on your phone, open **Menu → Transfer accounts → Export accounts** and select only the TU Wien account.
4. Photograph the QR code with a second device. Google Authenticator may block screenshots.
5. In tu., under **2**, select **Choose image…** and then **Set up 2FA**. Compare the code shown by tu. with the code in your authenticator app.
6. Delete every photo of the QR code afterwards.

**Security:** Your username, password and 2FA secret are stored only in your operating system's credential store – Windows Credential Manager, macOS Keychain or the Linux keyring – not in plain-text files, logs or backups. tu. enters credentials only on `idp.zid.tuwien.ac.at` and makes at most one attempt per sign-in step.

**Important:** Your password and 2FA secret are stored on the same device. Use this feature only on your own computer with a screen lock. **Delete credentials** removes the saved details; it does not affect your authenticator app.

Even without automatic sign-in, tu. attempts to renew your session in the background as long as TU allows it.

---

## Browser extension

While tu. is running, the extension can also keep you signed in to TUWEL and TISS in your regular browser.

Set up automatic sign-in first. Then open **Settings → Account & Sign-in**, choose your browser under **3**, and follow the instructions.

| Browser | Behaviour after closing the browser |
|---|---|
| Chrome, Edge, Brave, Opera, Vivaldi | Remains installed. Keep Developer mode enabled and do not move the extension folder. |
| Firefox | Temporary extensions are removed when Firefox closes. Enable it again from tu. after each restart. |
| Safari | Remains installed, but Safari requires **Allow Unsigned Extensions** to be enabled again after each quit. See the [Safari guide](SETUP_TUTORIAL.md#safari-auf-dem-mac). |

- Your password and 2FA secret are not stored permanently in the browser.
- After a TU error, the extension pauses for 15 minutes; after a manual sign-out, it pauses for 30 minutes. You can resume it from the browser icon.
- Restart your browser once after updating tu.

---

## Grades and calculations

- **Overall GPA:** Calculated from your TISS certificates and weighted by ECTS. Use **What counts?** to exclude individual courses.
- **Course average:** Follows the TUWEL grading report – using category weights where available, otherwise points.
- **Zero points count.** A dash (`–`) in TUWEL means that an item has not been graded yet.
- **Main and alternative exam dates:** The better grade is counted.
- **Bonus points and entries with 0% weight** are excluded.
- **Interim results below 50%** stay grey while assessment items are still outstanding.
- **Default grade scale:** Grade 1 from 87.5%, grade 2 from 75%, grade 3 from 62.5%, grade 4 from 50%. You can adjust it per course.

These calculations are intended as a guide. The official information in TUWEL and TISS remains authoritative.

---

## Files and storage

By default, tu. stores study materials under **Documents/TUWEL-Helper**. Change this under **Settings → General → Storage location**.

```text
TUWEL-Helper/
└── 202.654 Strength of Materials …/
    ├── UEBERSICHT.md                     all lectures for the course
    ├── Dateien/                          PDFs and TUWEL course materials
    └── 01 - 07.10. - Stress, Strain/
        ├── INHALT.md                     topics and slides
        ├── transkript.txt                timestamped transcript
        ├── bilder/                       slides and board images
        └── lernen/                       flashcards and study notes
```

Other folders may include `_downloads/`, `Kalender/` and `tu-backup.json`. Video files are removed after processing to save disk space. Interrupted downloads can resume after restarting. Locally edited PDFs are not overwritten; newer versions are saved beside them.

---

## Local transcription: hardware and settings

Depending on your hardware, tu. automatically selects a transcription backend. Lecture videos and generated transcripts are processed locally.

| Hardware | Backend | Model |
|---|---|---|
| NVIDIA GPU (around 4 GB VRAM or more) | `faster-whisper` (CUDA) | `large-v3-turbo` |
| Mac with Apple silicon | `mlx-whisper` | `whisper-large-v3-turbo` |
| Other systems | `faster-whisper` (CPU) | `small` |

- **Language:** German, English or automatic detection under **Settings → Advanced → Transcripts**.
- **First run:** The selected speech model is downloaded once (approximately 0.5–1.6 GB, depending on the model).
- **Slide detection:** tu. saves slide images when the image content changes and remains stable. Without a projector, the camera can be used.
- **Optional environment variables:** `TUWEL_HELPER_DEVICE=cpu|cuda`, `TUWEL_HELPER_WHISPER_MODEL=<model>` and `TUWEL_HELPER_OUTPUT=<folder>`. `whisper.cpp` is also supported; see [the setup guide](SETUP_TUTORIAL.md#whispercpp).

---

## Connect AI apps (MCP)

1. Open **Settings → AI & Apps** in tu.
2. Click **Connect** next to the app you want to use.
3. Fully quit and restart that AI app.
4. Ask questions about your courses, deadlines or transcripts.

Supported clients include Claude Desktop, Claude Code, the ChatGPT app (with Codex), Antigravity, Cursor, Windsurf, Gemini CLI and Cline. tu. creates a backup before editing an app configuration. **Disconnect** removes only the entry added by tu.

More information: [Connect AI apps](SETUP_TUTORIAL.md#ki-apps-verbinden).

---

## Privacy and security

- **No telemetry or analytics.** tu. does not include usage analytics.
- **Network access:** Used for TU sign-in, TUWEL, TISS, lecture recordings, your inbox (Outlook/IMAP), GitHub update checks and one-time setup downloads.
- **Read-only access to TUWEL and TISS:** tu. downloads information but does not submit assignments, send emails or delete TU content.
- **Sign-in:** Authentication takes place on the official TU page. A window opens when input is needed. The session is stored locally and removed when you sign out.
- **Passwords:** Stored in the operating system's secure credential store only when automatic sign-in is enabled.
- **External AI and cloud sync:** A connected AI client receives the information you explicitly make available to it through MCP. Cloud services receive files only when you choose a synced storage location.
- **Study materials:** Follow TU Wien's terms and copyright law. Recordings, transcripts and slides are intended for your own studies; do not redistribute or publish them without permission.

---

## Troubleshooting

| Problem | What to try |
|---|---|
| **“Session expired”** | Click **Sign in with TU** again. |
| **Blank window on Windows** | Check the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) and restart tu. |
| **SmartScreen blocks the installer** | Verify the download source. For a standard SmartScreen reputation warning, select **More info → Run anyway**. If Smart App Control or device management blocks it completely, contact the device administrator. |
| **macOS blocks the app** | Read the full warning. For a Gatekeeper warning, **System Settings → Privacy & Security → Open Anyway** may be available. See the [macOS troubleshooting steps](#macos). |
| **Automatic sign-in fails** | Compare the 2FA code with your phone, check the system date and time, and save your credentials again after a password change. |
| **TISS calendar is empty** | Generate a new calendar link in TISS and enter it again. Treat the link as private. |
| **No lecture videos** | Check whether the course provides recordings in TUWEL. |
| **NVIDIA GPU not detected on Windows** | Install a current NVIDIA driver and restart tu. |
| **Windows path is too long** | For the ZIP version, use a short folder such as `C:\tu`. |
| **No native window on Linux** | Install the appropriate GTK/WebKit packages or use tu. in your browser. |

Under **Settings → Advanced → Error report**, you can create an anonymised report. According to the app, it excludes names, grades and passwords. Linux startup logs are stored at `~/.tuwel-helper/start.log`.

More help: [SETUP_TUTORIAL.md – Something not working?](SETUP_TUTORIAL.md#etwas-klappt-nicht) · [GitHub Issues](https://github.com/ZaHando1999/tu/issues)

---

## Testing status and known limitations

- **Windows:** Installer and ZIP installation are documented.
- **Linux:** Tested in an Ubuntu 24.04 GNOME virtual machine, but without a real TU sign-in. Other distributions and desktop environments have not been comprehensively tested.
- **macOS:** Tested on an Intel Mac in a virtual machine. Apple silicon Macs (M1 and later) have not yet been tested.
- **Double degrees:** Not yet tested with real TISS data.

When reporting a problem, include your operating system, version, installation method and a precise description. Do not share passwords, 2FA codes or private TISS calendar links.

---

## Third-party components and licences

- **UI font:** Manrope © 2018 The Manrope Project Authors (SIL OFL 1.1).
- **Fonts used in companion scenes** (unchanged from [Google Fonts](https://github.com/google/fonts), all SIL OFL 1.1): Lemonada, Limelight, Creepster, Lobster, Cabin Sketch, Graduate, Bubblegum Sans, Kaushan Script, Emilys Candy, Courgette, Bangers, Audiowide, Press Start 2P, Berkshire Swash, Ranchers and Almendra.
- **Python dependencies** (direct packages, installed during setup):
  - MIT: FastAPI, faster-whisper, MCP, PyOTP, keyring, ONNX Runtime, Anthropic, mlx-whisper.
  - BSD-3-Clause: Uvicorn, PyAV, pywebview, pypdf.
  - Apache-2.0: Playwright, Requests, OpenCV; cryptography under Apache-2.0 / BSD-3-Clause.
  - MIT-CMU: Pillow; BSD-3-Clause including NumPy.
  - [LGPLv3: pystray](https://pypi.org/project/pystray/). Optional CUDA libraries are subject to [NVIDIA's terms](https://developer.nvidia.com/cuda-toolkit), including cuBLAS and cuDNN.
- Bundled tools such as FFmpeg and separately downloaded browsers and models are subject to their own licences.

---

## Copyright and use

**© ZaHando1999 – All Rights Reserved**

- **Permitted:** Free private, non-commercial use of tu. and sharing a link to the release.
- **Permission required:** Redistributing tu. or parts of it, publishing modified versions, commercial use or removing credits.
- Third-party components retain their own licences (see the section above). Read the complete [LICENSE](LICENSE).

Use tu. at your own risk. Always follow TU Wien's terms of use and applicable copyright law.

---

## Support the project

tu. is a free hobby project. If it helps you during the semester, you can optionally [support its development on Ko-fi](https://ko-fi.com/zahando1999).

[Report a bug](https://github.com/ZaHando1999/tu/issues) · [View releases](https://github.com/ZaHando1999/tu/releases) · [Setup tutorial](SETUP_TUTORIAL.md)
