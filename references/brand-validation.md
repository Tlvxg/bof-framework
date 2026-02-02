# Brand Validation Checklist

Reference for validating all agent outputs against brand guidelines.

---

## Purpose

Every agent output must pass brand validation before delivery. This checklist ensures consistency across all content types and maintains brand integrity.

---

## When to Validate

- Before returning ANY deliverable to Leader
- During review loop quality checks
- When combining outputs from multiple agents
- Before saving milestones
- After brand switching (first output verification)

---

## Universal Checks (All Outputs)

### Identity

- [ ] Brand name spelled correctly
- [ ] Tagline used accurately (if applicable)
- [ ] Logo reference matches brand profile
- [ ] Mission/values alignment (no contradictions)

### Voice & Tone

- [ ] Writing style matches brand personality
- [ ] Vocabulary aligns with brand preferences
- [ ] Avoided words are NOT used
- [ ] Tone appropriate for context
- [ ] Perspective consistent (we/you/I per brand guidelines)

---

## Design Output Checks

### Colors

- [ ] Primary color used for main CTAs and emphasis
- [ ] Secondary color used for supporting elements
- [ ] Accent color used sparingly for highlights
- [ ] No random/hardcoded colors outside brand palette
- [ ] Sufficient contrast ratios (WCAG AA: 4.5:1 for normal text, 3:1 for large text)
- [ ] All colors reference CSS tokens (--brand-*)

### Typography

- [ ] Heading font matches brand specification
- [ ] Body font matches brand specification
- [ ] Font weights within brand range (400/500/700)
- [ ] Font sizes follow brand scale (--brand-text-*)
- [ ] Line heights appropriate (--brand-leading-*)

### Visual Style

- [ ] Corner radius consistent with brand preference
- [ ] Shadow style matches brand specification
- [ ] Spacing follows brand scale (--brand-space-*)
- [ ] Overall aesthetic matches brand description
- [ ] Border styles consistent with brand

### Dark Theme (if applicable)

- [ ] Background is #121212 (NOT pure black)
- [ ] Text colors maintain contrast
- [ ] Accent colors work in dark context
- [ ] Surface colors use #1E1E1E for elevation

---

## Copy Output Checks

### Language

- [ ] No AI vocabulary blacklist words:
  - delve, leverage, foster, utilize, robust, streamline
  - synergy, paradigm, holistic, optimize, innovative
  - game-changing, cutting-edge, revolutionary
- [ ] Matches brand formality level
- [ ] Uses brand-preferred terminology
- [ ] Consistent person/perspective (we/you/I per brand)

### Structure

- [ ] Headlines follow brand patterns (Title Case vs sentence case)
- [ ] Call-to-action style matches brand examples
- [ ] Content length appropriate for brand voice
- [ ] Paragraph structure fits brand guidelines (short-punchy vs long-flowing)

---

## Marketing Output Checks

### Platform Alignment

- [ ] Hashtags align with brand positioning
- [ ] Tone adjusted for platform norms
- [ ] Visual style consistent across platforms
- [ ] Character limits respected per platform

### Messaging

- [ ] Key messages align with brand values
- [ ] Claims are supportable and accurate
- [ ] Differentiators highlighted appropriately
- [ ] No competitor disparagement (unless brand allows)

---

## Sales Output Checks

### Tone

- [ ] Professionalism level matches brand
- [ ] Urgency appropriate for brand style
- [ ] Personalization feels authentic to brand
- [ ] Trust language consistent with brand values

### Structure

- [ ] Email signatures match brand format
- [ ] Proposal styling uses brand elements
- [ ] Follow-up cadence fits brand relationship style
- [ ] Subject lines match brand voice

---

## Validation Process

### Step 1: Load Active Brand

Read current brand profile from STATE.md active brand reference.

```markdown
| Active Brand | {brand-name} |
| Brand Profile | {path-to-brand.md} |
```

If no active brand set, prompt Leader to confirm/set brand before proceeding.

### Step 2: Category Check

Identify output type and run relevant category checks:

| Output Type | Required Checks |
|-------------|-----------------|
| HTML/CSS | Universal + Design |
| Social post | Universal + Copy + Marketing |
| Email | Universal + Copy + Sales |
| Landing page | Universal + Design + Copy |
| Proposal | Universal + Design + Copy + Sales |

### Step 3: Document Issues

For any failed checks:

```markdown
## Validation Issues

| Check | Status | Issue | Brand Reference | Suggested Fix |
|-------|--------|-------|-----------------|---------------|
| Color | FAIL | Used #FF0000 instead of brand primary | Colors > Primary: #3B82F6 | Replace with --brand-primary |
| Voice | FAIL | Used "leverage" | Voice > Words to Avoid | Change to "use" or "apply" |
```

### Step 4: Pass/Fail Decision

| Condition | Decision | Action |
|-----------|----------|--------|
| All checks pass | APPROVE | Continue to delivery |
| Minor issues (1-2 easy fixes) | RETURN | Specific feedback, quick revision |
| Major issues (3+ or fundamental misalignment) | REJECT | Detailed guidance, full revision |

---

## Quick Validation for Common Outputs

| Output Type | Priority Checks | Time |
|-------------|-----------------|------|
| Social post | Voice, hashtags, no blacklist words, character limit | 30 sec |
| Email | Tone, signature, CTA style, no spam triggers | 45 sec |
| Landing page | Colors, typography, CTA buttons, contrast | 60 sec |
| Pricing card | Colors, typography, visual hierarchy | 45 sec |
| Sales email | Professionalism, personalization, value prop | 45 sec |
| Blog post | Voice, structure, formatting, brand terms | 60 sec |

---

## Integration with Review Loop

Brand validation is a **REQUIRED** step in the review-loop.md quality checks.

### Review Loop Integration Point

```
review-loop.md Step 3: Quality Checks
    |
    +-- Design outputs: Run Design Output Checks
    +-- Copy outputs: Run Copy Output Checks
    +-- Sales outputs: Run Sales Output Checks
    +-- Marketing outputs: Run Marketing Output Checks
    |
    +-- ALL outputs: Run Universal Checks
```

### Validation Failure Handling

When brand validation fails during review:

1. Categorize issues (minor vs major)
2. Reference specific brand profile section violated
3. Include in feedback brief:
   ```markdown
   ## Brand Validation Issues
   - {issue 1} - See BRAND.md > {section}
   - {issue 2} - See BRAND.md > {section}
   ```
4. Return to agent for correction

### Completion Criteria

Agents must complete brand validation before marking work done.

Work is NOT done if:
- Any major brand violation exists
- More than 2 minor violations exist
- Brand-critical elements (colors, voice) are wrong

---

## Special Cases

### No Active Brand

If no brand is set in STATE.md:

1. Prompt user: "No active brand profile. Would you like to:"
   - Create a new brand profile
   - Select from existing brands
   - Proceed with generic defaults (not recommended)
2. Do not produce brand-dependent output without clarification

### Brand Override

User may request temporary deviation from brand:

- "Use a more casual tone for this post"
- "Make this one blue instead of green"

Document override in output metadata:
```markdown
<!-- Brand Override: User requested casual tone for this post only -->
```

### Multiple Brands in One Output

Rare case: content referencing multiple brands (comparison, case study)

- Primary brand governs overall design/voice
- Secondary brands referenced factually
- Never blend brand elements

---

*Reference: brand-validation.md | BOF Framework*
