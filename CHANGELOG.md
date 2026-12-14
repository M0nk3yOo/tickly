# Änderungen

## 0.9.20

Aktualisierung von 0.9.19: Nur Server und Weboberfläche ändern sich, der Companion bleibt gleich. Keine Datenbankänderung.

- **Anmeldung mit Passkey ohne E-Mail-Adresse.** „Mit Passkey anmelden“ verlangt die E-Mail nicht mehr: Das Gerät bietet den passenden Passkey selbst an, der Server erkennt das Konto am Passkey. Wer die E-Mail trotzdem einträgt, bekommt weiterhin nur dessen Passkeys angeboten. Passkeys, die ohne speicherbare Kennung auf einem Sicherheitsschlüssel liegen, brauchen weiter die E-Mail.

## 0.9.19

Aktualisierung von 0.9.18: Server, Weboberfläche und Companion ändern sich. Der Server legt beim Start die neue Tabelle für API-Schlüssel an (Migration `0016`, automatisch; sie ist in Sicherung und Wiederherstellung enthalten). Die Korrekturen am Companion (gesperrter Mac, Windows-Herunterfahren) wirken erst mit dem neuen Companion.

- **Registrierung „direkt mit Passkey“.** War die E-Mail-Bestätigung eingeschaltet, gab es bis zum Klick auf den Link in der Mail keine Sitzung: Der Passkey ließ sich nicht anlegen, die Seite zeigte trotzdem „wartet auf Freigabe“, und die Anmeldung scheiterte später mit „Für diese E-Mail ist kein Passkey hinterlegt“. Jetzt weist die Seite auf die Bestätigung hin und öffnet nach dem Klick auf den Link die Passkey-Einrichtung (auch vor der Freigabe, mit eingeschränkter Sitzung). Scheitert die Einrichtung (abgebrochen, nicht unterstützt), bleibt die Seite stehen und lässt es wiederholen, statt „wartet auf Freigabe“ zu zeigen. Der Hinweis bei der Anmeldung nennt jetzt den Ausweg „Passwort vergessen“ bzw. den Administrator.
- **Gesperrter Mac startet kein Tracking mehr.** Ein Mac, der nie herunterfährt und im Hintergrund aufwacht, startete im Startzeitfenster ein Tracking, obwohl der Bildschirm noch gesperrt war. Der Companion markiert seine Ereignisse jetzt mit dem Sperrzustand; bei gesperrtem Bildschirm startet das Tracking nicht von selbst (auch nicht auf dem Server), sondern sofort nach dem ersten echten Entsperren, wenn das Zeitfenster dann noch läuft.
- **Windows: Herunterfahren stoppt das Tracking zuverlässiger.** Hielt beim Herunterfahren gerade ein Netzwerkaufruf die Companion-Engine, konnte das Ereignis nicht mehr aufgenommen werden, und das Tracking lief scheinbar weiter. Der Companion sichert das Herunterfahren jetzt zuerst in einer Marker-Datei und trägt es sonst beim nächsten Start mit dem echten Zeitpunkt nach.
- **Update-Hinweise.** Der Server fragt höchstens alle 6 Stunden bei GitHub (`api.github.com`) nach dem neuesten Release, ohne Benutzerdaten und nie im Demo-Modus. Administratoren sehen oben „Neue Version x.y.z verfügbar“ (je Version wegklickbar) mit Link zu den Versionshinweisen und der Anleitung; unter *Serververwaltung → System* stehen installierte/neueste Version, Zeitpunkt der Prüfung, **Jetzt prüfen** und der Schalter **Nach Updates suchen**. Abschalten für abgeschottete Installationen: `TICKLY_UPDATE_CHECK=0` (hat Vorrang), Repository: `TICKLY_UPDATE_REPO`. Der Hinweis „veraltet“ bei Companion-Geräten nutzt dieselbe Quelle (`COMPANION_LATEST_VERSION` hat weiter Vorrang).
- **Companion meldet Updates.** Das Fenster zeigt „Update verfügbar (x.y.z)“ mit *Herunterladen* (Installer für das eigene System im Browser) und *Versionshinweise*, das Tray-Menü den Eintrag „Update verfügbar …“. Die Information kommt vom Server (neues Feld `update` im Gerätezustand), der Companion geht nicht selbst ins Netz und behält sie offline. Keine stille Selbstinstallation, die Installer sind nicht signiert.
- **Download-Hinweis in der Weboberfläche.** Wer noch kein Companion-Gerät gekoppelt hat, sieht auf Übersicht und Companion-Seite einen ausblendbaren Hinweis mit *Für macOS laden*, *Für Windows laden* (dein System hervorgehoben) und *Gerät koppeln*. Ausgeblendet kommt er nach 30 Tagen oder über den Link auf der Companion-Seite wieder. Dort stehen die Download-Links auch dauerhaft neben dem Kopplungscode, mit Version und Dateigröße.
- **Persönliche API-Schlüssel und Schnittstelle `/api/v1`.** Einstellungen → „API-Schlüssel“: Schlüssel mit Bezeichnung, Laufzeit (30/90/180 Tage, 1 Jahr, unbegrenzt) und Berechtigung (nur lesen oder lesen und schreiben) anlegen; der Klartext erscheint nur einmal, gespeichert wird nur ein Hash plus Kürzel. Liste mit Ablauf und „zuletzt benutzt“, jeder Schlüssel einzeln widerrufbar, höchstens 20 aktive je Benutzer.
- **Schnittstelle** (`Authorization: Bearer tkl_…`, nur unter `/api/v1`): `me`, `status`, `days`, `days/{datum}`, `balance`, `absences` (lesen, anlegen, ändern, löschen), `tracking/start|pause|stop` (auch Ende vorab festlegen), `entries` (Zeit eintragen), `export.csv`. Gerechnet wird mit denselben Funktionen wie in der Weboberfläche. Beschreibung mit curl-Beispielen: `docs/API.md`.
- **Serververwaltung → API-Schlüssel:** Übersicht aller Schlüssel mit Suche und Statusfilter, Schlüssel ungültig machen; Richtlinie: Schlüssel erlauben (Standard an), unbegrenzte Laufzeit erlauben (Standard an), längste Laufzeit. Bei „aus“ werden Schlüssel nicht mehr akzeptiert; gesperrte Benutzer können sie nicht nutzen. Eine Passwortänderung widerruft Schlüssel nicht (dokumentiert).
- Falsche API-Schlüssel zählen wie falsche Anmeldungen für die automatische IP-Sperre; Anlegen, Widerrufen und Ablehnungen stehen im Protokoll. Die neue Tabelle `api_keys` (Migration 0016) ist Teil der Sicherung.

## 0.9.18

Aktualisierung von 0.9.17: Server und Companion ändern sich (keine Datenbankänderung). Die Rüstzeit beim Start und Herunterfahren rechnet der Companion mit; ein älterer Companion ignoriert sie.

- **Betriebssystem stimmt jetzt.** Übersicht, Seitenleiste und „Arbeitsbeginn“ zeigten immer das zuerst gekoppelte Gerät (z. B. „macOS“), auch wenn heute ein Windows-Rechner gemeldet hat. Der Tag merkt sich jetzt das Betriebssystem des meldenden Rechners. Für ältere Tage ohne diese Angabe gilt das zuletzt aktive Gerät.
- **Rüstzeit** (Einstellungen → Zeiterfassung): Zusatzzeit in Minuten *nach dem Rechnerstart* und *beim Herunterfahren*, je 0–120 (Standard 0 = aus). Nach dem Start beginnt das erste Tracking entsprechend früher (nicht vor 00:00 und nicht vor dem Ende der vorherigen Arbeitszeit). Beim Herunterfahren endet die Arbeitszeit entsprechend später (höchstens 24:00). Beides steht in den Ereignissen („inkl. 5 Min. Rüstzeit“). Beim Start zählt sie, wenn das Tracking mit dem Rechnerstart beginnt: automatisch im Zeitfenster, nach längerem Herunterfahren oder mit „ab Rechnerstart“. Vergangene Tage ändern sich nicht.
- **Neustart zählt durchgehend.** Fährt der Rechner herunter und startet in weniger als der Mindestdauer einer Sperre (Standard 15 Minuten, „Gesperrte Zeit als Pause werten“ muss an sein) wieder, läuft das Tracking ohne Lücke weiter: die kurze Unterbrechung zählt als Arbeitszeit, wie eine Sperre unter der Mindestdauer. Für einen Neustart gibt es keine Rüstzeit. Das gilt auch ohne Rüstzeit-Einstellung und ändert, wie ein Neustart bisher gezählt wurde (die Lücke zählte nicht).

## 0.9.17

Aktualisierung von 0.9.16: Server und Companion ändern sich (keine Datenbankänderung). Die Rückfrage nach einer längeren Sperre braucht den neuen Companion; ältere Companions laufen unverändert weiter.

- **Pause oder Arbeitszeit?** War der Rechner mindestens 15 Minuten gesperrt (oder im Ruhezustand), fragt der Companion nach dem Entsperren, ob das eine Pause oder Arbeitszeit war (z. B. ein Termin ohne Rechner). Er bringt dazu sein Fenster nach vorn und zeigt eine Mitteilung. *Pause* lässt die Zeit als Pause stehen, *Arbeitszeit* zählt sie als Eintrag „Termin“. Bis zur Antwort bleibt es eine Pause. Die Antwort funktioniert auch offline und steht in den Ereignissen.
- **Ende-Empfehlung in der Mail „Läuft dein Tracking noch?“.** Die Mail nennt die letzte bekannte Aktivität am Rechner, also den Beginn der laufenden Sperre oder, wenn sich der Companion nicht mehr meldet, sein letztes Lebenszeichen. Der Knopf *Tracking um … Uhr beenden* öffnet in Tickly das Beenden mit genau diesem Ende samt Vorschau. Beendet wird erst, wenn du bestätigst. Wird der Rechner gerade benutzt, bleibt es beim bisherigen Text.
- **Mehr Einträge pro Tag.** Unter *Zeiten bearbeiten* lassen sich Tage mit bis zu 5000 Abschnitten speichern (bisher 500). An Tagen mit vielen Programmwechseln schlug das Speichern sonst mit „Zu viele Abschnitte an einem Tag“ fehl.

## 0.9.16

Aktualisierung von 0.9.15: Es ändert sich nur der Server mit der Weboberfläche (keine Datenbankänderung); der Companion braucht kein Update.

- **Beginn und Ende im Tooltip.** Fährst du im Dashboard oder in der Auswertung über einen Tagesbalken, zeigt der Tooltip jetzt auch die Uhrzeiten, z. B. „07:27–15:59 Uhr“, beim laufenden Tag „ab 07:52 Uhr (läuft)“.

## 0.9.15

Aktualisierung von 0.9.14: Es ändert sich nur der Server mit der Weboberfläche (keine Datenbankänderung); der Companion braucht kein Update und läuft in 0.9.14 weiter.

- **Ende vorab festlegen.** Beim Beenden mit eigener Uhrzeit (*Ende festlegen …*) darf die Zeit jetzt auch **später** liegen: Das Tracking läuft weiter und endet zu dieser Zeit von selbst, auch ohne Companion, und zwar auf die Minute genau, selbst wenn es erst später bemerkt wird (Prüfung alle 10 Sekunden). Die Übersicht zeigt das Ende mit *Ändern …* und *Aufheben*; beendest du von Hand, entfällt es. Wird der Rechner vorher heruntergefahren, entfällt das Ende ebenfalls (Hinweis in den Ereignissen), und das Tracking läuft beim nächsten Start normal weiter. Die Vorschau rechnet den Tag, wie er dann aussähe.
- **Administrator-Schalter** (Serververwaltung → Richtlinien, bei „Nachträgliches Bearbeiten“): *Beginn eines laufenden Trackings ändern* und *Ende vorab festlegen* lassen sich ausschalten (Standard: an). Ausgeschaltet verschwindet der Knopf bzw. das Ende muss jetzt oder früher liegen.
- **Reiterleisten:** Der Scrollbalken erscheint nur, wenn die Reiter nicht in die Breite passen, und dann dauerhaft; der Balken nach oben/unten ist weg. *Beginn ändern …* steht vor *Ende festlegen …*.
- **Beginn des laufenden Trackings ändern.** Neuer Knopf *Beginn ändern …* in Übersicht und Tagesansicht: Der Beginn lässt sich früher oder später setzen, mit Vorschau von Brutto und Netto. Die neue Zeit zählt sofort, auch im Companion (er übernimmt sie nach wenigen Sekunden). Früher geht bis zum Ende der vorherigen Arbeitszeit; die Änderung steht in den Ereignissen und im Protokoll.

## 0.9.14

Aktualisierung von 0.9.13: Es ändert sich nur die Weboberfläche (keine Datenbankänderung). Der Companion ist funktional unverändert, ein Update ist nicht nötig.

- **Zeiten bearbeiten neu gestaltet.** Programmwechsel erscheinen nicht mehr als einzelne Einträge: Ein Eintrag ist die Zeit zwischen zwei Unterbrechungen (Rechnerstart, Pause, Sperre, Ende), die Programme darin stehen als Etiketten. Neue und verschobene Einträge **ersetzen, was an ihrer Stelle steht** – eine Pause von 12:00 bis 12:30 in einer Tagesbuchung von 7 bis 16 Uhr teilt sie in 7–12 und 12:30–16 Uhr. Neu: ein Formular **Eintrag hinzufügen** mit Art (Arbeitszeit oder Pause), Zeiten (mit Uhrzeit-Auswahl in 24 Stunden), Bezeichnung und Notiz und einer Vorschau, was ersetzt wird, Zeitleiste als Vorschau, Dauer je Eintrag, Summen im Fuß und bei Lücken (Rechner aus, Termin vor Ort, Löschen) die Schaltflächen **Nachbuchen** (Formular mit den Zeiten der Lücke) und **Als Arbeitszeit füllen**. Das Fenster zeichnet sich bei Änderungen ohne Flackern neu, Fokus und Scrollstand bleiben erhalten.

## 0.9.13

Aktualisierung von 0.9.12: keine Änderung am Server, nur der Companion ist neu.

- **Companion: Tickly-Dienst oder Self-hosted.** Beim Koppeln ist standardmäßig der Tickly-Dienst (`tickly.m-hause.de`) gewählt, die Adresse muss nicht eingegeben werden. Mit **Self-hosted** trägt man die Adresse des eigenen Servers ein. Ein schon eingetragener fremder Server bleibt als Self-hosted vorgewählt.

## 0.9.12

Aktualisierung von 0.9.11: Die Datenbank wird beim Start automatisch angepasst (Migration 0015). Server und Companion gemeinsam aktualisieren (neues Ereignis `end`).

- **Lizenz: GPL statt MIT.** Ab dieser Version steht Tickly unter der GNU General Public License, Version 3 oder später (`LICENSE`, Angaben in `Cargo.toml` und `package.json`). Bis 0.9.11 veröffentlichte Versionen bleiben unter MIT.
- **E-Mail-Adressen müssen bestätigt werden:** Ändert ein Benutzer seine Adresse (im Profil) oder ein Administrator ändert sie, gilt die neue erst, wenn der Link in der Mail an die **neue** Adresse geöffnet wird (24 Stunden gültig). Bis dahin bleibt die bisherige Adresse, und die Änderung steht als „wartet auf Bestätigung“ im Profil und im Bearbeiten-Fenster. Danach erhält die bisherige Adresse eine Info-Mail. Ohne eingerichteten SMTP-Server wird eine Änderung abgelehnt (die Demo ist ausgenommen). Die Datenbank wird angepasst (Migration 0015).
- **Serververwaltung:** Die Felder Rolle, Wochensoll und Überstunden-Übertrag im Fenster „Benutzer bearbeiten“ stehen jetzt in einer Flucht.
- **Tracking beenden im Companion:** Neuer Knopf *Tracking beenden* im Fenster und im Tray-Menü. Er setzt das Arbeitsende, ohne die App zu schließen; *Tracking starten* setzt es später fort. Aus einer Pause heraus endet der Tag am Beginn der Pause.
- **Rückfrage „Arbeitest du gerade?“ im Companion:** Die drei Antworten stehen in einer Zeile, und der Knopf für den rückwirkenden Start nennt die Uhrzeit des Rechnerstarts (*Ja, ab 07:52 Uhr*).
- **Geräteliste aktualisiert sich selbst:** Ändert ein Companion seine Einstellung (zum Beispiel den automatischen Start), zeigt die Weboberfläche das nach wenigen Sekunden ohne Neuladen.

## 0.9.11

Aktualisierung von 0.9.10: Die Datenbank wird beim Start automatisch angepasst (Migration 0014). Server und Companion sollten gemeinsam aktualisiert werden.

- **Automatischer Tracking-Start je Gerät:** Für jedes gekoppelte Gerät lässt sich einstellen, ob das Tracking beim Rechnerstart im Zeitfenster von selbst beginnt. Aus: Der Companion fragt (je nach Einstellung) nach oder wartet, bis du das Tracking startest; ein Gerät, das schon lief, setzt es nach einem Neustart weiter fort. Die Einstellung steht im Companion-Fenster und in der Weboberfläche unter *Companion-App* beim Gerät. Neue Geräte starten automatisch.
- **„Mit Windows/macOS starten“ wandert in den Companion:** Die Einstellung gehört zum Rechner und steht jetzt im Companion-Fenster statt in den Einstellungen der Weboberfläche. Der Companion liest den Stand vom Betriebssystem, eine Änderung in den Systemeinstellungen wird also richtig angezeigt. Bei einer neuen Kopplung ist der Autostart zunächst an. Bestehende Geräte behalten ihren bisherigen Stand.
- **Einstellungen-Knopf im Companion:** Der neue Knopf im Fenster (und der Eintrag im Tray-Menü) öffnet die Weboberfläche direkt bei den Einstellungen.
- **Einheitliche Begriffe:** Überall heißt es jetzt **Tracking starten**, **pausieren**, **fortsetzen** und **beenden**; „stoppen“ und „gestoppt“ gibt es nicht mehr. Pausiert wird nur vorübergehend (der Tag bleibt offen), beendet ist der Arbeitstag. Das betrifft die Weboberfläche, das Companion-Fenster, das Tray-Menü und die Ereignistexte neuer Einträge in der Tagesansicht (bereits gespeicherte Einträge behalten ihren Text).
- **Weboberfläche, Kleinigkeiten:** Das Tickly-Logo oben links führt zur Startseite. Das Feld „Mindestlänge Passwort“ in der Serververwaltung steht bündig mit den anderen Feldern. Auf der Übersicht heißt die Überschrift „Letzten zwei Wochen“ und der Legendeneintrag „Arbeitszeit“ (statt „Bis Soll“).

## 0.9.10

Aktualisierung von 0.9.9: keine Änderungen an der Konfiguration oder Datenbank nötig. Die Änderung betrifft nur die Weboberfläche (Server); der Companion ist funktional unverändert.

- **Tagesansicht:** Die Ereignisse stehen jetzt mit den neuesten oben.

## 0.9.9

Aktualisierung von 0.9.8: keine Änderungen an der Konfiguration oder Datenbank nötig.

- **Startdatum der Zeiterfassung selbst festlegen:** Unter *Einstellungen → Profil → Zeiterfassung ab* kann jeder Benutzer das Datum ändern, ab dem Tickly Arbeitszeit und Überstundenkonto rechnet. Tage davor zählen nicht, es entstehen dort also keine Minusstunden, zum Beispiel nach Testtagen mit unvollständiger Aufzeichnung. Die Zeiten früherer Tage bleiben gespeichert und zählen wieder, wenn das Datum früher gesetzt wird. „Mitglied seit“ zeigt jetzt das Datum der Kontoanlage statt des Startdatums. Der Vorgang steht im Protokoll.

## 0.9.8

Aktualisierung von 0.9.7: keine Änderungen an der Konfiguration oder Datenbank nötig. **Der macOS-Companion muss einmal neu gekoppelt werden** (siehe unten).

- **macOS: kein Schlüsselbund mehr.** Der Companion legt das Geräte-Token unter macOS nicht mehr im Schlüsselbund ab (dort fragte macOS bei der unsignierten App nach), sondern in einer Datei `device.token` im Datenordner, nur für den Benutzer lesbar. **Nach dem Update ist einmal eine neue Kopplung nötig**; der alte Schlüsselbund-Eintrag `de.tickly.companion` kann in der Schlüsselbundverwaltung gelöscht werden. Unter Windows ändert sich nichts.

## 0.9.7

Aktualisierung von 0.9.6: Die Datenbank wird beim Start automatisch angepasst (Migration 0013).

- **Pause und Beenden im Web erreichen den Companion:** Der Companion holt den Zustand vom Server nun alle 4 Sekunden (statt nur mit dem Lebenszeichen alle 30 Sekunden), sobald nichts zu senden ist. Wird im Web pausiert oder beendet, zeigt ein laufender Companion das nach wenigen Sekunden ebenfalls.
- **Warnung bei zwei Companions:** Startet ein zweiter Companion das Tracking, während ein anderer desselben Benutzers noch meldet, erscheint eine Warnung in der Weboberfläche und in beiden Companions („Tracking läuft auf zwei Geräten“), bis einer endet oder sie mit **Verstanden** bestätigt wird. Es wird nichts blockiert.
- **macOS:** Der Terminalbefehl, falls sich die unsignierte App nicht öffnen lässt (`xattr -dr com.apple.quarantine "/Applications/Tickly Companion.app"`), steht jetzt gut sichtbar in `docs/COMPANION.md` und im Release-Text.

## 0.9.6

Aktualisierung von 0.9.5: Die Datenbank wird beim Start automatisch angepasst (Migration 0012).

- **Plausibilitätsprüfung nach Mitternacht:** Läuft ein Tracking über Mitternacht weiter und passt das nicht zu den bisherigen Zeiten (weniger als drei Nächte in den letzten 60 Tagen mit Arbeit bis zur jetzigen Uhrzeit), fragt Tickly ab 01:00 Uhr nach, ob es versehentlich noch läuft: Hinweis auf der Übersicht, im Companion und per Mail (einmal je Nacht). Mit **Ende festlegen …** wird das Tracking am Vortag oder nach Mitternacht beendet (mit Vorschau von Brutto, Pause und Netto), **Ich arbeite wirklich** bestätigt die Nachtarbeit. Es wird nichts automatisch beendet.
- **Companion:** Die angezeigte Zeit sprang gelegentlich vor und wieder zurück. Ursache war die Anzeige, nicht die Aufzeichnung: Der Companion rechnete mit der Uhrzeit des letzten Ticks, das Fenster zählte aber ab dem Eintreffen der Meldung weiter. Dauerte eine Übertragung zum Server länger, entstand ein Versatz in Höhe dieser Dauer. Jetzt rechnet der Companion die Anzeige zum Abfragezeitpunkt und das Fenster zählt von diesem Bezugszeitpunkt aus weiter. Aufgezeichnet wird weiterhin nur vom Companion; der Server wendet dessen Ereignisse an und rechnet nicht parallel mit.

## 0.9.5

Aktualisierung von 0.9.4: keine Änderungen an der Konfiguration oder Datenbank nötig.

- E-Mails zeigen oben das Tickly-Logo. Es ist als Bild in die Mail eingebettet (nicht als Link), erscheint also auch dort, wo Mailprogramme Fremdbilder blockieren, und unabhängig von der Erreichbarkeit des Servers.
- Die Seitenleiste zeigt unten links die laufende Serverversion („Server 0.9.4“).
- Der Menüpunkt „Benutzerverwaltung“ heißt jetzt **Serververwaltung**, denn er enthält mehr als die Benutzer (Richtlinien, Sicherheit, E-Mail, Sitzungen, Protokoll, Sicherung).

## 0.9.4

**Releases entstehen lokal:** `scripts/release.sh` baut die Installer und das Docker-Image auf dem Entwicklungsrechner (Windows nur noch als `…-setup.exe`, kein `.msi`). Die Compose-Datei wurde dabei erstmals in einem echten Docker getestet.

**macOS:** Die Companion-App wird nur noch für Apple Silicon (arm64) gebaut, Intel-Macs werden nicht mehr unterstützt (letzte Version dafür: 0.9.3). Die Datei heißt jetzt `…_aarch64.dmg`.

Aktualisierung von 0.9.3: Die Datenbank wird beim Start automatisch erweitert. Konten, bei denen der Überstunden-Stand zu Beginn 0 ist, werden nach der Anmeldung einmal danach gefragt (mit „Keine Überstunden“ bestätigt man 0).

- **Beenden zeigt Minus:** Das Fenster „Tracking beenden“ zeigt zusätzlich den Saldo des Tages (Netto − Soll) und das Überstundenkonto vorher und nachher. Endet der Tag mit Minus, weist ein Hinweis darauf hin, dass es dem Überstundenkonto abgezogen wird.
- Fehlerbehebung: Die voraussichtliche Tagesende-Zeit konnte über 24 Uhr hinausgehen („28:58“ bei Beginn um 20:27). Sie steht jetzt als „04:58 (morgen)“.
- Fehlerbehebung: Plus- und Minuswerte in Zeilen mit Beschriftung (z. B. Einstellungen, Beenden-Fenster) hatten keine Farbe.
- **Überstunden-Stand zu Beginn nachtragen:** Konten, bei denen er noch nicht festgelegt ist (erster Administrator über die Einrichtung, direkt vom Administrator angelegte Konten, bestehende Konten mit 0), sehen nach der Anmeldung ein Eingabefenster und einen Hinweis. Der Benutzer legt ihn **einmalig** selbst fest (auch „Keine Überstunden“ = 0), danach kann ihn nur noch ein Administrator ändern. Die Einrichtungsseite fragt ihn ebenfalls ab. In der Benutzerverwaltung steht „noch nicht festgelegt“. Zuvor stand in den Einstellungen irreführend „Bei der Registrierung festgelegt“.
- Sicherheitsfragen: In der Auswahl lässt sich jede Frage nur einmal wählen (in den anderen Auswahlfeldern ist sie ausgegraut). Bisher meldete erst das Absenden den Fehler.

## 0.9.3

**Wichtig beim Aktualisieren von 0.9.2:** Der Port lauscht jetzt standardmäßig auf **allen Adressen** (`0.0.0.0`), vorher nur lokal. Wer ihn weiter nur lokal erreichbar halten will, setzt `TICKLY_BIND=127.0.0.1` in der `.env`. Sonst gehört `ORIGIN_SECRET` gesetzt (und eine Firewall davor). Den Cloudflare-Tunnel (`--profile tunnel`) gibt es in der Compose-Datei nicht mehr.

- **Betrieb hinter eigenem Proxy:** Der Cloudflare-Tunnel ist aus der Compose-Datei entfernt (`CLOUDFLARE_TUNNEL_TOKEN` entfällt). Der Port lauscht jetzt auf `0.0.0.0` (einstellbar mit `TICKLY_BIND`, z. B. `127.0.0.1`); davor gehört ein Proxy mit TLS (Zoraxy, Nginx, Caddy, Cloudflare). **Wer bisher den Tunnel nutzte, muss ihn selbst betreiben oder einen anderen Proxy wählen.**
- **Origin-Prüfung (`ORIGIN_SECRET`):** Ist der Wert gesetzt, werden nur Anfragen mit dem Header `X-Origin-Secret` angenommen, alle anderen bekommen 403 und einen Protokolleintrag (Art „Origin-Prüfung“, höchstens einmal je Adresse und Minute). Der Healthcheck des Containers ist ausgenommen. Die Administration zeigt, ob die Prüfung aktiv ist.

## 0.9.2

Aktualisierung von 0.9.1: Die Datenbank wird beim Start automatisch erweitert (neue Tabellen für Sicherheitsfragen und Hinweise). `ADMIN_EMAIL`/`ADMIN_PASSWORD` stehen nicht mehr in der Compose-Datei; neue Installationen legen den Administrator im Browser an, bestehende bleiben unverändert. Bestehende Konten ohne Sicherheitsfragen sehen einen Hinweis zum Festlegen.

- **Benutzer direkt anlegen:** Administratoren können ein Konto sofort mit Initialpasswort anlegen (statt per Einladungslink). Beim ersten Anmelden legt der Benutzer ein eigenes Passwort fest und trägt fehlende Sicherheitsfragen nach (auch bei jedem anderen Initialpasswort für ein Konto ohne Fragen).
- **Zeiterfassung rein im Web:** Das Tracking lässt sich ohne Companion starten („Im Web starten“) und beenden. „Tracking beenden“ zeigt vorher den Zeitpunkt samt Brutto, Pause und Netto; „Ende festlegen …“ beendet mit eigener Uhrzeit (alles danach entfällt, Vorschau für Brutto/Netto). Der bisherige Knopf „Stoppen“ heißt jetzt „Pause“. Der Hinweis „Companion nicht aktiv“ bleibt. Ohne Companion läuft das Tracking über Mitternacht weiter.
- **Mail bei langem Tracking:** Läuft das Tracking 10 Stunden (Brutto; einstellbar, 0 = aus), erscheint ein Hinweis auf der Übersicht und eine Mail „Läuft dein Tracking noch?“, höchstens einmal am Tag.
- **Passwort zurücksetzen per Sicherheitsfragen:** Bei der Registrierung (und bei der Einrichtung) wählt man drei Fragen aus Vorschlägen oder eigene; unter „Passwort vergessen“ lässt sich das Passwort damit selbst zurücksetzen. Alle Antworten müssen stimmen (Groß-/Kleinschreibung, Leer- und Satzzeichen egal), nur als Hash gespeichert, Sperre nach 5 Fehlversuchen je Konto, IP-Sperre, Hinweis-Mail, alle Sitzungen enden, der zweite Faktor bleibt. Bestehende Konten werden per Hinweis zum Festlegen aufgefordert; Fragen sind unter Einstellungen änderbar. Administratoren können den Weg abschalten (Registrierung & Richtlinien). Sicherungen enthalten die Antworten.
- **Initialpasswort durch Administratoren:** „Neues Passwort setzen“ in der Benutzerverwaltung (eigenes oder zufällig erzeugt). Der Benutzer muss es beim nächsten Passwort-Login ändern, bis dahin ist die Sitzung gesperrt. Ersetzt die bisherige Attrappe „Passwort-Reset senden“.
- Fehlerbehebung: In der Benutzerverwaltung wurde der „Selbst“-Schutz fest auf das Demo-Konto bezogen.
- Fehlerbehebung: Ein falsches Passwort beim Ändern meldete fälschlich „Sitzung abgelaufen“.
- **Ersteinrichtung im Browser:** Der erste Administrator wird nicht mehr über `ADMIN_EMAIL`/`ADMIN_PASSWORD` in der Compose-Datei angelegt, sondern beim ersten Aufruf in der Weboberfläche. Ein Einrichtungscode aus dem Server-Protokoll schützt davor, dass ein Fremder die Einrichtung zuerst abschließt. Bis dahin ist die Registrierung gesperrt. (`ADMIN_EMAIL`/`ADMIN_PASSWORD` funktionieren für Skripte weiterhin, stehen aber nicht mehr in Compose und `.env.example`.)
- **`RUN_AS`:** Benutzer (uid:gid) des Server-Containers einstellbar, damit Sicherungen im eigenen Verzeichnis dem eigenen Benutzer gehören.
- **`DB_PATH`:** Das Datenverzeichnis der Datenbank lässt sich in der `.env` auf einen eigenen Pfad legen (Standard bleibt das Docker-Volume).
- Eine leere Installation (noch kein Benutzer) wird nicht automatisch gesichert; so verdrängt sie im Notfall keine guten Sicherungen.
- `.env.example` und Installationsanleitung: Befehle zum Erzeugen langer, sicherer Werte für `DB_PASSWORD` und `TICKLY_SECRET`.
- Fehlerbehebung: Das Dashboard blieb leer, wenn ein Konto weniger als 61 Tage Verlauf hatte (betraf neue Konten im Echtbetrieb).

## 0.9.1

Erste veröffentlichte Version; Funktionsumfang wie unter 0.9.0 beschrieben (0.9.0 wurde nie veröffentlicht).

- Release-Workflow: ohne Apple-Zertifikat werden unsignierte macOS-Installer gebaut, statt am Signieren zu scheitern.
- Prototyp entfernt.

## 0.9.0 – Erste Veröffentlichung

Funktionsumfang:

- **Erfassung:** Companion-App für Windows und macOS (Tauri) mit Arbeitsbeginn, Sperre/Ruhezustand, aktiver App, Neustart-Fortsetzung, Absturz-Erkennung, Rückfrage „Arbeitest du gerade?“, automatischem Start per Zeitfenster, Stoppen/Fortsetzen (auch in der Weboberfläche) und **Offline-Betrieb** mit späterer Übertragung.
- **Berechnung:** Soll je Wochentag, Brutto/Netto, automatische Pausenregeln, Feiertage je Bundesland, Urlaub/Krankheit/Zeitausgleich, eigene freie Tage, Überstunden je Woche/Monat/gesamt, Prognose, Übertrag bei der Registrierung.
- **Auswertung:** Tagesansicht mit Zeitverlauf und Programmwechseln, Wochen-/Monats-/Jahresstatistik (Arbeitszeit ohne Pausen je Tag), App-Rangliste mit Symbolen, CSV-Export, Hell/Dunkel/System.
- **Nachträglich bearbeiten** und manuell ergänzen, mit Protokoll und einstellbarem Zeitraum.
- **Benutzer:** offene oder geschlossene Registrierung, Freigabe, Einladungen, E-Mail-Bestätigung, Passwort zurücksetzen/ändern, Passwortrichtlinie.
- **Anmeldung:** Passkeys, Authenticator-App (TOTP) mit Wiederherstellungscodes, **MFA-Pflicht mit Karenzzeit**, einstellbare Sitzungsdauer.
- **Betrieb:** PostgreSQL, Docker/Compose, Cloudflare-Tunnel, echte Client-IP hinter Proxy, **Protokoll**, **automatische IP-Sperren** mit Entsperren, Sitzungen und Geräte (IP, Land, Version) für Administratoren, **SMTP per Oberfläche**, **Sicherung/Wiederherstellung** mit Zeitplan, getrenntem Verzeichnis und Verschlüsselung (`TICKLY_SECRET`).

Lizenz: MIT.

Bekannte Grenzen siehe [README](README.md#bekannte-grenzen): Windows-Companion nicht auf Windows getestet, Installer unsigniert, Docker-Image in dieser Umgebung nicht gebaut.
