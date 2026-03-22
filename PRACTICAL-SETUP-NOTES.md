# Practical Setup Notes for OpenClaw 2026.3.13

This repo was written as a modular self-setup system, but the real install/debug session exposed a few pain points. Read this once before running modules.

## 0) Best current entrypoint

Use the repo through OpenClaw **after** your base Telegram bot is already working.

Good first message to your bot:

```text
Read /path/to/openclaw-ultimate-setup/SETUP.md and follow it.
Before installing any modules, show me the practical prerequisites checklist and confirm host prep.
```

## 1) Do host-level prep once, early

The biggest source of friction was repeated sudo prompts and partial PostgreSQL setup during module 04. Fix that by batching **all host-level work first**.

### Recommended one-time host prep

Run these yourself, or have OpenClaw do them **after** you enable elevated mode.

**Ubuntu/Debian:**

```bash
sudo apt update
sudo apt install -y \
  git curl build-essential python3-pip python3-venv libpq-dev \
  postgresql postgresql-contrib
# Install pgvector for your PostgreSQL version (check with: pg_config --version)
sudo apt install -y postgresql-17-pgvector || sudo apt install -y postgresql-16-pgvector || sudo apt install -y postgresql-14-pgvector
sudo systemctl enable --now postgresql
python3 -m pip install --user --upgrade pip psycopg2-binary
sudo -u postgres psql -c "CREATE DATABASE openclaw_memory;" 2>/dev/null || true
```

**macOS (Homebrew):**

```bash
brew install postgresql@17 pgvector
brew services start postgresql@17
pip3 install psycopg2-binary
createdb openclaw_memory 2>/dev/null || true
```

If `CREATE EXTENSION vector;` still fails, verify that the pgvector package matches your PostgreSQL major version.

### Why do this first?

Because modules 01 and 04 are the main places where package installs, Python deps, PostgreSQL service state, and local user permissions collide. Doing it once avoids repeated approval loops and half-configured DB state.

## 2) Elevated mode and exec approvals in 2026.3.13

Old guidance that says “just use sudo” is incomplete for current OpenClaw.

### For multi-step system changes

In Telegram, switch the session to full elevated mode first:

```text
/elevated full
```

That allows the agent to request elevated exec cleanly during the setup session.

### When OpenClaw asks for approval

Use the exact command it gives you, for example:

```text
/approve <id> allow-once
```

or

```text
/approve <id> allow-always
```

Do **not** invent or rotate approval codes manually; use the concrete `/approve ...` command from the pending request.

### Enable Telegram-native exec approvals

If approvals are not showing up in chat, enable them in your OpenClaw config for the Telegram account you use with this setup.

Minimal shape:

```json
{
  "operator": {
    "approvals": {
      "exec": {
        "enabled": true,
        "mode": "session"
      }
    }
  },
  "channels": {
    "telegram": {
      "accounts": {
        "default": {
          "execApprovals": {
            "enabled": true,
            "approvers": [123456789],
            "target": "dm"
          }
        }
      }
    }
  }
}
```

Notes:
- `approvers` should be your numeric Telegram user ID(s).
- `target` can be `dm`, `channel`, or `both`.
- If chat approvals are still disabled, approve from the Control UI / terminal UI and fix config before retrying the module.

## 3) Coding profile / Control UI / config sanity

### Coding profile

For this repo, the most practical agent preset is the built-in **Solo Developer** shape (Coder + QA Engineer + Writer). The repo’s agent module already includes it. If you want a low-overhead daily driver, start there instead of the full 15-agent roster.

### Control UI

On 2026.3.13 the user-facing entrypoint is:

```bash
openclaw dashboard
```

That opens the current Control UI session with your token. Use it for:
- checking pending exec approvals if Telegram approvals are misconfigured
- validating agents, crons, and mission-control output
- sanity-checking whether the gateway is healthy before blaming a module

### Config sanity checks

Useful commands before or after setup:

```bash
openclaw config validate
openclaw status
openclaw health
openclaw gateway status
```

If setup keeps failing in weird ways, run those first.

## 4) Gemini API key: what to do, exactly

Module 04 uses Gemini embeddings. The missing piece was not “what variable name?” but **where to get the key and when to add it**.

### Get the key

1. Go to https://aistudio.google.com
2. Sign in
3. Open **Get API key** / API key management
4. Create a key for Gemini API use

### Make it available

Fastest path for the vector-memory scripts in this repo:

```bash
echo 'export GEMINI_API_KEY="YOUR_KEY_HERE"' >> ~/.bashrc
source ~/.bashrc
```

If you use zsh, use `~/.zshrc` instead.

Then verify:

```bash
printf '%s
' "$GEMINI_API_KEY" | sed 's/./*/g'
```

If you prefer OpenClaw-managed secrets, use `openclaw secrets configure`, but the scripts in this repo still expect `GEMINI_API_KEY` in the environment.

## 5) Other friction points we actually hit

- **README made module 04 sound optional-but-smooth.** In practice, it is the sharpest module because PostgreSQL, pgvector, Python packages, and API keys all meet there.
- **Mission Control needed clearer access guidance.** The modern command is `openclaw dashboard`.
- **Approval UX needed current wording.** The important commands are `/elevated full` and the exact `/approve <id> ...` returned by OpenClaw.
- **Control/config checks were under-emphasized.** `openclaw config validate`, `status`, and `health` catch a lot before you burn time debugging module text.
- **Telegram exec approvals require config, not hope.** If the bot says approvals are disabled, fix config first instead of retrying the same failing step.

## 6) Suggested install order, practically

1. Do the host prep block above.
2. Confirm OpenClaw itself is healthy.
3. Install `01`, `04`, and `05` only after approvals/config are working.
4. Install `06` with the **Solo Developer** preset unless you know you need a larger team.
5. Add the rest incrementally.
