<div align="center">

# 🤖 SR7 File Saver Bot

**A DM-Controlled, Multi-Group Telegram Archive & Batch Push Automation Engine**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PTB](https://img.shields.io/badge/python--telegram--bot-20.7-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://python-telegram-bot.org/)
[![Storage](https://img.shields.io/badge/Storage-Local%20JSON-009688?style=for-the-badge&logo=json&logoColor=white)](#project-structure)
[![Security](https://img.shields.io/badge/Control-Owner%20DM%20Only-E53935?style=for-the-badge&logo=shield&logoColor=white)](#security--best-practices)

[📝 Overview](#-overview) • [✨ Features](#-feature-cards) • [📂 Structure](#-project-structure) • [👨‍💻 Developer](#-developer-credentials)

</div>

---



## 📝 Overview

**SR7 File Saver Bot** is a lightweight, self-hosted Telegram automation tool engineered by **SR7 Mods**. It captures and indexes text messages, documents, photos, videos, and audio files into local JSON storage, distributes them across multiple archive groups, and gives the bot owner complete **DM-only control** over sources, per-group auto-forwarding, confirmed serial deletion, and batch file pushing.

---

## ✨ Feature Cards

<table>
  <tr>
    <td width="50%">
      <h3>🔐 DM-Only Control & Group Lock</h3>
      <p>Every management button, toggle, and menu lives exclusively in the owner's private chat. Inside groups, only <code>/setarchive</code> is accepted—keeping group chats clean and completely locked from unauthorized control.</p>
    </td>
    <td width="50%">
      <h3>📁 Paginated Serial File List</h3>
      <p>Browse all saved items instantly in clean, numbered pages of 20 items each (<code>1. [PHOTO] ...</code>) with <b>Prev / Next</b> inline navigation—no search queries required.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>📡 Multi-Group Archive & Auto-Forward</h3>
      <p>Register multiple archive groups and manage them with a <b>Global Archive ON/OFF</b> switch plus independent per-group <b>Auto-Forward ON/OFF</b> inline toggles.</p>
    </td>
    <td width="50%">
      <h3>📂 Dynamic Source Management</h3>
      <p>Add or remove tracked source Chat IDs (e.g., <code>-100XXXXXXXXXX</code>) and archive group IDs directly from the DM inline panel—persisted automatically to <code>config.json</code>.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🗑️ Safe Numeric Deletion</h3>
      <p>Delete single or multiple entries by serial number (e.g., <code>3</code> or <code>3, 7</code>) with an inline preview and mandatory <b>Confirm Delete / Cancel</b> prompt.</p>
    </td>
    <td width="50%">
      <h3>📤 Batch Specific Push (G × F)</h3>
      <p>Push selected files to selected archive groups in a two-step flow: send group serials (<code>3, 7</code>), then file serials (<code>5, 9</code>) to deliver every combination automatically.</p>
    </td>
  </tr>
</table>

---

## 🏗 System Architecture

```text
  [Source Chats / Owner DM]
             │
             ▼
  ┌──────────────────────────┐      /setarchive      ┌──────────────────────┐
  │       bot.py Engine      │ ◄──────────────────── │   Archive Group(s)   │
  │  (PTB 20.7 Async Router) │ ────────────────────► │  (Auto-Forward ON/OFF│
  └────────────┬─────────────┘    push / forward     │   + Specific Push)   │
               │                                     └──────────────────────┘
       ┌───────┴───────┬───────────────┐
       ▼               ▼               ▼
 ┌───────────┐  ┌─────────────┐  ┌──────────┐
 │config.json│  │saved_data.  │  │ bot.log  │
 │(Groups,   │  │json         │  │(Runtime  │
 │Sources,   │  │(Indexed     │  │Events &  │
 │Toggles)   │  │Metadata/IDs)│  │Errors)   │
 └───────────┘  └─────────────┘  └──────────┘
```

---

## 📂 Project Structure

```text
sr7-file-saver-bot/
├── bot.py              # Core bot engine, DM menus, group lock, and archive router
├── requirements.txt    # Python dependency lock (python-telegram-bot==20.7)
├── config.json         # Auto-generated: archive groups, auto_forward flags, sources
├── saved_data.json     # Auto-generated: indexed media/text entries & Telegram file_ids
├── bot.log             # Auto-generated: structured runtime and error logs
└── README.md           # Bilingual documentation (English & Bangla)
```

---

## 🚀 Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Configure Environment Variables
```bash
export BOT_TOKEN="YOUR_TELEGRAM_BOT_TOKEN"
export OWNER_ID="YOUR_NUMERIC_TELEGRAM_USER_ID"
```

### 3. Run the Bot
```bash
python bot.py
```

---

## 🎛 Control Panel Reference (DM)

| Button / Command | Scope | Action |
| :--- | :---: | :--- |
| `/start` | DM (Owner) | Opens status dashboard & reply keyboard |
| `/help` | DM (Owner) | Displays quick control reference |
| `/setarchive` | Group (Owner) | Registers the group as an archive target & notifies owner in DM |
| `📁 Saved Files` | DM (Owner) | Opens paginated serial list of all saved files (20/page) |
| `📤 Specific Push` | DM (Owner) | 2-step batch push (`groups` → `files`, supports comma-separated serials) |
| `📂 Manage Sources` | DM (Owner) | Add/remove `-100...` sources, add archive IDs, toggle Auto-Forward |
| `🗑️ Delete File` | DM (Owner) | Serial-based delete (`3` or `3, 7`) with inline confirmation |
| `⏸️ Archive: ON/OFF` | DM (Owner) | Global switch to pause/resume all auto-archiving |
| `🌐 Developer` | DM (Owner) | Opens the SR7 Mods developer portfolio WebApp |

---

## 🔒 Security & Best Practices

- **Never hardcode tokens** in source files or share raw logs containing your `BOT_TOKEN`.
- If a token was ever exposed, revoke and regenerate it immediately via **`@BotFather`**.
- Keep `OWNER_ID` strictly set to your personal numeric Telegram user ID so no one else can access DM controls or `/setarchive`.

----

## 👨‍💻 Developer Credentials

<div align="center">

| Field | Details |
| :--- | :--- |
| **Brand / Studio** | **SR7 Mods** |
| **Project** | SR7 File Saver Bot |
| **Portfolio / WebApp** | [sr7mods.github.io/about-dev](https://sr7mods.github.io/about-dev/) |
| **Stack** | Python 3.10+ • `python-telegram-bot==20.7` • JSON Storage |
| **Architecture** | Owner-Locked DM Control Panel • Multi-Group Archive Router |

<br>

<sub>Crafted with precision by <b>SR7 Mods</b> • Always keep your <code>BOT_TOKEN</code> private via environment variables.</sub>

</div>
