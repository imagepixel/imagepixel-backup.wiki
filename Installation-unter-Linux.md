Für Linux gibt es Imagepixel Backup als Paket für Ubuntu und für CachyOS.

![Übersicht unter Linux mit Speicheranzeige, gesicherten Ordnern und dem Laufwerk](images/linux-uebersicht.png)

## Voraussetzungen

- Ubuntu oder CachyOS auf einem Rechner mit 64-Bit-Prozessor von Intel oder AMD. Geprüft sind Ubuntu 26.04 LTS, Ubuntu 26.10 und CachyOS.
- Eine Arbeitsumgebung mit Schlüsselbund, zum Beispiel GNOME oder KDE Plasma. Dort legt das Programm Ihre Zugangsdaten und Ihr Passwort ab.
- Für den Sicherungsspeicher von Imagepixel: die Zugangsdaten, die Sie von Imagepixel erhalten haben, und eine Internetverbindung
- Für die Sicherung auf eine USB-Festplatte: die angeschlossene Festplatte

## Herunterladen

Auf der [Download-Seite](https://github.com/imagepixel/imagepixel-backup/releases) gibt es je eine Datei:

| Ihr System | Datei |
|---|---|
| Ubuntu | `imagepixel-backup-ubuntu.deb` |
| CachyOS | `imagepixel-backup-cachyos.pkg.tar.zst` |

## Installieren

Öffnen Sie ein Terminal in dem Ordner, in dem die heruntergeladene Datei liegt, meist `Downloads`.

Ubuntu:

```
sudo apt install ./imagepixel-backup-ubuntu.deb
```

CachyOS:

```
sudo pacman -U imagepixel-backup-cachyos.pkg.tar.zst
```

Dabei wird mitinstalliert, was das Programm vom System braucht: der Zugang zum Schlüsselbund und FUSE, mit dem Ihr Backup als Laufwerk angezeigt werden kann.

Eine neue Version installieren Sie auf dieselbe Weise über die vorhandene.

## Starten

Sie finden **Imagepixel Backup** im Programmmenü.

Beim allerersten Start zeigt das Programm die [Hinweise zur Nutzung und Haftung](https://github.com/imagepixel/imagepixel-backup/blob/main/NUTZUNGSHINWEISE.md) in Kurzform. Setzen Sie den Haken und klicken Sie auf **Weiter**. Das ist nur einmal nötig.

Danach fragt das Programm, was Sie tun möchten:

- **Daten sichern:** weiter mit [Backup einrichten](Backup-einrichten)
- **Daten wiederherstellen:** weiter mit [Daten wiederherstellen](Daten-wiederherstellen)

![Einrichtung unter Linux in drei Schritten: Ordner wählen, Ziel wählen, Passwort festlegen](images/linux-sichern.png)

## Automatisch starten

Damit Ihre Sicherungen ohne Ihr Zutun laufen, sollte das Programm bei jeder Anmeldung starten. Die Übersicht zeigt dafür einen Hinweis mit der Schaltfläche **Automatisch starten**. Später finden Sie die Einstellung unter **Info** bei **Bei der Anmeldung automatisch starten**.

## Das Symbol im Infobereich

Schließen Sie das Fenster, läuft das Programm weiter. Sie erkennen es am bunten Handabdruck im Infobereich der Leiste. Je nach Arbeitsumgebung öffnet ein Klick darauf das Fenster wieder oder zeigt **Öffnen** und **Beenden**.

GNOME zeigt solche Symbole nur mit einer Erweiterung an; unter Ubuntu ist sie von Haus aus eingeschaltet. Sehen Sie kein Symbol, läuft das Programm trotzdem weiter. Sie holen das Fenster zurück, indem Sie **Imagepixel Backup** noch einmal aus dem Programmmenü starten.

Solange das Programm läuft, sichert es Ihre Ordner nach dem eingestellten Zeitplan. Wenn Sie es beenden, finden keine Sicherungen statt, bis Sie es wieder starten.

## Was unter Linux anders ist

- **Laufwerk:** „Als Laufwerk öffnen“ zeigt Ihr Backup im Dateimanager als Ordner an statt unter einem Laufwerksbuchstaben. Jeder Unterordner ist ein gesicherter Stand, benannt nach Datum und Uhrzeit; `latest` führt zum neuesten Stand.
- **Keine Cloud-Speicher:** OneDrive, Google Drive und iCloud Drive werden unter Linux nicht als Quelle angeboten, weil es diese Dienste dort nicht gibt.
- **USB-Festplatten** finden Sie unter Ubuntu im Ordner `/media` und unter CachyOS im Ordner `/run/media`, jeweils in einem Unterordner mit Ihrem Benutzernamen.
- **Zugangsdaten und Passwort** liegen im Schlüsselbund Ihrer Arbeitsumgebung.

## Entfernen

Schalten Sie zuerst unter **Info** die Einstellung **Bei der Anmeldung automatisch starten** aus und beenden Sie das Programm. Entfernen Sie es dann im Terminal.

Ubuntu:

```
sudo apt remove imagepixel-backup
```

CachyOS:

```
sudo pacman -R imagepixel-backup
```

Ihre Einstellungen und Ihr Backup bleiben dabei erhalten.
