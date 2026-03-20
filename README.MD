# PM Multi-Agent System for Claude Code

A multi-agent pipeline that converts meeting transcripts into production-ready PRDs using 4 AI specialist agents orchestrated through Claude Code.

## What It Does

You paste a meeting transcript. The system runs it through 9 automated steps:

1. **PM Agent** — converts transcript to structured PRD, flags open decisions
2. **Designer Agent** — reviews PRD for UX gaps and assumptions
3. **PM Agent** — responds to designer feedback
4. **Human (You)** — system asks for your input on unresolved items
5. **PM Agent** — updates PRD with your decisions
6. **Designer Agent** — creates design spec + SVG wireframes
7. **Data Analyst Agent** — adds metrics, hypotheses, experiment design
8. **Engineering Manager Agent** — checks feasibility using PRD + designs + wireframes
9. **Final Summary** — decisions, risks, effort estimates, go/no-go recommendation

## Setup

### Prerequisites
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- Anthropic account (Pro, Max, or API key)

### Installation
```
git clone <your-repo-url>
cd claude_test
```

### Run
```
claude
/agents/orchestrator.md
```

Then paste your meeting transcript or type:
```
Process the transcript in outputs/test-transcript.md and run the full PRD pipeline
```

## File Structure
```
claude_test/
├── .claude/
│   ├── settings.json              # Permissions config
│   └── agents/
│       ├── orchestrator.md        # Master pipeline controller (9 steps)
│       ├── pm-agent.md            # Product Manager agent
│       ├── designer-agent.md      # Designer agent (reviews + wireframes)
│       ├── data-analyst-agent.md  # Data Analyst agent
│       └── em-agent.md            # Engineering Manager agent
├── .gitignore
├── README.md
└── outputs/                       # Generated per run (git-ignored)
    ├── raw-transcript.md
    ├── prd-v1.md
    ├── designer-feedback-round1.md
    ├── prd-v2.md
    ├── prd-final-after-design.md
    ├── design-spec.md
    ├── wireframes/*.svg
    ├── data-analysis.md
    ├── prd-with-data.md
    ├── em-review.md
    └── final-summary.md
```

## Agents

| Agent | File | Role |
|-------|------|------|
| Orchestrator | orchestrator.md | Controls the 9-step pipeline, escalates to human |
| PM (Alex) | pm-agent.md | Creates PRD, flags open decisions, responds to feedback |
| Designer (Maya) | designer-agent.md | Reviews UX, creates design spec + SVG wireframes |
| Data Analyst (Sam) | data-analyst-agent.md | Adds metrics, hypotheses, experiment design |
| EM (Jordan) | em-agent.md | Checks feasibility, estimates effort, maps dependencies |

## Key Features

- **Human-in-the-loop**: Automatically escalates unresolved decisions to you
- **Version trail**: Every PRD version is saved (v1, v2, v3...) — nothing overwritten
- **SVG wireframes**: Designer generates low-fidelity wireframes as .svg files
- **Mid-flow input**: You can provide new info at any point during the pipeline
- **Go/No-Go recommendation**: Final summary includes a build recommendation

## License

MIT
