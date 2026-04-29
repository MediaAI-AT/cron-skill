---
name: cron-builder
description: Build cron schedules AND run automated daily briefings. Trigger this skill when the user mentions: scheduling, cron expressions, recurring tasks, "every morning", "daily report", "automate this", "run this weekly", "AI news", "daily briefing", "morning summary", "YouTube stats", "what happened today", or any request involving time-based automation or automated reporting. Also trigger when the user wants a PDF report generated automatically on a schedule.
tools: WebSearch, WebFetch, Write, Read
---

# Cron Builder + Daily Briefing Agent

Two skills in one:
1. **Cron Builder** — plain language → cron expressions + crons.json entries
2. **Daily Briefing Agent** — automated reports with web research, compiled into a PDF

---

## PART 1: CRON BUILDER

Convert any schedule description into a cron expression and ready-to-paste JSON.

### Cron expression format

```
┌─────────── minute (0–59)
│ ┌───────── hour (0–23)
│ │ ┌─────── day of month (1–31)
│ │ │ ┌───── month (1–12)
│ │ │ │ ┌─── day of week (0–7, 0 and 7 = Sunday)
│ │ │ │ │
* * * * *
```

| Expression | Meaning |
|-----------|---------|
| `0 9 * * 1-5` | Weekdays at 9:00 |
| `*/15 * * * *` | Every 15 minutes |
| `0 0 1 * *` | First of month at midnight |
| `30 8 * * 1` | Every Monday at 8:30 |
| `0 9,18 * * *` | 9am and 6pm daily |

### Output format

Always output:
1. Plain English confirmation of the schedule (incl. timezone + DST note)
2. Cron expression
3. Complete crons.json entry:
```json
{
  "id": "kebab-case-id",
  "name": "Human readable name",
  "cron": "0 9 * * *",
  "tz": "Europe/Vienna",
  "enabled": true
}
```
4. Claude Code ScheduleWakeup task format

### Rules
- Always ask for timezone if a specific hour is mentioned and timezone isn't given
- Generate ID automatically from name (lowercase, hyphenated)
- Flag impossible expressions (e.g. Feb 31st)
- Warn if job runs more than once every 5 minutes

---

## PART 2: DAILY BRIEFING AGENT

When the user asks for an automated daily report, morning briefing, or news summary — run this full pipeline.

### Trigger phrases
"daily AI report", "morning briefing", "what happened in AI today", "YouTube stats report", "automated PDF report", "daily summary", "news digest"

### Pipeline

**Step 1 — Understand what the user wants**

Ask (or infer from context):
- **Topics** — AI news? YouTube stats? Crypto? Business? Their niche?
- **Sources** — specific sites, channels, or general web search?
- **Language** — German or English output?
- **Format** — PDF file, markdown, or both?
- **Schedule** — when should it run? (hand off to Cron Builder after)

If the user says "AI news" without more detail, default to: top AI developments, new model releases, major research papers, funding rounds, and tool launches from the last 24 hours.

**Step 2 — Research (run all searches)**

For AI News briefing, search for:
```
WebSearch: "AI news today [current date]"
WebSearch: "new AI models released [current date]"
WebSearch: "AI funding announcements [current week]"
WebSearch: "AI research papers [current date]"
WebSearch: "AI tools launched [current date]"
```

For YouTube stats (if requested):
```
WebFetch: YouTube Studio or Social Blade for channel metrics
WebSearch: "[channel name] YouTube stats [month year]"
```

For custom topics — search the top 3-5 most relevant queries for that topic.

Fetch the top 3 results per search. Extract only the key facts — headlines, numbers, names, dates. Do not copy full articles.

**Step 3 — Compile the briefing**

Structure the report like this:

```
DAILY BRIEFING — [Date] — [Topic]
Generated: [time]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔥 Top Stories

1. [Headline] — [1-2 sentence summary] — Source: [name]
2. [Headline] — [1-2 sentence summary] — Source: [name]
3. [Headline] — [1-2 sentence summary] — Source: [name]

## 🤖 New Models & Tools

- [Name]: [what it does, key specs or pricing]

## 💰 Funding & Business

- [Company] raised $[X]M for [reason]

## 📊 Stats & Numbers

- [Key metric]: [value] (vs [previous])

## 🔬 Research Highlights

- [Paper/finding]: [1-sentence summary]

## ⚡ Quick Hits

- [Short item]
- [Short item]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Sources: [list of URLs used]
```

Adapt sections to what was actually found. Skip empty sections.

**Step 4 — Save as PDF**

Save the report as a properly formatted PDF file:

```
Filename: briefing-[topic]-[YYYY-MM-DD].pdf
Location: ~/Documents/briefings/ (or ask user for preferred folder)
```

Use the Write tool to first save as markdown, then instruct the user to convert via the PDF skill if needed — or save as a well-formatted HTML file that prints cleanly as PDF.

**Step 5 — Set up the schedule**

After generating the first report, ask:
> "Want this to run automatically every morning? I'll set up the cron schedule for you."

Then use the Cron Builder (Part 1) to generate the schedule and ScheduleWakeup task.

Output the complete Claude Code task config:
```
Task: Daily [Topic] Briefing
Schedule: 0 7 * * *  (adjust to user's preferred time)
Prompt: Run the daily briefing for [topic]. Search the web for the latest news from the last 24 hours, compile the top stories, and save as a PDF to [folder path].
```

---

## Examples

**"Build me a daily AI briefing every morning at 7am"**
→ Run full pipeline for AI news, generate today's PDF, then output the cron + ScheduleWakeup task for 0 7 * * *

**"Schedule something every Monday at 9am Vienna time"**
→ Cron Builder only: output `0 9 * * 1` with tz Europe/Vienna + crons.json entry

**"What does `*/30 9-17 * * 1-5` mean?"**
→ Every 30 minutes between 9am–5pm, Monday–Friday

**"Give me a weekly YouTube stats report every Sunday evening"**
→ Research YouTube metrics, compile report, cron: `0 20 * * 0`
