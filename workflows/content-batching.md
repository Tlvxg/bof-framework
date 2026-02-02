# Content Batching Workflow

## Overview

Content batching generates a week (or more) of content across multiple platforms in a single session. More efficient than creating content post-by-post.

---

## When to Use

- Weekly content planning sessions
- Content calendar population
- Client content packages
- Batch production for consistency
- Campaign content preparation

---

## The Batching Model

```
  Brand Profile + Content Pillars
              │
              ▼
      ┌───────────────┐
      │ Content Batch │
      │    Brief      │
      └───────┬───────┘
              │
    ┌─────────┼─────────┐
    ▼         ▼         ▼
┌───────┐ ┌───────┐ ┌───────┐
│ Copy  │ │Design │ │Market │
│ Agent │ │ Agent │ │ Agent │
└───┬───┘ └───┬───┘ └───┬───┘
    │         │         │
    └─────────┴─────────┘
              │
              ▼
      ┌───────────────┐
      │ Week's Content│
      │   Calendar    │
      └───────────────┘
```

---

## Content Batch Brief

Before generating content, create a batch brief:

```markdown
# Content Batch Brief

**Week of:** [Date range]
**Platforms:** [List platforms]
**Posts per platform:** [Number]

## Content Pillars This Week
1. [Pillar 1] - [X] posts
2. [Pillar 2] - [X] posts
3. [Pillar 3] - [X] posts
4. Promotional - [X] posts

## Key Messages
- [Message 1 to reinforce]
- [Message 2 to reinforce]

## Upcoming Events/Hooks
- [Event/holiday/launch to reference]

## Content Mix
- Educational: [X]%
- Engaging: [X]%
- Inspirational: [X]%
- Promotional: [X]%

## Brand Profile
@[path to active brand]
```

---

## Batching Process

### Step 1: Define the Week

**Input needed:**
- Target platforms (Instagram, LinkedIn, Twitter, etc.)
- Posts per platform per week
- Content pillars/themes
- Any specific topics or hooks

**Output:**
- Content batch brief
- Platform-post matrix

**Platform-Post Matrix:**

| Day | Instagram | LinkedIn | Twitter |
|-----|-----------|----------|---------|
| Mon | Educational | Thought leadership | Thread |
| Tue | Behind-scenes | - | Tips |
| Wed | Engaging | Article share | - |
| Thu | User content | - | Engagement |
| Fri | Promotional | Case study | Tips |
| Sat | Inspirational | - | - |
| Sun | - | - | - |

**Adapt matrix for:**
- Business type (B2B: heavier LinkedIn, lighter weekends)
- Resource availability (skip video if no production capacity)
- Audience behavior (when are they most active?)

### Step 2: Generate Content Themes

**For each post slot:**
1. Identify pillar (Educational, Engaging, Inspirational, Promotional)
2. Identify content type (Carousel, Feed post, Thread, Story)
3. Generate hook/angle (specific perspective on the topic)
4. Note platform constraints (character limits, dimensions)

**Theme sheet template:**

```markdown
## [Platform] Post [#] ([Day])

**Pillar:** [Educational/Engaging/Inspirational/Promotional]
**Type:** [Carousel/Feed/Thread/Story/Reel/Article]
**Hook:** [Specific angle or opening thought]
**Key point:** [Main takeaway]
**CTA:** [What action we want]
**Graphics needed:** [Yes/No - description if yes]
```

**Example:**
```markdown
## Instagram Post 1 (Monday)

**Pillar:** Educational
**Type:** Carousel
**Hook:** "3 pricing mistakes that cost you clients"
**Key point:** Anchor high, include options, justify value
**CTA:** Save this + comment which mistake you've made
**Graphics needed:** Yes - 5-slide carousel with pricing icons
```

### Step 3: Delegate to Agents

**Wave 1: Copy Agent**
- Generate all post copy at once
- Include variations where needed
- Follow @humanization-checklist.md
- Apply brand voice from profile

**Copy Agent batch request:**
```markdown
Generate copy for [X] posts across [platforms]:

1. [Platform] [Day]: [Hook] - [Type]
2. [Platform] [Day]: [Hook] - [Type]
[... continue for all posts]

Requirements:
- Follow brand voice @[brand path]
- Apply @copy-frameworks.md (PAS for educational, AIDA for promo)
- Check @ai-vocabulary-blacklist.md
- Include hashtags for Instagram/Twitter
- Include CTAs for each post
```

**Wave 2: Design Agent (if graphics needed)**
- Generate graphics specs/templates
- Use consistent visual style
- Match copy to visuals

**Design Agent batch request:**
```markdown
Create graphics for [X] posts:

1. [Platform] [Day]: [Description] - [Dimensions]
2. [Platform] [Day]: [Description] - [Dimensions]

Requirements:
- Follow brand profile @[brand path]
- Use @social-media-dimensions.md for specs
- Maintain visual consistency across batch
- Include text from Copy Agent handoff
```

**Wave 3: Marketing Agent**
- Assemble final posts
- Add hashtags
- Add posting notes
- Compile into calendar format

### Step 4: Populate Calendar

Use @content-calendar.md format for final output:

```markdown
## Week of [Date]

### Monday [Date]

#### Instagram
**Time:** 9:00 AM
**Type:** Carousel
**Copy:**
[Post text]

**Hashtags:** #hashtag1 #hashtag2 #hashtag3
**Graphics:** [Description or reference]
**Notes:** [Any posting notes]

#### LinkedIn
**Time:** 8:30 AM
**Type:** Text post
**Copy:**
[Post text]

**Notes:** [Any posting notes]

---

### Tuesday [Date]
[Continue pattern]
```

### Step 5: Review and Approve

**Batch review checklist:**
- [ ] All posts complete (no placeholders)
- [ ] Correct number of posts per platform
- [ ] Content mix achieved (40/25/20/15 or adjusted)
- [ ] No repeated messages
- [ ] Brand consistency verified
- [ ] Hashtags appropriate per platform
- [ ] CTAs included where needed
- [ ] Graphics briefed with correct dimensions
- [ ] Ready to post or schedule

---

## Batching by Platform

### Instagram Batch (5-7 posts/week)

**Content mix:**
- 2 educational (how-to, tips, tutorials)
- 2 engaging (questions, polls, behind-scenes)
- 1 inspirational (quotes, wins, transformations)
- 1-2 promotional (soft or hard sell)

**Generation order:**
1. Carousels (most complex - multiple slides)
2. Single image posts
3. Reels scripts (if included)
4. Stories (if included)

**Instagram-specific notes:**
- Carousels get highest engagement - prioritize
- First slide is hook - must stop the scroll
- Use @instagram-playbook.md for formulas
- Hashtags: 3-5 relevant, not 30 generic

### LinkedIn Batch (3-5 posts/week)

**Content mix:**
- 2 thought leadership (industry insights, opinions)
- 1 story/personal (lessons, experiences)
- 1 engagement/question (discussions, polls)
- 1 promotional or case study (business content)

**Generation order:**
1. Long-form posts (most substance)
2. Short engagement posts
3. Article shares with commentary

**LinkedIn-specific notes:**
- First line is everything (hooks in feed)
- Use line breaks for readability
- No hashtags in body - at end only
- Use @linkedin-playbook.md for formulas

### Twitter/X Batch (5-7 posts/week)

**Content mix:**
- 1-2 threads (in-depth value)
- 2-3 standalone tips (quick hits)
- 1-2 engagement/opinion (discussions)
- 1 promotional (product/service mention)

**Generation order:**
1. Threads (most complex - 7-10 tweets)
2. Standalone value tweets
3. Engagement tweets
4. Quick thoughts/opinions

**Twitter-specific notes:**
- Thread hook tweet must work standalone
- Number threads (1/7, 2/7, etc.)
- End threads with CTA
- Use @twitter-playbook.md for formulas

### Email Batch (1-2/week)

**Content mix:**
- 1 value email (tips, insights, education)
- 1 promotional or nurture email (optional)

**Generation order:**
1. Main value email (newsletter-style)
2. Secondary promotional (if included)

**Email-specific notes:**
- Subject line is 50% of success
- Preview text matters - don't waste it
- One CTA per email
- Use @email-playbook.md for sequences

---

## Efficiency Tips

### Batch in Theme Groups

Instead of generating platform-by-platform, batch by theme:

```
Theme: "Common Mistakes"
- Instagram carousel: 5 mistakes to avoid
- LinkedIn post: Deep dive on mistake #1
- Twitter thread: All 5 with examples
- Email: Full guide with solutions
```

Same research, same thinking, multiple outputs. Much faster.

### Template Your Formats

Create reusable structures you fill in:

**Carousel template:**
- Slide 1: Hook question
- Slides 2-5: Point with visual
- Slide 6: CTA to save/share

**Thread template:**
- Tweet 1: Hook + promise
- Tweets 2-7: Value points
- Tweet 8: Summary + CTA

**LinkedIn template:**
- Line 1: Hook (curiosity/bold statement)
- Lines 2-10: Story/lesson
- Last lines: Takeaway + engagement question

### Vary but Don't Reinvent

Each post should feel fresh but follow patterns:
- Same message, different angle
- Same pillar, different format
- Same CTA, different entry point

**Example variations for "pricing" theme:**
- Instagram: "3 pricing mistakes" carousel
- LinkedIn: "Why I raised my prices 40%" story
- Twitter: "Pricing tip:" thread
- Email: "Complete pricing guide"

All pricing-focused, all different feels.

### Time Blocks (Typical Batch Session)

| Phase | Time | Activity |
|-------|------|----------|
| Context loading | 10 min | Load brand, review past content |
| Planning grid | 15 min | Create platform-post matrix |
| Theme generation | 20 min | Generate all hooks/angles |
| Copy generation | 60-90 min | Write all post copy |
| Graphics briefing | 15 min | List all graphics needed |
| Review and polish | 15 min | Final consistency check |
| **Total** | **~2 hours** | Full week of content |

---

## Output Format

Final batch output structure:

```markdown
# Content Batch: Week of [Date]

## Summary
- Instagram: [X] posts ready
- LinkedIn: [X] posts ready
- Twitter: [X] posts ready
- Email: [X] emails ready

## Content Mix
- Educational: [X] posts ([Y]%)
- Engaging: [X] posts ([Y]%)
- Inspirational: [X] posts ([Y]%)
- Promotional: [X] posts ([Y]%)

## Content Calendar
[Full calendar with all posts by day]

## Graphics Needed
| # | Platform | Description | Dimensions |
|---|----------|-------------|------------|
| 1 | Instagram | Carousel: pricing mistakes | 1080x1350 |
| 2 | LinkedIn | Quote card | 1200x628 |
[... continue]

## Notes for Posting
- Best times per platform
- Any special timing (events, launches)
- Hashtag sets by topic
```

---

## Integration with Campaign Orchestration

Content batching can be:
- **Standalone:** Regular weekly content (not campaign-specific)
- **Part of campaign:** Campaign-specific content batch

### When Part of Campaign

If batching content for a specific campaign:
1. Reference campaign brief for messaging
2. Align with campaign timeline
3. Include campaign-specific CTAs
4. Coordinate with other campaign deliverables
5. Use campaign handoff patterns

**Campaign content batch additions:**
```markdown
## Campaign Context
**Campaign:** [Name]
**Brief:** @[path to campaign brief]
**This batch covers:** [Dates within campaign]
**Campaign CTAs to use:** [List]
**Key messages from brief:** [List]
```

### Standalone Weekly Batching

For regular content cadence (not campaign):
1. Focus on content pillars and mix ratios
2. Include evergreen and timely content
3. Maintain consistent posting schedule
4. Save milestone monthly (not weekly)

---

## Quality Checklist

Before finalizing the week's content:

**Content Quality:**
- [ ] All posts within character limits
- [ ] No AI vocabulary detected (ran @ai-vocabulary-blacklist.md check)
- [ ] Brand voice consistent throughout
- [ ] Content mix ratios appropriate
- [ ] All CTAs clear and varied
- [ ] Posting times aligned with audience

**Technical Quality:**
- [ ] Graphics briefed with correct dimensions
- [ ] Hashtags platform-appropriate
- [ ] Links working (if included)
- [ ] No content conflicts or repetition

**Strategic Quality:**
- [ ] Week supports overall marketing goals
- [ ] Content pillars represented
- [ ] Variety maintained (not all same type)
- [ ] Timely hooks included where relevant

---

## Common Mistakes to Avoid

| Mistake | Why It Fails | Instead Do |
|---------|--------------|------------|
| Same copy across platforms | Each platform has different norms | Adapt voice and format per platform |
| All promotional | Audience tunes out | Follow 40/25/20/15 mix |
| No CTAs | Passive content doesn't convert | Every post has an action |
| Generic hashtags | Get lost in noise | Use specific, relevant tags |
| Posting at random times | Miss peak engagement | Post when audience is active |
| Skipping review | Errors go live | Always final check |

---

## Related Workflows

| Workflow | Use For |
|----------|---------|
| @content-calendar.md | Calendar structure and format |
| @campaign-orchestration.md | Campaigns involving content batches |
| @coordination.md | Multi-agent coordination patterns |
| @document-handoff.md | Handoffs between agents |

---

*Workflow: Content Batching | BOF Framework*
