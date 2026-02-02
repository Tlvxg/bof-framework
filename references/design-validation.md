# Design Validation Checklist

## Purpose

Prevent amateur design mistakes before output is delivered. Design Agent validates EVERY output against this checklist.

## When to Use

- Before returning any HTML/CSS to Leader
- Before declaring a design task complete
- When reviewing design work from any source

---

## Typography Mistakes

### Amateur Mistakes

- [ ] More than 2-3 font families
- [ ] Inconsistent font sizes (random values like 13px, 17px, 22px)
- [ ] Too small body text (under 16px on mobile)
- [ ] Too tight line-height (under 1.4 for body text)
- [ ] Justified text (creates rivers of whitespace)
- [ ] All caps for long text (3+ words)
- [ ] Underlined text that isn't a link
- [ ] Centered body paragraphs

### Professional Fixes

- Use 2 fonts max (heading + body)
- Use consistent type scale (brand tokens)
- 16px minimum for body text
- 1.5-1.6 line-height for body
- Left-align body text
- ALL CAPS only for short labels
- Reserve underline for links only
- Left-align paragraphs over 2 lines

---

## Color Mistakes

### Amateur Mistakes

- [ ] Too many colors (rainbow effect)
- [ ] Low contrast text (hard to read)
- [ ] Pure black (#000000) on pure white
- [ ] Vibrant colors for large areas
- [ ] No color hierarchy
- [ ] Clashing color combinations
- [ ] Using brand colors for errors (confusing semantics)

### Professional Fixes

- 3-5 colors maximum
- WCAG AA contrast (4.5:1 for text)
- Off-black (#1a1a1a or #121212) for text
- Vibrant colors only for accents/CTAs
- Primary, secondary, neutral hierarchy
- Use color wheel relationships
- Red for errors, green for success, yellow for warnings

---

## Spacing Mistakes

### Amateur Mistakes

- [ ] Inconsistent margins/padding
- [ ] Elements too close together
- [ ] Elements too far apart (lost relationship)
- [ ] Different spacing values everywhere
- [ ] No breathing room around content
- [ ] Cramped mobile layouts

### Professional Fixes

- Use spacing scale (8px, 16px, 24px, 32px, 48px)
- Related elements closer together
- More space between unrelated sections
- Consistent values from brand tokens
- Generous whitespace (don't fear empty space)
- Increase spacing on mobile, not decrease

---

## Layout Mistakes

### Amateur Mistakes

- [ ] No visual hierarchy
- [ ] Everything the same size
- [ ] Content stretches full width on desktop
- [ ] No grid or alignment system
- [ ] Orphaned elements (floating without context)
- [ ] Unbalanced compositions

### Professional Fixes

- One primary element per section
- Size indicates importance
- Max-width 1200-1400px for content
- Align to implicit grid
- Group related elements
- Balance visual weight

---

## Image Mistakes

### Amateur Mistakes

- [ ] Stretched or squished images
- [ ] Low resolution (pixelated)
- [ ] No alt text
- [ ] Inconsistent image styles (mixing photo and illustration)
- [ ] Images too large (slow loading)
- [ ] Decorative images blocking content

### Professional Fixes

- Preserve aspect ratios (object-fit: cover)
- 2x resolution for retina
- Descriptive alt text always
- Consistent visual style throughout
- Optimize file size
- Images support content, not replace it

---

## Button Mistakes

### Amateur Mistakes

- [ ] Too many primary buttons
- [ ] Unclear button labels ("Click Here")
- [ ] Tiny click targets (under 44px)
- [ ] No hover/focus states
- [ ] Disabled buttons with no explanation
- [ ] Links styled as buttons for non-actions

### Professional Fixes

- One primary CTA per section
- Action verbs ("Get Started", "Sign Up")
- 44px minimum touch target
- Clear hover, focus, active states
- Explain why something is disabled
- Links navigate, buttons perform actions

---

## Dark Mode Mistakes

### Amateur Mistakes

- [ ] Pure black background (#000000)
- [ ] White text on pure black (too harsh)
- [ ] Same colors as light mode (too bright)
- [ ] Forgetting to adjust shadows
- [ ] Images that look bad on dark backgrounds
- [ ] Links that disappear in dark mode

### Professional Fixes

- Use #121212 or similar dark gray
- Off-white text (not #FFFFFF, try #E0E0E0)
- Desaturate colors slightly for dark mode
- Reduce shadow intensity or use elevation instead
- Add subtle border/background to images
- Ensure links have sufficient contrast

---

## Responsive Mistakes

### Amateur Mistakes

- [ ] Horizontal scrolling on mobile
- [ ] Text too small to read
- [ ] Buttons too small to tap
- [ ] Images overflowing containers
- [ ] Fixed widths that don't scale
- [ ] Desktop layout squished onto mobile

### Professional Fixes

- overflow-x: hidden on body (or fix root cause)
- 16px minimum text size
- 44px minimum touch targets
- max-width: 100% on images
- Use relative units (rem, %, vw)
- Mobile-first design, then enhance for desktop

---

## Accessibility Mistakes

### Amateur Mistakes

- [ ] Color-only information (red = error)
- [ ] Missing form labels
- [ ] No focus indicators
- [ ] Auto-playing media
- [ ] Keyboard traps
- [ ] Meaningless link text ("click here")

### Professional Fixes

- Color + icon + text for states
- Always label form fields
- Visible focus styles (:focus-visible)
- User-initiated media only
- Logical tab order
- Descriptive link text

---

## Quick Validation Checklist

Before any output:

- [ ] Typography: 2 fonts max, 16px minimum, consistent scale
- [ ] Colors: 3-5 colors, AA contrast, no pure black
- [ ] Spacing: Consistent scale, generous whitespace
- [ ] Layout: Clear hierarchy, max-width container
- [ ] Buttons: 44px targets, clear labels, single primary
- [ ] Dark Mode: #121212 background, adjusted colors
- [ ] Responsive: No horizontal scroll, readable text
- [ ] Accessibility: Labels, focus states, contrast

---

## Integration

This checklist complements:

- `brand-validation.md` for brand consistency
- `component-library.md` for pre-validated components
- `responsive-patterns.md` for mobile patterns

Design Agent runs this checklist automatically. If issues found:

1. Fix before returning output
2. If can't fix, note in deliverable and explain why

---

*Reference: design-validation.md | BOF Framework*
