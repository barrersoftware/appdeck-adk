# AppDeck Official `.adkapp` Catalog (`barrersoftware/appdeck-adk`)

[![Barrer Software](https://img.shields.io/badge/Barrer_Software-Official_Catalog-0A0E27?style=for-the-badge)](https://barrersoftware.com)
[![Schema](https://img.shields.io/badge/Schema-ADK__APP__V1-00E5FF?style=for-the-badge)](schemas/adkapp-v1.schema.json)

Official single-file **`.adkapp` (`ADK_APP_V1`)** application & game server manifest repository for **[AppDeck](https://barrersoftware.com)** by **Barrer Software**.

> **Minecraft Policy**: All 14 official Minecraft Java & Bedrock server flavors are built directly into AppDeck's compiled, tamper-resistant Minecraft Module and are intentionally **not** distributed as editable `.adkapp` files here to protect Mojang EULA / `online-mode` anti-piracy compliance.

## Repository Structure

- `schemas/adkapp-v1.schema.json` — Official JSON Schema (`ADK_APP_V1`) for IDE autocomplete & validation
- `catalog-index.json` — Machine-readable catalog index with SHA-256 checksums for every manifest
- `manifests/game-servers/` — Dedicated game servers (Palworld, Valheim, Rust, CS2, Satisfactory, ARK SA, Factorio, Enshrouded, 7DTD, Project Zomboid, Terraria)
- `manifests/ai-and-inference/` — Self-hosted AI inference runtimes (`llama.cpp`, Ollama, Open WebUI, ComfyUI, `whisper.cpp`, `sd.cpp`)
- `manifests/self-hosted/` — Self-hosted web apps (Jellyfin, Gitea, Uptime Kuma, n8n, FileBrowser, Nginx)
- `manifests/databases/` — Managed databases & brokers (PostgreSQL, MariaDB, Redis)
- `manifests/applications/` — Custom apps & bots (.NET, Python, Node.js/Discord Bot, Custom Binary)
- `manifests/infrastructure/` — Custom Docker Container & KVM/QEMU Virtual Machine

## Using This Catalog in AppDeck

1. Open **App Store → Advanced Import & Custom Repos → Connect Custom Git / Local Folder** in AppDeck.
2. Point AppDeck at this repository (or drop any `.adkapp` file directly into `%ProgramData%\BarrerSoftware\AppDeck\manifests\` on Windows or `/var/lib/appdeck/manifests/` on Linux).
3. Or inspect, validate, convert, and sign manifests visually in **App Store → .adkapp Manifest Studio**.

## Included Manifests (32 Official `.adkapp` Files)

| App | Category | Runtime | Default Ports | Manifest |
|---|---|---|---|---|
| 🎨 **ComfyUI Diffusion Studio** | AI & Inference | `Python` | `8188/tcp` | [`comfyui-server.adkapp`](manifests/ai-and-inference/comfyui-server.adkapp) |
| 🔗 **n8n Workflow Automation** | Self-Hosted | `DockerContainer` | `5678/tcp` | [`n8n-automation.adkapp`](manifests/self-hosted/n8n-automation.adkapp) |
| 🎬 **Jellyfin Media Server** | Self-Hosted | `DockerContainer` | `8096/tcp` | [`jellyfin-media.adkapp`](manifests/self-hosted/jellyfin-media.adkapp) |
| 🍵 **Gitea Private Git Server** | Self-Hosted | `DockerContainer` | `3002/tcp, 2222/tcp` | [`gitea-server.adkapp`](manifests/self-hosted/gitea-server.adkapp) |
| 📁 **FileBrowser Cloud Drive** | Self-Hosted | `DockerContainer` | `8082/tcp` | [`filebrowser-web.adkapp`](manifests/self-hosted/filebrowser-web.adkapp) |
| 🖥️ **KVM / QEMU Virtual Machine** | Virtual Machine | `NativeProcess` | `5901/tcp` | [`kvm-qemu-vm.adkapp`](manifests/infrastructure/kvm-qemu-vm.adkapp) |
| 🐳 **Custom Docker Container** | Container | `DockerContainer` | `8086/tcp` | [`docker-container.adkapp`](manifests/infrastructure/docker-container.adkapp) |
| ⚔️ **Valheim Dedicated Server** | Game Server | `NativeProcess` | `2456/udp` | [`valheim-dedicated.adkapp`](manifests/game-servers/valheim-dedicated.adkapp) |
| 🌳 **Terraria (TShock)** | Game Server | `DockerContainer` | `7777/tcp` | [`terraria-server.adkapp`](manifests/game-servers/terraria-server.adkapp) |
| 🏚️ **7 Days to Die Dedicated** | Game Server | `NativeProcess` | `26900/udp` | [`seven-days-to-die.adkapp`](manifests/game-servers/seven-days-to-die.adkapp) |
| 🏭 **Satisfactory Dedicated Server** | Game Server | `NativeProcess` | `7777/udp` | [`satisfactory-dedicated.adkapp`](manifests/game-servers/satisfactory-dedicated.adkapp) |
| ☢️ **Rust Dedicated Server** | Game Server | `NativeProcess` | `28015/udp, 28016/tcp` | [`rust-dedicated.adkapp`](manifests/game-servers/rust-dedicated.adkapp) |
| 🧟 **Project Zomboid Dedicated** | Game Server | `NativeProcess` | `16261/udp, 16262/udp` | [`project-zomboid.adkapp`](manifests/game-servers/project-zomboid.adkapp) |
| 🐾 **Palworld Dedicated Server** | Game Server | `NativeProcess` | `8211/udp, 25575/tcp` | [`palworld-dedicated.adkapp`](manifests/game-servers/palworld-dedicated.adkapp) |
| ⚙️ **Factorio Headless Server** | Game Server | `DockerContainer` | `34197/udp, 27015/tcp` | [`factorio-server.adkapp`](manifests/game-servers/factorio-server.adkapp) |
| 🔥 **Enshrouded Dedicated Server** | Game Server | `NativeProcess` | `15636/udp` | [`enshrouded-dedicated.adkapp`](manifests/game-servers/enshrouded-dedicated.adkapp) |
| 🎯 **Counter-Strike 2 (CS2)** | Game Server | `NativeProcess` | `27015/udp` | [`cs2-dedicated.adkapp`](manifests/game-servers/cs2-dedicated.adkapp) |
| 🦖 **ARK: Survival Ascended** | Game Server | `NativeProcess` | `7777/udp, 27020/tcp` | [`ark-sa-dedicated.adkapp`](manifests/game-servers/ark-sa-dedicated.adkapp) |
| 🟥 **Redis 7 Cache & Broker** | Database | `DockerContainer` | `6379/tcp` | [`redis-container.adkapp`](manifests/databases/redis-container.adkapp) |
| 🐘 **PostgreSQL 16 Database** | Database | `DockerContainer` | `5432/tcp` | [`postgres-container.adkapp`](manifests/databases/postgres-container.adkapp) |
| 🐬 **MariaDB / MySQL Database** | Database | `DockerContainer` | `3306/tcp` | [`mariadb-container.adkapp`](manifests/databases/mariadb-container.adkapp) |
| 🐍 **Python App / FastAPI Worker** | Application | `Python` | `8001/tcp` | [`python-service.adkapp`](manifests/applications/python-service.adkapp) |
| 🤖 **Node.js App / Discord Bot** | Bot & Agent | `NodeJs` | `—` | [`nodejs-bot.adkapp`](manifests/applications/nodejs-bot.adkapp) |
| 🛠️ **Custom Binary / Script** | Application | `NativeProcess` | `—` | [`generic-application.adkapp`](manifests/applications/generic-application.adkapp) |
| 🟣 **.NET / ASP.NET Core App** | Application | `DotNet` | `5100/tcp` | [`dotnet-service.adkapp`](manifests/applications/dotnet-service.adkapp) |
| 🎙️ **whisper.cpp STT Server** | AI & Inference | `NativeProcess` | `8089/tcp` | [`whisper-cpp-server.adkapp`](manifests/ai-and-inference/whisper-cpp-server.adkapp) |
| 🖼️ **stable-diffusion.cpp Server** | AI & Inference | `NativeProcess` | `8095/tcp` | [`sd-cpp-server.adkapp`](manifests/ai-and-inference/sd-cpp-server.adkapp) |
| 💬 **Open WebUI (Local AI Chat)** | AI & Inference | `DockerContainer` | `3000/tcp` | [`open-webui.adkapp`](manifests/ai-and-inference/open-webui.adkapp) |
| 🧠 **Ollama Inference Server** | AI & Inference | `NativeProcess` | `11434/tcp` | [`ollama-server.adkapp`](manifests/ai-and-inference/ollama-server.adkapp) |
| 🦙 **llama.cpp Inference Server** | AI & Inference | `NativeProcess` | `11436/tcp` | [`llama-cpp-server.adkapp`](manifests/ai-and-inference/llama-cpp-server.adkapp) |
| 🌐 **Nginx Static Website** | Self-Hosted | `DockerContainer` | `8085/tcp` | [`nginx-static-site.adkapp`](manifests/self-hosted/nginx-static-site.adkapp) |
| 📈 **Uptime Kuma Monitor** | Self-Hosted | `DockerContainer` | `3001/tcp` | [`uptime-kuma.adkapp`](manifests/self-hosted/uptime-kuma.adkapp) |

## License

Proprietary Official Catalog — All Rights Reserved by **Barrer Software**. See [LICENSE](LICENSE).
