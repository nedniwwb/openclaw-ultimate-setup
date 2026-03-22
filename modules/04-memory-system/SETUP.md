# Module: Memory System - Vector DB + Smart Loading + Auto-Curation

**Version:** 1.0.0
**Dependencies:** none
**Description:** Installs the complete six-layer memory system: Daily Notes, MEMORY.md upgrade, projects.md registry, Vector DB with pgvector, smart HEARTBEAT.md loading, and twice-weekly auto-curation cron. Each layer is independently installable. If PostgreSQL is unavailable, Layer 4 is skipped gracefully.

---

## PRE-CHECK

Check the current state of each layer before installation:

```bash
echo "=== Memory System Pre-Check ==="

# Layer 1: Daily Notes
if [ -d ~/.openclaw/workspace/memory ]; then
  NOTE_COUNT=$(ls ~/.openclaw/workspace/memory/*.md 2>/dev/null | wc -l)
  echo "Layer 1 (Daily Notes): directory exists, $NOTE_COUNT note files found"
else
  echo "Layer 1 (Daily Notes): NOT INSTALLED"
fi

# Layer 2: MEMORY.md
if [ -f ~/.openclaw/workspace/MEMORY.md ]; then
  LINES=$(wc -l < ~/.openclaw/workspace/MEMORY.md)
  echo "Layer 2 (MEMORY.md): exists, $LINES lines"
  grep -q "Memory System" ~/.openclaw/workspace/MEMORY.md && echo "  - Memory System section: present" || echo "  - Memory System section: missing"
else
  echo "Layer 2 (MEMORY.md): NOT INSTALLED"
fi

# Layer 3: projects.md
if [ -f ~/.openclaw/workspace/memory/projects.md ]; then
  echo "Layer 3 (projects.md): exists"
else
  echo "Layer 3 (projects.md): NOT INSTALLED"
fi

# Layer 4: Vector DB
which psql >/dev/null 2>&1 && echo "Layer 4 (Vector DB): PostgreSQL available" || echo "Layer 4 (Vector DB): PostgreSQL NOT AVAILABLE (will skip)"
if [ -d ~/.openclaw/workspace/skills/vector-memory ]; then
  echo "  - vector-memory skill: exists"
else
  echo "  - vector-memory skill: NOT INSTALLED"
fi

# Layer 5: Smart HEARTBEAT.md
if [ -f ~/.openclaw/workspace/HEARTBEAT.md ]; then
  grep -q "SMART MEMORY LOADING" ~/.openclaw/workspace/HEARTBEAT.md && echo "Layer 5 (Smart Loading): present in HEARTBEAT.md" || echo "Layer 5 (Smart Loading): NOT in HEARTBEAT.md"
else
  echo "Layer 5 (Smart Loading): HEARTBEAT.md does not exist"
fi

# Layer 6: Auto-curation cron
echo "Layer 6 (Auto-curation): Check OpenClaw cron list manually"

echo "=== Pre-Check Complete ==="
```

---

## INSTALLATION STEPS

**IMPORTANT:** Each layer is independently installable. Execute layers in order, but if any layer fails, continue with the next one. Report partial success at the end.

---

### Layer 1: Daily Notes System

This layer ensures the memory directory exists and that OpenClaw writes daily session notes automatically.

#### Step 1.1: Create the memory directory

```bash
mkdir -p ~/.openclaw/workspace/memory
```

#### Step 1.2: Verify or configure daily note writing

Read `~/.openclaw/workspace/HEARTBEAT.md`. Check if it already contains instructions for writing daily notes (look for "daily note", "YYYY-MM-DD.md", or "session log").

If daily note writing is NOT configured, add the following block to HEARTBEAT.md (append, do not overwrite):

```markdown
## Daily Notes (every session)
At the end of each conversation, write a daily note to:
  ~/.openclaw/workspace/memory/YYYY-MM-DD.md
where YYYY-MM-DD is today's date.

Include in each daily note:
- Date and approximate session time
- Key topics discussed
- Decisions made
- Tasks completed
- Important information the user shared
- Action items or follow-ups

If a note for today already exists, append to it (don't overwrite). Use a
horizontal rule (---) to separate sessions within the same day.
```

If HEARTBEAT.md does not exist, create it with this content.

#### Step 1.3: Create a sample daily note (if none exist)

If no daily notes exist yet (`ls ~/.openclaw/workspace/memory/*.md` returns nothing relevant), create a seed note:

```bash
cat > ~/.openclaw/workspace/memory/$(date +%Y-%m-%d).md << 'EOF'
# Session Notes

## Memory System Installation
- Installed the OpenClaw memory system (6-layer architecture)
- Daily notes will be written automatically at the end of each session
- This is the first daily note created by the memory system
EOF
```

---

### Layer 2: MEMORY.md Upgrade

This layer upgrades MEMORY.md with a structured format optimized for efficient loading.

#### Step 2.1: Read current MEMORY.md

Read `~/.openclaw/workspace/MEMORY.md` in full. Note all existing content - it will be preserved.

#### Step 2.2: Add the Memory System section

If a section called "## Memory System" does not already exist in MEMORY.md, add the following section (append to the file, do not overwrite existing content):

```markdown
## Memory System
- Daily notes: memory/YYYY-MM-DD.md - raw session logs, written automatically, load on-demand
- MEMORY.md: curated long-term brain - load every heartbeat (~3K tokens)
- projects.md: compact project registry - load every heartbeat (~1K tokens)
- Vector DB: PostgreSQL + pgvector, semantic search via AI embeddings
- Smart loading: only projects.md + MEMORY.md at startup. Daily notes + vector search = on-demand only. Saves ~80% token cost vs loading everything.
```

#### Step 2.3: Update the date

Find the "Last updated" line in MEMORY.md (if it exists) and update it to today's date. If no such line exists, add one near the top of the file:

```markdown
*Last updated: YYYY-MM-DD*
```

Use today's actual date.

---

### Layer 3: projects.md Compact Registry

This layer creates a compact project registry that loads at every heartbeat for fast context.

#### Step 3.1: Gather project information

Read all files in `~/.openclaw/workspace/memory/` to understand what projects, clients, and tools are already documented.

Also read MEMORY.md for any project references.

#### Step 3.2: Create or update projects.md

Write to `~/.openclaw/workspace/memory/projects.md`:

If you found project information in the existing files, compile it into the format below. If you cannot find enough information, ask the user:

> "What are your 3 to 5 most active projects right now? Give me the name, what it does, and the URL if it is live."

**Target format (keep under 80 lines):**

```markdown
# Active Projects

| Project | Status | Stack | URL | Notes |
|---------|--------|-------|-----|-------|
| [name] | [live/in-progress/blocked] | [brief stack] | [url or n/a] | [key note] |

## Project Details

### [Project Name]
- **Status:** [status]
- **Location:** [file path on disk]
- **Stack:** [technologies]
- **Current focus:** [what's being worked on]
- **Blockers:** [if any]
```

---

### Layer 4: Vector DB (PostgreSQL + pgvector)

**IMPORTANT:** This layer is where most real-world setup friction happens. Do **not** drip-feed sudo prompts and partial DB setup across multiple steps. Batch host prep first, then come back here. If PostgreSQL or pgvector is unavailable, skip this layer and continue with Layers 5-6.

#### Step 4.1: Confirm one-time host prep is done

Check for all of these before continuing:

```bash
which psql >/dev/null 2>&1 && echo "psql: OK" || echo "psql: MISSING"
python3 -c "import psycopg2" >/dev/null 2>&1 && echo "psycopg2: OK" || echo "psycopg2: MISSING"
systemctl is-active postgresql 2>/dev/null || true
```

If any of those are missing, stop and do the whole prerequisite block in one go:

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

If `CREATE EXTENSION vector;` still fails after this, verify that the pgvector package matches your PostgreSQL major version.

For OpenClaw 2026.3.13, if the agent needs to run these commands through Telegram, the user should first send `/elevated full` and then approve any pending exec using the exact `/approve <id> ...` command OpenClaw returns.

#### Step 4.2: Create the vector-memory skill directory

```bash
mkdir -p ~/.openclaw/workspace/skills/vector-memory/scripts/
```

#### Step 4.3: Install the four Python scripts

Write each of the following 4 files exactly as shown.

**FILE 1:** `~/.openclaw/workspace/skills/vector-memory/scripts/memory_flush.py`

```python
#!/usr/bin/env python3
"""Flush daily memory files into vector database."""
import argparse, glob, hashlib, json, os, re, sys, urllib.request
import psycopg2

DB = "dbname=openclaw_memory"
GEMINI_KEY = os.environ.get("GEMINI_API_KEY", "")
EMBED_MODEL = "gemini-embedding-001"
WORKSPACE = os.path.expanduser("~/.openclaw/workspace")
MEMORY_DIR = os.path.join(WORKSPACE, "memory")
FLUSH_TRACKER = os.path.join(MEMORY_DIR, "vector-flush-tracker.json")

def get_embedding(text):
    url = f"https://generativelanguage.googleapis.com/v1beta/models/{EMBED_MODEL}:embedContent?key={GEMINI_KEY}"
    payload = json.dumps({"model": f"models/{EMBED_MODEL}", "content": {"parts": [{"text": text}]}, "outputDimensionality": 768}).encode()
    req = urllib.request.Request(url, data=payload, headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req) as resp:
        return json.loads(resp.read())["embedding"]["values"]

def load_tracker():
    if os.path.exists(FLUSH_TRACKER):
        with open(FLUSH_TRACKER) as f: return json.load(f)
    return {"flushed_files": {}}

def save_tracker(t):
    with open(FLUSH_TRACKER, "w") as f: json.dump(t, f, indent=2)

def chunk_markdown(text, source_file):
    chunks, current_section, current_text = [], "", []
    for line in text.split("\n"):
        if re.match(r'^#{1,3}\s', line):
            if current_text:
                content = "\n".join(current_text).strip()
                if len(content) > 20:
                    chunks.append({"text": content, "label": current_section.strip("# ").strip(), "source_file": source_file})
            current_section, current_text = line, [line]
        else:
            current_text.append(line)
    if current_text:
        content = "\n".join(current_text).strip()
        if len(content) > 20:
            chunks.append({"text": content, "label": current_section.strip("# ").strip(), "source_file": source_file})
    return chunks

def file_hash(fp):
    with open(fp) as f: return hashlib.md5(f.read().encode()).hexdigest()

def flush(dry_run=False, force=False):
    tracker = load_tracker()
    conn = psycopg2.connect(DB) if not dry_run else None
    files = sorted(glob.glob(os.path.join(MEMORY_DIR, "*.md")))
    memory_md = os.path.join(WORKSPACE, "MEMORY.md")
    if os.path.exists(memory_md): files.append(memory_md)
    total_stored = 0
    for filepath in files:
        fname = os.path.basename(filepath)
        fhash = file_hash(filepath)
        if not force and fname in tracker["flushed_files"] and tracker["flushed_files"][fname] == fhash:
            continue
        with open(filepath) as f: content = f.read()
        chunks = chunk_markdown(content, fname)
        if dry_run:
            print(f"[DRY RUN] {fname}: {len(chunks)} chunks")
            continue
        cur = conn.cursor()
        cur.execute("DELETE FROM memories WHERE metadata->>'source_file' = %s", (fname,))
        for chunk in chunks:
            embedding = get_embedding(chunk["text"])
            vec_str = "[" + ",".join(str(v) for v in embedding) + "]"
            cur.execute("INSERT INTO memories (text, label, category, source, embedding, metadata) VALUES (%s,%s,%s,%s,%s::vector,%s)",
                (chunk["text"], chunk["label"], "daily-note", "flush", vec_str, json.dumps({"source_file": fname})))
            total_stored += 1
        conn.commit(); cur.close()
        tracker["flushed_files"][fname] = fhash
        print(f"[FLUSHED] {fname}: {len(chunks)} chunks stored")
    if conn: conn.close()
    save_tracker(tracker)
    print(json.dumps({"total_stored": total_stored, "files_processed": len(files)}))

if __name__ == "__main__":
    p = argparse.ArgumentParser()
    p.add_argument("--dry-run", action="store_true")
    p.add_argument("--force", action="store_true")
    args = p.parse_args()
    flush(args.dry_run, args.force)
```

**FILE 2:** `~/.openclaw/workspace/skills/vector-memory/scripts/memory_search.py`

```python
#!/usr/bin/env python3
"""Search memories by semantic similarity."""
import argparse, json, os, urllib.request
import psycopg2

DB = "dbname=openclaw_memory"
GEMINI_KEY = os.environ.get("GEMINI_API_KEY", "")
EMBED_MODEL = "gemini-embedding-001"

def get_embedding(text):
    url = f"https://generativelanguage.googleapis.com/v1beta/models/{EMBED_MODEL}:embedContent?key={GEMINI_KEY}"
    payload = json.dumps({"model": f"models/{EMBED_MODEL}", "content": {"parts": [{"text": text}]}, "outputDimensionality": 768}).encode()
    req = urllib.request.Request(url, data=payload, headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req) as resp:
        return json.loads(resp.read())["embedding"]["values"]

def search(query, limit=5, category=None, min_score=0.0):
    embedding = get_embedding(query)
    vec_str = "[" + ",".join(str(v) for v in embedding) + "]"
    sql = "SELECT id, text, label, category, source, created_at, 1-(embedding<=>%s::vector) as similarity FROM memories"
    params = [vec_str, vec_str, limit]
    if category:
        sql += " WHERE category=%s"
        params = [vec_str, vec_str, category, limit]
    sql += " ORDER BY embedding<=>%s::vector LIMIT %s"
    conn = psycopg2.connect(DB)
    cur = conn.cursor()
    cur.execute(sql, params)
    results = [{"id": r[0], "text": r[1], "label": r[2], "category": r[3], "source": r[4], "created_at": r[5].isoformat(), "similarity": round(float(r[6]),4)} for r in cur.fetchall() if float(r[6]) >= min_score]
    cur.close(); conn.close()
    print(json.dumps({"query": query, "count": len(results), "results": results}, indent=2))

if __name__ == "__main__":
    p = argparse.ArgumentParser()
    p.add_argument("query")
    p.add_argument("--limit", "-n", type=int, default=5)
    p.add_argument("--category", "-c", default=None)
    p.add_argument("--min-score", type=float, default=0.3)
    args = p.parse_args()
    search(args.query, args.limit, args.category, args.min_score)
```

**FILE 3:** `~/.openclaw/workspace/skills/vector-memory/scripts/memory_store.py`

```python
#!/usr/bin/env python3
"""Store a memory with vector embedding."""
import argparse, json, os, urllib.request
import psycopg2

DB = "dbname=openclaw_memory"
GEMINI_KEY = os.environ.get("GEMINI_API_KEY", "")
EMBED_MODEL = "gemini-embedding-001"

def get_embedding(text):
    url = f"https://generativelanguage.googleapis.com/v1beta/models/{EMBED_MODEL}:embedContent?key={GEMINI_KEY}"
    payload = json.dumps({"model": f"models/{EMBED_MODEL}", "content": {"parts": [{"text": text}]}, "outputDimensionality": 768}).encode()
    req = urllib.request.Request(url, data=payload, headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req) as resp:
        return json.loads(resp.read())["embedding"]["values"]

def store(text, label=None, category=None, source="conversation", metadata=None):
    embedding = get_embedding(text)
    vec_str = "[" + ",".join(str(v) for v in embedding) + "]"
    conn = psycopg2.connect(DB)
    cur = conn.cursor()
    cur.execute("INSERT INTO memories (text,label,category,source,embedding,metadata) VALUES (%s,%s,%s,%s,%s::vector,%s) RETURNING id,created_at",
        (text, label, category, source, vec_str, json.dumps(metadata or {})))
    row = cur.fetchone()
    conn.commit(); cur.close(); conn.close()
    print(json.dumps({"id": row[0], "created_at": row[1].isoformat(), "label": label, "category": category, "text": text[:100]}))

if __name__ == "__main__":
    p = argparse.ArgumentParser()
    p.add_argument("text")
    p.add_argument("--label", "-l", default=None)
    p.add_argument("--category", "-c", default=None)
    p.add_argument("--source", "-s", default="conversation")
    p.add_argument("--meta", "-m", default=None)
    args = p.parse_args()
    store(args.text, args.label, args.category, args.source, json.loads(args.meta) if args.meta else None)
```

**FILE 4:** `~/.openclaw/workspace/skills/vector-memory/scripts/memory_forget.py`

```python
#!/usr/bin/env python3
"""Delete memories by id, category, or age."""
import argparse, json
import psycopg2
from datetime import datetime, timedelta

DB = "dbname=openclaw_memory"

def forget(id=None, category=None, older_than_days=None):
    conn = psycopg2.connect(DB)
    cur = conn.cursor()
    if id: cur.execute("DELETE FROM memories WHERE id=%s RETURNING id,text", (id,))
    elif category: cur.execute("DELETE FROM memories WHERE category=%s RETURNING id,text", (category,))
    elif older_than_days:
        cutoff = datetime.now() - timedelta(days=older_than_days)
        cur.execute("DELETE FROM memories WHERE created_at<%s RETURNING id,text", (cutoff,))
    else:
        print("Error: provide --id, --category, or --older-than"); return
    deleted = cur.fetchall()
    conn.commit(); cur.close(); conn.close()
    print(json.dumps({"deleted": len(deleted), "ids": [r[0] for r in deleted]}))

if __name__ == "__main__":
    p = argparse.ArgumentParser()
    p.add_argument("--id", type=int, default=None)
    p.add_argument("--category", default=None)
    p.add_argument("--older-than", type=int, default=None)
    args = p.parse_args()
    forget(args.id, args.category, args.older_than)
```

#### Step 4.4: Install Python dependency

```bash
pip3 install psycopg2-binary
```

#### Step 4.5: Set up the database

```bash
psql postgres -c "CREATE DATABASE openclaw_memory;" 2>/dev/null || echo "DB may already exist"
psql openclaw_memory -c "CREATE EXTENSION IF NOT EXISTS vector;"
psql openclaw_memory -c "CREATE TABLE IF NOT EXISTS memories (id SERIAL PRIMARY KEY, text TEXT NOT NULL, label TEXT, category TEXT, source TEXT, embedding vector(768), metadata JSONB DEFAULT '{}', created_at TIMESTAMPTZ DEFAULT NOW());"
psql openclaw_memory -c "CREATE INDEX IF NOT EXISTS memories_embedding_idx ON memories USING hnsw (embedding vector_cosine_ops);"
```

If the `CREATE EXTENSION` step fails, PostgreSQL is installed but the **pgvector extension package is missing**. Install it before continuing:
- Ubuntu/Debian: `sudo apt install -y postgresql-17-pgvector` (adjust `17` to match your PG major version from `pg_config --version`)
- macOS: `brew install pgvector`

Do not continue to the initial flush until pgvector is working.

#### Step 4.6: Check for Gemini API key

```bash
echo $GEMINI_API_KEY
```

If the `GEMINI_API_KEY` environment variable is empty or unset, ask the user:

> "Module 04 uses Google Gemini embeddings. Get a free key at https://aistudio.google.com → Get API key, then paste it here and I will configure `GEMINI_API_KEY` for the vector-memory scripts."

Once you have the key, add it to the user’s active shell profile:
- bash: `echo 'export GEMINI_API_KEY="THE_KEY_HERE"' >> ~/.bashrc && source ~/.bashrc`
- zsh: `echo 'export GEMINI_API_KEY="THE_KEY_HERE"' >> ~/.zshrc && source ~/.zshrc`

If the user prefers OpenClaw-managed secrets, mention `openclaw secrets configure`, but keep in mind the scripts in this module read `GEMINI_API_KEY` from the shell environment.

#### Step 4.7: Run the initial memory flush

```bash
python3 ~/.openclaw/workspace/skills/vector-memory/scripts/memory_flush.py
```

Report how many memories were stored.

---

### Layer 5: Smart HEARTBEAT.md Loading

This layer optimizes how OpenClaw loads context at the start of each session, reducing token usage by ~80%.

#### Step 5.1: Read current HEARTBEAT.md

Read `~/.openclaw/workspace/HEARTBEAT.md` in full.

#### Step 5.2: Add smart loading block

Add the following block at the **very top** of HEARTBEAT.md (above everything else). Do NOT remove any existing content:

```markdown
## SMART MEMORY LOADING (do this first, every heartbeat)
Before anything else, load context efficiently:
1. Read memory/projects.md - compact project registry (~1K tokens)
2. Read MEMORY.md - curated long-term memory (~3K tokens)
3. Only load daily notes (memory/YYYY-MM-DD.md) when asked about specific past work
4. Only run vector search when a specific question about past work comes up

This gives full context at ~10% of the token cost. Daily notes are archives, not runtime docs.
```

If this block already exists (check for "SMART MEMORY LOADING"), skip this step.

#### Step 5.3: Add vector memory flush to HEARTBEAT.md

Add this block near the bottom of HEARTBEAT.md (only if Layer 4 was installed):

```markdown
## Vector Memory Flush (every heartbeat)
Run: python3 ~/.openclaw/workspace/skills/vector-memory/scripts/memory_flush.py
If total_stored = 0, that is fine - means nothing new to embed.
```

---

### Layer 6: Twice-Weekly Auto-Curation Cron

This layer sets up an automated cron job that rewrites MEMORY.md twice per week, keeping it current and lean.

#### Step 6.1: Create the auto-curation cron

Use the OpenClaw cron tool to create a job with these settings:
- **Name:** "Twice-Weekly MEMORY.md Auto-Curation"
- **Schedule:** cron expression `0 5 * * 3,0` (Wednesday and Sunday at 5am local time)
- **Session target:** isolated
- **Model:** anthropic/claude-sonnet-4-20250514 (or available default model)
- **Delivery:** announce to chat when complete

**The cron agent message:**

```
Your job is to auto-curate MEMORY.md.

STEP 1: Find the 7 most recent daily note files. Run: ls ~/.openclaw/workspace/memory/*.md | sort | tail -10 then read each one.
STEP 2: Read current MEMORY.md in full.
STEP 3: Identify what is stale (old stats, outdated project info), what is new (decisions, clients, launches), and what should be removed.
STEP 4: Rewrite MEMORY.md with accurate, current information. Keep the same sections. Update numbers. Add new sections for major new things. Remove outdated info. Update the Last Updated date. Max 400 lines.
STEP 5: Run: python3 ~/.openclaw/workspace/skills/vector-memory/scripts/memory_flush.py
STEP 6: Update projects.md with any status changes you found.
Announce a brief summary when done.
```

If the OpenClaw cron tool is not available, provide the manual crontab alternative and inform the user that automatic curation will need to be triggered manually or configured separately.

### Step (all layers): Update module state

```bash
# Determine which layers were installed
LAYERS=""
[ -d ~/.openclaw/workspace/memory ] && LAYERS="${LAYERS}1,"
[ -f ~/.openclaw/workspace/MEMORY.md ] && LAYERS="${LAYERS}2,"
[ -f ~/.openclaw/workspace/memory/projects.md ] && LAYERS="${LAYERS}3,"
[ -d ~/.openclaw/workspace/skills/vector-memory ] && LAYERS="${LAYERS}4,"
grep -q "SMART MEMORY LOADING" ~/.openclaw/workspace/HEARTBEAT.md 2>/dev/null && LAYERS="${LAYERS}5,"
# Layer 6 (cron) check requires OpenClaw cron list
LAYERS="${LAYERS}6"

echo '{"module": "04-memory-system", "version": "1.0.0", "installed_at": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'", "layers_installed": ["'$(echo $LAYERS | sed 's/,/","/g')'"]}' > ~/.openclaw/workspace/memory/.memory-system-state.json
```

---

## POST-CHECK

Verify each layer individually and report partial success:

```bash
echo "=== Memory System Post-Check ==="
PASS=0
FAIL=0
SKIP=0

# Layer 1: Daily Notes
if [ -d ~/.openclaw/workspace/memory ]; then
  NOTE_COUNT=$(ls ~/.openclaw/workspace/memory/*.md 2>/dev/null | grep -v projects.md | wc -l)
  echo "PASS Layer 1: memory/ directory exists with $NOTE_COUNT daily notes"
  PASS=$((PASS+1))
else
  echo "FAIL Layer 1: memory/ directory missing"
  FAIL=$((FAIL+1))
fi

# Layer 2: MEMORY.md
if [ -f ~/.openclaw/workspace/MEMORY.md ]; then
  if grep -q "Memory System" ~/.openclaw/workspace/MEMORY.md; then
    echo "PASS Layer 2: MEMORY.md upgraded with Memory System section"
    PASS=$((PASS+1))
  else
    echo "WARN Layer 2: MEMORY.md exists but missing Memory System section"
    FAIL=$((FAIL+1))
  fi
else
  echo "FAIL Layer 2: MEMORY.md not found"
  FAIL=$((FAIL+1))
fi

# Layer 3: projects.md
if [ -f ~/.openclaw/workspace/memory/projects.md ]; then
  LINES=$(wc -l < ~/.openclaw/workspace/memory/projects.md)
  echo "PASS Layer 3: projects.md exists ($LINES lines)"
  PASS=$((PASS+1))
else
  echo "FAIL Layer 3: projects.md not found"
  FAIL=$((FAIL+1))
fi

# Layer 4: Vector DB
if [ -d ~/.openclaw/workspace/skills/vector-memory/scripts ]; then
  SCRIPTS=$(ls ~/.openclaw/workspace/skills/vector-memory/scripts/*.py 2>/dev/null | wc -l)
  if [ "$SCRIPTS" -eq 4 ]; then
    echo "PASS Layer 4: All 4 vector memory scripts installed"
    # Test DB connection
    if psql openclaw_memory -c "SELECT count(*) FROM memories;" 2>/dev/null; then
      echo "  - Database connection: OK"
    else
      echo "  - Database connection: FAILED (scripts installed but DB not reachable)"
    fi
    PASS=$((PASS+1))
  else
    echo "WARN Layer 4: Only $SCRIPTS of 4 scripts found"
    FAIL=$((FAIL+1))
  fi
else
  if which psql >/dev/null 2>&1; then
    echo "FAIL Layer 4: vector-memory scripts not installed"
    FAIL=$((FAIL+1))
  else
    echo "SKIP Layer 4: PostgreSQL not available (expected)"
    SKIP=$((SKIP+1))
  fi
fi

# Layer 5: Smart Loading
if [ -f ~/.openclaw/workspace/HEARTBEAT.md ]; then
  if grep -q "SMART MEMORY LOADING" ~/.openclaw/workspace/HEARTBEAT.md; then
    echo "PASS Layer 5: Smart loading configured in HEARTBEAT.md"
    PASS=$((PASS+1))
  else
    echo "FAIL Layer 5: Smart loading block not found in HEARTBEAT.md"
    FAIL=$((FAIL+1))
  fi
else
  echo "FAIL Layer 5: HEARTBEAT.md not found"
  FAIL=$((FAIL+1))
fi

# Layer 6: Auto-curation cron
echo "INFO Layer 6: Verify cron manually with OpenClaw cron list command"
echo "  Look for: 'Twice-Weekly MEMORY.md Auto-Curation'"

echo ""
echo "=== Results: $PASS passed, $FAIL failed, $SKIP skipped ==="

if [ $FAIL -eq 0 ]; then
  echo "STATUS: Full success (all applicable layers installed)"
elif [ $PASS -gt 0 ]; then
  echo "STATUS: Partial success ($PASS layers OK, $FAIL need attention)"
else
  echo "STATUS: Installation failed - review errors above"
fi
```

---

## ROLLBACK

To remove the memory system, roll back each layer in reverse order:

```bash
echo "Rolling back 04-memory-system..."
echo "WARNING: This will remove the memory system infrastructure but preserve your daily notes."
echo ""

# Layer 6: Remove cron
echo "Layer 6: Remove the 'Twice-Weekly MEMORY.md Auto-Curation' cron via OpenClaw cron delete."

# Layer 5: Remove smart loading from HEARTBEAT.md
if [ -f ~/.openclaw/workspace/HEARTBEAT.md ]; then
  python3 -c "
import re
with open('$HOME/.openclaw/workspace/HEARTBEAT.md', 'r') as f:
    content = f.read()
content = re.sub(r'## SMART MEMORY LOADING.*?(?=\n## |\Z)', '', content, flags=re.DOTALL)
content = re.sub(r'## Vector Memory Flush.*?(?=\n## |\Z)', '', content, flags=re.DOTALL)
with open('$HOME/.openclaw/workspace/HEARTBEAT.md', 'w') as f:
    f.write(content.strip() + '\n')
"
  echo "Layer 5: Removed smart loading blocks from HEARTBEAT.md"
fi

# Layer 4: Remove vector memory
rm -rf ~/.openclaw/workspace/skills/vector-memory
echo "Layer 4: Removed vector-memory skill and scripts"
echo "  NOTE: The openclaw_memory database is preserved. Drop manually with: psql postgres -c 'DROP DATABASE openclaw_memory;'"

# Layer 3: Remove projects.md
rm -f ~/.openclaw/workspace/memory/projects.md
echo "Layer 3: Removed projects.md"

# Layer 2: Remove Memory System section from MEMORY.md
if [ -f ~/.openclaw/workspace/MEMORY.md ]; then
  python3 -c "
import re
with open('$HOME/.openclaw/workspace/MEMORY.md', 'r') as f:
    content = f.read()
content = re.sub(r'\n## Memory System.*?(?=\n## |\Z)', '', content, flags=re.DOTALL)
with open('$HOME/.openclaw/workspace/MEMORY.md', 'w') as f:
    f.write(content.strip() + '\n')
"
  echo "Layer 2: Removed Memory System section from MEMORY.md"
fi

# Layer 1: Keep daily notes (they are user data)
echo "Layer 1: Daily notes in memory/ are preserved (user data - delete manually if desired)"

# Remove state file
rm -f ~/.openclaw/workspace/memory/.memory-system-state.json

echo ""
echo "Rollback complete."
echo "Daily notes and the PostgreSQL database are preserved."
echo "To fully remove: rm -rf ~/.openclaw/workspace/memory/ && psql postgres -c 'DROP DATABASE openclaw_memory;'"
```
