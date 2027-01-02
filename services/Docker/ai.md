#  AI Setup Notes
##  How to Install Ollama
for this installation,I used  a **Linux Container (LXC)** running **Alpine ** inside Proxmox.
 Run the following commands:
```bash 
apk add docker   #To install docker 
rc-service docker start   # Is the systemctl of alpine, used to start docker
rc-update add docker boot   # this command start docker when booting the lxc
```
---
```bash # run this command to add ollama
docker run -d -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama #uses only cpu
docker run -d --device /dev/kfd --device /dev/dri -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama:rocm # ollama will use amd gpu
docker run -d --device /dev/kfd --device /dev/dri -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama # add vulkan
docker exec -it ollama ollama run llama3.2 # run the model
```
# if u want to add other models use 
```bash
docker exec -it ollama ollama pull qwen2.5-coder:7b # like qwen2.5
```
# run this command to add open web ui
```
bash 
docker run -d \
  -p 8080:8080 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```
---
## Access Open web ui
```
http://IP_address:8080
```
---
## Add Ollama to Open WebUI

1. Open **Admin Panel**.
2. Go to **Settings → Connections**.
3. Find **Ollama API**.
4. Add your Ollama server URL:
   ```text
   http://IP_address:11434
   ```
5. Click **Save**.
6. now u can use your personal ollama
