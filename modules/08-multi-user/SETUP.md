# Module 08: Multi-User - Separate Telegram Bots per User

```
Module:       08-multi-user
Version:      1.0.0
Dependencies: none
Description:  Multi-user support for OpenClaw via Telegram. Each user gets
              their own bot, isolated context, and configurable permissions.
              Includes user management skill and admin dashboard integration.
```

---

## PRE-CHECK

Before installing, verify:

1. Run: `ls ~/.openclaw/workspace/setup_state.json` - State file must exist
2. Run: `ls ~/.openclaw/workspace/HEARTBEAT.md` - Must exist
3. Check if already installed: `ls ~/.openclaw/workspace/users/ 2>/dev/null`
   - If it exists, ask: "Multi-user directory already exists. Merge with new configuration or overwrite?"
4. Confirm the user is the admin of this OpenClaw instance: "Are you the primary admin of this OpenClaw installation? Multi-user setup requires admin access."

---

## INSTALLATION STEPS

### Step 1: Create the user management directory structure

```bash
mkdir -p ~/.openclaw/workspace/users/
mkdir -p ~/.openclaw/workspace/users/_shared/skills/
mkdir -p ~/.openclaw/workspace/users/_shared/templates/
```

### Step 2: Create the user registry

Write the following to `~/.openclaw/workspace/users/registry.json`:

```json
{
  "schema_version": "1.0",
  "created_at": "<current ISO timestamp>",
  "admin_user": "<ask the user for their username/handle>",
  "users": {
    "<admin_username>": {
      "display_name": "<admin's display name>",
      "role": "admin",
      "telegram_bot_token": "<current bot token - do NOT ask, reference existing config>",
      "telegram_chat_id": "<current chat ID - do NOT ask, reference existing config>",
      "workspace": "~/.openclaw/workspace/",
      "created_at": "<current ISO timestamp>",
      "last_active": "<current ISO timestamp>",
      "status": "active",
      "rate_limit": {
        "messages_per_hour": null,
        "messages_per_day": null
      },
      "preferences": {
        "model": "default",
        "language": "en",
        "timezone": "auto"
      }
    }
  },
  "permission_levels": {
    "admin": {
      "description": "Full access to all features, user management, system configuration",
      "can_manage_users": true,
      "can_manage_skills": true,
      "can_manage_crons": true,
      "can_access_all_memory": true,
      "can_modify_system": true,
      "can_view_logs": true,
      "rate_limit": null
    },
    "power-user": {
      "description": "Full AI access, own skills and memory, no system changes",
      "can_manage_users": false,
      "can_manage_skills": true,
      "can_manage_crons": true,
      "can_access_all_memory": false,
      "can_modify_system": false,
      "can_view_logs": false,
      "rate_limit": {
        "messages_per_hour": 60,
        "messages_per_day": 500
      }
    },
    "basic": {
      "description": "Standard AI access with rate limits, no skill management",
      "can_manage_users": false,
      "can_manage_skills": false,
      "can_manage_crons": false,
      "can_access_all_memory": false,
      "can_modify_system": false,
      "can_view_logs": false,
      "rate_limit": {
        "messages_per_hour": 20,
        "messages_per_day": 100
      }
    }
  }
}
```

Note: For the admin user, reference the existing OpenClaw configuration for bot token and chat ID. Do NOT ask the user to re-enter these - they are already configured in OpenClaw.

### Step 3: Create the user management skill

Write the following to `~/.openclaw/workspace/skills/user-manager/SKILL.md`:

```markdown
---
name: user-manager
description: >
  Manages multi-user setup for OpenClaw. Add, remove, and configure
  users with separate Telegram bots and isolated contexts.
  Triggered by "add user", "remove user", "list users", "user stats",
  "switch user", or "manage users".
---

# User Manager Skill

You manage multiple users on this OpenClaw instance. Each user gets their own Telegram bot, isolated workspace, and configurable permissions.

## Commands

### List Users
Trigger: "list users", "who has access", "show users"

Read `~/.openclaw/workspace/users/registry.json` and display:

```
OPENCLAW USERS
==============
[admin-icon] <username> (Admin)
  Bot: @<bot_username> | Status: active | Last active: <date>

[user-icon] <username> (Power User)
  Bot: @<bot_username> | Status: active | Last active: <date>

[user-icon] <username> (Basic)
  Bot: @<bot_username> | Status: active | Last active: <date>

Total: <N> users | <N> active today
```

### Add User
Trigger: "add user", "create user", "new user"

Walk through this process:

1. **Ask for details:**
   > "Let's add a new user. I need:
   > 1. Their name (for display)
   > 2. Their username (lowercase, no spaces - used for directory names)
   > 3. Permission level: admin / power-user / basic
   > 4. A Telegram bot token (they need to create one via BotFather first)"

2. **BotFather Instructions** (provide to the user to share with the new user):
   > To create a Telegram bot for the new user:
   > 1. Open Telegram and search for @BotFather
   > 2. Send `/newbot`
   > 3. Choose a name for the bot (e.g., "OpenClaw - <username>")
   > 4. Choose a username for the bot (must end in 'bot', e.g., `openclaw_username_bot`)
   > 5. BotFather will give you a token like `7123456789:AAH...` - copy it
   > 6. Send the token to the admin (you)
   >
   > IMPORTANT: Each user needs their OWN bot. Do not share bot tokens.

3. **Create user workspace:**
   ```bash
   mkdir -p ~/.openclaw/workspace/users/<username>/
   mkdir -p ~/.openclaw/workspace/users/<username>/memory/
   mkdir -p ~/.openclaw/workspace/users/<username>/skills/
   ```

4. **Create user HEARTBEAT overlay** at `~/.openclaw/workspace/users/<username>/HEARTBEAT.md`:
   ```markdown
   # User Context: <display_name> (@<username>)

   You are now operating in <display_name>'s context.
   Permission level: <role>

   ## User-Specific Instructions
   - Workspace: ~/.openclaw/workspace/users/<username>/
   - Memory: ~/.openclaw/workspace/users/<username>/memory/
   - Skills: ~/.openclaw/workspace/users/<username>/skills/ (+ shared skills)

   ## User Preferences
   (To be filled in as user works with the system)
   - Preferred output format: default
   - Communication style: default
   - Topics of interest: TBD

   ## Shared Skills
   This user also has access to skills in ~/.openclaw/workspace/users/_shared/skills/
   ```

5. **Create user MEMORY.md** at `~/.openclaw/workspace/users/<username>/MEMORY.md`:
   ```markdown
   # Memory - <display_name>

   Last updated: <current date>

   ## About This User
   - Name: <display_name>
   - Username: <username>
   - Role: <role>
   - Joined: <current date>

   ## Preferences
   (Will be populated as the system learns)

   ## Key Facts
   (Important things to remember about this user)
   ```

6. **Update registry.json** - Add the new user to the `users` object

7. **Configure the bot** - This step requires OpenClaw platform configuration:
   > "User workspace is ready. To complete setup:
   > 1. Add the bot token to your OpenClaw configuration
   > 2. Configure the bot to use the user's workspace directory
   > 3. Have the new user send `/start` to their bot
   >
   > The exact configuration steps depend on your OpenClaw deployment method.
   > Check your OpenClaw docs or ask me for help with the specific config."

### Remove User
Trigger: "remove user", "delete user"

1. Ask which user to remove (show list)
2. Confirm: "This will remove <username>'s workspace including their memory and custom skills. Shared skills are NOT affected. Continue?"
3. If confirmed:
   ```bash
   mv ~/.openclaw/workspace/users/<username>/ ~/.openclaw/workspace/users/<username>.removed.$(date +%Y%m%d)/
   ```
   (Move instead of delete for safety - can be permanently deleted later)
4. Remove from registry.json
5. Deactivate their Telegram bot token in OpenClaw config

### User Stats
Trigger: "user stats", "usage stats", "user activity"

Read registry.json and display per-user:
- Messages sent (today / this week / total)
- Last active timestamp
- Most used skills
- Rate limit status (current usage vs limits)

### Switch Context
Trigger: "switch to <username>", "context <username>"

This is for admin use - switches the conversation context to operate as if you are the specified user:
1. Load their HEARTBEAT.md overlay
2. Load their MEMORY.md
3. Use their skill directory
4. Announce: "Switched to <username>'s context. All responses will use their workspace."
5. To switch back: "switch to admin" or "exit user context"

### Share Skill
Trigger: "share skill <name> with <username>", "make skill shared"

Two approaches:
- **Share with specific user:** Symlink the skill to their directory
  ```bash
  ln -s ~/.openclaw/workspace/skills/<skill-name>/ ~/.openclaw/workspace/users/<username>/skills/<skill-name>
  ```
- **Share globally:** Move/copy to the shared directory
  ```bash
  cp -r ~/.openclaw/workspace/skills/<skill-name>/ ~/.openclaw/workspace/users/_shared/skills/<skill-name>/
  ```

---

## Context Isolation Rules

### What is Isolated (per user)
- MEMORY.md and all daily notes
- HEARTBEAT.md overlay (user-specific instructions layered on top of base)
- User-created skills
- Conversation history
- Preferences and settings

### What is Shared (accessible by all users)
- Skills in `_shared/skills/` directory
- System-level skills (skill-detector, self-improver, etc.)
- AGENTS.md and agent team (admin decision)
- Mission Control (admin only by default)

### What Only Admin Can Access
- Other users' memory and conversations
- System configuration
- User management
- All logs
- Rate limit overrides

---

## Rate Limiting

Track per-user message counts in `~/.openclaw/workspace/users/rate-limits.json`:

```json
{
  "<username>": {
    "hourly": { "count": 0, "window_start": "<ISO timestamp>" },
    "daily": { "count": 0, "window_start": "<ISO timestamp>" }
  }
}
```

Before processing a message:
1. Check the user's role and rate limits from registry.json
2. If limit is null (admin), no limiting
3. If count >= limit, respond: "You've reached your [hourly/daily] message limit. Limit resets at [time]."
4. Otherwise, increment count and process

Reset logic:
- Hourly: If current time - window_start > 1 hour, reset count to 0
- Daily: If current date != window_start date, reset count to 0

---

## Rules

- **Never expose one user's data to another** (unless admin is explicitly viewing)
- **Always confirm destructive operations** (remove user, delete data)
- **Move, don't delete** when removing users (safety net)
- **Admin can see everything** but should be explicit about it
- **Rate limits are enforced before processing** not after
- **Shared skills are read-only for non-admin users**
```

### Step 4: Walk through creating the first additional user (example)

Tell the user:

> **Let's set up your first additional user as a practical example.**
>
> I need a few things:
> 1. **Who is this user?** (name and a username like "alex" or "team-lead")
> 2. **What permission level?** (power-user is good for most team members, basic for limited access)
> 3. **Do you have a Telegram bot token for them?**
>
> If you don't have a bot token yet, here's how to create one:
> 1. Open Telegram, search for **@BotFather**
> 2. Send `/newbot`
> 3. Name it something like "OpenClaw - Alex"
> 4. Username like `openclaw_alex_bot`
> 5. Copy the token it gives you
>
> Once you have those details, I'll create their full workspace with isolated memory, skills, and HEARTBEAT.

Then execute the "Add User" flow from the skill above with the provided details. If the user wants to skip the example, that is fine - the skill is ready for whenever they want to add users.

### Step 5: Create shared skills directory with a welcome template

Write the following to `~/.openclaw/workspace/users/_shared/skills/getting-started/SKILL.md`:

```markdown
---
name: getting-started
description: >
  Welcome skill for new users. Explains what OpenClaw can do and how to
  get started. Automatically triggered on first conversation with a new user.
---

# Getting Started with OpenClaw

Welcome! I'm your personal AI assistant. Here's what I can do:

## Quick Start
- **Ask me anything** - I can answer questions, write content, analyze data, and more
- **Skills** - I have specialized skills for common tasks. Say "what skills do you have?" to see them
- **Memory** - I remember things across our conversations. Tell me important facts and I'll keep them

## Tips
- Be specific in your requests for better results
- Say "remember that..." to save important information
- Say "what do you know about..." to query my memory
- I learn your preferences over time - just tell me if you want things done differently

## Need Help?
Just ask "help" or "what can you do?" anytime.
```

### Step 6: Initialize rate limits file

Write the following to `~/.openclaw/workspace/users/rate-limits.json`:

```json
{
  "schema_version": "1.0",
  "created_at": "<current ISO timestamp>",
  "limits": {}
}
```

### Step 7: Add HEARTBEAT.md instructions

Read `~/.openclaw/workspace/HEARTBEAT.md` and append the following section:

```markdown
## Multi-User System (from module 08)

This instance supports multiple users. User registry: `users/registry.json`

On each incoming message:
1. Identify which user/bot the message came from
2. Load their HEARTBEAT.md overlay from `users/<username>/HEARTBEAT.md`
3. Load their MEMORY.md from `users/<username>/MEMORY.md`
4. Check rate limits in `users/rate-limits.json`
5. Use their skill directory (+ shared skills in `users/_shared/skills/`)

Admin commands: "list users", "add user", "remove user", "user stats", "switch to <username>"
```

### Step 8: Update setup_state.json

Read `~/.openclaw/workspace/setup_state.json` and update the `08-multi-user` entry:

```json
{
  "status": "installed",
  "version": "1.0.0",
  "installed_at": "<current ISO timestamp>",
  "updated_at": "<current ISO timestamp>",
  "config": {
    "registry_path": "~/.openclaw/workspace/users/registry.json",
    "user_manager_skill": "user-manager",
    "shared_skills_path": "~/.openclaw/workspace/users/_shared/skills/",
    "admin_user": "<admin username from Step 2>",
    "total_users": 1
  },
  "errors": []
}
```

---

## POST-CHECK

Verify all files exist and are valid:

1. Run: `ls ~/.openclaw/workspace/users/registry.json` - Must exist
2. Run: `python3 -c "import json; d=json.load(open('$HOME/.openclaw/workspace/users/registry.json')); print(len(d['users']), 'users registered')"` - Should show at least 1 user
3. Run: `ls ~/.openclaw/workspace/skills/user-manager/SKILL.md` - Must exist
4. Run: `ls ~/.openclaw/workspace/users/_shared/skills/getting-started/SKILL.md` - Must exist
5. Run: `python3 -c "import json; json.load(open('$HOME/.openclaw/workspace/users/rate-limits.json'))"` - Must be valid JSON
6. Run: `grep "Multi-User System" ~/.openclaw/workspace/HEARTBEAT.md` - Should find the section
7. Verify setup_state.json updated:
   ```
   python3 -c "import json; d=json.load(open('$HOME/.openclaw/workspace/setup_state.json')); print(d['modules']['08-multi-user']['status'])"
   ```
   Expected output: `installed`

If any check fails, report the error and ask the user how to proceed.

---

## ROLLBACK

To completely remove Multi-User support:

```bash
# Safety: back up user data first
tar -czf ~/openclaw-users-backup-$(date +%Y%m%d).tar.gz ~/.openclaw/workspace/users/

# Remove user management
rm -rf ~/.openclaw/workspace/users/
rm -rf ~/.openclaw/workspace/skills/user-manager/
```

Remove the "Multi-User System" section from `~/.openclaw/workspace/HEARTBEAT.md`.

Then update `setup_state.json`:
```json
{
  "08-multi-user": {
    "status": "not_installed",
    "version": null,
    "installed_at": null,
    "updated_at": null,
    "config": {},
    "errors": []
  }
}
```

Note: The rollback creates a backup tarball at `~/openclaw-users-backup-<date>.tar.gz` before deleting. Individual user Telegram bots will need to be manually disabled via BotFather (`/deletebot`).
