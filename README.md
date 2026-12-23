<style>
/* ===== Material You (M3) Style — by SR7 Mods ===== */
:root{
  --primary:#6750A4; --on-primary:#fff; --primary-c:#EADDFF; --on-primary-c:#21005D;
  --secondary-c:#E8DEF8; --on-secondary-c:#1D192B;
  --tertiary:#7D5260; --tertiary-c:#FFD8E4; --on-tertiary-c:#31111D;
  --error:#B3261C; --error-c:#F9DEDC; --on-error-c:#410E0B;
  --success:#2E7D32; --success-c:#D7F0D8;
  --warn:#8C5000; --warn-c:#FFDDB3;
  --surface:#FEF7FF; --surf-1:#F7F2FA; --surf-2:#F3EDF7; --surf-3:#ECE6F0; --surf-4:#E6E0E9;
  --on-surface:#1D1B20; --on-surface-v:#49454F; --outline:#79747E; --outline-v:#CAC4D0;
}
@page{ margin:14mm 12mm; }
*{ -webkit-print-color-adjust:exact; print-color-adjust:exact; box-sizing:border-box; }

html,body{
  background:var(--surface)!important; color:var(--on-surface)!important;
  font-family:'Roboto','Noto Sans Bengali','Hind Siliguri','Kalpurush',-apple-system,sans-serif!important;
  font-size:15.5px; line-height:1.75; margin:0!important; padding:0!important;
}
body{ padding:24px 18px 32px!important; max-width:900px; margin:0 auto!important; }

/* ===== Watermark (every page) ===== */
body::before{
  content:"SR7 Mods"; position:fixed; top:4px; right:10px;
  font-size:.7rem; font-weight:700; letter-spacing:1.5px;
  color:rgba(103,80,164,.35); background:transparent;
  border:1px solid rgba(103,80,164,.2); padding:1px 10px; border-radius:20px;
  pointer-events:none; user-select:none; z-index:9999;
}
body::after{
  content:"SR7 Mods"; position:fixed; top:50%; left:50%;
  transform:translate(-50%,-50%) rotate(-30deg);
  font-size:5.2rem; font-weight:900; letter-spacing:6px; white-space:nowrap;
  color:rgba(103,80,164,.06); pointer-events:none; user-select:none; z-index:9999;
}

/* ===== Typography ===== */
h1,h2,h3,h4,h5,h6{ font-weight:600!important; line-height:1.35; page-break-after:avoid; color:var(--on-surface)!important; }
h1{ font-size:2rem; margin:6px 0 20px; padding:16px 22px; background:var(--primary-c); color:var(--on-primary-c)!important; border-radius:28px; }
h2{ font-size:1.35rem; margin:30px 0 12px; color:var(--primary)!important; padding-bottom:6px; border-bottom:2px solid var(--primary-c); }
h3{ font-size:1.12rem; margin:22px 0 8px; color:var(--tertiary)!important; }
h4{ font-size:1rem; margin:18px 0 6px; color:var(--on-surface-v)!important; }
h5,h6{ font-size:.85rem; color:var(--outline)!important; text-transform:uppercase; letter-spacing:.8px; }
strong,b{ font-weight:700; }
em,i{ color:var(--on-surface-v); }

/* ===== Cards: p / ul / ol (filled tonal, cycling roles) ===== */
body > p, body > ul, body > ol{
  --bg:var(--surf-2); --bar:var(--primary);
  background:var(--bg)!important; border-radius:20px; border-left:5px solid var(--bar);
  padding:14px 20px!important; margin:0 0 14px!important;
  box-shadow:0 1px 2px rgba(0,0,0,.12), 0 1px 3px 1px rgba(0,0,0,.06);
  -webkit-box-decoration-break:clone; box-decoration-break:clone;
}
body > ul, body > ol{ padding-left:42px!important; }
body > p:nth-of-type(3n+2), body > ul:nth-of-type(3n+2), body > ol:nth-of-type(3n+2){ --bg:var(--secondary-c); --bar:#625B71; }
body > p:nth-of-type(3n+3), body > ul:nth-of-type(3n+3), body > ol:nth-of-type(3n+3){ --bg:var(--tertiary-c); --bar:var(--tertiary); }
li{ margin-bottom:5px; }
li::marker{ color:var(--primary); font-weight:700; }
input[type="checkbox"]{ accent-color:var(--primary); transform:scale(1.15); margin-right:8px; }

/* ===== Links / marks ===== */
a{ color:var(--primary)!important; text-decoration:none!important; font-weight:500; border-bottom:1px solid var(--outline-v); }
del,s{ color:var(--outline)!important; }
mark,span[style*="background-color"]{ background:var(--tertiary-c)!important; color:var(--on-tertiary-c)!important; padding:1px 8px; border-radius:8px; }
kbd{ background:var(--surf-3); border:1px solid var(--outline-v); border-bottom-width:2px; border-radius:6px; padding:1px 7px; font-size:.85em; }

/* ===== Blockquote = tonal container ===== */
blockquote{
  background:var(--secondary-c)!important; color:var(--on-secondary-c)!important;
  border:none!important; border-radius:20px; margin:16px 0!important; padding:14px 22px!important;
  position:relative; page-break-inside:avoid;
}
blockquote::before{ content:"❝"; position:absolute; top:-2px; left:8px; font-size:1.6rem; color:var(--primary); opacity:.5; }
blockquote p{ margin:4px 0; padding-left:14px; }

/* ===== Table = outlined card ===== */
table{
  width:100%!important; border-collapse:separate!important; border-spacing:0!important;
  background:var(--surf-1); border:1px solid var(--outline-v); border-radius:20px; overflow:hidden;
  margin:18px 0!important; font-size:.94em; page-break-inside:avoid;
}
th{ background:var(--primary-c)!important; color:var(--on-primary-c)!important; font-weight:600; text-align:left; padding:12px 16px!important; }
td{ padding:10px 16px!important; border-top:1px solid var(--outline-v)!important; vertical-align:top; color:var(--on-surface)!important; }
tr:nth-child(even) td{ background:var(--surf-2)!important; }

/* ===== Code ===== */
code{
  font-family:"JetBrains Mono","Roboto Mono",Consolas,monospace!important;
  background:var(--surf-4)!important; color:var(--primary)!important;
  border-radius:8px; padding:2px 7px; font-size:.88em; border:none!important;
}
pre{ background:#2B2930!important; border-radius:20px; padding:16px 20px!important; overflow-x:auto; margin:16px 0; page-break-inside:avoid; }
pre code{ background:transparent!important; color:#E6E0E9!important; padding:0!important; font-size:.85em; }

/* ===== Admonitions (Material banners) ===== */
.admonition,div.admonition{
  background:var(--primary-c)!important; color:var(--on-primary-c)!important; border:none!important;
  border-radius:20px; padding:14px 20px!important; margin:16px 0!important; page-break-inside:avoid;
}
.admonition-title{ font-weight:700!important; margin-bottom:6px!important; }
.admonition.warning{ background:var(--warn-c)!important; color:#2B1700!important; }
.admonition.danger,.admonition.error{ background:var(--error-c)!important; color:var(--on-error-c)!important; }
.admonition.success,.admonition.tip{ background:var(--success-c)!important; color:#0A2E0C!important; }

details{ background:var(--surf-2); border-radius:20px; padding:12px 18px; margin:14px 0; }
summary{ cursor:pointer; font-weight:600; color:var(--primary); outline:none; }

.katex-display,.mermaid{
  background:var(--surf-1)!important; border:1px solid var(--outline-v)!important; border-radius:20px;
  padding:14px!important; margin:16px 0!important; overflow-x:auto; text-align:center; page-break-inside:avoid;
}

/* ===== Media / hr / misc ===== */
img,video,iframe{ max-width:100%!important; height:auto!important; border-radius:20px; margin:12px 0; page-break-inside:avoid; box-shadow:0 1px 3px rgba(0,0,0,.2); }
audio{ width:100%; margin:12px 0; }
hr{ border:0!important; height:2px!important; background:var(--outline-v)!important; margin:28px 0!important; border-radius:2px; }
.footnotes,section.footnotes{ font-size:.85em; color:var(--on-surface-v); border-top:1px solid var(--outline-v); margin-top:30px; padding-top:10px; }
dt{ font-weight:700; margin-top:10px; }
dd{ margin-left:18px; color:var(--on-surface-v); }
</style>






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