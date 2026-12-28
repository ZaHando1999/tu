<a id="deutsch"></a>
# tu. · Datenschutzhinweise

[English](#english) · [Zurück zur README](README.md) · Stand v2.1.4

tu. ist ein unabhängiges Studierendenprojekt. Diese Übersicht beschreibt, welche Daten die Desktop-App bei der Nutzung verarbeitet. Du kannst die App ohne das Freunde-Ranking verwenden.

## Auf deinem Gerät

- **Anmeldung und Postfach.** tu. verbindet sich für die gewählten Funktionen mit der TU-Anmeldung, TUWEL, TISS und deinem Mailanbieter. Die App speichert Sitzungsdaten lokal. Wenn du Anmeldedaten für den automatischen Login speicherst, nutzt sie dafür den Passwortspeicher des Betriebssystems. Behandle auch Kalenderlinks und Sicherungen vertraulich.
- **Studium.** Termine, Abgaben, Noten, Einstellungen und Lernfortschritt können lokal gespeichert werden. Die App liest TUWEL, TISS und das Postfach. Sie gibt keine Aufgaben ab, versendet keine E-Mails und markiert Nachrichten nicht als gelesen.
- **Dateien.** Die App legt Einstellungen, Zwischenspeicher und Protokolle standardmäßig unter `~/.tuwel-helper` ab. Studienunterlagen findest du in deinem gewählten Ausgabeordner, standardmäßig unter `Dokumente/TUWEL-Helper`. Bei einem synchronisierten Ordner kann dein Cloud-Anbieter diese Dateien übernehmen.

<a id="freunde"></a>
## Freunde und Wochenhistorie

**Das Ranking ist zunächst ausgeschaltet.** Erst wenn du es unter **Begleiter → Freunde** aktivierst, verbindet sich die Funktion mit Supabase. Verwende am besten einen Spitznamen, an dem dich Außenstehende nicht erkennen.

| Zweck | Dafür verarbeitete Daten |
|---|---|
| Profil und Verbindungen | Freundescode, Spitzname, Begleiter und Verbindungen zwischen Codes. Zur Bestätigung von Änderungen sendet die App einen persönlichen Schlüssel an den Dienst. Die lokale Kopie liegt im Systemtresor. |
| Rangliste und Podest | Dauer abgeschlossener Runden, Tages- und Wochensummen, Rundenzahl, Lernserie und Wochenkennung. Supabase speichert Wochenwerte für den Rückblick. Die Woche beginnt montags um Mitternacht in Wien. |
| Lernstatus | Wenn du ihn teilst, wird die geplante Fokusdauer für den Live-Status übertragen. Bei Aktivierung des Rankings ist das Teilen voreingestellt. |
| Offline-Nutzung | Die App hält den letzten Stand und ausstehende Runden lokal vor. Bei der nächsten Synchronisierung kann sie diese Runden nachtragen. |

**Wer sieht was?** Wer deinen Code kennt, kann dich ohne weitere Bestätigung hinzufügen und deine Profildaten und Lernwerte abrufen. Eine Verbindung erscheint auf beiden Seiten. Deine gesamte Freundesliste ist im Ranking für andere nicht sichtbar. TU-Anmeldedaten, Noten, Studienunterlagen und E-Mails werden für das Ranking nicht übertragen.

- **Lernstatus teilen** ausschalten beendet die Freigabe des Live-Status. Bei fehlender Verbindung kann ein bereits gesetzter Status bis zum Ablauf sichtbar bleiben.
- **Auf Startseite zeigen** ändert nur die Anzeige auf deinem Gerät. Desktop-Meldungen sind optional und können für andere Personen am Bildschirm sichtbar sein.
- **Entfernen** löst die Verbindung nach dem Abgleich auf beiden Seiten. Eine inaktive Zuordnung kann gespeichert bleiben. Wer den Code noch kennt, kann dich erneut hinzufügen.
- **Synchronisierung pausieren** stoppt weitere Abgleiche. Der Wochenwechsel, das Pausieren und die Deinstallation löschen weder das Online-Profil noch die Wochenhistorie. Version 2.1.4 bietet dafür keinen Löschknopf. Bereits abgerufene Werte können im lokalen Zwischenspeicher anderer Geräte verbleiben.

## Weitere Verbindungen und deine Möglichkeiten

Für Einrichtung, Browserkomponenten, Sprachmodelle und Updateprüfungen kontaktiert tu. unter anderem Paketquellen, Modellanbieter und GitHub. Bei Netzwerkzugriffen erhält der jeweilige Dienst technisch notwendige Verbindungsdaten wie die IP-Adresse. Die Transkription erfolgt lokal. Bei einem externen KI-Dienst oder einer verbundenen KI-App können je nach Auswahl und Werkzeugzugriff Inhalte wie Vorlesungstexte an den jeweiligen Anbieter gelangen.

Unter **Einstellungen → Erweitert → Datenschutz & Hinweise** findest du die lokalen Verwaltungsfunktionen. Prüfe nach der Deinstallation auch Ausgabeordner, Backups, Modelle und die Browser-Erweiterung. Prüfe Fehlerberichte vor dem Teilen. Veröffentliche keine persönlichen Daten, Freundescodes, Anmeldeinformationen oder Schlüssel in GitHub-Issues.

Je nach anwendbarem Recht kannst du unter anderem Auskunft, Berichtigung, Löschung, Einschränkung oder Datenübertragbarkeit verlangen, widersprechen oder eine Einwilligung widerrufen. Du kannst dich bei einer zuständigen Aufsichtsbehörde beschweren, in Österreich etwa bei der [Datenschutzbehörde](https://dsb.gv.at/).

---

<a id="english"></a>
## Privacy notice

[Deutsch](#deutsch) · [Back to the README](README.md#english) · Version 2.1.4

tu. is an independent student project. This overview explains how the desktop app handles data. You can use tu. without joining the friends leaderboard.

### On your device

- **Sign-in and email.** Depending on the features you use, tu. connects to TU sign-in, TUWEL, TISS and your email provider. The app stores session data locally. Credentials saved for automatic sign-in use your operating system’s credential store. Keep calendar links and backups private.
- **Studies.** Events, deadlines, grades, preferences and study progress may be stored locally. The app reads TUWEL, TISS and your inbox. It does not submit assignments, send emails or mark messages as read.
- **Files.** Settings, caches and logs normally reside in `~/.tuwel-helper`. Study materials go to your chosen output folder, usually `Documents/TUWEL-Helper`. A cloud provider may receive files if you choose a synced folder.

<a id="friends"></a>
### Friends and weekly history

**The leaderboard is off by default.** The feature contacts Supabase only after you enable it under **Companion → Friends**. Choose a nickname that strangers cannot easily associate with you.

| Purpose | Data used |
|---|---|
| Profile and connections | Friend code, nickname, companion and links between codes. The app sends a personal key to the service to authenticate changes. The local copy stays in your system credential store. |
| Leaderboard and podium | Completed session duration, daily and weekly totals, round count, streak and week identifier. Supabase retains weekly results for recaps. The week starts at midnight on Monday in Vienna. |
| Focus status | When sharing is enabled, the app sends your planned focus duration for live status. Sharing defaults to on when you join. |
| Offline use | The app caches the last results and pending sessions locally. It can upload those sessions when syncing resumes. |

**Who can see your data?** Anyone with your code can add you without further confirmation and retrieve your profile and study stats. Connections appear on both sides. Other participants cannot see your full friends list in the leaderboard. The ranking does not transmit university credentials, grades, course materials or email.

- Turn off **Share focus status** to stop sharing live activity. If you are offline, a previously set status may stay visible until it expires.
- **Show on home page** affects only your local display. Optional desktop notifications may be visible to others looking at your screen.
- **Remove** disconnects both sides once synced. An inactive link may remain on record. Someone who still has your code can add you again.
- **Pause syncing** stops further syncs. A new week, pausing sync or uninstalling the app leaves your online profile and history in place. Version 2.1.4 has no in-app option to delete them. Other devices may retain cached results.

### Other connections and your choices

Setup, browser components, speech models and update checks involve services such as package repositories, model hosts and GitHub. Network services receive connection data such as your IP address. Transcription runs locally. If you use an external AI service or connect an AI client, selected content such as lecture transcripts may reach that provider depending on your settings and tool access.

Local controls are under **Settings → Advanced → Privacy & notes**. After uninstalling, check your output folder, backups, models and browser extension separately. Review reports before sharing them. Keep personal information, friend codes, credentials and keys out of public GitHub issues.

Depending on applicable law, you may have rights of access, correction, erasure, restriction, portability, objection and withdrawal of consent. You can complain to a competent supervisory authority, such as the [Austrian Data Protection Authority](https://dsb.gv.at/).
