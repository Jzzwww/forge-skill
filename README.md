# Forge

A skill-based AI collaboration system for turning vague ideas into structured solutions and PRDs.

Forge is not a design tool or a coding tool — it's a **thinking tool**. It helps you define problems clearly, make traceable decisions, and produce structured deliverables before you start building anything.

## What it does

One person + AI completes the full pre-production chain:

```
0 Ground  →  1 Frame  →  2 Scope  →  3 Shape  →  4 Spec
(context)   (problem)   (boundary)  (solution)   (PRD)
```

Each stage has a **Gate** — a checklist that must pass before moving forward. No skipping.

## Core principles

- **No role distinction.** Everyone works as a "product-design-engineer" — caring about business goals, experience quality, and technical feasibility simultaneously.
- **Structured over intuitive.** Facts vs. motivations, evidence classification, causal chain verification — before any solution work begins.
- **Decisions are traceable.** Every key decision records what was chosen, why, what was rejected, and what reviewers might challenge.
- **Model-agnostic.** Template-based outputs and checklist gates reduce dependency on model capability. Works with various LLMs.

## Skills

| Skill | Command | What it does |
|-------|---------|-------------|
| **forge** | `/forge` | Dispatcher — scans project status, suggests next step |
| **forge-pre** | `/forge-pre` | Full pre-production flow: Ground → Frame → Scope → Shape → Spec |
| **prd** | `/prd` | Generates PRD from project artifacts (auto-triggered by forge-pre) |

## Business infrastructure

| File | Purpose |
|------|---------|
| `business/BUSINESS.example.md` | Organization-level config template (your business line, tech stack, design specs) |
| `business/prd-template.example.md` | PRD format template (replace with your team's standard) |
| `business/domains/GUIDE.md` | Guide for building domain knowledge bases (4-layer structure) |

## Installation

### For Claude Code

```bash
# 1. Clone the repo
git clone https://github.com/Jzzwww/forge-skill.git
cd forge-skill

# 2. Copy skills
cp -r skills/forge ~/.claude/skills/forge
cp -r skills/forge-pre ~/.claude/skills/forge-pre
cp -r skills/prd ~/.claude/skills/prd

# 3. Copy business config templates
mkdir -p ~/.claude/business/domains
cp business/BUSINESS.example.md ~/.claude/business/BUSINESS.md
cp business/prd-template.example.md ~/.claude/business/prd-template.md
cp business/domains/GUIDE.md ~/.claude/business/domains/GUIDE.md
```

Or one-liner:

```bash
git clone https://github.com/Jzzwww/forge-skill.git && cd forge-skill && cp -r skills/forge skills/forge-pre skills/prd ~/.claude/skills/ && mkdir -p ~/.claude/business/domains && cp business/BUSINESS.example.md ~/.claude/business/BUSINESS.md && cp business/prd-template.example.md ~/.claude/business/prd-template.md && cp business/domains/GUIDE.md ~/.claude/business/domains/GUIDE.md
```

### For other AI coding agents

The skills are plain Markdown files. Copy them into your agent's skill/prompt directory following its conventions. The core logic is in `skills/forge-pre/SKILL.md`.

## First use

1. Start your AI coding agent
2. Say "I have a requirement" or run `/forge-pre`
3. The system will guide you through:
   - Setting up `BUSINESS.md` (one-time, just tell it your business line)
   - Building a domain knowledge base (AI searches and organizes)
   - The full Ground → Frame → Scope → Shape → Spec flow

## How the stages work

### 0 Ground
Loads business context, domain knowledge, and locates the requirement on the product architecture tree. If it's your first time, AI will search and build the knowledge base for you — just provide your business line name or dump existing documents.

### 1 Frame
Separates facts from motivations, classifies evidence (data > feedback > benchmarks > judgment), builds and verifies a causal chain, and compares candidate solutions. Output follows a strict fill-in template.

### 2 Scope
Defines what to do and what NOT to do, with reasons for every exclusion. Prioritizes (P0/P1/P2) and maps dependencies.

### 3 Shape
Diverges into multiple directions, then converges through decision-by-decision confirmation across 6 preset dimensions (information architecture, user path, priority strategy, degradation strategy, boundary constraints, existing capability reuse). Includes a cost-benefit intercept before finalizing.

### 4 Spec
Auto-generates PRD based on all previous artifacts. Uses team template if configured.

## License

MIT
