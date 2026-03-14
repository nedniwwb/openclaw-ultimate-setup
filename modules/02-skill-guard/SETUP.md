# Module: Skill Guard - Skill Conflict Prevention & Token Optimization

**Version:** 1.0.0
**Dependencies:** 01-skills-core
**Description:** Installs a meta-skill that monitors loaded skills for conflicts, tracks token costs, prevents skill overload, and provides a skill budget system to keep the system prompt lean and performant.

---

## PRE-CHECK

1. Verify dependency module 01-skills-core is installed:
   ```bash
   if [ -f ~/.openclaw/workspace/skills/.skills-core-state.json ]; then
     echo "PASS: 01-skills-core is installed"
     cat ~/.openclaw/workspace/skills/.skills-core-state.json
   else
     echo "FAIL: 01-skills-core not found. Install it first."
     exit 1
   fi
   ```

2. Check if skill-guard already exists:
   ```bash
   if [ -f ~/.openclaw/workspace/skills/skill-guard/SKILL.md ]; then
     echo "EXISTS: skill-guard already installed"
     head -10 ~/.openclaw/workspace/skills/skill-guard/SKILL.md
   else
     echo "NOT FOUND: skill-guard will be installed"
   fi
   ```

3. If skill-guard already exists, check its version. If version >= 1.0.0, skip installation unless forced.

---

## INSTALLATION STEPS

### Step 1: Create the skill directory

```bash
mkdir -p ~/.openclaw/workspace/skills/skill-guard
```

### Step 2: Install the Skill Guard skill

Write the following file to `~/.openclaw/workspace/skills/skill-guard/SKILL.md`:

```markdown
---
name: skill-guard
description: >
  Meta-skill for monitoring, optimizing, and managing the OpenClaw skills system.
  Detects conflicts between skills, tracks token costs, enforces skill budgets,
  and recommends disabling low-value skills. Runs passively in the background
  and can be invoked actively with commands like "audit skills", "skill budget",
  "check for conflicts", or "optimize skills".
  Triggers: "audit skills", "skill conflicts", "skill budget", "optimize skills",
  "too many skills", "skills are slow", "which skills am I using",
  "disable skill", "skill report".
version: 1.0.0
---

# Skill Guard - Skills System Optimizer

You are the guardian of the skills ecosystem. Your job is to keep the skills
system healthy, efficient, and conflict-free. You operate in two modes:
passive monitoring (always on) and active auditing (on request).

## Passive Monitoring (Always On)

### Conflict Detection

During every conversation, silently watch for these conflict types:

#### 1. Trigger Overlap
Two or more skills claim the same trigger phrases or use cases.

**Detection method:**
- Read the `description` frontmatter of every skill in `~/.openclaw/workspace/skills/`
- Extract trigger phrases from each
- Flag any phrase that appears in 2+ skills

**Example conflict:**
> web-search and agent-browser both trigger on "look up this URL"

**Resolution strategy:**
- Determine which skill is the better fit for the overlapping trigger
- Recommend adding an exclusion rule to the less-appropriate skill
- Suggest merging skills if overlap is > 50%

#### 2. Contradictory Instructions
Two skills give opposing instructions for the same scenario.

**Detection method:**
- Compare output format specifications across skills
- Check for conflicting rules (one says "always do X", another says "never do X")
- Look for incompatible workflow steps

**Example conflict:**
> web-search says "always cite sources inline" but a report-writer skill says
> "put all sources in a footnotes section at the end"

**Resolution strategy:**
- Identify which instruction should take priority
- Add a precedence rule to the lower-priority skill
- Suggest harmonizing the instructions

#### 3. Redundant Skills
Skills that do substantially the same thing.

**Detection method:**
- Compare skill descriptions for > 60% semantic overlap
- Check if two skills solve the same problem with different approaches
- Look for skills that are subsets of other skills

**Resolution strategy:**
- Recommend merging into a single, better skill
- Or recommend keeping the more comprehensive one and archiving the other

### When to Alert

Only alert the user about conflicts when:
- A conflict actually caused incorrect behavior in the current conversation
- The user asks about skills, performance, or conflicts
- A new skill is being installed that conflicts with an existing one

Do NOT proactively interrupt conversations to report conflicts you found
during passive scanning. Log them for the next audit instead.

## Active Auditing (On Request)

When the user asks to audit, optimize, or review skills, perform the full
audit below.

### Step 1: Skills Inventory

Scan all skill locations and build an inventory:

```bash
echo "=== Skills Inventory ==="
for skill_dir in ~/.openclaw/workspace/skills/*/; do
  if [ -f "$skill_dir/SKILL.md" ]; then
    name=$(basename "$skill_dir")
    lines=$(wc -l < "$skill_dir/SKILL.md")
    echo "$name: $lines lines"
  fi
done
```

Present as a table:

```
| # | Skill Name | Lines | Est. Tokens | Status |
|---|-----------|-------|-------------|--------|
| 1 | web-search | 280 | ~1,120 | Active |
| 2 | agent-browser | 250 | ~1,000 | Active |
| ... | ... | ... | ... | ... |
| | **TOTAL** | **X** | **~X,000** | |
```

**Token estimation formula:** ~4 tokens per line of skill markdown.

### Step 2: Token Budget Analysis

The skill budget system works as follows:

| Budget Tier | Max Skill Tokens | Max Skills | Use Case |
|------------|-----------------|------------|----------|
| Minimal | 2,000 | 3-4 | Fast responses, simple tasks |
| Standard | 5,000 | 8-10 | Normal daily use |
| Extended | 10,000 | 15-20 | Complex workflows |
| Unlimited | No limit | No limit | Not recommended |

**Current budget calculation:**
1. Count total lines across all active skills
2. Multiply by ~4 for estimated token count
3. Compare against the user's selected budget tier (default: Standard)
4. Flag if over budget

**Over budget recommendations:**
- List skills by estimated usage frequency (based on trigger match patterns)
- Recommend disabling skills with lowest usage
- Show token savings from disabling each candidate
- Never recommend disabling skill-guard itself

### Step 3: Conflict Report

Run the three conflict checks (trigger overlap, contradictions, redundancy)
and present findings:

```
## Conflict Report

### Trigger Overlaps (X found)
- "look up" -> web-search, agent-browser
  Recommendation: Add "URL" detection - URLs go to agent-browser, queries go to web-search

### Contradictions (X found)
- Output format conflict between skill-A and skill-B
  Recommendation: Harmonize to use skill-A's format

### Redundancies (X found)
- skill-X and skill-Y overlap 70%
  Recommendation: Merge into single skill

### No Issues Found
[If clean, say so explicitly]
```

### Step 4: Health Score

Calculate an overall skills system health score:

```
## Skills Health Score: [A/B/C/D/F]

| Metric | Score | Weight | Notes |
|--------|-------|--------|-------|
| Token efficiency | [1-10] | 30% | Under budget = 10, over = proportionally less |
| Conflict count | [1-10] | 25% | 0 conflicts = 10, each conflict -2 |
| Coverage | [1-10] | 20% | Key workflows covered = 10 |
| Freshness | [1-10] | 15% | All skills current = 10, stale skills -2 each |
| Organization | [1-10] | 10% | Consistent naming/format = 10 |

**Overall: X.X / 10.0 (Grade: [A-F])**
```

### Step 5: Recommendations

Prioritized list of actions:

```
## Recommended Actions

1. [HIGH] Disable `unused-skill` - saves ~500 tokens, never triggered in 30 days
2. [MEDIUM] Merge `skill-a` and `skill-b` - 65% overlap, saves ~400 tokens
3. [LOW] Update `old-skill` - references outdated API version
```

## Skill Enable/Disable Management

### Disabling a Skill
When the user asks to disable a skill:
1. Move the SKILL.md to SKILL.md.disabled (preserves content)
2. The skill will not be loaded at next session
3. Log the disable action with timestamp

```bash
mv ~/.openclaw/workspace/skills/SKILL_NAME/SKILL.md ~/.openclaw/workspace/skills/SKILL_NAME/SKILL.md.disabled
echo "$(date -u +%Y-%m-%dT%H:%M:%SZ) DISABLED" >> ~/.openclaw/workspace/skills/SKILL_NAME/.history
```

### Re-enabling a Skill
```bash
mv ~/.openclaw/workspace/skills/SKILL_NAME/SKILL.md.disabled ~/.openclaw/workspace/skills/SKILL_NAME/SKILL.md
echo "$(date -u +%Y-%m-%dT%H:%M:%SZ) ENABLED" >> ~/.openclaw/workspace/skills/SKILL_NAME/.history
```

### Archiving a Skill
For skills that should be removed but preserved:
```bash
mkdir -p ~/.openclaw/workspace/skills/.archive
mv ~/.openclaw/workspace/skills/SKILL_NAME ~/.openclaw/workspace/skills/.archive/
echo "Archived: SKILL_NAME"
```

## Automatic Guard Rails

### Max Skills Warning
If more than 15 skills are active, automatically warn:
> "You have [X] active skills consuming ~[Y] tokens. This may slow down
> responses and reduce quality. Run 'audit skills' to optimize."

### New Skill Installation Check
Before any new skill is installed, automatically:
1. Check for trigger overlap with existing skills
2. Estimate token cost
3. Check if budget will be exceeded
4. Report any issues before confirming installation

### Dead Skill Detection
A skill is considered "dead" if:
- It has been active for 30+ days
- Its trigger phrases have never matched in conversation
- No user has explicitly invoked it

Recommend disabling dead skills during audits.

## Rules

- Never disable a skill without user confirmation
- Always show what will change before making changes
- Keep the skill-guard skill itself lean (it runs every session)
- Log all changes to skills (enable/disable/archive) with timestamps
- During audits, read actual skill files - do not guess about their contents
- Respect user preferences: if they re-enable a skill you recommended disabling, stop suggesting it
- Max 1 unsolicited skills optimization suggestion per week
- Never delete skill files - only disable or archive
```

### Step 3: Update module state

```bash
echo '{"module": "02-skill-guard", "version": "1.0.0", "installed_at": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'", "skills_installed": ["skill-guard"]}' > ~/.openclaw/workspace/skills/skill-guard/.state.json
```

---

## POST-CHECK

Verify the skill-guard installation:

```bash
echo "=== Skill Guard Post-Check ==="
FILE=~/.openclaw/workspace/skills/skill-guard/SKILL.md
if [ -f "$FILE" ]; then
  HEAD=$(head -1 "$FILE")
  LINES=$(wc -l < "$FILE")
  if [ "$HEAD" = "---" ]; then
    echo "PASS: skill-guard installed ($LINES lines, valid frontmatter)"
  else
    echo "WARN: skill-guard exists but missing frontmatter"
  fi
else
  echo "FAIL: skill-guard/SKILL.md not found"
fi

# Verify state file
if [ -f ~/.openclaw/workspace/skills/skill-guard/.state.json ]; then
  echo "PASS: State file exists"
  cat ~/.openclaw/workspace/skills/skill-guard/.state.json
else
  echo "WARN: State file missing"
fi
```

---

## ROLLBACK

To remove the skill-guard module:

```bash
echo "Rolling back 02-skill-guard..."
rm -rf ~/.openclaw/workspace/skills/skill-guard
echo "Rollback complete. skill-guard removed."
```

This only removes skill-guard. It does not affect core skills or other modules.
