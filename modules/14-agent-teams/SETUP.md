# Module 14: Agent Teams - Team Organization, Workflows & Performance

```
Module:       14-agent-teams
Version:      1.0.0
Dependencies: 06-autonomous-agents
Description:  Advanced team organization patterns, workflow templates, agent
              performance tracking, and Mission Control team dashboard. Enables
              structured collaboration between agents with communication protocols,
              quality gates, and conflict resolution.
```

---

## PRE-CHECK

Before installing, verify:

1. Run: `ls ~/.openclaw/workspace/setup_state.json` - State file must exist
2. Check dependency: Read `setup_state.json` and verify `06-autonomous-agents` has status `installed`
   - If not installed, tell the user: "Module 06 (Autonomous Agents) must be installed first. Install it now?"
3. Run: `ls ~/.openclaw/workspace/HEARTBEAT.md` - Must exist
4. Run: `ls ~/.openclaw/workspace/AGENTS.md` - Must exist (created by module 06)
5. Check if already installed: `ls ~/.openclaw/workspace/teams.json 2>/dev/null`
   - If it exists, read it and ask: "teams.json already exists. Merge with new team configuration or overwrite?"
6. Check if team-manager skill exists: `ls ~/.openclaw/workspace/skills/team-manager/SKILL.md 2>/dev/null`
   - If it exists, ask: "Team manager skill already exists. Overwrite with updated version?"

---

## INSTALLATION STEPS

### Step 1: Create directory structure

```bash
mkdir -p ~/.openclaw/workspace/skills/team-manager
mkdir -p ~/.openclaw/workspace/data
mkdir -p ~/.openclaw/workspace/workflows
mkdir -p ~/.openclaw/workspace/mission-control
```

### Step 2: Ask the user about team preferences

Before configuring teams, ask the user:

> **What kind of work does your team primarily do?** This helps me set up the right default team and workflows:
>
> 1. Software Development (coding, testing, deployment)
> 2. Research & Analysis (data gathering, reports, insights)
> 3. Content Creation (writing, marketing, documentation)
> 4. DevOps & Infrastructure (monitoring, deployment, incident response)
> 5. Mixed / All of the above
>
> I will configure your default team and enable relevant workflow templates based on your answer.

Based on the user's answer, select the appropriate default team preset in Step 4.

### Step 3: Create the Team Manager Skill

Write the following to `~/.openclaw/workspace/skills/team-manager/SKILL.md`:

```markdown
# Skill: Team Manager

## Metadata
- Name: team-manager
- Version: 1.0.0
- Triggers: "create team", "list teams", "team status", "assign agent", "activate team", "team performance", "workflow", "standup", "handoff"
- Dependencies: agent-orchestrator
- Category: team-management

## Description

Manages agent teams, workflow execution, performance tracking, and inter-agent communication. Provides structured collaboration patterns for groups of agents working on complex tasks.

## Commands

### create team [name]

Create a new team. Can use presets or custom configuration.

**Presets available:**
- `dev-team` - Software development (Chief, Coder, QA Engineer, DevOps, Writer)
- `research-team` - Research and analysis (Chief, Researcher, Data Analyst, Writer)
- `content-team` - Content creation (Chief, Writer, Researcher, Designer, Translator)
- `ops-team` - Operations and infrastructure (Chief, DevOps, Sysadmin, Coder, QA Engineer)
- `full-team` - All available agents

**Process:**
1. If a preset name is given, load its configuration
2. If custom, ask the user which agents to include
3. Ask which workflows to associate with the team
4. Write team entry to `~/.openclaw/workspace/teams.json`
5. Log creation in agent metrics

**Example:**
```
User: create team dev-team
Bot: Created team "Development Team" with agents: Chief, Coder, QA Engineer, DevOps, Writer.
     Associated workflows: software-development, code-review.
     Set as active team. Run "team status" to see details.
```

### list teams

Display all configured teams with their members and status.

**Process:**
1. Read `~/.openclaw/workspace/teams.json`
2. Format and display each team with:
   - Team name and ID
   - Member agents (with availability status)
   - Associated workflows
   - Performance summary (tasks completed, avg quality)
   - Whether it is the active team

**Output format:**
```
Teams configured: 2

[ACTIVE] dev-team - Development Team
  Agents: Chief, Coder, QA Engineer, DevOps, Writer
  Workflows: software-development, code-review
  Stats: 42 tasks completed, avg quality 4.2/5

research-team - Research Team
  Agents: Chief, Researcher, Data Analyst, Writer
  Workflows: research-report
  Stats: 15 tasks completed, avg quality 4.5/5
```

### team status

Show detailed status of the active team: which agents are assigned, their current availability, recent activity, and any active workflows.

**Process:**
1. Read `~/.openclaw/workspace/teams.json` for active team
2. Read `~/.openclaw/workspace/data/agent-metrics.json` for agent stats
3. Display per-agent status within the team

**Output format:**
```
Active Team: Development Team (dev-team)

Agent          | Status    | Last Active       | Tasks (24h) | Quality
-------------- | --------- | ----------------- | ----------- | -------
Chief          | Available | 10 min ago        | 5           | 4.5/5
Coder          | Busy      | Now (task #47)    | 12          | 4.3/5
QA Engineer    | Available | 2 hr ago          | 8           | 4.1/5
DevOps         | Available | 1 hr ago          | 3           | 4.6/5
Writer         | Available | 30 min ago        | 4           | 4.4/5

Active Workflows: software-development (task #47, step 3/7)
```

### assign [agent] to [team]

Move an agent to a different team or add an agent to a team.

**Process:**
1. Validate the agent exists in AGENTS.md
2. Validate the target team exists in teams.json
3. Check if the agent is already in another team - if so, ask whether to move or add to multiple teams
4. Update teams.json
5. Log the assignment change

**Example:**
```
User: assign researcher to dev-team
Bot: Added Researcher to Development Team. Researcher is now in: dev-team, research-team.
```

### activate team [name]

Switch the active team. The active team determines which agents and workflows are prioritized.

**Process:**
1. Validate team exists
2. Update `active_team` in teams.json
3. Notify all team agents of activation (log entry)
4. Display team summary

### team performance

Show detailed performance metrics for the active team or a specified team.

**Process:**
1. Read `~/.openclaw/workspace/data/agent-metrics.json`
2. Filter by team members
3. Calculate team-level aggregates
4. Display performance dashboard

**Output format:**
```
Performance Report: Development Team
Period: Last 30 days

Overall:
  Tasks Completed: 127
  Average Quality: 4.3/5
  Average Response Time: 2.4 min
  Error Rate: 3.1%

Per Agent:
  Chief          | 22 tasks | 4.5 quality | 1.8 min avg | 1.2% errors
  Coder          | 45 tasks | 4.2 quality | 3.1 min avg | 4.5% errors
  QA Engineer    | 31 tasks | 4.1 quality | 2.2 min avg | 2.8% errors
  DevOps         | 14 tasks | 4.6 quality | 2.8 min avg | 1.1% errors
  Writer         | 15 tasks | 4.4 quality | 2.1 min avg | 3.0% errors

Top Performer: DevOps (highest quality, lowest error rate)
Needs Attention: Coder (highest error rate - review recent failures)

Workflow Efficiency:
  software-development: avg 18 min end-to-end, 95% completion rate
  code-review: avg 8 min end-to-end, 100% completion rate
```

### run workflow [name]

Execute a predefined workflow with the active team.

**Process:**
1. Load workflow template from `~/.openclaw/workspace/workflows/`
2. Verify all required agents are in the active team
3. Execute steps sequentially, with quality gates between steps
4. Track progress in workflow state
5. Report results at each step and on completion

### standup

Run a virtual standup with the active team.

**Process:**
1. Poll each agent in the active team
2. For each agent, gather:
   - What they completed since last standup
   - What they are working on now
   - Any blockers or concerns
3. Compile and present standup summary
4. Log standup in agent metrics

### handoff [from-agent] [to-agent]

Execute a structured handoff between agents.

**Process:**
1. Gather summary from the source agent:
   - What was done
   - Deliverables produced
   - Concerns or flags
   - Recommended focus for the next agent
2. Pass context to the target agent
3. Confirm the target agent has received and understood
4. Log the handoff

## Quality Gates

Before proceeding between workflow steps, verify:
1. Output meets minimum quality threshold (configurable, default 3/5)
2. All required deliverables are present
3. No critical flags or errors from the previous step
4. If gate fails, escalate to Chief for review

## Error Handling

- If a team is referenced that does not exist: suggest available teams
- If an agent is referenced that does not exist: list available agents from AGENTS.md
- If a workflow step fails: pause workflow, notify Chief, ask user how to proceed
- If metrics file is corrupted: rebuild from available logs, warn user
```

### Step 4: Create Team Configuration File

Write the following to `~/.openclaw/workspace/teams.json`. Adjust the default team based on the user's answer from Step 2.

**If user chose Software Development (option 1):**

```json
{
  "schema_version": "1.0.0",
  "active_team": "dev-team",
  "teams": {
    "dev-team": {
      "name": "Development Team",
      "description": "Full-stack software development and deployment",
      "agents": ["chief", "coder", "qa-engineer", "devops", "writer"],
      "workflows": ["software-development", "code-review"],
      "created_at": "<current ISO timestamp>",
      "updated_at": "<current ISO timestamp>",
      "performance": {
        "tasks_completed": 0,
        "avg_quality": 0,
        "total_workflow_runs": 0,
        "success_rate": 0
      },
      "settings": {
        "auto_standup": false,
        "quality_threshold": 3,
        "max_parallel_tasks": 3,
        "handoff_protocol": "standard"
      }
    }
  },
  "global_settings": {
    "default_quality_threshold": 3,
    "standup_frequency": "per_session",
    "performance_tracking": true,
    "metrics_retention_days": 90,
    "conflict_resolution": "chief_arbitrates"
  }
}
```

**If user chose Research & Analysis (option 2):**

```json
{
  "schema_version": "1.0.0",
  "active_team": "research-team",
  "teams": {
    "research-team": {
      "name": "Research Team",
      "description": "Research, data analysis, and report generation",
      "agents": ["chief", "researcher", "data-analyst", "writer"],
      "workflows": ["research-report"],
      "created_at": "<current ISO timestamp>",
      "updated_at": "<current ISO timestamp>",
      "performance": {
        "tasks_completed": 0,
        "avg_quality": 0,
        "total_workflow_runs": 0,
        "success_rate": 0
      },
      "settings": {
        "auto_standup": false,
        "quality_threshold": 3,
        "max_parallel_tasks": 2,
        "handoff_protocol": "standard"
      }
    }
  },
  "global_settings": {
    "default_quality_threshold": 3,
    "standup_frequency": "per_session",
    "performance_tracking": true,
    "metrics_retention_days": 90,
    "conflict_resolution": "chief_arbitrates"
  }
}
```

**If user chose Content Creation (option 3):**

```json
{
  "schema_version": "1.0.0",
  "active_team": "content-team",
  "teams": {
    "content-team": {
      "name": "Content Team",
      "description": "Content strategy, creation, and localization",
      "agents": ["chief", "writer", "researcher", "designer", "translator"],
      "workflows": ["content-creation"],
      "created_at": "<current ISO timestamp>",
      "updated_at": "<current ISO timestamp>",
      "performance": {
        "tasks_completed": 0,
        "avg_quality": 0,
        "total_workflow_runs": 0,
        "success_rate": 0
      },
      "settings": {
        "auto_standup": false,
        "quality_threshold": 3,
        "max_parallel_tasks": 2,
        "handoff_protocol": "standard"
      }
    }
  },
  "global_settings": {
    "default_quality_threshold": 3,
    "standup_frequency": "per_session",
    "performance_tracking": true,
    "metrics_retention_days": 90,
    "conflict_resolution": "chief_arbitrates"
  }
}
```

**If user chose DevOps (option 4):**

```json
{
  "schema_version": "1.0.0",
  "active_team": "ops-team",
  "teams": {
    "ops-team": {
      "name": "Operations Team",
      "description": "Infrastructure management and incident response",
      "agents": ["chief", "devops", "sysadmin", "coder", "qa-engineer"],
      "workflows": ["incident-response"],
      "created_at": "<current ISO timestamp>",
      "updated_at": "<current ISO timestamp>",
      "performance": {
        "tasks_completed": 0,
        "avg_quality": 0,
        "total_workflow_runs": 0,
        "success_rate": 0
      },
      "settings": {
        "auto_standup": false,
        "quality_threshold": 3,
        "max_parallel_tasks": 4,
        "handoff_protocol": "standard"
      }
    }
  },
  "global_settings": {
    "default_quality_threshold": 3,
    "standup_frequency": "per_session",
    "performance_tracking": true,
    "metrics_retention_days": 90,
    "conflict_resolution": "chief_arbitrates"
  }
}
```

**If user chose Mixed / All (option 5):**

Create all four teams with `dev-team` as active.

### Step 5: Create Workflow Templates

Write the following workflow template files.

#### 5a: Software Development Workflow

Write to `~/.openclaw/workspace/workflows/software-development.json`:

```json
{
  "id": "software-development",
  "name": "Software Development Workflow",
  "version": "1.0.0",
  "description": "End-to-end software development from user story to deployment and documentation",
  "required_agents": ["chief", "coder", "qa-engineer", "devops", "writer"],
  "optional_agents": ["security-auditor", "researcher"],
  "estimated_duration": "30-60 min",
  "steps": [
    {
      "step": 1,
      "name": "Define User Story",
      "agent": "chief",
      "description": "Write a clear user story with acceptance criteria based on the user's request",
      "inputs": ["user_request"],
      "outputs": ["user_story", "acceptance_criteria", "technical_notes"],
      "quality_gate": {
        "enabled": true,
        "criteria": "User story has clear who/what/why, at least 3 acceptance criteria defined",
        "min_quality": 3
      }
    },
    {
      "step": 2,
      "name": "Technical Planning",
      "agent": "chief",
      "description": "Break the user story into technical tasks with estimates and dependencies",
      "inputs": ["user_story", "acceptance_criteria"],
      "outputs": ["task_list", "architecture_notes", "risk_assessment"],
      "quality_gate": {
        "enabled": true,
        "criteria": "All tasks have clear scope, estimates, and assigned agents",
        "min_quality": 3
      }
    },
    {
      "step": 3,
      "name": "Implementation",
      "agent": "coder",
      "description": "Implement the solution according to the technical plan",
      "inputs": ["task_list", "architecture_notes"],
      "outputs": ["code_changes", "unit_tests", "implementation_notes"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Code compiles/runs, unit tests pass, follows project conventions",
        "min_quality": 4
      }
    },
    {
      "step": 4,
      "name": "Testing",
      "agent": "qa-engineer",
      "description": "Run comprehensive tests including edge cases and integration tests",
      "inputs": ["code_changes", "acceptance_criteria", "unit_tests"],
      "outputs": ["test_report", "bugs_found", "coverage_report"],
      "quality_gate": {
        "enabled": true,
        "criteria": "All acceptance criteria verified, no critical bugs, test coverage above 80%",
        "min_quality": 4
      }
    },
    {
      "step": 5,
      "name": "Security Review",
      "agent": "security-auditor",
      "description": "Check for vulnerabilities, injection risks, auth issues, and data exposure",
      "inputs": ["code_changes", "architecture_notes"],
      "outputs": ["security_report", "vulnerabilities_found", "remediation_steps"],
      "quality_gate": {
        "enabled": true,
        "criteria": "No critical or high vulnerabilities, all medium issues documented",
        "min_quality": 4
      },
      "optional": true,
      "skip_message": "Security review skipped (no security-auditor in team). Consider adding one for production code."
    },
    {
      "step": 6,
      "name": "Deployment",
      "agent": "devops",
      "description": "Deploy the code changes to the target environment",
      "inputs": ["code_changes", "test_report", "security_report"],
      "outputs": ["deployment_status", "deployment_log", "rollback_plan"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Deployment successful, health checks pass, rollback plan documented",
        "min_quality": 4
      }
    },
    {
      "step": 7,
      "name": "Documentation",
      "agent": "writer",
      "description": "Document the changes, update README, write changelog entry",
      "inputs": ["user_story", "code_changes", "deployment_status"],
      "outputs": ["documentation_updates", "changelog_entry"],
      "quality_gate": {
        "enabled": false
      }
    }
  ],
  "on_failure": {
    "action": "pause_and_notify",
    "notify": ["chief", "user"],
    "message": "Workflow paused at step {step_name}. Quality gate not met: {gate_failure_reason}"
  },
  "on_completion": {
    "action": "summary_report",
    "notify": ["user"],
    "update_metrics": true
  }
}
```

#### 5b: Research & Report Workflow

Write to `~/.openclaw/workspace/workflows/research-report.json`:

```json
{
  "id": "research-report",
  "name": "Research & Report Workflow",
  "version": "1.0.0",
  "description": "Structured research process from scope definition to final report",
  "required_agents": ["chief", "researcher", "writer"],
  "optional_agents": ["data-analyst"],
  "estimated_duration": "20-45 min",
  "steps": [
    {
      "step": 1,
      "name": "Define Research Scope",
      "agent": "chief",
      "description": "Define the research question, scope boundaries, required sources, and expected output format",
      "inputs": ["user_request"],
      "outputs": ["research_brief", "scope_boundaries", "source_requirements"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Clear research question, defined scope, identified source types",
        "min_quality": 3
      }
    },
    {
      "step": 2,
      "name": "Data Gathering",
      "agent": "researcher",
      "description": "Gather data from multiple sources, evaluate credibility, and organize findings",
      "inputs": ["research_brief", "scope_boundaries", "source_requirements"],
      "outputs": ["raw_findings", "source_list", "confidence_ratings"],
      "quality_gate": {
        "enabled": true,
        "criteria": "At least 3 credible sources consulted, findings organized by theme",
        "min_quality": 3
      }
    },
    {
      "step": 3,
      "name": "Data Processing",
      "agent": "data-analyst",
      "description": "Process raw data, create visualizations, identify trends and patterns",
      "inputs": ["raw_findings"],
      "outputs": ["processed_data", "visualizations", "trend_analysis"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Data properly structured, key trends identified, visualizations clear",
        "min_quality": 3
      },
      "optional": true,
      "skip_message": "Data processing skipped (no data-analyst in team). Researcher findings passed directly to Writer."
    },
    {
      "step": 4,
      "name": "Report Compilation",
      "agent": "writer",
      "description": "Compile all findings into a structured, readable report",
      "inputs": ["raw_findings", "processed_data", "visualizations", "research_brief"],
      "outputs": ["draft_report"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Report addresses the research question, well-structured, sources cited",
        "min_quality": 4
      }
    },
    {
      "step": 5,
      "name": "Final Review",
      "agent": "chief",
      "description": "Review the final report for accuracy, completeness, and quality",
      "inputs": ["draft_report", "research_brief"],
      "outputs": ["final_report", "review_notes"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Report is accurate, complete, well-structured, and answers the original question",
        "min_quality": 4
      }
    }
  ],
  "on_failure": {
    "action": "pause_and_notify",
    "notify": ["chief", "user"],
    "message": "Research workflow paused at step {step_name}: {gate_failure_reason}"
  },
  "on_completion": {
    "action": "deliver_report",
    "notify": ["user"],
    "update_metrics": true
  }
}
```

#### 5c: Content Creation Workflow

Write to `~/.openclaw/workspace/workflows/content-creation.json`:

```json
{
  "id": "content-creation",
  "name": "Content Creation Workflow",
  "version": "1.0.0",
  "description": "Content strategy, creation, review, and optional localization",
  "required_agents": ["chief", "writer", "researcher"],
  "optional_agents": ["designer", "translator"],
  "estimated_duration": "20-40 min",
  "steps": [
    {
      "step": 1,
      "name": "Content Strategy",
      "agent": "chief",
      "description": "Define content goals, target audience, tone, format, and key messages",
      "inputs": ["user_request"],
      "outputs": ["content_brief", "target_audience", "tone_guidelines", "key_messages"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Clear objectives, defined audience, tone specified",
        "min_quality": 3
      }
    },
    {
      "step": 2,
      "name": "Topic Research",
      "agent": "researcher",
      "description": "Gather relevant data, examples, statistics, and competitive content analysis",
      "inputs": ["content_brief", "target_audience"],
      "outputs": ["topic_data", "competitive_analysis", "supporting_facts"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Relevant data gathered, facts verified, competitive landscape understood",
        "min_quality": 3
      }
    },
    {
      "step": 3,
      "name": "Content Drafting",
      "agent": "writer",
      "description": "Create the content draft incorporating research and following the content brief",
      "inputs": ["content_brief", "topic_data", "tone_guidelines", "key_messages"],
      "outputs": ["content_draft", "suggested_visuals"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Draft matches brief, correct tone, key messages incorporated, well-structured",
        "min_quality": 4
      }
    },
    {
      "step": 4,
      "name": "Visual Suggestions",
      "agent": "designer",
      "description": "Suggest visual elements, image descriptions, layout recommendations",
      "inputs": ["content_draft", "suggested_visuals", "target_audience"],
      "outputs": ["visual_specs", "layout_recommendations"],
      "quality_gate": {
        "enabled": false
      },
      "optional": true,
      "skip_message": "Visual design skipped (no designer in team). Content draft delivered as-is."
    },
    {
      "step": 5,
      "name": "Localization",
      "agent": "translator",
      "description": "Translate and culturally adapt content for target markets if needed",
      "inputs": ["content_draft", "target_audience"],
      "outputs": ["localized_versions"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Translation accurate, culturally appropriate, maintains tone",
        "min_quality": 4
      },
      "optional": true,
      "skip_message": "Localization skipped (no translator in team or single-language content)."
    },
    {
      "step": 6,
      "name": "Final Review & Approval",
      "agent": "chief",
      "description": "Review all content for quality, brand alignment, and completeness",
      "inputs": ["content_draft", "visual_specs", "localized_versions"],
      "outputs": ["approved_content", "revision_notes"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Content meets brief objectives, brand-consistent, ready for publication",
        "min_quality": 4
      }
    }
  ],
  "on_failure": {
    "action": "pause_and_notify",
    "notify": ["chief", "user"],
    "message": "Content workflow paused at step {step_name}: {gate_failure_reason}"
  },
  "on_completion": {
    "action": "deliver_content",
    "notify": ["user"],
    "update_metrics": true
  }
}
```

#### 5d: Incident Response Workflow

Write to `~/.openclaw/workspace/workflows/incident-response.json`:

```json
{
  "id": "incident-response",
  "name": "Incident Response Workflow",
  "version": "1.0.0",
  "description": "Rapid incident detection, investigation, resolution, and post-mortem",
  "required_agents": ["chief", "devops", "coder"],
  "optional_agents": ["qa-engineer", "writer", "sysadmin"],
  "estimated_duration": "15-45 min",
  "steps": [
    {
      "step": 1,
      "name": "Issue Detection & Triage",
      "agent": "chief",
      "description": "Assess the reported issue, determine severity, and assign priority",
      "inputs": ["incident_report"],
      "outputs": ["severity_level", "affected_systems", "initial_assessment", "priority"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Severity classified (P0-P3), affected systems identified, response team assigned",
        "min_quality": 3
      }
    },
    {
      "step": 2,
      "name": "Investigation",
      "agent": "devops",
      "description": "Investigate the root cause: check logs, metrics, recent deployments, and infrastructure status",
      "inputs": ["severity_level", "affected_systems", "initial_assessment"],
      "outputs": ["root_cause_analysis", "affected_scope", "investigation_log"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Root cause identified or narrowed to 2-3 hypotheses, evidence collected",
        "min_quality": 3
      }
    },
    {
      "step": 3,
      "name": "Fix Implementation",
      "agent": "coder",
      "description": "Implement the fix based on root cause analysis. Prioritize stability over perfection.",
      "inputs": ["root_cause_analysis", "affected_scope"],
      "outputs": ["fix_code", "fix_description", "rollback_instructions"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Fix addresses root cause, rollback plan exists, no new risks introduced",
        "min_quality": 4
      }
    },
    {
      "step": 4,
      "name": "Verification",
      "agent": "qa-engineer",
      "description": "Verify the fix resolves the issue without introducing regressions",
      "inputs": ["fix_code", "affected_systems", "root_cause_analysis"],
      "outputs": ["verification_report", "regression_check"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Issue confirmed resolved, no regressions found, monitoring shows improvement",
        "min_quality": 4
      },
      "optional": true,
      "skip_message": "Verification by QA skipped. DevOps should verify deployment manually."
    },
    {
      "step": 5,
      "name": "Post-Mortem",
      "agent": "writer",
      "description": "Document the incident: timeline, root cause, resolution, lessons learned, and action items",
      "inputs": ["incident_report", "root_cause_analysis", "fix_description", "verification_report"],
      "outputs": ["post_mortem_document", "action_items"],
      "quality_gate": {
        "enabled": false
      },
      "optional": true,
      "skip_message": "Post-mortem skipped. Consider writing one manually for significant incidents."
    }
  ],
  "on_failure": {
    "action": "escalate_immediately",
    "notify": ["chief", "user"],
    "message": "INCIDENT: Workflow blocked at step {step_name}. Manual intervention required: {gate_failure_reason}"
  },
  "on_completion": {
    "action": "incident_resolved",
    "notify": ["user"],
    "update_metrics": true
  }
}
```

#### 5e: Code Review Workflow

Write to `~/.openclaw/workspace/workflows/code-review.json`:

```json
{
  "id": "code-review",
  "name": "Code Review Workflow",
  "version": "1.0.0",
  "description": "Multi-perspective code review covering security, quality, and architecture",
  "required_agents": ["chief", "coder"],
  "optional_agents": ["security-auditor", "qa-engineer"],
  "estimated_duration": "10-25 min",
  "steps": [
    {
      "step": 1,
      "name": "Code Submission",
      "agent": "coder",
      "description": "Prepare code for review: summarize changes, note key decisions, flag areas of concern",
      "inputs": ["code_diff", "context"],
      "outputs": ["review_summary", "change_description", "areas_of_concern"],
      "quality_gate": {
        "enabled": false
      }
    },
    {
      "step": 2,
      "name": "Security Review",
      "agent": "security-auditor",
      "description": "Check for vulnerabilities: injection, auth bypass, data leaks, insecure dependencies",
      "inputs": ["code_diff", "review_summary"],
      "outputs": ["security_findings", "risk_level"],
      "quality_gate": {
        "enabled": true,
        "criteria": "No critical vulnerabilities found. High-severity issues must be flagged.",
        "min_quality": 4
      },
      "optional": true,
      "skip_message": "Security review skipped (no security-auditor). Consider manual security check."
    },
    {
      "step": 3,
      "name": "Test Coverage Check",
      "agent": "qa-engineer",
      "description": "Evaluate test coverage, identify untested paths, suggest additional tests",
      "inputs": ["code_diff", "review_summary"],
      "outputs": ["coverage_analysis", "suggested_tests", "test_gaps"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Critical paths have tests, no obvious test gaps for new functionality",
        "min_quality": 3
      },
      "optional": true,
      "skip_message": "Test coverage check skipped (no qa-engineer). Review tests manually."
    },
    {
      "step": 4,
      "name": "Architecture Review",
      "agent": "chief",
      "description": "Review architecture decisions, patterns, maintainability, and alignment with project standards",
      "inputs": ["code_diff", "review_summary", "security_findings", "coverage_analysis"],
      "outputs": ["architecture_feedback", "approval_status", "required_changes"],
      "quality_gate": {
        "enabled": true,
        "criteria": "Code follows project patterns, no architectural concerns, maintainable",
        "min_quality": 3
      }
    },
    {
      "step": 5,
      "name": "Merge Decision",
      "agent": "chief",
      "description": "Final merge decision based on all review feedback",
      "inputs": ["security_findings", "coverage_analysis", "architecture_feedback", "areas_of_concern"],
      "outputs": ["merge_decision", "conditions", "final_notes"],
      "quality_gate": {
        "enabled": false
      }
    }
  ],
  "on_failure": {
    "action": "request_changes",
    "notify": ["coder", "user"],
    "message": "Code review: changes requested at step {step_name}. {gate_failure_reason}"
  },
  "on_completion": {
    "action": "review_complete",
    "notify": ["user"],
    "update_metrics": true
  }
}
```

### Step 6: Create Agent Performance Metrics File

Write the following to `~/.openclaw/workspace/data/agent-metrics.json`:

```json
{
  "schema_version": "1.0.0",
  "last_updated": "<current ISO timestamp>",
  "agents": {
    "chief": {
      "tasks_completed": 0,
      "tasks_failed": 0,
      "avg_quality_score": 0,
      "total_quality_points": 0,
      "avg_response_time_ms": 0,
      "total_response_time_ms": 0,
      "error_count": 0,
      "specialization_scores": {
        "planning": 0,
        "review": 0,
        "delegation": 0,
        "conflict_resolution": 0
      },
      "recent_tasks": [],
      "streaks": {
        "current_success_streak": 0,
        "best_success_streak": 0
      }
    },
    "coder": {
      "tasks_completed": 0,
      "tasks_failed": 0,
      "avg_quality_score": 0,
      "total_quality_points": 0,
      "avg_response_time_ms": 0,
      "total_response_time_ms": 0,
      "error_count": 0,
      "specialization_scores": {
        "implementation": 0,
        "debugging": 0,
        "refactoring": 0,
        "code_review": 0
      },
      "recent_tasks": [],
      "streaks": {
        "current_success_streak": 0,
        "best_success_streak": 0
      }
    },
    "qa-engineer": {
      "tasks_completed": 0,
      "tasks_failed": 0,
      "avg_quality_score": 0,
      "total_quality_points": 0,
      "avg_response_time_ms": 0,
      "total_response_time_ms": 0,
      "error_count": 0,
      "specialization_scores": {
        "testing": 0,
        "bug_detection": 0,
        "coverage_analysis": 0,
        "regression_testing": 0
      },
      "recent_tasks": [],
      "streaks": {
        "current_success_streak": 0,
        "best_success_streak": 0
      }
    },
    "devops": {
      "tasks_completed": 0,
      "tasks_failed": 0,
      "avg_quality_score": 0,
      "total_quality_points": 0,
      "avg_response_time_ms": 0,
      "total_response_time_ms": 0,
      "error_count": 0,
      "specialization_scores": {
        "deployment": 0,
        "monitoring": 0,
        "infrastructure": 0,
        "incident_response": 0
      },
      "recent_tasks": [],
      "streaks": {
        "current_success_streak": 0,
        "best_success_streak": 0
      }
    },
    "researcher": {
      "tasks_completed": 0,
      "tasks_failed": 0,
      "avg_quality_score": 0,
      "total_quality_points": 0,
      "avg_response_time_ms": 0,
      "total_response_time_ms": 0,
      "error_count": 0,
      "specialization_scores": {
        "web_research": 0,
        "data_gathering": 0,
        "analysis": 0,
        "source_evaluation": 0
      },
      "recent_tasks": [],
      "streaks": {
        "current_success_streak": 0,
        "best_success_streak": 0
      }
    },
    "writer": {
      "tasks_completed": 0,
      "tasks_failed": 0,
      "avg_quality_score": 0,
      "total_quality_points": 0,
      "avg_response_time_ms": 0,
      "total_response_time_ms": 0,
      "error_count": 0,
      "specialization_scores": {
        "technical_writing": 0,
        "creative_writing": 0,
        "editing": 0,
        "documentation": 0
      },
      "recent_tasks": [],
      "streaks": {
        "current_success_streak": 0,
        "best_success_streak": 0
      }
    },
    "security-auditor": {
      "tasks_completed": 0,
      "tasks_failed": 0,
      "avg_quality_score": 0,
      "total_quality_points": 0,
      "avg_response_time_ms": 0,
      "total_response_time_ms": 0,
      "error_count": 0,
      "specialization_scores": {
        "vulnerability_detection": 0,
        "code_audit": 0,
        "compliance": 0,
        "threat_modeling": 0
      },
      "recent_tasks": [],
      "streaks": {
        "current_success_streak": 0,
        "best_success_streak": 0
      }
    }
  },
  "task_log": [],
  "workflow_log": []
}
```

**Schema for `recent_tasks` entries:**

```json
{
  "task_id": "string (UUID)",
  "timestamp": "ISO 8601 datetime",
  "workflow_id": "string or null",
  "step_name": "string",
  "quality_score": "number (1-5)",
  "response_time_ms": "number",
  "success": "boolean",
  "error_message": "string or null"
}
```

Keep only the last 50 entries per agent in `recent_tasks` to prevent file growth.

**Schema for `task_log` entries:**

```json
{
  "task_id": "string (UUID)",
  "timestamp": "ISO 8601 datetime",
  "agent": "string",
  "team": "string",
  "workflow_id": "string or null",
  "description": "string",
  "quality_score": "number (1-5)",
  "response_time_ms": "number",
  "success": "boolean"
}
```

Keep only the last 500 entries in `task_log`.

**Schema for `workflow_log` entries:**

```json
{
  "workflow_id": "string (UUID)",
  "workflow_type": "string",
  "team": "string",
  "started_at": "ISO 8601 datetime",
  "completed_at": "ISO 8601 datetime or null",
  "status": "completed | failed | in_progress | paused",
  "steps_completed": "number",
  "total_steps": "number",
  "quality_scores": { "step_name": "number" },
  "failure_reason": "string or null"
}
```

Keep only the last 100 entries in `workflow_log`.

### Step 7: Create Mission Control Team Dashboard Data

Write the following to `~/.openclaw/workspace/mission-control/team-dashboard-data.json`:

```json
{
  "schema_version": "1.0.0",
  "last_updated": "<current ISO timestamp>",
  "dashboard": {
    "team_composition": {
      "description": "Visual map of teams and their agent members",
      "data": {
        "teams": [],
        "unassigned_agents": []
      }
    },
    "workflow_pipeline": {
      "description": "Status of all active and recent workflow executions",
      "active_workflows": [],
      "recent_completed": [],
      "schema": {
        "workflow_entry": {
          "id": "string",
          "type": "string",
          "team": "string",
          "status": "in_progress | completed | failed | paused",
          "current_step": "number",
          "total_steps": "number",
          "started_at": "ISO datetime",
          "estimated_completion": "ISO datetime or null"
        }
      }
    },
    "agent_utilization": {
      "description": "Heatmap data showing agent activity levels over time",
      "period": "24h",
      "data": {},
      "schema": {
        "agent_entry": {
          "agent_id": "string",
          "utilization_percent": "number (0-100)",
          "tasks_in_period": "number",
          "idle_time_percent": "number (0-100)",
          "busiest_hour": "number (0-23)"
        }
      }
    },
    "performance_trends": {
      "description": "Quality and throughput trends over configurable time periods",
      "periods": {
        "daily": [],
        "weekly": [],
        "monthly": []
      },
      "schema": {
        "trend_entry": {
          "period_start": "ISO date",
          "period_end": "ISO date",
          "tasks_completed": "number",
          "avg_quality": "number",
          "workflow_success_rate": "number (0-100)",
          "avg_response_time_ms": "number"
        }
      }
    },
    "active_workflow_progress": {
      "description": "Detailed progress for currently running workflows",
      "workflows": [],
      "schema": {
        "progress_entry": {
          "workflow_id": "string",
          "workflow_name": "string",
          "team": "string",
          "steps": [
            {
              "step": "number",
              "name": "string",
              "agent": "string",
              "status": "pending | in_progress | completed | failed | skipped",
              "quality_score": "number or null",
              "started_at": "ISO datetime or null",
              "completed_at": "ISO datetime or null"
            }
          ]
        }
      }
    }
  },
  "refresh_interval_seconds": 30,
  "data_source": "~/.openclaw/workspace/data/agent-metrics.json"
}
```

### Step 8: Update HEARTBEAT.md with Team Awareness

Append the following section to `~/.openclaw/workspace/HEARTBEAT.md`:

```markdown

---

## Team Organization

**Active Team:** <active team name from teams.json>
**Team Members:** <comma-separated list of agents in active team>
**Available Workflows:** <comma-separated list of workflows for active team>

### Team Awareness Rules

1. **Before complex tasks:** Consider running a virtual standup to assess agent readiness
2. **During multi-step work:** Use the appropriate workflow template instead of ad-hoc delegation
3. **After completing work:** Run a handoff protocol when passing between agents
4. **Periodically:** Check team performance metrics and flag underperforming areas
5. **On conflicts:** Follow the conflict resolution protocol - Chief arbitrates, user decides strategy

### Communication Protocols

**Standup Pattern:**
At the start of a complex task, Chief runs a virtual standup. Poll each relevant agent for:
- Readiness status
- Any blockers or concerns
- Relevant context from recent work

**Handoff Protocol:**
When passing work from one agent to the next:
1. Summarize what was done and key decisions made
2. List all deliverables produced
3. Note any concerns, flags, or technical debt
4. Specify what the receiving agent should focus on
5. Include relevant file paths and references

**Conflict Resolution:**
When agents have competing priorities (e.g., speed vs. thoroughness):
1. Chief evaluates both positions against project goals
2. If purely technical, Chief arbitrates based on best practices
3. If strategic, escalate to user for decision
4. Log the decision and rationale for future reference

**Quality Gates:**
At each workflow checkpoint:
1. Review output against defined criteria
2. Score quality 1-5 (1=unacceptable, 3=adequate, 5=exceptional)
3. If score < threshold (default 3), pause and escalate
4. Gate results are logged in agent-metrics.json
```

### Step 9: Update setup_state.json

Read `~/.openclaw/workspace/setup_state.json` and update the `14-agent-teams` entry:

```json
{
  "status": "installed",
  "version": "1.0.0",
  "installed_at": "<current ISO timestamp>",
  "updated_at": "<current ISO timestamp>",
  "config": {
    "teams_file": "~/.openclaw/workspace/teams.json",
    "metrics_file": "~/.openclaw/workspace/data/agent-metrics.json",
    "workflows_dir": "~/.openclaw/workspace/workflows/",
    "team_manager_skill": "team-manager",
    "dashboard_file": "~/.openclaw/workspace/mission-control/team-dashboard-data.json",
    "default_team": "<selected team from Step 2>",
    "workflows_installed": ["software-development", "research-report", "content-creation", "incident-response", "code-review"]
  },
  "errors": []
}
```

---

## POST-CHECK

Verify all files exist and are valid:

1. Run: `ls ~/.openclaw/workspace/skills/team-manager/SKILL.md` - Must exist
2. Run: `wc -l ~/.openclaw/workspace/skills/team-manager/SKILL.md` - Should be 100+ lines
3. Run: `ls ~/.openclaw/workspace/teams.json` - Must exist
4. Run: `python3 -c "import json; json.load(open('$HOME/.openclaw/workspace/teams.json'))"` - Must parse without error
5. Run: `ls ~/.openclaw/workspace/workflows/` - Should contain workflow JSON files
6. Verify each workflow file parses:
   ```bash
   for f in ~/.openclaw/workspace/workflows/*.json; do
     python3 -c "import json; json.load(open('$f'))" && echo "OK: $f" || echo "FAIL: $f"
   done
   ```
7. Run: `ls ~/.openclaw/workspace/data/agent-metrics.json` - Must exist
8. Run: `python3 -c "import json; json.load(open('$HOME/.openclaw/workspace/data/agent-metrics.json'))"` - Must parse
9. Run: `ls ~/.openclaw/workspace/mission-control/team-dashboard-data.json` - Must exist
10. Run: `grep "Team Organization" ~/.openclaw/workspace/HEARTBEAT.md` - Should find the section
11. Verify setup_state.json was updated:
    ```bash
    python3 -c "import json; d=json.load(open('$HOME/.openclaw/workspace/setup_state.json')); print(d['modules']['14-agent-teams']['status'])"
    ```
    Expected output: `installed`

If any check fails, report the error and ask the user how to proceed.

---

## ROLLBACK

To completely remove Agent Teams:

```bash
# Remove team manager skill
rm -rf ~/.openclaw/workspace/skills/team-manager/

# Remove team configuration
rm -f ~/.openclaw/workspace/teams.json

# Remove workflow templates
rm -rf ~/.openclaw/workspace/workflows/

# Remove metrics data
rm -f ~/.openclaw/workspace/data/agent-metrics.json

# Remove dashboard data
rm -f ~/.openclaw/workspace/mission-control/team-dashboard-data.json

# Clean up empty directories (only if empty)
rmdir ~/.openclaw/workspace/data/ 2>/dev/null || true
```

Remove the "Team Organization" section from `~/.openclaw/workspace/HEARTBEAT.md` (everything from `## Team Organization` to the next `---` or end of file).

Then update `setup_state.json`:

```json
{
  "14-agent-teams": {
    "status": "not_installed",
    "version": null,
    "installed_at": null,
    "updated_at": null,
    "config": {},
    "errors": []
  }
}
```
