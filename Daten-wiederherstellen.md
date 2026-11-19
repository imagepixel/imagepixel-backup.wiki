Sie können einen ganzen Ordner aus einem früheren Stand zurückholen oder einzelne Dateien aus dem Backup herauskopieren. Beides geht auch auf einem neuen Rechner.

## Auf einem neuen oder neu eingerichteten Rechner

1. Installieren Sie Imagepixel Backup, siehe [Erste Schritte](Erste-Schritte).
2. Wählen Sie auf dem Startbildschirm **Daten wiederherstellen**.
3. **Wo liegt Ihr Backup?** Wählen Sie Imagepixel Storage oder USB-Festplatte und geben Sie die Zugangsdaten beziehungsweise den Ordner an. Bei Imagepixel Storage zeigt das Programm nach dem Einfügen des Einrichtungscodes, welche Backups in Ihrem Speicher liegen. Haben Sie beim Einrichten einen Ordner im Speicher angegeben, wählen Sie dieses Backup mit einem Klick aus oder tragen Sie den Ordner ein.
4. **Ihr Verschlüsselungs-Passwort:** Geben Sie das Passwort ein, das Sie beim Einrichten des Backups festgelegt haben.
5. Klicken Sie auf **Backup öffnen**.

![Wiederherstellen in zwei Schritten: Ort des Backups und Passwort](images/wiederherstellen-anmelden.png)

Das Programm zeigt danach direkt Ihre gesicherten Stände. Es legt dabei nichts Neues an: Findet es an dem angegebenen Ort kein Backup, meldet es das.

Auf einem Rechner, auf dem das Programm schon eingerichtet ist, klicken Sie in der Übersicht auf **Wiederherstellen …**.

## Einen ganzen Ordner zurückholen

![Liste der gesicherten Stände mit Datum, Ordner und Größe](images/wiederherstellen.png)

1. Wählen Sie in der Liste den Stand aus, den Sie zurückholen möchten. Jede Zeile nennt Datum, Ordner und Größe; liegen Ihre Sicherungen an mehreren Zielen, auch das Ziel.
2. Wählen Sie unter **Wohin soll wiederhergestellt werden?** einen Zielordner.
3. Klicken Sie auf **Wiederherstellen**.

Der Ordner wird unter seinem Namen in den Zielordner gelegt. Wählen Sie als Ziel zum Beispiel `D:\Wiederhergestellt`, finden Sie Ihre Dokumente danach unter `D:\Wiederhergestellt\Dokumente`.

Wählen Sie am besten einen leeren Zielordner. Liegen dort schon Dateien mit gleichem Namen, werden sie durch den Stand aus dem Backup ersetzt.

## Einzelne Dateien herauskopieren

Brauchen Sie nur einzelne Dateien, öffnen Sie das Backup unter Windows und Linux als Laufwerk:

1. Klicken Sie auf **Als Laufwerk öffnen**, in der Liste der Stände oder in der Übersicht. Unter Windows schlägt das Programm in der Übersicht bei **Verbinden als Laufwerk** einen freien Laufwerksbuchstaben vor; Sie können dort einen anderen freien wählen.
2. Der Explorer öffnet ein neues Laufwerk, unter Linux öffnet der Dateimanager einen Ordner. Jeder Ordner darin ist ein gesicherter Stand, benannt nach Datum und Uhrzeit, zum Beispiel `2026-11-14_17-42-28`. Unter Linux führt zusätzlich `latest` zum neuesten Stand.
3. Öffnen Sie den gewünschten Stand und kopieren Sie die Dateien an einen Ort Ihrer Wahl.
4. Klicken Sie in der Übersicht auf **Trennen**, wenn Sie fertig sind.

Das Laufwerk ist schreibgeschützt. Sie können darin nichts ändern, umbenennen oder löschen, Ihr Backup bleibt also unverändert. Beim ersten Öffnen einer Datei wird sie aus dem Speicher geladen; das kann bei großen Dateien einen Moment dauern.

Das Laufwerk verschwindet von selbst, wenn Sie das Programm beenden.

Haben Ihre Ordner verschiedene Ziele, wählen Sie in der Übersicht bei **Ziel** aus, welches das Laufwerk zeigt.

Auf dem Mac gibt es das Laufwerk nicht. Stellen Sie dort den Ordner in einen leeren Zielordner wieder her und nehmen Sie die gewünschten Dateien von dort.

## Verschlüsselt ansehen

**Verschlüsselt öffnen** neben **Laufwerk öffnen** zeigt dieselben Sicherungen so, wie sie im Speicher liegen: verschlüsselt, mit Prüfsummen als Namen und nur zum Lesen. Das dient nur dazu, selbst nachzusehen, dass ohne Ihr Passwort nichts lesbar ist; zum Wiederherstellen nehmen Sie das normale Laufwerk oder die Liste der Stände. Bei einer USB-Festplatte öffnet sich der Ordner des Backups im Explorer. Auf dem Mac gibt es diese Ansicht nicht.

## Danach wieder sichern

Auf einem neuen Rechner wird nach dem Wiederherstellen noch nichts gesichert. Gehen Sie über **Zurück zur Übersicht** und fügen Sie dort mit **Ordner hinzufügen** die Ordner hinzu, die ab jetzt gesichert werden sollen.
