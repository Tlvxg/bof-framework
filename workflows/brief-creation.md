# Brief Creation Workflow

## Purpose

Transform user request + questioning answers into an actionable brief for an agent.
The brief is the contract between Leader and Agent - complete, clear, no ambiguity.

---

## When to Create Brief

Create a brief:
- After questioning is complete
- Before spawning any agent
- One brief per agent assignment

**Multiple agents?** Create separate briefs. Each agent gets their own brief with their specific scope.

---

## Brief Creation Process

### Step 1: Synthesize Inputs

Gather all context:

| Source | What to Extract |
|--------|-----------------|
| Original request | Core task, user's words |
| Questioning answers | Clarifications, preferences, constraints |
| Brand profile (if loaded) | Colors, fonts, voice, logo, style |
| Previous work (if any) | Patterns, examples, what worked |
| Session context | Related tasks, ongoing campaign |

**Tip:** If user referenced "like last time" or "same as before," find that context.

---

### Step 2: Fill BRIEF.md Template

Use template: @~/.claude/skills/bof/templates/BRIEF.md

Fill each section with synthesized context:

#### Task Section

**Be specific and actionable.**

| Good | Bad |
|------|-----|
| "Create Instagram carousel (5 slides) announcing Black Friday 30% off sale" | "Make social media post" |
| "Write cold email sequence (3 emails) for SaaS demo outreach" | "Write some emails" |
| "Design pricing card for Pro tier with feature comparison" | "Design something for the product" |

**Include:**
- Exact deliverable type
- Quantity/format
- Specific subject/topic

---

#### Context Section

**Give agent the background they need.**

**Business Context:**
- Brand name and what they do
- Industry/market
- Target audience for this specific task
- Relevant business model info

**Project Context:**
- Is this part of a campaign? Which one?
- Related tasks (links to other briefs if any)
- Timeline or deadline if known

**Constraints:**
- Platform limitations (character counts, dimensions)
- Style restrictions (formal only, avoid X topic)
- Technical requirements (file format, resolution)

---

#### Deliverables Section

**List every output explicitly.**

```markdown
- [ ] Instagram carousel - 5 slides, 1080x1350px each
- [ ] Carousel copy - caption + slide text
- [ ] Hashtag set - 15-20 relevant hashtags
```

Be format-specific:
- HTML files for visuals
- Markdown for text content
- SVG for simple graphics
- Specify dimensions when relevant

---

#### Success Criteria Section

**How Leader will evaluate the work.**

Write criteria agent can self-check:

```markdown
- [ ] All 5 slides have consistent visual style
- [ ] Copy is under 2200 characters (Instagram limit)
- [ ] Brand colors used correctly (#1a1a2e, #16213e, #0f3460)
- [ ] Call-to-action is clear on final slide
- [ ] No spelling or grammar errors
```

Include:
- Quality requirements
- Completeness checks
- Brand compliance
- Platform requirements

---

#### Resources Section

**Everything agent needs to reference.**

```markdown
### Required Reading
- @.bof/brands/alertsify.md (brand profile)
- @~/.claude/skills/bof/references/platform-specs.md

### Assets
- Logo: @.bof/assets/logo.svg
- Previous examples: @.bof/examples/q4-campaign/

### Platform Specs
- Instagram carousel: 1080x1350px per slide, max 10 slides
- Caption limit: 2200 characters
```

---

### Step 3: Save Brief

**For current session:**
```
.bof/active-brief.md
```

**For persistence/history:**
```
.bof/briefs/{YYYYMMDD}-{agent}-{task-slug}.md

Examples:
.bof/briefs/20260201-design-black-friday-carousel.md
.bof/briefs/20260201-copy-email-sequence.md
```

**Naming convention:**
- Date prefix for chronological sorting
- Agent name for filtering
- Task slug for identification

---

### Step 4: Spawn Agent

Pass brief to agent using Task tool:

```javascript
Task(
  prompt="Execute the task from the brief below.\n\n@.bof/active-brief.md\n@~/.claude/skills/bof/agents/design.md",
  subagent_type="general-purpose"
)
```

**Always include:**
- The brief (active or specific path)
- Agent definition file
- Brand profile if task is brand-specific

---

## Brief Quality Checklist

Before spawning agent, verify:

- [ ] **Task is specific** - Agent knows exactly what to create
- [ ] **Context is sufficient** - Agent has background needed
- [ ] **Deliverables are explicit** - Formats, quantities, specs clear
- [ ] **Success criteria are measurable** - Agent can self-check
- [ ] **Resources are referenced** - All needed files linked
- [ ] **No ambiguity** - Agent won't need to guess or assume

**If any checkbox fails:** Add more detail before assigning.

---

## Brief Templates by Task Type

### Design Task Brief

```markdown
## Task
Create [visual type] for [purpose] on [platform].

## Context
- Brand: [name] - [industry]
- Audience: [who]
- Style: [visual direction]

## Deliverables
- [ ] [Visual] - [format, dimensions]
- [ ] [Source files if needed]

## Success Criteria
- [ ] Matches brand colors: [hex codes]
- [ ] Readable at target size
- [ ] Platform-compliant dimensions
```

### Copy Task Brief

```markdown
## Task
Write [content type] for [purpose] targeting [audience].

## Context
- Brand voice: [tone description]
- Goal: [what action to drive]
- Platform: [where it appears]

## Deliverables
- [ ] [Content] - [word/character count]
- [ ] [Variations if needed]

## Success Criteria
- [ ] Matches brand voice
- [ ] Under character limit: [X]
- [ ] Clear call-to-action
- [ ] No jargon/buzzwords
```

### Multi-Agent Campaign Brief

Create separate briefs for each agent, but include campaign context:

```markdown
## Project Context
- Campaign: Black Friday 2026
- Related briefs:
  - @.bof/briefs/20260201-design-carousel.md (Design Agent)
  - @.bof/briefs/20260201-copy-carousel.md (Copy Agent)
- Coordination: Copy must match slide content from design brief
```

---

## Common Mistakes

1. **Too vague** - "Make it look good" isn't a success criterion
2. **Missing dimensions** - Design agents need exact specs
3. **No brand reference** - Don't assume agent remembers brand
4. **Unclear deliverables** - "Some variations" vs "3 color options"
5. **Forgetting platform constraints** - Character limits, file sizes

---

## Integration

**Receives from:** Questioning workflow (@~/.claude/skills/bof/workflows/questioning.md)

**Outputs to:** Agent spawning via Task tool

**Updates:** STATE.md when brief is created (tracks active tasks)

---
*Workflow: Brief Creation | BOF Framework*
