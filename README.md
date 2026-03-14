# Claude Code Level Up v2 -- Multi-Dimensional Assessment

The original [claude-code-level-up](https://github.com/darnoux/claude-code-level-up) measures Claude Code mastery on a single axis: automation depth (0-10). It's a great starting point, but real mastery is multi-dimensional.

Someone running `claude -p` via cron with zero safety gates scores Level 9 on the linear scale but is one bad night away from disaster. Someone with a 400-line CLAUDE.md, approval gates, and risk-calibrated trust levels might score Level 5 -- while running circles around the cron cowboy in production reliability.

**Level Up v2** measures what actually correlates with sustained, production-quality AI-assisted work.

## The 8 Dimensions

Instead of one number, you get a radar chart across 8 dimensions (each scored 0-5):

| Dimension | What It Measures |
|-----------|-----------------|
| **Governance** | How well does Claude know the rules? Not just "CLAUDE.md exists" but depth, rationale, forbidden patterns. |
| **Safety** | What prevents disasters? Defense in depth -- hooks, branch protection, read-only agents, rate limiting. |
| **Orchestration** | How sophisticated is the work? Skill chaining, agent pipelines, epic-level orchestration. |
| **Context** | How much does Claude know about your world? Memory, lessons learned, domain knowledge. |
| **Autonomy** | How much can run without you? Critically: deliberate autonomy scores higher than reckless automation. |
| **Feedback** | Can Claude verify its own work? Testing, CI, browser verification, build checks. |
| **Team** | Does this scale beyond you? Process encoding, workflow tooling, stakeholder visibility. |
| **Resilience** | What happens when things go wrong? Failure documentation, recovery patterns, anti-fragility. |

## Archetypes

Your radar shape maps to an archetype:

| Archetype | Shape | Description |
|-----------|-------|-------------|
| **The Cowboy** | High autonomy, low safety | Moves fast, breaks things. Impressive demos, scary production. |
| **The Bureaucrat** | High governance, low autonomy | Everything documented, nothing automated. |
| **The Solo Artist** | High orchestration, low team | Personally productive, bus factor of 1. |
| **The Architect** | Balanced high, feedback might lag | Built for sustainability. Usually been burned before. |
| **The Pioneer** | High autonomy, uneven safety | Pushing boundaries. Some dimensions catching up. |
| **The Operator** | High across all dimensions | Rare. Production-hardened, team-ready, self-improving. |
| **The Pragmatist** | Selectively high, deliberately low | Invested where ROI is highest. Low scores are conscious trade-offs. |

## Installation

Copy the skill file to your Claude Code commands directory:

```bash
# User-level (available in all projects)
cp level-up-v2.md ~/.claude/commands/level-up-v2.md

# Project-level (available in one project)
cp level-up-v2.md .claude/commands/level-up-v2.md
```

## Usage

```
/level-up-v2            Full assessment with radar chart dashboard
/level-up-v2 --assess   Assessment only, no roadmap
/level-up-v2 --compare  Compare against archetypes
```

The assessment scans your environment, asks 3 targeted questions, scores each dimension, identifies your archetype, and generates an interactive HTML dashboard with a radar chart.

## Key Design Principles

1. **Deliberate trade-offs are strengths.** A low score that's a conscious choice is better than an accidental gap.

2. **Dimensions interact.** Safety amplifies autonomy. Feedback amplifies resilience. Context amplifies governance. The radar chart shows these connections.

3. **There is no Level 10.** No single number to chase. The goal is the right shape for your context. A solo developer doesn't need Team at 5. A prototype doesn't need Safety at 5.

4. **Memory matters.** The assessment checks memory files before scoring. Without memory, it would mistake conscious choices for gaps.

5. **The shape tells the story.** A spiky radar is a pragmatist. A round radar is either an operator or a bureaucrat -- context determines which.

## Example Output

The assessment generates an HTML dashboard with:
- Radar chart visualization of your 8 dimensions
- Archetype identification with reasoning
- Per-dimension scoring with evidence
- Strongest edge and highest-ROI improvement
- Focused roadmap for the single most impactful improvement

## Origin

Evolved from [claude-code-level-up](https://github.com/darnoux/claude-code-level-up) by the [GenAI Circle](https://thegenaicircle.com) community. Redesigned because real mastery isn't linear -- it's the right shape for your context.

## License

MIT. Use it, fork it, share it.
