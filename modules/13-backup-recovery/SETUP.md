# Module 13: Backup & Recovery - Automated Backups and Disaster Recovery

**Version:** 1.0.0
**Dependencies:** 09-cron-automation
**Description:** Protects your OpenClaw setup with automated backups, incremental snapshots, backup rotation, and full/selective recovery. Includes export/import for portability and migration.

---

## PRE-CHECK

Before installing this module, verify the following:

1. OpenClaw is running and responsive via Telegram
2. `~/.openclaw/workspace/` exists
3. `~/.openclaw/workspace/HEARTBEAT.md` exists
4. Module `09-cron-automation` is installed (check `setup_state.json`)
5. `~/.openclaw/workspace/crons.json` exists and is valid
6. `tar` and `gzip` are available on the system
7. Sufficient disk space for backups (at least 1 GB free recommended)

If module 09 is not installed, stop and inform the user: "Module 13 (Backup & Recovery) requires Module 09 (Cron Automation). Install module 09 first."

---

## INSTALLATION STEPS

### Step 1: Create directory structure

```bash
mkdir -p ~/.openclaw/backups/daily
mkdir -p ~/.openclaw/backups/weekly
mkdir -p ~/.openclaw/backups/monthly
mkdir -p ~/.openclaw/backups/exports
mkdir -p ~/.openclaw/workspace/skills/backup/scripts
mkdir -p ~/.openclaw/workspace/logs
```

### Step 2: Create the backup script

Write the following to `~/.openclaw/workspace/skills/backup/scripts/backup.sh`:

```bash
#!/usr/bin/env bash
#
# OpenClaw Workspace Backup Script
# Usage: backup.sh [full|incremental] [daily|weekly|monthly]
#
# Examples:
#   backup.sh full daily       # Full daily backup
#   backup.sh incremental daily # Incremental daily backup (only changed files)
#   backup.sh full weekly      # Full weekly backup
#

set -euo pipefail

WORKSPACE="$HOME/.openclaw/workspace"
BACKUP_BASE="$HOME/.openclaw/backups"
LOG_FILE="$WORKSPACE/logs/backup.log"
TIMESTAMP=$(date +"%Y-%m-%d_%H-%M-%S")
DATE_TODAY=$(date +"%Y-%m-%d")

# Defaults
BACKUP_TYPE="${1:-incremental}"
BACKUP_TIER="${2:-daily}"
BACKUP_DIR="$BACKUP_BASE/$BACKUP_TIER"

# Rotation settings
DAILY_KEEP=7
WEEKLY_KEEP=4
MONTHLY_KEEP=3

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE"
}

# Ensure backup directory exists
mkdir -p "$BACKUP_DIR"
mkdir -p "$(dirname "$LOG_FILE")"

log "=== Backup started: type=$BACKUP_TYPE tier=$BACKUP_TIER ==="

# Verify workspace exists
if [ ! -d "$WORKSPACE" ]; then
    log "ERROR: Workspace not found at $WORKSPACE"
    exit 1
fi

# Calculate workspace size
WORKSPACE_SIZE=$(du -sh "$WORKSPACE" 2>/dev/null | cut -f1)
log "Workspace size: $WORKSPACE_SIZE"

# Check available disk space
AVAILABLE_SPACE=$(df -h "$BACKUP_BASE" | tail -1 | awk '{print $4}')
log "Available disk space: $AVAILABLE_SPACE"

# Define what to back up
INCLUDE_PATHS=(
    "skills/"
    "memory/"
    "templates/"
    "security/"
    "users/"
    "data/"
    "HEARTBEAT.md"
    "MEMORY.md"
    "AGENTS.md"
    "setup_state.json"
    "crons.json"
)

# Define what to exclude
EXCLUDE_PATTERNS=(
    "*.pyc"
    "__pycache__/"
    ".DS_Store"
    "tmp/"
    "logs/"
    "*.tmp"
    "*.swp"
)

# Build tar exclude args
EXCLUDE_ARGS=""
for pattern in "${EXCLUDE_PATTERNS[@]}"; do
    EXCLUDE_ARGS="$EXCLUDE_ARGS --exclude=$pattern"
done

# Build tar include args (only existing paths)
INCLUDE_ARGS=""
for path in "${INCLUDE_PATHS[@]}"; do
    if [ -e "$WORKSPACE/$path" ]; then
        INCLUDE_ARGS="$INCLUDE_ARGS $path"
    fi
done

if [ -z "$INCLUDE_ARGS" ]; then
    log "WARNING: No files to back up. Is the workspace empty?"
    exit 1
fi

BACKUP_FILE="$BACKUP_DIR/openclaw-backup-${BACKUP_TIER}-${TIMESTAMP}.tar.gz"

if [ "$BACKUP_TYPE" = "full" ]; then
    # Full backup
    log "Creating full backup..."
    cd "$WORKSPACE"
    eval tar czf "$BACKUP_FILE" $EXCLUDE_ARGS $INCLUDE_ARGS
    log "Full backup created: $BACKUP_FILE"

elif [ "$BACKUP_TYPE" = "incremental" ]; then
    # Incremental backup - only files changed since last backup
    SNAPSHOT_FILE="$BACKUP_DIR/.snapshot-${BACKUP_TIER}"

    if [ -f "$SNAPSHOT_FILE" ]; then
        LAST_BACKUP=$(cat "$SNAPSHOT_FILE")
        log "Incremental backup since: $LAST_BACKUP"
        cd "$WORKSPACE"

        # Find files modified since last backup
        CHANGED_FILES=$(find $INCLUDE_ARGS -newer "$SNAPSHOT_FILE" -type f 2>/dev/null || true)

        if [ -z "$CHANGED_FILES" ]; then
            log "No files changed since last backup. Skipping."
            echo "$TIMESTAMP" > "$SNAPSHOT_FILE"
            exit 0
        fi

        # Create incremental backup of changed files only
        echo "$CHANGED_FILES" | eval tar czf "$BACKUP_FILE" $EXCLUDE_ARGS -T -
        log "Incremental backup created with $(echo "$CHANGED_FILES" | wc -l | tr -d ' ') changed files"
    else
        # No previous snapshot, do a full backup
        log "No previous snapshot found. Performing full backup instead."
        cd "$WORKSPACE"
        eval tar czf "$BACKUP_FILE" $EXCLUDE_ARGS $INCLUDE_ARGS
        log "Full backup created (first run): $BACKUP_FILE"
    fi

    # Update snapshot timestamp
    echo "$TIMESTAMP" > "$SNAPSHOT_FILE"
else
    log "ERROR: Unknown backup type: $BACKUP_TYPE. Use 'full' or 'incremental'."
    exit 1
fi

# Report backup size
BACKUP_SIZE=$(du -sh "$BACKUP_FILE" 2>/dev/null | cut -f1)
log "Backup size: $BACKUP_SIZE"

# Backup rotation
log "Running backup rotation..."

rotate_backups() {
    local dir=$1
    local keep=$2
    local tier_name=$3

    local count=$(find "$dir" -name "openclaw-backup-${tier_name}-*.tar.gz" -type f | wc -l | tr -d ' ')

    if [ "$count" -gt "$keep" ]; then
        local to_delete=$((count - keep))
        log "Rotating $tier_name backups: keeping $keep, removing $to_delete"
        find "$dir" -name "openclaw-backup-${tier_name}-*.tar.gz" -type f | sort | head -n "$to_delete" | while read f; do
            log "Removing old backup: $(basename "$f")"
            rm -f "$f"
        done
    else
        log "$tier_name backups: $count of $keep max (no rotation needed)"
    fi
}

rotate_backups "$BACKUP_BASE/daily" "$DAILY_KEEP" "daily"
rotate_backups "$BACKUP_BASE/weekly" "$WEEKLY_KEEP" "weekly"
rotate_backups "$BACKUP_BASE/monthly" "$MONTHLY_KEEP" "monthly"

log "=== Backup completed successfully ==="

# Create a latest-backup reference
echo "{\"file\": \"$BACKUP_FILE\", \"type\": \"$BACKUP_TYPE\", \"tier\": \"$BACKUP_TIER\", \"timestamp\": \"$TIMESTAMP\", \"size\": \"$BACKUP_SIZE\"}" > "$BACKUP_BASE/latest.json"

exit 0
```

Make the script executable:
```bash
chmod +x ~/.openclaw/workspace/skills/backup/scripts/backup.sh
```

### Step 3: Create the restore script

Write the following to `~/.openclaw/workspace/skills/backup/scripts/restore.sh`:

```bash
#!/usr/bin/env bash
#
# OpenClaw Workspace Restore Script
# Usage: restore.sh <backup_file> [full|selective] [component]
#
# Examples:
#   restore.sh /path/to/backup.tar.gz full           # Full restore
#   restore.sh /path/to/backup.tar.gz selective skills # Restore only skills
#   restore.sh /path/to/backup.tar.gz selective memory # Restore only memory
#   restore.sh --dry-run /path/to/backup.tar.gz full  # Dry run (show what would be restored)
#   restore.sh --verify /path/to/backup.tar.gz        # Verify backup integrity
#

set -euo pipefail

WORKSPACE="$HOME/.openclaw/workspace"
LOG_FILE="$WORKSPACE/logs/restore.log"
TIMESTAMP=$(date +"%Y-%m-%d_%H-%M-%S")

# Parse flags
DRY_RUN=false
VERIFY_ONLY=false

while [[ "${1:-}" == --* ]]; do
    case "$1" in
        --dry-run) DRY_RUN=true; shift ;;
        --verify) VERIFY_ONLY=true; shift ;;
        *) echo "Unknown flag: $1"; exit 1 ;;
    esac
done

BACKUP_FILE="${1:-}"
RESTORE_TYPE="${2:-full}"
COMPONENT="${3:-}"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE" 2>/dev/null || echo "$1"
}

if [ -z "$BACKUP_FILE" ]; then
    echo "Usage: restore.sh [--dry-run|--verify] <backup_file> [full|selective] [component]"
    echo ""
    echo "Components for selective restore:"
    echo "  skills     - Restore skills/ directory"
    echo "  memory     - Restore memory/ and MEMORY.md"
    echo "  config     - Restore HEARTBEAT.md, AGENTS.md, setup_state.json, crons.json"
    echo "  templates  - Restore templates/ directory"
    echo "  security   - Restore security/ directory"
    echo "  users      - Restore users/ directory"
    echo "  data       - Restore data/ directory"
    exit 1
fi

# Verify backup file exists
if [ ! -f "$BACKUP_FILE" ]; then
    log "ERROR: Backup file not found: $BACKUP_FILE"
    exit 1
fi

# Verify backup integrity
log "Verifying backup integrity: $BACKUP_FILE"
if ! tar tzf "$BACKUP_FILE" > /dev/null 2>&1; then
    log "ERROR: Backup file is corrupt or not a valid tar.gz: $BACKUP_FILE"
    exit 1
fi

BACKUP_SIZE=$(du -sh "$BACKUP_FILE" | cut -f1)
FILE_COUNT=$(tar tzf "$BACKUP_FILE" | wc -l | tr -d ' ')
log "Backup verified: $BACKUP_SIZE, $FILE_COUNT files"

if [ "$VERIFY_ONLY" = true ]; then
    log "Backup contents:"
    tar tzf "$BACKUP_FILE" | head -50
    if [ "$FILE_COUNT" -gt 50 ]; then
        log "... and $((FILE_COUNT - 50)) more files"
    fi
    log "Verification complete. Backup is valid."
    exit 0
fi

# Determine what to restore
EXTRACT_ARGS=""
case "$RESTORE_TYPE" in
    full)
        log "Preparing full restore..."
        EXTRACT_ARGS=""
        ;;
    selective)
        case "$COMPONENT" in
            skills)    EXTRACT_ARGS="skills/" ;;
            memory)    EXTRACT_ARGS="memory/ MEMORY.md" ;;
            config)    EXTRACT_ARGS="HEARTBEAT.md AGENTS.md setup_state.json crons.json" ;;
            templates) EXTRACT_ARGS="templates/" ;;
            security)  EXTRACT_ARGS="security/" ;;
            users)     EXTRACT_ARGS="users/" ;;
            data)      EXTRACT_ARGS="data/" ;;
            *)
                log "ERROR: Unknown component: $COMPONENT"
                log "Valid components: skills, memory, config, templates, security, users, data"
                exit 1
                ;;
        esac
        log "Preparing selective restore: $COMPONENT ($EXTRACT_ARGS)"
        ;;
    *)
        log "ERROR: Unknown restore type: $RESTORE_TYPE. Use 'full' or 'selective'."
        exit 1
        ;;
esac

if [ "$DRY_RUN" = true ]; then
    log "=== DRY RUN - No changes will be made ==="
    log "Would restore the following files to $WORKSPACE:"
    if [ -z "$EXTRACT_ARGS" ]; then
        tar tzf "$BACKUP_FILE"
    else
        tar tzf "$BACKUP_FILE" $EXTRACT_ARGS 2>/dev/null || log "(some paths may not exist in this backup)"
    fi
    log "=== DRY RUN complete ==="
    exit 0
fi

# Create a pre-restore backup
log "Creating pre-restore safety backup..."
PRE_RESTORE_BACKUP="$HOME/.openclaw/backups/pre-restore-${TIMESTAMP}.tar.gz"
mkdir -p "$HOME/.openclaw/backups"
cd "$WORKSPACE"
tar czf "$PRE_RESTORE_BACKUP" . 2>/dev/null || log "WARNING: Could not create pre-restore backup"
log "Pre-restore backup saved: $PRE_RESTORE_BACKUP"

# Perform restore
log "=== Starting restore ==="
cd "$WORKSPACE"

if [ -z "$EXTRACT_ARGS" ]; then
    tar xzf "$BACKUP_FILE"
else
    # Extract only specified paths, ignoring missing ones
    for path in $EXTRACT_ARGS; do
        tar xzf "$BACKUP_FILE" "$path" 2>/dev/null || log "Note: $path not found in backup (skipped)"
    done
fi

log "=== Restore completed successfully ==="
log "Restored from: $BACKUP_FILE"
log "Restore type: $RESTORE_TYPE ${COMPONENT:+(component: $COMPONENT)}"
log "Pre-restore backup at: $PRE_RESTORE_BACKUP"

exit 0
```

Make the script executable:
```bash
chmod +x ~/.openclaw/workspace/skills/backup/scripts/restore.sh
```

### Step 4: Create the backup skill

Write the following to `~/.openclaw/workspace/skills/backup/SKILL.md`:

```markdown
---
name: backup-recovery
description: >
  Automated backup and recovery management. Create, list, verify, and
  restore backups. Export/import setups. Triggers: "backup now",
  "list backups", "restore", "backup status", "export setup", "verify backup".
version: 1.0.0
---

# Backup & Recovery

You are the backup and recovery management skill. You help the user create backups, restore from backups, and manage backup schedules.

## Commands You Handle

### Backup Now
When the user says "backup now", "create backup", "back up my workspace", or similar:
- Run: `bash ~/.openclaw/workspace/skills/backup/scripts/backup.sh full daily`
- Report the result: backup file location, size, and status
- If it fails, show the error and suggest fixes

### List Backups
When the user says "list backups", "show backups", "what backups do I have", or similar:
- List all backup files in `~/.openclaw/backups/` organized by tier (daily, weekly, monthly)
- Show: filename, date, size, type (full/incremental)
- Show the latest backup info from `~/.openclaw/backups/latest.json`
- Show total backup storage used

### Restore
When the user says "restore from [date]", "restore backup", or similar:
- Find the matching backup file by date
- If multiple matches, show options and ask user to choose
- ALWAYS ask for confirmation before restoring
- ALWAYS mention that a pre-restore safety backup will be created
- Run: `bash ~/.openclaw/workspace/skills/backup/scripts/restore.sh <file> full`
- Report the result

### Selective Restore
When the user says "restore skills from [date]", "restore just memory", or similar:
- Find the matching backup file
- Run: `bash ~/.openclaw/workspace/skills/backup/scripts/restore.sh <file> selective <component>`
- Valid components: skills, memory, config, templates, security, users, data
- Ask for confirmation before proceeding

### Verify Backup
When the user says "verify backup", "check backup", "is my backup valid", or similar:
- Run: `bash ~/.openclaw/workspace/skills/backup/scripts/restore.sh --verify <file>`
- Report integrity status, file count, and size

### Backup Status
When the user says "backup status", "when was last backup", or similar:
- Read `~/.openclaw/backups/latest.json` for last backup info
- Check the backup cron status in `~/.openclaw/workspace/crons.json`
- Report: last backup time, next scheduled backup, backup storage used
- Count backups per tier: daily (keep 7), weekly (keep 4), monthly (keep 3)

### Dry Run Restore
When the user says "preview restore", "what would restore do", or similar:
- Run: `bash ~/.openclaw/workspace/skills/backup/scripts/restore.sh --dry-run <file> [type] [component]`
- Show what would be restored without making changes

### Export Setup
When the user says "export my setup", "create portable package", or similar:
- Create a full backup with all workspace contents
- Save to `~/.openclaw/backups/exports/openclaw-export-<timestamp>.tar.gz`
- Include a manifest file listing all installed modules and versions
- Report the export location and size

### Import Setup
When the user says "import setup", "restore from export", or similar:
- Ask for the export file location
- Verify the export file integrity
- Show what will be imported (dry run first)
- Ask for confirmation
- Restore from the export file
- Re-run setup state verification

## Backup Locations
- Daily backups: `~/.openclaw/backups/daily/`
- Weekly backups: `~/.openclaw/backups/weekly/`
- Monthly backups: `~/.openclaw/backups/monthly/`
- Exports: `~/.openclaw/backups/exports/`
- Latest backup info: `~/.openclaw/backups/latest.json`
- Backup script: `~/.openclaw/workspace/skills/backup/scripts/backup.sh`
- Restore script: `~/.openclaw/workspace/skills/backup/scripts/restore.sh`
- Backup logs: `~/.openclaw/workspace/logs/backup.log`

## Backup Rotation Policy
- Daily: keep last 7
- Weekly: keep last 4
- Monthly: keep last 3

## What Gets Backed Up
- All skills (skills/)
- Memory files (memory/, MEMORY.md)
- Configuration (HEARTBEAT.md, AGENTS.md, setup_state.json, crons.json)
- User data (users/)
- Templates (templates/)
- Security configs (security/)
- Metrics and health data (data/)

## What Is Excluded
- Temporary files (tmp/, *.tmp, *.swp)
- Log files (logs/) - these are not critical and can be large
- Python cache (__pycache__/, *.pyc)
- OS files (.DS_Store)

## Important
- ALWAYS create a pre-restore safety backup before any restore operation
- ALWAYS ask for confirmation before restoring (it overwrites files)
- ALWAYS verify backup integrity before restoring
- If a restore goes wrong, the pre-restore backup can be used to undo it
```

### Step 5: Enable the backup trigger cron

Read `~/.openclaw/workspace/crons.json`. Find the `backup-trigger` cron entry and:
- Set `enabled` to `true`
- Update the `prompt` to: `"Run the daily workspace backup: bash ~/.openclaw/workspace/skills/backup/scripts/backup.sh incremental daily. Log results to ~/.openclaw/workspace/logs/backup.log. Send a Telegram notification only if the backup fails."`
- Set `updated_at` to current ISO timestamp

Save the file.

### Step 6: Add weekly and monthly backup crons

Read `~/.openclaw/workspace/crons.json`. Add the following cron entries to the `crons` array:

```json
{
  "id": "weekly-backup",
  "name": "Weekly Full Backup",
  "schedule": "0 4 * * 0",
  "enabled": true,
  "prompt": "Run the weekly full workspace backup: bash ~/.openclaw/workspace/skills/backup/scripts/backup.sh full weekly. Log results. Notify via Telegram only on failure.",
  "output": "both",
  "output_file": "~/.openclaw/workspace/logs/backup.log",
  "description": "Full workspace backup every Sunday at 4 AM",
  "created_at": "<current ISO timestamp>",
  "updated_at": "<current ISO timestamp>"
},
{
  "id": "monthly-backup",
  "name": "Monthly Full Backup",
  "schedule": "0 4 1 * *",
  "enabled": true,
  "prompt": "Run the monthly full workspace backup: bash ~/.openclaw/workspace/skills/backup/scripts/backup.sh full monthly. Log results. Notify via Telegram only on failure.",
  "output": "both",
  "output_file": "~/.openclaw/workspace/logs/backup.log",
  "description": "Full workspace backup on the 1st of every month at 4 AM",
  "created_at": "<current ISO timestamp>",
  "updated_at": "<current ISO timestamp>"
}
```

Set all timestamps to current ISO time. Save the file.

### Step 7: Add HEARTBEAT.md section

Read `~/.openclaw/workspace/HEARTBEAT.md`. Append the following section:

```markdown

## BACKUP & RECOVERY
Automated backups are configured. Daily incremental at 4 AM, weekly full on Sundays, monthly full on the 1st.
- Backup script: `~/.openclaw/workspace/skills/backup/scripts/backup.sh`
- Restore script: `~/.openclaw/workspace/skills/backup/scripts/restore.sh`
- Backups stored at: `~/.openclaw/backups/` (daily/weekly/monthly)
- Rotation: 7 daily, 4 weekly, 3 monthly
- Users can say: "backup now", "list backups", "restore from [date]", "backup status"
- ALWAYS create a safety backup before any restore operation
```

### Step 8: Run the first backup

Execute the backup script to create the initial backup:

```bash
bash ~/.openclaw/workspace/skills/backup/scripts/backup.sh full daily
```

Report the result to the user (success/failure, backup location, size).

### Step 9: Update setup state

Read `~/.openclaw/workspace/setup_state.json`. Update the `13-backup-recovery` entry:
- Set `status` to `installed`
- Set `version` to `1.0.0`
- Set `installed_at` to current ISO timestamp
- Set `updated_at` to current ISO timestamp
- Clear `errors` array

Save the file.

---

## POST-CHECK

After installation, verify the following:

1. `~/.openclaw/workspace/skills/backup/SKILL.md` exists and is readable
2. `~/.openclaw/workspace/skills/backup/scripts/backup.sh` exists and is executable
3. `~/.openclaw/workspace/skills/backup/scripts/restore.sh` exists and is executable
4. `~/.openclaw/backups/daily/` directory exists
5. `~/.openclaw/backups/weekly/` directory exists
6. `~/.openclaw/backups/monthly/` directory exists
7. `~/.openclaw/backups/exports/` directory exists
8. At least one backup file exists in `~/.openclaw/backups/daily/` (from step 8)
9. `~/.openclaw/backups/latest.json` exists and contains valid info
10. `~/.openclaw/workspace/crons.json` contains `backup-trigger` (enabled), `weekly-backup`, and `monthly-backup` entries
11. HEARTBEAT.md contains the "BACKUP & RECOVERY" section
12. `setup_state.json` shows `13-backup-recovery` as `installed` with version `1.0.0`
13. Verify the initial backup integrity: `bash ~/.openclaw/workspace/skills/backup/scripts/restore.sh --verify <latest_backup_file>`

Report results to the user:
```
Module 13: Backup & Recovery - Installation Complete

Installed:
  - Backup skill (skills/backup/SKILL.md)
  - Backup script (scripts/backup.sh)
  - Restore script (scripts/restore.sh)
  - Backup directories (daily, weekly, monthly, exports)
  - Initial full backup created
  - HEARTBEAT.md updated with backup awareness

Backup Schedule:
  - Daily incremental: 4:00 AM [enabled]
  - Weekly full: Sundays at 4:00 AM [enabled]
  - Monthly full: 1st of month at 4:00 AM [enabled]

Backup Rotation:
  - Keep 7 daily, 4 weekly, 3 monthly

Initial Backup: [location] ([size])

Commands available:
  - "backup now" - create an immediate backup
  - "list backups" - show all available backups
  - "restore from [date]" - restore from a specific backup
  - "restore skills from [date]" - selective restore
  - "verify backup" - check backup integrity
  - "backup status" - show schedule and last backup info
  - "export my setup" - create a portable package
```

---

## ROLLBACK

To completely remove this module:

1. Delete the backup skill and scripts:
   ```bash
   rm -rf ~/.openclaw/workspace/skills/backup
   ```

2. Remove backup cron entries from `~/.openclaw/workspace/crons.json`:
   - Remove the `weekly-backup` entry
   - Remove the `monthly-backup` entry
   - Set `backup-trigger` to `enabled: false`

3. Remove the "BACKUP & RECOVERY" section from `~/.openclaw/workspace/HEARTBEAT.md`

4. Update `~/.openclaw/workspace/setup_state.json`:
   - Set `13-backup-recovery` status to `not_installed`
   - Set version to `null`

5. Optionally delete all backups (WARNING: this is destructive and irreversible):
   ```bash
   rm -rf ~/.openclaw/backups
   ```
   Only do this if the user explicitly confirms they want to delete all backup data.
