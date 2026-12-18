<div align="center">

<img src="docs/banner.svg" alt="KELVBOT, a self-hosted WhatsApp bot" width="100%">

### Run your own WhatsApp bot: music and video, AI chat, stickers, games, group tools and more.

[![Get session](https://img.shields.io/badge/Get%20Session-Pair%20Now-2be37f?style=for-the-badge&labelColor=07111d)](https://kelmatixs.vercel.app)
[![Community](https://img.shields.io/badge/WhatsApp-Community-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://chat.whatsapp.com/D1cxu219TR70FRzITua3Eo?s=cl&p=a&iam=2)
[![Node](https://img.shields.io/badge/Node.js-%E2%89%A5%2020-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org)
[![Version](https://img.shields.io/badge/version-2.6.4-5bb5ff?style=for-the-badge&labelColor=07111d)](CHANGELOG.md)

[![Stars](https://img.shields.io/github/stars/KELMATIXS/KELVHOST-OFFICIAL?style=social)](https://github.com/KELMATIXS/KELVHOST-OFFICIAL/stargazers)
[![Forks](https://img.shields.io/github/forks/KELMATIXS/KELVHOST-OFFICIAL?style=social)](https://github.com/KELMATIXS/KELVHOST-OFFICIAL/forks)

[**Get your session**](https://kelmatixs.vercel.app) · [**Quick start**](#-quick-start) · [**Settings**](#%EF%B8%8F-settings) · [**Changelog**](CHANGELOG.md) · [**Contributing**](CONTRIBUTING.md)

</div>

<img src="docs/divider.svg" alt="" width="100%">

## What is KELVBOT?

KELVBOT runs on **your own WhatsApp number**. You pair it once, deploy it on a host, and it answers commands in your chats and groups. There is nothing to code: pick a menu style, set a prefix and go.

<img src="docs/features.svg" alt="What KELVBOT does: music and video, AI, stickers, games, group tools, tools and info" width="100%">

Over **700 public commands**, plus owner tools. Send `.menu` once the bot is connected, or `.findcmd <what you want>` to find the right command.

<img src="docs/divider.svg" alt="" width="100%">

## 🚀 Quick start

### 1. Get your session ID

1. Open the pairing site: **https://kelmatixs.vercel.app**
2. Sign in, enter your WhatsApp number, then type the pairing code in WhatsApp (*Linked devices → Link with phone number*).
3. Your **session ID** (starts with `KELV~`) is sent to your WhatsApp chat.

> ⚠️ **Your session ID is a password.** Anyone who has it can use your WhatsApp account. Never post it in an issue, a group or a screenshot.

### 2. Deploy

<div align="center">

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/KELMATIXS/KELVHOST)
&nbsp;
[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/KELMATIXS/KELVHOST)

</div>

Paste your session ID into the **`SESSION_ID`** setting when the host asks. The bot has no web page, so it must run as a **worker / background service**, not a web service.

| Where | How |
|---|---|
| **KELVHOST panel** | Create a panel on https://kelmatixs.vercel.app, upload the bot, press Start |
| **Heroku** | Button above (uses `app.json`, `heroku.yml` and the `Dockerfile`) |
| **Render** | Button above (uses `render.yaml`, a Background Worker) |
| **Railway, Koyeb and similar** | New service from this repo. It detects the `Dockerfile`. Add `SESSION_ID`. |
| **Docker** | See below |
| **VPS or your computer** | See below |

**Docker**

```bash
docker build -t kelvbot .
docker run -d --name kelvbot --env-file .env -v kelvbot-data:/app/data kelvbot
```

The `/app/data` volume keeps your session and settings across restarts.

**VPS or your own computer** (Node.js 20 or newer)

```bash
git clone https://github.com/KELMATIXS/KELVHOST-OFFICIAL.git
cd KELVHOST-OFFICIAL
npm install
SESSION_ID="KELV~XXXX-XXXX-XXXX-XXXX" npm start
```

Without `SESSION_ID`, the console asks whether to paste a session ID or request a pairing code for your number. After the first start the session is saved in `data/` and the bot reconnects by itself. To keep it running in the background: `npm install -g pm2 && pm2 start index.js --name kelvbot`.

`ffmpeg` comes through `ffmpeg-static` when possible. It is needed for stickers, voice notes and video.

### 3. Use it

Send **`.menu`** to the bot. On the first connection it also sends a welcome message to your own chat.

<img src="docs/divider.svg" alt="" width="100%">

## ⚙️ Settings

Day-to-day settings are changed **from WhatsApp** by the owner. Send **`.settings`** to see everything.

<img src="docs/settings.svg" alt="Example owner settings commands" width="100%">

The only thing you must set before deploying is `SESSION_ID`. These optional environment variables are also read by the bot:

| Variable | What it does |
|---|---|
| `OWNER_NUMBER` | Extra owner number, country code and no plus (`233201234567`). The paired account is always the owner. |
| `GROQ_API_KEY` | Free key for fast AI answers ([console.groq.com/keys](https://console.groq.com/keys)). Other providers can be added with `.setkey`. |
| `TZ` | Timezone, e.g. `Africa/Accra` |
| `DATA_DIR` | Where the session and settings are stored (default `data/`) |
| `AUTO_JOIN` | Set to `false` to stop the bot joining the project's community groups on first connect |
| `YT_COOKIES_B64` | YouTube cookies, if your host is blocked by YouTube |
| `YTDLP_PROXY` | Proxy for downloads |
| `DL_MAX_MB`, `DL_MAX_SECONDS` | Limits for downloads |

See `.env.example` for a template.

<img src="docs/divider.svg" alt="" width="100%">

## 🔒 Who can do what

<img src="docs/roles.svg" alt="Roles: everyone, the owner, the creator" width="100%">

- **You are the owner.** Ownership follows the WhatsApp account you paired, decided from the sender WhatsApp reports for each message, not from anything typed in a chat.
- **Owner-only commands stay hidden from everyone else.** They are left out of menus and help, and are skipped silently if someone else tries them.
- **The project creator has a separate role on every copy.** It covers a small set of maintenance tools (API keys and cookies, diagnostics, broadcast, required groups). The list of creator numbers is fixed in `src/core/roles.js` and cannot be changed from an environment variable.
- **Sudo users are limited.** People you add with `.addsudo` can block users and use chat helpers, but cannot change the prefix, names, language or mode, or restart and update the bot.
- **Your session and settings stay on your host** in `data/`, and updates do not touch them.

Found a security issue? Read [SECURITY.md](SECURITY.md) and report it privately.

<img src="docs/divider.svg" alt="" width="100%">

## ✨ What's new

<img src="docs/whatsnew.svg" alt="What is new in version 2.6" width="100%">

Full history in [CHANGELOG.md](CHANGELOG.md), or send `.changelog` to the bot.

## 🔄 Updating

The owner sends **`.update`**. The bot checks the latest GitHub release, installs it and restarts (press Restart on your host if it does not come back). Your `data/` folder is kept. If you fork the project, publish a release in your fork and change `REPO` and `REPOS` in `src/core/meta.js`.

## 🛠 Contributing

Ideas, bug reports and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) explains how a command is written and which checks to run (`npm run check`).

## 🙌 Credits

Built and maintained by **KELMATIXS**. Thanks to the open-source projects this bot stands on, notably [Baileys](https://github.com/WhiskeySockets/Baileys) and [yt-dlp](https://github.com/yt-dlp/yt-dlp).

## 📄 License

Shared for personal and educational use. You may fork and modify it for your own bot, but:

- The "Built by KELMATIXS" credit must stay visible in the bot's menu and startup message.
- Reselling or rebranding this project as your own original work, without credit, is not permitted.

<div align="center">

**Powered by KELMATIXS**

</div>
