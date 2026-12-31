# AppDeck Official `.adkapp` Catalog (`barrersoftware/appdeck-adk`)

[![Barrer Software](https://img.shields.io/badge/Barrer_Software-Official_Catalog-0A0E27?style=for-the-badge)](https://barrersoftware.com)
[![Schema](https://img.shields.io/badge/Schema-ADK__APP__V1-00E5FF?style=for-the-badge)](schemas/adkapp-v1.schema.json)

Official single-file **`.adkapp` (`ADK_APP_V1`)** application & game server manifest repository for **[AppDeck](https://appdeck.barrersoftware.com)** by **Barrer Software** — 100% clean-room authored by Barrer Software.

> **Minecraft Policy**: All 15 official Minecraft Java, Modded, Hybrid, Proxy & Native Bedrock server editions are built directly into AppDeck's single unified, compiled, tamper-resistant Minecraft Module and are intentionally **not** distributed as editable `.adkapp` files here to protect Mojang EULA / `online-mode` anti-piracy compliance.

## Repository Structure

- `schemas/adkapp-v1.schema.json` — Official JSON Schema (`ADK_APP_V1`) for IDE autocomplete & validation
- `catalog-index.json` — Machine-readable catalog index for every manifest
- `manifests/game-servers/` — **48 Dedicated Game Servers** (Palworld, Valheim, Rust, CS2, Satisfactory, ARK SE & SA, V Rising, Conan Exiles, Abiotic Factor, Core Keeper, Soulmask, DayZ, Enshrouded, Factorio, Project Zomboid, 7DTD, Terraria, tModLoader, Garry's Mod, TF2, L4D2, CS:S, Killing Floor 2, Squad, Insurgency: Sandstorm, Arma 3, Arma Reforger, Unturned, Don't Starve Together, Barotrauma, Necesse, Eco, Space Engineers, Sons of the Forest, SCUM, Astroneer, Stationeers, Avorion, The Forest, Icarus, Assetto Corsa, Assetto Corsa Competizione, BeamMP, FiveM + txAdmin, Vintage Story, OpenTTD, Mindustry)
- `manifests/ai-and-inference/` — Self-hosted AI inference & workspaces (Haven C++, Haven AI Suite, Haven Diffusion, Haven Voice C++20, `llama.cpp`, Ollama, Open WebUI, ComfyUI, `whisper.cpp`, `sd.cpp`, SillyTavern, KoboldCpp, AnythingLLM)
- `manifests/self-hosted/` — Self-hosted web apps & voice servers (Jellyfin, Gitea, Uptime Kuma, n8n, FileBrowser, Nginx, Vaultwarden, Nextcloud, Home Assistant, AdGuard Home, Navidrome, Audiobookshelf, Syncthing, FreshRSS, Stirling-PDF, Mumble)
- `manifests/databases/` — Managed databases & S3 object storage (PostgreSQL, MariaDB, Redis, RustFS S3, MongoDB 8, PocketBase)
- `manifests/applications/` — Custom apps & bots (.NET, Python, Node.js/Discord Bot, Custom Binary)
- `manifests/infrastructure/` — Custom Docker Container & KVM/QEMU Virtual Machine

## Using This Catalog in AppDeck

1. Open **App Store → Official & Community .adkapp Packs** in AppDeck and click **Enable Pack** on **Barrer Software Official `.adkapp` Catalog** (or connect a custom Git / local folder under **Custom `.adkapp` Repos & Import**).
2. Or drop any `.adkapp` file directly into `%ProgramData%\BarrerSoftware\AppDeck\manifests\` on Windows or `/var/lib/appdeck/manifests/` on Linux.
3. Inspect, validate, sign, or export manifests visually in **App Store → `.adkapp` Manifest Studio**.

## Included Manifests (89 Official `.adkapp` Files)

| App | Category | Runtime | Default Ports | Manifest |
|---|---|---|---|---|
| 📚 **AnythingLLM RAG Workspace** | AI & Inference | `DockerContainer` | `3004/tcp` | [`anythingllm.adkapp`](manifests/ai-and-inference/anythingllm.adkapp) |
| 🎨 **ComfyUI Diffusion Studio** | AI & Inference | `Python` | `8188/tcp` | [`comfyui-server.adkapp`](manifests/ai-and-inference/comfyui-server.adkapp) |
| ⬡ **Haven AI Suite Server** | AI & Inference | `DotNet` | `18799/tcp` | [`haven-server-cs.adkapp`](manifests/ai-and-inference/haven-server-cs.adkapp) |
| ⚡ **Haven C++ Engine** | AI & Inference | `NativeProcess` | `11436/tcp` | [`haven-cpp.adkapp`](manifests/ai-and-inference/haven-cpp.adkapp) |
| ✨ **Haven Diffusion Server** | AI & Inference | `NativeProcess` | `1235/tcp` | [`haven-diffusion.adkapp`](manifests/ai-and-inference/haven-diffusion.adkapp) |
| 🗣️ **Haven Voice C++20 Server** | AI & Inference | `NativeProcess` | `11440/tcp` | [`haven-voice-cpp.adkapp`](manifests/ai-and-inference/haven-voice-cpp.adkapp) |
| 🐉 **KoboldCpp Unified Inference** | AI & Inference | `DockerContainer` | `5001/tcp` | [`koboldcpp-server.adkapp`](manifests/ai-and-inference/koboldcpp-server.adkapp) |
| 🧠 **Ollama Inference Server** | AI & Inference | `NativeProcess` | `11434/tcp` | [`ollama-server.adkapp`](manifests/ai-and-inference/ollama-server.adkapp) |
| 💬 **Open WebUI (Local AI Chat)** | AI & Inference | `DockerContainer` | `3000/tcp` | [`open-webui.adkapp`](manifests/ai-and-inference/open-webui.adkapp) |
| 🍻 **SillyTavern LLM Frontend** | AI & Inference | `DockerContainer` | `8000/tcp` | [`sillytavern.adkapp`](manifests/ai-and-inference/sillytavern.adkapp) |
| 🦙 **llama.cpp Inference Server** | AI & Inference | `NativeProcess` | `11436/tcp` | [`llama-cpp-server.adkapp`](manifests/ai-and-inference/llama-cpp-server.adkapp) |
| 🖼️ **stable-diffusion.cpp Server** | AI & Inference | `NativeProcess` | `8095/tcp` | [`sd-cpp-server.adkapp`](manifests/ai-and-inference/sd-cpp-server.adkapp) |
| 🎙️ **whisper.cpp STT Server** | AI & Inference | `NativeProcess` | `8089/tcp` | [`whisper-cpp-server.adkapp`](manifests/ai-and-inference/whisper-cpp-server.adkapp) |
| 🟣 **.NET / ASP.NET Core App** | Application | `DotNet` | `5100/tcp` | [`dotnet-service.adkapp`](manifests/applications/dotnet-service.adkapp) |
| 🛠️ **Custom Binary / Script** | Application | `NativeProcess` | `—` | [`generic-application.adkapp`](manifests/applications/generic-application.adkapp) |
| 🐍 **Python App / FastAPI Worker** | Application | `Python` | `8001/tcp` | [`python-service.adkapp`](manifests/applications/python-service.adkapp) |
| 🤖 **Node.js App / Discord Bot** | Bot & Agent | `NodeJs` | `—` | [`nodejs-bot.adkapp`](manifests/applications/nodejs-bot.adkapp) |
| 🐳 **Custom Docker Container** | Container | `DockerContainer` | `8086/tcp` | [`docker-container.adkapp`](manifests/infrastructure/docker-container.adkapp) |
| 🐬 **MariaDB / MySQL Database** | Database | `DockerContainer` | `3306/tcp` | [`mariadb-container.adkapp`](manifests/databases/mariadb-container.adkapp) |
| 🍃 **MongoDB 8 Document Database** | Database | `DockerContainer` | `27017/tcp` | [`mongodb-container.adkapp`](manifests/databases/mongodb-container.adkapp) |
| 🗄️ **PocketBase Embedded Backend** | Database | `DockerContainer` | `8090/tcp` | [`pocketbase-server.adkapp`](manifests/databases/pocketbase-server.adkapp) |
| 🐘 **PostgreSQL 16 Database** | Database | `DockerContainer` | `5432/tcp` | [`postgres-container.adkapp`](manifests/databases/postgres-container.adkapp) |
| 🟥 **Redis 7 Cache & Broker** | Database | `DockerContainer` | `6379/tcp` | [`redis-container.adkapp`](manifests/databases/redis-container.adkapp) |
| 🪣 **RustFS S3 Object Storage** | Database | `DockerContainer` | `9000/tcp`, `9001/tcp` | [`rustfs-s3.adkapp`](manifests/databases/rustfs-s3.adkapp) |
| 🏚️ **7 Days to Die Dedicated** | Game Server | `NativeProcess` | `26900/udp` | [`seven-days-to-die.adkapp`](manifests/game-servers/seven-days-to-die.adkapp) |
| 🦖 **ARK: Survival Ascended** | Game Server | `NativeProcess` | `7777/udp`, `27020/tcp` | [`ark-sa-dedicated.adkapp`](manifests/game-servers/ark-sa-dedicated.adkapp) |
| 🦕 **ARK: Survival Evolved** | Game Server | `NativeProcess` | `7777/udp`, `27015/udp`, `27020/tcp` | [`ark-se-dedicated.adkapp`](manifests/game-servers/ark-se-dedicated.adkapp) |
| 🧪 **Abiotic Factor Dedicated Server** | Game Server | `NativeProcess` | `7777/udp`, `27015/udp` | [`abiotic-factor-dedicated.adkapp`](manifests/game-servers/abiotic-factor-dedicated.adkapp) |
| 🚁 **Arma 3 Dedicated Server** | Game Server | `NativeProcess` | `2302/udp`, `2303/udp` | [`arma3-dedicated.adkapp`](manifests/game-servers/arma3-dedicated.adkapp) |
| 📡 **Arma Reforger Dedicated** | Game Server | `NativeProcess` | `2001/udp`, `17777/udp` | [`arma-reforger-dedicated.adkapp`](manifests/game-servers/arma-reforger-dedicated.adkapp) |
| 🏁 **Assetto Corsa Competizione** | Game Server | `NativeProcess` | `9231/udp`, `9232/tcp` | [`acc-dedicated.adkapp`](manifests/game-servers/acc-dedicated.adkapp) |
| 🏎️ **Assetto Corsa Dedicated** | Game Server | `NativeProcess` | `9600/both`, `8081/tcp` | [`assetto-corsa-dedicated.adkapp`](manifests/game-servers/assetto-corsa-dedicated.adkapp) |
| 🪐 **Astroneer Dedicated Server** | Game Server | `NativeProcess` | `8777/udp` | [`astroneer-dedicated.adkapp`](manifests/game-servers/astroneer-dedicated.adkapp) |
| 🌌 **Avorion Dedicated Server** | Game Server | `NativeProcess` | `27000/both`, `27020/udp` | [`avorion-dedicated.adkapp`](manifests/game-servers/avorion-dedicated.adkapp) |
| 🌊 **Barotrauma Dedicated Server** | Game Server | `NativeProcess` | `27015/udp`, `27016/udp` | [`barotrauma-dedicated.adkapp`](manifests/game-servers/barotrauma-dedicated.adkapp) |
| 🚗 **BeamMP (BeamNG.drive Multiplayer)** | Game Server | `NativeProcess` | `30814/both` | [`beammp-server.adkapp`](manifests/game-servers/beammp-server.adkapp) |
| 🗡️ **Conan Exiles Dedicated Server** | Game Server | `NativeProcess` | `7777/udp`, `27015/udp`, `25575/tcp` | [`conan-exiles-dedicated.adkapp`](manifests/game-servers/conan-exiles-dedicated.adkapp) |
| 💎 **Core Keeper Dedicated Server** | Game Server | `NativeProcess` | `27015/udp` | [`core-keeper-dedicated.adkapp`](manifests/game-servers/core-keeper-dedicated.adkapp) |
| 🎯 **Counter-Strike 2 (CS2)** | Game Server | `NativeProcess` | `27015/udp` | [`cs2-dedicated.adkapp`](manifests/game-servers/cs2-dedicated.adkapp) |
| 🔫 **Counter-Strike: Source** | Game Server | `NativeProcess` | `27015/both` | [`css-dedicated.adkapp`](manifests/game-servers/css-dedicated.adkapp) |
| 🎒 **DayZ Dedicated Server** | Game Server | `NativeProcess` | `2302/udp`, `27016/udp`, `2306/udp` | [`dayz-dedicated.adkapp`](manifests/game-servers/dayz-dedicated.adkapp) |
| 🕯️ **Don't Starve Together** | Game Server | `NativeProcess` | `10999/udp` | [`dont-starve-together.adkapp`](manifests/game-servers/dont-starve-together.adkapp) |
| 🌍 **Eco Dedicated Server** | Game Server | `NativeProcess` | `3000/udp`, `3001/tcp` | [`eco-dedicated.adkapp`](manifests/game-servers/eco-dedicated.adkapp) |
| 🔥 **Enshrouded Dedicated Server** | Game Server | `NativeProcess` | `15636/udp` | [`enshrouded-dedicated.adkapp`](manifests/game-servers/enshrouded-dedicated.adkapp) |
| ⚙️ **Factorio Headless Server** | Game Server | `DockerContainer` | `34197/udp`, `27015/tcp` | [`factorio-server.adkapp`](manifests/game-servers/factorio-server.adkapp) |
| 🚓 **FiveM (FXServer + txAdmin)** | Game Server | `DockerContainer` | `30120/both`, `40120/tcp` | [`fivem-txadmin.adkapp`](manifests/game-servers/fivem-txadmin.adkapp) |
| 🔧 **Garry's Mod (GMod)** | Game Server | `NativeProcess` | `27015/both` | [`garrys-mod-dedicated.adkapp`](manifests/game-servers/garrys-mod-dedicated.adkapp) |
| ☄️ **Icarus Dedicated Server** | Game Server | `NativeProcess` | `17777/udp`, `27015/udp` | [`icarus-dedicated.adkapp`](manifests/game-servers/icarus-dedicated.adkapp) |
| 🎖️ **Insurgency: Sandstorm** | Game Server | `NativeProcess` | `27102/udp`, `27131/udp`, `27015/tcp` | [`insurgency-sandstorm.adkapp`](manifests/game-servers/insurgency-sandstorm.adkapp) |
| 🩸 **Killing Floor 2 Dedicated** | Game Server | `NativeProcess` | `7777/udp`, `27015/udp`, `8080/tcp` | [`killing-floor-2.adkapp`](manifests/game-servers/killing-floor-2.adkapp) |
| 🧟‍♂️ **Left 4 Dead 2 (L4D2)** | Game Server | `NativeProcess` | `27015/both` | [`l4d2-dedicated.adkapp`](manifests/game-servers/l4d2-dedicated.adkapp) |
| 🏭 **Mindustry Dedicated Server** | Game Server | `NativeProcess` | `6567/both` | [`mindustry-dedicated.adkapp`](manifests/game-servers/mindustry-dedicated.adkapp) |
| 🏝️ **Necesse Dedicated Server** | Game Server | `NativeProcess` | `14159/udp` | [`necesse-dedicated.adkapp`](manifests/game-servers/necesse-dedicated.adkapp) |
| 🚂 **OpenTTD Dedicated Server** | Game Server | `DockerContainer` | `3979/both` | [`openttd-dedicated.adkapp`](manifests/game-servers/openttd-dedicated.adkapp) |
| 🐾 **Palworld Dedicated Server** | Game Server | `NativeProcess` | `8211/udp`, `25575/tcp` | [`palworld-dedicated.adkapp`](manifests/game-servers/palworld-dedicated.adkapp) |
| 🧟 **Project Zomboid Dedicated** | Game Server | `NativeProcess` | `16261/udp`, `16262/udp` | [`project-zomboid.adkapp`](manifests/game-servers/project-zomboid.adkapp) |
| ☢️ **Rust Dedicated Server** | Game Server | `NativeProcess` | `28015/udp`, `28016/tcp` | [`rust-dedicated.adkapp`](manifests/game-servers/rust-dedicated.adkapp) |
| 🏝️ **SCUM Dedicated Server** | Game Server | `NativeProcess` | `7777/udp`, `7779/udp` | [`scum-dedicated.adkapp`](manifests/game-servers/scum-dedicated.adkapp) |
| 🏭 **Satisfactory Dedicated Server** | Game Server | `NativeProcess` | `7777/udp` | [`satisfactory-dedicated.adkapp`](manifests/game-servers/satisfactory-dedicated.adkapp) |
| 🌲 **Sons of the Forest Dedicated** | Game Server | `NativeProcess` | `8766/udp`, `27016/udp`, `9700/udp` | [`sons-of-the-forest.adkapp`](manifests/game-servers/sons-of-the-forest.adkapp) |
| 🎭 **Soulmask Dedicated Server** | Game Server | `NativeProcess` | `8777/udp`, `27015/udp`, `18888/tcp` | [`soulmask-dedicated.adkapp`](manifests/game-servers/soulmask-dedicated.adkapp) |
| 🚀 **Space Engineers Dedicated** | Game Server | `NativeProcess` | `27016/udp` | [`space-engineers-dedicated.adkapp`](manifests/game-servers/space-engineers-dedicated.adkapp) |
| 🪖 **Squad Dedicated Server** | Game Server | `NativeProcess` | `7787/udp`, `27165/udp`, `21114/tcp` | [`squad-dedicated.adkapp`](manifests/game-servers/squad-dedicated.adkapp) |
| 🛰️ **Stationeers Dedicated Server** | Game Server | `NativeProcess` | `27016/udp`, `27015/udp` | [`stationeers-dedicated.adkapp`](manifests/game-servers/stationeers-dedicated.adkapp) |
| 🎩 **Team Fortress 2 (TF2)** | Game Server | `NativeProcess` | `27015/both` | [`tf2-dedicated.adkapp`](manifests/game-servers/tf2-dedicated.adkapp) |
| 🌳 **Terraria (TShock)** | Game Server | `DockerContainer` | `7777/tcp` | [`terraria-server.adkapp`](manifests/game-servers/terraria-server.adkapp) |
| 🪓 **The Forest Dedicated Server** | Game Server | `NativeProcess` | `27015/udp`, `27016/udp`, `8766/udp` | [`the-forest-dedicated.adkapp`](manifests/game-servers/the-forest-dedicated.adkapp) |
| 🟩 **Unturned Dedicated Server** | Game Server | `NativeProcess` | `27015/udp`, `27016/udp` | [`unturned-dedicated.adkapp`](manifests/game-servers/unturned-dedicated.adkapp) |
| 🧛 **V Rising Dedicated Server** | Game Server | `NativeProcess` | `9876/udp`, `9877/udp` | [`v-rising-dedicated.adkapp`](manifests/game-servers/v-rising-dedicated.adkapp) |
| ⚔️ **Valheim Dedicated Server** | Game Server | `NativeProcess` | `2456/udp` | [`valheim-dedicated.adkapp`](manifests/game-servers/valheim-dedicated.adkapp) |
| 🏺 **Vintage Story Dedicated** | Game Server | `DockerContainer` | `42420/both` | [`vintage-story-server.adkapp`](manifests/game-servers/vintage-story-server.adkapp) |
| 🧪 **tModLoader Dedicated (Terraria)** | Game Server | `NativeProcess` | `7778/tcp` | [`tmodloader-dedicated.adkapp`](manifests/game-servers/tmodloader-dedicated.adkapp) |
| 🛡️ **AdGuard Home DNS Filter** | Self-Hosted | `DockerContainer` | `3080/tcp`, `3003/tcp`, `53/both` | [`adguard-home.adkapp`](manifests/self-hosted/adguard-home.adkapp) |
| 🎧 **Audiobookshelf Media Server** | Self-Hosted | `DockerContainer` | `13378/tcp` | [`audiobookshelf.adkapp`](manifests/self-hosted/audiobookshelf.adkapp) |
| 📁 **FileBrowser Cloud Drive** | Self-Hosted | `DockerContainer` | `8082/tcp` | [`filebrowser-web.adkapp`](manifests/self-hosted/filebrowser-web.adkapp) |
| 📰 **FreshRSS Feed Reader** | Self-Hosted | `DockerContainer` | `8091/tcp` | [`freshrss.adkapp`](manifests/self-hosted/freshrss.adkapp) |
| 🍵 **Gitea Private Git Server** | Self-Hosted | `DockerContainer` | `3002/tcp`, `2222/tcp` | [`gitea-server.adkapp`](manifests/self-hosted/gitea-server.adkapp) |
| 🏠 **Home Assistant Smart Home** | Self-Hosted | `DockerContainer` | `8123/tcp` | [`home-assistant.adkapp`](manifests/self-hosted/home-assistant.adkapp) |
| 🎬 **Jellyfin Media Server** | Self-Hosted | `DockerContainer` | `8096/tcp` | [`jellyfin-media.adkapp`](manifests/self-hosted/jellyfin-media.adkapp) |
| 🎙️ **Mumble Voice Server (Murmur)** | Self-Hosted | `DockerContainer` | `64738/both` | [`mumble-server.adkapp`](manifests/self-hosted/mumble-server.adkapp) |
| 🎵 **Navidrome Music Server** | Self-Hosted | `DockerContainer` | `4533/tcp` | [`navidrome-music.adkapp`](manifests/self-hosted/navidrome-music.adkapp) |
| ☁️ **Nextcloud Private Cloud** | Self-Hosted | `DockerContainer` | `8087/tcp` | [`nextcloud-server.adkapp`](manifests/self-hosted/nextcloud-server.adkapp) |
| 🌐 **Nginx Static Website** | Self-Hosted | `DockerContainer` | `8085/tcp` | [`nginx-static-site.adkapp`](manifests/self-hosted/nginx-static-site.adkapp) |
| 📄 **Stirling-PDF Toolkit** | Self-Hosted | `DockerContainer` | `8092/tcp` | [`stirling-pdf.adkapp`](manifests/self-hosted/stirling-pdf.adkapp) |
| 🔄 **Syncthing P2P File Sync** | Self-Hosted | `DockerContainer` | `8384/tcp`, `22000/both`, `21027/udp` | [`syncthing.adkapp`](manifests/self-hosted/syncthing.adkapp) |
| 📈 **Uptime Kuma Monitor** | Self-Hosted | `DockerContainer` | `3001/tcp` | [`uptime-kuma.adkapp`](manifests/self-hosted/uptime-kuma.adkapp) |
| 🔐 **Vaultwarden Password Vault** | Self-Hosted | `DockerContainer` | `8088/tcp` | [`vaultwarden-server.adkapp`](manifests/self-hosted/vaultwarden-server.adkapp) |
| 🔗 **n8n Workflow Automation** | Self-Hosted | `DockerContainer` | `5678/tcp` | [`n8n-automation.adkapp`](manifests/self-hosted/n8n-automation.adkapp) |
| 🖥️ **KVM / QEMU Virtual Machine** | Virtual Machine | `NativeProcess` | `5901/tcp` | [`kvm-qemu-vm.adkapp`](manifests/infrastructure/kvm-qemu-vm.adkapp) |

## License

Proprietary Official Catalog — All Rights Reserved by **Barrer Software**. See [LICENSE](LICENSE).
