Diese Seite beschreibt die Installation unter Windows. Für die anderen Systeme gibt es eigene Seiten: [Installation auf dem Mac](Installation-auf-dem-Mac) und [Installation unter Linux](Installation-unter-Linux).

## Voraussetzungen

- Ein Rechner mit Windows 10 oder Windows 11 (64 Bit)
- Für den Sicherungsspeicher von Imagepixel: die Zugangsdaten, die Sie von Imagepixel erhalten haben, und eine Internetverbindung
- Für die Sicherung auf eine USB-Festplatte: die angeschlossene Festplatte

## Installieren

1. Starten Sie das Installationsprogramm `ImagepixelBackup-Setup`.
2. Windows fragt, ob das Programm Änderungen an Ihrem Gerät vornehmen darf. Bestätigen Sie mit **Ja**.
3. Folgen Sie den Schritten. Zwei Optionen können Sie wählen:
   - **Beim Start von Windows im Hintergrund starten:** Lassen Sie diese Option eingeschaltet, damit Ihre Sicherungen automatisch laufen.
   - **Desktop-Symbol erstellen:** nach Wunsch.

Das Installationsprogramm bringt alles mit, was das Programm braucht. Dazu gehört WinFsp, eine Komponente, mit der Ihr Backup als Laufwerk angezeigt werden kann. Sie wird nur installiert, wenn sie auf Ihrem Rechner fehlt.

## Starten

Sie finden **Imagepixel Backup** im Startmenü.

Beim allerersten Start zeigt das Programm die [Hinweise zur Nutzung und Haftung](https://github.com/imagepixel/imagepixel-backup/blob/main/NUTZUNGSHINWEISE.md) in Kurzform. Setzen Sie den Haken und klicken Sie auf **Weiter**. Das ist nur einmal nötig.

![Seite „Bevor es losgeht“ mit den Nutzungshinweisen in Kurzform](images/nutzungshinweise.png)

Danach fragt das Programm, was Sie tun möchten:

- **Daten sichern:** weiter mit [Backup einrichten](Backup-einrichten)
- **Daten wiederherstellen:** weiter mit [Daten wiederherstellen](Daten-wiederherstellen)

## Das Symbol im Infobereich

Schließen Sie das Fenster, läuft das Programm weiter. Sie erkennen es am bunten Handabdruck im Infobereich neben der Uhr. Dort versteckt Windows Symbole manchmal hinter dem kleinen Pfeil.

- Ein Klick auf das Symbol öffnet das Fenster wieder.
- Ein Rechtsklick zeigt **Öffnen** und **Beenden**.

Solange das Programm läuft, sichert es Ihre Ordner nach dem eingestellten Zeitplan. Wenn Sie es beenden, finden keine Sicherungen statt, bis Sie es wieder starten.

## Entfernen

Sie entfernen das Programm über die Liste der installierten Apps in den Windows-Einstellungen. Ihre Einstellungen und Ihr Backup bleiben dabei erhalten. WinFsp bleibt ebenfalls installiert, weil auch andere Programme es nutzen können.
