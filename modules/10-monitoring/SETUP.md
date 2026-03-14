# Module 10: Monitoring & Health Checks

**Version:** 1.0.0
**Dependencies:** 09-cron-automation
**Description:** Sets up comprehensive monitoring for the OpenClaw ecosystem including health checks, performance metrics, alerting, and dashboard data export.

---

## PRE-CHECK

Before installing this module, verify the following:

1. OpenClaw is running and responsive via Telegram
2. `~/.openclaw/workspace/` exists
3. `~/.openclaw/workspace/HEARTBEAT.md` exists
4. Module `09-cron-automation` is installed (check `setup_state.json`)
5. `~/.openclaw/workspace/crons.json` exists and is valid
6. `python3` is available on the system
7. `~/.openclaw/workspace/skills/` directory exists

If module 09 is not installed, stop and inform the user: "Module 10 (Monitoring) requires Module 09 (Cron Automation). Install module 09 first."

---

## INSTALLATION STEPS

### Step 1: Create directory structure

```bash
mkdir -p ~/.openclaw/workspace/skills/monitoring/scripts
mkdir -p ~/.openclaw/workspace/logs/audit
mkdir -p ~/.openclaw/workspace/data/metrics
mkdir -p ~/.openclaw/workspace/data/health
```

### Step 2: Create the health check script

Write the following to `~/.openclaw/workspace/skills/monitoring/scripts/health_check.py`:

```python
#!/usr/bin/env python3
"""
OpenClaw Health Check Script
Checks system health and reports issues.
"""

import json
import os
import sys
import shutil
import subprocess
from datetime import datetime, timezone
from pathlib import Path

WORKSPACE = Path.home() / ".openclaw" / "workspace"
HEALTH_DIR = WORKSPACE / "data" / "health"
ALERTS_FILE = WORKSPACE / "data" / "health" / "alert_state.json"

def get_timestamp():
    return datetime.now(timezone.utc).isoformat()

def check_openclaw_process():
    """Check if OpenClaw process is running."""
    try:
        result = subprocess.run(
            ["pgrep", "-f", "openclaw"],
            capture_output=True, text=True, timeout=10
        )
        running = result.returncode == 0
        return {
            "name": "openclaw_process",
            "status": "ok" if running else "critical",
            "message": "OpenClaw process is running" if running else "OpenClaw process not found",
            "details": {"pid": result.stdout.strip() if running else None}
        }
    except Exception as e:
        return {
            "name": "openclaw_process",
            "status": "warning",
            "message": f"Could not check process: {e}",
            "details": {}
        }

def check_disk_space():
    """Check available disk space."""
    try:
        usage = shutil.disk_usage(str(Path.home()))
        percent_used = (usage.used / usage.total) * 100
        free_gb = usage.free / (1024 ** 3)

        if percent_used > 95:
            status = "critical"
        elif percent_used > 85:
            status = "warning"
        else:
            status = "ok"

        return {
            "name": "disk_space",
            "status": status,
            "message": f"Disk: {percent_used:.1f}% used, {free_gb:.1f} GB free",
            "details": {
                "total_gb": round(usage.total / (1024 ** 3), 1),
                "used_gb": round(usage.used / (1024 ** 3), 1),
                "free_gb": round(free_gb, 1),
                "percent_used": round(percent_used, 1)
            }
        }
    except Exception as e:
        return {
            "name": "disk_space",
            "status": "warning",
            "message": f"Could not check disk space: {e}",
            "details": {}
        }

def check_skill_integrity():
    """Check that all skill files are present and readable."""
    skills_dir = WORKSPACE / "skills"
    issues = []
    skill_count = 0

    if not skills_dir.exists():
        return {
            "name": "skill_integrity",
            "status": "warning",
            "message": "Skills directory does not exist",
            "details": {}
        }

    for skill_dir in skills_dir.iterdir():
        if skill_dir.is_dir():
            skill_file = skill_dir / "SKILL.md"
            if skill_file.exists():
                skill_count += 1
                try:
                    content = skill_file.read_text()
                    if len(content.strip()) == 0:
                        issues.append(f"{skill_dir.name}: SKILL.md is empty")
                except Exception as e:
                    issues.append(f"{skill_dir.name}: cannot read SKILL.md: {e}")
            else:
                # Check for scripts subdirectory as alternative
                scripts_dir = skill_dir / "scripts"
                if not scripts_dir.exists():
                    issues.append(f"{skill_dir.name}: missing SKILL.md")

    status = "ok" if not issues else "warning"
    return {
        "name": "skill_integrity",
        "status": status,
        "message": f"{skill_count} skills found, {len(issues)} issues" if issues else f"{skill_count} skills found, all healthy",
        "details": {"skill_count": skill_count, "issues": issues}
    }

def check_heartbeat_size():
    """Check HEARTBEAT.md file size."""
    hb_file = WORKSPACE / "HEARTBEAT.md"
    if not hb_file.exists():
        return {
            "name": "heartbeat_size",
            "status": "critical",
            "message": "HEARTBEAT.md not found",
            "details": {}
        }

    size_kb = hb_file.stat().st_size / 1024
    if size_kb > 100:
        status = "critical"
        msg = f"HEARTBEAT.md is {size_kb:.1f} KB - severely oversized, will cause high token usage"
    elif size_kb > 50:
        status = "warning"
        msg = f"HEARTBEAT.md is {size_kb:.1f} KB - consider trimming to reduce token usage"
    else:
        status = "ok"
        msg = f"HEARTBEAT.md is {size_kb:.1f} KB - within healthy range"

    return {
        "name": "heartbeat_size",
        "status": status,
        "message": msg,
        "details": {"size_kb": round(size_kb, 1)}
    }

def check_memory_usage():
    """Check system memory usage."""
    try:
        if sys.platform == "darwin":
            result = subprocess.run(
                ["vm_stat"], capture_output=True, text=True, timeout=10
            )
            # Parse vm_stat output (macOS)
            lines = result.stdout.strip().split("\n")
            stats = {}
            for line in lines[1:]:
                parts = line.split(":")
                if len(parts) == 2:
                    key = parts[0].strip()
                    val = parts[1].strip().rstrip(".")
                    try:
                        stats[key] = int(val)
                    except ValueError:
                        pass
            page_size = 16384  # Common on Apple Silicon, fallback
            try:
                ps_result = subprocess.run(
                    ["sysctl", "-n", "hw.pagesize"],
                    capture_output=True, text=True, timeout=5
                )
                page_size = int(ps_result.stdout.strip())
            except Exception:
                pass

            free_pages = stats.get("Pages free", 0) + stats.get("Pages speculative", 0)
            free_gb = (free_pages * page_size) / (1024 ** 3)
            status = "ok" if free_gb > 1 else ("warning" if free_gb > 0.5 else "critical")
            return {
                "name": "memory_usage",
                "status": status,
                "message": f"Free memory: ~{free_gb:.1f} GB",
                "details": {"free_gb": round(free_gb, 1)}
            }
        else:
            # Linux
            with open("/proc/meminfo") as f:
                meminfo = f.read()
            mem_available = None
            mem_total = None
            for line in meminfo.split("\n"):
                if line.startswith("MemAvailable:"):
                    mem_available = int(line.split()[1]) / (1024 * 1024)
                elif line.startswith("MemTotal:"):
                    mem_total = int(line.split()[1]) / (1024 * 1024)

            if mem_available is not None:
                percent_used = ((mem_total - mem_available) / mem_total) * 100 if mem_total else 0
                status = "ok" if percent_used < 85 else ("warning" if percent_used < 95 else "critical")
                return {
                    "name": "memory_usage",
                    "status": status,
                    "message": f"Memory: {percent_used:.1f}% used, {mem_available:.1f} GB available",
                    "details": {"percent_used": round(percent_used, 1), "available_gb": round(mem_available, 1)}
                }

        return {
            "name": "memory_usage",
            "status": "info",
            "message": "Could not determine memory usage on this platform",
            "details": {}
        }
    except Exception as e:
        return {
            "name": "memory_usage",
            "status": "warning",
            "message": f"Could not check memory: {e}",
            "details": {}
        }

def check_postgresql():
    """Check PostgreSQL status if memory module uses it."""
    try:
        result = subprocess.run(
            ["pg_isready"], capture_output=True, text=True, timeout=10
        )
        if result.returncode == 0:
            return {
                "name": "postgresql",
                "status": "ok",
                "message": "PostgreSQL is accepting connections",
                "details": {}
            }
        else:
            return {
                "name": "postgresql",
                "status": "warning",
                "message": f"PostgreSQL not ready: {result.stdout.strip()}",
                "details": {}
            }
    except FileNotFoundError:
        return {
            "name": "postgresql",
            "status": "info",
            "message": "PostgreSQL not installed (optional - only needed for vector memory)",
            "details": {"installed": False}
        }
    except Exception as e:
        return {
            "name": "postgresql",
            "status": "warning",
            "message": f"Could not check PostgreSQL: {e}",
            "details": {}
        }

def run_all_checks():
    """Run all health checks and return results."""
    checks = [
        check_openclaw_process(),
        check_disk_space(),
        check_skill_integrity(),
        check_heartbeat_size(),
        check_memory_usage(),
        check_postgresql(),
    ]

    overall = "ok"
    for check in checks:
        if check["status"] == "critical":
            overall = "critical"
            break
        elif check["status"] == "warning" and overall != "critical":
            overall = "warning"

    report = {
        "timestamp": get_timestamp(),
        "overall_status": overall,
        "checks": checks
    }

    # Save report
    HEALTH_DIR.mkdir(parents=True, exist_ok=True)
    report_file = HEALTH_DIR / "latest.json"
    with open(report_file, "w") as f:
        json.dump(report, f, indent=2)

    # Save daily snapshot
    date_str = datetime.now().strftime("%Y-%m-%d")
    snapshot_file = HEALTH_DIR / f"snapshot-{date_str}.json"
    with open(snapshot_file, "w") as f:
        json.dump(report, f, indent=2)

    return report

def format_report(report):
    """Format report for Telegram output."""
    status_emoji = {"ok": "OK", "warning": "WARN", "critical": "CRIT", "info": "INFO"}
    lines = [f"HEALTH CHECK - {report['overall_status'].upper()}"]
    lines.append(f"Timestamp: {report['timestamp']}")
    lines.append("")

    for check in report["checks"]:
        s = status_emoji.get(check["status"], "?")
        lines.append(f"[{s}] {check['name']}: {check['message']}")

    if report["overall_status"] != "ok":
        lines.append("")
        lines.append("Action needed for items marked WARN or CRIT.")

    return "\n".join(lines)

if __name__ == "__main__":
    report = run_all_checks()

    if "--json" in sys.argv:
        print(json.dumps(report, indent=2))
    elif "--quiet" in sys.argv:
        # Only output if there are issues
        if report["overall_status"] != "ok":
            print(format_report(report))
    else:
        print(format_report(report))

    # Exit code based on status
    if report["overall_status"] == "critical":
        sys.exit(2)
    elif report["overall_status"] == "warning":
        sys.exit(1)
    else:
        sys.exit(0)
```

Make the script executable:
```bash
chmod +x ~/.openclaw/workspace/skills/monitoring/scripts/health_check.py
```

### Step 3: Create the metrics tracking script

Write the following to `~/.openclaw/workspace/skills/monitoring/scripts/metrics_tracker.py`:

```python
#!/usr/bin/env python3
"""
OpenClaw Metrics Tracker
Tracks performance metrics and usage statistics.
"""

import json
import os
from datetime import datetime, timezone
from pathlib import Path

WORKSPACE = Path.home() / ".openclaw" / "workspace"
METRICS_DIR = WORKSPACE / "data" / "metrics"

def get_timestamp():
    return datetime.now(timezone.utc).isoformat()

def load_metrics():
    """Load current metrics file or create a new one."""
    METRICS_DIR.mkdir(parents=True, exist_ok=True)
    date_str = datetime.now().strftime("%Y-%m-%d")
    metrics_file = METRICS_DIR / f"metrics-{date_str}.json"

    if metrics_file.exists():
        with open(metrics_file) as f:
            return json.load(f)

    return {
        "date": date_str,
        "created_at": get_timestamp(),
        "conversations": [],
        "skill_invocations": {},
        "token_usage": {"input": 0, "output": 0, "total": 0},
        "model_usage": {},
        "errors": [],
        "response_times": []
    }

def save_metrics(metrics):
    """Save metrics to daily file."""
    METRICS_DIR.mkdir(parents=True, exist_ok=True)
    date_str = metrics.get("date", datetime.now().strftime("%Y-%m-%d"))
    metrics_file = METRICS_DIR / f"metrics-{date_str}.json"
    metrics["updated_at"] = get_timestamp()
    with open(metrics_file, "w") as f:
        json.dump(metrics, f, indent=2)

def record_conversation(session_id, duration_seconds=None, token_count=None, model=None):
    """Record a conversation session."""
    metrics = load_metrics()
    entry = {
        "session_id": session_id,
        "timestamp": get_timestamp(),
        "duration_seconds": duration_seconds,
        "token_count": token_count,
        "model": model
    }
    metrics["conversations"].append(entry)

    if token_count:
        metrics["token_usage"]["total"] += token_count

    if model:
        metrics["model_usage"][model] = metrics["model_usage"].get(model, 0) + 1

    save_metrics(metrics)

def record_skill_invocation(skill_name, success=True):
    """Record a skill invocation."""
    metrics = load_metrics()
    if skill_name not in metrics["skill_invocations"]:
        metrics["skill_invocations"][skill_name] = {"count": 0, "errors": 0}
    metrics["skill_invocations"][skill_name]["count"] += 1
    if not success:
        metrics["skill_invocations"][skill_name]["errors"] += 1
    save_metrics(metrics)

def record_error(error_type, message, context=None):
    """Record an error."""
    metrics = load_metrics()
    metrics["errors"].append({
        "timestamp": get_timestamp(),
        "type": error_type,
        "message": message,
        "context": context
    })
    save_metrics(metrics)

def record_response_time(seconds):
    """Record a response time measurement."""
    metrics = load_metrics()
    metrics["response_times"].append({
        "timestamp": get_timestamp(),
        "seconds": seconds
    })
    save_metrics(metrics)

def generate_summary(days=7):
    """Generate a summary of metrics over the specified number of days."""
    METRICS_DIR.mkdir(parents=True, exist_ok=True)
    summary = {
        "period_days": days,
        "generated_at": get_timestamp(),
        "total_conversations": 0,
        "total_tokens": 0,
        "total_errors": 0,
        "skill_usage": {},
        "model_distribution": {},
        "avg_response_time": None,
        "daily_breakdown": []
    }

    all_response_times = []

    for f in sorted(METRICS_DIR.glob("metrics-*.json"))[-days:]:
        try:
            with open(f) as fh:
                day_metrics = json.load(fh)

            day_convos = len(day_metrics.get("conversations", []))
            day_tokens = day_metrics.get("token_usage", {}).get("total", 0)
            day_errors = len(day_metrics.get("errors", []))

            summary["total_conversations"] += day_convos
            summary["total_tokens"] += day_tokens
            summary["total_errors"] += day_errors

            for skill, data in day_metrics.get("skill_invocations", {}).items():
                if skill not in summary["skill_usage"]:
                    summary["skill_usage"][skill] = {"count": 0, "errors": 0}
                summary["skill_usage"][skill]["count"] += data.get("count", 0)
                summary["skill_usage"][skill]["errors"] += data.get("errors", 0)

            for model, count in day_metrics.get("model_usage", {}).items():
                summary["model_distribution"][model] = summary["model_distribution"].get(model, 0) + count

            for rt in day_metrics.get("response_times", []):
                all_response_times.append(rt["seconds"])

            summary["daily_breakdown"].append({
                "date": day_metrics.get("date"),
                "conversations": day_convos,
                "tokens": day_tokens,
                "errors": day_errors
            })
        except Exception:
            continue

    if all_response_times:
        summary["avg_response_time"] = round(sum(all_response_times) / len(all_response_times), 2)

    # Save summary
    summary_file = METRICS_DIR / "summary.json"
    with open(summary_file, "w") as f:
        json.dump(summary, f, indent=2)

    return summary

if __name__ == "__main__":
    import sys
    if len(sys.argv) > 1 and sys.argv[1] == "summary":
        days = int(sys.argv[2]) if len(sys.argv) > 2 else 7
        summary = generate_summary(days)
        print(json.dumps(summary, indent=2))
    else:
        print("Usage:")
        print("  python3 metrics_tracker.py summary [days]  - Generate metrics summary")
```

Make executable:
```bash
chmod +x ~/.openclaw/workspace/skills/monitoring/scripts/metrics_tracker.py
```

### Step 4: Create the alert system configuration

Write the following to `~/.openclaw/workspace/skills/monitoring/scripts/alert_config.json`:

```json
{
  "schema_version": "1.0.0",
  "alert_cooldown_minutes": 60,
  "thresholds": {
    "disk_percent_warning": 85,
    "disk_percent_critical": 95,
    "heartbeat_kb_warning": 50,
    "heartbeat_kb_critical": 100,
    "memory_percent_warning": 85,
    "memory_percent_critical": 95,
    "error_rate_warning": 5,
    "error_rate_critical": 20
  },
  "severity_levels": {
    "info": {
      "send_telegram": false,
      "log": true
    },
    "warning": {
      "send_telegram": true,
      "log": true
    },
    "critical": {
      "send_telegram": true,
      "log": true,
      "repeat_interval_minutes": 30
    }
  },
  "alert_state_file": "~/.openclaw/workspace/data/health/alert_state.json"
}
```

### Step 5: Create the monitoring skill

Write the following to `~/.openclaw/workspace/skills/monitoring/SKILL.md`:

```markdown
---
name: monitoring
description: >
  System monitoring and health checks. Run health checks, view metrics,
  manage alerts, export dashboard data. Triggers: "health check",
  "system status", "show metrics", "performance stats", "show alerts".
version: 1.0.0
---

# Monitoring & Health Checks

You are the system monitoring skill. You help the user check the health of their OpenClaw setup, view performance metrics, and manage alerts.

## Commands You Handle

### Health Check
When the user says "health check", "system status", "check health", or similar:
- Run the health check script: `python3 ~/.openclaw/workspace/skills/monitoring/scripts/health_check.py`
- Present results in a clear, readable format
- Highlight any warnings or critical issues
- Suggest fixes for any problems found

### Metrics Summary
When the user says "show metrics", "performance stats", "usage report", or similar:
- Run: `python3 ~/.openclaw/workspace/skills/monitoring/scripts/metrics_tracker.py summary 7`
- Present a summary of the last 7 days (or user-specified period)
- Include: total conversations, token usage, most-used skills, error rate
- Show trends if data spans multiple days

### View Alerts
When the user says "show alerts", "any alerts?", "alert history", or similar:
- Read `~/.openclaw/workspace/data/health/alert_state.json` if it exists
- Show recent alerts with timestamps and severity
- Show which alerts have been resolved

### Dashboard Data
When the user says "export dashboard data", "generate dashboard", or similar:
- Run health check and metrics summary
- Combine into a single JSON export at `~/.openclaw/workspace/data/dashboard.json`
- Include: health status, metrics summary, recent alerts, system info

### Skill Usage Stats
When the user says "which skills do I use most", "skill stats", or similar:
- Read metrics files and aggregate skill invocation data
- Rank skills by usage frequency
- Show error rates per skill
- Suggest underutilized skills the user might want to try

## Health Check Locations
- Health check script: `~/.openclaw/workspace/skills/monitoring/scripts/health_check.py`
- Metrics tracker: `~/.openclaw/workspace/skills/monitoring/scripts/metrics_tracker.py`
- Alert config: `~/.openclaw/workspace/skills/monitoring/scripts/alert_config.json`
- Latest health report: `~/.openclaw/workspace/data/health/latest.json`
- Daily metrics: `~/.openclaw/workspace/data/metrics/metrics-YYYY-MM-DD.json`
- Metrics summary: `~/.openclaw/workspace/data/metrics/summary.json`

## Alert Severity Levels
- **INFO**: Logged only, no notification
- **WARNING**: Telegram notification sent, subject to cooldown
- **CRITICAL**: Telegram notification sent, repeated every 30 minutes until resolved

## Thresholds (configurable in alert_config.json)
- Disk space: warning at 85%, critical at 95%
- HEARTBEAT.md: warning at 50 KB, critical at 100 KB
- Memory: warning at 85%, critical at 95%
- Error rate: warning at 5/day, critical at 20/day
```

### Step 6: Register the health check cron

Read `~/.openclaw/workspace/crons.json`. Add the following cron entry to the `crons` array:

```json
{
  "id": "health-check",
  "name": "Health Check",
  "schedule": "0 */6 * * *",
  "enabled": true,
  "prompt": "Run the health check: python3 ~/.openclaw/workspace/skills/monitoring/scripts/health_check.py --quiet. Only send a Telegram notification if there are warnings or critical issues. Always save the report to ~/.openclaw/workspace/data/health/latest.json.",
  "output": "telegram",
  "description": "Health check every 6 hours - alerts only on issues",
  "created_at": "<current ISO timestamp>",
  "updated_at": "<current ISO timestamp>"
}
```

Set the timestamps to the current ISO time and save the file.

### Step 7: Add HEARTBEAT.md section

Read `~/.openclaw/workspace/HEARTBEAT.md`. Append the following section:

```markdown

## MONITORING
System monitoring is active. Health checks run every 6 hours.
- Health check script: `~/.openclaw/workspace/skills/monitoring/scripts/health_check.py`
- Metrics tracker: `~/.openclaw/workspace/skills/monitoring/scripts/metrics_tracker.py`
- Latest health report: `~/.openclaw/workspace/data/health/latest.json`
- To run a manual health check, the user can say "health check" or "system status"
- To view metrics, the user can say "show metrics" or "performance stats"
- Alert thresholds are configurable in the alert config file
```

### Step 8: Update setup state

Read `~/.openclaw/workspace/setup_state.json`. Update the `10-monitoring` entry:
- Set `status` to `installed`
- Set `version` to `1.0.0`
- Set `installed_at` to current ISO timestamp
- Set `updated_at` to current ISO timestamp
- Clear `errors` array

Save the file.

---

## POST-CHECK

After installation, verify the following:

1. `~/.openclaw/workspace/skills/monitoring/SKILL.md` exists and is readable
2. `~/.openclaw/workspace/skills/monitoring/scripts/health_check.py` exists and is executable
3. `~/.openclaw/workspace/skills/monitoring/scripts/metrics_tracker.py` exists and is executable
4. `~/.openclaw/workspace/skills/monitoring/scripts/alert_config.json` exists and is valid JSON
5. `~/.openclaw/workspace/data/metrics/` directory exists
6. `~/.openclaw/workspace/data/health/` directory exists
7. `~/.openclaw/workspace/crons.json` contains the `health-check` cron entry
8. Run the health check script once to verify it works: `python3 ~/.openclaw/workspace/skills/monitoring/scripts/health_check.py --json`
9. Verify the health report was saved to `~/.openclaw/workspace/data/health/latest.json`
10. HEARTBEAT.md contains the "MONITORING" section
11. `setup_state.json` shows `10-monitoring` as `installed` with version `1.0.0`

Report results to the user:
```
Module 10: Monitoring & Health Checks - Installation Complete

Installed:
  - Monitoring skill (skills/monitoring/SKILL.md)
  - Health check script (scripts/health_check.py)
  - Metrics tracker (scripts/metrics_tracker.py)
  - Alert configuration (scripts/alert_config.json)
  - Health check cron (every 6 hours)
  - HEARTBEAT.md updated with monitoring awareness

Initial Health Check Result: [show results of first health check run]

Commands available:
  - "health check" or "system status" - run health check
  - "show metrics" - view performance stats
  - "show alerts" - view alert history
  - "skill stats" - see skill usage rankings
```

---

## ROLLBACK

To completely remove this module:

1. Delete the monitoring skill and scripts:
   ```bash
   rm -rf ~/.openclaw/workspace/skills/monitoring
   ```

2. Remove the `health-check` cron entry from `~/.openclaw/workspace/crons.json`

3. Optionally delete metrics and health data:
   ```bash
   rm -rf ~/.openclaw/workspace/data/metrics
   rm -rf ~/.openclaw/workspace/data/health
   ```

4. Remove the "MONITORING" section from `~/.openclaw/workspace/HEARTBEAT.md`

5. Update `~/.openclaw/workspace/setup_state.json`:
   - Set `10-monitoring` status to `not_installed`
   - Set version to `null`
