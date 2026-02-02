# Document-Based Handoff Workflow

## Overview

Agents communicate through documents, not direct calls. This enables:
- Clear context for each agent
- Resumability (pick up where you left off)
- Auditability (trail of what was created)
- Fresh context (each agent starts clean)

## The Handoff Principle

**What is a handoff?**
When one agent's output becomes another agent's input.

**Examples:**
- Copywriting Agent creates headlines -> Marketing Agent uses in posts
- Design Agent creates graphics specs -> Marketing Agent includes in content
- Sales Agent creates email template -> Marketing Agent adapts for campaign
- Trust Agent collects testimonials -> Design Agent creates testimonial cards

## Handoff Document Format

Every handoff uses this standard structure:

```markdown
# Handoff: [Source Agent] -> [Destination Agent]

## Context
**Campaign:** [Campaign name or task reference]
**Source:** [Which agent created this]
**Created:** [Timestamp]

## Deliverable
[The actual content being handed off]

## Usage Notes
[How the receiving agent should use this]

## Constraints
[Any limitations or requirements]

## Related Files
- @[path to related deliverable]
- @[path to brand profile]
```

## Agent-Specific Handoff Formats

### From Design Agent

**Handoff: Design -> Marketing**
```markdown
# Handoff: Design -> Marketing

## Context
**Campaign:** [Campaign name]
**Source:** Design Agent
**Created:** [Timestamp]

## Deliverable: [Asset Name]

**Type:** [Hero section / Banner / Card / etc.]
**Dimensions:** [Width x Height]
**Format:** [HTML/CSS / Specs for Canva]

### Visual Asset
[HTML/CSS code or Canva spec]

### Text Placeholders
| Placeholder | Content Type | Max Length |
|-------------|--------------|------------|
| {{headline}} | Headline | 60 chars |
| {{subhead}} | Subheadline | 120 chars |
| {{cta}} | Button text | 20 chars |

## Usage Notes
- Fill placeholders with platform-appropriate copy
- Maintain aspect ratio for each platform
- CTA color is brand primary

## Constraints
- Do not modify layout structure
- Keep text within placeholder bounds
- Refer to brand profile for color adjustments
```

**Handoff: Design -> Sales**
```markdown
# Handoff: Design -> Sales

## Context
**Campaign:** [Campaign name]
**Source:** Design Agent

## Deliverable: [Asset Name]

**Type:** [Proposal header / Email signature / etc.]

### Visual Asset
[HTML/CSS or specifications]

## Usage Notes
- Use in proposals and formal communications
- Swap [CLIENT NAME] placeholder
- Adjust pricing section as needed

## Constraints
- Keep layout for consistent brand appearance
- Logo must remain in specified position
```

**Handoff: Design -> Trust**
```markdown
# Handoff: Design -> Trust

## Context
**Campaign:** [Campaign name]
**Source:** Design Agent

## Deliverable: [Asset Name]

**Type:** [Testimonial card / Logo bar / Trust badge section]

### Visual Asset
[HTML/CSS for testimonial display or logo bar]

### Component Specs
| Element | Style | Dimensions |
|---------|-------|------------|
| Photo placeholder | Circle | 64x64px |
| Quote container | Card | 400px max-width |
| Attribution | Text | Below quote |

## Usage Notes
- Insert testimonial content from Trust Agent
- Maintain consistent styling across all testimonial cards
- Use grayscale logos with hover color effect

## Constraints
- Photo testimonials get priority display
- Keep attribution format consistent
- Follow permission levels from Trust Agent
```

### From Copywriting Agent

**Handoff: Copy -> Marketing**
```markdown
# Handoff: Copy -> Marketing

## Context
**Campaign:** [Campaign name]
**Source:** Copywriting Agent

## Deliverable: [Content Type]

### Copy Package

#### Headlines (Pick 1-3)
1. [Headline option 1]
2. [Headline option 2]
3. [Headline option 3]

#### Body Copy
[Main copy text]

#### CTAs
- Primary: [CTA 1]
- Secondary: [CTA 2]

### Validation
- [ ] AI vocabulary blacklist passed
- [ ] Humanization checklist passed
- [ ] Brand voice aligned

## Usage Notes
- Headlines are interchangeable - test different options
- Body copy can be shortened for Twitter/SMS
- CTAs match the campaign's action goal

## Constraints
- Do not add words from AI blacklist
- Maintain tone across platforms
- Keep CTA consistent
```

**Handoff: Copy -> Design**
```markdown
# Handoff: Copy -> Design

## Context
**Campaign:** [Campaign name]
**Source:** Copywriting Agent

## Deliverable: Text for Visual Asset

### Copy Elements

| Element | Content | Character Count |
|---------|---------|-----------------|
| Headline | [Text] | [Count] |
| Subhead | [Text] | [Count] |
| Body | [Text] | [Count] |
| CTA | [Text] | [Count] |

### Hierarchy
1. Headline (largest/most prominent)
2. Subhead (supporting)
3. Body (readable)
4. CTA (action-oriented)

## Usage Notes
- Headline should be visually dominant
- Body text needs adequate line height for readability
- CTA should contrast with background

## Constraints
- Text must remain as provided (no rewording)
- Character counts are maximums
```

**Handoff: Copy -> Sales**
```markdown
# Handoff: Copy -> Sales

## Context
**Campaign:** [Campaign name]
**Source:** Copywriting Agent

## Deliverable: Sales Copy Support

### Long-Form Content

#### Value Proposition
[Extended value proposition text]

#### Key Messages
1. [Message 1 - ties to specific pain point]
2. [Message 2 - ties to specific benefit]
3. [Message 3 - ties to differentiation]

#### Proof Points
- [Statistic or claim 1]
- [Statistic or claim 2]

### Validation
- [ ] AI vocabulary blacklist passed
- [ ] Humanization checklist passed
- [ ] Brand voice aligned

## Usage Notes
- Adapt messaging intensity for sales context (more direct)
- Value proposition can anchor proposals
- Key messages can structure email sequences

## Constraints
- Maintain factual accuracy of proof points
- Keep brand voice even in sales context
- Verify stats before using in sales materials
```

### From Marketing Agent

**Handoff: Marketing -> Design**
```markdown
# Handoff: Marketing -> Design

## Context
**Campaign:** [Campaign name]
**Source:** Marketing Agent

## Request: Graphics for Platform Content

### Needed Assets

| Platform | Type | Dimensions | Description |
|----------|------|------------|-------------|
| Instagram | Feed | 1080x1080 | [Brief description] |
| LinkedIn | Post | 1200x628 | [Brief description] |
| Twitter | Image | 1200x675 | [Brief description] |

### Content Context
[What the post is about - helps Design Agent understand visual needs]

### Text to Include
- Headline: [Text]
- Stats/numbers: [Text]
- CTA: [Text]

## Usage Notes
- Match campaign visual style
- These accompany the posts in content calendar

## Constraints
- Must work in both light and dark mode feeds
- Text must be readable at thumbnail size
```

**Handoff: Marketing -> Copy**
```markdown
# Handoff: Marketing -> Copy

## Context
**Campaign:** [Campaign name]
**Source:** Marketing Agent

## Request: Extended Copy

### Needed
[What type of copy - e.g., longer email body, landing page section]

### Current Copy
[What exists now that needs expansion]

### Platform Context
[Where this will be used]

### Length Requirements
- Min: [X] words
- Max: [Y] words

## Usage Notes
- Expand while maintaining same voice
- Include proof points from campaign brief

## Constraints
- Must pass humanization checklist
- Follow brand voice profile
```

**Handoff: Marketing -> Trust**
```markdown
# Handoff: Marketing -> Trust

## Context
**Campaign:** [Campaign name]
**Source:** Marketing Agent

## Request: Social Proof for Content

### Needed
- Testimonials for [specific content theme]
- Case study snippets for [platform]
- Client logos for [use case]

### Platform Context
| Platform | Proof Type Needed | Format |
|----------|-------------------|--------|
| Instagram | Short quote | <100 chars |
| LinkedIn | Mini case study | 2-3 sentences |
| Email | Full testimonial | Paragraph |

## Usage Notes
- Match proof to content topic
- Prioritize proof with metrics
- Need permission for each platform

## Constraints
- Verify permission covers social media use
- Match credibility level to audience
```

### From Sales Agent

**Handoff: Sales -> Marketing**
```markdown
# Handoff: Sales -> Marketing

## Context
**Campaign:** [Campaign name]
**Source:** Sales Agent

## Deliverable: Sales Messaging

### Cold Email Approach
**Type:** [Observation/Problem/Trigger/Mutual/Breakup]
**Key angle:** [What makes this approach work]

### Best Performing Elements
- Subject line: [Text]
- Opening hook: [Text]
- Value proposition: [Text]
- CTA: [Text]

## Usage Notes
- Adapt messaging for organic social (less direct)
- The angle can inform content marketing
- Use objections as content topics

## Constraints
- Don't use identical subject lines (spam)
- Soften sales language for social platforms
```

**Handoff: Sales -> Trust**
```markdown
# Handoff: Sales -> Trust

## Context
**Campaign:** [Campaign name]
**Source:** Sales Agent

## Request: Social Proof for Sales Materials

### Needed
- Testimonials addressing [specific objection]
- Case study for [industry/use case]
- Logos from [company type]

### Where It Will Be Used
- Proposals (formal)
- Cold emails (brief reference)
- Follow-up sequences (proof points)

## Usage Notes
- Sales materials need brief, punchy quotes
- Full case study for proposals
- Just stats/numbers for emails

## Constraints
- Must have permission for each use
- Check credibility layer status
```

**Handoff: Sales -> Copy**
```markdown
# Handoff: Sales -> Copy

## Context
**Campaign:** [Campaign name]
**Source:** Sales Agent

## Request: Extended Sales Copy

### Needed
[What type - proposal narrative, email course, sales page section]

### Current Sales Angle
[The approach being used]

### Target Audience
- Role: [Job title/decision maker]
- Industry: [Vertical]
- Pain points: [Known challenges]

### Length Requirements
- Min: [X] words
- Max: [Y] words

## Usage Notes
- Maintain sales directness while using frameworks
- Apply PAS/AIDA/BAB as appropriate
- Include social proof integration points

## Constraints
- Must pass humanization checklist
- Align with overall sales sequence
- Keep CTA consistent with sales funnel stage
```

### From Trust Agent

**Handoff: Trust -> Design**
```markdown
# Handoff: Trust -> Design

## Context
**Campaign:** [Campaign name]
**Source:** Trust Agent

## Deliverable: Social Proof Content

### Testimonials Ready for Display

#### Testimonial 1
**Quote:** "[Full testimonial text]"
**Attribution:** [Name], [Title], [Company]
**Photo:** [Available/Not available]
**Permission:** Website, Social, Advertising

#### Testimonial 2
[Same format]

### Logo Bar Content
| Company | Logo Available | Permission |
|---------|----------------|------------|
| [Company 1] | Yes | Website only |
| [Company 2] | Yes | Full use |

## Usage Notes
- Use testimonial card style from social-proof-templates.md
- Highlight the metric/result in each quote
- Logo bar should be grayscale with hover color

## Constraints
- Only use where permission allows
- Keep attribution format consistent
- Photo testimonials get priority
```

**Handoff: Trust -> Sales**
```markdown
# Handoff: Trust -> Sales

## Context
**Campaign:** [Campaign name]
**Source:** Trust Agent

## Deliverable: Proof Points for Sales

### Objection-Specific Proof

**"Too expensive" -> Counter with:**
- "[Testimonial about ROI]" - [Name, Company]
- Case study: [Company] saw [X%] increase in [metric]

**"Not sure it works for my industry" -> Counter with:**
- [Industry] case study available
- Testimonial from [similar company]

### Quick Stats for Emails
- [X]% improvement in [metric] ([Client])
- [Y] clients served in [industry]
- [Z] average ROI reported

## Usage Notes
- Use in follow-up sequences to address objections
- Reference case studies in proposals
- Stats work as subject line hooks

## Constraints
- Verify stats are current
- Only use approved testimonials
```

**Handoff: Trust -> Marketing**
```markdown
# Handoff: Trust -> Marketing

## Context
**Campaign:** [Campaign name]
**Source:** Trust Agent

## Deliverable: Social Proof for Content

### Platform-Ready Testimonials

#### Short-Form (Instagram/Twitter)
| Quote (under 100 chars) | Attribution |
|-------------------------|-------------|
| "[Short quote 1]" | [Name, Company] |
| "[Short quote 2]" | [Name, Company] |

#### Medium-Form (LinkedIn)
**Quote:** "[2-3 sentence testimonial]"
**Attribution:** [Name, Title, Company]
**Context:** [What they were using/buying]

#### Long-Form (Email/Blog)
[Full testimonial paragraph with story arc]

### Case Study Snippets
**Headline:** [Transformation in one line]
**Stats:** [Key metric before] -> [Key metric after]
**Timeline:** [Duration]

## Usage Notes
- Match format to platform requirements
- Always include attribution
- Metrics strengthen any format

## Constraints
- Verify permission covers each platform
- Don't edit quotes without client approval
- Match credibility level to audience sophistication
```

### From Research Team

**Handoff: Research -> Leader**
```markdown
# Handoff: Research -> Leader

## Context
**Campaign:** [Campaign name]
**Source:** Research Team

## Deliverable: Research Summary

### Key Findings
1. [Finding 1]
2. [Finding 2]
3. [Finding 3]

### Recommended Actions
- [Action 1] -> [Which agent should do this]
- [Action 2] -> [Which agent should do this]

### Data for Other Agents
- **For Marketing:** [Relevant platform insights]
- **For Copy:** [Messaging angles, competitor language]
- **For Sales:** [Objections, pricing insights]
- **For Trust:** [Industry credibility standards, proof types that resonate]

### Full Reports
- @[path to full research report]

## Usage Notes
- Key findings should inform campaign brief
- Distribute relevant sections to appropriate agents
- Reference full reports if agents need deeper context

## Constraints
- Research is point-in-time (dated)
- Verify competitor info before publishing
```

**Handoff: Research -> Marketing**
```markdown
# Handoff: Research -> Marketing

## Context
**Campaign:** [Campaign name]
**Source:** Research Team

## Deliverable: Market Intelligence

### Platform Insights
| Platform | Audience Behavior | Best Content Types |
|----------|-------------------|-------------------|
| [Platform 1] | [Insight] | [Types] |
| [Platform 2] | [Insight] | [Types] |

### Competitor Content Analysis
| Competitor | Content Strategy | What Works | Gaps |
|------------|------------------|------------|------|
| [Competitor 1] | [Approach] | [Successes] | [Missing] |
| [Competitor 2] | [Approach] | [Successes] | [Missing] |

### Trending Topics
- [Topic 1] - [Why it's relevant]
- [Topic 2] - [Why it's relevant]

## Usage Notes
- Use platform insights to inform content calendar
- Competitor gaps = content opportunities
- Trending topics for timely content

## Constraints
- Trends have short shelf life
- Verify current relevance before using
```

**Handoff: Research -> Sales**
```markdown
# Handoff: Research -> Sales

## Context
**Campaign:** [Campaign name]
**Source:** Research Team

## Deliverable: Sales Intelligence

### Common Objections Found
| Objection | Frequency | Source |
|-----------|-----------|--------|
| [Objection 1] | [How often] | [Where found] |
| [Objection 2] | [How often] | [Where found] |

### Pricing Intelligence
| Competitor | Pricing Model | Price Points |
|------------|---------------|--------------|
| [Competitor 1] | [Model] | [Range] |
| [Competitor 2] | [Model] | [Range] |

### Decision-Maker Insights
- Title patterns: [Common titles]
- Pain points: [What they care about]
- Buying triggers: [What prompts action]

## Usage Notes
- Use objections to prepare responses
- Pricing context for proposal positioning
- Decision-maker insights for personalization

## Constraints
- Pricing may be outdated
- Verify before quoting in proposals
```

## Handoff File Naming

Standard naming convention:

```
HANDOFF-{source}-{destination}-{brief-description}.md
```

Examples:
- `HANDOFF-design-marketing-hero-graphics.md`
- `HANDOFF-copy-design-headline-package.md`
- `HANDOFF-trust-sales-testimonials.md`

## Handoff Storage

Store handoffs in campaign directory:

```
.bof/campaigns/
└── {campaign-name}/
    ├── BRIEF.md
    ├── handoffs/
    │   ├── HANDOFF-copy-design-headlines.md
    │   ├── HANDOFF-design-marketing-graphics.md
    │   └── HANDOFF-trust-sales-proof.md
    └── deliverables/
        ├── instagram-posts.md
        ├── email-sequence.md
        └── proposal-template.md
```

## Handoff Workflow

1. **Source agent completes work** -> Creates handoff document
2. **Leader reviews handoff** -> Validates completeness
3. **Leader delegates to destination agent** -> References handoff in brief
4. **Destination agent reads handoff** -> Understands context and constraints
5. **Destination agent creates output** -> Uses handoff as input
6. **Output validated** -> Checked against handoff constraints

## Handoff Matrix

Quick reference for common handoff combinations:

| Source | Destination | Common Use Case |
|--------|-------------|-----------------|
| Copy -> Design | Text for visual assets |
| Copy -> Marketing | Headlines/CTAs for posts |
| Copy -> Sales | Value props for outreach |
| Design -> Marketing | Graphics for content |
| Design -> Sales | Proposal visuals |
| Design -> Trust | Testimonial card templates |
| Marketing -> Design | Graphics requests |
| Marketing -> Copy | Extended copy needs |
| Marketing -> Trust | Social proof requests |
| Sales -> Marketing | Messaging for content |
| Sales -> Trust | Proof for objections |
| Sales -> Copy | Extended sales copy |
| Trust -> Design | Testimonials for display |
| Trust -> Sales | Proof for proposals |
| Trust -> Marketing | Social proof for content |
| Research -> Leader | Research summary |
| Research -> Marketing | Market intelligence |
| Research -> Sales | Sales intelligence |

## When NOT to Use Handoffs

- Single-agent tasks (no coordination needed)
- Simple requests (Leader can include all context in brief)
- Immediate feedback loops (agent needs clarification, not handoff)

## Handoff Validation Checklist

Before considering a handoff complete:

- [ ] Context section is complete (campaign, source, timestamp)
- [ ] Deliverable is clearly defined
- [ ] Usage notes explain how to use the content
- [ ] Constraints are explicit (what not to do)
- [ ] Related files are referenced
- [ ] File follows naming convention
- [ ] Stored in correct campaign location

---
*Workflow: Document Handoff | BOF Framework*
