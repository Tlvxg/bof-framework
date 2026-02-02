# Brand Switching Workflow

Workflow for managing multiple brand profiles and switching between them.

---

## Purpose

Enable users to manage multiple brand profiles and switch context between them. This supports:
- User's own brand for personal content
- Client brands for agency/freelance work
- Different product lines within a company
- Brand variations (seasonal, regional, sub-brands)

---

## Brand Organization

### Storage Pattern

Brands are stored in a user-specified brands directory:

```
{brands-directory}/
├── my-brand.md          # User's primary brand
├── client-acme.md       # Client: Acme Corp
├── client-initech.md    # Client: Initech
├── product-premium.md   # Product line variant
└── campaign-summer.md   # Seasonal variation
```

### Default Locations

| Priority | Location | Use Case |
|----------|----------|----------|
| 1 | Project `.bof/brands/` | Project-specific brands |
| 2 | User `~/.claude/brands/` | Personal brands across projects |

### File Naming Convention

- Use lowercase with hyphens: `brand-name.md`
- Prefix clients: `client-{name}.md`
- Prefix products: `product-{name}.md`
- Prefix campaigns: `campaign-{name}.md`

---

## Active Brand Tracking

STATE.md includes active brand information:

```yaml
## Active Brand

| Field | Value |
|-------|-------|
| Name | {brand-name} |
| Profile | {path-to-brand.md} |
| Switched | {timestamp} |
```

### Why Track in STATE.md

- All agents automatically know which brand to use
- Brand context persists across sessions
- Clear audit trail of brand switches
- Prevents confusion when working on multiple projects

---

## Switching Process

### Step 1: List Available Brands

When user asks to switch or manage brands:

1. Scan project `.bof/brands/` directory
2. Scan user `~/.claude/brands/` directory
3. Present list with brand names and key identifiers
4. Show which brand is currently active

**Example Output:**

```
Available Brands:

  * my-brand.md (ACTIVE)
    - Primary: #3B82F6
    - Voice: Professional, Friendly

    client-acme.md
    - Primary: #EF4444
    - Voice: Bold, Innovative

    client-initech.md
    - Primary: #10B981
    - Voice: Corporate, Trustworthy
```

### Step 2: Select Brand

User selects brand by:

| Method | Example |
|--------|---------|
| Name | "Switch to Acme brand" |
| Filename | "Use client-acme.md" |
| Path | "Load ./brands/client-acme.md" |
| New | "Create brand for [name]" |

### Step 3: Load Brand Profile

1. Read selected BRAND.md file
2. Validate required fields are present:
   - Brand Name (Identity section)
   - At least primary color (Colors section)
   - Voice characteristics (Voice section)
3. Generate CSS tokens from brand values
4. Update STATE.md with active brand

### Step 4: Confirm Switch

Display confirmation:

```
Brand switched to: Acme Corp

Key Details:
- Primary Color: #EF4444 (Red)
- Voice: Bold, Innovative, Direct
- Font: Inter, Roboto Mono

All subsequent outputs will use this brand profile.
```

---

## Creating New Brands

### Option 1: From Scratch

1. Copy BRAND.md template to brands directory
2. Walk user through key fields via questioning workflow:
   - Brand name and identity
   - Color palette
   - Voice characteristics
3. Save with appropriate filename
4. Set as active brand (optional)

**Minimum Required Fields:**

```markdown
## Identity
| Brand Name | {name} |

## Colors
### Primary Palette
| Primary | #{hex} |

## Voice & Tone
### Brand Personality
- {adjective-1}
- {adjective-2}
```

### Option 2: From Existing Template

1. User provides reference (website URL, competitor, description)
2. Run template ingestion workflow
3. Extract colors, fonts, voice patterns
4. Create BRAND.md from extracted data
5. Review and adjust with user
6. Save and optionally set active

### Option 3: From Client Materials

1. User describes client brand verbally or provides assets
2. Leader asks clarifying questions:
   - "What colors does [client] use?"
   - "How would you describe their voice - formal or casual?"
   - "Any specific fonts they require?"
3. Populate BRAND.md from conversation
4. Confirm details before saving

### Option 4: Clone and Modify

1. Copy existing brand profile
2. Modify specific elements (colors, voice, etc.)
3. Save as new brand
4. Useful for: sub-brands, campaigns, A/B testing

---

## Quick Commands

| Action | Command Examples |
|--------|-----------------|
| Check active | "What brand am I using?" / "Current brand" |
| Switch | "Switch to [brand]" / "Use [brand] brand" |
| List all | "Show my brands" / "List brands" |
| Create new | "Create brand for [name]" / "New brand" |
| Edit current | "Update brand colors" / "Change brand voice" |
| Clone | "Copy [brand] as [new-name]" |
| Delete | "Remove [brand]" (with confirmation) |

---

## Validation

When switching brands, verify:

- [ ] Brand file exists and is readable
- [ ] Required fields present:
  - Brand name
  - At least one primary color
  - Voice personality (at least 2 adjectives)
- [ ] No active work conflicts (warn if mid-task)
- [ ] CSS tokens can be generated from colors
- [ ] Font families are valid (or fallbacks work)

### Validation Errors

| Issue | Resolution |
|-------|------------|
| File not found | Check path, list available brands |
| Missing required field | Prompt user to fill in missing data |
| Invalid color format | Request valid hex code |
| Font not specified | Use system defaults with warning |

---

## Multi-Brand Scenarios

### Freelancer with Multiple Clients

```
~/.claude/brands/
├── my-brand.md           # Personal brand for own content
├── client-alpha.md       # Client A
├── client-beta.md        # Client B
└── client-gamma.md       # Client C

Workflow:
1. "Switch to Alpha brand"
2. Create content for Client A
3. "Switch to Beta brand"
4. Create content for Client B
```

### Company with Product Lines

```
project/.bof/brands/
├── corporate.md          # Parent company brand
├── product-basic.md      # Basic tier product
├── product-premium.md    # Premium tier product
└── product-enterprise.md # Enterprise tier product

Workflow:
1. Use corporate for company-wide content
2. Switch to product-specific for marketing materials
```

### Agency with Campaigns

```
project/.bof/brands/
├── client-main.md        # Client's core brand
├── campaign-spring.md    # Spring campaign variation
├── campaign-holiday.md   # Holiday campaign variation
└── campaign-launch.md    # Product launch variation

Workflow:
1. Client brand as baseline
2. Campaign brands inherit core, modify specific elements
```

---

## Integration with Agents

### Brand Awareness

All BOF agents check active brand:
1. Read STATE.md for active brand path
2. Load brand profile at task start
3. Apply brand tokens to outputs

### Brand-Specific Behavior

| Agent | Brand Usage |
|-------|-------------|
| Design | CSS tokens, visual style, component styling |
| Copywriting | Voice, tone, vocabulary, example phrases |
| Marketing | Platform variations, content guidelines |
| Sales | Professional tone, trust language |

### Output Consistency

- Design outputs include brand CSS tokens
- Copy outputs match brand voice
- All outputs reference the same brand profile
- Switching brand mid-project warns user

---

## Notes

- Brand switch affects ALL subsequent agent outputs
- Previous work retains its original brand styling (immutable)
- Agents should confirm brand at start of significant work
- Multiple agents can reference same brand simultaneously
- Brand files are portable - can be shared between projects

---

*Workflow: brand-switching.md | BOF Framework*
