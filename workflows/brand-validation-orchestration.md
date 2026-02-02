# Cross-Agent Brand Validation Workflow

## Overview

When multiple agents create deliverables for a campaign, brand consistency can drift. This workflow provides systematic validation across all agent outputs before final delivery.

## When to Use

- Before delivering multi-agent campaign
- Before publishing coordinated content
- When reviewing batch content
- Before client handoff
- Periodically during long campaigns

## The Validation Problem

**Single-agent consistency:** Each agent validates against brand
**Multi-agent consistency:** Agents may interpret brand differently

**Examples of drift:**
- Design Agent uses dark theme, Marketing Agent specs light backgrounds
- Copy Agent uses formal voice, Marketing Agent uses casual
- Sales Agent uses specific value prop, Trust Agent testimonials contradict it
- Different agents use different headline styles

## Validation Levels

### Level 1: Individual Agent Validation (Always)
Each agent validates their own output before handoff.
- Design: design-validation.md checklist
- Copy: humanization-checklist.md + blacklist
- Marketing: platform specs + brand voice
- Sales: delete-trigger-prevention.md
- Trust: permission verification

### Level 2: Cross-Agent Validation (Multi-Agent Campaigns)
Leader validates consistency ACROSS all agent outputs.
- Visual consistency (colors, fonts, styling)
- Voice consistency (tone, formality, personality)
- Message consistency (value prop, claims, proof points)
- Format consistency (naming, structure, quality)

### Level 3: Campaign Validation (Full Campaigns)
Full campaign review before delivery.
- All deliverables against brief
- Internal consistency (deliverables reference each other correctly)
- External consistency (deliverables match brand profile)

## Cross-Agent Validation Checklist

### Visual Consistency

| Check | Design | Marketing | Sales | Trust | Status |
|-------|--------|-----------|-------|-------|--------|
| Primary color correct | [ ] | [ ] | [ ] | [ ] | |
| Background colors aligned | [ ] | [ ] | [ ] | [ ] | |
| Font families match | [ ] | [ ] | [ ] | [ ] | |
| Logo usage correct | [ ] | [ ] | [ ] | [ ] | |
| Image style consistent | [ ] | [ ] | [ ] | [ ] | |
| Dark/light mode aligned | [ ] | [ ] | [ ] | [ ] | |

### Voice Consistency

| Check | Copy | Marketing | Sales | Trust | Status |
|-------|------|-----------|-------|-------|--------|
| Formality level aligned | [ ] | [ ] | [ ] | [ ] | |
| Tone matches brand | [ ] | [ ] | [ ] | [ ] | |
| No AI vocabulary | [ ] | [ ] | [ ] | [ ] | |
| Consistent personality | [ ] | [ ] | [ ] | [ ] | |
| CTAs use same voice | [ ] | [ ] | [ ] | [ ] | |

### Message Consistency

| Check | All Agents | Status |
|-------|------------|--------|
| Core value prop identical | [ ] | |
| Claims are supportable | [ ] | |
| Proof points don't contradict | [ ] | |
| Pricing/offers consistent | [ ] | |
| Call-to-actions aligned | [ ] | |
| Target audience consistent | [ ] | |

### Format Consistency

| Check | All Agents | Status |
|-------|------------|--------|
| File naming follows convention | [ ] | |
| Deliverable quality uniform | [ ] | |
| Completeness (no placeholders) | [ ] | |
| Documentation present | [ ] | |

## Validation Process

### Step 1: Gather All Deliverables

```markdown
## Campaign Deliverables for Validation

**Campaign:** [Name]
**Brand Profile:** @[path to brand]

### From Design Agent
- [ ] [Deliverable 1]
- [ ] [Deliverable 2]

### From Copywriting Agent
- [ ] [Deliverable 1]
- [ ] [Deliverable 2]

### From Marketing Agent
- [ ] [Deliverable 1]
- [ ] [Deliverable 2]

### From Sales Agent
- [ ] [Deliverable 1]
- [ ] [Deliverable 2]

### From Trust Agent
- [ ] [Deliverable 1]
- [ ] [Deliverable 2]
```

### Step 2: Visual Consistency Check

1. Open all visual deliverables side by side
2. Check: Do all colors come from brand palette?
3. Check: Are fonts consistent (same family, similar sizing approach)?
4. Check: Is imagery style consistent (photo style, illustration style)?
5. Check: Are spacing/margins similar in feel?
6. Note discrepancies: [List them]

### Step 3: Voice Consistency Check

1. Read all copy/text deliverables in sequence
2. Check: Does it sound like the same brand throughout?
3. Check: Is formality level consistent?
4. Check: Are there jarring tone shifts?
5. Check: Do CTAs feel unified?
6. Note discrepancies: [List them]

### Step 4: Message Consistency Check

1. Extract core claims from each deliverable
2. Check: Is the value proposition the same everywhere?
3. Check: Do proof points support (not contradict) each other?
4. Check: Are there conflicting claims?
5. Check: Is the target audience addressed consistently?
6. Note discrepancies: [List them]

### Step 5: Remediation

For each discrepancy found:

```markdown
## Remediation: [Discrepancy Description]

**Found in:** [Which deliverable(s)]
**Issue:** [What's wrong]
**Brand reference:** [What brand profile says]
**Fix:** [What needs to change]
**Assigned to:** [Which agent]
**Status:** [ ] Pending / [ ] Fixed / [ ] Verified
```

### Step 6: Final Approval

```markdown
## Validation Status

**Campaign:** [Name]
**Validated by:** Leader
**Date:** [Date]

### Results

| Category | Status | Notes |
|----------|--------|-------|
| Visual Consistency | Pass / Fail | [Notes] |
| Voice Consistency | Pass / Fail | [Notes] |
| Message Consistency | Pass / Fail | [Notes] |
| Format Consistency | Pass / Fail | [Notes] |

### Final Status
[ ] Approved for delivery
[ ] Needs remediation (see items above)

### Approver Notes
[Any final observations or concerns]
```

## Common Inconsistencies

### Visual
- **Dark mode mismatch:** Design uses #121212, Marketing specs say "black background"
- **Color drift:** Sales proposal uses slightly different hex codes
- **Font substitution:** Some deliverables use web-safe fallback

**Fix:** Reference brand-tokens.md for exact values

### Voice
- **Formality drift:** Copy is professional, social posts are too casual
- **AI vocabulary creep:** Some agents slip in blacklisted words
- **Inconsistent contractions:** Some use "you'll", others use "you will"

**Fix:** Run all text through humanization checklist as batch

### Message
- **Value prop variation:** Different agents emphasize different benefits
- **Proof point conflict:** Sales says "saves 10 hours", Trust testimonial says "saves a few hours"
- **Audience confusion:** Design assumes experts, Marketing targets beginners

**Fix:** Return to campaign brief, ensure all agents reference same source

## Validation Triggers

### Automatic Validation Required
- Campaign has 3+ deliverables
- Campaign spans 3+ platforms
- Campaign involves 3+ agents
- Campaign has external (client) delivery

### Optional Validation
- Simple single-platform content
- Single-agent deliverables
- Internal-only use

## Integration with Orchestration

1. **Campaign starts:** Leader creates brief
2. **Agents execute:** Each creates deliverables with individual validation
3. **Handoffs complete:** All deliverables gathered
4. **Cross-validation:** This workflow runs
5. **Remediation:** Issues fixed
6. **Approval:** Leader approves
7. **Delivery:** Campaign delivered

## Agent-Specific Validation References

Quick reference for what each agent should have validated before cross-agent review:

| Agent | Primary Validation | Reference File |
|-------|-------------------|----------------|
| Design | Colors, typography, spacing, contrast | design-validation.md |
| Copy | AI vocabulary, humanization, frameworks | humanization-checklist.md, ai-vocabulary-blacklist.md |
| Marketing | Platform specs, character limits, hashtags | platform-specifications.md |
| Sales | Delete triggers, word count, CTA clarity | delete-trigger-prevention.md |
| Trust | Authenticity, specifics, permissions | credibility-layers.md |

## Validation Output Template

After completing cross-agent validation, document results:

```markdown
# Cross-Agent Validation Report

**Campaign:** [Name]
**Date:** [Date]
**Agents Involved:** [List]
**Deliverables Reviewed:** [Count]

## Summary

| Category | Issues Found | Issues Fixed | Status |
|----------|--------------|--------------|--------|
| Visual | [N] | [N] | Pass/Fail |
| Voice | [N] | [N] | Pass/Fail |
| Message | [N] | [N] | Pass/Fail |
| Format | [N] | [N] | Pass/Fail |

## Issues Log

### Issue 1: [Description]
- **Category:** [Visual/Voice/Message/Format]
- **Severity:** [Minor/Major]
- **Found in:** [Deliverable]
- **Agent:** [Which agent]
- **Resolution:** [How fixed]

### Issue 2: ...

## Final Approval

**Status:** [ ] Approved / [ ] Not Approved
**Approved by:** [Name/Role]
**Notes:** [Any caveats or conditions]
```

---
*Workflow: Cross-Agent Brand Validation | BOF Framework*
