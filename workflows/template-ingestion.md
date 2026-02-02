# Template Ingestion Workflow

## Purpose

Allow users to provide existing templates (HTML, CSS, design files) that agents should follow.
This workflow extracts patterns from user templates and updates the brand profile for consistent output.

---

## When to Use

- User has existing brand materials (website, email templates, marketing assets)
- User wants output to match an existing design system
- User provides reference files, code snippets, or URLs
- User says "make it look like this" or "match my existing style"

---

## Ingestion Process

### Step 1: Receive Template

Accept template from user.

**Supported inputs:**
| Input Type | How to Receive |
|------------|----------------|
| HTML file | User provides file path: @path/to/template.html |
| CSS file | User provides file path: @path/to/styles.css |
| Code snippet | User pastes directly in chat |
| URL | User shares link (read visible source/styles) |
| Description | User describes visuals (when files unavailable) |

**Questions to ask:**
- "What kind of template is this?" (landing page, email, component, etc.)
- "Is this your primary template or a specific use case?"
- "Are there any elements you want to keep vs modify?"

**Note:** Cannot process images directly - user describes visual elements or provides CSS/HTML source.

---

### Step 2: Analyze Template

Extract design patterns from the provided template.

**Color Extraction:**
```
Scan for:
- CSS color properties (color, background-color, border-color)
- Hex codes (#1a1a2e, #fff)
- RGB/RGBA values (rgb(26, 26, 46))
- CSS variables (--primary-color, --text-color)
- Inline style colors

Map to roles:
- Most prominent color → Primary
- Second most used → Secondary
- Accent/highlight color → Accent
- Background colors → Light/Dark Background
- Text colors → Primary/Secondary Text
```

**Typography Extraction:**
```
Scan for:
- font-family declarations
- @import or @font-face (external fonts)
- font-size patterns (h1-h6, body, small)
- font-weight usage
- line-height preferences
- letter-spacing patterns
```

**Layout Pattern Extraction:**
```
Identify:
- Container width (max-width patterns)
- Grid/flex usage
- Spacing patterns (padding, margin, gap)
- Breakpoint patterns (responsive design)
- Section structure
```

**Component Pattern Extraction:**
```
Catalog:
- Button styles (size, radius, hover states)
- Card components (shadows, borders, padding)
- Form elements (inputs, labels, error states)
- Navigation patterns
- Header/footer structures
- List styles
```

---

### Step 3: Document Patterns

Create a template reference document with extracted patterns.

**Output format:** Save to `.bof/template-references/{template-name}.md`

```markdown
# Template Reference: {Template Name}

## Source
- File: {path or description}
- Type: {landing page / email / component / etc.}
- Analyzed: {date}

## Colors Extracted

| Role | Value | Source |
|------|-------|--------|
| Primary | #1a1a2e | .btn-primary, h1 |
| Secondary | #16213e | .nav-bg, footer |
| Accent | #0f3460 | .highlight, .cta |
| Background | #0d0d0d | body |
| Text | #ffffff | body, p |

## Typography Extracted

| Role | Font | Size | Weight |
|------|------|------|--------|
| Headings | Inter | 24-48px | 700 |
| Body | Inter | 16px | 400 |
| Small | Inter | 14px | 400 |

## Layout Patterns

- Container: max-width 1200px, centered
- Spacing unit: 8px grid
- Section padding: 64px vertical, 24px horizontal

## Component Inventory

### Buttons
- Primary: bg #0f3460, text white, radius 8px, padding 12px 24px
- Secondary: border 2px #0f3460, text #0f3460, radius 8px

### Cards
- Background: #1a1a2e
- Border: none
- Radius: 12px
- Shadow: 0 4px 20px rgba(0,0,0,0.3)
- Padding: 24px

## Code Snippets

{Reusable CSS/HTML snippets from template}

## Notes

{Any observations about the template style}
```

---

### Step 4: Update Brand Profile

Reconcile extracted patterns with BRAND.md.

**If no brand profile exists:**
1. Create new brand profile from extracted patterns
2. Use template: @~/.claude/skills/bof/templates/BRAND.md
3. Fill in extracted colors, typography, visual style
4. Mark uncertain values with "(extracted)" note
5. Ask user to confirm: "I've created a brand profile from your template. Please review."

**If brand profile exists:**
1. Compare extracted values with existing profile
2. Identify conflicts

**Conflict resolution table:**
| Conflict Type | Resolution |
|---------------|------------|
| Color mismatch | Present both; ask which is authoritative |
| Font mismatch | Ask if template is update or one-off variation |
| Style differences | Flag for user decision |
| New patterns | Add to profile if consistent with brand |

**Present conflicts:**
```markdown
I found some differences between your template and brand profile:

| Element | Brand Profile | Template |
|---------|---------------|----------|
| Primary Color | #1a1a2e | #0a0a1e |
| Heading Font | Inter | Montserrat |

Options:
1. Update brand profile to match template
2. Keep brand profile, note template as variation
3. Update specific elements only
```

---

### Step 5: Confirm with User

Present findings for confirmation before finalizing.

**Confirmation checklist:**
- [ ] Colors extracted correctly?
- [ ] Typography identified correctly?
- [ ] Any patterns missed?
- [ ] Brand profile updated appropriately?
- [ ] Template reference saved to correct location?

**Ask:**
- "Does this accurately capture your template's style?"
- "Are there any elements I should prioritize or ignore?"
- "Should this become the new brand standard or a template variation?"

---

## Output

After ingestion completes:

| Output | Location | Purpose |
|--------|----------|---------|
| Template Reference | `.bof/template-references/{name}.md` | Detailed pattern documentation |
| Updated Brand Profile | `.bof/brands/{brand}.md` | Updated BRAND.md (if applicable) |
| Confirmation Summary | Returned to user | What was extracted and updated |

---

## Example Workflows

### Example 1: Landing Page Template

**User:** "I have an existing landing page. Match this style: @website/index.html"

**Process:**
1. Read index.html and linked CSS
2. Extract: Dark theme (#0d0d0d bg), Inter font, 8px radius buttons, gradient CTAs
3. Create template-references/landing-page.md
4. Update brand profile with extracted colors/fonts
5. Confirm: "Extracted dark theme with Inter font, gradient CTAs. Brand profile updated."

---

### Example 2: Email Template

**User:** "Here's our email template. New emails should match: @emails/welcome.html"

**Process:**
1. Read email HTML (inline styles common in email)
2. Extract: Light theme, Arial font stack, simple bordered buttons
3. Create template-references/email-template.md
4. Note email-specific constraints (inline CSS, table layouts)
5. Confirm: "Email template uses light theme, Arial. This is email-specific - should body brand use this too?"

---

### Example 3: Component Snippet

**User:** "Make buttons like this:"
```css
.btn { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
       border-radius: 30px; padding: 12px 32px; }
```

**Process:**
1. Extract gradient colors, pill radius, padding
2. Add to template-references/button-component.md
3. Ask: "Should this button style update the brand profile or be a one-off?"
4. If brand update: Add to brand profile component styles

---

### Example 4: Verbal Description

**User:** "I want a clean, minimal look. White background, black text, blue accents like the Stripe website."

**Process:**
1. Note preferences: minimal, high contrast, blue accent
2. Research reference (Stripe) for specifics if needed
3. Suggest palette: #ffffff bg, #1a1a1a text, #635bff accent
4. Create template-references/style-inspiration.md
5. Confirm: "Minimal style with Stripe-inspired blue accent. Create brand profile?"

---

## Limitations

| Limitation | Workaround |
|------------|------------|
| Cannot view images | User describes visuals or provides CSS |
| Complex animations | Document simplified version |
| JavaScript interactions | Focus on static styles |
| Proprietary fonts | Suggest similar web-safe alternatives |
| Platform-specific code | Extract core patterns, note constraints |

---

## Integration

**Triggered by:**
- User provides existing template
- User references external design
- Leader detects "match my style" request

**Outputs to:**
- Brand profile (.bof/brands/)
- Template references (.bof/template-references/)
- Brief creation (provides extracted patterns)

**Related workflows:**
- @~/.claude/skills/bof/workflows/brief-creation.md (uses extracted patterns)
- @~/.claude/skills/bof/workflows/questioning.md (may trigger ingestion questions)

---
*Workflow: Template Ingestion | BOF Framework*
