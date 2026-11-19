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

Darunter können Sie einen **Ordner im Speicher** angeben, zum Beispiel `Notebook`. Die Angabe ist freiwillig. Sinnvoll ist sie, wenn mehrere Rechner in denselben Sicherungsspeicher sichern: Mit je einem eigenen Ordner bleiben ihre Backups getrennt. Ohne Angabe liegt das Backup direkt im Speicher. Liegen in Ihrem Speicher schon Backups, zeigt das Programm sie an; mit einem Klick führen Sie eines davon weiter. Später können Sie das Ziel für jeden Ordner einzeln ändern, siehe [unten](#das-ziel-eines-ordners-ändern).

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

Unter jedem Ordner steht, wohin er gesichert wird, wann er zuletzt gesichert wurde und wann die nächste Sicherung ansteht.

## Gut zu wissen

- **Die erste Sicherung dauert am längsten.** Danach wird nur übertragen, was sich geändert hat.
- **Geöffnete Dateien:** Dateien, die ein anderes Programm gerade gesperrt hat, werden übersprungen. Die Übersicht nennt dann die Zahl der Dateien, die nicht lesbar waren. Schließen Sie das betreffende Programm, werden sie bei der nächsten Sicherung erfasst.
- **Ordner entfernen:** Mit **Entfernen** wird ein Ordner nicht mehr gesichert. Die bisherigen Sicherungen dieses Ordners bleiben erhalten.
- **Weitere Ordner:** Über **Ordner hinzufügen** kommen jederzeit Ordner dazu. Ein neuer Ordner wird sofort gesichert.

## Das Ziel eines Ordners ändern

Jeder gesicherte Ordner hat sein eigenes Ziel im Sicherungsspeicher. Über **Ziel …** bei einem Ordner in der Übersicht legen Sie fest, in welchem Ordner Ihres Speichers seine Sicherungen liegen.

![Ziel eines Ordners mit der Frage nach den bisherigen Sicherungen](images/ziel.png)

- Tippen Sie einen Namen ein, zum Beispiel `Notebook`, oder wählen Sie eines der Ziele, die schon in Ihrem Speicher liegen. Ein neues Ziel legt das Programm mit Ihrem Verschlüsselungs-Passwort an.
- Wenn sich das Ziel ändert, fragt das Programm, was mit den bisherigen Sicherungen dieses Ordners am alten Ziel passieren soll: **Behalten** oder **Löschen nach** 7, 30 oder 90 Tagen. Eine Antwort ist nicht vorausgewählt.
- Mit **Speichern** wird der Ordner ab sofort am neuen Ziel gesichert. Seine Zeitpläne und Ausnahmen bleiben.

Die bisherigen Sicherungen werden nicht verschoben. Bis zum Löschen können Sie sie weiter wiederherstellen, und sie belegen weiter Speicher. Ein geplantes Löschen steht unter dem Ordner; mit **Doch behalten** heben Sie es auf. Gelöscht wird, wenn das Programm nach Ablauf der Frist läuft, und nur die Sicherungen dieses einen Ordners. Wechseln Sie vorher zum alten Ziel zurück, bleibt dort alles erhalten.

In einem Speicher mit Objektsperre wird der Platz gelöschter Sicherungen erst frei, wenn die Sperre abgelaufen ist.

## Einrichtungscode oder Speicher ändern

Das brauchen Sie nur, wenn Sie von Imagepixel einen neuen Einrichtungscode bekommen haben, zum Beispiel nach einem Tausch der Zugangsdaten, oder wenn Ihre Sicherungen künftig an einem ganz anderen Ort liegen sollen, etwa auf einer USB-Festplatte. Sie finden es unter **Info**. Lehnt der Speicher Ihre Zugangsdaten ab, zeigt die Übersicht von selbst einen Hinweis mit demselben Knopf.

Solange Sie auf dieser Seite nichts speichern, bleibt alles, wie es ist; über **Zurück zur Übersicht** kommen Sie zurück. Ihre bisherigen Ordner stehen in Schritt 1 und behalten ihre Einstellungen. Was Sie dort entfernen, wird nach dem Speichern nicht mehr gesichert; seine bisherigen Sicherungen bleiben erhalten.

Bevor Sie speichern, sagt die Seite, was geschieht:

- **Derselbe Speicher:** Gehört der neue Code zu Ihrem bisherigen Speicher, werden nur die Zugangsdaten erneuert. Ihre Ordner, ihre Ziele und alle Sicherungen bleiben, wie sie sind.
- **Ein anderer Speicher:** Ihre Ordner ziehen mit ihren Einstellungen um und werden dort von vorn gesichert. Die bisherigen Sicherungen bleiben im alten Speicher und werden nicht gelöscht; geplantes Löschen alter Sicherungen entfällt.

Ihr Verschlüsselungs-Passwort geben Sie dabei erneut ein.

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
