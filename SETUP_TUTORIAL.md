# tu. einrichten

Nötig sind nur die ersten zwei Schritte. Der Rest geht auch später.

| Nr. | Schritt |
|---|---|
| 1 | [Installieren](#installieren) |
| 2 | [Mit TU anmelden](#mit-tu-anmelden) |
| 3 | [TISS-Kalender verbinden](#tiss-kalender-verbinden) |
| 4 | [Automatisch anmelden](#automatisch-anmelden) |
| 5 | [Browser-Erweiterung](#browser-erweiterung) |
| 6 | [KI-Apps verbinden](#ki-apps-verbinden) |

**Danach:** [Schnellsuche](#schnellsuche) · [Noten und Simulator](#noten-und-simulator) ·
[Fristen und Erinnerungen](#fristen-und-erinnerungen) · [Vorlesungen und Lernkarten](#vorlesungen-und-lernkarten) ·
[Postfach](#postfach) · [Sicherung und Speicherplatz](#sicherung-und-speicherplatz) · [Updates](#updates) ·
[Etwas klappt nicht?](#etwas-klappt-nicht)

---

## Installieren

### Windows 10/11

1. [`tu-Setup.exe`](https://github.com/ZaHando1999/tu/releases/latest/download/tu-Setup.exe) laden und doppelklicken.
2. Warnt Windows: **Weitere Informationen → Trotzdem ausführen**.
3. **Weiter → Installieren**. Beim ersten Mal lädt das Setup rund 1 GB, das dauert ein paar Minuten.
4. **Fertigstellen** klicken. tu. liegt jetzt auf dem Desktop und im Startmenü.

<details>
<summary><b>Aktualisieren, anheften, entfernen</b></summary>

- **Aktualisieren:** in tu. auf **Jetzt updaten** klicken oder die neue `tu-Setup.exe` einfach drüber installieren.
  Einstellungen und Anmeldung bleiben.
- **An die Taskleiste anheften:** Startmenü öffnen, „tu.“ suchen, Rechtsklick → **An Taskleiste anheften**.
- **Entfernen:** Windows-Einstellungen → Apps → **tu.** → Deinstallieren. Windows fragt, ob auch deine persönlichen Daten weg
  sollen. Transkripte und Downloads bleiben immer.
- **Verknüpfung fehlt?** `Start_Windows.bat` im Programmordner einmal starten, dann ist sie wieder da.
- tu. liegt in `%LOCALAPPDATA%\Programs\tu` und braucht keine Administratorrechte.

</details>

<details>
<summary><b>Ohne Setup, aus dem ZIP</b></summary>

1. [`tu-clean.zip`](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip) laden und in einen kurzen Pfad
   **entpacken**, zum Beispiel `C:\tu` oder `D:\Uni\tu`. Nicht direkt im ZIP starten.
2. **`Start_Windows.bat`** doppelklicken. Warnt Windows: **Weitere Informationen → Trotzdem ausführen**.
3. Beim ersten Start lädt tu. alles Nötige, mit NVIDIA-Grafikkarte auch die passenden Bibliotheken.

</details>

### Mac

Du brauchst macOS 13 (Intel) oder macOS 14 (Apple-Chip) oder neuer und rund 3,5 GB freien Speicher. Die Terminal-Installation und der Start nach der ZIP-Fehlersuche wurden in einer VM mit macOS 26.7.4 auf Intel geprüft.

**Empfohlen: über das Terminal installieren**

1. Drücke **⌘ Leertaste**, suche nach **Terminal** und öffne es.
2. Kopiere die ganze Zeile aus dem Kasten. Klicke ins Terminalfenster, füge die Zeile mit **⌘ V** ein und drücke **Enter**.

   ```bash
   curl -fsSL https://github.com/ZaHando1999/tu/releases/latest/download/install_mac.sh | bash
   ```

3. Lass das Terminal offen. Beim ersten Start lädt tu. die Komponenten, die es zum Laufen braucht. Das kann ein paar Minuten dauern. Bei **Fertig** oder **Done** sollte sich das tu.-Fenster öffnen.
4. Öffne tu. später über den **Finder**. Drücke **⌘ Umschalt G**, kopiere `~/Applications/tu` in das Feld und drücke **Enter**. Doppelklicke im geöffneten Ordner auf das App-Symbol **tu.**.

Wenn du bereits eine Kopie an einem anderen Ort nutzt, zeigt dir das Terminal den Installationsordner an. Für Version 1.5.1 führst du den Befehl einmal aus. Bei späteren Updates klickst du in tu. auf **Jetzt updaten** und wartest auf den automatischen Neustart.

**Wenn die Installation stockt:** Steht im Terminal eine Fehlermeldung, helfen die letzten Zeilen bei der Fehlersuche. Meldet das Terminal **Fertig**, aber es bleibt beim Finder, versuche den Doppelklick wie in Schritt 4. Die Startmeldungen findest du in `~/.tuwel-helper/start.log`.

<details>
<summary><b>Was die Zeile macht</b></summary>

Das Skript lädt das Paket, prüft es und richtet tu. normalerweise in `~/Applications/tu` ein. Deine Einstellungen und Dateien liegen getrennt vom Programmordner. Der eingebaute Updater tauscht die Programmdateien im bisherigen Ordner aus. Bei einem Fehler während der Einrichtung kann der Installer die vorherige Version wiederherstellen und öffnen.

</details>

<details>
<summary><b>Aus dem ZIP starten und die Mac-Warnungen einordnen</b></summary>

1. Lade [`tu-clean.zip`](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip) aus dem offiziellen Release. Safari kann um Erlaubnis für den Download von `release-assets.githubusercontent.com` bitten und entpackt das ZIP je nach Einstellung automatisch. Ist noch ein ZIP da, doppelklicke es zum Entpacken.
2. Lege den **ganzen Ordner `tu`** im Finder in deinen persönlichen Ordner, außerhalb von **Downloads** und **Dokumente**. Öffne darin **tu.** (`tu..app`). Die App und `desktop.py` gehören zusammen in den Ordner `tu`.
3. Meldet macOS, dass **tu. nicht geöffnet** wurde, schließe die Meldung mit **Fertig**. Wenn du der Quelle vertraust, öffne **Systemeinstellungen → Datenschutz & Sicherheit**, scrolle zum Abschnitt **Sicherheit** und klicke bei **tu.** auf **Dennoch öffnen**. Bestätige im zweiten Dialog noch einmal mit **Dennoch öffnen**. Im VM-Test verlangte macOS danach das Passwort eines **Mac-Administratorkontos**.
4. Warte auf den Start. Beim ersten Mal richtet tu. die Komponenten ein. Wenn **Dennoch öffnen** fehlt oder du bei einer weiteren Warnung hängenbleibst, verwende die Terminal-Installation oben. Gatekeeper kann dabei eingeschaltet bleiben. [Apple erklärt die Warnungen beim Öffnen von Apps](https://support.apple.com/de-at/102445).

**Wenn tu. nach der Freigabe trotzdem meldet, es müsse neben `desktop.py` liegen**

macOS kann die heruntergeladene App aus einem temporären Ordner starten. Dann findet sie die restlichen Dateien nicht, obwohl der Ordner im Finder richtig aussieht.

1. Verschiebe **nur die App tu.** im Finder eine Ebene aus dem Ordner `tu` heraus und sofort wieder hinein. Starte sie erst wieder, wenn sie neben `desktop.py` liegt.
2. Wenn der ganze Ordner noch in **Dokumente** liegt, verschiebe ihn in deinen persönlichen Ordner. Im Test blockierte macOS unter **Dokumente** auch nach der Freigabe noch ein Startskript.
3. Doppelklicke **tu.** wieder im Ordner `tu`. Mit diesem Ablauf öffnete sich die App im VM-Test. Der direkte ZIP-Start im persönlichen Ordner wurde nicht separat mit einem frischen Download getestet. Falls tu. weiterhin nicht startet, stehen die Meldungen in `~/.tuwel-helper/start.log`.

Der Ordner **Dokumente/TUWEL-Helper** bleibt der Standardspeicher für Unterlagen und Transkripte. Fragt macOS nach Zugriff auf **Dokumente**, entscheide anhand des Speicherorts, den du für diese Dateien verwenden möchtest.

</details>

<details>
<summary><b>Beenden, Dock, Tastenkürzel, Entfernen</b></summary>

- **Beenden:** Fenster schließen oder **Cmd+Q**. Soll tu. weiterlaufen: **Einstellungen → Allgemein → Fenster & Start →
  Fenster schließen → Im Hintergrund weiterlaufen**. Ein Klick aufs Dock-Symbol holt das Fenster zurück.
- **Ins Dock:** Rechtsklick aufs Dock-Symbol → **Optionen → Im Dock behalten**.
- **Tasten:** **Cmd+K** Schnellsuche, **Cmd+1** bis **Cmd+6** Bereiche, **Cmd+,** Einstellungen.
- **Entfernen:** `bash ~/Applications/tu/install_mac.sh --uninstall`. Einstellungen und Transkripte bleiben.
- **Intel-Mac:** Transkripte rechnet der Prozessor. Das dauert länger als auf einem Apple-Chip.

</details>

### Linux

Unterstützt werden Ubuntu ab 20.04, Debian ab 11 und Fedora ab 32 (64 Bit). Plane rund 3,5 GB freien Speicher ein, mit NVIDIA-Grafikkarte etwa 6 GB. Die folgenden Schritte wurden auf Ubuntu 24.04 in einer VM geprüft.

1. Klicke unter Ubuntu unten im Dock auf **Anwendungen anzeigen**. Suche nach **Terminal** und klicke auf das Terminal-Symbol.
2. Kopiere die ganze Zeile aus dem Kasten. Klicke ins Terminalfenster, füge die Zeile mit **Strg Umschalt V** ein und drücke **Enter**.

   ```bash
   curl -fsSL https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh | bash
   ```

3. Lass das Terminal offen, bis **Fertig** oder **Done** erscheint. Beim ersten Mal werden die Komponenten für den Start geladen. Das kann ein paar Minuten dauern.
4. Zum nächsten Start klickst du unter Ubuntu auf **Anwendungen anzeigen** unten im Dock. Suche nach **tu.** und klicke auf das Symbol. Auf anderen Oberflächen findest du es im jeweiligen Anwendungsmenü.

Falls `curl` fehlt, kannst du zum Installieren `wget` verwenden.

```bash
wget -qO- https://github.com/ZaHando1999/tu/releases/latest/download/install_linux.sh | bash
```

Die Datei `tu.desktop` ist der Eintrag fürs Anwendungsmenü. Wenn du sie im Dateimanager öffnest, kann dort ein Editor erscheinen. Öffne tu. über das App-Symbol im Menü.

**Wenn die Installation stockt:** Steht im Terminal eine Fehlermeldung, helfen die letzten Zeilen bei der Fehlersuche. Meldet das Terminal **Fertig**, aber du siehst kein Fenster, suche **tu.** wie in Schritt 4. Die Startmeldungen findest du in `~/.tuwel-helper/start.log`.

**Update:** Klicke in tu. auf **Jetzt updaten** und warte, bis sich die App wieder öffnet. Danach funktioniert der Start über das Anwendungsmenü weiterhin.

<details>
<summary><b>Was die Zeile macht</b></summary>

Sie lädt tu., vergleicht die Prüfsumme, legt alles nach `~/.local/share/tu`, trägt tu. ins Anwendungsmenü ein und startet. Sie braucht kein
`sudo` und lässt deine Daten in Ruhe. Geht etwas schief oder brichst du mit **Strg+C** ab, kommt die vorherige Version zurück.

- **Anderer Ordner:** am Ende `| bash -s -- --target "/Pfad/zum/Ordner"` statt `| bash`.
- **Aus dem ZIP:** [`tu-clean.zip`](https://github.com/ZaHando1999/tu/releases/latest/download/tu-clean.zip) entpacken und im Ordner `tu` `bash install_linux.sh` starten.

</details>

<details>
<summary><b>Eigenes Fenster oder Browser</b></summary>

tu. öffnet ein eigenes Fenster, wenn dein System GTK und WebKit für Python 3.12 mitbringt. Auf Ubuntu 24.04 und Linux Mint 22 geht das so:

```bash
sudo apt install python3-gi gir1.2-gtk-3.0 gir1.2-webkit2-4.1 gir1.2-ayatanaappindicator3-0.1
```

Sonst öffnet sich tu. in deinem Browser, bei Chrome, Chromium, Edge und Brave als Fenster ohne Adresszeile. Alles andere ist gleich.
Schließt du die letzte tu.-Seite, beendet sich tu. Zeigt deine Leiste das tu.-Symbol, läuft es dort weiter.

</details>

<details>
<summary><b>Beenden, Symbol, Entfernen</b></summary>

- **Beenden:** Fenster schließen. Zeigt deine Leiste das tu.-Symbol, läuft tu. dort weiter, bis du es per Rechtsklick → **Beenden** schließt.
- **Kein Symbol neben der Uhr?** Das hängt von deiner Desktop-Umgebung ab. Im Ubuntu-Test öffnete sich tu. auch ohne Tray-Symbol. Du findest die App weiter im Anwendungsmenü.
- **Entfernen:** `bash ~/.local/share/tu/install_linux.sh --uninstall`. Einstellungen und Transkripte bleiben.

</details>

---

## Mit TU anmelden

1. In tu. auf **Mit TU anmelden** klicken. Beim ersten Mal geht die Anmeldeseite der TU in einem Fenster auf.
2. Dort wie gewohnt mit Passwort und 2FA anmelden. Du hast 10 Minuten Zeit.
3. Das Fenster schließt sich von selbst. Kurse, Fristen und Noten erscheinen.

Danach läuft das Anmelden im Hintergrund. Ein Fenster kommt nur, wenn die TU wieder eine Eingabe braucht.

<details>
<summary><b>Was tu. beim ersten Start fragt</b></summary>

Zuerst Sprache und Begleiter, dann ein kurzer Rundgang durch alle Bereiche. Danach richtest du ein, was du magst:

| Schritt | Was du tust |
|---|---|
| **Wie soll tu. aussehen?** | eines der 7 Farbthemen wählen |
| **TISS-Kalender verbinden** | Kalenderlink einfügen, siehe unten |
| **Automatisch anmelden** | TU-Zugang und 2FA eintragen, siehe unten |
| **Auch im Browser angemeldet** | Browser-Erweiterung einrichten, siehe unten |
| **Mit deiner KI verbinden** | Claude, ChatGPT-App oder Antigravity verbinden |
| **Wo landen deine Dateien?** | Ordner ansehen |

Alles davon kannst du überspringen. Noch einmal ansehen: **Einstellungen → Aussehen → Einrichtung & Rundgang → Starten**. Die
Sprache änderst du ebenfalls unter **Aussehen**.

</details>

<details>
<summary><b>Wie lange bleibe ich angemeldet?</b></summary>

tu. schaut alle 15 Minuten nach und erneuert die Anmeldung still im Hintergrund, solange die TU das zulässt. Danach klickst du
wieder auf **Mit TU anmelden** oder richtest die [automatische Anmeldung](#automatisch-anmelden) ein. **TU-Konto → Abmelden**
löscht die gespeicherte Anmeldung.

</details>

---

## TISS-Kalender verbinden

1. In TISS den **Terminkalender** öffnen.
2. **Kalender abonnieren** bzw. **iCal-Link anzeigen** anklicken und den Link kopieren.
3. In tu. unter **Kalender** einfügen → **Speichern**.

<details>
<summary><b>Gut zu wissen</b></summary>

- **Automatisch suchen** probiert, den Link selbst zu finden. Klappt das nicht, gehst du die drei Schritte oben.
- Der Link beginnt mit `https://tiss.tuwien.ac.at/events/rest/calendar/` oder `webcal://`. Andere Adressen nimmt tu. nicht an.
- **Behandle den Link wie ein Passwort:** Wer ihn hat, sieht deinen Stundenplan. Er bleibt auf deinem Rechner.
- Hast du ihn doch weitergegeben, erzeuge in TISS einen neuen und trag ihn unter **Einstellungen → Allgemein →
  TISS-Kalender → Anderen Link eintragen** ein.

</details>

---

## Automatisch anmelden

1. **Einstellungen → Konto & Login** öffnen.
2. Bei **1** Benutzername und Passwort eintragen → **Speichern**.
3. Am Handy in **Google Authenticator**: ☰ → **Konten übertragen** → **Konten exportieren** → nur **TU Wien** anhaken.
4. Den QR-Code mit einem **zweiten Handy** fotografieren, Screenshots sind dort gesperrt.
5. Bei **2** auf **Bild wählen …**, dann **2FA einrichten**.
6. Zeigt tu. denselben Code wie dein Handy, passt alles. Lösche danach alle Fotos vom QR-Code.

<details>
<summary><b>Ohne zweites Handy</b></summary>

- **Windows:** App **Kamera** öffnen, Modus **Barcode**, den QR-Code vor die Kamera halten. Den erkannten Text in tu. unter
  **Lieber als Text einfügen** eintragen.
- tu. nimmt den Text aus dem QR-Code (`otpauth-migration://…`), einen `otpauth://`-Link oder den geheimen Schlüssel selbst.
- Stehen mehrere Konten im Export, übernimmt tu. nur das von der TU Wien.

</details>

<details>
<summary><b>Ist das sicher?</b></summary>

- Benutzername, Passwort und 2FA-Schlüssel liegen nur im Passwortspeicher von Windows (Anmeldeinformationsverwaltung), macOS oder Linux
  (Schlüsselbund), nie in Dateien, Protokollen oder Sicherungen.
- tu. trägt sie nur auf `idp.zid.tuwien.ac.at` ein, pro Schritt höchstens einmal. Meldet die TU einen Fehler, hört tu. auf, damit
  dein Konto nicht gesperrt wird.
- Das Foto vom QR-Code liest tu. auf deinem Rechner und speichert es nicht.
- **Aber:** Passwort und 2FA-Schlüssel liegen auf demselben Gerät. Wer an deinen entsperrten Rechner kommt, kann sich anmelden.
  Nutze das nur auf deinem eigenen Gerät mit Bildschirmsperre.
- **Zugangsdaten löschen** entfernt alles wieder. Deine Authenticator-App funktioniert weiter.

</details>

---

## Browser-Erweiterung

Damit bist du auch in deinem normalen Browser auf TUWEL und TISS schon angemeldet, solange tu. läuft.

1. Zuerst die [automatische Anmeldung](#automatisch-anmelden) einrichten.
2. **Einstellungen → Konto & Login** öffnen, bei **3** auf **In Chrome einrichten**, **In Edge einrichten** oder
   **In Firefox einrichten** klicken.
3. Den drei Schritten auf der neuen Seite folgen: Adresse einfügen, Erweiterung laden, Ordner auswählen.

| Browser | Bleibt sie nach dem Schließen? |
|---|---|
| Chrome, Edge, Brave, Opera, Vivaldi | **Ja.** Lass nur den **Entwicklermodus** eingeschaltet und den tu.-Ordner, wo er ist. |
| Firefox | **Nein.** Firefox behält nur Erweiterungen, die Mozilla signiert hat. Nach jedem Beenden in tu. neu einrichten. |
| Safari | **Ja,** aber „Unsignierte Erweiterungen erlauben“ nach jedem Beenden wieder einschalten. |

<details>
<summary><b>Von Hand einrichten (auch Brave, Opera, Vivaldi)</b></summary>

1. In tu. bei **3** auf **Von Hand einrichten → Ordner öffnen** klicken.
2. Die Erweiterung laden:
   - **Chrome, Edge, Brave, Opera, Vivaldi:** `chrome://extensions` öffnen (Edge: `edge://extensions`), **Entwicklermodus**
     einschalten, **Entpackte Erweiterung laden**, den Ordner wählen.
   - **Firefox:** `about:debugging#/runtime/this-firefox` öffnen, **Temporäres Add-on laden**, `manifest.json` im Ordner wählen.
     tu. legt dafür eine eigene Fassung in `~/.tuwel-helper/erweiterung-firefox/` an.
3. Im Browser auf das Puzzle-Symbol klicken und **tu.** anheften. Fragt der Browser nach Zugriff auf TUWEL und TISS: erlauben.
4. In tu. auf **Erweiterung koppeln** klicken, im Browser auf das tu.-Symbol, den Code eingeben → **Koppeln**.
5. Im tu.-Symbol **Automatisch anmelden** einschalten.

</details>

<details>
<summary><b>Was die Erweiterung bekommt und wann sie Pause macht</b></summary>

- Nur ein Browser, den du in tu. gekoppelt hast, bekommt Daten: Benutzername, Passwort und den aktuellen 6-stelligen Code, nur
  für `idp.zid.tuwien.ac.at` und nur, solange tu. läuft. Der 2FA-Schlüssel verlässt tu. nie.
- Der Browser speichert davon nichts. Ist **Automatisch anmelden** aus, trägt sie nur den 2FA-Code ein.
- **Pause:** 15 Minuten nach einer Fehlermeldung der TU, 30 Minuten, wenn du dich selbst abmeldest. Im tu.-Symbol geht es mit
  **Jetzt wieder automatisch anmelden** sofort weiter.
- tu. erst nach dem Browser gestartet? Offene TUWEL- und TISS-Seiten melden sich dann von selbst an.
- Nach einem tu.-Update den Browser einmal neu starten.
- **Trennen** in tu. nimmt allen Browsern den Zugriff wieder weg.

</details>

### Safari auf dem Mac

**Zum Ausprobieren (Safari 17 oder neuer), bis du Safari beendest:**

1. Safari → Einstellungen → Erweitert → **Funktionen für Webentwickler anzeigen**.
2. Safari → Einstellungen → Entwickler → **Temporäre Erweiterung hinzufügen …** und den Ordner wählen
   (in tu.: **Von Hand einrichten → Ordner öffnen**).
3. Koppeln wie oben.

<details>
<summary><b>Dauerhaft, mit Xcode</b></summary>

Safari nimmt Erweiterungen dauerhaft nur als kleine Mac-App. Ein Skript baut sie dir, ohne Apple-Entwicklerkonto.

1. **Xcode** kostenlos aus dem Mac App Store laden (rund 10 GB) und einmal öffnen.
2. Im Terminal in den tu.-Ordner wechseln und die App bauen. Sie heißt **„tu Anmeldung“** und liegt danach in `~/Applications`:

   ```bash
   bash tools/build_safari.sh
   ```

3. Safari → Einstellungen → Erweitert → **Funktionen für Webentwickler anzeigen**, dann Einstellungen → Entwickler →
   **Unsignierte Erweiterungen erlauben**. Safari vergisst das bei jedem Beenden, die Erweiterung selbst bleibt.
4. Safari → Einstellungen → Erweiterungen → **tu. – TU-Anmeldung** anhaken und für `tuwel.tuwien.ac.at`, `tiss.tuwien.ac.at` und
   `idp.zid.tuwien.ac.at` **Immer erlauben** wählen.
5. In tu. **Von Hand einrichten → Erweiterung koppeln** und den Code im tu.-Symbol in Safari eingeben.

Nach einem tu.-Update das Skript noch einmal ausführen.

</details>

---

## Schnellsuche

`Strg+K` drücken (Mac: `⌘K`), zwei Buchstaben tippen, Enter. Oder in der Seitenleiste auf **Schnellsuche** klicken.

- **Findet:** Kurse, Fristen, Prüfungen, Noten, Bereiche, jede Einstellung, Stellen in Transkripten und Seiten in Skripten.
- **Kann:** Schnitt simulieren, Fokus-Timer starten, Farbthema wechseln, Kalender aktualisieren und mehr.
- **Tasten:** Pfeiltasten wählen, Enter öffnet, Esc schließt.

Ein Treffer in einem Transkript öffnet die Vorlesung genau an der Stelle: links der Text, rechts die passende Folie.

---

## Noten und Simulator

Oben stehen **Notenschnitt**, **bestandene LVAs** und dein **ECTS-Fortschritt** im Semester. Darunter wechselst du zwischen
**Aktuelle Tests** (TUWEL) und **Zeugnisse & ECTS** (TISS).

**Schnitt simulieren:**

1. **Schnitt simulieren** anklicken.
2. Bei einer LVA eine andere Note wählen oder eine geplante LVA mit ECTS dazunehmen.
3. Der Schnitt ändert sich sofort. **Zurücksetzen** stellt alles wieder her, deine echten Noten bleiben unberührt.

<details>
<summary><b>ECTS, Semesterziel und mehrere Studien</b></summary>

- **Was zählt?** blendet Schalter ein. So nimmst du ein Propädeutikum, freie Fächer aus einem anderen Studium oder doppelte
  Anrechnungen heraus. tu. merkt sich die Auswahl.
- **Ohne ECTS** (Rigorosum, Freifach, manche Anerkennung): Das Zeugnis erscheint mit „ohne ECTS“ und ändert weder Summe noch
  Schnitt. Nennt TISS nirgends ECTS, zeigt tu. den einfachen Schnitt und schreibt das dazu.
- **Mehrere Studien:** Nennt TISS das Studium je Zeugnis, steht die ECTS-Summe je Studium darunter. Mit echten Daten ist das noch
  nicht getestet.
- **Semesterziel:** Vorgabe sind 30 ECTS. Trag ein, was für dich passt. Mit **0** verschwindet der Balken.
- **Alle TISS-Tabellen anzeigen** zeigt die Tabelle so, wie sie in TISS steht.

</details>

<details>
<summary><b>So rechnet tu. den Schnitt je Kurs</b></summary>

- Wie in TUWEL: mit den Kategorien und Gewichten aus dem TUWEL-Bewertungsbericht, ohne Gewichte nach Punkten.
- 0 Punkte zählen mit. Ein „-“ heißt in TUWEL nur: noch nicht bewertet.
- Bei Termin und Ersatztermin zählt die bessere Note, der andere Termin steht grau daneben.
- Einträge mit 0 % Gewicht und Zusatzpunkte zählen nicht mit.
- Berechnete Kategorien übernehmen das Ergebnis aus TUWEL, sobald alle Teile bewertet sind.
- Ein Zwischenstand unter 50 % bleibt grau, solange noch etwas fehlt.
- Farben: Sehr gut ab 87,5 %, Gut ab 75 %, Befriedigend ab 62,5 %, Genügend ab 50 %. Über **Notenschlüssel bearbeiten** stellst du
  je Kurs andere Grenzen ein.

</details>

---

## Fristen und Erinnerungen

- **Heute** zeigt ganz oben, was als Nächstes ansteht, mit Countdown. Ein Klick auf die Figur zeigt Anmeldung, laufende Downloads und
  ungelesene Kurs-Mails.
- **25 Min. Fokus** startet einen Lern-Timer. Jede volle Runde zählt: Verlauf, Meilensteine und dein Tagesziel stehen unter **Begleiter**.
- **Fristen** sortierst du nach **Zeit** oder **Fach**. **In Kalender speichern** legt eine Datei für Outlook, Apple oder Google
  Kalender an.
- **Erinnerungen:** **Einstellungen → Allgemein → Benachrichtigungen**. Dort stellst du ein, wie früh tu. an Abgaben erinnert und ob
  es fertige Transkripte und neue Noten meldet. **Senden** schickt eine Test-Nachricht.
- **Anmelde-Wecker** unter **Kalender → + Wecker:** Was, wann, TISS-Link. tu. zählt herunter und meldet sich, wenn die Anmeldung öffnet. Der Stift
  daneben ändert ihn.
- **Saisonales:** Zu besonderen Tagen verkleidet sich dein Begleiter, zum Beispiel zu Silvester. Aus geht das unter
  **Einstellungen → Aussehen → Saisonales**.

<details>
<summary><b>Auf dem Mac kommt keine Mitteilung?</b></summary>

Mitteilungen erscheinen dort unter dem Namen „Skripteditor“. Erlaube sie unter **Systemeinstellungen → Mitteilungen → Skripteditor**.

</details>

---

## Vorlesungen und Lernkarten

1. **Kurse** öffnen, einen Kurs wählen → **Aufzeichnungen**.
2. Videos anhaken oder **Alle neuen auswählen** → **Transkript erstellen**.
3. **Ansehen** zeigt Text und Folien nebeneinander. Ein Klick auf eine Folie springt zum passenden Satz.
4. **Lernen** macht daraus Lernkarten für Anki oder einen Lernzettel.

Neben jeder Aufzeichnung steht, wie weit sie ist, in der Kursliste zum Beispiel **3/8** für drei fertige von acht.

- **Pausieren**, **Fortsetzen** und **✕** (abbrechen) stehen direkt daneben, nach einem Fehler **Erneut versuchen**.
- Schließt du tu. mittendrin, fragt es beim nächsten Start: **Fortsetzen** macht an derselben Stelle weiter, **Verwerfen** räumt auf.

**Dateien** zeigt alle Unterlagen des Kurses, gegliedert wie in TUWEL:

- **Alle neuen laden** holt, was dir fehlt. Oder du klickst bei einer Datei auf **Laden** oder hakst mehrere an.
- **✓ Geladen** liegt schon auf deinem Rechner, **Öffnen** genügt. **Neue Fassung** heißt: In TUWEL gibt es eine neuere.
- tu. merkt sich die Liste. **Aktualisieren** schaut in TUWEL nach.
- Hast du eine Datei verändert, zum Beispiel mit Notizen im PDF, bleibt sie so. Eine neue Fassung kommt daneben.

**Bewertungen** zeigt deine Punkte im Kurs. **VoWi ↗** öffnet das Wiki der Fachschaft Informatik, ein- und ausschalten kannst du das unter
**Einstellungen → Aussehen**.

<details>
<summary><b>In English: recordings and files</b></summary>

- **Courses → Recordings:** Tick videos or choose **Select all new**, then **Create transcript**. Every recording shows how far along it is.
  **Pause**, **Resume** and **✕** (cancel) are right next to it.
- If you close tu. in the middle, it asks on the next start: **Resume** continues where it stopped, **Discard** cleans up.
- **Courses → Files:** **Get all new files** gets what you are missing. Or click **Get** next to one file, or tick several.
- **✓ Saved** is already on your computer. **New version** means TUWEL has a newer one. **Refresh** checks again.
- If you changed a file yourself, for example by adding notes to a PDF, it stays that way. A new version is saved next to it.

</details>

<details>
<summary><b>Lernkarten in Anki öffnen</b></summary>

- In Anki (ab 2.1.55): **Datei → Importieren** und `anki.csv` wählen. Sie liegt im Ordner der Vorlesung unter `lernen/`.
- Für die Folienbilder den Inhalt von `lernen/anki-medien/` in den Medienordner von Anki kopieren
  (Anki → Extras → Medien prüfen → Medienordner öffnen).

</details>

<details>
<summary><b>Bessere Lernkarten mit KI</b></summary>

Ohne KI baut tu. die Karten aus Folien und Transkript. Mit KI werden daraus Fragen und Antworten. Auswählen unter
**Einstellungen → KI & Apps → Lernkarten & KI**:

- **Ollama** (kostenlos, auf deinem Rechner): von [ollama.com](https://ollama.com) installieren, im Terminal `ollama pull llama3.2`.
- **LM Studio** (kostenlos, auf deinem Rechner): Modell laden und unter „Developer“ den lokalen Server starten.
- **Anthropic** oder **OpenAI, Gemini & Co.** mit eigenem Schlüssel: Das Transkript geht dabei an diesen Anbieter, die Kosten laufen
  über dein Konto dort. Der Schlüssel liegt nur im Passwortspeicher des Systems.

**Testen** prüft, ob die Verbindung klappt.

</details>

<details>
<summary><b>Tempo, Genauigkeit und Sprache</b></summary>

Unter **Einstellungen → Erweitert → Transkripte**:

- **Sprache der Vorlesungen:** Deutsch, Englisch oder automatisch erkennen.
- **Genauigkeit:** gilt für Rechner ohne schnelle Grafikkarte. `small` ist die Vorgabe, `medium` ist genauer und etwa 2- bis 3-mal
  langsamer, `large-v3-turbo` am genauesten (ab 8 GB Arbeitsspeicher), `base` am schnellsten.
- **Programm:** **Automatisch** passt fast immer. Für ältere Rechner gibt es [whisper.cpp](#whispercpp).
- Im Akkubetrieb pausieren Transkripte, wenn der Akku fast leer ist, und laufen am Ladekabel weiter.

</details>

---

## Postfach

**Postfach → Mit TU-Outlook verbinden** anklicken und einmal anmelden. Danach siehst du deine TU-Mails, sortiert nach Relevant,
Kurse und Ungelesen. tu. liest nur: Es verschickt, löscht und markiert nichts. Antworten geht mit **In Outlook Web öffnen**.

<details>
<summary><b>Anderes Postfach und automatisches Aktualisieren</b></summary>

- **Anderes Postfach verbinden:** E-Mail-Adresse und Passwort eintragen, bei Bedarf auch den Mail-Server (IMAP) und den Port. Das
  Passwort liegt nur im Passwortspeicher des Systems.
- **Automatisch aktualisieren:** **Einstellungen → Allgemein → Fenster & Start**, alle 5, 10 oder 15 Minuten, auf Wunsch mit Nachricht.
- **Trennen:** im Postfach über **…** oben rechts.

</details>

---

## KI-Apps verbinden

1. **Einstellungen → KI & Apps** öffnen und bei deiner App auf **Verbinden** klicken.
2. Die KI-App ganz beenden und neu starten.
3. Fragen: *„Welche Abgaben stehen diese Woche an?“*, *„Fass mir die letzte Vorlesung zusammen“*.

Das geht mit **Claude Desktop**, **Claude Code**, **ChatGPT-App & Codex** und **Antigravity**, unter **Weitere Apps** auch mit Cursor,
Windsurf, Gemini CLI und Cline. tu. muss dafür nicht offen sein, nur angemeldet.

<details>
<summary><b>ChatGPT im Browser, Gemini und NotebookLM</b></summary>

Webseiten können keine Programme auf deinem Rechner starten. Lade dort Dateien aus dem Kursordner hoch: **Kursordner öffnen** oder
**Cloud-Ordner öffnen**.

</details>

<details>
<summary><b>Was die KI lesen darf</b></summary>

| Werkzeug | Funktion |
|---|---|
| `courses` | deine aktuellen TUWEL-Kurse |
| `grades` | Punkte, Prozente, Feedback und Links zu Test-Auswertungen |
| `deadlines`, `exams` | Abgaben und Prüfungen |
| `tiss_calendar`, `tiss_certificates` | Termine, Zeugnisse und ECTS aus TISS |
| `recordings`, `fetch_recordings` | Aufzeichnungen auflisten und Transkripte starten |
| `search_transcripts` | in allen Transkripten suchen, mit Zeitangabe |
| `output_folder`, `read_file` | Dateien aus deinem Speicherort lesen, auch PDFs und Folien |
| `tuwel_get`, `moodle_call` | TUWEL-Seiten und Dateien abrufen, nur lesend |

Dazu kommen fertige Vorlagen: `vorlesung-zusammenfassen`, `pruefungsfragen-aus-skript` und `woche-planen`.

</details>

<details>
<summary><b>Wo der Eintrag steht und was „Verbinden“ ändert</b></summary>

Vor jeder Änderung legt tu. eine Sicherung mit der Endung `.bak` an. Andere Einträge bleiben, **Trennen** entfernt nur den von tu.
Kann tu. eine Datei nicht lesen, ändert es nichts und zeigt dir den Text zum Einfügen.

| App | Datei |
|---|---|
| Claude Desktop | Windows: `%APPDATA%\Claude\claude_desktop_config.json`, aus dem Microsoft Store unter `%LOCALAPPDATA%\Packages\Claude_…` · Mac: `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Claude Code | tu. ruft `claude mcp add --scope user` auf, prüfen mit `/mcp` |
| ChatGPT-App & Codex | `~/.codex/config.toml` |
| Antigravity | `~/.gemini/config/mcp_config.json` |
| Zed | Windows: `%APPDATA%\Zed\settings.json` · Mac und Linux: `~/.config/zed/settings.json` |
| Continue | trägst du selbst ein: **Text kopieren**, dann in `~/.continue/config.yaml` einfügen |

Bei ChatGPT steht `tuwel-helper` danach unter Einstellungen → **MCP servers**. Welche Abos das erlauben, legt OpenAI fest.

</details>

---

## Sicherung und Speicherplatz

- **Neuer Rechner:** **Einstellungen → Erweitert → Einstellungen sichern → Sichern**, auf dem neuen Rechner **Sicherung laden →
  Datei wählen …**. Passwörter und Kalenderlink sind nicht dabei, die trägst du neu ein.
- **Anderer Ordner für deine Dateien:** **Einstellungen → Allgemein → Speicherort → Ordner ändern**, zum Beispiel `D:\Uni\tu`. Gilt nach
  einem Neustart von tu. Vorhandene Dateien verschiebst du selbst.
- **Platz schaffen → Aufräumen** löscht nur Reste, zum Beispiel von abgebrochenen Downloads. Fertiges bleibt.

<details>
<summary><b>Cloud-Ordner: Unterlagen in OneDrive, Google Drive oder TUownCloud</b></summary>

1. **Einstellungen → Erweitert → Cloud-Ordner** einschalten und einen Ordner in deinem Cloud-Laufwerk eintragen, zum Beispiel
   `~/ownCloud/tu`.
2. **Jetzt kopieren** klicken. Danach aktualisiert tu. den Ordner nach jedem Transkript und alle 6 Stunden.

Hinein kommen Kurse, Fristen, Termine, PDFs, Transkripte und verkleinerte Folien, dazu deine Noten, sobald du **Noten** einmal
geöffnet hast. Draußen bleiben Videos, Dateien über 50 MB und alle Zugangsdaten.

</details>

<details>
<summary><b>Wie viel Platz braucht tu.?</b></summary>

- Eine Vorlesung belegt meist 5 bis 40 MB. Das Video löscht tu., sobald Text und Folien fertig sind.
- Das Sprachpaket für Transkripte (0,5 bis 1,6 GB) liegt in `~/.cache/huggingface`.
- Liegt dein Speicherort in OneDrive oder iCloud, lädt die Cloud alles mit hoch. Bei wenig Platz besser einen anderen Ordner nehmen.

</details>

---

## Updates

tu. schaut bei jedem Start nach. Gibt es eine neue Version, klickst du auf **Jetzt updaten**. tu. lädt sie, prüft sie und startet neu.
Andere Fenster gehen dabei nicht auf. Deine Daten bleiben. Was neu ist, steht unter **TU-Konto → Neu in tu.**

<details>
<summary><b>Gut zu wissen</b></summary>

- **Windows:** Während der Installation zeigt ein kleines tu.-Fenster, dass etwas geschieht. Danach öffnet sich tu. von selbst.
- **Mac und Linux:** tu. richtet die neue Version ein, solange es noch offen ist. Danach ist es nur kurz weg. Bis dahin kannst du abbrechen.
- Klappt etwas nicht, sagt dir tu. den Grund und bietet einen neuen Versuch an. Auf Mac und Linux läuft dann einfach die bisherige Version weiter.
- **Kommst du von 1.6.1 oder älter,** gilt beim ersten Mal noch der alte Ablauf: tu. schließt sich, und es dauert kurz, bis wieder etwas zu
  sehen ist.
- Ohne Internet oder wenn GitHub nicht erreichbar ist, kannst du tu. normal nutzen.
- **Mac mit 1.5.1:** Der Knopf öffnet dort noch das ZIP. Führe stattdessen einmal die Zeile aus [Installieren](#mac) aus, danach
  geht es von selbst.
- Selbst nachsehen: **Einstellungen → Erweitert → Updates & Hilfe → Jetzt prüfen**.
- Startest du tu. aus einem Git-Projekt oder darf es seinen Ordner nicht ändern, kann es sich nicht selbst erneuern. Auf dem Mac zeigt es
  dann eine Zeile fürs Terminal, unter Linux steht ein Hinweis bei **Jetzt prüfen**.

</details>

---

## Etwas klappt nicht?

| Problem | Lösung |
|---|---|
| Fenster bleibt leer (Windows) | „Microsoft Edge WebView2 Runtime“ installieren. Notlösung: `.venv\Scripts\python.exe desktop.py --browser` im Programmordner öffnet tu. im Browser |
| tu. startet nicht | Windows: `Start_Windows.bat debug`, Mac: `Start_Mac.command`. Beide zeigen alle Meldungen. Linux: `~/.tuwel-helper/start.log` |
| Anmeldefenster öffnet sich nicht | kurz warten, tu. lädt den Browser dafür bei Bedarf nach. Hilft das nicht, tu. noch einmal installieren, deine Daten bleiben. Linux: Chrome oder Chromium installieren (nicht aus dem Snap-Store) |
| „Die TU hat dein gespeichertes Passwort abgelehnt“ | **Einstellungen → Konto & Login**: neues Passwort speichern. Bis dahin sendet tu. das alte nicht mehr, damit die TU dein Konto nicht sperrt |
| tu. merkt sich nichts (Linux) | Schlüsselbund entsperren, dann **Einstellungen → Konto & Login → Erneut versuchen**. Fehlt er ganz: `gnome-keyring` installieren und neu am Rechner anmelden |
| Keine Mitteilungen (Linux) | `libnotify` installieren (Ubuntu und Debian: `libnotify-bin`) |
| „Ordner liegt zu tief“ (Windows) | tu. in einen kurzen Ordner wie `C:\tu` verschieben, darin den Unterordner `.venv` löschen und neu starten |
| Kalender nimmt den Link nicht | den ganzen Link aus TISS kopieren, sonst dort einen neuen erzeugen |
| Keine Zeugnisse | **Alle TISS-Tabellen anzeigen** oder **In TISS öffnen** |
| Automatische Anmeldung klappt nicht | Uhrzeit des Rechners prüfen, nach einer Passwortänderung neu speichern |
| Transkripte sind langsam | andere große Programme schließen, tu. arbeitet eines nach dem anderen ab |
| tu. ruckelt | **Einstellungen → Aussehen → Glas-Effekt** ausschalten |
| Grafikkarte wird nicht genutzt | aktuellen NVIDIA-Treiber installieren, tu. neu starten |
| Ollama antwortet nicht | Ollama starten, bei unbekanntem Modell im Terminal `ollama pull <modell>` |
| Cloud-Ordner wird abgelehnt | Er darf nicht im Programmordner liegen und deinen Speicherort nicht enthalten |

**Fehler melden:** **Einstellungen → Erweitert → Fehlerbericht → Exportieren** speichert eine Datei ohne Namen, Noten und Passwörter.
Protokolle liegen in `~/.tuwel-helper` (Endung `.log`). Sieh sie vor dem Weitergeben auf persönliche Daten durch.

**Noch nicht getestet:** andere Linux-Systeme als Ubuntu 24.04 in einer virtuellen Maschine, Macs mit Apple-Chip und Doppelstudien mit echten TISS-Daten. Stimmt etwas nicht, schreib
bitte ein Issue.

---

## whisper.cpp

Für Fortgeschrittene: Auf Intel-Macs und älteren Rechnern sind Transkripte damit oft schneller.

<details>
<summary><b>Einrichten</b></summary>

1. **Programm installieren.** Mac: `brew install whisper-cpp` (auf Intel-Macs baut Homebrew es teils selbst, das kann über eine halbe
   Stunde dauern). Windows: von [github.com/ggml-org/whisper.cpp/releases](https://github.com/ggml-org/whisper.cpp/releases) das ZIP
   `whisper-bin-x64.zip` entpacken, darin liegt `whisper-cli.exe`.
2. **Modell laden,** zum Beispiel `ggml-large-v3-turbo-q5_0.bin` (rund 550 MB) oder `ggml-small.bin` von
   [huggingface.co/ggerganov/whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp/tree/main). Modelle mit `.en` können nur
   Englisch. Am einfachsten in `~/.tuwel-helper/whisper.cpp/` legen.
3. **Auswählen:** **Einstellungen → Erweitert → Transkripte → Programm → whisper.cpp**, bei Bedarf darunter die Pfade eintragen →
   **Übernehmen**.

Fehlt etwas oder bricht whisper.cpp ab, macht tu. mit faster-whisper weiter.

</details>

---

## Für alle, die tu. weitergeben

<details>
<summary><b>Release bauen</b></summary>

```bash
.venv/Scripts/python tools/build_setup.py --release-url https://github.com/<konto>/<repo>/releases/latest/download
```

- Das baut alle fünf Dateien: `tu-Setup.exe`, `tu-clean.zip`, `install_mac.sh`, `install_linux.sh` und `version.json`. Mit `--out <Ordner>`
  landen sie dort statt in `dist/`.
- Lade sie gemeinsam in ein Release, das weder Entwurf noch Vorabversion ist. Sonst zeigt `latest` weiter auf das vorige.
- Für das Setup brauchst du [Inno Setup](https://jrsoftware.org/isdl.php) ab 6.3. Ohne baut das Skript einen einfacheren Installer.
- Nur das ZIP: `tools/pack_clean.py`.
- **„Neu in tu.“:** in `static/i18n/de.json` und `en.json` die Einträge `whats_new_<version>` (bis zu vier Zeilen `Titel|kurzer Satz`) und
  `whats_new_fixes_<version>` (ein Punkt pro Zeile) anlegen, zum Beispiel `whats_new_1_6_0`. Die Symbole stehen in `#ui-previews` in
  `static/index.html`, dort `data-version` mitziehen.

</details>

<details>
<summary><b>Checkliste: nichts Persönliches weitergeben</b></summary>

- [ ] `~/.tuwel-helper/`: Anmeldung, Browserprofil, Einstellungen, Protokolle
- [ ] `Dokumente/TUWEL-Helper/`: deine Transkripte und Unterlagen, auch wegen des Urheberrechts
- [ ] `.venv/`, `__pycache__/` und andere Zwischenspeicher
- [ ] `.env`-Dateien, Schlüssel, Passwörter, dein TISS-Kalenderlink und Screenshots davon
- [ ] Einstellungsdateien deiner KI-Apps, zum Beispiel `claude_desktop_config.json`

`tools/build_setup.py` und `tools/pack_clean.py` packen nur eine feste Liste von Dateien und brechen ab, wenn sie Schlüssel,
Token-Links oder persönliche Pfade finden. Die `.gitignore` schließt dieselben Dateien aus. Prüfe vor dem ersten Hochladen trotzdem
`git status`. Ist doch etwas hineingeraten, mach es sofort ungültig: neuer TISS-Link, neues Passwort, neuer Schlüssel.

</details>
