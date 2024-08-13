
Du kannst das System updaten in dem du folgende Schritt durchführst:

`apt update` (um erst einmal alle aktuellen Updates der aktuell installierten Pakete zu holen)

`apt upgrade`(um die gerade geholten Pakete zu installieren)

`nano /etc/apt/sources.list` (um die Paketlisten zu öffnen, diese werden im nächsten Schritt auf die von Debian 11 geändert)

Du musst in der geöffneten sources.list nun die Paketquellen von Debian 10 auf Debian 11 updaten.

**Die Paketquellen für Debian 11 lauten:**

_deb http://deb.debian.org/debian bullseye main_

_deb http://deb.debian.org/debian bullseye-updates main_

_deb http://security.debian.org/debian-security/ bullseye-security main_

Danach kannst du die sources.list speichern und schließen.

`apt clean` (um den apt Cache zu leeren)

`apt update` (um die neuen Debian 11 Pakete zu suchen)

`apt full-upgrade` (um das System nun vollständig auf die nächste Debian Version zu upgraden)

`reboot` (um das System neuzustarten)

Nach diesen 7 Schritten sollte dein System nun auf Debian 11 laufen. :)