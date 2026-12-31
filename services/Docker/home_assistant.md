#  Home assistant Setup Notes
##  How to Install Home assistant
for this installation,I used  a **Linux Container (LXC)** running **Debian ** inside Proxmox.
 Run the following commands:
```bash 
apt update && apt install -y curl
curl -fsSL https://get.docker.com | sh
systemctl enable --now docker
```
---
##  Create the docker-compose.yml file 
```bash
services:
  homeassistant:
    image: ghcr.io/home-assistant/home-assistant:stable
    container_name: homeassistant
    network_mode: host
    privileged: true
    restart: unless-stopped
    volumes:
      - hass_config:/config
      - /dev:/dev
      - /etc/localtime:/etc/localtime:ro
      - /var/run/docker.sock:/var/run/docker.sock

volumes:
  hass_config:
    external: true
```
---
```bash
docker compose up -d
```
Enter using you http//:<0ip address>:8123
