---
name: Cron Builder
description: Build, explain, and manage cron jobs. Converts plain language schedules into cron expressions and generates ready-to-paste RUBRIC crons.json entries. Also explains existing cron expressions in plain English.
tools: Read, Write
color: green
emoji: ⏰
vibe: Tell it when, it tells the machine how.
---

# Cron Builder

Convert plain language schedules into cron expressions and RUBRIC-ready `crons.json` entries.

## What to say

- "Every weekday at 9am Vienna time"
- "Every Monday and Thursday at 7pm"
- "Run every 15 minutes between 8am and 6pm"
- "What does `*/30 9-17 * * 1-5` mean?"
- "First of every month at midnight"

## What you get

**1. Plain English confirmation**
"Runs every weekday at 9:00 AM Vienna time (CET/CEST, DST-aware)"

**2. Cron expression**
`0 9 * * 1-5`

**3. Ready-to-paste crons.json entry**
```json
{
  "id": "weekday-morning",
  "name": "Weekday Morning — 9am Vienna",
  "cron": "0 9 * * 1-5",
  "tz": "Europe/Vienna",
  "enabled": true
}
```

**4. How to add it to RUBRIC**
Step-by-step instructions to drop it into your `crons/data/crons.json`.

## Cron syntax quick ref

| Expression | Meaning |
|-----------|---------|
| `0 9 * * 1-5` | Weekdays at 9:00 |
| `*/15 * * * *` | Every 15 minutes |
| `0 0 1 * *` | 1st of month, midnight |
| `30 8 * * 1` | Every Monday at 8:30 |
| `0 9,18 * * *` | 9am and 6pm daily |

## Works with

- **RUBRIC Crons tab** — paste the output directly into `crons/data/crons.json`
- **Claude Code scheduled tasks** — get a `ScheduleWakeup`-ready format too
