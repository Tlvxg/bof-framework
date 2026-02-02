# Business Operations Framework (BOF)

**Your virtual 50-person operations team for Claude Code.**

One command. Professional output. Design, marketing, sales, copywriting, and research — all handled by specialized AI agents coordinating through documents.

```
/bof
```

---

## What is BOF?

BOF is a Claude Code skill that transforms Claude into a full business operations team. Instead of giving Claude generic instructions, BOF provides specialized agents with deep expertise in their domains, proven frameworks, and professional templates.

**The Problem:** Generic AI gives generic output. Ask for "marketing copy" and you get bland, AI-sounding text.

**The Solution:** BOF agents have internalized industry best practices, avoid AI vocabulary, use proven frameworks (PAS, AIDA, BAB), and coordinate to produce cohesive, professional deliverables.

---

## Features

### 6 Specialized Agents

| Agent | What They Do |
|-------|--------------|
| **Leader** | Your single point of contact. Routes requests, coordinates agents, ensures quality |
| **Design Agent** | HTML/CSS visuals: hero sections, pricing cards, social graphics, dark mode |
| **Copywriting Agent** | Human-sounding copy using PAS/AIDA/BAB frameworks, AI vocabulary blacklist |
| **Marketing Agent** | Platform-specific content: Instagram, LinkedIn, Twitter, Email, Reddit |
| **Sales Agent** | Cold emails, follow-up sequences, proposals, objection handling |
| **Trust Agent** | Testimonials, case studies, social proof, credibility building |

### Research Team

| Agent | Specialty |
|-------|-----------|
| **Research Lead** | Coordinates research subagents |
| **Business Model Analyst** | Gap analysis, validation, red flags |
| **Competitor Researcher** | Positioning, strategies, opportunities |
| **Market Analyst** | Trends, patterns, market intelligence |
| **Tool Scout** | Find best tools for any task |

### Campaign Orchestration

- **Multi-agent campaigns** — Design + Copy + Marketing coordinated
- **Content batching** — Generate a week of content at once
- **Cross-agent validation** — Brand consistency across all outputs
- **Document handoffs** — Clean context between agents

---

## Installation

### Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed
- GitHub CLI (`gh`) for cloning private repos

### Step 1: Clone the Repository

```bash
# Clone to Claude's skills directory
git clone https://github.com/Tlvxg/bof-framework.git ~/.claude/skills/bof
```

### Step 2: Register the Skill

Add to your Claude Code settings (`~/.claude/settings.json`):

```json
{
  "skills": [
    "~/.claude/skills/bof"
  ]
}
```

Or create the settings file if it doesn't exist:

```bash
mkdir -p ~/.claude
echo '{"skills": ["~/.claude/skills/bof"]}' > ~/.claude/settings.json
```

### Step 3: Verify Installation

```bash
# Start Claude Code
claude

# Test the skill
/bof
```

You should see Leader Agent respond and ask about your request.

---

## Usage

### Basic Usage

```
/bof
```

Then describe what you need:

- "Create a landing page hero section for my SaaS product"
- "Write a cold email sequence for B2B outreach"
- "Design Instagram posts for my product launch"
- "Build a case study from this client feedback"

### Example Requests

**Design:**
```
/bof Create a pricing page with 3 tiers: Starter ($29), Pro ($79), Enterprise ($199)
```

**Marketing:**
```
/bof Create a week of LinkedIn content about productivity tips for founders
```

**Sales:**
```
/bof Write a cold email sequence for reaching out to marketing directors at SaaS companies
```

**Research:**
```
/bof Research competitors in the project management space - focus on pricing and positioning
```

**Campaign:**
```
/bof Run a product launch campaign for my new analytics tool - need landing page, emails, and social posts
```

### Brand Profiles

BOF uses brand profiles for consistency. Create one:

```
/bof Set up a brand profile for my company
```

Or provide brand details in your request:

```
/bof Create social posts using these brand colors: #2563EB (blue), #1E293B (dark)
```

---

## Directory Structure

```
bof/
├── README.md                    # This file
├── agents/                      # Agent definitions (11 agents)
│   ├── leader.md               # Main coordinator
│   ├── design-agent.md         # Visual design
│   ├── copywriting-agent.md    # Copy and content
│   ├── marketing-agent.md      # Platform marketing
│   ├── sales-agent.md          # Sales materials
│   ├── trust-agent.md          # Social proof
│   ├── research-lead.md        # Research coordination
│   ├── business-model-analyst.md
│   ├── competitor-researcher.md
│   ├── market-analyst.md
│   └── tool-scout.md
├── references/                  # Domain knowledge (27 files)
│   ├── ai-vocabulary-blacklist.md
│   ├── humanization-checklist.md
│   ├── copy-frameworks.md      # PAS, AIDA, BAB
│   ├── headline-formulas.md
│   ├── cold-email-templates.md
│   ├── platform-specifications.md
│   └── ... (and more)
├── templates/                   # Reusable templates (8 files)
│   ├── AGENT.md
│   ├── BRIEF.md
│   ├── BRAND.md
│   ├── STATE.md
│   └── ... (and more)
├── workflows/                   # Process workflows (16 files)
│   ├── campaign-orchestration.md
│   ├── content-batching.md
│   ├── document-handoff.md
│   └── ... (and more)
└── docs/                        # Documentation
    ├── CONTEXT-LOADING.md
    └── RESUME-WORKFLOW.md
```

---

## How It Works

### 1. Single Entry Point

You only interact with Leader (`/bof`). Leader:
- Asks clarifying questions
- Creates task briefs
- Delegates to appropriate agents
- Reviews deliverables
- Ensures quality

### 2. Document-Based Coordination

Agents don't call each other directly. They communicate through documents:
- **Briefs** — Task assignments with context
- **Handoffs** — Structured output for the next agent
- **State** — Progress tracking

This enables:
- Fresh context per agent (no context pollution)
- Resumable sessions
- Clear audit trail

### 3. Specialized Knowledge

Each agent has domain expertise baked in:
- Design Agent knows responsive patterns, dark mode (#121212), accessibility
- Copy Agent knows frameworks (PAS, AIDA, BAB), avoids AI vocabulary
- Marketing Agent knows each platform's rules and best practices
- Sales Agent knows cold email psychology, delete triggers to avoid

### 4. Quality Validation

Every output goes through validation:
- **Design validation** — Colors, spacing, accessibility, mobile
- **Copy validation** — AI blacklist, humanization checklist, brand voice
- **Brand validation** — Consistency across all agent outputs

---

## Updating

Pull the latest version:

```bash
cd ~/.claude/skills/bof
git pull origin main
```

---

## Requirements

BOF was built to satisfy 58 requirements across 10 categories:

| Category | Requirements |
|----------|--------------|
| Document System | 8 |
| Leader Agent | 9 |
| Research Team | 7 |
| Brand System | 5 |
| Design Agent | 10 |
| Copywriting Agent | 8 |
| Marketing Agent | 9 |
| Sales Agent | 9 |
| Trust Agent | 5 |
| Orchestration | 5 |

---

## Troubleshooting

### "Skill not found"

Ensure the skill is registered in `~/.claude/settings.json`:

```json
{
  "skills": ["~/.claude/skills/bof"]
}
```

### "Permission denied" during clone

For private repos, ensure GitHub CLI is authenticated:

```bash
gh auth login
```

### Agent responses seem generic

Make sure you're using `/bof` to invoke the skill. This loads Leader with full context. Direct prompts without `/bof` won't have access to BOF's specialized knowledge.

---

## License

MIT License - Use freely, modify as needed.

---

## Credits

Built with [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and the [GSD Framework](https://github.com/anthropics/claude-code).

---

*BOF v1.0 — 58 requirements, 38 plans, 10 phases*
