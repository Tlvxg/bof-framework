# {Brand Name} Brand Profile

<!--
BRAND.md Template
-----------------
This template defines a brand's visual and verbal identity. All BOF agents reference
this profile to ensure consistent output across design, copy, and marketing.

Usage: Copy this template to .bof/brands/{brand-name}.md and fill in all sections.
At minimum, fill Identity, Colors, and Voice & Tone. Other sections are optional but
recommended for full brand consistency.
-->

## Identity

<!-- Core brand identification - the basics every agent needs -->

| Field | Value |
|-------|-------|
| Brand Name | {brand-name} |
| Tagline | {short memorable phrase} |
| Industry | {industry/market segment} |

**Mission Statement** (optional):
<!-- One sentence describing why this brand exists -->
{mission-statement}

**Logo Reference**:
<!-- Path to logo file or description if not available -->
- Primary: @.bof/assets/{brand-name}/logo.svg
- Alternate: {alternate logo or "N/A"}
- Favicon: {favicon path or "N/A"}

---

## Colors

<!--
Color palette for all visual outputs. Provide hex codes.
Agents use these for HTML/CSS generation and brand compliance checking.
-->

### Primary Palette

| Role | Hex | Usage |
|------|-----|-------|
| Primary | #{hex} | Main brand color, CTAs, headers |
| Secondary | #{hex} | Supporting elements, accents |
| Accent | #{hex} | Highlights, interactive states |

### Background Colors

| Role | Hex | Usage |
|------|-----|-------|
| Light Background | #{hex} | Light mode backgrounds |
| Dark Background | #{hex} | Dark mode backgrounds |
| Surface | #{hex} | Cards, panels, elevated elements |

### Text Colors

| Role | Hex | Usage |
|------|-----|-------|
| Primary Text | #{hex} | Main body text |
| Secondary Text | #{hex} | Muted text, captions |
| Inverse Text | #{hex} | Text on dark backgrounds |

### Semantic Colors

| Role | Hex | Usage |
|------|-----|-------|
| Success | #{hex} | Positive states, confirmations |
| Warning | #{hex} | Caution, attention needed |
| Error | #{hex} | Errors, destructive actions |
| Info | #{hex} | Informational elements |

---

## Typography

<!--
Font families and sizing for consistent typography.
Include fallback stacks for web-safe rendering.
-->

### Font Families

| Role | Font | Fallback Stack |
|------|------|----------------|
| Headings | {heading-font} | {fallback}, sans-serif |
| Body | {body-font} | {fallback}, sans-serif |
| Monospace | {mono-font} | Consolas, monospace |

### Font Weights

| Weight | Value | Usage |
|--------|-------|-------|
| Regular | 400 | Body text |
| Medium | 500 | Emphasis, subheadings |
| Bold | 700 | Headings, important text |

### Font Sizes

| Size | Value | Usage |
|------|-------|-------|
| xs | 12px / 0.75rem | Fine print, labels |
| sm | 14px / 0.875rem | Captions, secondary text |
| base | 16px / 1rem | Body text |
| lg | 18px / 1.125rem | Large body text |
| xl | 20px / 1.25rem | Subheadings |
| 2xl | 24px / 1.5rem | Section headings |
| 3xl | 30px / 1.875rem | Page headings |
| 4xl | 36px / 2.25rem | Hero headings |

---

## Voice & Tone

<!--
Brand personality and writing style guidelines.
Copywriting and Marketing agents reference this for all written content.
-->

### Brand Personality

<!-- 3-5 adjectives that describe the brand's character -->
- {adjective-1} (e.g., Professional, Friendly, Bold)
- {adjective-2}
- {adjective-3}
- {adjective-4} (optional)
- {adjective-5} (optional)

### Writing Style

| Aspect | Guideline |
|--------|-----------|
| Formality | {formal / casual / conversational / technical} |
| Perspective | {first-person-plural (we) / second-person (you) / third-person} |
| Sentence Length | {short-punchy / medium / long-flowing} |
| Complexity | {simple / moderate / technical} |

### Vocabulary

**Words to Use:**
<!-- Preferred vocabulary that reinforces brand identity -->
- {word-1}
- {word-2}
- {word-3}
- {word-4}
- {word-5}

**Words to Avoid:**
<!-- Terms that don't fit the brand or should be replaced -->
- {avoid-1} (use {alternative} instead)
- {avoid-2}
- {avoid-3}

### Example Phrases

<!-- Representative phrases that capture the brand voice -->

| Context | Example |
|---------|---------|
| Greeting | "{example-greeting}" |
| CTA Button | "{example-cta}" |
| Error Message | "{example-error}" |
| Success Message | "{example-success}" |
| Product Description | "{example-product-copy}" |

---

## Visual Style

<!--
Design preferences beyond colors and typography.
Design agents use this for consistent visual language.
-->

### Design Philosophy

| Aspect | Preference |
|--------|------------|
| Overall Style | {minimal / bold / playful / professional / corporate / modern} |
| Visual Density | {sparse / balanced / dense} |
| Imagery | {photography / illustrations / icons / abstract} |

### Component Styling

| Element | Style |
|---------|-------|
| Corner Radius | {0px (sharp) / 4px (subtle) / 8px (rounded) / 9999px (pill)} |
| Shadows | {none / subtle / medium / prominent} |
| Borders | {none / subtle (1px) / defined (2px)} |
| Gradients | {none / subtle / prominent} |

### Spacing

| Size | Value | Usage |
|------|-------|-------|
| xs | 4px / 0.25rem | Tight spacing |
| sm | 8px / 0.5rem | Related elements |
| md | 16px / 1rem | Standard spacing |
| lg | 24px / 1.5rem | Section spacing |
| xl | 32px / 2rem | Major sections |
| 2xl | 48px / 3rem | Page sections |

---

## Usage Guidelines

<!--
Rules for how brand elements should be applied.
Helps agents make correct decisions in ambiguous situations.
-->

### Color Usage Rules

- Primary color for: {main CTAs, headers, key actions}
- Secondary color for: {supporting elements, hover states}
- Accent color for: {highlights, notifications, badges}
- Dark backgrounds: {when to use dark mode}
- Never combine: {color combinations to avoid}

### Logo Guidelines

| Rule | Guideline |
|------|-----------|
| Minimum Size | {minimum-dimension}px |
| Clear Space | {spacing around logo} |
| Backgrounds | {allowed background colors} |
| Variations | {when to use which logo version} |

### Content Guidelines

- Headlines: {capitalization rule - Title Case / Sentence case}
- Maximum paragraph length: {X sentences or lines}
- Bullet points: {parallel structure, punctuation rule}
- Numbers: {spell out 1-10, numerals for 11+}

---

## Platform Variations

<!--
How brand is adapted for different platforms/contexts.
Optional but useful for multi-platform consistency.
-->

| Platform | Tone Adjustment | Visual Adjustment |
|----------|-----------------|-------------------|
| LinkedIn | {more formal} | {professional imagery} |
| Twitter/X | {punchy, concise} | {bold, eye-catching} |
| Instagram | {visual-first} | {lifestyle-focused} |
| Email | {personalized} | {clean, scannable} |
| Website | {comprehensive} | {full brand expression} |

---

## Assets Inventory

<!--
Quick reference to brand assets. Update paths as assets are added.
-->

### Files

| Asset | Path | Format |
|-------|------|--------|
| Logo (Primary) | @.bof/assets/{brand}/logo.svg | SVG |
| Logo (Dark) | @.bof/assets/{brand}/logo-dark.svg | SVG |
| Icon | @.bof/assets/{brand}/icon.svg | SVG |
| Favicon | @.bof/assets/{brand}/favicon.ico | ICO |

### Templates

<!-- Links to any brand-specific templates -->
- Email Template: {path or "Not yet created"}
- Social Template: {path or "Not yet created"}
- Landing Page: {path or "Not yet created"}

---

## Notes

<!--
Additional brand-specific guidance, history, or context.
Include anything that helps agents understand brand decisions.
-->

{additional-notes}

---
*Template: BRAND.md | BOF Framework*
