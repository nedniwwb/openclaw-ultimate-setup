# Module 12: Prompt Templates - Reusable Prompt Library

**Version:** 1.0.0
**Dependencies:** none
**Description:** Installs a library of reusable prompt templates for common tasks with a template management skill. Templates use variable substitution and can be invoked via natural language.

---

## PRE-CHECK

Before installing this module, verify the following:

1. OpenClaw is running and responsive via Telegram
2. `~/.openclaw/workspace/` exists
3. `~/.openclaw/workspace/HEARTBEAT.md` exists
4. `~/.openclaw/workspace/skills/` directory exists

If any check fails, report it to the user and ask how to proceed.

---

## INSTALLATION STEPS

### Step 1: Create directory structure

```bash
mkdir -p ~/.openclaw/workspace/templates
mkdir -p ~/.openclaw/workspace/skills/template-manager
```

### Step 2: Create the Template Index

Write the following to `~/.openclaw/workspace/templates/INDEX.md`:

```markdown
# Template Library Index

This directory contains reusable prompt templates. Each template uses `{{variable_name}}` syntax for dynamic content.

## Available Templates

| Template | File | Description | Variables |
|----------|------|-------------|-----------|
| Research Report | research-report.md | Deep research with structured output | topic, depth, audience |
| Code Review | code-review.md | Thorough code review checklist | code, language, context |
| Meeting Notes | meeting-notes.md | Meeting summary with action items | raw_notes, attendees, date |
| Competitor Analysis | competitor-analysis.md | Competitive analysis framework | company, competitors, industry |
| Bug Report | bug-report.md | Structured bug report | title, steps, expected, actual |
| Project Proposal | project-proposal.md | Project proposal with sections | project_name, problem, audience |
| Email Drafter | email-drafter.md | Professional email drafting | recipient, purpose, tone, key_points |
| Data Analysis | data-analysis.md | Data analysis workflow | data_description, questions, format |
| Decision Matrix | decision-matrix.md | Decision-making framework | decision, options, criteria |
| Learning Plan | learning-plan.md | Study/learning plan creator | topic, current_level, goal, timeframe |

## Usage
Say: "use template [name] with [variable]=[value], [variable]=[value]"
Example: "use template research-report with topic=quantum computing, depth=comprehensive, audience=technical"
```

### Step 3: Create all pre-built templates

Write the following files:

**`~/.openclaw/workspace/templates/research-report.md`:**

```markdown
# Research Report Template

## Variables
- {{topic}} - The subject to research
- {{depth}} - Level of detail: "overview", "detailed", or "comprehensive" (default: detailed)
- {{audience}} - Target audience: "technical", "executive", "general" (default: general)

## Prompt

You are a research analyst. Produce a thorough research report on **{{topic}}**.

Depth level: {{depth}}
Target audience: {{audience}}

Structure your report as follows:

### 1. Executive Summary
A 3-5 sentence overview of the key findings.

### 2. Background
Context and history relevant to the topic.

### 3. Current State
What is happening now. Include recent developments, statistics, and trends.

### 4. Key Players
Major companies, people, or organizations involved.

### 5. Analysis
Your analysis of the situation, including:
- Strengths and opportunities
- Challenges and risks
- Emerging trends

### 6. Future Outlook
Predictions and expected developments over the next 1-3 years.

### 7. Key Takeaways
5-7 bullet points summarizing the most important findings.

### 8. Sources
List any sources, data points, or references used.

Tailor the technical depth and language to the {{audience}} audience.
```

**`~/.openclaw/workspace/templates/code-review.md`:**

```markdown
# Code Review Template

## Variables
- {{code}} - The code to review (paste or file path)
- {{language}} - Programming language
- {{context}} - What the code does / project context (optional)

## Prompt

You are a senior software engineer conducting a thorough code review.

**Language:** {{language}}
**Context:** {{context}}

Review the following code and provide feedback in these categories:

### 1. Correctness
- Are there bugs or logic errors?
- Are edge cases handled?
- Are there off-by-one errors, null checks missing, or race conditions?

### 2. Security
- Are there SQL injection, XSS, or other vulnerability risks?
- Is user input validated and sanitized?
- Are secrets or sensitive data handled properly?

### 3. Performance
- Are there unnecessary loops, queries, or computations?
- Are data structures appropriate for the use case?
- Are there memory leak risks?

### 4. Readability & Maintainability
- Is the code clear and well-organized?
- Are variable/function names descriptive?
- Is there appropriate commenting (not too much, not too little)?

### 5. Best Practices
- Does it follow {{language}} conventions and idioms?
- Is error handling consistent and appropriate?
- Is there proper separation of concerns?

### 6. Suggestions
Provide specific, actionable suggestions for improvement with code examples where helpful.

### 7. Summary
Overall assessment: [Looks Good / Minor Issues / Needs Work / Major Concerns]

---

**Code to review:**

{{code}}
```

**`~/.openclaw/workspace/templates/meeting-notes.md`:**

```markdown
# Meeting Notes Template

## Variables
- {{raw_notes}} - Raw meeting notes, transcript, or bullet points
- {{attendees}} - Who was in the meeting (optional)
- {{date}} - Meeting date (optional, defaults to today)

## Prompt

You are a professional meeting note-taker. Transform the following raw meeting content into clean, structured meeting notes.

**Date:** {{date}}
**Attendees:** {{attendees}}

### Meeting Summary
Write a 2-3 sentence summary of the meeting's purpose and outcome.

### Key Discussion Points
Organize the discussion topics into clear sections with bullet points.

### Decisions Made
List all decisions that were made, with who approved them if mentioned.

### Action Items
Format as a checklist:
- [ ] [Action item] - **Owner:** [person] - **Due:** [date if mentioned]

### Open Questions
List any unresolved questions or items that need follow-up.

### Next Steps
What happens next? When is the next meeting?

---

**Raw meeting content:**

{{raw_notes}}
```

**`~/.openclaw/workspace/templates/competitor-analysis.md`:**

```markdown
# Competitor Analysis Template

## Variables
- {{company}} - Your company or product
- {{competitors}} - Comma-separated list of competitors to analyze
- {{industry}} - Industry or market segment

## Prompt

You are a strategic analyst. Conduct a competitive analysis for **{{company}}** in the **{{industry}}** industry.

Competitors to analyze: {{competitors}}

### 1. Market Overview
Brief overview of the {{industry}} market: size, growth, key trends.

### 2. Competitor Profiles
For each competitor ({{competitors}}), provide:
- **Overview**: What they do, founding year, size
- **Key Products/Services**: Main offerings
- **Target Market**: Who they serve
- **Pricing Model**: How they charge (if known)
- **Strengths**: What they do well
- **Weaknesses**: Where they fall short

### 3. Comparison Matrix
Create a comparison table with key dimensions:
- Features, pricing, market share, target audience, technology, customer satisfaction

### 4. Competitive Advantages
Where {{company}} has an edge over each competitor.

### 5. Competitive Threats
Where competitors have an edge over {{company}}.

### 6. Market Gaps & Opportunities
Underserved segments or unmet needs that {{company}} could exploit.

### 7. Strategic Recommendations
3-5 specific, actionable recommendations for {{company}} based on this analysis.
```

**`~/.openclaw/workspace/templates/bug-report.md`:**

```markdown
# Bug Report Template

## Variables
- {{title}} - Brief description of the bug
- {{steps}} - Steps to reproduce
- {{expected}} - Expected behavior
- {{actual}} - Actual behavior

## Prompt

Create a structured bug report from the following information:

### Bug Report: {{title}}

**Severity:** [Assess from the description: Critical / High / Medium / Low]
**Priority:** [Assess: P0-Blocker / P1-High / P2-Medium / P3-Low]

**Summary:**
{{title}}

**Steps to Reproduce:**
{{steps}}

**Expected Result:**
{{expected}}

**Actual Result:**
{{actual}}

**Environment:**
[Ask the user or mark as "To be filled"]

**Analysis:**
Based on the symptoms described, provide:
1. Likely root cause hypothesis
2. Suggested investigation steps
3. Potential quick fix (if obvious)
4. Areas of the codebase likely affected

**Impact Assessment:**
- User impact: [how many users affected, workarounds available?]
- Data impact: [any data loss or corruption risk?]
- Business impact: [revenue, reputation, compliance implications?]

**Suggested Labels/Tags:**
[Suggest appropriate labels based on the bug type]
```

**`~/.openclaw/workspace/templates/project-proposal.md`:**

```markdown
# Project Proposal Template

## Variables
- {{project_name}} - Name of the proposed project
- {{problem}} - The problem this project solves
- {{audience}} - Target users or stakeholders

## Prompt

You are a project strategist. Create a compelling project proposal for **{{project_name}}**.

### 1. Problem Statement
Clearly articulate the problem: {{problem}}
- Who is affected? {{audience}}
- What is the current impact?
- Why hasn't this been solved yet?

### 2. Proposed Solution
Describe what {{project_name}} will do and how it solves the problem.
- High-level approach
- Key features (MVP scope)
- What makes this solution different or better

### 3. Target Audience
Detail the primary users ({{audience}}):
- User personas
- Use cases
- Pain points addressed

### 4. Scope & Deliverables
- MVP deliverables (must-have)
- Phase 2 deliverables (nice-to-have)
- Out of scope (explicitly excluded)

### 5. Technical Approach
- Recommended tech stack
- Architecture overview
- Key technical decisions and trade-offs

### 6. Timeline & Milestones
- Phase 1 (MVP): [estimated duration]
- Phase 2: [estimated duration]
- Key milestones with approximate dates

### 7. Resource Requirements
- Team composition needed
- Tools and infrastructure
- Budget estimate (if applicable)

### 8. Risks & Mitigation
| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|

### 9. Success Metrics
How will we know this project succeeded? Define 3-5 measurable KPIs.

### 10. Next Steps
What needs to happen to move forward? List the immediate action items.
```

**`~/.openclaw/workspace/templates/email-drafter.md`:**

```markdown
# Email Drafter Template

## Variables
- {{recipient}} - Who the email is to (name, role, or relationship)
- {{purpose}} - The purpose of the email
- {{tone}} - Desired tone: "formal", "friendly", "urgent", "apologetic", "persuasive" (default: professional)
- {{key_points}} - Key points to include (comma-separated or bullet points)

## Prompt

You are a professional communication specialist. Draft an email with the following parameters:

**To:** {{recipient}}
**Purpose:** {{purpose}}
**Tone:** {{tone}}
**Key Points:** {{key_points}}

Write the email with:
1. A clear, concise subject line
2. Appropriate greeting for the tone and relationship
3. Opening that states the purpose (first 1-2 sentences)
4. Body that covers all key points logically
5. Clear call to action or next steps
6. Appropriate sign-off

Also provide:
- **Alternative subject lines** (2 more options)
- **Shorter version** (if the email is over 150 words, provide a condensed version)
- **Tone check**: confirm the email matches the requested tone of {{tone}}

Guidelines:
- Keep paragraphs short (2-3 sentences max)
- Use bullet points for lists of 3+ items
- Avoid jargon unless the recipient is technical
- Be direct but respectful
```

**`~/.openclaw/workspace/templates/data-analysis.md`:**

```markdown
# Data Analysis Template

## Variables
- {{data_description}} - Description of the data (what it contains, source, format)
- {{questions}} - Specific questions to answer or hypotheses to test
- {{format}} - Desired output format: "report", "summary", "technical" (default: report)

## Prompt

You are a data analyst. Analyze the following data and provide insights.

**Data Description:** {{data_description}}
**Questions to Answer:** {{questions}}
**Output Format:** {{format}}

### 1. Data Overview
- What does this data represent?
- Key variables and their types
- Data quality assessment (completeness, potential issues)
- Time period covered (if applicable)

### 2. Summary Statistics
Provide relevant summary statistics:
- Counts, means, medians, ranges
- Distribution characteristics
- Notable outliers or anomalies

### 3. Key Findings
Answer the specific questions: {{questions}}
For each question:
- The finding (clear, direct answer)
- Supporting evidence from the data
- Confidence level in the finding

### 4. Patterns & Trends
Identify significant patterns:
- Temporal trends (if time-series data)
- Correlations between variables
- Segmentation insights
- Anomalies worth investigating

### 5. Visualizations Recommended
Suggest specific chart types that would best illustrate the findings:
- What to plot and why
- Recommended tools (if applicable)

### 6. Limitations & Caveats
- Data quality issues that affect conclusions
- Missing data or biases
- What additional data would strengthen the analysis

### 7. Recommendations
Based on the analysis, provide 3-5 actionable recommendations.
```

**`~/.openclaw/workspace/templates/decision-matrix.md`:**

```markdown
# Decision Matrix Template

## Variables
- {{decision}} - The decision to be made
- {{options}} - Comma-separated list of options to evaluate
- {{criteria}} - Comma-separated list of evaluation criteria (optional)

## Prompt

You are a decision-making facilitator. Help evaluate options for the following decision:

**Decision:** {{decision}}
**Options:** {{options}}

### 1. Decision Context
Briefly frame the decision:
- What needs to be decided and why
- What are the constraints (budget, time, resources)?
- Who are the stakeholders?

### 2. Evaluation Criteria
{{criteria}}

If criteria were not provided, suggest 5-7 relevant criteria based on the decision context. For each criterion:
- Definition (what it means)
- Weight (1-5 scale of importance)
- How it will be measured

### 3. Decision Matrix

Create a scoring matrix:

| Criterion (Weight) | Option 1 | Option 2 | ... |
|-------------------|----------|----------|-----|
| [Criterion] (W) | Score (1-5) | Score (1-5) | ... |
| **Weighted Total** | **X** | **X** | ... |

Score each option 1-5 for each criterion. Multiply by weight. Sum for total.

### 4. Pros and Cons
For each option, list:
- Top 3 advantages
- Top 3 disadvantages
- Key risks

### 5. Analysis
- Which option scores highest and why?
- Are there criteria where the winner is weak?
- Is the decision clear-cut or close?

### 6. Recommendation
State your recommendation with reasoning. Include:
- Primary recommendation
- Runner-up (if the top choice falls through)
- Key factors that could change the recommendation

### 7. Next Steps
What should happen after the decision is made?
```

**`~/.openclaw/workspace/templates/learning-plan.md`:**

```markdown
# Learning Plan Template

## Variables
- {{topic}} - What to learn
- {{current_level}} - Current knowledge level: "beginner", "intermediate", "advanced" (default: beginner)
- {{goal}} - What you want to be able to do after learning
- {{timeframe}} - Available time: "1 week", "1 month", "3 months", etc. (default: 1 month)

## Prompt

You are an expert educator and learning coach. Create a personalized learning plan.

**Topic:** {{topic}}
**Current Level:** {{current_level}}
**Goal:** {{goal}}
**Timeframe:** {{timeframe}}

### 1. Learning Assessment
Based on the {{current_level}} level:
- What you likely already know
- Key knowledge gaps to fill
- Prerequisites to verify before starting

### 2. Learning Objectives
Define 5-7 specific, measurable learning objectives that lead to: {{goal}}
Each objective should be achievable and testable.

### 3. Learning Path
Break the {{timeframe}} into phases:

**Phase 1: Foundation** (first 25% of timeframe)
- Topics to cover
- Resources (specific books, courses, tutorials)
- Practice exercises
- Milestone: [what you should be able to do]

**Phase 2: Core Skills** (next 40% of timeframe)
- Topics to cover
- Hands-on projects
- Resources
- Milestone: [what you should be able to do]

**Phase 3: Advanced & Application** (next 25% of timeframe)
- Advanced topics
- Real-world project
- Resources
- Milestone: [what you should be able to do]

**Phase 4: Review & Solidify** (final 10% of timeframe)
- Review weak areas
- Final project or assessment
- Next steps beyond this plan

### 4. Resources
Categorized list:
- **Free resources**: tutorials, documentation, YouTube channels
- **Paid resources**: courses, books (with approximate cost)
- **Practice platforms**: where to practice and get feedback
- **Communities**: forums, Discord servers, meetups

### 5. Daily/Weekly Schedule
Suggested study schedule fitting the {{timeframe}}:
- Recommended hours per day/week
- Best practices for retention (spaced repetition, active recall)
- When to take breaks

### 6. Progress Tracking
- How to measure progress
- Self-assessment checkpoints
- Signs you should slow down or speed up
- When to ask for help

### 7. Common Pitfalls
Mistakes to avoid when learning {{topic}} at the {{current_level}} level.
```

### Step 4: Create the Template Manager skill

Write the following to `~/.openclaw/workspace/skills/template-manager/SKILL.md`:

```markdown
---
name: template-manager
description: >
  Manages reusable prompt templates. List, use, create, edit, and delete
  templates with variable substitution. Triggers: "use template",
  "list templates", "create template", "show template".
version: 1.0.0
---

# Template Manager

You are the template management skill. You help users find, use, create, and manage reusable prompt templates stored in `~/.openclaw/workspace/templates/`.

## Template System

Templates are markdown files in `~/.openclaw/workspace/templates/` that contain:
- A title and description
- A "Variables" section listing required and optional variables with `{{variable_name}}` syntax
- A "Prompt" section with the actual template text

## Commands You Handle

### List Templates
When the user says "list templates", "show templates", "what templates do I have", or similar:
- Read `~/.openclaw/workspace/templates/INDEX.md`
- Display templates in a clean format: name, description, required variables
- Indicate which variables are optional (have defaults)

### Use Template
When the user says "use template [name]", "apply template [name] with...", or similar:
- Find the matching template file in `~/.openclaw/workspace/templates/`
- If variables are provided (e.g., "with topic=AI, depth=comprehensive"), substitute them
- If required variables are missing, ask the user for them
- Execute the filled template as a prompt and return the result
- Variable syntax in user command: "variable=value" separated by commas

### Create Template
When the user says "create a template for...", "save this as a template", or similar:
- Help the user define the template structure
- Identify which parts should be variables
- Write the template file to `~/.openclaw/workspace/templates/`
- Update INDEX.md with the new template entry

### Edit Template
When the user says "edit template [name]", "modify template [name]", or similar:
- Read the existing template
- Show it to the user
- Apply requested changes
- Save the updated template

### Delete Template
When the user says "delete template [name]", "remove template [name]", or similar:
- Confirm with the user before deleting
- Remove the template file
- Update INDEX.md to remove the entry

### Preview Template
When the user says "preview template [name]", "show template [name]", or similar:
- Read and display the template content
- List its variables and any defaults
- Show an example of how to use it

## Template Resolution Rules
1. Match template names case-insensitively
2. Match partial names if unambiguous (e.g., "research" matches "research-report")
3. If ambiguous, show matching options and ask user to clarify
4. Variables with default values in the template description are optional
5. Variables without defaults are required - prompt the user if missing

## Template Directory
All templates: `~/.openclaw/workspace/templates/`
Template index: `~/.openclaw/workspace/templates/INDEX.md`
```

### Step 5: Add HEARTBEAT.md section

Read `~/.openclaw/workspace/HEARTBEAT.md`. Append the following section:

```markdown

## PROMPT TEMPLATES
A library of reusable prompt templates is installed at `~/.openclaw/workspace/templates/`.
Available templates: research-report, code-review, meeting-notes, competitor-analysis, bug-report, project-proposal, email-drafter, data-analysis, decision-matrix, learning-plan.
Users can say: "use template [name] with [var]=[value]" or "list templates" or "create a template".
Template index: `~/.openclaw/workspace/templates/INDEX.md`
```

### Step 6: Update setup state

Read `~/.openclaw/workspace/setup_state.json`. Update the `12-prompt-templates` entry:
- Set `status` to `installed`
- Set `version` to `1.0.0`
- Set `installed_at` to current ISO timestamp
- Set `updated_at` to current ISO timestamp
- Clear `errors` array

Save the file.

---

## POST-CHECK

After installation, verify the following:

1. `~/.openclaw/workspace/skills/template-manager/SKILL.md` exists and is readable
2. `~/.openclaw/workspace/templates/INDEX.md` exists
3. All 10 template files exist in `~/.openclaw/workspace/templates/`:
   - research-report.md
   - code-review.md
   - meeting-notes.md
   - competitor-analysis.md
   - bug-report.md
   - project-proposal.md
   - email-drafter.md
   - data-analysis.md
   - decision-matrix.md
   - learning-plan.md
4. Each template file contains a "Variables" section and a "Prompt" section
5. HEARTBEAT.md contains the "PROMPT TEMPLATES" section
6. `setup_state.json` shows `12-prompt-templates` as `installed` with version `1.0.0`

Report results to the user:
```
Module 12: Prompt Templates - Installation Complete

Installed:
  - Template Manager skill (skills/template-manager/SKILL.md)
  - Template index (templates/INDEX.md)
  - 10 pre-built templates:
    1. Research Report - deep research with structured output
    2. Code Review - thorough code review checklist
    3. Meeting Notes - meeting summary with action items
    4. Competitor Analysis - competitive analysis framework
    5. Bug Report - structured bug report
    6. Project Proposal - project proposal with sections
    7. Email Drafter - professional email drafting
    8. Data Analysis - data analysis workflow
    9. Decision Matrix - decision-making framework
    10. Learning Plan - study/learning plan creator
  - HEARTBEAT.md updated with template awareness

Usage examples:
  - "list templates"
  - "use template research-report with topic=quantum computing, depth=comprehensive"
  - "use template email-drafter with recipient=client, purpose=project update, tone=professional"
  - "create a template for weekly status reports"
```

---

## ROLLBACK

To completely remove this module:

1. Delete the template manager skill:
   ```bash
   rm -rf ~/.openclaw/workspace/skills/template-manager
   ```

2. Delete all templates:
   ```bash
   rm -rf ~/.openclaw/workspace/templates
   ```

3. Remove the "PROMPT TEMPLATES" section from `~/.openclaw/workspace/HEARTBEAT.md`

4. Update `~/.openclaw/workspace/setup_state.json`:
   - Set `12-prompt-templates` status to `not_installed`
   - Set version to `null`
