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


