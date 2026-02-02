# Campaign Brief Template

## Overview

A campaign brief is the central document that coordinates multiple agents working on a unified campaign. Leader creates this brief, then delegates portions to appropriate agents.

## When to Use

- Product launches
- Promotional campaigns
- Content series
- Brand awareness pushes
- Sales campaigns
- Any multi-deliverable project

## Campaign Brief Structure

### Section 1: Campaign Overview

```markdown
## Campaign Overview

**Campaign Name:** [Name for internal reference]
**Campaign Type:** [Launch / Promotion / Series / Awareness / Sales]
**Duration:** [Start date] to [End date]
**Status:** [Planning / Active / Complete]

### Objective
[One clear sentence: What does this campaign need to achieve?]

### Success Metrics
- Primary: [Main KPI - e.g., 500 new signups, 10 sales calls booked]
- Secondary: [Supporting metric - e.g., 50% email open rate]
- Tertiary: [Awareness metric - e.g., 10K impressions]

### Background
[2-3 sentences: Why this campaign now? What prompted it?]
```

### Section 2: Audience

```markdown
## Target Audience

### Primary Audience
- **Who:** [Specific description - not "everyone"]
- **Pain point:** [What problem do they have?]
- **Desired outcome:** [What do they want to achieve?]
- **Where they are:** [Platforms, communities, channels]

### Audience Awareness Level
- [ ] Unaware (Don't know they have a problem)
- [ ] Problem Aware (Know problem, not solutions)
- [ ] Solution Aware (Know solutions exist)
- [ ] Product Aware (Know your product)
- [ ] Most Aware (Ready to buy)

### Objections to Address
1. [Common objection 1]
2. [Common objection 2]
3. [Common objection 3]
```

### Section 3: Campaign Message

```markdown
## Campaign Message

### Core Message
[One sentence that captures the campaign's central promise]

### Supporting Points
1. [Key benefit/proof point 1]
2. [Key benefit/proof point 2]
3. [Key benefit/proof point 3]

### Tone for This Campaign
[How should this campaign feel? e.g., Urgent but not pushy, Excited but professional]

### Key Phrases to Use
- [Phrase 1]
- [Phrase 2]
- [Phrase 3]

### Phrases to Avoid
- [Don't say this]
- [Or this]
```

### Section 4: Deliverables

```markdown
## Deliverables

### Required Deliverables

| # | Deliverable | Agent | Priority | Status |
|---|-------------|-------|----------|--------|
| 1 | [e.g., Landing page hero section] | Design | High | Pending |
| 2 | [e.g., Email sequence (5 emails)] | Marketing | High | Pending |
| 3 | [e.g., Instagram carousel] | Marketing | Medium | Pending |
| 4 | [e.g., Cold email for outreach] | Sales | Medium | Pending |
| 5 | [e.g., Testimonial request to 3 clients] | Trust | Low | Pending |

### Deliverable Specifications

#### Deliverable 1: [Name]
- **Agent:** [Design/Copywriting/Marketing/Sales/Trust]
- **Format:** [Specific format - e.g., HTML/CSS, 5-email sequence]
- **Specs:** [Dimensions, word count, platform requirements]
- **Key elements:** [Must include these]
- **Deadline:** [When needed]

#### Deliverable 2: [Name]
[Same structure]

[Repeat for each deliverable]
```

### Section 5: Brand Constraints

```markdown
## Brand Constraints

### Brand Profile Reference
@[path to active brand profile]

### Campaign-Specific Variations
- **Color emphasis:** [If campaign emphasizes certain brand colors]
- **Voice adjustment:** [If campaign tone differs from default]
- **Visual style:** [Any campaign-specific visual direction]

### Must Include
- [ ] Logo usage
- [ ] Brand colors
- [ ] Specific tagline
- [ ] Legal disclaimers (if applicable)

### Must Avoid
- [Anything off-brand for this campaign]
```

### Section 6: Timeline

```markdown
## Timeline

| Phase | Dates | Activities |
|-------|-------|------------|
| Planning | [Date range] | Brief finalized, assets gathered |
| Creation | [Date range] | Deliverables produced |
| Review | [Date range] | Quality check, brand validation |
| Launch | [Date] | Campaign goes live |
| Active | [Date range] | Monitor, adjust, engage |
| Wrap-up | [Date] | Results, learnings documented |

### Key Deadlines
- **Brief approval:** [Date]
- **Draft deliverables:** [Date]
- **Final deliverables:** [Date]
- **Launch:** [Date]
```

### Section 7: Assets & Resources

```markdown
## Assets & Resources

### Existing Assets to Use
- [Link/path to existing asset 1]
- [Link/path to existing asset 2]

### Assets to Create
- [Asset 1 - which deliverable needs it]
- [Asset 2 - which deliverable needs it]

### Reference Materials
- [Competitor example]
- [Inspiration piece]
- [Previous successful campaign]

### Research Available
- [Market research doc]
- [Competitor analysis]
- [Customer interviews]
```

### Section 8: Handoff Notes

```markdown
## Agent Handoff Notes

### For Design Agent
[Specific guidance for design work on this campaign]
- Visual direction: [Description]
- Component types needed: [List]
- Priority deliverable: [Which design piece first]

### For Copywriting Agent
[Specific guidance for copy work on this campaign]
- Voice adjustments: [Any campaign-specific tone shifts]
- Key messaging: [Core points to hit]
- Copy types needed: [Headlines, body, CTAs]

### For Marketing Agent
[Specific guidance for platform content]
- Platforms: [Which platforms for this campaign]
- Content types: [Carousel, feed, stories, email]
- Posting cadence: [Frequency during campaign]

### For Sales Agent
[Specific guidance for sales materials]
- Outreach context: [What sales is selling in this campaign]
- Personalization angle: [Campaign-relevant hooks]
- Proposal needs: [If applicable]

### For Trust Agent
[Specific guidance for credibility building]
- Testimonial needs: [Clients to request from]
- Case study opportunities: [Recent wins to document]
- Social proof placement: [Where proof is needed]
```

---

## Quick Campaign Brief (Minimal Version)

For simpler campaigns, use this abbreviated format:

```markdown
# Quick Campaign Brief

**Name:** [Campaign name]
**Goal:** [One sentence]
**Audience:** [Who]
**Core message:** [One sentence]
**Deliverables:**
1. [Deliverable] -> [Agent]
2. [Deliverable] -> [Agent]
3. [Deliverable] -> [Agent]
**Timeline:** [Key dates]
**Brand:** @[brand profile path]
```

---

## Campaign Brief Checklist

Before delegating to agents:

- [ ] Campaign objective is clear and measurable
- [ ] Target audience is specific (not "everyone")
- [ ] Core message is one sentence
- [ ] All deliverables are listed with specs
- [ ] Each deliverable has assigned agent
- [ ] Brand profile is referenced
- [ ] Timeline has specific dates
- [ ] Success metrics are defined

---

## Integration with Orchestration

Campaign briefs are the input to orchestration workflows:

1. **Leader creates brief** - Validates completeness using checklist
2. **Leader delegates deliverables** - Creates agent-specific task briefs
3. **Agents reference brief** - Ensures all output aligns with campaign goals
4. **Brand validation** - Checks all output against brief constraints
5. **Milestone save** - Archives completed campaign with results

### Agent Delegation Flow

```
Campaign Brief (this doc)
    |
    +-> Design Agent: Visual deliverables
    |   - Receives: brand profile, visual specs, design handoff notes
    |   - Returns: HTML/CSS assets
    |
    +-> Copywriting Agent: Copy deliverables
    |   - Receives: brand voice, messaging, copy handoff notes
    |   - Returns: Headlines, body copy, CTAs
    |
    +-> Marketing Agent: Platform content
    |   - Receives: copy, specs, marketing handoff notes
    |   - Returns: Platform-native posts, emails
    |
    +-> Sales Agent: Outreach materials
    |   - Receives: messaging, audience, sales handoff notes
    |   - Returns: Cold emails, sequences, proposals
    |
    +-> Trust Agent: Credibility content
        - Receives: client list, proof needs, trust handoff notes
        - Returns: Testimonial requests, case studies
```

### Campaign States

| Status | Meaning |
|--------|---------|
| Planning | Brief being created, not yet delegated |
| Active | Deliverables being produced by agents |
| Review | All deliverables complete, under quality check |
| Live | Campaign launched, in market |
| Complete | Campaign ended, results documented |

---

*Template: Campaign Brief | BOF Framework*
