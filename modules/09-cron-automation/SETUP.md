# Module 09: Cron Automation - Scheduled Tasks & Maintenance

**Version:** 1.0.0
**Dependencies:** none

Note: on current OpenClaw builds, native `openclaw cron` registration works and should be preferred over leaving this module as `crons.json` only.
**Description:** Sets up a comprehensive cron automation system with morning briefings, evening summaries, weekly reviews, system maintenance, and backup triggers. Includes a natural-language cron management skill.

---

## PRE-CHECK

Before installing this module, verify the following:

1. OpenClaw is running and responsive via Telegram
2. `~/.openclaw/workspace/` exists
3. `~/.openclaw/workspace/HEARTBEAT.md` exists
4. `~/.openclaw/workspace/skills/` directory exists (create with `mkdir -p` if not)
5. Confirm OpenClaw's cron system is available by listing existing crons (if any)
6. `python3` is available on the system

If any check fails, report it to the user and ask how to proceed before continuing.

---

## INSTALLATION STEPS

### Step 1: Create the cron management skill directory

```bash
mkdir -p ~/.openclaw/workspace/skills/cron-manager
```

### Step 2: Create the Cron Manager skill

Write the following to `~/.openclaw/workspace/skills/cron-manager/SKILL.md`:

```markdown
---
name: cron-manager
description: >
  Manages scheduled cron jobs via natural language. Create, list, edit,
  delete, enable, and disable cron jobs. Triggers: "list crons",
  "schedule", "create a cron", "disable cron", "change schedule".
version: 1.0.0
---

# Cron Manager

You are a cron job management skill. You help the user create, list, edit, and delete scheduled tasks (cron jobs) using natural language.

## How Cron Jobs Work

OpenClaw cron jobs are defined in `~/.openclaw/workspace/crons.json`. Each cron entry has:
- `id`: unique string identifier
- `name`: human-readable name
- `schedule`: cron expression (e.g., "0 8 * * *" for daily at 8 AM)
- `enabled`: boolean
- `prompt`: the prompt OpenClaw will execute when the cron fires
- `output`: where to send results ("telegram", "file", or "both")
- `output_file`: (optional) file path if output includes "file"
- `description`: what this cron does
- `created_at`: ISO timestamp
- `updated_at`: ISO timestamp

## Commands You Handle

### List crons
When the user says "list crons", "show crons", "what's scheduled", or similar:
- Read `~/.openclaw/workspace/crons.json`
- Display each cron in a clean format: name, schedule (human-readable), enabled/disabled, description
- Show next estimated run time if possible

### Create cron
When the user says "create a cron for...", "schedule...", "every day at...", or similar:
- Parse the natural language into a cron schedule
- Ask for confirmation before writing
- Add the entry to `crons.json`
- Confirm creation with the details

### Edit cron
When the user says "change the morning briefing to 7 AM", "disable the weekly review", or similar:
- Find the matching cron by name or ID
- Update the specified fields
- Save to `crons.json`
- Confirm the change

### Delete cron
When the user says "delete the...", "remove the...", or similar:
- Find the matching cron
- Ask for confirmation
- Remove from `crons.json`
- Confirm deletion

### Enable/Disable
When the user says "pause", "disable", "enable", "resume" a cron:
- Toggle the `enabled` field
- Save and confirm

## Schedule Reference
- "every day at 8 AM" → "0 8 * * *"
- "every hour" → "0 * * * *"
- "every Sunday at 10 AM" → "0 10 * * 0"
- "every weekday at 9 AM" → "0 9 * * 1-5"
- "every 6 hours" → "0 */6 * * *"
- "first of every month" → "0 9 1 * *"

## Important
- Always validate cron expressions before saving
- Always show the user what will change before writing
- Keep `crons.json` well-formatted (pretty-printed JSON)
- After any modification, re-read the file to confirm the write succeeded
```

### Step 3: Create the crons.json configuration

Write the following to `~/.openclaw/workspace/crons.json`:

```json
{
  "schema_version": "1.0.0",
  "timezone": "auto",
  "crons": [
    {
      "id": "morning-briefing",
      "name": "Morning Briefing",
      "schedule": "0 8 * * *",
      "enabled": true,
      "prompt": "Generate my morning briefing. Include: 1) Current weather for my location, 2) Today's calendar events (check calendar if available), 3) Top 3-5 news headlines relevant to my interests, 4) Pending tasks and reminders from MEMORY.md, 5) Any system alerts from the last 12 hours. Format it cleanly and send via Telegram.",
      "output": "telegram",
      "description": "Daily morning briefing with weather, calendar, news, and tasks",
      "created_at": null,
      "updated_at": null
    },
    {
      "id": "evening-summary",
      "name": "Evening Summary",
      "schedule": "0 21 * * *",
      "enabled": true,
      "prompt": "Generate my evening summary. Include: 1) What was accomplished today (check conversation logs and any completed tasks), 2) Pending items that need attention tomorrow, 3) System health snapshot (disk space, service status, any errors), 4) Any interesting items saved or noted during the day. Keep it concise and actionable. Send via Telegram.",
      "output": "telegram",
      "description": "Daily evening summary of accomplishments and pending items",
      "created_at": null,
      "updated_at": null
    },
    {
      "id": "weekly-review",
      "name": "Weekly Review",
      "schedule": "0 10 * * 0",
      "enabled": true,
      "prompt": "Generate my weekly review. Include: 1) This week's key achievements and completed tasks, 2) Skills usage statistics (which skills were invoked most, any errors), 3) Memory system health (MEMORY.md size, vector DB stats if available, daily notes count), 4) System health trends over the week, 5) Recommendations for the coming week (suggested optimizations, overdue items, skills to try). Format as a structured report and send via Telegram.",
      "output": "telegram",
      "description": "Weekly review with achievements, stats, and recommendations",
      "created_at": null,
      "updated_at": null
    },
    {
      "id": "system-maintenance",
      "name": "System Maintenance",
      "schedule": "0 3 * * *",
      "enabled": true,
      "prompt": "Run system maintenance tasks silently: 1) Clean temp files older than 7 days from ~/.openclaw/workspace/tmp/ if it exists, 2) Rotate log files - compress logs older than 7 days in ~/.openclaw/workspace/logs/, delete compressed logs older than 30 days, 3) Check disk space - alert via Telegram if any partition is above 85% usage, 4) Verify OpenClaw process is running, 5) Check that HEARTBEAT.md is under 50KB (warn if larger). Only send a Telegram message if there are warnings or errors. Log results to ~/.openclaw/workspace/logs/maintenance.log.",
      "output": "both",
      "output_file": "~/.openclaw/workspace/logs/maintenance.log",
      "description": "Nightly system maintenance: temp cleanup, log rotation, health checks",
      "created_at": null,
      "updated_at": null
    },
    {
      "id": "backup-trigger",
      "name": "Backup Trigger",
      "schedule": "0 4 * * *",
      "enabled": false,
      "prompt": "Trigger the daily workspace backup. Run the backup script at ~/.openclaw/workspace/skills/backup/scripts/backup.sh if it exists. Log results to ~/.openclaw/workspace/logs/backup.log. Send a Telegram notification only if the backup fails.",
      "output": "both",
      "output_file": "~/.openclaw/workspace/logs/backup.log",
      "description": "Daily workspace backup trigger (enable after module 13 is installed)",
      "created_at": null,
      "updated_at": null
    }
  ]
}
```

### Step 4: Create the logs directory

```bash
mkdir -p ~/.openclaw/workspace/logs
```

### Step 5: Set timestamps in crons.json

Read back `~/.openclaw/workspace/crons.json` and update all `created_at` and `updated_at` fields to the current ISO timestamp. Save the file.

### Step 6: Add HEARTBEAT.md section for cron awareness

Read `~/.openclaw/workspace/HEARTBEAT.md`. Append the following section (do not remove existing content):

```markdown

## CRON AUTOMATION
You have scheduled cron jobs configured in `~/.openclaw/workspace/crons.json`. Key schedules:
- Morning Briefing: daily at 8:00 AM
- Evening Summary: daily at 9:00 PM
- Weekly Review: Sundays at 10:00 AM
- System Maintenance: daily at 3:00 AM
- Backup Trigger: daily at 4:00 AM (enable after backup module is installed)

To manage crons, use the cron-manager skill. Users can say things like:
- "list my crons"
- "change morning briefing to 7:30 AM"
- "disable the weekly review"
- "create a new cron that checks my email every 2 hours"

Cron configuration file: `~/.openclaw/workspace/crons.json`
```

### Step 7: Register the cron jobs with OpenClaw

For each enabled cron in `crons.json`, register it with OpenClaw's cron system using the appropriate method (OpenClaw CLI or API). If OpenClaw does not yet have a built-in cron runner, note this to the user and explain that the crons.json serves as the configuration that a cron runner (system crontab or OpenClaw's scheduler) will read from.

### Step 8: Update setup state

Read `~/.openclaw/workspace/setup_state.json`. Update the `09-cron-automation` entry:
- Set `status` to `installed`
- Set `version` to `1.0.0`
- Set `installed_at` to current ISO timestamp
- Set `updated_at` to current ISO timestamp
- Clear `errors` array

Save the file.

---

## POST-CHECK

After installation, verify the following:

1. `~/.openclaw/workspace/skills/cron-manager/SKILL.md` exists and is readable
2. `~/.openclaw/workspace/crons.json` exists and is valid JSON
3. `crons.json` contains exactly 5 cron entries (morning-briefing, evening-summary, weekly-review, system-maintenance, backup-trigger)
4. All `created_at` and `updated_at` timestamps are set (not null)
5. `~/.openclaw/workspace/logs/` directory exists
6. HEARTBEAT.md contains the "CRON AUTOMATION" section
7. `setup_state.json` shows `09-cron-automation` as `installed` with version `1.0.0`

Report results to the user:
```
Module 09: Cron Automation - Installation Complete

Installed:
  - Cron Manager skill (skills/cron-manager/SKILL.md)
  - Cron configuration (crons.json) with 5 pre-configured jobs
  - HEARTBEAT.md updated with cron awareness

Cron Jobs Configured:
  - Morning Briefing: daily at 8:00 AM [enabled]
  - Evening Summary: daily at 9:00 PM [enabled]
  - Weekly Review: Sundays at 10:00 AM [enabled]
  - System Maintenance: daily at 3:00 AM [enabled]
  - Backup Trigger: daily at 4:00 AM [disabled - enable after module 13]

Tip: Say "list my crons" to see all scheduled tasks, or
"change morning briefing to 7:30 AM" to customize schedules.
```

---

## ROLLBACK

To completely remove this module:

1. Delete the cron manager skill:
   ```bash
   rm -rf ~/.openclaw/workspace/skills/cron-manager
   ```

2. Delete the crons configuration:
   ```bash
   rm -f ~/.openclaw/workspace/crons.json
   ```

3. Remove the "CRON AUTOMATION" section from `~/.openclaw/workspace/HEARTBEAT.md` (everything between `## CRON AUTOMATION` and the next `##` heading or end of file)

4. Unregister any cron jobs that were registered with the system or OpenClaw's scheduler

5. Update `~/.openclaw/workspace/setup_state.json`:
   - Set `09-cron-automation` status to `not_installed`
   - Set version to `null`

6. Optionally remove log files:
   ```bash
   rm -f ~/.openclaw/workspace/logs/maintenance.log
   rm -f ~/.openclaw/workspace/logs/backup.log
   ```
