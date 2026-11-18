Wählen Sie auf dem Startbildschirm **Daten sichern**. Das Programm führt Sie in drei Schritten durch die Einrichtung.

![Einrichtung in drei Schritten: Ordner wählen, Ziel wählen, Passwort festlegen](images/sichern.png)

## 1. Was möchten Sie sichern?

Klicken Sie auf **Ordner auswählen** und wählen Sie einen Ordner, zum Beispiel Ihre Dokumente. Sie können mehrere Ordner nacheinander hinzufügen.

Ist auf Ihrem Rechner OneDrive, Google Drive oder iCloud Drive eingerichtet, bietet das Programm diese Speicher unter Windows und auf dem Mac als Schaltfläche an. Mehr dazu unter [Cloud-Speicher sichern](Cloud-Speicher-sichern).

Die Bilder dieser Seite zeigen Windows. Auf dem Mac und unter Linux sieht das Programm genauso aus; nur die Ordner heißen dort anders.

## 2. Wohin soll gesichert werden?

**Imagepixel Storage (empfohlen)**

Ihr Backup liegt im Sicherungsspeicher von Imagepixel. Die Zugangsdaten dafür bekommen Sie von Imagepixel:

Fügen Sie den **Einrichtungscode** ein, den Sie von Imagepixel bekommen haben. Er beginnt mit `IPB1-`. Weil er Ihre Zugangsdaten enthält, zeigt das Programm ihn nach dem Einfügen als Punkte an; darunter steht „Einrichtungscode erkannt.“ Weitere Angaben brauchen Sie für die Verbindung nicht.

Darunter können Sie einen **Ordner im Speicher** angeben, zum Beispiel `Notebook`. Die Angabe ist freiwillig. Sinnvoll ist sie, wenn mehrere Rechner in denselben Sicherungsspeicher sichern: Mit je einem eigenen Ordner bleiben ihre Backups getrennt. Ohne Angabe liegt das Backup direkt im Speicher. Liegen in Ihrem Speicher schon Backups, zeigt das Programm sie an; mit einem Klick führen Sie eines davon weiter.

**USB-Festplatte**

Ihr Backup liegt in einem Ordner Ihrer Wahl, zum Beispiel auf einer externen Festplatte oder einem Netzlaufwerk. Die Festplatte muss angeschlossen sein, wenn gesichert wird.

Der Ordner für das Backup darf nicht in einem Ordner liegen, den Sie sichern. Sonst würde sich das Backup bei jeder Sicherung selbst mitsichern.

## 3. Ihr Verschlüsselungs-Passwort

Dieses Passwort legen Sie selbst fest, mit mindestens 8 Zeichen. Bei einem neuen Backup geben Sie es zweimal ein. Über **Passwort anzeigen** können Sie Ihre Eingabe prüfen.

Lesen Sie dazu bitte [Ihr Verschlüsselungs-Passwort](Ihr-Verschlüsselungs-Passwort): Geht das Passwort verloren, kann niemand Ihr Backup wiederherstellen.

Mit **Backup starten** wird das Backup eingerichtet. Vor der ersten Sicherung sieht das Programm Ihre Ordner durch. Findet es darin typische Dinge, die sich neu erzeugen lassen, zum Beispiel `node_modules`-Ordner oder temporäre Dateien, zeigt es einen Vorschlag und nennt, wie viel Platz das Auslassen spart. Die Sicherung beginnt, sobald Sie **Vorschlag übernehmen und sichern** oder **Ohne Ausnahmen sichern** gewählt haben. Liegt nichts dergleichen in einem Ordner, beginnt seine Sicherung sofort.

## Die Übersicht

Nach der Einrichtung sehen Sie die Übersicht mit Ihren gesicherten Ordnern.

![Übersicht mit Speicheranzeige und gesicherten Ordnern](images/uebersicht.png)

Für jeden Ordner legen Sie fest, wann gesichert wird:

| Einstellung | Bedeutung |
|---|---|
| Automatisch, jede Stunde | Der Ordner wird stündlich gesichert, solange das Programm läuft. |
| Täglich um … | Der Ordner wird einmal am Tag zur gewählten Uhrzeit gesichert. War der Rechner zu dieser Zeit aus, wird die Sicherung nachgeholt. |
| Nur wenn ich es starte | Gesichert wird nur, wenn Sie auf **Jetzt sichern** klicken. |

Unter jedem Ordner steht, wann er zuletzt gesichert wurde und wann die nächste Sicherung ansteht.

## Gut zu wissen

- **Die erste Sicherung dauert am längsten.** Danach wird nur übertragen, was sich geändert hat.
- **Geöffnete Dateien:** Dateien, die ein anderes Programm gerade gesperrt hat, werden übersprungen. Die Übersicht nennt dann die Zahl der Dateien, die nicht lesbar waren. Schließen Sie das betreffende Programm, werden sie bei der nächsten Sicherung erfasst.
- **Ordner entfernen:** Mit **Entfernen** wird ein Ordner nicht mehr gesichert. Die bisherigen Sicherungen dieses Ordners bleiben erhalten.
- **Weitere Ordner:** Über **Ordner hinzufügen** kommen jederzeit Ordner dazu. Ein neuer Ordner wird sofort gesichert.

## Ziel ändern

Über **Ziel ändern** in der Übersicht öffnen Sie die Einrichtung erneut, um in einen anderen Speicher oder in einen anderen Ordner Ihres Speichers zu sichern. Solange Sie dort nichts anderes einrichten, bleibt alles, wie es ist, und über **Zurück zur Übersicht** kommen Sie zurück.

Für einen anderen Ordner im selben Speicher brauchen Sie den Einrichtungscode nicht noch einmal: Lassen Sie das Feld leer, tragen Sie den Ordner ein und geben Sie Ihr Verschlüsselungs-Passwort ein. Ein Ordner, in dem noch kein Backup liegt, beginnt als neues, leeres Backup; dafür geben Sie das Passwort zweimal ein.

Das bisherige Backup wird dabei nicht verschoben. Es bleibt erhalten, belegt weiter Speicher und lässt sich wieder öffnen, indem Sie zu seinem Ordner zurückwechseln. Ihre gesicherten Ordner kommen mit ihren Zeitplänen und Ausnahmen mit und werden am neuen Ort sofort gesichert.

## Während einer Sicherung

Die Übersicht zeigt, wie weit die Sicherung ist und wie schnell sie vorankommt. Daten, die schon im Backup liegen, werden nur geprüft und nicht noch einmal übertragen; spätere Sicherungen laufen deshalb viel schneller als die erste.

- **Im Detail anzeigen** öffnet ein Fenster mit den Dateien, die gerade gesichert werden.
- **Pausieren** hält die Sicherung des Ordners an, bis Sie auf **Fortsetzen** klicken, auch über einen Neustart oder eine Aktualisierung des Programms hinweg. Was schon im Backup liegt, wird danach nicht noch einmal übertragen.
- **Abbrechen** beendet nur den laufenden Durchgang. Die nächste Sicherung nach Zeitplan holt den Rest nach.

## Ausnahmen

Ohne Ausnahmen wird ein Ordner vollständig gesichert. Über **Ausnahmen …** legen Sie für jeden Ordner fest, was ausgelassen wird:

- **Vorschläge:** temporäre Dateien, Ordner, die Entwicklungswerkzeuge neu erzeugen, Videos, Installationsdateien und Abbilder
- **Große Dateien:** Dateien oberhalb einer Größe, die Sie wählen
- **Eigene Regeln:** Dateien mit einer Endung, Dateien und Ordner mit einem Namen, oder Namen mit einem bestimmten Anfang

Eine Regel gilt in allen Unterordnern. Was Sie auslassen, fehlt in den Sicherungen, die ab dann entstehen, und lässt sich aus ihnen nicht wiederherstellen. Was schon gesichert ist, bleibt in den älteren Ständen erhalten. Die Übersicht zeigt bei jedem Ordner, wie viele Regeln gelten.
