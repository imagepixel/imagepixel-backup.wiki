## Fragen

**Gibt es das Programm auch für Mac und Linux?**
Ja. Für den Mac gibt es das Programm ab macOS 12, siehe [Installation auf dem Mac](Installation-auf-dem-Mac), für Ubuntu und CachyOS ein Paket, siehe [Installation unter Linux](Installation-unter-Linux).

**Muss der Rechner eingeschaltet sein?**
Ja. Gesichert wird nur, wenn der Rechner läuft und das Programm im Infobereich neben der Uhr aktiv ist, auf dem Mac in der Menüleiste. Eine verpasste Sicherung wird nachgeholt, sobald das Programm wieder läuft.

**Kann ich weiterarbeiten, während gesichert wird?**
Ja. Die Sicherung läuft im Hintergrund. Über **Pausieren** halten Sie eine laufende Sicherung an, bis Sie auf **Fortsetzen** klicken. **Abbrechen** beendet nur den laufenden Durchgang; die nächste Sicherung holt den Rest nach.

**Läuft die Sicherung weiter, wenn ich das Fenster schließe?**
Ja. Das Programm bleibt im Hintergrund geöffnet und sichert weiter; beim ersten Schließen und während einer laufenden Sicherung weist es darauf hin. Nur wenn Sie es über das Symbol im Infobereich beenden, finden keine Sicherungen mehr statt. Läuft dabei gerade eine Sicherung, fragt das Programm vorher nach und setzt sie nach dem nächsten Start von selbst fort.

**Kann ich Dateien oder Ordner von der Sicherung ausnehmen?**
Ja, für jeden Ordner über **Ausnahmen …**, siehe [Backup einrichten](Backup-einrichten). Vor der ersten Sicherung schlägt das Programm von sich aus vor, was sich auslassen lässt.

**Wie viele ältere Stände gibt es?**
Jede Sicherung ist ein eigener Stand. Das Programm löscht keine älteren Stände.

**Kann Imagepixel meine Daten lesen?**
Nein. Die Daten werden auf Ihrem Rechner mit Ihrem Passwort verschlüsselt. Imagepixel hat dieses Passwort nicht, siehe [Ihr Verschlüsselungs-Passwort](Ihr-Verschlüsselungs-Passwort).

**Ich habe von Imagepixel einen neuen Einrichtungscode bekommen. Wo gebe ich ihn ein?**
Unter **Info** bei **Einrichtungscode oder Speicher ändern**. Gehört der Code zu Ihrem bisherigen Speicher, werden nur die Zugangsdaten erneuert; Ihre Ordner und Sicherungen bleiben, wie sie sind. Mehr dazu unter [Backup einrichten](Backup-einrichten#einrichtungscode-oder-speicher-ändern). Bis Version 0.1.7 stand dafür oben in der Übersicht der Knopf „Speicher wechseln“, in Version 0.1.6 hieß er „Ziel ändern“.

**Kann ich das Ziel eines Ordners ändern?**
Ja, über **Ziel …** bei dem Ordner. Das Programm fragt dabei, ob die bisherigen Sicherungen des Ordners am alten Ziel bleiben oder nach einigen Tagen gelöscht werden sollen. Mehr dazu unter [Backup einrichten](Backup-einrichten#das-ziel-eines-ordners-ändern).

**Kann ich nachsehen, ob meine Daten wirklich verschlüsselt sind?**
Ja. Unter Windows und Linux zeigt **Verschlüsselt öffnen** in der Übersicht Ihre Sicherungen so, wie sie im Speicher liegen: als schreibgeschütztes Laufwerk mit verschlüsselten Dateien, deren Namen Prüfsummen sind. Öffnen Sie eine davon mit einem Editor, ist ihr Inhalt unlesbar. Bei einer USB-Festplatte öffnet sich stattdessen der Ordner des Backups im Explorer.

**Kann ich mehrere Rechner sichern?**
Ja. Mehrere Rechner können in denselben Sicherungsspeicher sichern, wenn jeder dort seinen eigenen Ordner hat: Tragen Sie bei der Einrichtung unter **Ordner im Speicher** für jeden Rechner einen anderen Namen ein, zum Beispiel `Notebook` und `Büro-PC`, oder ändern Sie das Ziel später bei jedem Ordner über **Ziel …**. Die Rechner teilen sich die gebuchte Größe. Die Zugangsdaten für jeden Rechner bekommen Sie von Imagepixel.

**Was gilt für Gewährleistung und Haftung?**
Imagepixel Backup ist kostenlose, quelloffene Software und wird ohne Gewährleistung bereitgestellt; Sie nutzen das Programm auf eigene Gefahr. Imagepixel haftet nur in den Fällen, in denen das Gesetz es zwingend vorschreibt. Die [Hinweise zur Nutzung und Haftung](https://github.com/imagepixel/imagepixel-backup/blob/main/NUTZUNGSHINWEISE.md) bestätigen Sie einmal beim ersten Start; im Programm finden Sie sie später unter **Info**. Für gebuchten Speicher gelten Ihr Vertrag mit Imagepixel und die AGB.

**Wo finde ich die Lizenz und die enthaltenen Bestandteile?**
Im Programm unter **Info**. Imagepixel Backup ist quelloffen; es baut auf dem Backup-Programm restic auf.

## Meldungen des Programms

| Meldung | Was sie bedeutet | Was Sie tun können |
|---|---|---|
| Das Verschlüsselungs-Passwort passt nicht zu diesem Backup. | Das eingegebene Passwort ist nicht das, mit dem das Backup angelegt wurde. | Prüfen Sie die Eingabe mit **Passwort anzeigen**. Achten Sie auf Groß- und Kleinschreibung. |
| An diesem Ort wurde kein Backup gefunden. | Am angegebenen Ort liegt kein Backup. | Prüfen Sie Zugangsdaten und Ordner, bei Imagepixel Storage auch den Ordner im Speicher. Zeigt das Programm Backups aus Ihrem Speicher an, wählen Sie eines davon aus. Möchten Sie neu beginnen, wählen Sie **Daten sichern**. |
| Der Ordnername darf nur Buchstaben, Ziffern … | Der Ordner im Speicher enthält ein Zeichen, das dort nicht erlaubt ist. | Verwenden Sie Buchstaben, Ziffern, Leerzeichen, Punkt, Bindestrich und Unterstrich. Unterordner trennen Sie mit einem Schrägstrich. |
| … liegt schon ein Backup mit einem anderen Verschlüsselungs-Passwort. | Am gewählten Ziel liegt ein Backup, das mit einem anderen Passwort angelegt wurde. | Wählen Sie ein anderes Ziel. |
| Diesen Namen verwendet der Speicher selbst. | Der Ordner im Speicher heißt wie etwas, das der Speicher selbst anlegt, zum Beispiel `data`. | Wählen Sie einen anderen Namen. |
| An diesem Ort liegt noch kein Backup. Bitte wiederholen Sie das Passwort … | Es wird ein neues Backup angelegt. | Geben Sie das Passwort ein zweites Mal ein. |
| Der Zugangsschlüssel oder der geheime Schlüssel stimmt nicht. | Die Zugangsdaten zum Speicher sind falsch. | Fügen Sie den Einrichtungscode erneut ein. Hilft das nicht, wenden Sie sich an Imagepixel. |
| Der Zugriff wurde verweigert. | Die Zugangsdaten gehören nicht zu diesem Bucket. | Fügen Sie den Einrichtungscode erneut ein oder wenden Sie sich an Imagepixel. |
| Das ist kein gültiger Einrichtungscode. | Der eingefügte Text ist kein Einrichtungscode oder er ist unvollständig. | Fügen Sie den Code vollständig ein, so wie Sie ihn von Imagepixel bekommen haben. |
| Der Speicher lehnt die Zugangsdaten ab, deshalb schlagen die Sicherungen fehl. | Die Zugangsdaten sind nicht mehr gültig, zum Beispiel nach einem Tausch durch Imagepixel. | Klicken Sie auf **Einrichtungscode oder Speicher ändern** und geben Sie den neuen Code ein, den Sie von Imagepixel bekommen haben. |
| Der Speicher ist nicht erreichbar. | Es besteht keine Verbindung zum Sicherungsspeicher. | Prüfen Sie Ihre Internetverbindung. Die nächste Sicherung läuft von selbst. |
| Der Ordner wurde nicht gefunden. | Der Ordner oder die Festplatte ist nicht erreichbar. | Schließen Sie die USB-Festplatte an. |
| … liegen ineinander. | Das Backup soll in einem Ordner liegen, der selbst gesichert wird. | Wählen Sie für das Backup oder für den gesicherten Ordner einen anderen Ort. |
| Das Backup wird gerade von einem anderen Vorgang benutzt. | Ein anderer Vorgang arbeitet gerade mit dem Backup. | Versuchen Sie es in einigen Minuten noch einmal. |
| Zum Öffnen als Laufwerk fehlt die Komponente WinFsp. | Windows: WinFsp ist nicht installiert. | Installieren Sie Imagepixel Backup erneut. |
| Zum Öffnen als Laufwerk fehlt die Komponente FUSE (Paket „fuse3“). | Linux: FUSE ist nicht installiert. | Installieren Sie Imagepixel Backup erneut, siehe [Installation unter Linux](Installation-unter-Linux). |
| Der Schlüsselbund dieses Rechners ist nicht erreichbar … | Linux: Das Programm kann Zugangsdaten und Passwort nicht sicher ablegen. | Melden Sie sich an einer Arbeitsumgebung mit Schlüsselbund an, zum Beispiel GNOME oder KDE Plasma, und entsperren Sie ihn. |
| Bitte ziehe Imagepixel Backup zuerst in den Ordner „Programme“ … | Mac: Das Programm wurde direkt aus der heruntergeladenen Datei geöffnet. | Ziehen Sie es in den Ordner „Programme“ und öffnen Sie es von dort, siehe [Installation auf dem Mac](Installation-auf-dem-Mac). |
| … Dateien nicht lesbar | Einige Dateien waren beim Sichern gesperrt. | Schließen Sie das Programm, das die Dateien geöffnet hat. Sie werden bei der nächsten Sicherung erfasst. |

Das Programm spricht Sie derzeit mit „du“ an; die Meldungen lauten dort entsprechend.

## Hilfe

Kommen Sie nicht weiter, wenden Sie sich an Imagepixel: <https://www.imagepixel.de>
