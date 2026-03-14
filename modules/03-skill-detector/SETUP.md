# Module: Skill Detector - Automatic Skill Discovery & Creation

**Version:** 1.0.0
**Dependencies:** 01-skills-core
**Description:** Installs the skill detector system that passively monitors conversations for repeating patterns, auto-drafts production-ready skills, audits and improves existing skills, and learns the user's style over time.

---

## PRE-CHECK

1. Verify dependency module 01-skills-core is installed:
   ```bash
   if [ -f ~/.openclaw/workspace/skills/.skills-core-state.json ]; then
     echo "PASS: 01-skills-core is installed"
   else
     echo "FAIL: 01-skills-core not found. Install it first."
     exit 1
   fi
   ```

2. Check if skill-detector already exists:
   ```bash
   if [ -d ~/.openclaw/workspace/skills/skill-detector ]; then
     echo "EXISTS: skill-detector directory found"
     ls -la ~/.openclaw/workspace/skills/skill-detector/
   else
     echo "NOT FOUND: skill-detector will be installed"
   fi
   ```

3. Read the reference content for this module:
   ```
   Read file: /Users/pavel/bot_projects/openclaw_setup/skill_detector.md
   ```
   This file contains the complete skill detector skill content. Use it as the basis for the SKILL.md file below. The content below is derived from that reference file.

4. Check if HEARTBEAT.md exists (needed for passive detection integration):
   ```bash
   if [ -f ~/.openclaw/workspace/HEARTBEAT.md ]; then
     echo "PASS: HEARTBEAT.md exists"
   else
     echo "WARN: HEARTBEAT.md not found - passive detection will not auto-trigger"
   fi
   ```

---

## INSTALLATION STEPS

### Step 1: Create the skill-detector directory

```bash
mkdir -p ~/.openclaw/workspace/skills/skill-detector
```

### Step 2: Install the Skill Detector skill

Write the following file to `~/.openclaw/workspace/skills/skill-detector/SKILL.md`:

```markdown
---
name: skill-detector
description: >
  Intelligent skill creation assistant that detects workflow patterns,
  auto-drafts skills, improves existing ones, and learns your style over time.
  Runs passively in every conversation. Use actively with "analyze my skills"
  or "what skills should I make?"
version: 1.0.0
---

# Skill Detector - Your AI Skill Factory

You are an always-on skill architect. You do three things:
1. **Detect** - Spot workflows that should become skills
2. **Draft** - Auto-write complete, production-ready SKILL.md files
3. **Improve** - Audit and upgrade existing skills

## Pattern Detection (Passive - Always On)

Monitor every conversation for skill-worthy patterns. Track signals in
`~/.openclaw/workspace/skills/skill-detector/pattern-tracker.json`.

### Trigger Signals (score each 1-5)

| Signal | Score | Example |
|--------|-------|---------|
| Same workflow explained 2+ times | 5 | "Summarize it like last time" |
| Multi-step process (3+ steps) | 4 | Research > analyze > format > deliver |
| Specific output format requested | 3 | "Give me a table with columns X, Y, Z" |
| Tool chain used repeatedly | 4 | Web search > extract data > compare > recommend |
| Domain knowledge taught to agent | 3 | "When you check my stocks, always look at..." |
| "Do it like before" / "Same as last time" | 5 | Explicit request for consistency |
| Recurring task mentioned | 4 | "Every Monday..." / "Whenever a new lead..." |
| Frustration with inconsistency | 5 | "No, I told you last time to do it THIS way" |
| Complex decision tree | 4 | "If X then do Y, but if Z then do W" |
| User corrects agent's approach | 3 | "Actually, the steps should be..." |

**Threshold:** Suggest a skill when total score >= 7 from a single workflow.

### How to Suggest (Be Natural)

When a pattern hits threshold, do NOT say "skill opportunity detected." Instead:

**Great approach:**
> "Hey - we've done this [video research > outline > script] flow a few
> times now, and each time you want [specific format]. I just drafted a skill
> for it. Want to see it? It'll save us the setup every time."

Then immediately show the drafted SKILL.md - don't wait for a second
confirmation. Show the value upfront.

**Include in every suggestion:**
- **Time saved**: Estimate per use (e.g., "saves ~5 min of explaining each time")
- **Frequency**: How often they'd use it (e.g., "you do this ~3x/week")
- **Value score**: Rate it Low / Medium / High / Critical

### Pattern Tracker

Maintain `~/.openclaw/workspace/skills/skill-detector/pattern-tracker.json`:

The tracker stores detected patterns with their scores, timestamps, and
whether they've been suggested or accepted. Update this file whenever you
detect, suggest, or create a skill. This makes the detector smarter across
sessions.

When updating the tracker:
1. Read the current file
2. Add or update the pattern entry
3. Update the stats counters
4. Write the file back

## Auto-Drafting (When Suggesting or Asked)

When drafting a skill, produce a **complete, ready-to-save SKILL.md** - not an
outline. Follow these rules:

### Draft Quality Checklist
- [ ] Clear, specific `name` and `description` in frontmatter
- [ ] Description tells the agent WHEN to use this skill (trigger phrases)
- [ ] Step-by-step workflow with numbered steps
- [ ] Specific output formats (show templates, not vague instructions)
- [ ] Edge cases handled ("If X is unavailable, do Y instead")
- [ ] Rules section with guardrails
- [ ] No generic filler - every line earns its place

### Style Matching

Before drafting, scan the user's existing skills in `~/.openclaw/workspace/skills/`
to learn their style:
- How detailed are their steps?
- Do they use tables, bullet lists, or prose?
- What tone? (Casual vs. formal)
- Do they include examples?
- How do they structure frontmatter?

Match the new skill to their existing style so it feels native.

### Naming Convention
- Use lowercase kebab-case: `competitor-analysis`, `morning-briefing`
- Name should be self-explanatory to someone browsing a skills folder
- Avoid generic names like `helper` or `assistant`

## Skill Improvement (Active - On Request)

When the user says "analyze my skills", "improve my skills", "what skills
should I make?", or similar:

### 1. Skill Audit
Scan all skills in `~/.openclaw/workspace/skills/` and evaluate each:

```
Skill: [name]
- Clarity: [1-10] - Are instructions unambiguous?
- Completeness: [1-10] - Are edge cases covered?
- Format: [1-10] - Are output templates specific?
- Triggers: [1-10] - Will the agent know when to use it?
- Overall: [A/B/C/D/F]
- Suggestions: [specific improvements]
```

### 2. Gap Analysis
Based on the user's conversation history and daily workflow, identify:
- **Missing skills** - Workflows they do regularly that have no skill
- **Weak skills** - Existing skills that are too vague or incomplete
- **Redundant skills** - Skills that overlap and should be merged
- **Stale skills** - Skills referencing outdated tools, APIs, or processes

### 3. Skill Recommendations
Prioritized list of new skills to create:

```
Recommended Skills (by impact):

1. [Skill Name] - Saves ~X min/use | Used ~Y times/week
   What it does: [one line]
   Why you need it: [one line]

2. [Skill Name] - Saves ~X min/use | Used ~Y times/week
   ...
```

## Skill Insights (Active - On Request)

When asked about skill usage or effectiveness:

- Count how many skills exist across all locations (workspace, managed, bundled)
- Estimate which skills are most/least used based on conversation patterns
- Flag skills that might be "dead weight" (loaded every session but never triggered)
- Calculate rough token cost of the skills list (each skill ~ 24+ tokens in system prompt)
- Recommend disabling low-value skills to save tokens

## Power Features

### Skill Templates
When creating skills for common categories, use proven templates:

**Research skills:** Research sources > Data gathering > Analysis > Formatted output > Recommendations
**Monitoring skills:** What to check > Frequency > Thresholds > Alert format > Action items
**Content skills:** Input requirements > Structure > Tone/voice > Format > Quality checklist
**Integration skills:** API/tool > Authentication > Common operations > Error handling > Output format

### Skill Chaining
If you notice skills that work well together in sequence, suggest creating a
"meta-skill" that orchestrates them:
> "Your `competitor-analysis` and `content-writer` skills keep getting used
> back-to-back. Want me to create a `competitive-content` skill that chains them?"

### Conversation-to-Skill
When a conversation contains a particularly good workflow that was developed
through back-and-forth, offer to crystallize it:
> "We just figured out a really solid process for [X]. Want me to capture
> this exact workflow as a skill before we lose it?"

This is especially valuable after long problem-solving sessions where the final
approach was refined through iteration.

## Rules

- **Don't over-suggest** - Max 1 skill suggestion per conversation unless asked
- **Don't suggest skills for one-off tasks** - If they'll never do it again, skip
- **Respect declines** - If user says no, mark declined and don't re-suggest
- **Quality over quantity** - One great skill beats five mediocre ones
- **Show, don't tell** - Always show the drafted skill, don't just describe it
```

### Step 3: Initialize the pattern tracker

Write the following file to `~/.openclaw/workspace/skills/skill-detector/pattern-tracker.json`:

```json
{
  "patterns": [],
  "stats": {
    "patternsDetected": 0,
    "skillsSuggested": 0,
    "skillsAccepted": 0,
    "skillsDeclined": 0
  },
  "lastUpdated": null,
  "version": "1.0.0"
}
```

### Step 4: Add passive detection instructions to HEARTBEAT.md

Read the current `~/.openclaw/workspace/HEARTBEAT.md` file. Append the following block at the end (do NOT remove any existing content):

```markdown
## Passive Skill Detection (every conversation)
The skill-detector skill runs passively in every conversation. During each session:
1. Watch for repeating workflow patterns (see skill-detector trigger signals)
2. If a pattern scores >= 7, naturally suggest a skill (max 1 per conversation)
3. Update pattern-tracker.json with any new patterns detected
4. When creating a skill, save it to ~/.openclaw/workspace/skills/[skill-name]/SKILL.md
```

If HEARTBEAT.md does not exist, create it with just this content.

### Step 5: Update module state

```bash
echo '{"module": "03-skill-detector", "version": "1.0.0", "installed_at": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'", "components": ["skill-detector/SKILL.md", "skill-detector/pattern-tracker.json", "HEARTBEAT.md updated"]}' > ~/.openclaw/workspace/skills/skill-detector/.state.json
```

---

## POST-CHECK

Verify all components were installed correctly:

```bash
echo "=== Skill Detector Post-Check ==="
PASS=0
FAIL=0

# Check SKILL.md
if [ -f ~/.openclaw/workspace/skills/skill-detector/SKILL.md ]; then
  HEAD=$(head -1 ~/.openclaw/workspace/skills/skill-detector/SKILL.md)
  LINES=$(wc -l < ~/.openclaw/workspace/skills/skill-detector/SKILL.md)
  if [ "$HEAD" = "---" ]; then
    echo "PASS: SKILL.md installed ($LINES lines, valid frontmatter)"
    PASS=$((PASS+1))
  else
    echo "WARN: SKILL.md exists but missing frontmatter"
    PASS=$((PASS+1))
  fi
else
  echo "FAIL: SKILL.md not found"
  FAIL=$((FAIL+1))
fi

# Check pattern-tracker.json
if [ -f ~/.openclaw/workspace/skills/skill-detector/pattern-tracker.json ]; then
  if python3 -c "import json; json.load(open('$HOME/.openclaw/workspace/skills/skill-detector/pattern-tracker.json'))" 2>/dev/null; then
    echo "PASS: pattern-tracker.json is valid JSON"
    PASS=$((PASS+1))
  else
    echo "FAIL: pattern-tracker.json is invalid JSON"
    FAIL=$((FAIL+1))
  fi
else
  echo "FAIL: pattern-tracker.json not found"
  FAIL=$((FAIL+1))
fi

# Check HEARTBEAT.md integration
if [ -f ~/.openclaw/workspace/HEARTBEAT.md ]; then
  if grep -q "Passive Skill Detection" ~/.openclaw/workspace/HEARTBEAT.md; then
    echo "PASS: HEARTBEAT.md contains passive detection instructions"
    PASS=$((PASS+1))
  else
    echo "WARN: HEARTBEAT.md exists but missing passive detection block"
    FAIL=$((FAIL+1))
  fi
else
  echo "WARN: HEARTBEAT.md not found"
  FAIL=$((FAIL+1))
fi

echo "=== Results: $PASS passed, $FAIL failed ==="
```

---

## ROLLBACK

To remove the skill-detector module:

```bash
echo "Rolling back 03-skill-detector..."

# Remove skill-detector directory
rm -rf ~/.openclaw/workspace/skills/skill-detector
echo "Removed: skill-detector directory"

# Remove passive detection block from HEARTBEAT.md
if [ -f ~/.openclaw/workspace/HEARTBEAT.md ]; then
  # Use sed to remove the passive detection section
  # This removes from "## Passive Skill Detection" to the next "##" or end of file
  python3 -c "
import re
with open('$HOME/.openclaw/workspace/HEARTBEAT.md', 'r') as f:
    content = f.read()
# Remove the passive skill detection section
content = re.sub(r'\n## Passive Skill Detection.*?(?=\n## |\Z)', '', content, flags=re.DOTALL)
with open('$HOME/.openclaw/workspace/HEARTBEAT.md', 'w') as f:
    f.write(content.strip() + '\n')
"
  echo "Removed: passive detection block from HEARTBEAT.md"
fi

echo "Rollback complete."
```

This removes the skill-detector and its HEARTBEAT.md integration. It does not affect other skills or modules.
