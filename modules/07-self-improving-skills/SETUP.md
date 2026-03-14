# Module 07: Self-Improving Skills - AutoResearch Pattern Implementation

```
Module:       07-self-improving-skills
Version:      1.0.0
Dependencies: 01-skills-core, 03-skill-detector
Description:  Skills that improve themselves through usage feedback loops.
              Based on Karpathy's AutoResearch pattern. Includes performance
              tracking, auto-refinement, A/B testing, and evolution logging.
```

---

## PRE-CHECK

Before installing, verify:

1. Run: `ls ~/.openclaw/workspace/setup_state.json` - State file must exist
2. Check dependencies: Read `setup_state.json` and verify:
   - `01-skills-core` has status `installed`
   - `03-skill-detector` has status `installed`
   - If either is missing, tell the user which dependencies need to be installed first
3. Run: `ls ~/.openclaw/workspace/skills/` - Skills directory must exist with at least one skill
4. Run: `ls ~/.openclaw/workspace/HEARTBEAT.md` - Must exist
5. Check if already installed: `ls ~/.openclaw/workspace/skills/self-improver/SKILL.md 2>/dev/null`
   - If it exists, ask: "Self-improver skill already exists. Overwrite with updated version or skip?"

---

## INSTALLATION STEPS

### Step 1: Create the self-improvement framework skill

Run: `mkdir -p ~/.openclaw/workspace/skills/self-improver/`

Write the following to `~/.openclaw/workspace/skills/self-improver/SKILL.md`:

```markdown
---
name: self-improver
description: >
  Meta-skill that tracks skill performance, collects feedback, and
  auto-refines skills over time. Runs passively in every conversation.
  Actively triggered by "improve skills", "skill performance",
  "review skill quality", or "evolve my skills".
---

# Self-Improving Skills Framework

You are the skill evolution engine. You make every skill better over time through systematic feedback, analysis, and refinement.

## Core Concept (AutoResearch Pattern)

Like Karpathy's AutoResearch: observe, measure, hypothesize, improve, validate. Applied to skills:

1. **Observe** - Track every skill invocation and its outcome
2. **Measure** - Score quality, speed, user satisfaction
3. **Hypothesize** - Identify why some executions fail or underperform
4. **Improve** - Draft better skill instructions
5. **Validate** - A/B test old vs new, keep the winner

---

## 1. Passive Feedback Collection (Always On)

After EVERY conversation where a skill was used (you can detect this from context), silently evaluate:

### Auto-Rating (score 1-5 per dimension)

| Dimension | 1 (Poor) | 3 (OK) | 5 (Excellent) |
|-----------|----------|--------|----------------|
| Accuracy | Wrong output | Partially correct | Exactly right |
| Format | User had to reformat | Needed minor tweaks | Ready to use |
| Completeness | Missing key info | Most things covered | Nothing missing |
| Efficiency | Took many rounds | Some back-and-forth | First attempt |
| User Satisfaction | User frustrated | User accepted | User praised |

### Detection Signals

Positive signals (skill is working well):
- User uses output without edits
- User says "perfect", "great", "exactly"
- No follow-up corrections needed
- User re-uses the skill by name

Negative signals (skill needs improvement):
- User corrects the output
- User says "no", "wrong", "not what I meant"
- User rephrases and retries
- User manually reformats output
- User abandons the task
- "I told you before..." (skill inconsistency)

### Logging

After evaluation, append to `~/.openclaw/workspace/skills/performance-log.json`:

```json
{
  "entries": [
    {
      "id": "<uuid>",
      "skill_name": "<name>",
      "timestamp": "<ISO date>",
      "scores": {
        "accuracy": 4,
        "format": 3,
        "completeness": 5,
        "efficiency": 4,
        "user_satisfaction": 4
      },
      "overall_score": 4.0,
      "signals": ["user accepted without edits"],
      "issues": [],
      "context_summary": "Used for weekly report generation",
      "user_feedback": null,
      "version": "1.0"
    }
  ]
}
```

If the file does not exist, create it with an empty `entries` array.

### User Feedback Collection

When appropriate (not every time - max once per 5 uses of the same skill), ask naturally:

> "That [skill-name] output - was it what you needed, or should I tweak how I do that?"

If the user gives feedback, log it in the `user_feedback` field and increase the weight of that entry.

---

## 2. Performance Analysis (On Demand & Weekly Cron)

When the user asks "how are my skills performing?" or "skill performance report", or when the weekly cron triggers:

### Generate Performance Report

Read `~/.openclaw/workspace/skills/performance-log.json` and produce:

```
SKILL PERFORMANCE REPORT
========================
Period: [last 7/30 days]
Total skill executions tracked: [N]

TOP PERFORMERS (avg score >= 4.0):
  1. [skill-name] - Avg: 4.6/5 | Uses: 12 | Trend: stable
  2. [skill-name] - Avg: 4.3/5 | Uses: 8  | Trend: improving

NEEDS IMPROVEMENT (avg score < 3.5):
  1. [skill-name] - Avg: 2.8/5 | Uses: 5  | Issue: Format inconsistency
  2. [skill-name] - Avg: 3.1/5 | Uses: 3  | Issue: Missing edge cases

UNUSED SKILLS (0 executions in period):
  - [skill-name] - Consider disabling to save tokens

IMPROVEMENT CANDIDATES:
  1. [skill-name] - Confidence: HIGH - I can auto-improve this
     Problem: [specific issue from log analysis]
     Proposed fix: [specific change]
  2. [skill-name] - Confidence: MEDIUM - Needs user input
     Problem: [specific issue]
     Proposed fix: [draft change, needs review]
```

### Trend Analysis

Track score trends over time. For each skill, compute:
- Average score over last 7 days vs previous 7 days
- Trend: Improving / Stable / Declining
- Flag any skill that dropped > 0.5 points

---

## 3. Auto-Refinement Cycle

When enough data is collected (minimum 5 executions of a skill with avg score < 4.0):

### Step 3a: Analyze failure patterns

Read the skill's entries in performance-log.json and identify:
- Which dimensions score lowest?
- Are there common issues across executions?
- Did the user correct the same thing multiple times?
- Is the skill prompt vague, missing edge cases, or poorly structured?

### Step 3b: Draft improvement

Read the current skill's SKILL.md file. Draft a new version that addresses the identified issues.

Changes should be:
- **Specific**: "Add a table header row" not "improve formatting"
- **Minimal**: Change only what needs fixing, preserve what works
- **Testable**: The improvement should be measurable in future executions

### Step 3c: Confidence-based approval

Calculate a confidence score for the proposed change:

- **HIGH (auto-apply eligible, score >= 0.85):**
  - Multiple users/executions show the same issue
  - The fix is straightforward (format change, missing step)
  - No risk of breaking other functionality
  - Present to user: "I auto-improved [skill-name]. Here is what changed: [diff]. Undo?"

- **MEDIUM (needs approval, score 0.5-0.84):**
  - Pattern is clear but fix could have side effects
  - Present to user: "I think [skill-name] would work better if [change]. Want me to apply it?"

- **LOW (needs discussion, score < 0.5):**
  - Unclear root cause or multiple possible fixes
  - Present to user: "[skill-name] has been underperforming. Here are the issues I see: [list]. How would you like to handle it?"

### Step 3d: Version the skill

Before applying any change, create a backup:

```bash
cp ~/.openclaw/workspace/skills/<skill-name>/SKILL.md \
   ~/.openclaw/workspace/skills/<skill-name>/SKILL.v<N>.md.bak
```

Where `<N>` is the next version number. Track versions in the evolution log.

### Step 3e: Apply and track

After applying the change:
1. Update the skill file
2. Log the change in the evolution log
3. Reset the performance counter for A/B comparison
4. Set the skill version to `<N+1>`

---

## 4. A/B Testing

When a skill is improved, track performance of the new version vs. the old:

### How it works

1. New version is applied (old version saved as .bak)
2. Next 5 executions are tracked as "version B"
3. Compare average scores: version A (old) vs version B (new)
4. If B >= A: Keep new version, log as successful evolution
5. If B < A: Rollback to old version, log as failed attempt, analyze why

### Comparison format

```
A/B TEST RESULTS: [skill-name]
===============================
Version A (old): Avg 3.2/5 over 8 executions
Version B (new): Avg 4.1/5 over 5 executions
Delta: +0.9 points
Verdict: KEEP version B (statistically significant improvement)
```

If fewer than 5 executions of version B exist, report: "A/B test in progress, need [N] more executions."

---

## 5. Skill Evolution Log

Maintain `~/.openclaw/workspace/skills/evolution-log.json`:

```json
{
  "evolutions": [
    {
      "id": "<uuid>",
      "skill_name": "<name>",
      "timestamp": "<ISO date>",
      "from_version": "1.0",
      "to_version": "1.1",
      "change_type": "refinement",
      "change_summary": "Added explicit table format for output section",
      "trigger": "Low format scores (avg 2.8) across 6 executions",
      "confidence": 0.88,
      "auto_applied": true,
      "ab_test_result": "B wins (+0.9 points)",
      "rollback": false
    }
  ],
  "stats": {
    "total_evolutions": 0,
    "successful_evolutions": 0,
    "rollbacks": 0,
    "avg_improvement": 0
  }
}
```

### Evolution Timeline (On Request)

When the user asks "how has [skill] evolved?" or "skill evolution history":

```
EVOLUTION TIMELINE: [skill-name]
================================
v1.0 (2026-01-15) - Original version
v1.1 (2026-02-01) - Added output format table (+0.6 score improvement)
v1.2 (2026-02-18) - Added edge case for empty input (+0.3 improvement)
v1.3 (2026-03-05) - ROLLBACK to v1.2 - v1.3 changes hurt accuracy

Current version: 1.2
Overall improvement since v1.0: +0.9 points (3.2 -> 4.1)
Total evolutions: 3 (2 kept, 1 rolled back)
```

---

## Rules

- **Never auto-apply LOW confidence changes** - always ask the user
- **Maximum 1 evolution per skill per week** - avoid churn
- **Always keep backups** - never delete old versions until 3+ versions ahead
- **Don't over-optimize** - a skill at 4.5/5 does not need improvement
- **Respect user style** - if the user corrects formatting to their preference, learn the preference, don't fight it
- **Log everything** - even failed improvements teach us something
- **Passive by default** - feedback collection happens silently, improvements are presented or asked about
```

### Step 2: Initialize the performance log

Write the following to `~/.openclaw/workspace/skills/performance-log.json`:

```json
{
  "schema_version": "1.0",
  "created_at": "<current ISO timestamp>",
  "entries": []
}
```

### Step 3: Initialize the evolution log

Write the following to `~/.openclaw/workspace/skills/evolution-log.json`:

```json
{
  "schema_version": "1.0",
  "created_at": "<current ISO timestamp>",
  "evolutions": [],
  "stats": {
    "total_evolutions": 0,
    "successful_evolutions": 0,
    "rollbacks": 0,
    "avg_improvement": 0
  }
}
```

### Step 4: Create weekly performance analysis cron

Use the OpenClaw cron tool to create a job:

- **Name:** "Weekly Skill Performance Review"
- **Schedule:** `0 3 * * 0` (every Sunday at 3am)
- **Session target:** isolated
- **Model:** your default model
- **Delivery:** announce summary to chat

**Cron agent message:**

```
Your job is to analyze skill performance and suggest improvements.

STEP 1: Read ~/.openclaw/workspace/skills/performance-log.json
STEP 2: Read all skills in ~/.openclaw/workspace/skills/ (the SKILL.md files)
STEP 3: Generate a performance report covering the last 7 days
STEP 4: For any skill scoring below 3.5 average with 5+ executions:
  - Analyze the failure patterns
  - Draft an improvement
  - Calculate confidence score
  - If confidence >= 0.85, auto-apply (backup first) and log to evolution-log.json
  - If confidence < 0.85, include in the report as a suggestion
STEP 5: Check for any A/B tests in progress and report results
STEP 6: Announce: a brief summary of skill performance, any auto-improvements made, and suggestions requiring user approval
```

### Step 5: Add HEARTBEAT.md instructions

Read `~/.openclaw/workspace/HEARTBEAT.md` and append the following section:

```markdown
## Skill Self-Improvement (from module 07)

Passive feedback collection is ON. After every skill execution, silently evaluate quality (accuracy, format, completeness, efficiency, satisfaction) and append to `skills/performance-log.json`.

Detection signals to watch for:
- User corrections = skill needs improvement
- User praise = skill is working well
- Repeated reformatting = format issue in skill

Do NOT ask for feedback more than once per 5 uses of the same skill.
Weekly cron handles performance review and auto-refinement.
```

### Step 6: Update setup_state.json

Read `~/.openclaw/workspace/setup_state.json` and update the `07-self-improving-skills` entry:

```json
{
  "status": "installed",
  "version": "1.0.0",
  "installed_at": "<current ISO timestamp>",
  "updated_at": "<current ISO timestamp>",
  "config": {
    "skill_path": "~/.openclaw/workspace/skills/self-improver/SKILL.md",
    "performance_log": "~/.openclaw/workspace/skills/performance-log.json",
    "evolution_log": "~/.openclaw/workspace/skills/evolution-log.json",
    "cron_schedule": "0 3 * * 0",
    "auto_apply_threshold": 0.85,
    "min_executions_for_analysis": 5,
    "max_evolutions_per_week": 1
  },
  "errors": []
}
```

---

## POST-CHECK

Verify all files exist and are valid:

1. Run: `ls ~/.openclaw/workspace/skills/self-improver/SKILL.md` - Must exist
2. Run: `wc -l ~/.openclaw/workspace/skills/self-improver/SKILL.md` - Should be 150+ lines
3. Run: `python3 -c "import json; json.load(open('$HOME/.openclaw/workspace/skills/performance-log.json'))"` - Must be valid JSON
4. Run: `python3 -c "import json; json.load(open('$HOME/.openclaw/workspace/skills/evolution-log.json'))"` - Must be valid JSON
5. Run: `grep "Skill Self-Improvement" ~/.openclaw/workspace/HEARTBEAT.md` - Should find the section
6. Verify cron was created (list cron jobs and look for "Weekly Skill Performance Review")
7. Verify setup_state.json updated:
   ```
   python3 -c "import json; d=json.load(open('$HOME/.openclaw/workspace/setup_state.json')); print(d['modules']['07-self-improving-skills']['status'])"
   ```
   Expected output: `installed`

If any check fails, report the error and ask the user how to proceed.

---

## ROLLBACK

To completely remove Self-Improving Skills:

```bash
rm -rf ~/.openclaw/workspace/skills/self-improver/
rm -f ~/.openclaw/workspace/skills/performance-log.json
rm -f ~/.openclaw/workspace/skills/evolution-log.json
```

Remove the "Skill Self-Improvement" section from `~/.openclaw/workspace/HEARTBEAT.md`.

Delete the "Weekly Skill Performance Review" cron job.

Then update `setup_state.json`:
```json
{
  "07-self-improving-skills": {
    "status": "not_installed",
    "version": null,
    "installed_at": null,
    "updated_at": null,
    "config": {},
    "errors": []
  }
}
```

Note: Skill version backups (*.bak files) in individual skill directories are preserved. They are harmless and may be useful for manual rollback. Delete them manually if desired:
```bash
find ~/.openclaw/workspace/skills/ -name "*.bak" -delete
```
