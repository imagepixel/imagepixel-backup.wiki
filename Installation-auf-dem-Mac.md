> **Die Mac-Version ist eine Beta.** Sie wurde bisher nur automatisch geprüft und noch von niemandem im Alltag benutzt. Prüfen Sie nach dem ersten Backup, ob sich Ihre Daten wiederherstellen lassen, und verlassen Sie sich vorerst nicht allein auf dieses Backup. Das Programm zeigt „(Beta)“ im Titel seines Fensters und auf der Seite **Info**.

![Startbildschirm auf dem Mac, im Titel des Fensters steht „Imagepixel Backup (Beta)“](images/mac-start.png)

## Voraussetzungen

- Ein Mac mit macOS 14 oder neuer
- Für den Sicherungsspeicher von Imagepixel: die Zugangsdaten, die Sie von Imagepixel erhalten haben, und eine Internetverbindung
- Für die Sicherung auf eine USB-Festplatte: die angeschlossene Festplatte

## Herunterladen

Auf der [Download-Seite](https://github.com/imagepixel/imagepixel-backup/releases) gibt es zwei Dateien für den Mac:

| Ihr Mac | Datei |
|---|---|
| mit Apple-Chip (M1 und neuer) | `ImagepixelBackup-Mac-Beta-Apple-Chip.dmg` |
| mit Intel-Prozessor | `ImagepixelBackup-Mac-Beta-Intel.dmg` |

Welchen Chip Ihr Mac hat, steht im Apple-Menü unter **Über diesen Mac**.

## Installieren

1. Öffnen Sie die heruntergeladene Datei.
2. Ziehen Sie **Imagepixel Backup** auf das Symbol **Applications** daneben. Das Programm liegt damit im Ordner „Programme“.
3. Werfen Sie das Laufwerk „Imagepixel Backup Beta“ im Finder wieder aus.

## Das erste Öffnen

Das Programm ist noch nicht signiert. macOS öffnet es deshalb beim ersten Mal nur mit Ihrer Zustimmung:

1. Öffnen Sie **Imagepixel Backup** im Ordner „Programme“. macOS meldet, dass es das Programm nicht überprüfen konnte. Schließen Sie die Meldung.
2. Öffnen Sie die **Systemeinstellungen** und wählen Sie **Datenschutz & Sicherheit**.
3. Weiter unten steht ein Hinweis zu „Imagepixel Backup“. Klicken Sie dort auf **Dennoch öffnen** und bestätigen Sie.

Das ist nur einmal nötig. Der genaue Wortlaut der Meldungen hängt von Ihrer Version von macOS ab.

Meldet macOS stattdessen, das Programm sei beschädigt, öffnen Sie das Programm „Terminal“, geben Sie diese Zeile ein und öffnen Sie Imagepixel Backup danach erneut:

```
xattr -dr com.apple.quarantine "/Applications/Imagepixel Backup.app"
```

Beim ersten Start fragt das Programm, was Sie tun möchten:

- **Daten sichern:** weiter mit [Backup einrichten](Backup-einrichten)
- **Daten wiederherstellen:** weiter mit [Daten wiederherstellen](Daten-wiederherstellen)

## Zugriff auf Ihre Ordner erlauben

macOS fragt, ob Imagepixel Backup auf Ordner wie „Dokumente“, „Schreibtisch“ oder „Downloads“ zugreifen darf. Erlauben Sie das. Ohne diese Erlaubnis kann das Programm die Dateien nicht lesen und meldet sie als nicht lesbar.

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
