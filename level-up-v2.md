---
description: Multi-dimensional Claude Code mastery assessment -- measures what matters in real life, not linear tool collection
---

# Level Up v2 -- Multi-Dimensional Assessment

Measures Claude Code mastery across 8 dimensions that matter in production. Not "how many tools did you install" but "how effectively do you use AI to ship real work."

**Usage:**
- `/level-up-v2` - Full assessment with radar chart dashboard
- `/level-up-v2 --assess` - Assessment only, no roadmap
- `/level-up-v2 --compare` - Compare against archetypes (Solo Dev, Tech Lead, etc.)

---

## Philosophy

The original level-up measures one axis: automation depth. Real mastery is multi-dimensional.

Someone running `claude -p` via cron with zero safety gates scores Level 9 on the linear scale but is one bad night away from disaster. Someone with a 400-line CLAUDE.md, approval gates, and risk-calibrated trust levels might score Level 5 -- while running circles around the cron cowboy in production reliability.

This assessment measures **what actually correlates with sustained, production-quality AI-assisted work.**

The dimensions are not a checklist. They interact. Strong governance without feedback loops creates blind compliance. Strong autonomy without safety creates fast disasters. The radar chart shows your shape -- and every shape tells a story about how you work.

---

## The 8 Dimensions

Each dimension is scored 0-5:

| Score | Meaning |
|-------|---------|
| 0 | Not present |
| 1 | Awareness -- you know this exists, maybe tried it |
| 2 | Functional -- basic capability in place |
| 3 | Solid -- works reliably, handles common cases |
| 4 | Advanced -- handles edge cases, integrated with other dimensions |
| 5 | Elite -- production-hardened, born from real failures, actively maintained |

### Dimension Definitions

**1. GOVERNANCE** -- How well does Claude know the rules?

Not just "does CLAUDE.md exist" but how deep does it go? Does it encode what's forbidden, not just what's desired? Does it reference why rules exist? Has it been refined through real failures?

| Score | Signal |
|-------|--------|
| 0 | No CLAUDE.md |
| 1 | CLAUDE.md exists, < 30 lines, generic instructions |
| 2 | 30-100 lines, project-specific rules, communication preferences |
| 3 | 100-200 lines, workflow instructions, do/don't lists, references to other docs |
| 4 | 200-400 lines, forbidden patterns, mandatory workflows, cross-references to architecture/domain docs, rules with rationale |
| 5 | 400+ lines, governance-grade. Rules born from documented failures. Lessons learned feed back into rules. Violations have consequences (PR rejection). Living document that evolves. |

**2. SAFETY** -- What prevents disasters?

Defense in depth. Not just "can it go wrong" but "how many layers would have to fail before it goes wrong?" Includes both technical guardrails and process guardrails.

| Score | Signal |
|-------|--------|
| 0 | No guardrails. Claude can do anything. |
| 1 | Basic .gitignore, maybe some file restrictions |
| 2 | Permission settings configured. Some tools restricted. |
| 3 | Hooks for pre/post tool use. Branch protection. Sensitive file guards. |
| 4 | Multi-layer: hooks + read-only agents + branch protection + rate limiting. Risk-calibrated (different rules for different risk levels). |
| 5 | Defense in depth with documented rationale. Preventive (hooks), structural (worktrees/isolation), procedural (TDD ordering, approval gates), enforcement (rate limiting). Every layer exists because something went wrong without it. |

**3. ORCHESTRATION** -- How sophisticated is the work Claude can do?

Not just "do skills exist" but how do they compose? Can Claude handle multi-step workflows end-to-end? Do skills feed into each other?

| Score | Signal |
|-------|--------|
| 0 | Interactive prompts only |
| 1 | A few simple skills (< 20 lines each) |
| 2 | 3-5 skills covering common tasks, some with multiple steps |
| 3 | Skills with phases and approval gates. Some agent definitions. Output of one skill informs the next. |
| 4 | Full pipeline: skills chain automatically. Specialized agents for different roles. Sub-agent orchestration within skills. 50+ lines per skill average. |
| 5 | Multi-stage pipeline with branching logic. Epic-level orchestration (decompose -> plan -> implement -> review -> merge, repeated). Agent teams. Failure recovery patterns. 100+ lines per complex skill. |

**4. CONTEXT** -- How much does Claude know about your world?

Memory, domain knowledge, lessons learned. Not just "files exist" but do they contain hard-won insights that change behavior? Does context accumulate over time?

| Score | Signal |
|-------|--------|
| 0 | No persistent context beyond CLAUDE.md |
| 1 | A few notes or reference files |
| 2 | Structured memory directory. User preferences documented. |
| 3 | Domain docs, architecture docs, environment docs referenced from CLAUDE.md. Memory files cover user, project, and feedback. |
| 4 | Lessons learned from real failures. Decision records (why X was chosen over Y). Memory indexed and categorized. 100+ sessions of accumulated context. |
| 5 | Institutional knowledge system. Lessons feed back into governance rules. Decisions documented with rationale. Context survives team member changes. Memory actively maintained (stale entries removed, entries updated). 500+ sessions. |

**5. AUTONOMY** -- How much can run without you?

The spectrum from "I type every prompt" to "it works while I sleep." Critically: this dimension measures DELIBERATE autonomy, not reckless automation. Throttled autonomy scores HIGHER than unguarded autonomy.

| Score | Signal |
|-------|--------|
| 0 | Every action requires interactive input |
| 1 | Skills reduce typing but you watch every step |
| 2 | Approval gates let you step away between phases. Claude works for 10-30 minutes unsupervised within a phase. |
| 3 | Headless mode tested. Could run unattended but choose not to (or only for specific tasks). |
| 4 | Unattended execution for defined scope (e.g., implementation phase of approved plans). Trust-gated: different autonomy levels for different risk profiles. Night shifts. |
| 5 | Scheduled or event-triggered execution. Self-managing agent loops. BUT with deliberate trust boundaries, kill switches, and observability. Full autonomy where earned, manual gates where not. The key word is "deliberate." |

**6. FEEDBACK** -- Can Claude verify its own work?

Testing, CI, browser verification, build checks. The tighter the feedback loop, the higher the quality. This is the dimension most people underinvest in.

| Score | Signal |
|-------|--------|
| 0 | No automated verification. You read the output and decide. |
| 1 | Manual build checks (`dotnet build`, `npm run build`) |
| 2 | Test runner integrated. Tests run after changes. Build agent defined. |
| 3 | TDD workflow enforced. Tests before implementation. CI pipeline validates on push. Multiple test types (unit, integration). |
| 4 | Browser/UI verification. Screenshot comparison. E2E tests. Claude can see what it built, not just whether the code compiles. |
| 5 | Full feedback loop: code -> build -> test -> visual verify -> review -> deploy. Each stage gates the next. Claude catches its own mistakes before you see them. |

**7. TEAM** -- Does this scale beyond you?

Is the setup personal productivity or team infrastructure? Can someone else use it? Does the tooling encode process that prevents mistakes regardless of who's driving?

| Score | Signal |
|-------|--------|
| 0 | Personal setup, no process encoding |
| 1 | CLAUDE.md documents preferences that another person could read |
| 2 | Shared project-level CLAUDE.md. Team conventions documented. |
| 3 | Custom CLI tooling that enforces workflow. Process encoded in tools, not just docs. Team members can't accidentally skip steps. |
| 4 | Workflow tooling handles assignments, labels, status transitions. GitHub Project integration. Visibility for stakeholders (non-technical people can see progress). |
| 5 | Full team operating system. Issue lifecycle managed end-to-end. Business analysis -> technical planning -> implementation -> review -> deployment, all tracked. Process works whether you're in the chair or not. Stakeholders have real-time visibility. |

**8. RESILIENCE** -- What happens when things go wrong?

Not "does it work" but "what happens when it doesn't work?" Error recovery, failure documentation, rollback capability. The dimension that separates "works in demos" from "works in production."

| Score | Signal |
|-------|--------|
| 0 | When it breaks, you start over |
| 1 | Git history provides basic rollback |
| 2 | Worktree isolation means failures don't contaminate main branch |
| 3 | Documented failure modes. Known edge cases handled. Recovery procedures exist. |
| 4 | Lessons learned system that feeds back into governance. Failure patterns documented with prevention rules. Agents designed to fail safely (read-only, scoped permissions). |
| 5 | Anti-fragile: every failure makes the system stronger. Lessons -> rules -> hooks -> prevention. Recovery is automatic where possible, documented where not. System has survived real production incidents and emerged better. 10+ documented failure modes with prevention rules. |

---

## Phase 1: Assess

### Step 1.1: Environment Scan

Silently scan the environment. Do NOT ask permission for each check. Read everything available.

**Scan checklist:**

```
GOVERNANCE signals:
- CLAUDE.md (all locations) -- line count, depth, cross-references
- Does it reference WHY rules exist? (search for "because", "never", "must", "violation")
- Are there forbidden patterns? (search for "do not", "never", "forbidden", "legacy freeze")
- Does it reference other docs? (ARCHITECTURE.md, DOMAIN.md, CONTRIBUTING.md, CODE_STYLE.md)
- Has it been updated recently? (git log on the file)

SAFETY signals:
- .claude/settings.json -- hooks configured? (PreToolUse, PostToolUse, WorktreeCreate, etc.)
- .claude/settings.local.json -- local overrides?
- ~/.claude/settings.json -- global hooks?
- Are there read-only agents? (search agent files for "read-only", "READ ONLY", "must not edit")
- Branch protection hooks?
- Rate limiting?
- Are different risk levels treated differently?

ORCHESTRATION signals:
- .claude/commands/ and .claude/skills/ -- count files, read 3-5, assess complexity
- ~/.claude/commands/ and ~/.claude/skills/ -- user-level skills
- .claude/agents/ -- count, read 3-5, assess role specialization
- Do skills reference other skills? (search for "/work-", "skill", "pipeline")
- Are there phase/gate patterns? (search for "phase", "gate", "approval", "wait")

CONTEXT signals:
- memory/ directory -- count files, assess depth, check for lessons/decisions/feedback
- MEMORY.md index -- how organized?
- Are memory files referenced from CLAUDE.md?
- How many sessions? (check .claude.json or session history)
- Domain docs (DOMAIN.md, ARCHITECTURE.md, etc.) -- do they exist and are they substantial?

AUTONOMY signals:
- Scripts calling claude -p or claude --print
- Docker/container integration for headless runs
- Any scheduling (cron, Task Scheduler, launchd, systemd, pm2)
- Skills with "auto" in the name (auto-epic, auto-ship, etc.)
- Evidence of night shifts or unattended runs (check memory files, lessons)
- Trust gates (manual vs auto gates documented?)

FEEDBACK signals:
- Test runner agent/configuration
- Build agent/configuration
- CI/CD pipeline files (.github/workflows/, azure-pipelines.yml, etc.)
- Browser automation (Playwright, Puppeteer, Selenium)
- TDD enforcement (in CLAUDE.md, skills, or memory)
- Migration validators or other specialized validators

TEAM signals:
- Is the CLI tooling encoding process? (custom scripts that enforce workflow)
- GitHub Project integration (search for project board, status transitions)
- Are there stakeholder-facing outputs? (status reports, dashboards)
- Issue lifecycle management (search for claim, ready, done, status transitions)
- Can a new team member use this? (onboarding docs, CONTRIBUTING.md)

RESILIENCE signals:
- Lessons learned file -- count entries, assess depth
- Do lessons reference specific failure modes?
- Are there prevention rules tied to failures?
- Do failure patterns feed back into CLAUDE.md rules?
- Recovery patterns in skills/agents (search for "fail", "error", "recovery", "retry", "hang")
- Worktree isolation for failure containment
```

**Also check any additional directories the user requests.**

### Step 1.2: Context Questions

Ask the user these 3 questions:

1. **What's the riskiest thing Claude does in your setup?** (This reveals safety awareness)
2. **When something goes wrong, what happens?** (This reveals resilience maturity)
3. **If you disappeared for a month, could your team keep using this?** (This reveals team scalability)

### Step 1.3: Score Each Dimension

Use the rubrics above. Be honest -- partial credit is fine. A dimension can score 3.5 if it's solidly between levels. Document your reasoning for each score.

Present scores in a table:

```
Dimension       Score   Key Evidence
-----------     -----   ------------
Governance      4.5     424-line CLAUDE.md, rules with rationale, legacy freeze...
Safety          4.0     Multi-layer hooks, branch protection, but no automated rollback...
Orchestration   5.0     11 chained skills, 10 agents, epic pipeline...
Context         4.5     10 memory files, 700+ sessions, lessons feed back...
Autonomy        4.0     Night shift runs, trust-gated, but no scheduling yet...
Feedback        3.0     Test runner, build checks, TDD enforced, but no browser loop...
Team            4.5     Custom CLI encodes process, GitHub Project integration...
Resilience      5.0     20+ documented failures with prevention rules...
```

### Step 1.4: Identify the Shape

Every radar chart shape tells a story. Name the archetype that best fits:

| Archetype | Shape | Description |
|-----------|-------|-------------|
| **The Cowboy** | High autonomy, low safety/governance | Moves fast, breaks things. Impressive demos, scary production. |
| **The Bureaucrat** | High governance/safety, low autonomy/orchestration | Everything documented, nothing automated. Process for process's sake. |
| **The Solo Artist** | High orchestration/context, low team | Personally productive but can't scale. Bus factor of 1. |
| **The Architect** | Balanced high scores, feedback might lag | Built for sustainability. Usually a tech lead who's been burned before. |
| **The Pioneer** | High autonomy/orchestration, uneven safety | Pushing boundaries. Some dimensions mature, others catching up. |
| **The Operator** | High across all dimensions | Rare. Production-hardened, team-ready, self-improving system. |
| **The Pragmatist** | Selectively high, deliberately low in some areas | Invested where ROI is highest. Low scores are conscious trade-offs, not gaps. |

Explain which archetype fits and why. If none fit perfectly, describe the actual shape.

### Step 1.5: Present the Assessment

**Tone:** Talk to them like a peer. No grading, no judgment. Explain what each score means in their context. Acknowledge deliberate trade-offs as strengths, not gaps.

```
## Your Claude Code Profile

[Archetype name]: [One sentence description]

### Radar Summary

[Show the 8 scores with brief reasoning for each]

### Your Shape

[2-3 paragraphs explaining what the shape reveals about how they work.
What dimensions reinforce each other? Where are the deliberate trade-offs?
What does the shape say about their priorities?]

### Strongest Edge

[Which dimension is their standout? Why does it matter?]

### Highest-ROI Improvement

[Which single dimension improvement would have the biggest multiplier effect?
Not the lowest score -- the one where improvement would amplify other dimensions most.
For example: improving feedback loops amplifies autonomy (more trust = more automation)
and resilience (catching failures earlier = fewer lessons-learned entries needed).]
```

If `--assess` flag was used, stop here. Otherwise continue to Phase 2.

---

## Phase 2: Dimension-Specific Roadmap

Show roadmap ONLY for the highest-ROI dimension identified in Step 1.5. Focus is everything.

For each dimension, the roadmap should:
1. Name the current score and target score (usually current + 1, max current + 2)
2. Explain what changes at the next level (in plain English)
3. Give 2-4 concrete steps
4. Explain how this improvement amplifies other dimensions

**Do not give generic advice.** Every step should reference something specific from the scan.

---

## Phase 3: Generate Dashboard

After Phases 1 and 2, ALWAYS generate an HTML dashboard. This is not optional.

### Instructions

1. Build a single self-contained HTML file using the template below
2. Replace ALL placeholder tokens with actual assessment data
3. Write it to `~/Desktop/level-up-v2-results.html`
4. Open it in the browser (platform-aware: `open` on macOS, `xdg-open` on Linux, `start` on Windows)
5. Tell the user it's open

### Tokens to Replace

- `{{ARCHETYPE_NAME}}` -- The archetype name
- `{{ARCHETYPE_DESC}}` -- One-line archetype description
- `{{SUMMARY_TEXT}}` -- The "Your Shape" paragraphs
- `{{STRONGEST_EDGE}}` -- Strongest dimension name + explanation
- `{{HIGHEST_ROI}}` -- Highest-ROI improvement name + explanation
- `{{RADAR_DATA}}` -- JSON array of 8 scores for the radar chart (0-5 scale)
- `{{RADAR_LABELS}}` -- JSON array of 8 dimension names
- `{{DIMENSION_CARDS}}` -- HTML for each dimension card (see format below)
- `{{ROADMAP_TITLE}}` -- Which dimension the roadmap targets
- `{{ROADMAP_STEPS}}` -- HTML for roadmap steps
- `{{AMPLIFIES_TEXT}}` -- How this improvement amplifies other dimensions

### Dimension Card Format

One card per dimension. Score determines the accent color:

```html
<div class="dim-card" data-score="4.5">
  <div class="dim-header">
    <div class="dim-name">GOVERNANCE</div>
    <div class="dim-score">4.5</div>
  </div>
  <div class="dim-bar"><div class="dim-fill" style="width: 90%"></div></div>
  <div class="dim-evidence">424-line CLAUDE.md with rules born from documented failures. Legacy freeze, TDD mandate, deployment discipline.</div>
</div>
```

### Roadmap Step Format

```html
<div class="step">
  <div class="step-num">1</div>
  <div class="step-body">
    <div class="step-title">Step title</div>
    <div class="step-desc">What to do and why it matters for this specific setup.</div>
  </div>
</div>
```

### HTML Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Claude Code Profile | {{ARCHETYPE_NAME}}</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: #0a0a0a;
    color: #fff;
    font-family: Consolas, 'Courier New', monospace;
    padding: 0;
    min-height: 100vh;
  }

  .container {
    max-width: 1060px;
    margin: 0 auto;
    padding: 48px 40px 64px;
  }

  .top-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 48px;
  }

  .top-bar h1 {
    font-size: 20px;
    font-weight: 700;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: #fff;
  }

  .top-bar h1 .cc { color: #d4845a; }

  .top-bar .ver {
    font-size: 12px;
    color: #555;
    letter-spacing: 1px;
  }

  /* Hero */
  .hero {
    display: flex;
    gap: 48px;
    align-items: flex-start;
    margin-bottom: 48px;
  }

  .radar-container {
    flex-shrink: 0;
    width: 340px;
    height: 340px;
    position: relative;
  }

  .radar-container canvas {
    width: 100%;
    height: 100%;
  }

  .profile-box {
    flex: 1;
  }

  .archetype-label {
    font-size: 12px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: #888;
    margin-bottom: 4px;
  }

  .archetype-name {
    font-size: 28px;
    color: #f59e0b;
    font-weight: 700;
    margin-bottom: 8px;
  }

  .archetype-desc {
    font-size: 14px;
    color: #ccc;
    margin-bottom: 20px;
    line-height: 1.6;
  }

  .shape-text {
    font-size: 14px;
    color: #999;
    line-height: 1.8;
    border-left: 2px solid #333;
    padding-left: 16px;
  }

  /* Dimension Cards */
  .dimensions { margin-bottom: 48px; }

  .dim-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
  }

  .dim-card {
    border: 1px solid #222;
    padding: 16px;
    background: #111;
    transition: all 0.2s ease;
  }

  .dim-card:hover {
    border-color: #444;
    background: #1a1a1a;
  }

  .dim-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 8px;
  }

  .dim-name {
    font-size: 12px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: #fff;
    font-weight: 700;
  }

  .dim-score {
    font-size: 20px;
    font-weight: 700;
  }

  .dim-card[data-score^="5"] .dim-score,
  .dim-card[data-score="5"] .dim-score { color: #4ade80; }
  .dim-card[data-score^="4"] .dim-score { color: #a3e635; }
  .dim-card[data-score^="3"] .dim-score { color: #f59e0b; }
  .dim-card[data-score^="2"] .dim-score { color: #fb923c; }
  .dim-card[data-score^="1"] .dim-score { color: #f87171; }
  .dim-card[data-score^="0"] .dim-score { color: #555; }

  .dim-bar {
    height: 3px;
    background: #222;
    margin-bottom: 10px;
    overflow: hidden;
  }

  .dim-fill {
    height: 100%;
    background: linear-gradient(90deg, #f59e0b, #4ade80);
    transition: width 0.5s ease;
  }

  .dim-evidence {
    font-size: 12px;
    color: #888;
    line-height: 1.5;
  }

  /* Edge & ROI */
  .highlights {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 48px;
  }

  .highlight-card {
    border: 1px solid #222;
    padding: 20px;
    background: #111;
  }

  .highlight-label {
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: #555;
    margin-bottom: 8px;
  }

  .highlight-title {
    font-size: 18px;
    color: #f59e0b;
    font-weight: 700;
    margin-bottom: 8px;
  }

  .highlight-text {
    font-size: 13px;
    color: #bbb;
    line-height: 1.6;
  }

  /* Roadmap */
  .roadmap { margin-bottom: 48px; }

  .section-label {
    font-size: 20px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: #fff;
    margin-bottom: 20px;
    padding-bottom: 10px;
    border-bottom: 1px solid #333;
    font-weight: 700;
  }

  .roadmap-target {
    font-size: 16px;
    color: #ccc;
    margin-bottom: 8px;
  }

  .roadmap-target span { color: #f59e0b; font-weight: 700; }

  .amplifies {
    font-size: 13px;
    color: #888;
    margin-bottom: 20px;
    padding: 12px 16px;
    border-left: 2px solid #f59e0b;
    background: #111;
  }

  .steps {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .step {
    display: flex;
    gap: 16px;
    border: 1px solid #222;
    padding: 20px;
    background: #111;
  }

  .step-num {
    font-size: 24px;
    color: #f59e0b;
    flex-shrink: 0;
    width: 32px;
    font-weight: 700;
  }

  .step-body { flex: 1; }

  .step-title {
    font-size: 15px;
    color: #fff;
    margin-bottom: 8px;
    font-weight: 700;
  }

  .step-desc {
    font-size: 13px;
    color: #bbb;
    line-height: 1.7;
  }

  /* Comparison Table */
  .comparison { margin-bottom: 48px; }

  .comp-table {
    width: 100%;
    border-collapse: collapse;
  }

  .comp-table th {
    text-align: left;
    color: #555;
    font-size: 11px;
    font-weight: 400;
    text-transform: uppercase;
    letter-spacing: 1px;
    padding: 8px 12px;
    border-bottom: 1px solid #222;
  }

  .comp-table td {
    padding: 8px 12px;
    border-bottom: 1px solid #111;
    font-size: 12px;
    color: #888;
  }

  .comp-table .you-row td {
    color: #f59e0b;
    font-weight: 700;
  }

  .comp-table .dim-col { color: #ccc; width: 140px; }

  /* Footer */
  .footer {
    text-align: center;
    padding-top: 32px;
    border-top: 1px solid #1a1a1a;
    color: #333;
    font-size: 12px;
    letter-spacing: 1px;
  }

  .footer .cta {
    color: #666;
    margin-top: 8px;
  }

  @media (max-width: 768px) {
    .hero { flex-direction: column; }
    .radar-container { width: 100%; max-width: 340px; margin: 0 auto; }
    .dim-grid { grid-template-columns: 1fr; }
    .highlights { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>
<div class="container">

  <div class="top-bar">
    <h1>Claude Code <span class="cc">Profile</span></h1>
    <div class="ver">v2 -- multi-dimensional</div>
  </div>

  <div class="hero">
    <div class="radar-container">
      <canvas id="radar"></canvas>
    </div>
    <div class="profile-box">
      <div class="archetype-label">Archetype</div>
      <div class="archetype-name">{{ARCHETYPE_NAME}}</div>
      <div class="archetype-desc">{{ARCHETYPE_DESC}}</div>
      <div class="shape-text">{{SUMMARY_TEXT}}</div>
    </div>
  </div>

  <div class="dimensions">
    <div class="section-label">8 Dimensions</div>
    <div class="dim-grid">
      {{DIMENSION_CARDS}}
    </div>
  </div>

  <div class="highlights">
    <div class="highlight-card">
      <div class="highlight-label">Strongest Edge</div>
      <div class="highlight-title">{{STRONGEST_EDGE_NAME}}</div>
      <div class="highlight-text">{{STRONGEST_EDGE_TEXT}}</div>
    </div>
    <div class="highlight-card">
      <div class="highlight-label">Highest-ROI Improvement</div>
      <div class="highlight-title">{{HIGHEST_ROI_NAME}}</div>
      <div class="highlight-text">{{HIGHEST_ROI_TEXT}}</div>
    </div>
  </div>

  <div class="roadmap">
    <div class="section-label">Roadmap</div>
    <div class="roadmap-target">Improving <span>{{ROADMAP_TITLE}}</span></div>
    <div class="amplifies">{{AMPLIFIES_TEXT}}</div>
    <div class="steps">
      {{ROADMAP_STEPS}}
    </div>
  </div>

  <div class="footer">
    <div>level-up v2 -- multi-dimensional assessment</div>
    <div class="cta">Run /level-up-v2 again after changes to see your shape evolve.</div>
    <div style="margin-top: 8px;"><a href="https://github.com/ikijano/claude-code-level-up-v2">github.com/ikijano/claude-code-level-up-v2</a></div>
  </div>

</div>

<script>
(function() {
  const data = {{RADAR_DATA}};
  const labels = {{RADAR_LABELS}};
  const canvas = document.getElementById('radar');
  const ctx = canvas.getContext('2d');
  const dpr = window.devicePixelRatio || 1;

  canvas.width = 340 * dpr;
  canvas.height = 340 * dpr;
  ctx.scale(dpr, dpr);

  const cx = 170, cy = 170, maxR = 130;
  const n = data.length;
  const angleStep = (2 * Math.PI) / n;
  const startAngle = -Math.PI / 2;

  function pointAt(i, r) {
    const a = startAngle + i * angleStep;
    return [cx + r * Math.cos(a), cy + r * Math.sin(a)];
  }

  // Grid rings
  for (let ring = 1; ring <= 5; ring++) {
    const r = (ring / 5) * maxR;
    ctx.beginPath();
    for (let i = 0; i <= n; i++) {
      const [x, y] = pointAt(i % n, r);
      i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
    }
    ctx.closePath();
    ctx.strokeStyle = ring === 5 ? '#333' : '#1a1a1a';
    ctx.lineWidth = 1;
    ctx.stroke();
  }

  // Axis lines
  for (let i = 0; i < n; i++) {
    const [x, y] = pointAt(i, maxR);
    ctx.beginPath();
    ctx.moveTo(cx, cy);
    ctx.lineTo(x, y);
    ctx.strokeStyle = '#1a1a1a';
    ctx.lineWidth = 1;
    ctx.stroke();
  }

  // Data polygon - fill
  ctx.beginPath();
  for (let i = 0; i <= n; i++) {
    const r = (data[i % n] / 5) * maxR;
    const [x, y] = pointAt(i % n, r);
    i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
  }
  ctx.closePath();
  ctx.fillStyle = 'rgba(245, 158, 11, 0.15)';
  ctx.fill();
  ctx.strokeStyle = '#f59e0b';
  ctx.lineWidth = 2;
  ctx.stroke();

  // Data points
  for (let i = 0; i < n; i++) {
    const r = (data[i] / 5) * maxR;
    const [x, y] = pointAt(i, r);
    ctx.beginPath();
    ctx.arc(x, y, 4, 0, 2 * Math.PI);
    ctx.fillStyle = data[i] >= 4 ? '#4ade80' : data[i] >= 3 ? '#f59e0b' : '#f87171';
    ctx.fill();
  }

  // Labels
  ctx.font = '11px Consolas, monospace';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  for (let i = 0; i < n; i++) {
    const [x, y] = pointAt(i, maxR + 20);
    ctx.fillStyle = '#888';
    ctx.fillText(labels[i], x, y);
  }
})();
</script>
</body>
</html>
```

### After Writing the HTML

1. Write the completed HTML (with all tokens replaced) to `~/Desktop/level-up-v2-results.html`
2. Open it: platform-aware command via Bash
3. Tell the user it's open and print the file path

---

## Phase 4: Build (Optional)

Ask: "Want me to build the first step of the roadmap right now?"

If yes, execute. If no, end with the roadmap summary.

---

## Design Principles

1. **Deliberate trade-offs are strengths.** A low score that's a conscious choice scores higher than an accidental gap. Always ask: is this missing or deprioritized?

2. **Dimensions interact.** Safety amplifies autonomy (more trust = more automation). Feedback amplifies resilience (catching failures early = fewer post-mortems). Context amplifies governance (lessons feed rules). The radar chart shows these connections.

3. **There is no Level 10.** Unlike v1, there's no single number to chase. The goal is the right shape for your context, not maximum scores everywhere. A solo developer doesn't need Team at 5. A prototype doesn't need Safety at 5.

4. **Memory matters.** Always check memory files before scoring. The scan shows what exists; memory shows what was tried, rejected, or deliberately deferred. Without memory, you'll mistake conscious choices for gaps.

5. **The shape tells the story.** A spiky radar (high in some, low in others) is a Pragmatist who invested where ROI is highest. A round radar is either an Operator who's built everything, or a Bureaucrat who's documented everything but automated nothing. Context determines which.

---

**Version:** 2.0.0
**Repo:** [github.com/ikijano/claude-code-level-up-v2](https://github.com/ikijano/claude-code-level-up-v2)
**Evolved from the GenAI Circle's level-up v1** (thegenaicircle.com)
**Redesigned around multi-dimensional assessment because real mastery isn't linear.**
