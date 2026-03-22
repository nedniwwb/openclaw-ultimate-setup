# Ultimate OpenClaw Setup Guide

> Transform your basic OpenClaw installation into a powerhouse AI assistant with modular, automated configuration.

## What Is This?

This repository contains a **self-installing, modular setup system** for OpenClaw (Telegram mode). Instead of manually configuring dozens of features, you give OpenClaw a single prompt pointing to this repo, and it configures itself.

**This is NOT a basic installation guide.** OpenClaw must already be installed and working via Telegram before using this.

## Quick Start

**Before you start:** read [`PRACTICAL-SETUP-NOTES.md`](./PRACTICAL-SETUP-NOTES.md). It captures the real-world install/debug friction points for OpenClaw 2026.3.13, including `/elevated full`, Telegram exec approvals, PostgreSQL batching, Control UI access, and Gemini key setup.


Send this message to your OpenClaw Telegram bot:

```
Read the file SETUP.md from https://github.com/<your-repo>/openclaw-ultimate-setup
and follow its instructions. Start by showing me the module menu.
```

Or, if you have the repo cloned locally:

```
Read /path/to/openclaw-ultimate-setup/SETUP.md and follow its instructions.
```

OpenClaw will:
1. Check your current setup state
2. Show you a menu of 13 available modules
3. Let you pick which ones to install
4. Execute each module step-by-step
5. Save progress after every step

## Modules Overview

### Core Modules (Install These First)

| # | Module | What It Does |
|---|--------|-------------|
| 01 | **Skills Core** | Installs essential skills: web search, browser agent, PDF handler, Google Sheets, code executor, file manager. For full runtime readiness, also install PDF/XLSX/Sheets dependencies and credentials. |
| 02 | **Skill Guard** | Prevents skill conflicts, tracks token budgets, recommends disabling low-value skills |
| 03 | **Skill Detector** | Automatically detects workflow patterns and creates new skills from your usage |
| 04 | **Memory System** | Vector DB (PostgreSQL + pgvector), smart context loading, auto-curation cron - saves ~80% token cost |

### Power Modules

| # | Module | What It Does |
|---|--------|-------------|
| 05 | **Mission Control** | Web dashboard for managing skills, agents, crons, and system health |
| 06 | **Autonomous Agents** | 15 pre-configured AI agents (Coder, Chief, Researcher, QA, DevOps, Security Auditor, etc.) with team presets |
| 07 | **Self-Improving Skills** | AutoResearch pattern - skills that evolve and improve through usage feedback |
| 08 | **Multi-User** | Separate Telegram bots per user with context isolation and permissions |
| 14 | **Agent Teams** | Team organization patterns, workflow templates, performance tracking, Mission Control integration |

### Operations Modules

| # | Module | What It Does |
|---|--------|-------------|
| 09 | **Cron Automation** | Morning briefings, evening summaries, weekly reviews, system maintenance |
| 10 | **Monitoring** | Health checks, performance metrics, alerting via Telegram |
| 11 | **Security** | User whitelist, rate limiting, audit logging, sensitive data protection |
| 12 | **Prompt Templates** | Library of 10 reusable prompt templates for common tasks |
| 13 | **Backup & Recovery** | Automated backups with rotation, selective restore, export/import |

## Key Features

### Modular & Independent
Each module is self-contained. Install only what you need. Modules declare dependencies explicitly - the orchestrator handles the order.

### Idempotent & Resumable
Every module can be re-run safely. If setup is interrupted, just resume - it picks up where it left off. State is saved in `~/.openclaw/workspace/setup_state.json` after every operation.

### Versioned & Updatable
Each module has a version number. Run `update all` or `update <module>` to upgrade installed modules when the repo is updated.

### Self-Diagnosing
Run `check` to verify all installed modules are healthy. The system detects broken installations and offers to fix them.

## Dependency Map

```
01-skills-core      --> (none)
02-skill-guard      --> 01
03-skill-detector   --> 01
04-memory-system    --> (none)
05-mission-control  --> (none)
06-autonomous-agents --> 05
07-self-improving   --> 01, 03
08-multi-user       --> (none)
14-agent-teams      --> 06
09-cron-automation  --> (none)
10-monitoring       --> 09
11-security         --> (none)
12-prompt-templates --> (none)
13-backup-recovery  --> 09
```

## Commands

Once the setup orchestrator is loaded, use these commands in your Telegram chat:

| Command | Description |
|---------|------------|
| `install all` | Install everything in recommended order |
| `install 01 04 06` | Install specific modules by number |
| `status` | Show module installation status |
| `check` | Verify all installed modules are healthy |
| `update all` | Update all modules to latest versions |
| `update 04` | Update a specific module |

## Directory Structure

```
openclaw-ultimate-setup/
├── README.md                          # You are here
├── SETUP.md                           # Main orchestrator (OpenClaw reads this)
├── setup_state.template.json          # State tracking template
├── modules/
│   ├── 01-skills-core/SETUP.md        # Essential skills
│   ├── 02-skill-guard/SETUP.md        # Skill conflict prevention
│   ├── 03-skill-detector/SETUP.md     # Auto skill creation
│   ├── 04-memory-system/SETUP.md      # Vector DB + smart memory
│   ├── 05-mission-control/SETUP.md    # Web dashboard
│   ├── 06-autonomous-agents/SETUP.md  # Multi-model agent team
│   ├── 07-self-improving-skills/SETUP.md  # Skills that evolve
│   ├── 08-multi-user/SETUP.md         # Per-user Telegram bots
│   ├── 14-agent-teams/SETUP.md       # Team organization & workflows
│   ├── 09-cron-automation/SETUP.md    # Scheduled tasks
│   ├── 10-monitoring/SETUP.md         # Health checks & alerts
│   ├── 11-security/SETUP.md           # Access control & audit
│   ├── 12-prompt-templates/SETUP.md   # Reusable prompts
│   └── 13-backup-recovery/SETUP.md    # Backups & restore
└── assets/                            # Reference materials
    ├── memory.md                      # Memory system reference
    ├── skill_detector.md              # Skill detector reference
    └── skill_guard.md                 # Skill guard reference
```

## Recommended Installation Order

For a complete setup, install in this order:

1. **Phase 1 - Foundation**: `install 01 04 11` (Skills + Memory + Security)
2. **Phase 2 - Intelligence**: `install 02 03 07` (Skill management + self-improvement)
3. **Phase 3 - Automation**: `install 09 10 13` (Crons + monitoring + backups)
4. **Phase 4 - Power**: `install 05 06 14 08 12` (Dashboard + agents + teams + multi-user + templates)

Or just `install all` and let the orchestrator handle the order.

## Requirements

- OpenClaw installed and running via Telegram
- Python 3.8+
- Git
- Ability to run one **batched** host-prereq step early (`sudo apt ...`, PostgreSQL service start, Python deps)
- PostgreSQL 14+ plus **pgvector** availability if you want module 04 vector memory
- Google Gemini API key (free, for embeddings in module 04)
- API keys for desired AI models (for module 06 multi-model agents)

See [`PRACTICAL-SETUP-NOTES.md`](./PRACTICAL-SETUP-NOTES.md) for the recommended one-shot prerequisite block and current approval/config guidance.

## Updating

When new module versions are released:

```
# Pull the latest repo
git pull

# Tell OpenClaw to update
"Read SETUP.md and run: update all"
```

The orchestrator compares installed versions with repo versions and re-runs only what changed.

## Troubleshooting

Start with [`PRACTICAL-SETUP-NOTES.md`](./PRACTICAL-SETUP-NOTES.md) if you hit repeated sudo prompts, missing Telegram approvals, PostgreSQL/pgvector problems, Control UI confusion, or Gemini key issues.


### Setup interrupted mid-module
Just restart - the state file tracks progress. The module will detect what's already done and skip completed steps.

### Module shows "failed" status
Run `install <module-number>` again. Each module has pre-checks that diagnose what went wrong. You can also check `~/.openclaw/workspace/setup_state.json` for error details.

### Want to uninstall a module
Each module's SETUP.md has a ROLLBACK section. Tell OpenClaw: "Read module XX SETUP.md and execute the rollback section."

### State file corrupted
Delete `~/.openclaw/workspace/setup_state.json` and run setup again. It will detect already-installed components via pre-checks.

## Contributing

To add a new module:

1. Create `modules/XX-module-name/SETUP.md` following the existing format
2. Add module to `setup_state.template.json`
3. Add module to the dependency map in `SETUP.md`
4. Update this README

## License

MIT
