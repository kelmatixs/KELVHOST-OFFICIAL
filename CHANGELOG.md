# Changelog

## 3.4.8

- Calls ring for 15 seconds before the bot answers, so you can take them yourself. Change it with `.setring`.

## 3.4.7

- Calls: upgraded to Baileys 7.3.0 and baileys-voip 0.1.3, which adds a second way to reach WhatsApp's call servers. All ways are tried at once.
- No more italics. Capital-letter headings use a bold display font.

## 3.4.6

- **Calls:** the bot also tries relay port 3480, to fix `Timed out opening the relay channel`.

## 3.4.5

- `.callstatus` tests whether the server allows UDP, which live calls need.

## 3.4.4

- **Fixed: `Engine error: Invalid URL`.** The release build no longer packs the calling engine inside `index.js`.
- A call not picked up in about 12 seconds is declined and your video or voice is sent as a message.

## 3.4.3

- `.callstatus` now shows the engine's error and the installed versions, to find why a call is not picked up.
- The bot waits longer before reporting a missed pickup, because the first call loads the engine.

## 3.4.2

- **Fixed: video calls.** The bot picked up, hung up and sent the video as a message. It now stays on the call and plays it.
- Calls with a video or voice set are never declined. If the bot cannot pick up, you get a message saying why.
- **Website "Launch in one go":** no session ID message; your bot is created, installed and sends its welcome.
- The welcome message is retried if the first send fails.

## 3.4.1

- A call the engine misses is now declined after a few seconds and your media is sent as a message. `.callstatus` shows what happened to the last call.
- **Fixed: commands failing for everyone except the creator.** A file needed to run commands was missing from 3.4.0.
- **Fixed: automatic replies, chatbot, games and view-once replies.** A second missing file stopped them.
- **Fixed: `.setcallvideo` / `.setcallvoice`.** Callers now get your media: live on hosts that can answer calls, otherwise as a message. Voice is saved as a real voice note.
- **Fixed: `.giftpanel`.** Only the egg is needed (`.giftpanel node`). Plan, number or tag, username, email, password and server name are optional.
- Email, password and server name are kept when a panel asks Node.js or Python.
- **Premium commands:** `.aivideo`, `.img2video`, `.textvideo`, `.bratvideo`, `.sketchanim`, `.aiart`, `.aidream`, `.imagine`, `.addaudio`, `.aitake`, `.tgsticker`, `.tgget`. Check with `.premium`. Creator: `.addpremium`, `.delpremium`, `.lockcmd`, `.unlockcmd`.
- **Business:** `.business`, `.bizgreet`, `.additem`, `.delitem`, `.catalog`.

## 3.4.0

- **Calls:** `.setcallvideo`, `.setcallvoice`, `.setcalltext`, `.callstatus`, `.calloff`.
- `.aitraining` shows what your AI has been taught, `.aiuntrain` removes lessons.
- `.updates` explains in plain words what to do about updates.

## 3.3.1

- Ask for things at a time: `.schedule` or `.ai check for update at 8pm`, also daily.
- Updates reach users only after the developer approves them (`.approve`). `.checkupdate` and `.autoupdate`.
- A menu picture or video shows numbered sections; reply with a number to open one.

## 3.3.0

- Links now point to pairkelvhost.vercel.app.
- `.aitrain` teaches your AI, and the website has a Train AI box.
- Frankaa accepts moves like 3,2 and gives a hint on request.
- Cleaner look with no side borders. A menu picture or video is followed by the full command list.
- Website coin and panel prices reach the bot, also without pairing on the website.
- `.stickersound` sends the sticker with the sound inside it.
- The menu under a video looks like the normal menu, sorted with counts (`.setmenulayout grid` for a shorter one).
- Kwasiada Frankaa: picture board, one-number moves, easy / normal / hard. Cleaner game screens and answers.
- Voice commands always send a playable voice note, with backup voices.
- The AI can read the recent chat when you ask about it, picks up moods, and answers `ai ...` without the dot.

## 3.2.0

- A menu video now plays with its sound, and a menu with a picture or video shows every command in one compact caption.
- New `.stickersound` (sound for a silent sticker) and `.setsound` (attach your own).
- New game `.frankaa` / `.kf` (Kwasiada Frankaa). `.ttt` is now the shortcut for tic-tac-toe.
- Website: panel settings, shop switches, announcements and unlimited plans reach the bot.

## 3.1.1

- `.kickall` now removes admins too. The group owner, the person running it and the bot stay.
- New `.kickword <word>`: when you send that word in the group, everyone is removed after a 10 second countdown (`.stopkick` cancels).

## 3.1.0

- **"Did you mean...?" now works with prefix none.** A short typo like _pnig_ is questioned; normal chat is left alone.
- **Menu sections:** `.menu group`, `.menu games`, `.menu ai`... small typos are understood. `.groupmenu` shows the group commands.
- **Anti-delete and anti-edit:** `.antidelete all` and `.antiedit all` save deleted and edited messages (text, pictures, video, voice notes, files) to your own chat. Private-chat anti-delete is fixed.
- **Group admin tools:** `.kickall`, `.kickcode`, `.stopkick`, `.promoteall`, `.demoteall`, `.purge`.
- **Creator shop tools:** `.shopprices`, `.setprice`, `.setpackprice`, `.editplan`, `.planoff`, `.planon`, `.setcoins`, `.coinuser`, `.giveall`, `.coinstats`, `.adddays`, `.giftpanel`, `.transferpanel`, `.makecode`, `.codes`, `.setdaily`, `.websync`. People get `.redeem` and `.daily`.
- **Website settings** can change the bot (needs the settings route on the website server).
- **Fixes:** `.google` searches the web properly, `.tourl` has more upload hosts, and several look-up commands answer from a web search when their site is down.
- **AI:** remembers more of the chat and reads the message or picture you reply to (pictures need a Gemini key).
- Removed a few duplicates: chuck, kanye, vowelcount, tagmembers, percentage, sayrobot2.

## 3.0.0

- **The AI can plan and wait.** Ask it for something later, or on a trigger: _"I will sleep by 8. Close the group then and open it when I say hello tomorrow."_ It schedules both, tells you exactly what it set, and does them for you. See them with `.tasks`, remove with `.canceltask`.
- **The AI reads feelings.** Say _"I'm feeling sad, get me a sad vibe song"_ and it picks a fitting real song and plays it.
- **The AI knows all the commands.** It can now find and chain up to 6 commands in one request, even when your words do not match a command name.
- **Mode levels:** `.setmode public | groups | dms | admins | private | owner`.
- **Services that were failing:** every outside service is retried, `.joke` uses three sources, and jokes, facts, quotes, advice, horoscope, recipes, cocktails, definitions and weather have a backup (a second website or the AI) when their service is down. The ISS command was fixed.
- All 853 commands were run through an automatic check: no code errors were found.

## 2.9.3

- **AI order:** Prexzy is the main; your own keys (Gemini, Groq...) are the backup and take over at once when Prexzy or one of its models fails, then the free service.

- **Downloads on small panels:** a song needs 70 MB free (was 200), so a small disk no longer refuses every download. A failed download shows the shared-keys status to the owner.

- **One creator number.** Only 0507408667 has creator access. Every other number is a normal paired bot.

- **Only the creator has owner access to coins and panels.** `.coins` now shows each person's own balance and panels.

- **AI keeps answering** when one model (such as DeepSeek) reaches its limit: other models, then your own keys, take over.
- **Coins and panels for everyone:** a bot without its own payment key or panel sends people to the website shop.

## 2.9.2

- **Shared keys are private.** Only bots paired through the website (and the creator) can read them. Needs the new `server.js` on the pair service.

## 2.9.1

- **Menu with a picture / video is ONE message.** The whole menu is the caption; nothing is split. If your phone cuts it, use `.setmenumedia card`.
- **Keys set by the creator now reach paired bots.** They are sent to every key service address, an empty answer no longer ends the search or wipes saved keys, and a paired bot uses the creator's value over its own old one. The Pollinations key is shared too.
- **Coins and panels:** everyone can use them; only the creator has the admin tools.
- **Panels: choose your own email, password and server name.** `.createpanel bronze kelvin | you@gmail.com | MyPass123 | My Server`
- **Buying coins says "coming soon"** until a payment key is set.
- **Prexzy commands.** Backup addresses for downloads, YouTube search and lyrics; `.aio`, `.aidream` and `.hostcheck` fixed; `.terabox` removed (the gateway no longer lists it).

## 2.9.0

- **`.changelog` works on every host.** It said "no change log" because the host only had the bundled `index.js` and no `CHANGELOG.md` file. The change log is now built INTO the bot (and the file is copied too). `.changelog ai` gives a short, friendly AI summary of the newest version.
- **After an update the bot sends you a "what's new" preview** (short, written by the AI, with the commands to try). Turn it off with `.updatepreview off`.
- **AI assistant for plans (`.aiassist on|off`).** It quietly follows a chat, group or private, and when people are organising something (a game, tournament, meeting, trip, contribution) it offers real help: a registration table from the names mentioned, date and time options, a budget split, a poll. It speaks rarely and in the chat's own language / Pidgin. Group admins switch it off per group, the owner everywhere (`.aiassist all off`). Only the last few messages are read, and only when the talk looks like a plan.
- **Smarter chatbot (`.chatbotsmart on|off`).** It no longer answers every message: it stays quiet while people chat, and joins when somebody talks to it (tag, reply, its name), keeps going while the person follows up, or when a message needs an assistant ("at which time?", "what is inflation?"). It reads the last messages to understand short questions, and ignores personal talk ("how are you?"). It also works for your own questions in chats with friends. Off = old behaviour.
- **`.aitake` is funnier and more Ghanaian.** Pack names in Pidgin, Twi, Ga, Ewe and Accra slang (`.aitake`, `.aitake pidgin`, `.aitake twi`, `.aitake roast`, or your own words). A sound sticker keeps its sound with `.aitake` too.
- **Coins.** `.coins`, `.buycoins` (packs paid with Paystack or Flutterwave: the creator adds the secret key later with `.setpay`, the coins arrive by themselves after paying), `.paid`, `.sendcoins`. Creator: `.addcoins`, `.removecoins`, `.setcoinpack`, `.setpay`, `.coinboard`. The creator has unlimited coins.
- **Panels from WhatsApp.** `.panelplans`, `.createpanel <plan> <username>`, `.mypanels`, `.renewpanel`, `.deletepanel` on a Pterodactyl panel, paid with coins (free for the creator). Login details go to the buyer's private chat. Panels expire: a warning a day before, suspended when over, deleted after the grace days. Several eggs (for example node and python): `.setpanel egg node 15 5`, `.setpanel egg python 16 5` (name, egg id, nest id); buyers add the type: `.createpanel bronze kelvin python`. Creator: `.setpanel`, `.panelplan`, `.panelstatus`, `.allpanels`, `.suspendpanel`, `.panelsweep`.

## 2.8.0

- **AI uses Prexzy first.** Every answer starts on the Prexzy gateway (all its models); the keys from `.keys` (Gemini, Groq, Cerebras, Mistral, OpenRouter, your own address) start 1.2 s later or at once if Prexzy fails, then the free Pollinations service. `.ai` pictures also try Prexzy (`genimage`, `zimage`) before Pollinations. Reading a picture (vision) still needs a Gemini key.
- **Menu with a picture / video shows ALL commands.** WhatsApp cut the long caption, so the caption now holds the first part of the menu and the rest follows right after as the next message. `.setmenucaption 1000` changes how much goes in the caption (smaller if your phone still cuts it).
- **`.take` on a sticker pack asks how you want it:** `1` one by one, or `2` everything packaged as ONE pack (a real WhatsApp pack when the library can send one, otherwise a `.wastickers` file for the Sticker Maker app). Answer with `.take 1` / `.take 2`, or reply to the pack with `.take one` / `.take pack`.
- **`.quit` ends any game** in the chat (also `.endgame`, `.gamestop`): group games, party games, ship and the solo rounds. Players can also just type `quit` (no dot) in a group game.
- **New group game: Tic Tac Toe** (`.tictactoe`, `.xo`): with friends against the bot, or 1 v 1.

## 2.7.0

- **Menu picture / video and the menu are ONE message again.** `.setmenumedia caption` (default): your real picture / video with the whole menu as its caption. `card` and `media` (picture first, menu as a second message) stay as options. If a phone refuses the long caption, the menu text is still sent.
- **Shared keys: no more 502.** A sleeping key service (answers 502 / 503 / 504 while waking up) is now retried for up to about a minute before the bot gives up, per address.
- **Downloads (`.play`, `.video`, `.dl`): Prexzy and YouTube.** The gateway client retries 429 / 502 / 503 / 504 twice, and when a remembered parameter name stops working it tries the other names in the same call instead of failing once.
- **Save statuses.** `.save` (reply to a status, or to any picture / video / sound / sticker / text) sends it to your own chat, always. `.autosavestatus on`: reply to a status with just an emoji, or react to it with an emoji, and it is saved to your chat. Your own auto-likes are never counted.
- **Commands run on a status answer in YOUR chat**, not in the chat of the person who posted it, and an old status picture / video is asked from WhatsApp again when its link has expired. So `.sticker` (and `.take`, `.toimg`...) now work on a status, picture or video.
- **`.take` on a whole sticker pack.** Reply to a WhatsApp sticker pack with `.take`: every sticker is re-packed with your sticker name and author and sent one by one (first 60).
- **Sticker name and author.** `.setstickername` and `.setstickerauthor` (`off` = bot / owner name) are used by `.sticker`, `.take`, `.ttp`, `.brat`.
- **AI sticker names.** `.aitake joke | sentence | pun | roast | anything` (or `.take ai joke`) makes the pack name from the sticker with the AI; the author stays yours. Works on a pack too.

## 2.6.8

- **Menu picture / video shows again after `.setmenuimage` / `.setmenuvideo`.** The default is now your real picture or video with a short caption, followed by the full menu as text (works on every phone, never skipped, even when the menu is long or `.setmenusplit on` is used). `.setmenumedia card` and `.setmenumedia caption` stay as options. A newly set picture/video no longer shows the old cached one.

## 2.6.7

- **`.take` keeps the sound of a sound sticker.** Reply to a sticker that has audio with `.take My Pack | My Name` and the re-packed sticker goes out WITH its sound (as a sound sticker again, or sticker + voice note if the owner uses `.soundmode voicenote`). Plain stickers work as before.

## 2.6.6

- **Menu picture / video shows again on every phone.** The default is now your real picture or video with the whole menu as its caption (one message). The picture-card way stays as `.setmenumedia card`. If a phone refuses the long caption, the old way (short caption, rest as text) is used instead of nothing.
- **`.video` looks for a real video before using the song + cover video.** When YouTube blocks the video, the same music video is searched on another site (matched by length) while the song + cover video is prepared at the same time, so the wait is shorter and a real video wins when one is found.

## 2.6.5

- **Normal pictures become stickers again.** The picture library (sharp 0.32) has no `withExif`, so every photo and every `.ttp` / `.brat` text sticker failed with "withExif is not a function". The pack name and author are now written into the WebP by the bot itself (a plain still WebP gets the header it needs first), so photos, circle / crop mode, `.ttp` and `.brat` all work and keep your pack and author.
- **`.video` and `.dl` no longer end in an error when YouTube blocks the video file.** `.play` could always fall back to other sources, `.video` could not. Now, when every YouTube video way fails, the song is fetched from wherever it still works and sent as a real playable video (cover picture, moving equalizer bars, the full song), with a short note saying so. The gateway answers `aio` and `aiov2` are also tried for YouTube videos.
- **Menu with a picture or video is ONE message.** It used to be a media message with a short caption plus a second text message (a split screen). Now the picture sits on top of the full menu in a single bubble (a video menu shows its first frame). `.setmenumedia caption` sends your real picture / video with the whole menu as its caption instead.
- **`.aivideo` is faster.** The sound is looked for and downloaded while the video is being made (the default background track is remembered for 6 hours), the two ways (text to video, and words to picture to video) now race instead of waiting for each other, and the old pause-and-retry is gone.
- **`.mute` / `.unmute` timers are precise.** Every plan gets its own timer for the exact moment (measured: 2 to 3 milliseconds late, the old 10-second check could be 10 seconds late), the group is changed first and the message follows, the reply shows the exact clock time with seconds, and times like "1m 30s" are no longer shown as "1 min".
- **New README logo.** A simple, clean `banners/logo.svg` (text turned into shapes, so it looks the same everywhere and needs no font or picture file). The heavy picture banners are no longer used in the README.

## 2.6.4

- **AI knows the bot and what you want.** Questions about the bot are answered instantly from its real data (no model, always up to date): what is new (from this change log), how many commands, what the prefix / version is, what the bot can do, and "how do I ...?" / "which command ...?" (the matching commands with what they do). Requests are understood in three steps: (1) plain ones run at once ("sticker", "weather accra", "tag everyone", "mute the group in 30 minutes", a TikTok / Instagram / Reddit link = download); (2) other requests that sound like a job for the bot get a small, separate planning question to the AI that returns exactly which commands to run; (3) everything else is answered as before.
- **`.play` and `.video` give the whole thing.** A 30 second preview of a 3 minute song (or video) is refused and the next download way is tried; searches no longer land on Shorts or clips when you asked for a song.
- **`.antibot` works on current bots.** Besides the old bot message ids it now catches messages a phone cannot send (buttons, lists, templates, interactive and "ad" cards) and senders whose name says bot while using a bot library's message ids.

## 2.6.3

- **AI: hard questions and questions about the bot work again.** When a model could not handle a big request it answered with a short apology ("I encountered an error while processing...") and the bot showed that text as the answer. Now that kind of text counts as a failure, so the next model is tried; the long "run commands" instructions are shortened for the gateway models; and if the full question still fails it is asked again with a medium and then a small system text (who the bot is plus the commands the question is about). `deepseek-v4-flash` is no longer asked first.
- **The menu is ONE message with every command** (about 25 KB; a very long message shows "Read more" on phones). `.setmenusplit on` brings back the several smaller messages.

## 2.6.2

- **AI: every key you can set is now really used.** `.setkey cerebras`, `mistral`, `openrouter` and the OpenAI-compatible address (`aiapi`, `aiapikey`, `aimodel`) were stored but never asked; now they answer, after Gemini and Groq and before the shared free services. New optional `.setkey pollinations <key>` for the free Pollinations service, which now answers HTTP 402 (needs an account key) when it is busy.
- **AI: clear message when every service is out.** The owner gets the reasons plus how to fix it (add a free Gemini / Groq / Cerebras key); everybody else just sees that the AI is resting.
- **A reset with a new session id no longer loses YouTube cookies and keys.** The creator's bot used to upload its (empty) keys after a reset and never take them back. Now it first restores missing cookies and keys from the shared copy, and never uploads empty data or empty cookies. Cookies can also live in a host variable: `.cookiesenv` (creator only) gives you the text for `YT_COOKIES_B64`; they come back by themselves at every start. All API keys can likewise live in host variables (`GEMINI_API_KEY`, `GROQ_API_KEY`, `CEREBRAS_API_KEY`, `AI_API_URL`, `YTDLP_PROXY`...).

## 2.6.1

- **More creator-only commands.** `.aitest`, `.ytcheck`, `.tgcheck`, `.vidcheck`, `.gifcheck`, `.soundtest`, `.hostcheck` and `.setshare` now belong to the creator only (together with `.setkey`, `.keys`, `.apicheck`, `.setytcookies`, `.requiregroup`, `.broadcast` and the other creator tools). Owners of other copies, sudo users and everybody else neither see them in the menu nor can run them. The list is `MASTER_ONLY` in `src/core/roles.js`.

- New command `.whoami` (everyone): shows how the bot sees you (number, role: creator / owner / sudo / normal user) and exactly why, plus the bot's linked number. Use it to check who has owner rights on any copy of the bot.

## 2.6.0

**50 new commands** (12 owner, 13 settings, 12 autos, 13 downloads). Everything the AI is asked about is known to it automatically.

- **Owner (12):** `.cmdoff` / `.cmdon` / `.cmdlist` (turn single commands off for everybody but you), `.cmdstats` (most used and failing commands), `.blockedlist`, `.exportsettings` / `.importsettings` (settings backup file, never keys or cookies), `.clearcache`, `.lasterror`, `.dm <number> <text>`, `.gsay <group> <text>`, `.health` (one-tap health check).
- **Settings (13):** `.setcooldown`, `.setdailylimit` (how often people may use commands), `.setmaxdl`, `.setmaxdur`, `.setdlquality` (size, length and quality of downloads), `.settimezone`, `.setaitone`, `.setstartmsg`, `.sethints`, `.setquotes`, `.setmentionlimit`, `.setspamlimit`, `.setlonglimit` (thresholds of the anti rules). `.settings` shows them in a new LIMITS panel.
- **Autos (12):** per chat (group admins): `.autodownload` (links posted are downloaded by themselves), `.trigger` (words the bot answers), `.reactword` (words the bot reacts to), `.welcomedm` (private welcome), `.autotranslate`, `.repeatmsg` (a message every N hours), `.autoslow` (slow mode turns on by itself when the chat floods), `.autoadmins` (`@admin` tags all admins). Whole bot (owner): `.autodeletebot`, `.autobackup`, `.dailyreport`, `.autoclean`.
- **Downloads (13):** `.reddit`, `.vimeo`, `.twitch`, `.dailymotion`, `.streamable`, `.imgur`, `.rumble`, `.bilibili`, `.snapchat`, `.ninegag`, `.bandcamp`, `.directlink` (any file link, never an address inside your own network), `.dropbox`.

## 2.5.2

- **`.repo` and `.share`** now send plain text (the link card they used before could stay invisible on some phones) and show only the official repository (`kelmatixs/KELVHOST-OFFICIAL`, set in `src/core/meta.js`).
- **`.play` / `.video` and YouTube cookies.** Every yt-dlp run now works on its OWN copy of the cookies file: yt-dlp rewrites the file when it ends, and several downloads at once (or one that was stopped) could leave the saved cookies empty, so fresh cookies kept "not working". The YouTube JavaScript solver is now fetched on every attempt when the yt-dlp build does not carry it. If YouTube blocks the server, `.play` now falls back to SoundCloud (no sign-in) instead of failing.
- **New owner command `.ytcheck`** tests every download way (yt-dlp, gateway, mirrors, SoundCloud, Cobalt) on a short video and shows cookies status (signed in, expired, age) and what to do. `.setytcookies` now tells you what it saved and whether the cookies are signed in.

## 2.5.1

- **The AI can now operate the bot.** Ask `.ai` (or the chatbot) to do something in plain words and it runs the real command for you: *"play last last by burna boy"*, *"turn this picture into a sticker"* (reply to it), *"weather in Kumasi then lyrics of Calm Down"*, *"mute this group in 30 minutes"*. It uses the same permissions as typing the command; commands that remove people or change settings are confirmed with *yes* first; restart / update / join / leave and similar are never run by the AI. Owner switch: `.aiactions on|off`.
- **The AI knows the whole bot, always up to date.** Its knowledge is built from the live command list (every new command is known at once, with what it does and how to use it), a smarter command search (words like song, pic, everyone, slow down find the right command) and this change log: the newest two versions are read from `CHANGELOG.md`, so new updates are known as soon as you write them. The owner also gives it the bot's current settings (no keys).
- **The AI remembers you.** Tell it *"remember that my name is Kojo"*; `.aimemory` shows, adds, forgets or clears what it remembers (never passwords or codes).
- **More tools:** `.aihelp` (what the AI can do), `.findcmd <what you want>` (finds the right command), `.changelog` (what is new), `.report <text>` (sends a bug or idea to the owner).
- **Fixed: `.repo` and `.share` not working.** They waited for GitHub without a time limit (minutes on hosts where GitHub is slow or blocked) and showed a repository name that may not exist. GitHub calls now give up after 6 seconds, results are remembered, and the repository shown is the first of `SHOW_REPOS` in `src/core/meta.js` that really exists.
- **Fixed: Copy button not showing.** Normal answers go back to ONE message (the answer with the Copy button under it, as before). Only long answers (over 900 characters) are sent as normal text first, followed by a Copy button message.

## 2.5.0

- **Fixed: `.antiviewonce` did nothing.** The setting was saved but nothing acted on it. A view-once photo, video or voice note sent in a chat where it is on (`.antiviewonce on` in a group, or `.antiviewonce groups on` / `dm on` for all) is now shown again as a normal message.
- **Fixed: `.antimention` now also stops group status mentions** (the notice that appears when someone posts a status that tags the group), besides mass tagging.
- **Sudo users are limited.** They can no longer change the prefix, bot / owner names, menu, pictures, language or settings, use bot-wide switches, restart / update, join / leave, or read logs and stats. They keep a small set (block, unblock, getpp, chat helpers like chatbot / autoreply / autoread). The list is `SUDO_OK` in `src/core/roles.js`.
- **`.copybutton`** now answers every sub-command clearly: `list`, `add`, `remove`, `reset`, `on`, `off`, and `test` (sends a test button so you can see whether your phone shows it).
- **New group shields (admins):** `.slowmode 10` (one message per member per N seconds), `.panic` / `.panic off` (close everything now), `.raidshield on 6 2` (closes the group when many join at once), `.verify on` (new members must send a code or are removed), `.announce add 18:00 text` (daily message), `.inactive 14` (quiet members, `kick confirm` removes them), `.seen @user`. `.anti` shows their state.

## 2.4.6

- **Copy button only where you want it.** Answers now ALWAYS arrive as normal text. For the commands you choose, a small Copy-button message follows (so a phone that does not show interactive buttons loses nothing). `.copybutton on|off`, `.copybutton add translate ai`, `.copybutton remove ai`, `.copybutton list`, `.copybutton reset`. Default list: translate, code, rewrite, grammar.

## 2.4.5

- **The AI can no longer go silent.** The bot's own knowledge and the live web lookup are now optional extras that are given up after 6 and 9 seconds, and a whole AI answer has a 70 second limit, so a slow helper cannot hold an answer back for minutes. Every AI answer writes its timing to the log (`ai: answered via ... in 3.2s`).
- New owner command `.aitest` times every step of an AI answer (bot knowledge, live web, each provider, the full `.ai` path) and shows the AI-related settings that can hide answers (chatbot mode, copy button, maintenance).
- `.aivideo` with words only now makes ONE attempt of at most 150 seconds before the picture route starts (it used to wait up to 8 minutes first).

## 2.4.4

- **Timed `.mute` / `.unmute`.** `.mute 30` closes the group in 30 minutes, `.unmute 2h` opens it in 2 hours (also `1h 30m`, `45s`, `1d`; 10 seconds to 7 days). `.mute cancel` / `.unmute cancel` cancel the plan and `.timers` lists plans. Plans are saved, so a restart does not lose them. Without a time the commands work as before.
- **`.hidetag` removes your command message** after sending the text, so the group only sees the text. New **`.all`** does the same but removes the command FIRST. Removing needs the bot to be the sender (your own number) or a group admin. Reply to a message with either command to re-send its text to everyone.

## 2.4.3

- **New owner screens in the premium double-line frame:** `.logs` (what the bot printed: `logs 50`, `logs errors`, `logs find <word>`, `logs file`, `logs clear`), `.botstats` (status, usage, most used / failing commands, groups, paired members, server), `.pairedinfo` (who paired a number and when; creator only). `.settings` now also shows auto features, every API key, live info (uptime, RAM, disk, commands run, paired members, sudo, log problems) and lists the owner tools.
- The bot now keeps its log (last 500 lines in memory, `data/logs/bot.log` on disk, about 2 MB at most) and counts command runs and failures per command.
- **`.aivideo` backup route.** When the text-to-video service is busy, a picture is made from your words and animated, instead of just showing "server busy".

## 2.4.2

- **Telegram packs.** The pack page is now read loosely (images, videos, CSS, escaped JSON, the share picture), tried in three browser styles on three Telegram domains. When Telegram only shows the cover sticker the bot says so, and when a pack exists but its stickers cannot be read it says to save a free bot token (`.setkey telegram <token>`) instead of wrongly saying the pack does not exist.
- **Downloads.** YouTube audio/video now also try Piped/Invidious mirrors and a cobalt server (`.setytapi`) beside the gateway, distube and yt-dlp. `.dl` runs the gateway, yt-dlp and cobalt as a race; `.tiktok` downloads the file itself and falls back to yt-dlp.
- **WhatsApp media downloads** (`.sticker`, `.toimg`, `.vv`, ...) retry once and fall back to the plain stream download.
- **Sound for AI videos.** `.aivideo`, `.img2video`, `.sketchanim`, `.bratvideo`, `.textvideo` add a background sound (silent clips only). Choose it with `| music: song name`, reply with a voice note, or add `nomusic`. New `.addaudio` puts a song under any video.
- **`.tovideo` keeps the sound** of a WhatsApp sound sticker.

## 2.4.1

- **Video stickers accept any length.** `.sticker` on a video of any length now uses its first 10 seconds (picture and sound) instead of refusing long videos. The video is cut while it is read, so even a long file is quick, and if a clip is too big for a sticker it is shortened step by step rather than failing.
- **Telegram stickers need no bot token.** `.tgsticker`, `.tgget` and `.tgsimilar` find and read packs by name or `t.me/addstickers/...` link from Telegram's public sticker pages. A bot token (`.setkey telegram`) is now optional and only used first when one is saved.
- **No more blank messages.** WhatsApp retries asked the bot for old messages it no longer had and the bot answered with an empty text, which arrived as a blank message in the chat. Unknown messages are now ignored, and any text that is empty, blank or "undefined" is dropped before sending.
- **`.tovideo` fixed.** Animated stickers are converted frame by frame (ffmpeg cannot read animated WebP itself), flattened on white, and very short stickers are repeated so the video lasts about 3 seconds.
- **Speed.** Group details are cached and shared (no lookup on every send to a group), duplicate lookups at the same moment wait for one answer, no history sync, no "online" flag on connect, sticker conversion is lighter.
- **"No space left on device" (ENOSPC) fixed.** Stickers, `.tovideo` and Telegram packs wrote their temp files to the system temp folder, which is tiny on many panels, and leftover temp folders of crashed runs were never removed. Everything now works in the bot's own `data/tmp`, leftovers are removed at start and every 5 minutes, a full disk is cleaned and retried once, and the error now says plainly that the disk is full. New owner command `.disk` shows free space, the biggest folders, and cleans temp files.
- Owner tool `.vidcheck` tests every video-generation service and shows what each one answers.
- Tidy: duplicate `axios` entry removed from `package.json`.

## 2.4

### Video stickers with sound (WhatsApp sound stickers)
- `.sticker` on a video now sends a real **WhatsApp sound sticker**: one sticker that carries the video's sound, muted until the person taps the speaker icon. The sound is cut to the same 8 seconds as the animation; the sticker is kept under ~500 KB as sound stickers require. Add `mute` to skip the sound: `.s mute`. GIFs and silent videos send a normal sticker.
- WhatsApp has not published this format and Baileys does not know it yet, so the bot adds a small, isolated patch (`lib/soundsticker.js`) that only touches stickers it registers. If a send fails, the bot falls back to a normal sticker followed by the sound as a voice note.
- Owner tools: `.soundtest` (reply to a video) sends the sticker in both wire formats so you can see which one shows the speaker icon on your phone; `.soundmode native [wrapped|plain] | voicenote | off` picks the behaviour.
- Needs a recent WhatsApp on the receiving phone (the feature is still rolling out); older versions show a normal animated sticker without sound.

### Telegram stickers on WhatsApp
- `.tgsticker cat` finds Telegram sticker packs by name or topic and shows them as one picture with numbers. `.tgsticker` alone recommends packs. Reply to the picture with a number to get that pack: `2`, `2 all`, `2 5` (one sticker), `2 1-10` (a range). A pack name or `t.me/addstickers/...` link also works: `.tgget HotCherry`.
- `.tgsimilar` (reply to a sticker or photo) finds packs with similar stickers, using the sticker's pack name and emoji and, when a Gemini key is set, what it looks like.
- Needs a free Telegram bot token: `.setkey telegram <token>` (kept on that bot only). Picture and video stickers become WhatsApp stickers; Telegram's animated `.tgs` format comes as still pictures.

## 2.1.3

### Songs, videos and downloads
- `.pxplay` / `.pxvideo` are now part of `.play` / `.video` (they still work as aliases: `.pxplay`, `.song3`, `.mp3`, `.pxvideo`, `.video3`, `.mp4`, `.ytmp4`).
- Fix: videos that arrived but lasted 1 second. A download that is cut short, or much shorter than the real video, is now refused and the next gateway endpoint is used.
- Faster: gateway endpoints start 1.2 s apart (was 2.5 s); the YouTube-blocked fallbacks (distube, yt-dlp) start only after the gateway failed instead of racing it; the same song asked twice is downloaded once and kept for 10 minutes; faster re-encode when one is needed.
- `.dl` now goes through the Prexzy gateway for every link (YouTube links use its video endpoints only; other sites ask `aio` and `aiov2` together).
- The console now prints how long search and download took, e.g. `audio ready via prexzy in 4200ms`.

## 2.1

### Fixes
- `.ownermenu` and `.ytthumb` / the key test called functions that did not exist (`menu.send`, `music.findOnYouTube`, `music.identify`) and ended with "... is not a function". Added them.
- `.play` and `.video` errors now show the failing step (search / download / sending) to the owner instead of "no reason recorded".
- `axios` added to dependencies (the YouTube search library needs it but does not declare it).

### AI
- Faster: all four top gateway models are asked at once, the next provider starts after 2.5 s (was 7 s), shorter timeouts, "typing..." stays on until the answer is sent.
- The chatbot answers who made me / owner contact / how to pair INSTANTLY with no AI call (`knowledge.quick`).
- The fast models no longer lose the creator, contact and pairing facts (the prompt shortener used to drop them).

## 1.9.9

### Songs and videos now actually play
- New `src/lib/pxmedia.js`: every audio / video is downloaded by the bot, checked by its real bytes (error pages are refused), and converted with ffmpeg only when WhatsApp cannot play it (webm/opus audio becomes m4a, VP9/AV1 video becomes H.264 + AAC mp4, mp3 gets a clean header). This fixes "cannot play audio / cannot play video".
- `.play`, `.play2`, `.ytmp3`, `.ytmp4`, `.video`, `.dl` (now also Instagram, Facebook, X, TikTok, Pinterest...) and `.pxplay` / `.pxvideo` all share this one engine. Every Prexzy download / picture / voice command uses it too.

### AI replies show up again
- The Copy button is now OFF by default. WhatsApp accepted it but many phones never showed it, so the AI looked like it did nothing (green tick, no answer). Owner can turn it on with `.copybutton on`.
- `.ai` (and gpt, ask, chatgpt, gemini, bot), every AI tool and the auto chatbot now ask several Prexzy models at the same time (GPT-5, Gemini, DeepSeek, GLM) and use the first good answer; the bot remembers which models are fast and skips dead ones. Your own Gemini / Groq key is still used first when set. Fixed the retired Groq model name.

### Speed
- Ways of doing a job now start one after another WITHOUT waiting for a failure (`src/lib/race.js`): the gateway first, the next way starts after a few seconds or the moment the first one fails.
- YouTube search and the Prexzy search run together; results are remembered 10 minutes. Prexzy search answers are cached 5 minutes. ffmpeg and the gateway connection are warmed up at start. Already-playable files are only re-indexed (no re-encode).

## Unreleased

### Prexzy API gateway (docs.prexzyapis.com)
- New `src/lib/prexzy.js` client and `src/commands/cmd-40-prexzy.js` with about 80 commands: downloaders (`aio`, `igpost`, `tiktok2`, `mediafire`, `gdrive`, `terabox`, `scdl`, `spotdl`...), music (`pxplay`, `pxvideo`, `scplay`, `lyricsx`, `applemusic`), AI (`gpt5`, `deepseek`, `gemini2`, `qwen`... plus `askai <model>` and `aimodels`, AI pictures `aiart`), search, code tools (`runcode`, `convertcode`, `obfus`, `htmlshot`, `ssweb`), `textstyle`, `textlogo`, `randpic`, anime/manga, sports and `tts2`.
- `.play` / `.pxvideo` downloads now fall back to the gateway when YouTube blocks the server.
- Owner command `.pxtest` checks which endpoints answer from your host. `PREXZY_BASE` can change the gateway address.

### Repair after a broken edit
- Restored the `src/` paths in `index.js` and the command loader; one broken command file no longer stops all commands.
- Handler uses the owner / sudo / creator roles again, plus the Copy button and bot language hook.
- `npm run check` runs the real check again; removed an old duplicate sudo file.

## 1.9.8

### Repository
- New folder layout: `src/core`, `src/lib`, `src/commands`, `scripts` and `docs`; only the entry point and deployment files stay in the root.
- README rewritten with a quick start, deploy buttons, settings table and security notes.
- Added `Dockerfile`, `Procfile`, `app.json`, `heroku.yml`, `render.yaml`, `.env.example`, `.gitignore`, `.dockerignore`.
- Added docs: deploy guide, pairing, configuration, troubleshooting. `API_KEYS.md` moved to `docs/`.
- Added `SECURITY.md`, `CONTRIBUTING.md`, issue and pull-request templates and a GitHub Actions check.
- Added `npm run check` (syntax, command format, owner-only menu check) and `npm run export:commands` (public list in `docs/commands.json`, owner-only commands left out).
- Fixed the `build:obfuscate` script, which pointed to a folder that did not exist.
- Removed a stray test file (`abc.m4a`) and the unused `data/config.js` sample that contained a personal phone number.
- After updating from the old layout the bot removes the old files left in the project root.

### Owner-only hardening
- Owner-only commands are now ignored silently for everyone else (no "owner only" reply).
- `.help <command>` no longer describes owner-only commands to other users.
- The AI assistant is no longer told about owner-only commands.
- `AUTO_JOIN=false` lets a deployer skip joining the project's community groups.

### Fixes
- `.ship` started the old love meter instead of the Destroy the Ship game. Now `.ship` with no names (or a number) starts the game, and `.ship Name & Name` is still the love meter.
