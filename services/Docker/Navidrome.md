#  Navidrome Setup Notes
##  How to Install Navidrome
for this installation,I used  a **Linux Container (LXC)** running **Alpine ** inside Proxmox.
 Run the following commands:
```bash 
apk add docker docker-compose #To install docker 
rc-service docker start   # Is the systemctl of alpine, used to start docker
rc-update add docker boot   # this command start docker when booting the lxc
```
---
##  Create the docker-compose.yml file 
```bash
services:
  navidrome:
    image: deluan/navidrome:latest
    user: 0:0
    ports:
      - "4533:4533"
    restart: unless-stopped
    environment:
      ND_LOGLEVEL: info
      ND_SPOTIFY_ID: "YOUR SPOTIFY ID"
      ND_SPOTIFY_SECRET: "YOUR SPOTIFY SECRET "  # you can find it on https://developer.spotify.com/dashboard
    volumes:
      - "/home/Navidrome/data:/data"
      - "/home/Navidrome/music:/music:ro"
```
---
## install Spotdl

```bash
cd "/home/Navidrome/music"
apk add python3 py3-pip
pip install spotdl  #   download your spotify playlist with a CLI
apk add ffmpeg
spotdl https://open.spotify.com/playlist/LINK_PLAYLIST   #Right-click on the playlist to get the link. 
```
> spotDL reads the playlist from Spotify but downloads the audio from other sources, mainly YouTube. Only download music you are allowed to copy. Since 2026, Spotify API access may require a Premium account, so spotDL can fail with a 403 or rate-limit error. If you get an error, download the music from YouTube using its link.> ##  start the docker compose file using:

```bash
docker compose up -d
```

Install Substreamer on your phone
Open Settings > Server and account.
Add the server URL: http://YOUR_SERVER_IP:4533
Log in with your Navidrome username and password.
Wait for the library sync to finish.
