# claude-lab

Claude Code enhancement frameworks, agent experiments, and development methodologies.

## What's Inside

### Development Frameworks

| Project | Description |
|---------|-------------|
| **[get-shit-done](get-shit-done/)** | Meta-prompting system that solves context rot across Claude Code, Gemini CLI, Codex, Cursor, and others |
| **[superpowers](superpowers/)** | Spec-first development methodology with subagent-driven TDD and code review |
| **[OpenSpec](OpenSpec/)** | Artifact-guided spec framework — propose, apply, archive workflow for brownfield codebases |
| **[one-skill-to-rule-them-all](one-skill-to-rule-them-all/)** | Self-improving meta-skill that watches sessions and auto-drafts new skills |

### Agent Experiments

| Project | Description |
|---------|-------------|
| **[agent-smith](agent-smith/)** | Multi-agent orchestration patterns |
| **[BYOBrain](BYOBrain/)** | Bring Your Own Brain — custom knowledge base integration for AI agents |
| **[committee](committee/)** | Committee-style multi-agent decision making (deliberation + voting) |
| **[specification-first-agentic-development](specification-first-agentic-development/)** | Spec-driven agentic development patterns and reference implementations |

### Supporting Resources

| Folder | Purpose |
|--------|---------|
| `sources/` | Research articles, papers, and transcripts |
| `templates/` | Reusable project templates (analysis, concept, entity) |
| `tests/` | Test suites for committee and other modules |
| `wiki/` | Knowledge base — concepts, entities, and source summaries |

## Decision Flowchart

```
Are you starting a new feature?
├── Yes → Is it a big, well-defined feature?
│         ├── Yes, and I want to review the design → OpenSpec
│         └── Yes, and I want Claude to handle it → Superpowers
├── Is your session getting long and quality is dropping?
│   └── Yes → GSD
└── Do you just want your Claude setup to improve passively?
    └── Yes → one-skill-to-rule-them-all (always-on)
```

**Can they stack?** Yes. `one-skill-to-rule-them-all` runs passively, GSD manages context, and Superpowers or OpenSpec handles the dev workflow.

## Quick Start Commands

```bash
# Resume previous session
/gsd-resume-work

# New project
/gsd-new-project

# New feature
/gsd-discuss-phase N → /gsd-plan-phase N → /gsd-execute-phase N

# Quick tasks
/gsd-fast "description"    # trivial edits
/gsd-quick                 # small tasks with structure

# Collaborative design review
/opsx:propose              # OpenSpec workflow

# Autonomous execution
/write-plan → /execute-plan  # Superpowers workflow
```

## Tech Stack

- **Python** — committee framework, tests, CLI tools
- **TypeScript** — BYOBrain MCP server
- **Jinja2** — prompt templates for committee nodes
