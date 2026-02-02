# Sales Quality Review Workflow

Purpose: Structured process to improve sales materials. Apply after creating emails, proposals, sequences, or other sales content.

## When to Use This Workflow

| Material Type | When to Review |
|---------------|----------------|
| Cold emails | Before sending first batch |
| Follow-up sequences | Before activating sequence |
| Proposals | Before sending to prospect |
| Objection responses | After drafting, before using |
| Sales scripts | Before team rollout |

---

## Review Process

### Step 1: Self-Assessment

Before external review, author answers:

1. **Clarity Test:** Can someone understand the main point in 5 seconds?
2. **Relevance Test:** Would the recipient care about this?
3. **Action Test:** Is the next step crystal clear?
4. **Human Test:** Does it sound like a person wrote it?
5. **Delete Test:** Would I delete this if I received it?

If any answer is "no" or "maybe"—revise before proceeding.

### Step 2: Category-Specific Review

#### For Cold Emails

| Dimension | Check | Pass? |
|-----------|-------|-------|
| Subject | Under 50 chars, no spam triggers | |
| Opening | Starts with them, not you | |
| Personalization | At least one specific observation | |
| Value prop | Clear, specific, believable | |
| Length | Under 100 words | |
| CTA | One clear ask, low commitment | |
| Formatting | Plain text, scannable | |
| Delete triggers | None found | |

**Reference:** `delete-trigger-prevention.md`

#### For Follow-Up Sequences

| Dimension | Check | Pass? |
|-----------|-------|-------|
| Cadence | 3-4 days between touches | |
| Variety | Each touch has different angle | |
| Value add | At least 2 touches provide value (not just asks) | |
| Breakup | Final touch creates closure | |
| Progression | Logical flow from touch to touch | |
| Consistency | Tone matches throughout | |

**Reference:** `follow-up-sequences.md`

#### For Proposals

| Dimension | Check | Pass? |
|-----------|-------|-------|
| Executive summary | Standalone decision document | |
| Their situation | Uses their words, shows understanding | |
| Solution | Phased, specific deliverables | |
| Social proof | Relevant to their situation | |
| Pricing | Clear, contextualized, ROI explained | |
| Timeline | Realistic, includes their requirements | |
| Next steps | ONE clear action | |
| Format | Professional, under 6 pages | |

**Reference:** `proposal-template.md`

#### For Objection Responses

| Dimension | Check | Pass? |
|-----------|-------|-------|
| Acknowledges | Response validates their concern | |
| Explores | Asks clarifying question | |
| Evidence | Uses proof, not just opinion | |
| Reframe | Offers new perspective when appropriate | |
| Next step | Moves conversation forward | |
| Tone | Empathetic, not defensive | |

**Reference:** `objection-handling.md`

### Step 3: Cross-Reference Checks

Run against relevant checklists:

| Checklist | Applies To |
|-----------|------------|
| `delete-trigger-prevention.md` | All emails |
| `ai-vocabulary-blacklist.md` | All copy |
| `humanization-checklist.md` | All copy |
| `brand-validation.md` | If brand is established |

### Step 4: Improvement Suggestions

After identifying issues, document improvements:

```
## Improvement Log

**Material:** [Name/type of material]
**Reviewed:** [Date]

### Issues Found

| Issue | Location | Severity | Suggested Fix |
|-------|----------|----------|---------------|
| [Issue] | [Where] | High/Med/Low | [How to fix] |

### Changes Made

| Original | Changed To | Why |
|----------|------------|-----|
| "[Original text]" | "[New text]" | [Reason] |

### Outstanding Items

- [ ] [Item to address later]
```

---

## Quality Scoring

### Quick Score (0-10)

After review, rate the material:

| Score | Meaning | Action |
|-------|---------|--------|
| 9-10 | Ready to use | Send/use as-is |
| 7-8 | Minor tweaks | Quick fixes, then ready |
| 5-6 | Needs work | Significant revision needed |
| 3-4 | Major issues | Rethink approach |
| 0-2 | Start over | Fundamental problems |

### Scoring Dimensions

| Dimension | Weight | Score (1-10) |
|-----------|--------|--------------|
| Clarity | 25% | |
| Relevance | 25% | |
| Persuasion | 20% | |
| Humanization | 15% | |
| Technical (format, length) | 15% | |
| **Weighted Total** | 100% | |

---

## Review Cadence

### Initial Creation
- Full review process
- All category-specific checks
- Cross-reference all checklists

### After A/B Testing
- Review winning variants
- Document what worked
- Update templates based on learnings

### Monthly
- Review performance metrics
- Identify underperforming materials
- Refresh stale content

### Quarterly
- Full audit of all sales materials
- Update templates based on trends
- Retire outdated content

---

## Improvement Patterns

### Common Issues and Fixes

| Pattern | Issue | Fix |
|---------|-------|-----|
| Low open rates | Subject line problem | Test new subject formulas |
| Opens but no replies | Value prop unclear | Strengthen first 2 sentences |
| Replies but no meetings | CTA unclear | Simplify ask |
| Meetings but no close | Trust gap | Add more social proof |
| Ignored follow-ups | Same message repeated | Add new value each touch |

### Continuous Improvement Loop

```
Create -> Send -> Measure -> Review -> Improve -> Create
   ^                                              |
   +----------------------------------------------+
```

1. **Create:** Draft using templates
2. **Send:** Deploy to qualified prospects
3. **Measure:** Track open, reply, meeting rates
4. **Review:** Identify what's working/not
5. **Improve:** Apply fixes based on data
6. **Repeat:** New version becomes baseline

---

## Documentation

### Performance Tracking Template

```markdown
## [Material Name] Performance Log

### Baseline Metrics (Before)
- Open rate: [X]%
- Reply rate: [X]%
- Positive reply rate: [X]%
- Meeting rate: [X]%

### Changes Made
- [Date]: [Change description]
- [Date]: [Change description]

### Updated Metrics (After)
- Open rate: [X]% ([+/-]X%)
- Reply rate: [X]% ([+/-]X%)
- Positive reply rate: [X]% ([+/-]X%)
- Meeting rate: [X]% ([+/-]X%)

### Key Learnings
- [Insight 1]
- [Insight 2]

### Next Experiments
- [ ] [Test idea 1]
- [ ] [Test idea 2]
```

---

## Quality Review Checklist

Complete checklist for any sales material:

### Pre-Review
- [ ] Self-assessment completed (5 tests)
- [ ] Material type identified
- [ ] Correct category checklist selected

### Category Review
- [ ] All category-specific dimensions checked
- [ ] Issues documented
- [ ] Severity assessed

### Cross-Reference
- [ ] Delete triggers checked
- [ ] AI vocabulary checked
- [ ] Humanization checked
- [ ] Brand validation (if applicable)

### Scoring
- [ ] Quick score assigned (0-10)
- [ ] Dimension scores calculated
- [ ] Action determined

### Documentation
- [ ] Issues logged
- [ ] Changes documented
- [ ] Performance baseline noted (for tracking later)

---

## Integration

This workflow is used by:

- `sales-agent.md` - Quality review before delivery
- `cold-email-templates.md` - Template validation
- `follow-up-sequences.md` - Sequence quality check
- `proposal-template.md` - Proposal review

### Related References

- `delete-trigger-prevention.md` - Email spam prevention
- `ai-vocabulary-blacklist.md` - AI pattern avoidance
- `humanization-checklist.md` - Human-sounding copy
- `brand-validation.md` - Brand consistency

### Sales Agent Process

Sales Agent runs quality review before every output:

1. Draft material using templates
2. Run category-specific review
3. Cross-reference checklists
4. Score the material
5. If score < 7, revise and re-review
6. Document any issues that can't be resolved
7. Return to Leader

---

*Reference: sales-quality-review.md | BOF Framework*
