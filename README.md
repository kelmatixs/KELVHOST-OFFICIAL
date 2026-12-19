<div align="center">

<img src="banners/banner.png" alt="KELVBOT: the WhatsApp bot that does it all" width="100%">

<br>

[![Version](https://img.shields.io/badge/version-2.6.4-4aa8ff?style=for-the-badge)](CHANGELOG.md)
[![Node](https://img.shields.io/badge/node-%E2%89%A5%2020-3ef0b6?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org)
[![Commands](https://img.shields.io/badge/commands-820%2B-a77bff?style=for-the-badge)](#-commands)
[![Self hosted](https://img.shields.io/badge/self--hosted-yes-0d1534?style=for-the-badge)](#-quick-start)

[**Get your session**](https://kelmatixs.vercel.app) &nbsp;·&nbsp; [**Quick start**](#-quick-start) &nbsp;·&nbsp; [**Configuration**](#-configuration) &nbsp;·&nbsp; [**Troubleshooting**](#-troubleshooting) &nbsp;·&nbsp; [**Change log**](CHANGELOG.md) &nbsp;·&nbsp; [**Join the community**](https://chat.whatsapp.com/D1cxu219TR70FRzITua3Eo?s=cl&p=a&iam=2)

</div>

---

## ✨ What is KELVBOT?

KELVBOT is a self-hosted **WhatsApp bot** that runs on your own number. It plays music, downloads videos, makes stickers, answers questions, runs games and looks after your groups. Everything lives in one menu, and the AI inside it can **run the bot's own commands for you** when you ask in plain words.

- 🎵 **Music and video:** `.play`, `.video`, and downloads from TikTok, Instagram, Facebook, X, Reddit, Vimeo, Twitch and more
- 🤖 **An AI that operates the bot:** "play last last by burna boy", "make this a sticker", "mute the group in 30 minutes"
- 🛡️ **Group shields:** anti-link, anti-view-once, slow mode, member verification, raid shield, panic button
- 🧰 **820+ commands** in **one menu message**: games, tools, info, media, owner controls
- 🔐 **Your bot, your rules:** the linked account is the owner; sudo users and creator-only tools are separate

---

<img src="banners/banner-commands.png" alt="820+ commands in one menu" width="100%">

## 📚 Commands

Send **`.menu`** and every command arrives in **one message** (turn the old several-message menu back on with `.setmenusplit on`).

| Section | Examples |
|---|---|
| 🎵 **Media** | `.play` `.video` `.tiktok` `.reddit` `.vimeo` `.twitch` `.directlink` `.aio` |
| 🖼 **Stickers** | `.sticker` (images, GIFs, videos up to 10 s, with sound) `.tovideo` `.toimg` `.tgget` |
| 🤖 **AI** | `.ai` `.aihelp` `.aimemory` `.findcmd` `.askai` |
| 👥 **Groups** | `.mute 30` `.unmute 2h` `.hidetag` `.all` `.slowmode` `.panic` `.verify` `.announce` `.inactive` |
| 🎮 **Games and fun** | quizzes, ship, truth or dare, team games and more |
| 🧰 **Tools** | translate, weather, converters, QR, calculators |
| 👑 **Owner** | `.settings` `.botstats` `.logs` `.health` `.cmdoff` `.exportsettings` |

Lost? Ask **`.findcmd turn a video into a sticker`** or **`.ai how do I set slow mode?`**

---

<img src="banners/banner-ai.png" alt="AI that operates the bot" width="100%">

## 🤖 The AI

`.ai <anything>` (or the chatbot, when you turn it on) answers questions **and does things**.

| You write | What happens |
|---|---|
| `.ai play last last by burna boy` | runs `.play` |
| `.ai make this a sticker` *(reply to a picture)* | runs `.sticker` |
| `.ai weather in Kumasi then the lyrics of Calm Down` | runs two commands, in order |
| `.ai mute this group in 30 minutes` | asks you to confirm with **yes**, then runs `.mute 30` |
| `.ai what's new?` | answers from the real change log, instantly |
| `.ai how do I set slow mode?` | shows the matching command, instantly |
| `.ai remember that my name is Kojo` | remembers it (`.aimemory` to see, forget or clear) |

**How it works**

1. **Plain requests run at once.** "sticker", "weather accra", "tag everyone", a TikTok link: no model needed.
2. **Other jobs get a small planning question** to the AI that returns exactly which commands to run.
3. **Everything else is answered** with the bot's own knowledge: the live command list, the change log and, for the owner, the current settings. New commands and updates are known the moment they exist.

**Safe by design:** the AI only does what the person could do by typing the command. Commands that remove people or change settings need a **yes** first. `restart`, `update`, `join`, `leave`, `broadcast` and key commands are never run by the AI. Owner switch: `.aiactions on|off`.

**Free AI keys** (the shared free services run out now and then): add any of these and the AI is always available.

```text
.setkey gemini <key>      aistudio.google.com/apikey
.setkey groq <key>        console.groq.com/keys
.setkey cerebras <key>    cloud.cerebras.ai
.setkey aiapi <url>       any OpenAI-compatible service (with aiapikey and aimodel)
```

---

<img src="banners/banner-groups.png" alt="Group shields" width="100%">

## 🛡️ Group shields

Admins turn these on **per group**. The bot must be a group admin to delete, close or remove.

| Command | What it does |
|---|---|
| `.antilink` `.antibot` `.antispam` `.antiflood` `.antitoxic` `.antiscam` … | the classic anti rules (`.anti` lists them all with their state) |
| `.antiviewonce on` | shows view-once photos, videos and voice notes again as normal messages |
| `.antimention on` | stops mass tagging **and** group status mentions |
| `.slowmode 10` | one message per member every 10 seconds |
| `.autoslow on` | slow mode turns itself on when the chat floods |
| `.verify on` | new members must send a 4-digit code or they are removed |
| `.raidshield on 6 2` | closes the group when 6 people join within 2 minutes |
| `.panic` / `.panic off` | close everything now, open it again later |
| `.mute 30` / `.unmute 2h` | close or open the group **after** a time; `.timers` lists plans |
| `.announce add 18:00 text` | a message every day at that time |
| `.repeatmsg add 6 text` | a message every 6 hours |
| `.autodownload on` | links posted in the group are downloaded by themselves |
| `.trigger` `.reactword` | words that make the bot answer or react |
| `.welcomedm on` | a private welcome for new members |
| `.autoadmins on` | writing `@admin` tags all admins |
| `.inactive 14` `.seen @user` | find quiet members |
| `.hidetag text` / `.all text` | tag everyone silently and remove your command message |

---

<img src="banners/banner-downloads.png" alt="Downloads" width="100%">

## 📥 Downloads

Paste a link or use the command. The bot uses several download ways one after another, so one failing does not stop the rest.

`.play` `.video` · `.tiktok` `.instagram` `.facebook` `.twitter` `.pinterest` `.spotify` `.mediafire` · `.reddit` `.vimeo` `.twitch` `.dailymotion` `.streamable` `.imgur` `.rumble` `.bilibili` `.snapchat` `.ninegag` `.bandcamp` · `.directlink` `.dropbox` · `.aio` (any supported link)

- Full-length audio and video: a 30 second preview of a longer song is refused and the next way is tried.
- If YouTube blocks your server, `.play` falls back to SoundCloud.
- Limits you control: `.setmaxdl` `.setmaxdur` `.setdlquality`.

---

<img src="banners/banner-owner.png" alt="Your bot, your rules" width="100%">

## 👑 Owner, sudo and creator

| Role | Who | What they can do |
|---|---|---|
| **Owner** | the WhatsApp account the bot is linked to | everything for their own bot |
| **Sudo** | numbers the owner adds with `.addsudo` | a small, safe set (block, getpp, a few auto switches). They cannot change the prefix, names, menu or settings |
| **Creator** | the creator's own number, on the creator's own bot | creator-only tools (test commands, key management, broadcast) |
| **Everyone else** | anybody | the public commands |

Pairing another number **never** makes it an owner of your bot. Check how the bot sees anybody with **`.whoami`**.

Owner-only and creator-only commands **do not exist** for other people: they are not in the menu, not in `.findcmd`, and the AI does not know about them.

**Automation you can switch on (owner)**

| Command | What it does |
|---|---|
| `.dailyreport 08:00` | a report about the bot in your DM every day |
| `.autobackup 24` | your settings file in your DM every 24 hours |
| `.autodeletebot 10` | the bot removes its own replies after 10 minutes |
| `.autoclean 6` | the bot cleans its temp files by itself |
| `.cmdoff play` / `.cmdon all` | turn single commands off and on |
| `.setcooldown 5` `.setdailylimit 50` | how often people may use commands |
| `.setaitone short and funny` | how the AI talks |
| `.health` | a one-tap health check |

---

## 🚀 Quick start

**1. Get a session.** Open **[kelmatixs.vercel.app](https://kelmatixs.vercel.app)**, enter your WhatsApp number and pair it. You receive a **SESSION_ID** that starts with `KELV~`.

**2. Run the bot.** Pick one:

<details>
<summary><b>🖥️ VPS, PC or Termux</b></summary>

```bash
git clone https://github.com/kelmatixs/KELVHOST-OFFICIAL.git
cd KELVHOST-OFFICIAL
npm install
export SESSION_ID="KELV~your-session"
export OWNER_NUMBER="233XXXXXXXXX"
npm start
```
You need **Node 20+** and **ffmpeg** (`sudo apt install ffmpeg`).
</details>

<details>
<summary><b>🐳 Docker</b></summary>

```bash
docker build -t kelvbot .
docker run -d --name kelvbot --restart unless-stopped \
  -e SESSION_ID="KELV~your-session" -e OWNER_NUMBER="233XXXXXXXXX" kelvbot
```
The image already contains Node 20 and ffmpeg.
</details>

<details>
<summary><b>☁️ Render, Railway, Heroku or a bot panel</b></summary>

Deploy the repository as a **worker** (the bot has no web page): `worker: node index.js` is in the `Procfile`, and `render.yaml` is a ready Render blueprint. Add the variables `SESSION_ID` and `OWNER_NUMBER` in the host's settings.
</details>

**3. Say hello.** Send `.menu` to your bot. Send `.settings` to see and change everything.

---

## ⚙️ Configuration

Everything can be changed inside WhatsApp (`.settings`, `.setkey`, `.setprefix`, …). **Put keys in your host's variables as well**: a reset with a new session id wipes the bot's data folder, but host variables survive.

| Variable | What it is |
|---|---|
| `SESSION_ID` | **required**, starts with `KELV~` |
| `OWNER_NUMBER` | your number, digits only, with country code |
| `GEMINI_API_KEY` `GROQ_API_KEY` `CEREBRAS_API_KEY` `MISTRAL_API_KEY` `OPENROUTER_API_KEY` | AI keys (free ones exist) |
| `AI_API_URL` `AI_API_KEY` `AI_API_MODEL` | any OpenAI-compatible AI service |
| `POLLINATIONS_API_KEY` | optional key for the free Pollinations AI |
| `YT_COOKIES_B64` | your YouTube cookies as one line (get it with `.cookiesenv`); restored at every start |
| `YTDLP_PROXY` | a proxy for downloads, if YouTube blocks your host |
| `COBALT_API_URL` `COBALT_API_KEY` | your own Cobalt download service |
| `SHARED_KEYS_TOKEN` | creator's bot only: restores keys and cookies after a reset |
| `TZ` | time zone, for example `Africa/Accra` |
| `DL_MAX_MB` `DL_MAX_SECONDS` `DL_VIDEO_HEIGHT` | download limits (also `.setmaxdl` `.setmaxdur` `.setdlquality`) |
| `DATA_DIR` | where the bot keeps its data |

---

## 🩺 Troubleshooting

| Problem | What to do |
|---|---|
| **`.play` or `.video` fails** | Owner: run **`.ytcheck`** (creator tool). It tests every download way and says what is wrong. YouTube often blocks hosting providers: add `YTDLP_PROXY` or fresh cookies (`.setytcookies`, then `.cookiesenv`). |
| **"No AI service answered"** | The free services ran out. Add a free key: `.setkey gemini <key>` or `.setkey groq <key>`, and put it in the host variables too. Check with **`.aitest`** (creator tool). |
| **The AI says "I encountered an error"** | Update to the latest version: error texts from models are now treated as failures and the question is retried smaller. |
| **Cookies and keys disappear after a reset** | Put them in host variables: `YT_COOKIES_B64`, `GEMINI_API_KEY`, … |
| **Disk full (`ENOSPC`)** | `.disk` or `.clearcache` (owner). The bot also cleans old temp files by itself. |
| **A command does nothing** | `.cmdlist` shows commands the owner turned off. Sudo users have a limited set. `.whoami` shows your role. |
| **Something broke and you do not know why** | `.logs errors`, `.lasterror` and `.health` (owner). |

---

## 🗂️ Project layout

```text
index.js                 start-up
src/core/                connection, command handler, roles, settings, updater
src/commands/            the commands, grouped in files (cmd-*.js)
src/lib/                 the engines: AI, agent, downloads, shields, autos, menu
scripts/check.js         npm run check: loads every command and checks the code
CHANGELOG.md             everything that changed, version by version
```

`npm run check` loads all commands and reports problems before you deploy.

---

## 🤝 Contributing and security

Ideas and fixes are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Found a security problem? Please read [SECURITY.md](SECURITY.md) first.

<div align="center">

<img src="banners/social-preview.png" alt="KELVBOT" width="70%">

**Built by KELMATIXS** · [kelmatixs.vercel.app](https://kelmatixs.vercel.app) · [Community](https://chat.whatsapp.com/D1cxu219TR70FRzITua3Eo?s=cl&p=a&iam=2)

<sub>The creator credit in the bot is part of its code and is not a setting.</sub>

</div>
