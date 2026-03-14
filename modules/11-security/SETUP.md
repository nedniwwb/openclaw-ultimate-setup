# Module 11: Security & Access Control

**Version:** 1.0.0
**Dependencies:** none
**Description:** Hardens OpenClaw security with Telegram user whitelisting, command rate limiting, audit logging, sensitive data protection, and API key management.

---

## PRE-CHECK

Before installing this module, verify the following:

1. OpenClaw is running and responsive via Telegram
2. `~/.openclaw/workspace/` exists
3. `~/.openclaw/workspace/HEARTBEAT.md` exists
4. `~/.openclaw/workspace/skills/` directory exists
5. Ask the user for their Telegram user ID (numeric) to seed the whitelist. They can find it by messaging @userinfobot on Telegram or checking their OpenClaw config.

If any check fails, report it to the user and ask how to proceed.

---

## INSTALLATION STEPS

### Step 1: Create directory structure

```bash
mkdir -p ~/.openclaw/workspace/skills/security
mkdir -p ~/.openclaw/workspace/security
mkdir -p ~/.openclaw/workspace/logs/audit
```

### Step 2: Create the Telegram user whitelist

Write the following to `~/.openclaw/workspace/security/whitelist.json`:

```json
{
  "schema_version": "1.0.0",
  "description": "Telegram user IDs allowed to interact with OpenClaw",
  "updated_at": null,
  "whitelist": [
    {
      "telegram_id": "<USER_TELEGRAM_ID>",
      "name": "<USER_NAME>",
      "role": "admin",
      "added_at": "<current ISO timestamp>",
      "added_by": "setup"
    }
  ],
  "notes": "Role values: admin (full access), user (standard access), readonly (can query but not modify)"
}
```

Replace `<USER_TELEGRAM_ID>` with the actual Telegram user ID provided by the user. Replace `<USER_NAME>` with the user's name. Set timestamps to current ISO time.

### Step 3: Create rate limiting configuration

Write the following to `~/.openclaw/workspace/security/rate-limits.json`:

```json
{
  "schema_version": "1.0.0",
  "description": "Rate limiting configuration for OpenClaw commands",
  "updated_at": null,
  "global_limits": {
    "max_messages_per_minute": 10,
    "max_tokens_per_hour": 500000,
    "cooldown_seconds": 30,
    "cooldown_message": "Rate limit reached. Please wait {remaining} seconds before sending another message."
  },
  "per_role_limits": {
    "admin": {
      "max_messages_per_minute": 20,
      "max_tokens_per_hour": 1000000,
      "cooldown_seconds": 10
    },
    "user": {
      "max_messages_per_minute": 10,
      "max_tokens_per_hour": 500000,
      "cooldown_seconds": 30
    },
    "readonly": {
      "max_messages_per_minute": 5,
      "max_tokens_per_hour": 100000,
      "cooldown_seconds": 60
    }
  },
  "exempt_commands": [
    "status",
    "help",
    "ping"
  ]
}
```

### Step 4: Create sensitive data patterns configuration

Write the following to `~/.openclaw/workspace/security/sensitive-patterns.json`:

```json
{
  "schema_version": "1.0.0",
  "description": "Patterns to detect and redact sensitive data in outgoing messages",
  "updated_at": null,
  "patterns": [
    {
      "name": "api_key_generic",
      "pattern": "(?i)(api[_-]?key|apikey)[\\s]*[=:][\\s]*['\"]?([a-zA-Z0-9_\\-]{20,})['\"]?",
      "replacement": "[REDACTED_API_KEY]",
      "enabled": true
    },
    {
      "name": "openai_key",
      "pattern": "sk-[a-zA-Z0-9]{20,}",
      "replacement": "[REDACTED_OPENAI_KEY]",
      "enabled": true
    },
    {
      "name": "anthropic_key",
      "pattern": "sk-ant-[a-zA-Z0-9\\-]{20,}",
      "replacement": "[REDACTED_ANTHROPIC_KEY]",
      "enabled": true
    },
    {
      "name": "telegram_bot_token",
      "pattern": "[0-9]{8,10}:[A-Za-z0-9_\\-]{35}",
      "replacement": "[REDACTED_BOT_TOKEN]",
      "enabled": true
    },
    {
      "name": "password_in_url",
      "pattern": "://[^:]+:([^@]+)@",
      "replacement": "://****:****@",
      "enabled": true
    },
    {
      "name": "aws_access_key",
      "pattern": "AKIA[0-9A-Z]{16}",
      "replacement": "[REDACTED_AWS_KEY]",
      "enabled": true
    },
    {
      "name": "private_key_block",
      "pattern": "-----BEGIN (RSA |EC |DSA )?PRIVATE KEY-----",
      "replacement": "[REDACTED_PRIVATE_KEY]",
      "enabled": true
    },
    {
      "name": "jwt_token",
      "pattern": "eyJ[a-zA-Z0-9_\\-]+\\.eyJ[a-zA-Z0-9_\\-]+\\.[a-zA-Z0-9_\\-]+",
      "replacement": "[REDACTED_JWT]",
      "enabled": true
    },
    {
      "name": "generic_secret",
      "pattern": "(?i)(secret|password|passwd|token)[\\s]*[=:][\\s]*['\"]?([a-zA-Z0-9_\\-!@#$%^&*]{8,})['\"]?",
      "replacement": "[REDACTED_SECRET]",
      "enabled": true
    }
  ],
  "sensitive_files": [
    "~/.env",
    "~/.ssh/",
    "~/.gnupg/",
    "~/.openclaw/config.json",
    "~/.openclaw/workspace/security/api-keys.json",
    "**/credentials*",
    "**/.env*",
    "**/secrets*"
  ],
  "warn_on_access": true
}
```

### Step 5: Create API key management template

Write the following to `~/.openclaw/workspace/security/api-keys.json`:

```json
{
  "schema_version": "1.0.0",
  "description": "API key registry (TEMPLATE ONLY - do not store actual keys here, use environment variables)",
  "updated_at": null,
  "important": "Store actual API keys in environment variables or OpenClaw's built-in secrets manager. This file only tracks metadata.",
  "keys": [
    {
      "name": "openai",
      "env_variable": "OPENAI_API_KEY",
      "provider": "OpenAI",
      "added_at": null,
      "last_rotated": null,
      "rotation_reminder_days": 90,
      "usage_notes": "Used for GPT models via OpenClaw"
    },
    {
      "name": "anthropic",
      "env_variable": "ANTHROPIC_API_KEY",
      "provider": "Anthropic",
      "added_at": null,
      "last_rotated": null,
      "rotation_reminder_days": 90,
      "usage_notes": "Used for Claude models via OpenClaw"
    }
  ],
  "rotation_check_cron": "0 9 1 * *"
}
```

### Step 6: Create the audit log initialization

Write the following to `~/.openclaw/workspace/logs/audit/README.md`:

```
Audit Log Directory
===================

This directory contains security audit logs for OpenClaw.

Log format: audit-YYYY-MM-DD.jsonl (one JSON object per line)

Each log entry contains:
- timestamp: ISO 8601 timestamp
- user_id: Telegram user ID
- user_name: Telegram display name
- action: what was done (command, skill_invoke, file_modify, etc.)
- details: action-specific details
- ip: (if available)

Retention policy:
- Keep detailed logs for 30 days
- Archive older logs (compressed) for 90 days
- Delete archives older than 90 days

Log rotation is handled by the system maintenance cron (module 09).
```

### Step 7: Create the security skill

Write the following to `~/.openclaw/workspace/skills/security/SKILL.md`:

```markdown
---
name: security
description: >
  Security management for OpenClaw. Manages user whitelist, rate limits,
  audit logs, sensitive data patterns, and API keys. Triggers: "security
  check", "list users", "whitelist", "audit log", "rate limit", "check keys".
version: 1.0.0
---

# Security & Access Control

You are the security management skill. You help the user manage access control, view audit logs, check for sensitive data exposure, and manage API keys.

## Commands You Handle

### Whitelist Management
When the user says "add user", "whitelist user", "remove user", or similar:
- Read `~/.openclaw/workspace/security/whitelist.json`
- For "add user [telegram_id] [name]": add a new entry with role "user" (or specified role)
- For "remove user [telegram_id]": remove the entry (require confirmation, never remove the last admin)
- For "list users" or "who has access": show all whitelisted users with roles
- Always save with updated timestamp

### Audit Log
When the user says "show audit log", "who did what", "recent activity", or similar:
- Read the latest audit log file from `~/.openclaw/workspace/logs/audit/`
- Show recent entries in a readable format
- Support filtering: "show audit log for today", "show file modifications"
- Show entry count and date range

### Security Check
When the user says "security check", "security audit", "am I secure", or similar:
- Verify whitelist.json exists and has at least one admin
- Verify rate-limits.json exists and has reasonable values
- Check if sensitive-patterns.json is configured
- Check if api-keys.json has rotation reminders due
- Check audit log directory permissions
- Report overall security posture

### Rate Limit Management
When the user says "change rate limit", "set rate limit", or similar:
- Read `~/.openclaw/workspace/security/rate-limits.json`
- Update the specified limits
- Validate values are reasonable (warn if limits are very high)
- Save with updated timestamp

### API Key Management
When the user says "list API keys", "key rotation", "check keys", or similar:
- Read `~/.openclaw/workspace/security/api-keys.json`
- Show registered keys (names and env variables only, never actual values)
- Check if any keys are overdue for rotation
- Help add new key entries to the registry

### Sensitive Pattern Management
When the user says "add sensitive pattern", "test redaction", or similar:
- Read `~/.openclaw/workspace/security/sensitive-patterns.json`
- Add, edit, or remove patterns
- Test a pattern against sample text to verify it works
- Show currently configured patterns

## Security Configuration Files
- Whitelist: `~/.openclaw/workspace/security/whitelist.json`
- Rate limits: `~/.openclaw/workspace/security/rate-limits.json`
- Sensitive patterns: `~/.openclaw/workspace/security/sensitive-patterns.json`
- API keys: `~/.openclaw/workspace/security/api-keys.json`
- Audit logs: `~/.openclaw/workspace/logs/audit/`

## Important Security Rules
1. NEVER display actual API key values - only show names and env variable references
2. NEVER remove the last admin from the whitelist
3. ALWAYS require confirmation before destructive actions (removing users, clearing logs)
4. Log all security-related actions to the audit log
5. When scanning for sensitive data, NEVER output the matched sensitive content
```

### Step 8: Add HEARTBEAT.md security section

Read `~/.openclaw/workspace/HEARTBEAT.md`. Append the following section:

```markdown

## SECURITY RULES
Security module is active. Follow these rules at all times:
1. **User verification**: Only respond to whitelisted Telegram users (see security/whitelist.json)
2. **Sensitive data**: NEVER include API keys, passwords, tokens, or private keys in responses. The sensitive-patterns.json file defines patterns to watch for.
3. **File access**: Be cautious when accessing files listed in sensitive-patterns.json sensitive_files list. Warn before reading them.
4. **Audit trail**: All commands and file modifications should be logged to the audit log.
5. **Rate awareness**: Respect rate limits defined in security/rate-limits.json.
6. Security skill location: `~/.openclaw/workspace/skills/security/SKILL.md`
7. To manage security, the user can say "security check", "list users", "show audit log", etc.
```

### Step 9: Update setup state

Read `~/.openclaw/workspace/setup_state.json`. Update the `11-security` entry:
- Set `status` to `installed`
- Set `version` to `1.0.0`
- Set `installed_at` to current ISO timestamp
- Set `updated_at` to current ISO timestamp
- Clear `errors` array

Save the file.

---

## POST-CHECK

After installation, verify the following:

1. `~/.openclaw/workspace/skills/security/SKILL.md` exists and is readable
2. `~/.openclaw/workspace/security/whitelist.json` exists and contains at least one admin user
3. `~/.openclaw/workspace/security/rate-limits.json` exists and is valid JSON
4. `~/.openclaw/workspace/security/sensitive-patterns.json` exists and is valid JSON
5. `~/.openclaw/workspace/security/api-keys.json` exists and is valid JSON
6. `~/.openclaw/workspace/logs/audit/` directory exists
7. HEARTBEAT.md contains the "SECURITY RULES" section
8. `setup_state.json` shows `11-security` as `installed` with version `1.0.0`

Report results to the user:
```
Module 11: Security & Access Control - Installation Complete

Installed:
  - Security skill (skills/security/SKILL.md)
  - User whitelist (security/whitelist.json) - 1 admin user configured
  - Rate limiting (security/rate-limits.json)
  - Sensitive data patterns (security/sensitive-patterns.json) - 9 patterns configured
  - API key registry (security/api-keys.json) - template only, no actual keys
  - Audit log directory (logs/audit/)
  - HEARTBEAT.md updated with security rules

Security Status:
  - Whitelisted users: 1 (admin)
  - Rate limit: 20 msg/min (admin), 10 msg/min (user)
  - Sensitive patterns: 9 active detection rules
  - Audit logging: ready

Commands available:
  - "security check" - run a security audit
  - "list users" - show whitelisted users
  - "add user [id] [name]" - whitelist a new user
  - "show audit log" - view recent activity
  - "check keys" - check API key rotation status
```

---

## ROLLBACK

To completely remove this module:

1. Delete the security skill:
   ```bash
   rm -rf ~/.openclaw/workspace/skills/security
   ```

2. Delete security configuration files:
   ```bash
   rm -rf ~/.openclaw/workspace/security
   ```

3. Optionally delete audit logs:
   ```bash
   rm -rf ~/.openclaw/workspace/logs/audit
   ```

4. Remove the "SECURITY RULES" section from `~/.openclaw/workspace/HEARTBEAT.md`

5. Update `~/.openclaw/workspace/setup_state.json`:
   - Set `11-security` status to `not_installed`
   - Set version to `null`
