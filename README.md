# ⏰ Cron Builder — Skill for Claude Code

A skill that turns plain language schedules into **cron expressions and ready-to-paste `crons.json` entries** for Claude Code scheduled tasks.

No more googling cron syntax. Just describe when you want something to run.

---

## What it does

**Input:** "Every Tuesday and Thursday at 7pm Berlin time"

**Output:**

Plain English confirmation:
> Runs every Tuesday and Thursday at 19:00 Berlin time (UTC+1/+2 with DST).

Cron expression:
```
0 19 * * 2,4
```

Ready-to-paste `crons.json` entry:
```json
{
  "id": "scrape-tue-thu-evening",
  "name": "Scrape — Tuesday & Thursday 7pm",
  "cron": "0 19 * * 2,4",
  "tz": "Europe/Berlin",
  "enabled": true
}
```

---

## Features

- ✅ Plain language → cron expression
- ✅ Explain any existing cron expression in plain English
- ✅ Timezone-aware (always asks if ambiguous)
- ✅ DST warnings for time-sensitive schedules
- ✅ `crons.json` entries — copy-paste ready
- ✅ Claude Code `ScheduleWakeup` format output
- ✅ Validates impossible expressions (e.g. Feb 31st)
- ✅ Warns about high-frequency jobs

---

## Install in Claude Code

### Option A — Project skill

```bash
mkdir -p .claude/skills/cron-builder
curl -o .claude/skills/cron-builder/SKILL.md \
  https://raw.githubusercontent.com/MediaAI-AT/cron-skill/main/skill/SKILL.md
```

Claude Code auto-detects the skill. Trigger it by mentioning scheduling, crons, or recurring tasks.

### Option B — Global skill (all projects)

```bash
# Windows
mkdir -p "$env:APPDATA\Claude\skills\cron-builder"
curl -o "$env:APPDATA\Claude\skills\cron-builder\SKILL.md" `
  https://raw.githubusercontent.com/MediaAI-AT/cron-skill/main/skill/SKILL.md

# Mac / Linux
mkdir -p ~/.claude/skills/cron-builder
curl -o ~/.claude/skills/cron-builder/SKILL.md \
  https://raw.githubusercontent.com/MediaAI-AT/cron-skill/main/skill/SKILL.md
```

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
| `0 9 * * 1-5` | Weekdays at 9:00 |
| `*/15 * * * *` | Every 15 minutes |
| `0 0 1 * *` | 1st of month at midnight |
| `30 8 * * 1` | Every Monday at 8:30 |
| `0 */2 * * *` | Every 2 hours |
| `0 9,18 * * *` | 9am and 6pm daily |

---

## Works best with

- **[CineFlow Studio Standalone](https://github.com/MediaAI-AT/cineflow-studio-standalone)** — schedule recurring video production runs

---

## Repo structure

```
cron-skill/
├── skill/
│   └── SKILL.md         ← Claude Code version (auto-triggers on scheduling requests)
└── README.md
```

---

Built by [Media AI](https://github.com/MediaAI-AT) · Free to use
