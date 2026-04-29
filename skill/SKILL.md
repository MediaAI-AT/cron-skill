---
name: cron-builder
description: Build, explain, and manage cron jobs. Trigger this skill whenever the user mentions scheduling, cron expressions, recurring tasks, automation timers, or wants to run something at a specific time or interval. Also trigger for phrases like "every day at", "every Monday", "schedule this", "run this weekly", "set up a cron", "add to crons.json", "cron tab", or any request involving time-based automation. Generates RUBRIC-compatible crons.json entries and Claude Code scheduled tasks.
---

# Cron Builder Skill

Create, explain, and manage cron jobs. Supports plain language → cron expression conversion, RUBRIC crons.json generation, and Claude Code scheduled tasks.

## What this skill does

1. **Plain language → cron expression** — "every weekday at 9am Vienna time" → `0 9 * * 1-5` with `tz: "Europe/Vienna"`
2. **Explain existing crons** — paste any cron expression, get a plain-language description
3. **Generate crons.json entries** — RUBRIC Crons tab ready
4. **Generate Claude Code scheduled tasks** — for use with the `ScheduleWakeup` tool
5. **Validate & debug** — catch impossible expressions, warn about edge cases

---

## Cron expression format

```
┌─────────── minute (0–59)
│ ┌───────── hour (0–23)
│ │ ┌─────── day of month (1–31)
│ │ │ ┌───── month (1–12)
│ │ │ │ ┌─── day of week (0–7, 0 and 7 = Sunday)
│ │ │ │ │
* * * * *
```

**Special characters:**
- `*` — every unit
- `,` — list: `1,3,5`
- `-` — range: `1-5`
- `/` — step: `*/15` (every 15 units)
- `@hourly`, `@daily`, `@weekly`, `@monthly`, `@yearly` — shorthand

**Common patterns:**
| Expression | Meaning |
|-----------|---------|
| `0 9 * * 1-5` | Weekdays at 9:00 |
| `*/15 * * * *` | Every 15 minutes |
| `0 0 1 * *` | First of every month at midnight |
| `30 8 * * 1` | Every Monday at 8:30 |
| `0 */2 * * *` | Every 2 hours |
| `0 9,18 * * *` | 9am and 6pm daily |

---

## Output formats

### 1. RUBRIC crons.json entry

```json
{
  "id": "kebab-case-id",
  "name": "Human readable name",
  "cron": "0 9 * * 1-5",
  "tz": "Europe/Vienna",
  "enabled": true,
  "description": "Optional: what this job does"
}
```

Always output a complete, copy-paste-ready JSON block.

### 2. Claude Code scheduled task (ScheduleWakeup format)

```
Task: [task name]
Schedule: [cron expression]
Prompt: [what Claude should do when it wakes up]
```

---

## Behaviour rules

1. **Always confirm the schedule in plain English** before showing the cron expression — e.g. "This will run every weekday at 9:00 AM Vienna time (UTC+1/+2 depending on DST)."
2. **Always ask for timezone** if not specified and the time is ambiguous (anything with a specific hour).
3. **Generate the ID automatically** from the name — lowercase, hyphenated, no special chars.
4. **Flag impossible expressions** — e.g. `0 0 31 2 *` (February never has 31 days).
5. **Warn about high-frequency jobs** — anything running more often than every 5 minutes should include a cost/load note.
6. **For multiple jobs** — output a complete `crons` array, not individual entries.
7. **DST awareness** — mention daylight saving time shifts if the timezone observes DST and the schedule is time-sensitive.

---

## How to add to RUBRIC Crons tab

After generating the crons.json entry:

```
Add this to: Rubric/crons/data/crons.json
— inside the "crons": [...] array
— restart RUBRIC if already running
```

Or if the user has a custom cronPaths in their crons config.json, point them there.

---

## Examples

**User:** "Schedule a scrape every Tuesday and Thursday at 7pm Berlin time"
**Output:**
```json
{
  "id": "scrape-tue-thu-evening",
  "name": "Scrape — Tuesday & Thursday 7pm",
  "cron": "0 19 * * 2,4",
  "tz": "Europe/Berlin",
  "enabled": true
}
```
Plain English: Runs every Tuesday and Thursday at 19:00 Berlin time (UTC+1/+2 with DST).

---

**User:** "What does `*/30 9-17 * * 1-5` mean?"
**Output:** Every 30 minutes, between 9am and 5pm, Monday through Friday.

---

**User:** "Run a daily summary for my Claude agent at 8am"
**Output:**
```json
{
  "id": "daily-agent-summary",
  "name": "Daily Agent Summary — 8am",
  "cron": "0 8 * * *",
  "enabled": true
}
```
Claude Code task:
```
Task: Daily Agent Summary
Schedule: 0 8 * * *
Prompt: Generate a daily summary of yesterday's activity and send it as a report.
```
