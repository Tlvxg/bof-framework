# Campaign Orchestration Workflow

## Overview

Campaign orchestration coordinates multiple agents to produce cohesive deliverables. Leader acts as the hub, creating briefs, managing handoffs, validating consistency, and delivering final output.

---

## The Orchestration Model

```
        User Request
             │
             ▼
         ┌───────┐
         │ LEADER│ ← Creates campaign brief
         └───┬───┘
             │
    ┌────────┼────────┬────────┬────────┐
    ▼        ▼        ▼        ▼        ▼
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│Design│ │ Copy │ │Market│ │Sales │ │Trust │
└───┬──┘ └───┬──┘ └───┬──┘ └───┬──┘ └───┬──┘
    │        │        │        │        │
    └────────┴────────┴────────┴────────┘
                     │
                     ▼ (Handoffs as needed)
                     │
             ┌───────┴───────┐
             │ Brand Validate│
             └───────┬───────┘
                     │
                     ▼
                ┌─────────┐
                │ DELIVER │
                └─────────┘
```

---

## Campaign Phases

### Phase 1: Campaign Briefing

**Leader responsibilities:**
1. Clarify campaign goals with user
2. Create campaign brief using @campaign-brief.md template
3. Identify which agents are needed
4. Define deliverables and assign to agents
5. Establish timeline

**Output:** Complete campaign brief in `.bof/campaigns/{name}/BRIEF.md`

**Brief creation checklist:**
- [ ] Objective is single, measurable sentence
- [ ] Audience is specific (not "everyone")
- [ ] Core message is clear
- [ ] All deliverables listed with agent assignments
- [ ] Timeline has specific dates
- [ ] Brand profile referenced

### Phase 2: Agent Delegation

**Delegation patterns by agent:**

| Agent | Typical Deliverables | Brief Focus |
|-------|---------------------|-------------|
| Design | Graphics, layouts, visual assets | Dimensions, style, brand colors |
| Copy | Headlines, body copy, CTAs | Framework, tone, length |
| Marketing | Platform posts, calendars | Platforms, frequency, hashtags |
| Sales | Emails, sequences, proposals | Audience, objections, timing |
| Trust | Testimonials, case studies | Which clients, what metrics |

**Delegation process:**
1. Read campaign brief
2. Extract agent-specific deliverables
3. Create agent-specific brief (subset of full brief)
4. Delegate to agent with clear deliverable list
5. Track assignment in campaign STATE

**Agent brief template:**
```markdown
# Agent Brief: [Agent Name]

## Campaign Context
**Campaign:** [Name]
**Your deliverables:**
- [Deliverable 1]
- [Deliverable 2]

## Reference
@campaign-brief.md (Sections X, Y)

## Deadline
[Date]
```

### Phase 3: Agent Execution

**Parallel execution where possible:**

```
Wave 1 (Parallel - no dependencies):
  - Copy Agent: Headlines, body copy
  - Trust Agent: Gather testimonials
  - Research (if needed): Market/competitor info

Wave 2 (Depends on Wave 1):
  - Design Agent: Create visuals (uses copy)
  - Sales Agent: Create emails (uses copy)

Wave 3 (Depends on Wave 2):
  - Marketing Agent: Assemble posts (uses design + copy)
```

**Handoff between waves:**
- Use @document-handoff.md patterns
- Store handoffs in `.bof/campaigns/{name}/handoffs/`
- Leader reviews handoffs before next wave

**Wave execution rules:**
1. Never run dependent agents in parallel (creates conflicts)
2. Always wait for Wave N to complete before starting Wave N+1
3. Leader reviews handoff quality between waves
4. Fix issues before proceeding

### Phase 4: Integration

**After all agents complete:**
1. Gather all deliverables
2. Check completeness against brief
3. Run cross-agent brand validation (@cross-agent-validation.md)
4. Address any inconsistencies
5. Create final deliverable package

**Integration checklist:**
- [ ] All brief deliverables accounted for
- [ ] Visual consistency verified
- [ ] Voice consistency verified
- [ ] Message consistency verified
- [ ] Handoffs properly documented

**Validation triggers:**
- Campaign has 3+ deliverables
- Campaign spans 3+ platforms
- Campaign involves 3+ agents
- Campaign will be published externally

### Phase 5: Delivery

**Prepare for handoff to user:**
1. Organize deliverables by type/platform
2. Include usage instructions
3. Note any constraints or dependencies
4. Archive campaign in milestones

**Delivery package structure:**
```
.bof/campaigns/{name}/
├── BRIEF.md
├── STATE.md
├── handoffs/
│   └── [agent handoff files]
├── deliverables/
│   ├── design/
│   │   └── [visual assets]
│   ├── copy/
│   │   └── [copy documents]
│   ├── marketing/
│   │   └── [platform content]
│   ├── sales/
│   │   └── [sales materials]
│   └── trust/
│       └── [proof materials]
└── DELIVERY.md (summary + instructions)
```

**DELIVERY.md template:**
```markdown
# Campaign Delivery: [Name]

## Summary
[One paragraph: what was delivered]

## Deliverables

### Design Assets
- [Asset 1]: [usage notes]
- [Asset 2]: [usage notes]

### Copy
- [Document 1]: [usage notes]

### Marketing Content
- [Platform posts]: [posting schedule]

### Sales Materials
- [Material 1]: [usage notes]

### Trust Elements
- [Testimonials/proof]: [usage notes]

## Next Steps
1. [What user should do next]
2. [Any follow-up needed]

## Notes
- [Any constraints or dependencies]
- [What to watch for]
```

---

## Campaign Types

### Type A: Product Launch

**Typical agents:** All five
**Wave structure:**
1. Copy + Trust (messaging + proof)
2. Design + Sales (visuals + outreach)
3. Marketing (coordinated posts)

**Key deliverables:**
- Launch announcement copy
- Hero section/landing page graphic
- Social media campaign (7-14 posts)
- Cold email sequence
- Case study or testimonials

**Timeline (typical):**
| Phase | Duration | Activities |
|-------|----------|------------|
| Briefing | Day 1 | Complete campaign brief |
| Wave 1 | Days 2-3 | Copy framework, gather proof |
| Wave 2 | Days 4-5 | Design assets, email sequence |
| Wave 3 | Days 6-7 | Assemble posts, schedule |
| Review | Day 8 | Cross-validation, fixes |
| Launch | Day 9 | Go live |

### Type B: Promotional Campaign

**Typical agents:** Copy, Design, Marketing
**Wave structure:**
1. Copy (offer messaging)
2. Design (promo graphics)
3. Marketing (platform posts)

**Key deliverables:**
- Promo copy with urgency
- Promotional graphics (multiple sizes)
- Social media posts with CTAs
- Email announcement

**Timeline (typical):**
| Phase | Duration | Activities |
|-------|----------|------------|
| Briefing | Day 1 | Brief with offer details |
| Wave 1 | Day 2 | Copy package |
| Wave 2 | Day 3 | Graphics |
| Wave 3 | Day 4 | Posts assembled |
| Launch | Day 5 | Campaign live |

### Type C: Content Series

**Typical agents:** Copy, Marketing, Design
**Wave structure:**
1. Copy (content outlines)
2. Design (series branding)
3. Marketing (scheduled posts)

**Key deliverables:**
- Content themes and outlines
- Series visual identity
- 4-8 weeks of scheduled content

**Timeline (typical):**
| Phase | Duration | Activities |
|-------|----------|------------|
| Briefing | Day 1 | Series concept, pillars |
| Wave 1 | Days 2-4 | All outlines drafted |
| Wave 2 | Days 5-6 | Visual templates |
| Wave 3 | Days 7-10 | Full calendar populated |
| Review | Day 11 | Consistency check |

### Type D: Sales Campaign

**Typical agents:** Sales, Copy, Trust
**Wave structure:**
1. Trust (gather proof)
2. Copy (messaging framework)
3. Sales (sequences + proposals)

**Key deliverables:**
- Cold email sequence
- Follow-up templates
- Proposal template
- Objection handling with proof

**Timeline (typical):**
| Phase | Duration | Activities |
|-------|----------|------------|
| Briefing | Day 1 | Audience, objections |
| Wave 1 | Days 2-3 | Testimonials gathered |
| Wave 2 | Days 4-5 | Messaging framework |
| Wave 3 | Days 6-7 | Full sequence + proposals |
| Review | Day 8 | Quality review |

---

## Orchestration Best Practices

### Do:
- Create complete brief BEFORE delegating
- Run agents in parallel where no dependencies exist
- Use handoff documents between agents
- Validate brand consistency before delivery
- Document decisions for future campaigns
- Track progress in campaign STATE.md

### Don't:
- Skip briefing phase (leads to rework)
- Run dependent agents in parallel (creates conflicts)
- Have agents communicate directly (loses context)
- Deliver without brand validation (inconsistency)
- Forget to archive (lose learnings)
- Over-engineer simple campaigns

---

## Campaign State Tracking

Track progress in `.bof/campaigns/{name}/STATE.md`:

```markdown
# Campaign State: [Name]

## Status: [Planning/Active/Review/Complete]

## Phase Progress
- [x] Briefing complete
- [x] Agents delegated
- [ ] Wave 1 complete
- [ ] Wave 2 complete
- [ ] Wave 3 complete
- [ ] Integration complete
- [ ] Delivered

## Agent Status
| Agent | Assigned | Status | Deliverables |
|-------|----------|--------|--------------|
| Copy | Yes | Complete | Headlines, body copy |
| Design | Yes | In progress | Hero graphic |
| Marketing | Yes | Pending | 7 posts |
| Sales | No | - | - |
| Trust | Yes | Complete | 3 testimonials |

## Handoffs
| From | To | File | Status |
|------|-----|------|--------|
| Copy | Design | HANDOFF-copy-design-headlines.md | Delivered |
| Design | Marketing | HANDOFF-design-marketing-graphics.md | Pending |

## Issues/Blockers
- [Any current issues]

## Next Action
[What happens next]

## Timeline
| Milestone | Target | Actual |
|-----------|--------|--------|
| Brief complete | [Date] | [Date] |
| Wave 1 done | [Date] | |
| Wave 2 done | [Date] | |
| Delivery | [Date] | |
```

---

## Quick Reference: Wave Dependencies

```
Typical dependency chains:

Copy → Design → Marketing
  └──→ Sales

Trust → Copy → Design
         └──→ Sales

Research → (all agents)

Independent pairs (can run parallel):
- Copy + Trust (Wave 1)
- Design + Sales (Wave 2)
- Research + any
```

---

## Milestone Triggers

Save campaign to MILESTONES.md when:
- Full campaign delivered and approved
- Major pivot or restart
- Campaign completed (successful or cancelled)

NOT when:
- Single agent completes
- Partial deliverables done
- Internal review cycles

---

## Related Workflows

| Workflow | Use For |
|----------|---------|
| @campaign-brief.md | Campaign brief creation |
| @document-handoff.md | Agent-to-agent handoffs |
| @cross-agent-validation.md | Consistency checking |
| @content-batching.md | Weekly content generation |
| @coordination.md | Multi-agent patterns |

---

*Workflow: Campaign Orchestration | BOF Framework*
