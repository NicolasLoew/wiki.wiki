Use at own risk. DYOR (DoYourOwnResearch!)

**1. Update packages**

`apt update`

**2. Edit sources.list**

`nano /etc/apt/sources.list`

**3. Sources list edit buster to bullseye:**

`deb http://deb.debian.org/debian bullseye main contrib non-free`

`deb http://deb.debian.org/debian bullseye-updates main contrib non-free`

`deb http://security.debian.org/debian-security bullseye-security main`

`deb http://ftp.debian.org/debian bullseye-backports main contrib non-free`


**4. Update again**

`apt-get update --allow-unauthenticated`

`apt-get update --allow-insecure-repositories`

**5. Minimal System upgrade**

`apt upgrade --without-new-pkgs`


_Just follow on-screen instructions. During the upgrade process, you may get various questions, like “Do you want to restart the service? ” OR “keep or erase config options” and so on. For example, I got a screen as follows indicating new changes: Press ‘q‘ to exit and further you may see additional screens:_ **Make sure you choose the “Yes” option!**


**6. Full Upgrade**

`apt full-upgrade`

_You may see additional prompts about restarting services or updating existing config options. Review those carefully too. For instance, I got an opportunity to update or keep the OpenSSH config file:_ For OpenSSH select "**Keep the local version currently installed**"

**7. Reboot**

_reboot_


**8. Check Debian Version**

_lsb_release -a_

_cat /etc/os-release_



***

Automated Upgrade Bash Script by AI: https://github.com/NicolasLoew/vps/blob/master/debian10to11.sh

Alternative Upgrade Bash Script by AI autonomously: https://github.com/NicolasLoew/vps/blob/master/debian10to11upgrade.sh

Inofficial ZAP Debian 10 to 11: https://github.com/NicolasLoew/wiki/wiki/Inofficial-ZAP-KVM-Debian-10-to-11-way