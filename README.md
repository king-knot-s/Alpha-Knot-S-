<div align="center">

```
╔══════════════════════════════════════════╗
║        K N O T ' S   B O T  v1.0        ║
║        Owner  : King Knot S             ║
║        Country: Cameroon 🇨🇲             ║
╚══════════════════════════════════════════╝
```

**A WhatsApp bot I built from scratch for The Knot's Empire.**  
Group management, fun commands, protection, YouTube search — all in one.

[![Node](https://img.shields.io/badge/Node.js-20+-green?style=flat-square&logo=node.js)](https://nodejs.org)
[![Baileys](https://img.shields.io/badge/Baileys-6.7-blue?style=flat-square)](https://github.com/WhiskeySockets/Baileys)
[![Made in Cameroon](https://img.shields.io/badge/Made%20in-Cameroon%20🇨🇲-green?style=flat-square)]()
[![License](https://img.shields.io/badge/License-ISC-yellow?style=flat-square)]()

</div>

---

## What this bot does

I built this for my WhatsApp groups. It handles everything — welcoming new members, catching spammers, auto-deleting links, revealing view-once messages, and a bunch of fun commands. All you need is Node.js and a phone number to connect.

---

## Commands

### 📋 General
| Command | What it does |
|---|---|
| `.menu` / `.help` | Shows the full command menu |
| `.ping` | Check bot response speed |
| `.info` | Bot info and settings |
| `.runtime` | How long the bot has been running |
| `.system` | CPU, RAM, disk stats |

### 🎨 Fun & Tools
| Command | What it does |
|---|---|
| `.say <text>` | Bot repeats your message |
| `.tr <lang> <text>` | Translate to any language (fr, en, es...) |
| `.calc <expr>` | Calculator |
| `.weather <city>` | Weather for any city |
| `.define <word>` | Dictionary definition |
| `.joke` | Random joke |
| `.quote` | Inspirational quote |
| `.fact` | Random fact |
| `.flip` | Flip a coin |
| `.roll <N>` | Roll a dice |
| `.8ball <question>` | Magic 8-ball |
| `.rate <anything>` | Rate anything out of 100 |

### 📥 YouTube
| Command | What it does |
|---|---|
| `.yts <query>` | Search YouTube, get top 5 results |
| `.play <song>` | Get info + link for a song |

### 👤 User Info
| Command | What it does |
|---|---|
| `.whoami` | Your number, JID, owner status |
| `.pp @user` | Get someone's profile picture |
| `.vv` | Reveal a view-once image or video |

### 👥 Group (Admins only)
| Command | What it does |
|---|---|
| `.kick @user` | Remove someone from the group |
| `.add <number>` | Add someone to the group |
| `.promote @user` | Make someone an admin |
| `.demote @user` | Remove admin from someone |
| `.mute` | Only admins can send messages |
| `.unmute` | Everyone can send messages again |
| `.lock` | Lock group info (admins only edit) |
| `.unlock` | Unlock group info |
| `.invite` | Get group invite link |
| `.revoke` | Reset the invite link |
| `.tagall <msg>` | Tag all members with a message |
| `.hidetag <msg>` | Tag all silently (no visible mentions) |
| `.groupinfo` | Group name, member count, admins, date |
| `.listadmins` | List all group admins |
| `.listmembers` | List all group members |

### 🛡️ Protection
| Command | What it does |
|---|---|
| `.warn @user` | Warn a member (auto-kick at limit) |
| `.resetwarn @user` | Clear someone's warnings |
| `.warnlist` | See all warned members |
| `.antilinkson` | Enable anti-link in group |
| `.antilinksoff` | Disable anti-link in group |

### 👑 Owner Only
| Command | What it does |
|---|---|
| `.broadcast <msg>` | Send message to all chats |
| `.setbio <text>` | Update bot WhatsApp bio |
| `.setname <name>` | Update bot display name |
| `.mode <mode>` | Switch bot mode (public/private/inbox/group) |
| `.clearcache` | Clear spam and message cache |
| `.restart` | Restart the bot |

---

## Auto Features (no command needed)

- 🎉 **Welcome message** — sent when someone joins a group
- 👋 **Goodbye message** — sent when someone leaves
- 🚫 **Anti-link** — auto-deletes WhatsApp links in groups
- 🔇 **Anti-spam** — slows down message flooding
- 🗑️ **Anti-delete** — recovered deleted messages are forwarded to owner
- ❤️ **Auto status react** — automatically views and reacts to statuses
- ⌨️ **Auto typing** — shows typing indicator when processing commands
- 📵 **Call reject** — optional auto-reject of calls (set in .env)

---

## Setup

### Requirements
- Node.js 18 or higher
- A WhatsApp number (can be your main number)

### Install

```bash
git clone https://github.com/KingKnotS/knots-bot
cd knots-bot
npm install
```

### Configure

```bash
cp .env.example .env
```

Open `.env` and set your number:

```env
OWNER_NUMBER=237652894978
OWNER_NAME=King Knot S
PREFIX=.
```

### Run

```bash
npm start
```

Scan the QR code that appears in terminal with your WhatsApp. Done.

---

## Deploy Options

### Termux (phone only, free forever)
```bash
pkg update && pkg install nodejs git
git clone https://github.com/KingKnotS/knots-bot
cd knots-bot
npm install
npm start
```
Install **Termux:Boot** from F-Droid so it auto-starts on reboot.

### TalkDrove (free hosting)
The `talkdrove.json` file is already configured. Just upload this repo at [talkdrove.com](https://talkdrove.com) and scan QR once.

### Railway / Koyeb
Connect your GitHub repo, set env variables from `.env.example`, and deploy. Free tier works fine.

---

## Project Structure

```
knots-bot/
├── index.js          # Main bot file
├── package.json      # Dependencies
├── talkdrove.json    # TalkDrove deploy config
├── .env.example      # Config template
├── .env              # Your actual config (not committed)
├── .gitignore
└── data/
    └── session/      # WhatsApp session files (auto-created)
```

---

## Notes

- The `data/session/` folder is auto-created when you first run the bot. Don't delete it or you'll have to scan QR again.
- The bot supports multiple connection types — it'll reconnect automatically if it drops.
- `.eval` is owner-only and can run any JavaScript. Don't share your number with people you don't trust.

---

<div align="center">

Built by **King Knot S** — The Knot's Empire 🇨🇲

[TikTok](https://tiktok.com/@knotempire) • [WhatsApp Community](#)

</div>
