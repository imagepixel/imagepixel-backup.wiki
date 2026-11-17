![Startbildschirm von Imagepixel Backup auf dem Mac](images/mac-start.png)

## Voraussetzungen

- Ein Mac mit macOS 12 oder neuer, mit Apple-Chip oder Intel-Prozessor
- Für den Sicherungsspeicher von Imagepixel: die Zugangsdaten, die Sie von Imagepixel erhalten haben, und eine Internetverbindung
- Für die Sicherung auf eine USB-Festplatte: die angeschlossene Festplatte

## Herunterladen

Auf der [Download-Seite](https://github.com/imagepixel/imagepixel-backup/releases) gibt es zwei Dateien für den Mac:

| Ihr Mac | Datei |
|---|---|
| mit Apple-Chip (M1 und neuer) | `ImagepixelBackup-Mac-Apple-Chip.dmg` |
| mit Intel-Prozessor | `ImagepixelBackup-Mac-Intel.dmg` |

Welchen Chip Ihr Mac hat, steht im Apple-Menü unter **Über diesen Mac**.

## Installieren

1. Öffnen Sie die heruntergeladene Datei.
2. Ziehen Sie **Imagepixel Backup** auf das Symbol **Applications** daneben. Das Programm liegt damit im Ordner „Programme“.
3. Werfen Sie das Laufwerk „Imagepixel Backup“ im Finder wieder aus.

## Das erste Öffnen

Das Programm ist noch nicht signiert. macOS öffnet es deshalb beim ersten Mal nur mit Ihrer Zustimmung:

1. Öffnen Sie **Imagepixel Backup** im Ordner „Programme“. macOS meldet, dass es das Programm nicht öffnen kann, weil es darin nicht nach Schadsoftware suchen konnte. Schließen Sie die Meldung mit **OK**.
2. Öffnen Sie die **Systemeinstellungen**:
   - ab macOS 13: **Datenschutz & Sicherheit**
   - unter macOS 12: **Sicherheit & Datenschutz**, dort der Reiter **Allgemein**
3. Dort steht ein Hinweis, dass das Öffnen von „Imagepixel Backup“ blockiert wurde. Klicken Sie daneben auf **Dennoch öffnen** und bestätigen Sie.

Das ist nur einmal nötig. Der genaue Wortlaut der Meldungen hängt von Ihrer Version von macOS ab.

Meldet macOS stattdessen, das Programm sei beschädigt, öffnen Sie das Programm „Terminal“, geben Sie diese Zeile ein und öffnen Sie Imagepixel Backup danach erneut:

```
xattr -dr com.apple.quarantine "/Applications/Imagepixel Backup.app"
```

Beim allerersten Start zeigt das Programm die [Hinweise zur Nutzung und Haftung](https://github.com/imagepixel/imagepixel-backup/blob/main/NUTZUNGSHINWEISE.md) in Kurzform. Setzen Sie den Haken und klicken Sie auf **Weiter**. Das ist nur einmal nötig.

Danach fragt das Programm, was Sie tun möchten:

- **Daten sichern:** weiter mit [Backup einrichten](Backup-einrichten)
- **Daten wiederherstellen:** weiter mit [Daten wiederherstellen](Daten-wiederherstellen)

## Zugriff auf Ihre Ordner erlauben

Bei der ersten Sicherung eines Ordners in „Dokumente“, auf dem „Schreibtisch“ oder in „Downloads“ fragt macOS, ob Imagepixel Backup auf die Dateien dort zugreifen darf. Bestätigen Sie mit **OK**. Solange die Frage offen ist, wartet die Sicherung und zeigt „Sicherung wird vorbereitet …“.

Ohne diese Erlaubnis kann das Programm die Dateien nicht lesen. Sie können sie nachträglich in den Systemeinstellungen unter **Datenschutz & Sicherheit** (macOS 12: **Sicherheit & Datenschutz**, Reiter **Datenschutz**) bei **Dateien und Ordner** erteilen.

## Automatisch starten

Damit Ihre Sicherungen ohne Ihr Zutun laufen, sollte das Programm bei jeder Anmeldung starten. Die Übersicht zeigt dafür einen Hinweis mit der Schaltfläche **Automatisch starten**. Später finden Sie die Einstellung unter **Info** bei **Bei der Anmeldung automatisch starten**.

Das geht erst, wenn das Programm im Ordner „Programme“ liegt.

![Übersicht auf dem Mac mit Speicheranzeige und gesicherten Ordnern](images/mac-uebersicht.png)

## Das Symbol in der Menüleiste

Schließen Sie das Fenster, läuft das Programm weiter. Sie erkennen es am bunten Handabdruck in der Menüleiste oben rechts. Ein Klick darauf zeigt **Öffnen** und **Beenden**.

Solange das Programm läuft, sichert es Ihre Ordner nach dem eingestellten Zeitplan. Wenn Sie es beenden, finden keine Sicherungen statt, bis Sie es wieder starten.

## Was auf dem Mac anders ist

- **Kein Laufwerk:** „Als Laufwerk öffnen“ gibt es auf dem Mac nicht. Um an einzelne Dateien zu kommen, stellen Sie den Ordner in einen leeren Zielordner wieder her, siehe [Daten wiederherstellen](Daten-wiederherstellen).
- **Cloud-Speicher:** OneDrive, Google Drive und iCloud Drive lassen sich wie unter Windows mit einem Klick sichern. Dateien, die nur online lagen, werden zum Sichern heruntergeladen und bleiben danach auf dem Mac. Achten Sie darauf, dass genug Speicherplatz frei ist.
- **Zugangsdaten und Passwort** liegen im Schlüsselbund von macOS.

## Entfernen

1. Schalten Sie unter **Info** die Einstellung **Bei der Anmeldung automatisch starten** aus.
2. Beenden Sie das Programm über das Symbol in der Menüleiste.
3. Legen Sie **Imagepixel Backup** aus dem Ordner „Programme“ in den Papierkorb.

Ihre Einstellungen und Ihr Backup bleiben dabei erhalten.
