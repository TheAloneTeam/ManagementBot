<div align="center">

# TheAloneTeam Management Bot

**Fast, modular Telegram Group Management Bot written in Go (`gogram` + MongoDB) with a built-in Web Dashboard & Health API.**

[![Go Version](https://img.shields.io/badge/Go-1.24.2+-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://go.dev/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](#docker-deployment)
[![CI](https://img.shields.io/github/actions/workflow/status/TheAloneTeam/ManagementBot/ci.yml?branch=main&style=for-the-badge&label=CI)](.github/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

[Support Group](https://t.me/teamaashik) • [Updates Channel](https://t.me/aashikteam) • [Report Bug](.github/ISSUE_TEMPLATE/bug_report.yml)

</div>

---

## Table of Contents

1. [Hosting & One-Click Deploy](#hosting--one-click-deploy)
2. [Features & Tech Stack](#features--tech-stack)
3. [Requirements & Credentials](#requirements--credentials)
4. [Environment Variables](#environment-variables)
5. [VPS Hosting Guide (Ubuntu / Debian)](#vps-hosting-guide-ubuntu--debian)
6. [Cloud Hosting Deployment](#cloud-hosting-deployment)
7. [Docker Deployment](#docker-deployment)
8. [Local Development & Testing](#local-development--testing)
9. [Logging, Monitoring & Troubleshooting](#logging-monitoring--troubleshooting)
10. [Security & Maintenance](#security--maintenance)
11. [License & Support](#license--support)

---

## Hosting & One-Click Deploy

### VPS Hosting (Recommended)

[![Ubuntu VPS](https://img.shields.io/badge/Ubuntu_VPS-22.04%2F24.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](#vps-hosting-guide-ubuntu--debian)
[![Debian VPS](https://img.shields.io/badge/Debian_VPS-11%2F12-A81D33?style=for-the-badge&logo=debian&logoColor=white)](#vps-hosting-guide-ubuntu--debian)
[![systemd Service](https://img.shields.io/badge/Linux_systemd-Auto_Restart-FCC624?style=for-the-badge&logo=linux&logoColor=black)](#4-run-247-with-systemd)

### Cloud Platforms

[![Deploy on Railway](https://img.shields.io/badge/Railway-Deploy-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)](https://railway.app/new/template?template=https://github.com/TheAloneTeam/ManagementBot)
[![Deploy to Render](https://img.shields.io/badge/Render-Deploy-46E3B7?style=for-the-badge&logo=render&logoColor=black)](https://render.com/deploy?repo=https://github.com/TheAloneTeam/ManagementBot)
[![Deploy to Heroku](https://img.shields.io/badge/Heroku-Deploy-430098?style=for-the-badge&logo=heroku&logoColor=white)](https://dashboard.heroku.com/new?template=https://github.com/TheAloneTeam/ManagementBot)
[![Deploy to Koyeb](https://img.shields.io/badge/Koyeb-Deploy-121212?style=for-the-badge&logo=koyeb&logoColor=white)](https://app.koyeb.com/deploy?type=git&repository=github.com/TheAloneTeam/ManagementBot&branch=main&builder=dockerfile)
[![Fly.io](https://img.shields.io/badge/Fly.io-CLI_Ready-24175B?style=for-the-badge&logo=flydotio&logoColor=white)](#flyio)

### Containers & Developer Environments

[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](#docker-deployment)
[![GitHub Codespaces](https://img.shields.io/badge/GitHub-Codespaces-181717?style=for-the-badge&logo=github&logoColor=white)](https://codespaces.new/TheAloneTeam/ManagementBot)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](.github/workflows/ci.yml)

---

## Features & Tech Stack

- **Group Moderation**: Bans, mutes, warns, purges, user approvals, admin tools, night mode, and lockdowns.
- **Anti-Spam & Content Guards**: Anti-flood, NSFW media detection, link & domain allowlist (`/nolinks`, `/allowlink`, `/allowhost`, `/removelink`, `/listlinks`), bio-link guard (`/biolink`), anti-abuse (`/noabuse`), anti-promo (`/nopromo`), no-forward (`/noforward`), no-hashtags (`/nohashtags`), no-phone (`/nophone`), auto-delete (`/mediadelete`, `/filedelete`, `/msgdelete`), long-message limits, and blacklists.
- **Engagement & Owner Tools**: Welcome messages, filters, notes, rules, AFK, reports, federations, global bans, `/gcast`, `/stats`, and `/reload`.
- **Built-in Web Dashboard**: HTTP server on `PORT` (`8080`) serving [`static/`](static/), `/api/info`, and `/ping` health checks.
- **Tech Stack**: Go `1.24.2`, [`gogram v1.6.2`](https://github.com/amarnathcjd/gogram), MongoDB (`mongo-driver/v2`), `gopsutil/v4`, `godotenv`.

---

## Requirements & Credentials

1. **Telegram `API_ID` & `API_HASH`**: Get from [my.telegram.org](https://my.telegram.org) -> API development tools.
2. **Telegram `TOKEN`**: Create a bot via [@BotFather](https://t.me/BotFather) -> `/newbot`.
3. **`OWNER_ID` & `LOGGER_ID`**: Your numeric Telegram user ID (space-separated for multiple owners) and a private log group/channel ID (`-100...`) where the bot is admin.
4. **MongoDB (`MONGO_DB_URI`)**: Free M0 cluster on [MongoDB Atlas](https://www.mongodb.com/atlas) or local MongoDB.

---

## Environment Variables

Copy [`.env.example`](.env.example) to `.env`. Required variables are validated on startup in [`config/config.go`](config/config.go):

| Variable | Required | Default | Description |
| --- | :---: | --- | --- |
| `API_ID` | Yes | — | Telegram API ID from `my.telegram.org` |
| `API_HASH` | Yes | — | Telegram API Hash from `my.telegram.org` |
| `TOKEN` | Yes | — | Bot token from `@BotFather` |
| `MONGO_DB_URI` | Yes | — | MongoDB connection string |
| `OWNER_ID` | Yes | — | Space-separated Telegram User IDs of owners |
| `LOGGER_ID` | Yes | — | Telegram log chat/channel ID (`-100...`) |
| `START_IMG_GIF` | No | `https://files.catbox.moe/w7qaj7.jpg` | Start message image or GIF URL |
| `SUPPORT_CHANNEL` | No | `https://t.me/aashikteam` | Support/updates channel URL |
| `SUPPORT_CHAT` | No | `https://t.me/teamaashik` | Support group URL |
| `WEB_APP_URL` | No | `""` | Telegram Mini App URL |
| `PORT` | No | `8080` | Web Dashboard & `/ping` HTTP port |

---

## VPS Hosting Guide (Ubuntu / Debian)

- **Supported OS**: Ubuntu 22.04 / 24.04 LTS, Debian 11 / 12 (`x86_64` or `arm64`)
- **Minimum Specs**: 1 vCPU, 512 MB RAM, 10 GB SSD (1–2 GB RAM recommended)

### 1. Connect via SSH & Install Dependencies

```bash
ssh root@YOUR_SERVER_IP
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install -y git curl ca-certificates
```

### 2. Install Go 1.24.2+

```bash
curl -fsSL https://go.dev/dl/go1.24.2.linux-amd64.tar.gz -o /tmp/go.tar.gz
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf /tmp/go.tar.gz
rm /tmp/go.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc && source ~/.bashrc
go version
```

*(On ARM64 servers, replace `linux-amd64` with `linux-arm64`.)*

### 3. Clone, Configure & Build

```bash
sudo mkdir -p /opt/MeowGuardians && sudo chown "$USER":"$USER" /opt/MeowGuardians
git clone https://github.com/TheAloneTeam/ManagementBot.git /opt/MeowGuardians
cd /opt/MeowGuardians

cp .env.example .env
nano .env   # Fill in API_ID, API_HASH, TOKEN, MONGO_DB_URI, OWNER_ID, LOGGER_ID
chmod 600 .env

go mod download
CGO_ENABLED=0 go build -ldflags="-s -w" -o meowguardians .
```

### 4. Run 24/7 with `systemd`

Because this is a compiled Go binary, `systemd` is the cleanest process manager (keeps running after SSH disconnect and auto-restarts on crash or reboot):

```bash
sudo cp /opt/MeowGuardians/deploy/meowguardians.service /etc/systemd/system/meowguardians.service
sudo sed -i "s/^User=.*/User=$USER/" /etc/systemd/system/meowguardians.service
sudo systemctl daemon-reload
sudo systemctl enable --now meowguardians
sudo systemctl status meowguardians
```

### 5. Firewall, Updates & Backup

```bash
# Firewall (keep port 8080 private unless behind Nginx/Caddy TLS)
sudo ufw default deny incoming && sudo ufw default allow outgoing
sudo ufw allow OpenSSH && sudo ufw enable

# Safe Update
cd /opt/MeowGuardians && cp meowguardians meowguardians.bak
git pull origin main && CGO_ENABLED=0 go build -ldflags="-s -w" -o meowguardians .
sudo systemctl restart meowguardians

# Rollback if needed
mv meowguardians.bak meowguardians && sudo systemctl restart meowguardians
```

*(A full standalone copy with MongoDB backup commands is also available at [`docs/deployment/vps.md`](docs/deployment/vps.md).)*

---

## Cloud Hosting Deployment

- **Railway**: Click **Deploy on Railway** above (`railway.toml` + `Dockerfile`) and set required env vars.
- **Render**: Click **Deploy to Render** above (`render.yaml` Blueprint with `/ping` health check).
- **Heroku**: Click **Deploy to Heroku** above, or via CLI:
  ```bash
  heroku create your-app-name && heroku stack:set container
  heroku config:set API_ID=... API_HASH=... TOKEN=... MONGO_DB_URI=... OWNER_ID=... LOGGER_ID=...
  git push heroku main
  ```
- **Koyeb**: Click **Deploy to Koyeb** above (`koyeb.yaml`).
- <a id="flyio"></a>**Fly.io**:
  ```bash
  fly launch --no-deploy
  fly secrets set API_ID=... API_HASH=... TOKEN=... MONGO_DB_URI=... OWNER_ID=... LOGGER_ID=...
  fly deploy
  ```

---

## Docker Deployment

```bash
cp .env.example .env
# Edit .env with your credentials
docker compose up -d --build
docker compose logs -f bot
```

---

## Local Development & Testing

```bash
git clone https://github.com/TheAloneTeam/ManagementBot.git
cd ManagementBot
cp .env.example .env
make vet
make test
make run
```

---

## Logging, Monitoring & Troubleshooting

- **Systemd logs**: `sudo journalctl -u meowguardians -f`
- **Health endpoint**: `curl -fsS http://127.0.0.1:8080/ping`
- **Graceful shutdown**: [`main.go`](main.go) catches `SIGINT` / `SIGTERM` and disconnects MongoDB cleanly.
- **`ACCESS_TOKEN_EXPIRED`**: Regenerate `TOKEN` in `@BotFather`, update `.env` / cloud secrets, and restart.
- **MongoDB timeout**: Whitelist your server IP (or `0.0.0.0/0` for cloud hosts) in MongoDB Atlas Network Access.

---

## Security & Maintenance

- Never commit `.env`, `*.db`, or `*.dat` files (blocked by [`.gitignore`](.gitignore)).
- Restrict `.env` permissions (`chmod 600 .env`) and rotate `TOKEN` via `@BotFather` (`/revoke`) if exposed.
- See [SECURITY.md](.github/SECURITY.md), [CONTRIBUTING.md](.github/CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [CHANGELOG.md](CHANGELOG.md).

---

## License & Support

- **License**: [MIT License](LICENSE) — Copyright (c) 2025 Vivek Kumar
- **Support Group**: [@teamaashik](https://t.me/teamaashik)
- **Updates Channel**: [@aashikteam](https://t.me/aashikteam)
