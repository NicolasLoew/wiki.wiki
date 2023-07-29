https://hub.docker.com/r/linuxserver/firefox
1. Install Docker Compose
2. docker pull linuxserver/firefox
3. sudo nano docker-compose.yaml (add the sample docker-compose.yaml and under "environment" adjust pw and username for auth)

---
version: "2.1"

services:

  firefox:

    image: lscr.io/linuxserver/firefox:latest

    container_name: firefox

    security_opt:

      - seccomp:unconfined #optional

    environment:

      - PUID=1000

      - PGID=1000

      - TZ=Etc/UTC

      - PASSWORD=xyz

      - CUSTOM_USER=username

    volumes:

      - /path/to/config:/config

    ports:

      - 3000:3000

      - 3001:3001

    shm_size: "1gb"

    restart: unless-stopped


Delete all Docker Images that are currently stopped: `docker system prune` 