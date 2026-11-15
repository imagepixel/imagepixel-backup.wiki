Wählen Sie auf dem Startbildschirm **Daten sichern**. Das Programm führt Sie in drei Schritten durch die Einrichtung.

![Einrichtung in drei Schritten: Ordner wählen, Ziel wählen, Passwort festlegen](images/sichern.png)

## 1. Was möchten Sie sichern?

Klicken Sie auf **Ordner auswählen** und wählen Sie einen Ordner, zum Beispiel Ihre Dokumente. Sie können mehrere Ordner nacheinander hinzufügen.

Ist auf Ihrem Rechner OneDrive, Google Drive oder iCloud Drive eingerichtet, bietet das Programm diese Speicher unter Windows und auf dem Mac als Schaltfläche an. Mehr dazu unter [Cloud-Speicher sichern](Cloud-Speicher-sichern).

Die Bilder dieser Seite zeigen Windows. Auf dem Mac und unter Linux sieht das Programm genauso aus; nur die Ordner heißen dort anders.

## 2. Wohin soll gesichert werden?

**Imagepixel Storage (empfohlen)**

Ihr Backup liegt im Sicherungsspeicher von Imagepixel. Die Zugangsdaten dafür bekommen Sie von Imagepixel:

- Am einfachsten fügen Sie den **Einrichtungscode** ein. Er beginnt mit `IPB1-` und füllt die übrigen Felder von selbst aus.
- Ohne Einrichtungscode tragen Sie **Bucket-Name**, **Zugangsschlüssel** und **Geheimer Schlüssel** einzeln ein.

**USB-Festplatte**

Ihr Backup liegt in einem Ordner Ihrer Wahl, zum Beispiel auf einer externen Festplatte oder einem Netzlaufwerk. Die Festplatte muss angeschlossen sein, wenn gesichert wird.

Der Ordner für das Backup darf nicht in einem Ordner liegen, den Sie sichern. Sonst würde sich das Backup bei jeder Sicherung selbst mitsichern.

## 3. Ihr Verschlüsselungs-Passwort

Dieses Passwort legen Sie selbst fest, mit mindestens 8 Zeichen. Bei einem neuen Backup geben Sie es zweimal ein. Über **Passwort anzeigen** können Sie Ihre Eingabe prüfen.

Lesen Sie dazu bitte [Ihr Verschlüsselungs-Passwort](Ihr-Verschlüsselungs-Passwort): Geht das Passwort verloren, kann niemand Ihr Backup wiederherstellen.

Mit **Backup starten** beginnt die erste Sicherung sofort.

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
