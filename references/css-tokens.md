# CSS Token System

Reference for Design Agent to generate consistent CSS variables from brand profiles.

---

## Purpose

CSS custom properties (tokens) ensure brand consistency across all Design Agent outputs. These variables enable:
- Consistent design language across components
- Easy theme switching between brands
- Dark mode support with proper contrast
- Responsive typography with fluid scaling

---

## Token Categories

### Colors

```css
:root {
  /* Primary palette */
  --brand-primary: {primary-color};
  --brand-primary-light: {lighter-variant};
  --brand-primary-dark: {darker-variant};

  /* Secondary palette */
  --brand-secondary: {secondary-color};
  --brand-secondary-light: {lighter-variant};
  --brand-secondary-dark: {darker-variant};

  /* Accent */
  --brand-accent: {accent-color};

  /* Backgrounds */
  --brand-bg-light: {light-background};
  --brand-bg-dark: #121212;  /* Never pure black */
  --brand-bg-surface: {surface-color};

  /* Text */
  --brand-text-primary: {text-color};
  --brand-text-secondary: {muted-text};
  --brand-text-inverse: {inverse-text};

  /* Semantic */
  --brand-success: #10B981;
  --brand-warning: #F59E0B;
  --brand-error: #EF4444;
  --brand-info: #3B82F6;
}
```

### Typography

```css
:root {
  /* Font families */
  --brand-font-heading: {heading-font}, system-ui, sans-serif;
  --brand-font-body: {body-font}, system-ui, sans-serif;
  --brand-font-mono: {mono-font}, 'Courier New', monospace;

  /* Font sizes - fluid scale using clamp() */
  --brand-text-xs: clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem);
  --brand-text-sm: clamp(0.875rem, 0.8rem + 0.375vw, 1rem);
  --brand-text-base: clamp(1rem, 0.9rem + 0.5vw, 1.125rem);
  --brand-text-lg: clamp(1.125rem, 1rem + 0.625vw, 1.25rem);
  --brand-text-xl: clamp(1.25rem, 1.1rem + 0.75vw, 1.5rem);
  --brand-text-2xl: clamp(1.5rem, 1.25rem + 1.25vw, 2rem);
  --brand-text-3xl: clamp(2rem, 1.5rem + 2.5vw, 3rem);
  --brand-text-4xl: clamp(2.5rem, 2rem + 2.5vw, 4rem);

  /* Font weights */
  --brand-font-normal: 400;
  --brand-font-medium: 500;
  --brand-font-bold: 700;

  /* Line heights */
  --brand-leading-tight: 1.25;
  --brand-leading-normal: 1.5;
  --brand-leading-relaxed: 1.75;
}
```

### Spacing

```css
:root {
  /* Spacing scale - 4px base unit */
  --brand-space-xs: 0.25rem;   /* 4px */
  --brand-space-sm: 0.5rem;    /* 8px */
  --brand-space-md: 1rem;      /* 16px */
  --brand-space-lg: 1.5rem;    /* 24px */
  --brand-space-xl: 2rem;      /* 32px */
  --brand-space-2xl: 3rem;     /* 48px */
  --brand-space-3xl: 4rem;     /* 64px */
  --brand-space-4xl: 6rem;     /* 96px */
}
```

### Borders & Shadows

```css
:root {
  /* Border radius */
  --brand-radius-none: 0;
  --brand-radius-sm: 0.25rem;   /* 4px */
  --brand-radius-md: 0.5rem;    /* 8px */
  --brand-radius-lg: 1rem;      /* 16px */
  --brand-radius-xl: 1.5rem;    /* 24px */
  --brand-radius-full: 9999px;  /* Pill shape */

  /* Border widths */
  --brand-border-thin: 1px;
  --brand-border-medium: 2px;
  --brand-border-thick: 4px;

  /* Shadows - with opacity for consistent layering */
  --brand-shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --brand-shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
  --brand-shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
  --brand-shadow-xl: 0 20px 25px rgba(0, 0, 0, 0.15);
}
```

### Transitions

```css
:root {
  /* Transition durations */
  --brand-duration-fast: 150ms;
  --brand-duration-normal: 300ms;
  --brand-duration-slow: 500ms;

  /* Easing functions */
  --brand-ease-default: cubic-bezier(0.4, 0, 0.2, 1);
  --brand-ease-in: cubic-bezier(0.4, 0, 1, 1);
  --brand-ease-out: cubic-bezier(0, 0, 0.2, 1);
}
```

---

## Dark Theme Guidelines

### Critical Rules

1. **NEVER use pure black (#000000)** as a background
   - Use #121212 for dark backgrounds (standard Material dark surface)
   - Dark gray appears more natural and reduces eye strain

2. **Maintain WCAG AA contrast ratios**
   - Text: 4.5:1 minimum for normal text
   - Large text (18px+ or 14px+ bold): 3:1 minimum
   - Interactive elements: 3:1 minimum

3. **Reduce saturation on dark backgrounds**
   - Bright colors appear harsher on dark backgrounds
   - Reduce saturation by 10-20% for dark mode variants

### Dark Mode Token Overrides

```css
[data-theme="dark"] {
  --brand-bg-light: #121212;
  --brand-bg-surface: #1E1E1E;
  --brand-text-primary: #E0E0E0;
  --brand-text-secondary: #A0A0A0;
  --brand-shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3);
  --brand-shadow-md: 0 4px 6px rgba(0, 0, 0, 0.4);
}
```

---

## Generating Tokens from BRAND.md

### Process

1. **Read BRAND.md** to extract brand colors and fonts
2. **Generate color variants** using HSL adjustments:
   - Light variant: increase lightness by 15%
   - Dark variant: decrease lightness by 15%
3. **Build font stacks** with appropriate fallbacks
4. **Apply values** to token structure
5. **Include tokens** at top of every HTML output

### HSL Variant Generation

```
Primary: #3B82F6 (hsl 217 91% 60%)

Light variant: hsl(217, 91%, 75%)  -> #7EB0FA
Dark variant:  hsl(217, 91%, 45%)  -> #1E5AB8
```

### BRAND.md to Token Mapping

| BRAND.md Field | CSS Token |
|----------------|-----------|
| Primary color | --brand-primary |
| Secondary color | --brand-secondary |
| Accent color | --brand-accent |
| Light Background | --brand-bg-light |
| Dark Background | --brand-bg-dark |
| Surface | --brand-bg-surface |
| Primary Text | --brand-text-primary |
| Secondary Text | --brand-text-secondary |
| Inverse Text | --brand-text-inverse |
| Success | --brand-success |
| Warning | --brand-warning |
| Error | --brand-error |
| Info | --brand-info |
| Heading font | --brand-font-heading |
| Body font | --brand-font-body |
| Monospace font | --brand-font-mono |

---

## Usage Examples

### Button Component

```css
.button-primary {
  background: var(--brand-primary);
  color: var(--brand-text-inverse);
  padding: var(--brand-space-sm) var(--brand-space-md);
  border-radius: var(--brand-radius-md);
  font-family: var(--brand-font-body);
  font-weight: var(--brand-font-medium);
  font-size: var(--brand-text-base);
  transition: background var(--brand-duration-fast) var(--brand-ease-default);
}

.button-primary:hover {
  background: var(--brand-primary-dark);
}
```

### Card Component

```css
.card {
  background: var(--brand-bg-surface);
  border-radius: var(--brand-radius-lg);
  padding: var(--brand-space-lg);
  box-shadow: var(--brand-shadow-md);
}

.card-title {
  font-family: var(--brand-font-heading);
  font-size: var(--brand-text-xl);
  font-weight: var(--brand-font-bold);
  color: var(--brand-text-primary);
  margin-bottom: var(--brand-space-sm);
}

.card-body {
  font-family: var(--brand-font-body);
  font-size: var(--brand-text-base);
  color: var(--brand-text-secondary);
  line-height: var(--brand-leading-normal);
}
```

### Hero Section

```css
.hero {
  background: var(--brand-primary);
  padding: var(--brand-space-4xl) var(--brand-space-xl);
}

.hero-title {
  font-family: var(--brand-font-heading);
  font-size: var(--brand-text-4xl);
  font-weight: var(--brand-font-bold);
  color: var(--brand-text-inverse);
  margin-bottom: var(--brand-space-md);
}

.hero-subtitle {
  font-size: var(--brand-text-xl);
  color: var(--brand-text-inverse);
  opacity: 0.9;
}
```

---

## Design Agent Integration

### Required Practices

1. **ALWAYS include :root token definitions** at top of CSS output
2. **NEVER use hardcoded color values** - use CSS variables
3. **NEVER use hardcoded font sizes** - use token scale
4. **Allow user overrides** by placing custom values before defaults

### Output Template

When generating HTML/CSS, always start with:

```html
<style>
:root {
  /* Colors from active BRAND.md */
  --brand-primary: #...;
  --brand-secondary: #...;
  /* ... all tokens ... */
}

/* Component styles using tokens */
.component {
  color: var(--brand-text-primary);
  /* ... */
}
</style>
```

### Validation Checklist

Before outputting design:
- [ ] All colors use --brand-* variables
- [ ] All fonts use --brand-font-* variables
- [ ] All spacing uses --brand-space-* scale
- [ ] Dark backgrounds are #121212 or darker variant
- [ ] Contrast ratios meet WCAG AA

---

*Reference: css-tokens.md | BOF Framework*
