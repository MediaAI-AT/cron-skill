# ⏰ Cron Builder + Daily Briefing Agent — Skill for Claude Code

Two skills in one:

1. **Cron Builder** — turns plain language into cron expressions + ready-to-paste `crons.json` entries
2. **Daily Briefing Agent** — searches the web, compiles the top stories, and saves a PDF report automatically on a schedule

---

## What it does

### Cron Builder

**Input:** "Every Tuesday and Thursday at 7pm Berlin time"

**Output:**
- ✅ Plain English confirmation (incl. DST note)
- ✅ Cron expression: `0 19 * * 2,4`
- ✅ Ready-to-paste `crons.json` entry
- ✅ Claude Code `ScheduleWakeup` task format

---

### Daily Briefing Agent

**Input:** "Give me a daily AI news report every morning at 7am"

**What happens:**
1. Searches the web for the latest AI news, model releases, funding, research papers, and tool launches from the last 24 hours
2. Compiles everything into a structured briefing
3. Saves it as a PDF file to your Documents folder
4. Sets up the cron schedule so it runs automatically every morning

**Example output (PDF):**
```
DAILY BRIEFING — 2026-04-29 — AI News
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔥 Top Stories
1. OpenAI releases GPT-5 with multimodal reasoning...
2. Google DeepMind announces Gemini 3 Ultra...

🤖 New Models & Tools
- Mistral Large 3: open-weights, 70B params, MIT license

💰 Funding & Business
- Anthropic raises $3B Series E at $18B valuation

📊 Stats & Numbers
- AI job postings up 34% vs last month

🔬 Research Highlights
- Stanford paper: LLMs can now self-correct reasoning errors...
```

**Supported report types:**
- 🤖 AI News (default)
- 📺 YouTube channel stats
- 📈 Any custom topic or niche

---

## Install

### Option A — Project skill

```bash
mkdir -p .claude/skills/cron-builder
curl -o .claude/skills/cron-builder/SKILL.md \
  https://raw.githubusercontent.com/MediaAI-AT/cron-skill/main/skill/SKILL.md
```

### Option B — Global skill (all projects)

```bash
# Mac / Linux
mkdir -p ~/.claude/skills/cron-builder
curl -o ~/.claude/skills/cron-builder/SKILL.md \
  https://raw.githubusercontent.com/MediaAI-AT/cron-skill/main/skill/SKILL.md
```

```powershell
# Windows (PowerShell)
mkdir -p "$env:APPDATA\Claude\skills\cron-builder"
curl -o "$env:APPDATA\Claude\skills\cron-builder\SKILL.md" `
  https://raw.githubusercontent.com/MediaAI-AT/cron-skill/main/skill/SKILL.md
```

Restart Claude Code after installing. No Cowork needed.

---

## How to use

Just describe what you want in plain language:

| You say | Skill does |
|---------|-----------|
| "Daily AI briefing at 7am" | Full pipeline: research → PDF → cron setup |
| "Every Monday at 9am Vienna time" | Cron expression + crons.json entry |
| "Weekly YouTube stats report on Sundays" | Research → PDF → Sunday cron |
| "What does `*/30 9-17 * * 1-5` mean?" | Plain English explanation |

---

## Cron syntax reference

```
┌─────────── minute (0–59)
│ ┌───────── hour (0–23)
│ │ ┌─────── day of month (1–31)
│ │ │ ┌───── month (1–12)
│ │ │ │ ┌─── day of week (0–7, 0&7=Sunday)
│ │ │ │ │
* * * * *
```

| Expression | Meaning |
|-----------|---------|
| `0 7 * * *` | Every day at 7:00 |
| `0 9 * * 1-5` | Weekdays at 9:00 |
| `*/15 * * * *` | Every 15 minutes |
| `0 0 1 * *` | 1st of month at midnight |
| `0 20 * * 0` | Every Sunday at 8pm |

---

## Repo structure

```
cron-skill/
├── skill/
│   └── SKILL.md    ← install this into Claude Code
└── README.md
```

---

Built by [Media AI](https://github.com/MediaAI-AT) · Free to use
