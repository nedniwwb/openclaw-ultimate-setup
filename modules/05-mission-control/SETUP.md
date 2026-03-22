# Module 05: Mission Control - Web Dashboard for OpenClaw Management

```
Module:       05-mission-control
Version:      1.0.0
Dependencies: none
Description:  Single-file web dashboard for real-time OpenClaw management.
              View skills, agents, crons, modules, and logs. Dark theme,
              responsive, all data in localStorage with import/export.
```

---

## PRE-CHECK

Before installing, verify:

1. Run: `ls ~/.openclaw/workspace/` - Workspace must exist
2. Run: `ls ~/.openclaw/workspace/setup_state.json` - State file should exist (create from template if not)
3. Check if already installed: `ls ~/.openclaw/workspace/mission-control/index.html 2>/dev/null`
   - If it exists, ask the user: "Mission Control is already installed. Overwrite with fresh version or skip?"

---

## INSTALLATION STEPS

**Practical note for OpenClaw 2026.3.13:** after installing Mission Control, the normal way to open the UI is `openclaw dashboard`. Mention this explicitly to the user so they do not go hunting for an old `control-ui` command name.


### Step 1: Create directory structure

```bash
mkdir -p ~/.openclaw/workspace/mission-control
```

### Step 2: Generate the dashboard

Write the following complete HTML file to `~/.openclaw/workspace/mission-control/index.html`. This is a single-file dashboard with embedded CSS and JS.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mission Control - OpenClaw</title>
<style>
/* ============================================================
   CSS RESET & VARIABLES
   ============================================================ */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --bg-primary: #0d1117;
  --bg-secondary: #161b22;
  --bg-tertiary: #21262d;
  --bg-card: #1c2128;
  --bg-hover: #292e36;
  --border: #30363d;
  --border-light: #484f58;
  --text-primary: #e6edf3;
  --text-secondary: #8b949e;
  --text-muted: #6e7681;
  --accent-blue: #58a6ff;
  --accent-green: #3fb950;
  --accent-orange: #d29922;
  --accent-red: #f85149;
  --accent-purple: #bc8cff;
  --accent-cyan: #39d2c0;
  --shadow: 0 2px 8px rgba(0,0,0,0.3);
  --radius: 8px;
  --radius-lg: 12px;
  --transition: 0.2s ease;
  --font-mono: 'SF Mono', 'Fira Code', 'Cascadia Code', monospace;
  --font-sans: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif;
}

body {
  font-family: var(--font-sans);
  background: var(--bg-primary);
  color: var(--text-primary);
  line-height: 1.6;
  min-height: 100vh;
}

/* ============================================================
   LAYOUT
   ============================================================ */
.app { display: flex; flex-direction: column; min-height: 100vh; }

.header {
  background: var(--bg-secondary);
  border-bottom: 1px solid var(--border);
  padding: 12px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-left { display: flex; align-items: center; gap: 16px; }

.logo {
  font-size: 20px;
  font-weight: 700;
  color: var(--accent-blue);
  letter-spacing: -0.5px;
}

.logo span { color: var(--text-muted); font-weight: 400; }

.header-right { display: flex; align-items: center; gap: 12px; }

.header-status {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  color: var(--text-secondary);
}

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  display: inline-block;
}

.status-dot.online { background: var(--accent-green); box-shadow: 0 0 6px var(--accent-green); }
.status-dot.busy { background: var(--accent-orange); box-shadow: 0 0 6px var(--accent-orange); }
.status-dot.offline { background: var(--accent-red); box-shadow: 0 0 6px var(--accent-red); }

.main-content { display: flex; flex: 1; }

/* ============================================================
   NAVIGATION TABS
   ============================================================ */
.nav-tabs {
  background: var(--bg-secondary);
  border-bottom: 1px solid var(--border);
  display: flex;
  padding: 0 24px;
  gap: 0;
  overflow-x: auto;
}

.nav-tab {
  padding: 12px 20px;
  cursor: pointer;
  color: var(--text-secondary);
  font-size: 14px;
  font-weight: 500;
  border-bottom: 2px solid transparent;
  transition: var(--transition);
  white-space: nowrap;
  user-select: none;
}

.nav-tab:hover { color: var(--text-primary); background: var(--bg-hover); }
.nav-tab.active { color: var(--accent-blue); border-bottom-color: var(--accent-blue); }

.nav-tab .tab-badge {
  background: var(--bg-tertiary);
  color: var(--text-secondary);
  font-size: 11px;
  padding: 2px 6px;
  border-radius: 10px;
  margin-left: 6px;
}

/* ============================================================
   TAB PANELS
   ============================================================ */
.tab-panel { display: none; padding: 24px; flex: 1; overflow-y: auto; }
.tab-panel.active { display: block; }

/* ============================================================
   DASHBOARD TAB - STATS CARDS
   ============================================================ */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 16px;
  margin-bottom: 24px;
}

.stat-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 20px;
  transition: var(--transition);
}

.stat-card:hover { border-color: var(--border-light); }

.stat-card .stat-label {
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--text-muted);
  margin-bottom: 8px;
}

.stat-card .stat-value {
  font-size: 32px;
  font-weight: 700;
  color: var(--text-primary);
}

.stat-card .stat-detail {
  font-size: 12px;
  color: var(--text-secondary);
  margin-top: 4px;
}

.stat-card.accent-blue .stat-value { color: var(--accent-blue); }
.stat-card.accent-green .stat-value { color: var(--accent-green); }
.stat-card.accent-orange .stat-value { color: var(--accent-orange); }
.stat-card.accent-purple .stat-value { color: var(--accent-purple); }
.stat-card.accent-cyan .stat-value { color: var(--accent-cyan); }

/* ============================================================
   SECTION HEADERS
   ============================================================ */
.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
}

.section-title {
  font-size: 16px;
  font-weight: 600;
  color: var(--text-primary);
}

.section-actions { display: flex; gap: 8px; }

/* ============================================================
   BUTTONS
   ============================================================ */
.btn {
  padding: 6px 14px;
  border-radius: 6px;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  border: 1px solid var(--border);
  background: var(--bg-tertiary);
  color: var(--text-primary);
  transition: var(--transition);
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.btn:hover { background: var(--bg-hover); border-color: var(--border-light); }
.btn-primary { background: var(--accent-blue); color: #fff; border-color: var(--accent-blue); }
.btn-primary:hover { opacity: 0.9; }
.btn-success { background: var(--accent-green); color: #fff; border-color: var(--accent-green); }
.btn-danger { background: var(--accent-red); color: #fff; border-color: var(--accent-red); }
.btn-sm { padding: 4px 10px; font-size: 12px; }

/* ============================================================
   CARDS & LISTS
   ============================================================ */
.card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 20px;
  margin-bottom: 16px;
  transition: var(--transition);
}

.card:hover { border-color: var(--border-light); }

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 16px;
}

.list-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 16px;
  border-bottom: 1px solid var(--border);
  transition: var(--transition);
}

.list-item:last-child { border-bottom: none; }
.list-item:hover { background: var(--bg-hover); }

.list-item-left { display: flex; align-items: center; gap: 12px; flex: 1; }

.list-item-name { font-weight: 500; font-size: 14px; }
.list-item-desc { font-size: 12px; color: var(--text-secondary); }

/* ============================================================
   TOGGLE SWITCH
   ============================================================ */
.toggle {
  position: relative;
  width: 40px;
  height: 22px;
  cursor: pointer;
}

.toggle input { opacity: 0; width: 0; height: 0; }

.toggle-slider {
  position: absolute;
  inset: 0;
  background: var(--bg-tertiary);
  border-radius: 11px;
  border: 1px solid var(--border);
  transition: var(--transition);
}

.toggle-slider::before {
  content: '';
  position: absolute;
  height: 16px;
  width: 16px;
  left: 2px;
  bottom: 2px;
  background: var(--text-secondary);
  border-radius: 50%;
  transition: var(--transition);
}

.toggle input:checked + .toggle-slider { background: var(--accent-green); border-color: var(--accent-green); }
.toggle input:checked + .toggle-slider::before { transform: translateX(18px); background: #fff; }

/* ============================================================
   AGENT CARDS
   ============================================================ */
.agent-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 20px;
  cursor: pointer;
  transition: var(--transition);
}

.agent-card:hover { border-color: var(--accent-blue); transform: translateY(-2px); box-shadow: var(--shadow); }

.agent-header { display: flex; align-items: center; gap: 12px; margin-bottom: 12px; }

.agent-avatar {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  font-weight: 700;
  color: #fff;
}

.agent-name { font-weight: 600; font-size: 16px; }
.agent-role { font-size: 12px; color: var(--text-secondary); }

.agent-meta {
  display: flex;
  gap: 16px;
  margin-top: 12px;
  font-size: 12px;
  color: var(--text-muted);
}

.agent-meta-item { display: flex; align-items: center; gap: 4px; }

/* ============================================================
   CRON TABLE
   ============================================================ */
.data-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}

.data-table th {
  text-align: left;
  padding: 10px 16px;
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--text-muted);
  border-bottom: 1px solid var(--border);
  font-weight: 600;
}

.data-table td {
  padding: 12px 16px;
  border-bottom: 1px solid var(--border);
  color: var(--text-primary);
}

.data-table tr:hover td { background: var(--bg-hover); }

.cron-expr {
  font-family: var(--font-mono);
  font-size: 12px;
  background: var(--bg-tertiary);
  padding: 2px 8px;
  border-radius: 4px;
  color: var(--accent-cyan);
}

/* ============================================================
   MODULE STATUS CARDS
   ============================================================ */
.module-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 16px;
  display: flex;
  align-items: center;
  gap: 12px;
  transition: var(--transition);
}

.module-card:hover { border-color: var(--border-light); }

.module-status-icon {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
  flex-shrink: 0;
}

.module-status-icon.installed { background: rgba(63,185,80,0.15); color: var(--accent-green); }
.module-status-icon.not_installed { background: rgba(110,118,129,0.15); color: var(--text-muted); }
.module-status-icon.failed { background: rgba(248,81,73,0.15); color: var(--accent-red); }
.module-status-icon.in_progress { background: rgba(210,153,34,0.15); color: var(--accent-orange); }
.module-status-icon.outdated { background: rgba(188,140,255,0.15); color: var(--accent-purple); }

.module-info { flex: 1; }
.module-name { font-weight: 600; font-size: 14px; }
.module-desc { font-size: 12px; color: var(--text-secondary); margin-top: 2px; }
.module-version { font-size: 11px; color: var(--text-muted); font-family: var(--font-mono); }

/* ============================================================
   LOGS
   ============================================================ */
.log-entry {
  padding: 8px 16px;
  font-size: 13px;
  font-family: var(--font-mono);
  border-bottom: 1px solid var(--border);
  display: flex;
  gap: 12px;
}

.log-entry:hover { background: var(--bg-hover); }

.log-time { color: var(--text-muted); white-space: nowrap; flex-shrink: 0; }
.log-level { font-weight: 600; width: 50px; flex-shrink: 0; }
.log-level.info { color: var(--accent-blue); }
.log-level.warn { color: var(--accent-orange); }
.log-level.error { color: var(--accent-red); }
.log-level.success { color: var(--accent-green); }
.log-msg { color: var(--text-primary); word-break: break-all; }

/* ============================================================
   SLIDE-OUT PANEL
   ============================================================ */
.slide-panel-overlay {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.5);
  z-index: 200;
}

.slide-panel-overlay.open { display: block; }

.slide-panel {
  position: fixed;
  top: 0;
  right: -500px;
  width: 480px;
  max-width: 90vw;
  height: 100vh;
  background: var(--bg-secondary);
  border-left: 1px solid var(--border);
  z-index: 201;
  transition: right 0.3s ease;
  overflow-y: auto;
  padding: 24px;
}

.slide-panel.open { right: 0; }

.slide-panel-close {
  position: absolute;
  top: 16px;
  right: 16px;
  background: none;
  border: none;
  color: var(--text-secondary);
  font-size: 24px;
  cursor: pointer;
}

.slide-panel-close:hover { color: var(--text-primary); }

/* ============================================================
   MODAL
   ============================================================ */
.modal-overlay {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.6);
  z-index: 300;
  align-items: center;
  justify-content: center;
}

.modal-overlay.open { display: flex; }

.modal {
  background: var(--bg-secondary);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 24px;
  width: 500px;
  max-width: 90vw;
  max-height: 80vh;
  overflow-y: auto;
}

.modal h3 { margin-bottom: 16px; }

.modal textarea, .modal input, .modal select {
  width: 100%;
  padding: 10px 12px;
  background: var(--bg-tertiary);
  border: 1px solid var(--border);
  border-radius: 6px;
  color: var(--text-primary);
  font-family: var(--font-sans);
  font-size: 14px;
  margin-bottom: 12px;
  resize: vertical;
}

.modal textarea:focus, .modal input:focus, .modal select:focus {
  outline: none;
  border-color: var(--accent-blue);
}

.modal-actions { display: flex; gap: 8px; justify-content: flex-end; margin-top: 16px; }

/* ============================================================
   QUICK ACTIONS
   ============================================================ */
.quick-actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 24px;
}

.quick-action-btn {
  padding: 10px 18px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  color: var(--text-primary);
  cursor: pointer;
  font-size: 13px;
  font-weight: 500;
  transition: var(--transition);
  display: flex;
  align-items: center;
  gap: 8px;
}

.quick-action-btn:hover { border-color: var(--accent-blue); background: var(--bg-hover); }

/* ============================================================
   HEALTH BAR
   ============================================================ */
.health-bar {
  height: 6px;
  background: var(--bg-tertiary);
  border-radius: 3px;
  overflow: hidden;
  margin-top: 8px;
}

.health-bar-fill {
  height: 100%;
  border-radius: 3px;
  transition: width 0.5s ease;
}

.health-bar-fill.good { background: var(--accent-green); }
.health-bar-fill.warn { background: var(--accent-orange); }
.health-bar-fill.bad { background: var(--accent-red); }

/* ============================================================
   ACTIVITY FEED
   ============================================================ */
.activity-feed { max-height: 400px; overflow-y: auto; }

.activity-item {
  display: flex;
  gap: 12px;
  padding: 10px 0;
  border-bottom: 1px solid var(--border);
  font-size: 13px;
}

.activity-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  margin-top: 6px;
  flex-shrink: 0;
}

.activity-text { color: var(--text-primary); }
.activity-time { color: var(--text-muted); font-size: 11px; margin-top: 2px; }

/* ============================================================
   DECISIONS LIST
   ============================================================ */
.decision-item { padding: 12px 0; border-bottom: 1px solid var(--border); }
.decision-question { font-weight: 500; font-size: 14px; margin-bottom: 4px; }
.decision-summary { font-size: 13px; color: var(--text-secondary); margin-bottom: 4px; }
.decision-meta { font-size: 11px; color: var(--text-muted); display: flex; gap: 16px; }

/* ============================================================
   IMPORT/EXPORT BAR
   ============================================================ */
.data-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: var(--bg-secondary);
  border-top: 1px solid var(--border);
  padding: 10px 24px;
  font-size: 12px;
  color: var(--text-muted);
}

.data-bar-actions { display: flex; gap: 8px; }

/* ============================================================
   RESPONSIVE
   ============================================================ */
@media (max-width: 768px) {
  .stats-grid { grid-template-columns: repeat(2, 1fr); }
  .card-grid { grid-template-columns: 1fr; }
  .header { padding: 12px 16px; }
  .tab-panel { padding: 16px; }
  .nav-tabs { padding: 0 16px; }
}

@media (max-width: 480px) {
  .stats-grid { grid-template-columns: 1fr; }
}

/* Scrollbar styling */
::-webkit-scrollbar { width: 8px; }
::-webkit-scrollbar-track { background: var(--bg-primary); }
::-webkit-scrollbar-thumb { background: var(--border); border-radius: 4px; }
::-webkit-scrollbar-thumb:hover { background: var(--border-light); }
</style>
</head>
<body>

<div class="app">
  <!-- HEADER -->
  <header class="header">
    <div class="header-left">
      <div class="logo">Mission Control <span>/ OpenClaw</span></div>
    </div>
    <div class="header-right">
      <div class="header-status">
        <span class="status-dot online" id="systemStatusDot"></span>
        <span id="systemStatusText">System Online</span>
      </div>
      <span style="color: var(--text-muted); font-size: 12px;" id="headerClock"></span>
    </div>
  </header>

  <!-- NAVIGATION -->
  <nav class="nav-tabs" id="navTabs">
    <div class="nav-tab active" data-tab="dashboard">Dashboard</div>
    <div class="nav-tab" data-tab="skills">Skills <span class="tab-badge" id="skillsCount">0</span></div>
    <div class="nav-tab" data-tab="agents">Agents <span class="tab-badge" id="agentsCount">0</span></div>
    <div class="nav-tab" data-tab="crons">Crons <span class="tab-badge" id="cronsCount">0</span></div>
    <div class="nav-tab" data-tab="modules">Modules <span class="tab-badge" id="modulesCount">0</span></div>
    <div class="nav-tab" data-tab="logs">Logs</div>
  </nav>

  <!-- ============================================================
       DASHBOARD TAB
       ============================================================ -->
  <div class="tab-panel active" id="tab-dashboard">
    <!-- Stats Cards -->
    <div class="stats-grid">
      <div class="stat-card accent-blue">
        <div class="stat-label">Active Skills</div>
        <div class="stat-value" id="dashSkillsActive">0</div>
        <div class="stat-detail" id="dashSkillsDetail">0 total, 0 disabled</div>
      </div>
      <div class="stat-card accent-green">
        <div class="stat-label">Agents Online</div>
        <div class="stat-value" id="dashAgentsOnline">0</div>
        <div class="stat-detail" id="dashAgentsDetail">0 total agents</div>
      </div>
      <div class="stat-card accent-orange">
        <div class="stat-label">Scheduled Crons</div>
        <div class="stat-value" id="dashCronsActive">0</div>
        <div class="stat-detail" id="dashCronsDetail">Next run: --</div>
      </div>
      <div class="stat-card accent-purple">
        <div class="stat-label">Modules Installed</div>
        <div class="stat-value" id="dashModulesInstalled">0</div>
        <div class="stat-detail" id="dashModulesDetail">of 13 total</div>
      </div>
      <div class="stat-card accent-cyan">
        <div class="stat-label">System Health</div>
        <div class="stat-value" id="dashHealthScore">--</div>
        <div class="health-bar"><div class="health-bar-fill good" id="dashHealthBar" style="width: 0%"></div></div>
      </div>
    </div>

    <!-- Quick Actions -->
    <div class="section-header">
      <div class="section-title">Quick Actions</div>
    </div>
    <div class="quick-actions">
      <button class="quick-action-btn" onclick="MC.addLog('info', 'Manual health check triggered')">Run Health Check</button>
      <button class="quick-action-btn" onclick="MC.showTab('skills')">Manage Skills</button>
      <button class="quick-action-btn" onclick="MC.showTab('agents')">View Agents</button>
      <button class="quick-action-btn" onclick="MC.openModal('cron')">Add Cron Job</button>
      <button class="quick-action-btn" onclick="MC.refreshAll()">Refresh Data</button>
    </div>

    <!-- Recent Activity & System Info side by side -->
    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 16px;">
      <div class="card">
        <div class="section-header">
          <div class="section-title">Recent Activity</div>
          <button class="btn btn-sm" onclick="MC.showTab('logs')">View All</button>
        </div>
        <div class="activity-feed" id="dashActivityFeed"></div>
      </div>
      <div class="card">
        <div class="section-header">
          <div class="section-title">Executive Decisions</div>
          <button class="btn btn-sm" onclick="MC.openModal('decision')">Add Decision</button>
        </div>
        <div id="decisionsContainer" style="max-height: 400px; overflow-y: auto;"></div>
      </div>
    </div>
  </div>

  <!-- ============================================================
       SKILLS TAB
       ============================================================ -->
  <div class="tab-panel" id="tab-skills">
    <div class="section-header">
      <div class="section-title">Skills Manager</div>
      <div class="section-actions">
        <button class="btn btn-sm" onclick="MC.openModal('skill')">Add Skill</button>
      </div>
    </div>
    <div class="card" style="padding: 0; overflow: hidden;">
      <div id="skillsList"></div>
    </div>
  </div>

  <!-- ============================================================
       AGENTS TAB
       ============================================================ -->
  <div class="tab-panel" id="tab-agents">
    <div class="section-header">
      <div class="section-title">Command Center - Agent Team</div>
      <div class="section-actions">
        <button class="btn btn-sm btn-primary" onclick="MC.openModal('agent')">Add Agent</button>
      </div>
    </div>
    <div class="card-grid" id="agentsGrid"></div>
  </div>

  <!-- ============================================================
       CRONS TAB
       ============================================================ -->
  <div class="tab-panel" id="tab-crons">
    <div class="section-header">
      <div class="section-title">Scheduled Jobs</div>
      <div class="section-actions">
        <button class="btn btn-sm btn-primary" onclick="MC.openModal('cron')">Add Cron</button>
      </div>
    </div>
    <div class="card" style="padding: 0; overflow: hidden;">
      <table class="data-table" id="cronsTable">
        <thead>
          <tr>
            <th>Name</th>
            <th>Schedule</th>
            <th>Next Run</th>
            <th>Last Run</th>
            <th>Status</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody id="cronsTableBody"></tbody>
      </table>
    </div>
  </div>

  <!-- ============================================================
       MODULES TAB
       ============================================================ -->
  <div class="tab-panel" id="tab-modules">
    <div class="section-header">
      <div class="section-title">Module Installation Status</div>
      <div class="section-actions">
        <button class="btn btn-sm" onclick="MC.openModal('importModules')">Import setup_state.json</button>
      </div>
    </div>
    <div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(380px, 1fr)); gap: 12px;" id="modulesGrid"></div>
  </div>

  <!-- ============================================================
       LOGS TAB
       ============================================================ -->
  <div class="tab-panel" id="tab-logs">
    <div class="section-header">
      <div class="section-title">Activity Log</div>
      <div class="section-actions">
        <button class="btn btn-sm btn-danger" onclick="MC.clearLogs()">Clear Logs</button>
      </div>
    </div>
    <div class="card" style="padding: 0; overflow: hidden;">
      <div id="logsContainer" style="max-height: 70vh; overflow-y: auto;"></div>
    </div>
  </div>

  <!-- FOOTER / DATA BAR -->
  <div class="data-bar">
    <span>Mission Control v1.0.0 | Data stored in localStorage</span>
    <div class="data-bar-actions">
      <button class="btn btn-sm" onclick="MC.exportData()">Export Data</button>
      <button class="btn btn-sm" onclick="document.getElementById('importFileInput').click()">Import Data</button>
      <input type="file" id="importFileInput" accept=".json" style="display:none" onchange="MC.importData(event)">
    </div>
  </div>
</div>

<!-- SLIDE-OUT PANEL (Agent Details) -->
<div class="slide-panel-overlay" id="slidePanelOverlay" onclick="MC.closeSlidePanel()"></div>
<div class="slide-panel" id="slidePanel">
  <button class="slide-panel-close" onclick="MC.closeSlidePanel()">&times;</button>
  <div id="slidePanelContent"></div>
</div>

<!-- MODALS -->
<div class="modal-overlay" id="modalOverlay">
  <div class="modal" id="modalContent"></div>
</div>

<script>
/* ============================================================
   MISSION CONTROL - APPLICATION LOGIC
   ============================================================ */
const MC = {
  // ---- DATA STORE ----
  data: {
    skills: [],
    agents: [],
    crons: [],
    modules: {},
    logs: [],
    decisions: [],
    systemStatus: 'online'
  },

  // ---- MODULE DEFINITIONS ----
  MODULE_DEFS: {
    '01-skills-core':          { name: 'Skills Core',         desc: 'Essential skills for web, PDF, sheets, browser' },
    '02-skill-guard':          { name: 'Skill Guard',         desc: 'Protect against skill conflicts and token bloat' },
    '03-skill-detector':       { name: 'Skill Detector',      desc: 'Auto-detect and create skills from workflows' },
    '04-memory-system':        { name: 'Memory System',       desc: 'Vector DB + smart loading + auto-curation' },
    '05-mission-control':      { name: 'Mission Control',     desc: 'Web dashboard for managing your AI setup' },
    '06-autonomous-agents':    { name: 'Autonomous Agents',   desc: 'Multi-model subagent team' },
    '07-self-improving-skills':{ name: 'Self-Improving',      desc: 'AutoResearch pattern for evolving skills' },
    '08-multi-user':           { name: 'Multi-User',          desc: 'Separate Telegram bots per user' },
    '09-cron-automation':      { name: 'Cron Automation',     desc: 'Scheduled tasks, reports, maintenance' },
    '10-monitoring':           { name: 'Monitoring',          desc: 'Health checks, performance, alerts' },
    '11-security':             { name: 'Security',            desc: 'Access control, rate limits, audit' },
    '12-prompt-templates':     { name: 'Prompt Templates',    desc: 'Reusable prompt library' },
    '13-backup-recovery':      { name: 'Backup & Recovery',   desc: 'Automated backups and DR' }
  },

  // ---- SAMPLE DATA ----
  SAMPLE_AGENTS: [
    {
      id: 'agent-coder',
      name: 'Coder',
      role: 'Senior Engineer',
      model: 'GPT-5.4 / Claude',
      status: 'online',
      color: '#58a6ff',
      avatar: 'C',
      capabilities: ['Code generation', 'Debugging', 'Architecture design', 'Code review', 'Refactoring'],
      description: 'Expert software engineer specializing in full-stack development. Writes clean, tested, production-ready code. Proficient in Python, JavaScript, TypeScript, Go, and system design.',
      activity: [
        { time: new Date(Date.now() - 3600000).toISOString(), text: 'Refactored authentication middleware' },
        { time: new Date(Date.now() - 7200000).toISOString(), text: 'Fixed race condition in job queue' }
      ],
      lastActive: new Date(Date.now() - 3600000).toISOString()
    },
    {
      id: 'agent-chief',
      name: 'Chief',
      role: 'Project Lead',
      model: 'GPT-5.4 / Claude',
      status: 'online',
      color: '#d29922',
      avatar: 'L',
      capabilities: ['Task planning', 'Delegation', 'Quality review', 'Priority management', 'Deadline tracking'],
      description: 'Strategic project lead who breaks complex goals into actionable tasks, delegates to the right agents, and ensures quality standards are met. Keeps the team aligned.',
      activity: [
        { time: new Date(Date.now() - 1800000).toISOString(), text: 'Created sprint plan for dashboard v2' },
        { time: new Date(Date.now() - 5400000).toISOString(), text: 'Reviewed Coder output for API module' }
      ],
      lastActive: new Date(Date.now() - 1800000).toISOString()
    },
    {
      id: 'agent-researcher',
      name: 'Researcher',
      role: 'Intelligence Analyst',
      model: 'Qwen 3.5 / Gemini',
      status: 'busy',
      color: '#bc8cff',
      avatar: 'R',
      capabilities: ['Web research', 'Data gathering', 'Competitive analysis', 'Trend analysis', 'Report generation'],
      description: 'Deep research specialist. Gathers data from multiple sources, cross-references facts, identifies trends, and produces structured analysis reports.',
      activity: [
        { time: new Date(Date.now() - 900000).toISOString(), text: 'Researching competitor pricing strategies' },
        { time: new Date(Date.now() - 4200000).toISOString(), text: 'Compiled market analysis report' }
      ],
      lastActive: new Date(Date.now() - 900000).toISOString()
    },
    {
      id: 'agent-writer',
      name: 'Writer',
      role: 'Content Specialist',
      model: 'Claude',
      status: 'offline',
      color: '#3fb950',
      avatar: 'W',
      capabilities: ['Documentation', 'Blog posts', 'Email drafts', 'Technical writing', 'Copywriting'],
      description: 'Expert content creator handling documentation, blog posts, emails, and all written communications. Adapts tone and style to audience and purpose.',
      activity: [
        { time: new Date(Date.now() - 86400000).toISOString(), text: 'Wrote API documentation for v3 endpoints' },
        { time: new Date(Date.now() - 90000000).toISOString(), text: 'Drafted investor update email' }
      ],
      lastActive: new Date(Date.now() - 86400000).toISOString()
    }
  ],

  SAMPLE_SKILLS: [
    { id: 'skill-1', name: 'web-research', description: 'Search the web, extract content, summarize findings', enabled: true, category: 'core', lastUsed: new Date(Date.now() - 3600000).toISOString() },
    { id: 'skill-2', name: 'code-review', description: 'Analyze code for bugs, style issues, and improvements', enabled: true, category: 'development', lastUsed: new Date(Date.now() - 7200000).toISOString() },
    { id: 'skill-3', name: 'pdf-reader', description: 'Extract and process content from PDF files', enabled: true, category: 'core', lastUsed: new Date(Date.now() - 14400000).toISOString() },
    { id: 'skill-4', name: 'competitor-analysis', description: 'Research and compare competitor offerings', enabled: true, category: 'research', lastUsed: new Date(Date.now() - 86400000).toISOString() },
    { id: 'skill-5', name: 'email-composer', description: 'Draft professional emails with appropriate tone', enabled: false, category: 'communication', lastUsed: null },
    { id: 'skill-6', name: 'daily-briefing', description: 'Generate morning summary of tasks, calendar, news', enabled: true, category: 'productivity', lastUsed: new Date(Date.now() - 43200000).toISOString() },
    { id: 'skill-7', name: 'skill-detector', description: 'Auto-detect workflow patterns and create skills', enabled: true, category: 'meta', lastUsed: new Date(Date.now() - 1800000).toISOString() },
    { id: 'skill-8', name: 'vector-memory', description: 'Semantic search over stored memories and notes', enabled: true, category: 'memory', lastUsed: new Date(Date.now() - 600000).toISOString() }
  ],

  SAMPLE_CRONS: [
    { id: 'cron-1', name: 'Memory Auto-Curation', schedule: '0 5 * * 3,0', nextRun: '', lastRun: new Date(Date.now() - 259200000).toISOString(), status: 'active', description: 'Rewrite MEMORY.md with current info from daily notes' },
    { id: 'cron-2', name: 'Daily Briefing', schedule: '0 8 * * 1-5', nextRun: '', lastRun: new Date(Date.now() - 86400000).toISOString(), status: 'active', description: 'Generate morning summary for Telegram' },
    { id: 'cron-3', name: 'Vector Memory Flush', schedule: '0 */6 * * *', nextRun: '', lastRun: new Date(Date.now() - 21600000).toISOString(), status: 'active', description: 'Flush daily notes into vector database' },
    { id: 'cron-4', name: 'Skill Performance Review', schedule: '0 3 * * 0', nextRun: '', lastRun: new Date(Date.now() - 604800000).toISOString(), status: 'paused', description: 'Weekly analysis of skill usage and performance' }
  ],

  // ---- INITIALIZATION ----
  init() {
    this.loadData();
    this.setupTabs();
    this.startClock();
    this.renderAll();
    this.addLog('info', 'Mission Control loaded successfully');
  },

  loadData() {
    const saved = localStorage.getItem('missionControlData');
    if (saved) {
      try {
        this.data = JSON.parse(saved);
      } catch(e) {
        console.error('Failed to parse saved data, loading defaults');
        this.loadDefaults();
      }
    } else {
      this.loadDefaults();
    }
  },

  loadDefaults() {
    this.data.skills = [...this.SAMPLE_SKILLS];
    this.data.agents = JSON.parse(JSON.stringify(this.SAMPLE_AGENTS));
    this.data.crons = [...this.SAMPLE_CRONS];
    this.data.modules = {};
    Object.keys(this.MODULE_DEFS).forEach(k => {
      this.data.modules[k] = { status: 'not_installed', version: null, installed_at: null };
    });
    // Mark mission-control as installed
    this.data.modules['05-mission-control'] = { status: 'installed', version: '1.0.0', installed_at: new Date().toISOString() };
    this.data.logs = [];
    this.data.decisions = [
      { id: 'd1', date: new Date().toISOString(), question: 'Which embedding model to use for vector memory?', summary: 'Chose Gemini embedding-001 for cost efficiency (free tier) and good quality at 768 dimensions.', agents: ['Researcher', 'Coder'] },
      { id: 'd2', date: new Date(Date.now() - 86400000).toISOString(), question: 'Should skills auto-update or require approval?', summary: 'Require user approval for now. Auto-apply only when confidence > 90% and after A/B testing period.', agents: ['Chief', 'Coder'] }
    ];
    this.saveData();
  },

  saveData() {
    localStorage.setItem('missionControlData', JSON.stringify(this.data));
  },

  // ---- TAB MANAGEMENT ----
  setupTabs() {
    document.querySelectorAll('.nav-tab').forEach(tab => {
      tab.addEventListener('click', () => this.showTab(tab.dataset.tab));
    });
  },

  showTab(tabId) {
    document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
    document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
    document.querySelector(`.nav-tab[data-tab="${tabId}"]`).classList.add('active');
    document.getElementById(`tab-${tabId}`).classList.add('active');
  },

  // ---- CLOCK ----
  startClock() {
    const update = () => {
      const now = new Date();
      document.getElementById('headerClock').textContent = now.toLocaleString();
    };
    update();
    setInterval(update, 1000);
  },

  // ---- RENDER ALL ----
  renderAll() {
    this.renderDashboard();
    this.renderSkills();
    this.renderAgents();
    this.renderCrons();
    this.renderModules();
    this.renderLogs();
    this.updateBadges();
  },

  refreshAll() {
    this.renderAll();
    this.addLog('info', 'All panels refreshed');
  },

  updateBadges() {
    document.getElementById('skillsCount').textContent = this.data.skills.length;
    document.getElementById('agentsCount').textContent = this.data.agents.length;
    document.getElementById('cronsCount').textContent = this.data.crons.length;
    const installedCount = Object.values(this.data.modules).filter(m => m.status === 'installed').length;
    document.getElementById('modulesCount').textContent = `${installedCount}/13`;
  },

  // ---- DASHBOARD ----
  renderDashboard() {
    const skills = this.data.skills;
    const agents = this.data.agents;
    const crons = this.data.crons;
    const modules = this.data.modules;

    const activeSkills = skills.filter(s => s.enabled).length;
    const disabledSkills = skills.length - activeSkills;
    document.getElementById('dashSkillsActive').textContent = activeSkills;
    document.getElementById('dashSkillsDetail').textContent = `${skills.length} total, ${disabledSkills} disabled`;

    const onlineAgents = agents.filter(a => a.status === 'online').length;
    document.getElementById('dashAgentsOnline').textContent = onlineAgents;
    document.getElementById('dashAgentsDetail').textContent = `${agents.length} total agents`;

    const activeCrons = crons.filter(c => c.status === 'active').length;
    document.getElementById('dashCronsActive').textContent = activeCrons;
    document.getElementById('dashCronsDetail').textContent = `${crons.length - activeCrons} paused`;

    const installedMods = Object.values(modules).filter(m => m.status === 'installed').length;
    document.getElementById('dashModulesInstalled').textContent = installedMods;
    document.getElementById('dashModulesDetail').textContent = `of ${Object.keys(modules).length} total`;

    // Health score
    const healthFactors = [
      activeSkills > 0 ? 25 : 0,
      onlineAgents > 0 ? 25 : 0,
      activeCrons > 0 ? 25 : 0,
      installedMods >= 3 ? 25 : (installedMods / 3) * 25
    ];
    const healthScore = Math.round(healthFactors.reduce((a, b) => a + b, 0));
    document.getElementById('dashHealthScore').textContent = healthScore + '%';
    const bar = document.getElementById('dashHealthBar');
    bar.style.width = healthScore + '%';
    bar.className = 'health-bar-fill ' + (healthScore >= 75 ? 'good' : healthScore >= 40 ? 'warn' : 'bad');

    // Activity feed
    const feed = document.getElementById('dashActivityFeed');
    const recentLogs = (this.data.logs || []).slice(-10).reverse();
    if (recentLogs.length === 0) {
      feed.innerHTML = '<div style="padding: 20px; text-align: center; color: var(--text-muted);">No recent activity</div>';
    } else {
      feed.innerHTML = recentLogs.map(log => {
        const colors = { info: 'var(--accent-blue)', warn: 'var(--accent-orange)', error: 'var(--accent-red)', success: 'var(--accent-green)' };
        return `<div class="activity-item">
          <div class="activity-dot" style="background: ${colors[log.level] || colors.info}"></div>
          <div>
            <div class="activity-text">${this.escHtml(log.msg)}</div>
            <div class="activity-time">${this.timeAgo(log.time)}</div>
          </div>
        </div>`;
      }).join('');
    }

    // Decisions
    const decisionsEl = document.getElementById('decisionsContainer');
    if ((this.data.decisions || []).length === 0) {
      decisionsEl.innerHTML = '<div style="padding: 20px; text-align: center; color: var(--text-muted);">No decisions recorded</div>';
    } else {
      decisionsEl.innerHTML = this.data.decisions.slice().reverse().map(d => `
        <div class="decision-item">
          <div class="decision-question">${this.escHtml(d.question)}</div>
          <div class="decision-summary">${this.escHtml(d.summary)}</div>
          <div class="decision-meta">
            <span>${new Date(d.date).toLocaleDateString()}</span>
            <span>Consulted: ${(d.agents || []).join(', ') || 'N/A'}</span>
          </div>
        </div>
      `).join('');
    }
  },

  // ---- SKILLS ----
  renderSkills() {
    const container = document.getElementById('skillsList');
    if (this.data.skills.length === 0) {
      container.innerHTML = '<div style="padding: 40px; text-align: center; color: var(--text-muted);">No skills configured. Add one to get started.</div>';
      return;
    }
    container.innerHTML = this.data.skills.map(skill => `
      <div class="list-item">
        <div class="list-item-left">
          <div>
            <div class="list-item-name">${this.escHtml(skill.name)}</div>
            <div class="list-item-desc">${this.escHtml(skill.description)} | ${skill.category || 'uncategorized'}${skill.lastUsed ? ' | Last used: ' + this.timeAgo(skill.lastUsed) : ''}</div>
          </div>
        </div>
        <div style="display: flex; align-items: center; gap: 12px;">
          <label class="toggle">
            <input type="checkbox" ${skill.enabled ? 'checked' : ''} onchange="MC.toggleSkill('${skill.id}')">
            <span class="toggle-slider"></span>
          </label>
          <button class="btn btn-sm btn-danger" onclick="MC.deleteSkill('${skill.id}')" style="font-size: 11px;">Remove</button>
        </div>
      </div>
    `).join('');
  },

  toggleSkill(id) {
    const skill = this.data.skills.find(s => s.id === id);
    if (skill) {
      skill.enabled = !skill.enabled;
      this.saveData();
      this.addLog(skill.enabled ? 'success' : 'warn', `Skill "${skill.name}" ${skill.enabled ? 'enabled' : 'disabled'}`);
      this.renderAll();
    }
  },

  deleteSkill(id) {
    const skill = this.data.skills.find(s => s.id === id);
    if (skill && confirm(`Remove skill "${skill.name}"?`)) {
      this.data.skills = this.data.skills.filter(s => s.id !== id);
      this.saveData();
      this.addLog('warn', `Skill "${skill.name}" removed`);
      this.renderAll();
    }
  },

  // ---- AGENTS ----
  renderAgents() {
    const grid = document.getElementById('agentsGrid');
    if (this.data.agents.length === 0) {
      grid.innerHTML = '<div style="padding: 40px; text-align: center; color: var(--text-muted); grid-column: 1/-1;">No agents configured.</div>';
      return;
    }
    grid.innerHTML = this.data.agents.map(agent => `
      <div class="agent-card" onclick="MC.openAgentPanel('${agent.id}')">
        <div class="agent-header">
          <div class="agent-avatar" style="background: ${agent.color}">${agent.avatar}</div>
          <div>
            <div class="agent-name">${this.escHtml(agent.name)}</div>
            <div class="agent-role">${this.escHtml(agent.role)}</div>
          </div>
          <div style="margin-left: auto;">
            <span class="status-dot ${agent.status}"></span>
          </div>
        </div>
        <div style="font-size: 12px; color: var(--text-secondary); margin-bottom: 8px;">${this.escHtml(agent.model)}</div>
        <div style="display: flex; flex-wrap: wrap; gap: 4px;">
          ${(agent.capabilities || []).slice(0, 3).map(c => `<span style="font-size: 11px; background: var(--bg-tertiary); padding: 2px 8px; border-radius: 4px; color: var(--text-secondary);">${this.escHtml(c)}</span>`).join('')}
          ${(agent.capabilities || []).length > 3 ? `<span style="font-size: 11px; color: var(--text-muted);">+${agent.capabilities.length - 3} more</span>` : ''}
        </div>
        <div class="agent-meta">
          <div class="agent-meta-item">Last active: ${agent.lastActive ? this.timeAgo(agent.lastActive) : 'Never'}</div>
        </div>
      </div>
    `).join('');
  },

  openAgentPanel(agentId) {
    const agent = this.data.agents.find(a => a.id === agentId);
    if (!agent) return;
    const panel = document.getElementById('slidePanelContent');
    panel.innerHTML = `
      <div style="display: flex; align-items: center; gap: 16px; margin-bottom: 24px; margin-top: 8px;">
        <div class="agent-avatar" style="background: ${agent.color}; width: 56px; height: 56px; font-size: 24px;">${agent.avatar}</div>
        <div>
          <h2 style="margin-bottom: 4px;">${this.escHtml(agent.name)}</h2>
          <div style="color: var(--text-secondary);">${this.escHtml(agent.role)} | <span class="status-dot ${agent.status}" style="display: inline-block; vertical-align: middle;"></span> ${agent.status}</div>
          <div style="color: var(--text-muted); font-size: 12px; margin-top: 2px;">Model: ${this.escHtml(agent.model)}</div>
        </div>
      </div>
      <div style="margin-bottom: 20px;">
        <h4 style="margin-bottom: 8px; color: var(--text-secondary); font-size: 12px; text-transform: uppercase; letter-spacing: 0.5px;">Description</h4>
        <p style="font-size: 14px; color: var(--text-primary); line-height: 1.6;">${this.escHtml(agent.description || 'No description.')}</p>
      </div>
      <div style="margin-bottom: 20px;">
        <h4 style="margin-bottom: 8px; color: var(--text-secondary); font-size: 12px; text-transform: uppercase; letter-spacing: 0.5px;">Capabilities</h4>
        <div style="display: flex; flex-wrap: wrap; gap: 6px;">
          ${(agent.capabilities || []).map(c => `<span style="font-size: 12px; background: var(--bg-tertiary); padding: 4px 10px; border-radius: 6px; border: 1px solid var(--border); color: var(--text-primary);">${this.escHtml(c)}</span>`).join('')}
        </div>
      </div>
      <div style="margin-bottom: 20px;">
        <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 8px;">
          <h4 style="color: var(--text-secondary); font-size: 12px; text-transform: uppercase; letter-spacing: 0.5px;">Recent Activity</h4>
          <button class="btn btn-sm btn-primary" onclick="MC.openSendTaskModal('${agent.id}')">Send Task</button>
        </div>
        <div style="border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden;">
          ${(agent.activity || []).length === 0
            ? '<div style="padding: 16px; text-align: center; color: var(--text-muted);">No recent activity</div>'
            : agent.activity.slice(0, 10).map(a => `
              <div style="padding: 10px 14px; border-bottom: 1px solid var(--border); font-size: 13px;">
                <div>${this.escHtml(a.text)}</div>
                <div style="color: var(--text-muted); font-size: 11px; margin-top: 2px;">${this.timeAgo(a.time)}</div>
              </div>`).join('')
          }
        </div>
      </div>
      <div style="display: flex; gap: 8px;">
        <select id="agentStatusSelect" style="padding: 6px 10px; background: var(--bg-tertiary); border: 1px solid var(--border); border-radius: 6px; color: var(--text-primary); font-size: 13px;">
          <option value="online" ${agent.status === 'online' ? 'selected' : ''}>Online</option>
          <option value="busy" ${agent.status === 'busy' ? 'selected' : ''}>Busy</option>
          <option value="offline" ${agent.status === 'offline' ? 'selected' : ''}>Offline</option>
        </select>
        <button class="btn btn-sm" onclick="MC.updateAgentStatus('${agent.id}', document.getElementById('agentStatusSelect').value)">Update Status</button>
        <button class="btn btn-sm btn-danger" onclick="MC.deleteAgent('${agent.id}')">Remove Agent</button>
      </div>
    `;
    document.getElementById('slidePanelOverlay').classList.add('open');
    document.getElementById('slidePanel').classList.add('open');
  },

  closeSlidePanel() {
    document.getElementById('slidePanelOverlay').classList.remove('open');
    document.getElementById('slidePanel').classList.remove('open');
  },

  updateAgentStatus(agentId, status) {
    const agent = this.data.agents.find(a => a.id === agentId);
    if (agent) {
      agent.status = status;
      this.saveData();
      this.addLog('info', `Agent "${agent.name}" status changed to ${status}`);
      this.renderAll();
      this.openAgentPanel(agentId);
    }
  },

  deleteAgent(agentId) {
    const agent = this.data.agents.find(a => a.id === agentId);
    if (agent && confirm(`Remove agent "${agent.name}"?`)) {
      this.data.agents = this.data.agents.filter(a => a.id !== agentId);
      this.saveData();
      this.addLog('warn', `Agent "${agent.name}" removed`);
      this.closeSlidePanel();
      this.renderAll();
    }
  },

  openSendTaskModal(agentId) {
    const agent = this.data.agents.find(a => a.id === agentId);
    if (!agent) return;
    this.closeSlidePanel();
    const modal = document.getElementById('modalContent');
    modal.innerHTML = `
      <h3>Send Task to ${this.escHtml(agent.name)}</h3>
      <textarea id="taskText" rows="6" placeholder="Describe the task..."></textarea>
      <div class="modal-actions">
        <button class="btn" onclick="MC.closeModal()">Cancel</button>
        <button class="btn btn-primary" onclick="MC.sendTask('${agent.id}')">Send Task</button>
      </div>
    `;
    document.getElementById('modalOverlay').classList.add('open');
  },

  sendTask(agentId) {
    const agent = this.data.agents.find(a => a.id === agentId);
    const text = document.getElementById('taskText').value.trim();
    if (!agent || !text) return;
    if (!agent.activity) agent.activity = [];
    agent.activity.unshift({ time: new Date().toISOString(), text: `[TASK] ${text}` });
    agent.lastActive = new Date().toISOString();
    if (agent.status === 'offline') agent.status = 'busy';
    this.saveData();
    this.addLog('info', `Task sent to ${agent.name}: "${text.substring(0, 60)}${text.length > 60 ? '...' : ''}"`);
    this.closeModal();
    this.renderAll();
  },

  // ---- CRONS ----
  renderCrons() {
    const tbody = document.getElementById('cronsTableBody');
    if (this.data.crons.length === 0) {
      tbody.innerHTML = '<tr><td colspan="6" style="text-align: center; padding: 40px; color: var(--text-muted);">No cron jobs configured.</td></tr>';
      return;
    }
    tbody.innerHTML = this.data.crons.map(cron => {
      const statusColor = cron.status === 'active' ? 'var(--accent-green)' : 'var(--text-muted)';
      return `<tr>
        <td>
          <div style="font-weight: 500;">${this.escHtml(cron.name)}</div>
          <div style="font-size: 11px; color: var(--text-secondary);">${this.escHtml(cron.description || '')}</div>
        </td>
        <td><span class="cron-expr">${this.escHtml(cron.schedule)}</span></td>
        <td style="font-size: 13px; color: var(--text-secondary);">${this.describeCron(cron.schedule)}</td>
        <td style="font-size: 13px; color: var(--text-muted);">${cron.lastRun ? this.timeAgo(cron.lastRun) : 'Never'}</td>
        <td><span style="color: ${statusColor}; font-weight: 500; font-size: 13px;">${cron.status}</span></td>
        <td>
          <div style="display: flex; gap: 4px;">
            <button class="btn btn-sm" onclick="MC.toggleCron('${cron.id}')">${cron.status === 'active' ? 'Pause' : 'Resume'}</button>
            <button class="btn btn-sm" onclick="MC.triggerCron('${cron.id}')">Run Now</button>
            <button class="btn btn-sm btn-danger" onclick="MC.deleteCron('${cron.id}')">Del</button>
          </div>
        </td>
      </tr>`;
    }).join('');
  },

  toggleCron(id) {
    const cron = this.data.crons.find(c => c.id === id);
    if (cron) {
      cron.status = cron.status === 'active' ? 'paused' : 'active';
      this.saveData();
      this.addLog('info', `Cron "${cron.name}" ${cron.status}`);
      this.renderAll();
    }
  },

  triggerCron(id) {
    const cron = this.data.crons.find(c => c.id === id);
    if (cron) {
      cron.lastRun = new Date().toISOString();
      this.saveData();
      this.addLog('success', `Cron "${cron.name}" triggered manually`);
      this.renderAll();
    }
  },

  deleteCron(id) {
    const cron = this.data.crons.find(c => c.id === id);
    if (cron && confirm(`Delete cron "${cron.name}"?`)) {
      this.data.crons = this.data.crons.filter(c => c.id !== id);
      this.saveData();
      this.addLog('warn', `Cron "${cron.name}" deleted`);
      this.renderAll();
    }
  },

  describeCron(expr) {
    // Simple human-readable cron descriptions
    const parts = expr.split(' ');
    if (parts.length !== 5) return 'Custom';
    const [min, hour, dom, mon, dow] = parts;
    if (dow === '1-5' && dom === '*' && mon === '*') return `Weekdays at ${hour}:${min.padStart(2,'0')}`;
    if (dow === '*' && dom === '*' && mon === '*') {
      if (hour.includes('/')) return `Every ${hour.split('/')[1]}h`;
      return `Daily at ${hour}:${min.padStart(2,'0')}`;
    }
    if (dow === '0') return `Sundays at ${hour}:${min.padStart(2,'0')}`;
    if (dow === '3,0') return `Wed & Sun at ${hour}:${min.padStart(2,'0')}`;
    return expr;
  },

  // ---- MODULES ----
  renderModules() {
    const grid = document.getElementById('modulesGrid');
    const statusIcons = {
      installed: { icon: '\u2713', class: 'installed' },
      not_installed: { icon: '\u2014', class: 'not_installed' },
      failed: { icon: '\u2717', class: 'failed' },
      in_progress: { icon: '\u25B6', class: 'in_progress' },
      outdated: { icon: '\u21BB', class: 'outdated' }
    };
    grid.innerHTML = Object.entries(this.MODULE_DEFS).map(([key, def]) => {
      const mod = this.data.modules[key] || { status: 'not_installed' };
      const si = statusIcons[mod.status] || statusIcons.not_installed;
      return `<div class="module-card">
        <div class="module-status-icon ${si.class}">${si.icon}</div>
        <div class="module-info">
          <div class="module-name">${this.escHtml(def.name)}</div>
          <div class="module-desc">${this.escHtml(def.desc)}</div>
          ${mod.version ? `<div class="module-version">v${mod.version}${mod.installed_at ? ' | Installed: ' + new Date(mod.installed_at).toLocaleDateString() : ''}</div>` : ''}
        </div>
        <span style="font-size: 12px; color: ${si.class === 'installed' ? 'var(--accent-green)' : si.class === 'failed' ? 'var(--accent-red)' : 'var(--text-muted)'}; font-weight: 500; white-space: nowrap;">${mod.status.replace('_', ' ')}</span>
      </div>`;
    }).join('');
  },

  // ---- LOGS ----
  addLog(level, msg) {
    if (!this.data.logs) this.data.logs = [];
    this.data.logs.push({ time: new Date().toISOString(), level, msg });
    // Keep last 500 logs
    if (this.data.logs.length > 500) this.data.logs = this.data.logs.slice(-500);
    this.saveData();
    this.renderLogs();
    this.renderDashboard();
  },

  renderLogs() {
    const container = document.getElementById('logsContainer');
    const logs = (this.data.logs || []).slice().reverse();
    if (logs.length === 0) {
      container.innerHTML = '<div style="padding: 40px; text-align: center; color: var(--text-muted);">No log entries yet.</div>';
      return;
    }
    container.innerHTML = logs.map(log => `
      <div class="log-entry">
        <span class="log-time">${new Date(log.time).toLocaleTimeString()}</span>
        <span class="log-level ${log.level}">${log.level.toUpperCase()}</span>
        <span class="log-msg">${this.escHtml(log.msg)}</span>
      </div>
    `).join('');
  },

  clearLogs() {
    if (confirm('Clear all logs?')) {
      this.data.logs = [];
      this.saveData();
      this.renderLogs();
      this.renderDashboard();
    }
  },

  // ---- MODALS ----
  openModal(type) {
    const modal = document.getElementById('modalContent');
    let html = '';

    if (type === 'skill') {
      html = `
        <h3>Add New Skill</h3>
        <input id="newSkillName" placeholder="Skill name (e.g., web-research)">
        <input id="newSkillDesc" placeholder="Description">
        <input id="newSkillCategory" placeholder="Category (e.g., core, research, dev)">
        <div class="modal-actions">
          <button class="btn" onclick="MC.closeModal()">Cancel</button>
          <button class="btn btn-primary" onclick="MC.addSkill()">Add Skill</button>
        </div>`;
    } else if (type === 'agent') {
      html = `
        <h3>Add New Agent</h3>
        <input id="newAgentName" placeholder="Agent name">
        <input id="newAgentRole" placeholder="Role / title">
        <input id="newAgentModel" placeholder="Model (e.g., GPT-5.4, Claude, Qwen 3.5)">
        <textarea id="newAgentDesc" rows="3" placeholder="Description and persona"></textarea>
        <input id="newAgentCaps" placeholder="Capabilities (comma-separated)">
        <div class="modal-actions">
          <button class="btn" onclick="MC.closeModal()">Cancel</button>
          <button class="btn btn-primary" onclick="MC.addAgent()">Add Agent</button>
        </div>`;
    } else if (type === 'cron') {
      html = `
        <h3>Add Cron Job</h3>
        <input id="newCronName" placeholder="Job name">
        <input id="newCronSchedule" placeholder="Cron expression (e.g., 0 8 * * 1-5)">
        <textarea id="newCronDesc" rows="3" placeholder="Description / instructions"></textarea>
        <div class="modal-actions">
          <button class="btn" onclick="MC.closeModal()">Cancel</button>
          <button class="btn btn-primary" onclick="MC.addCron()">Add Cron</button>
        </div>`;
    } else if (type === 'decision') {
      html = `
        <h3>Record Executive Decision</h3>
        <input id="newDecisionQ" placeholder="Question / decision needed">
        <textarea id="newDecisionSummary" rows="3" placeholder="Decision summary"></textarea>
        <input id="newDecisionAgents" placeholder="Agents consulted (comma-separated)">
        <div class="modal-actions">
          <button class="btn" onclick="MC.closeModal()">Cancel</button>
          <button class="btn btn-primary" onclick="MC.addDecision()">Record</button>
        </div>`;
    } else if (type === 'importModules') {
      html = `
        <h3>Import setup_state.json</h3>
        <p style="font-size: 13px; color: var(--text-secondary); margin-bottom: 12px;">Paste the contents of your setup_state.json to update module statuses.</p>
        <textarea id="importModulesJson" rows="10" placeholder='{"modules": {"01-skills-core": {"status": "installed", ...}, ...}}'></textarea>
        <div class="modal-actions">
          <button class="btn" onclick="MC.closeModal()">Cancel</button>
          <button class="btn btn-primary" onclick="MC.importModules()">Import</button>
        </div>`;
    }

    modal.innerHTML = html;
    document.getElementById('modalOverlay').classList.add('open');
  },

  closeModal() {
    document.getElementById('modalOverlay').classList.remove('open');
  },

  addSkill() {
    const name = document.getElementById('newSkillName').value.trim();
    const desc = document.getElementById('newSkillDesc').value.trim();
    const cat = document.getElementById('newSkillCategory').value.trim();
    if (!name) return alert('Name is required');
    this.data.skills.push({
      id: 'skill-' + Date.now(),
      name,
      description: desc || 'No description',
      enabled: true,
      category: cat || 'custom',
      lastUsed: null
    });
    this.saveData();
    this.addLog('success', `Skill "${name}" added`);
    this.closeModal();
    this.renderAll();
  },

  addAgent() {
    const name = document.getElementById('newAgentName').value.trim();
    const role = document.getElementById('newAgentRole').value.trim();
    const model = document.getElementById('newAgentModel').value.trim();
    const desc = document.getElementById('newAgentDesc').value.trim();
    const caps = document.getElementById('newAgentCaps').value.split(',').map(s => s.trim()).filter(Boolean);
    if (!name) return alert('Name is required');
    const colors = ['#58a6ff', '#3fb950', '#d29922', '#f85149', '#bc8cff', '#39d2c0'];
    this.data.agents.push({
      id: 'agent-' + Date.now(),
      name,
      role: role || 'Agent',
      model: model || 'Default',
      status: 'online',
      color: colors[this.data.agents.length % colors.length],
      avatar: name.charAt(0).toUpperCase(),
      capabilities: caps.length ? caps : ['General'],
      description: desc || '',
      activity: [],
      lastActive: new Date().toISOString()
    });
    this.saveData();
    this.addLog('success', `Agent "${name}" added`);
    this.closeModal();
    this.renderAll();
  },

  addCron() {
    const name = document.getElementById('newCronName').value.trim();
    const schedule = document.getElementById('newCronSchedule').value.trim();
    const desc = document.getElementById('newCronDesc').value.trim();
    if (!name || !schedule) return alert('Name and schedule are required');
    this.data.crons.push({
      id: 'cron-' + Date.now(),
      name,
      schedule,
      nextRun: '',
      lastRun: null,
      status: 'active',
      description: desc || ''
    });
    this.saveData();
    this.addLog('success', `Cron "${name}" added`);
    this.closeModal();
    this.renderAll();
  },

  addDecision() {
    const q = document.getElementById('newDecisionQ').value.trim();
    const summary = document.getElementById('newDecisionSummary').value.trim();
    const agents = document.getElementById('newDecisionAgents').value.split(',').map(s => s.trim()).filter(Boolean);
    if (!q || !summary) return alert('Question and summary are required');
    if (!this.data.decisions) this.data.decisions = [];
    this.data.decisions.push({
      id: 'd-' + Date.now(),
      date: new Date().toISOString(),
      question: q,
      summary,
      agents
    });
    this.saveData();
    this.addLog('info', `Decision recorded: "${q.substring(0, 50)}..."`);
    this.closeModal();
    this.renderAll();
  },

  importModules() {
    const raw = document.getElementById('importModulesJson').value.trim();
    try {
      const parsed = JSON.parse(raw);
      const mods = parsed.modules || parsed;
      Object.keys(mods).forEach(key => {
        if (this.data.modules[key] !== undefined || this.MODULE_DEFS[key]) {
          this.data.modules[key] = {
            status: mods[key].status || 'not_installed',
            version: mods[key].version || null,
            installed_at: mods[key].installed_at || null
          };
        }
      });
      this.saveData();
      this.addLog('success', 'Module statuses imported from setup_state.json');
      this.closeModal();
      this.renderAll();
    } catch(e) {
      alert('Invalid JSON: ' + e.message);
    }
  },

  // ---- EXPORT / IMPORT ----
  exportData() {
    const blob = new Blob([JSON.stringify(this.data, null, 2)], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `mission-control-backup-${new Date().toISOString().split('T')[0]}.json`;
    a.click();
    URL.revokeObjectURL(url);
    this.addLog('info', 'Data exported');
  },

  importData(event) {
    const file = event.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = (e) => {
      try {
        const imported = JSON.parse(e.target.result);
        this.data = imported;
        this.saveData();
        this.addLog('success', 'Data imported from file');
        this.renderAll();
      } catch(err) {
        alert('Invalid file: ' + err.message);
      }
    };
    reader.readAsText(file);
    event.target.value = '';
  },

  // ---- UTILITIES ----
  escHtml(str) {
    const div = document.createElement('div');
    div.textContent = str || '';
    return div.innerHTML;
  },

  timeAgo(dateStr) {
    if (!dateStr) return 'Never';
    const seconds = Math.floor((Date.now() - new Date(dateStr).getTime()) / 1000);
    if (seconds < 60) return 'Just now';
    if (seconds < 3600) return Math.floor(seconds / 60) + 'm ago';
    if (seconds < 86400) return Math.floor(seconds / 3600) + 'h ago';
    if (seconds < 604800) return Math.floor(seconds / 86400) + 'd ago';
    return new Date(dateStr).toLocaleDateString();
  }
};

// ---- BOOT ----
document.addEventListener('DOMContentLoaded', () => MC.init());
// Close modal on overlay click
document.getElementById('modalOverlay').addEventListener('click', (e) => {
  if (e.target === e.currentTarget) MC.closeModal();
});
</script>

</body>
</html>
```

### Step 3: Create the Mission Control update skill

Write the following file to `~/.openclaw/workspace/skills/mission-control-sync/SKILL.md`:

```markdown
---
name: mission-control-sync
description: >
  Syncs OpenClaw runtime data to the Mission Control dashboard.
  Use when updating dashboard data, checking agent statuses, or
  refreshing the mission control view. Triggered by "update mission control",
  "sync dashboard", or "refresh mission control".
---

# Mission Control Sync Skill

You manage the data bridge between OpenClaw's runtime state and the Mission Control web dashboard.

## What is Mission Control?

A single-file HTML dashboard at `~/.openclaw/workspace/mission-control/index.html` that provides a visual management interface for OpenClaw. It stores all data in the browser's localStorage.

## How to Update Dashboard Data

Since Mission Control runs in the browser with localStorage, the sync approach works as follows:

### Option A: Generate a data import file

When the user asks to sync or update Mission Control:

1. Gather current state:
   - List all skills: `ls ~/.openclaw/workspace/skills/`
   - Read setup_state.json: `cat ~/.openclaw/workspace/setup_state.json`
   - List cron jobs using OpenClaw's cron list command
   - Check AGENTS.md if it exists: `cat ~/.openclaw/workspace/AGENTS.md`

2. Generate a JSON snapshot file at `~/.openclaw/workspace/mission-control/sync-data.json`:

```json
{
  "generated_at": "<timestamp>",
  "skills": [
    { "id": "skill-<hash>", "name": "<name>", "description": "<desc>", "enabled": true, "category": "<cat>" }
  ],
  "modules": {
    "<module-id>": { "status": "<status>", "version": "<ver>", "installed_at": "<date>" }
  },
  "crons": [
    { "id": "cron-<hash>", "name": "<name>", "schedule": "<expr>", "status": "active", "description": "<desc>" }
  ],
  "agents": [
    { "id": "agent-<hash>", "name": "<name>", "role": "<role>", "model": "<model>", "status": "online", "capabilities": [] }
  ]
}
```

3. Tell the user: "Sync data generated. Open Mission Control in your browser and use the Import Data button (bottom right) to load `sync-data.json`."

### Option B: Read-only status report

If the user just wants a quick status, read the current state and present it as a formatted summary without generating files.

## When to Run

- After installing new modules
- After creating or modifying skills
- After changing cron jobs
- After agent configuration changes
- When the user says "update dashboard" or "sync mission control"

## Rules

- Never modify index.html directly - it is a static dashboard
- Always generate sync-data.json as the data exchange format
- Include timestamps so the user knows when data was last synced
- Keep the JSON clean and valid
```

### Step 4: Access instructions

Tell the user:

**To open Mission Control:**

1. **Local file** (simplest): Open the file directly in your browser:
   ```
   open ~/.openclaw/workspace/mission-control/index.html
   ```

2. **HTTP server** (if accessing remotely): Start a simple server:
   ```
   cd ~/.openclaw/workspace/mission-control && python3 -m http.server 8080
   ```
   Then visit `http://localhost:8080` or `http://<your-server-ip>:8080`

3. **From Telegram**: Ask OpenClaw to generate a sync-data.json, then import it into the dashboard.

### Step 5: Update setup_state.json

Read `~/.openclaw/workspace/setup_state.json` and update the `05-mission-control` entry:

```json
{
  "status": "installed",
  "version": "1.0.0",
  "installed_at": "<current ISO timestamp>",
  "updated_at": "<current ISO timestamp>",
  "config": {
    "dashboard_path": "~/.openclaw/workspace/mission-control/index.html",
    "sync_skill": "mission-control-sync"
  },
  "errors": []
}
```

---

## POST-CHECK

Verify all files exist:

1. Run: `ls ~/.openclaw/workspace/mission-control/index.html` - Must exist
2. Run: `ls ~/.openclaw/workspace/skills/mission-control-sync/SKILL.md` - Must exist
3. Run: `wc -l ~/.openclaw/workspace/mission-control/index.html` - Should be 700+ lines
4. Open the dashboard and verify it loads (if browser is available):
   ```
   open ~/.openclaw/workspace/mission-control/index.html
   ```
5. Verify setup_state.json was updated:
   ```
   python3 -c "import json; d=json.load(open('$HOME/.openclaw/workspace/setup_state.json')); print(d['modules']['05-mission-control']['status'])"
   ```
   Expected output: `installed`

If any check fails, report the error and ask the user how to proceed.

---

## ROLLBACK

To completely remove Mission Control:

```bash
rm -rf ~/.openclaw/workspace/mission-control/
rm -rf ~/.openclaw/workspace/skills/mission-control-sync/
```

Then update `setup_state.json`:
```json
{
  "05-mission-control": {
    "status": "not_installed",
    "version": null,
    "installed_at": null,
    "updated_at": null,
    "config": {},
    "errors": []
  }
}
```
