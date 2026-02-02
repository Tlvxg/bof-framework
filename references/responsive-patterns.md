# Responsive Patterns

Reference for Design Agent mobile-first responsive patterns.

---

## Purpose

Mobile-first responsive patterns for all Design Agent outputs. Ensures consistent behavior across device sizes.

---

## Breakpoint System

### Standard Breakpoints

| Name | Width | Target Devices |
|------|-------|----------------|
| xs | < 375px | Small phones |
| sm | 375px - 639px | Standard phones |
| md | 640px - 767px | Large phones, small tablets |
| lg | 768px - 1023px | Tablets |
| xl | 1024px - 1279px | Small laptops |
| 2xl | 1280px+ | Desktops |

### CSS Implementation

```css
/* Mobile-first: default styles for smallest screens */
.component { /* mobile styles */ }

@media (min-width: 640px) { /* md+ */ }
@media (min-width: 768px) { /* lg+ */ }
@media (min-width: 1024px) { /* xl+ */ }
@media (min-width: 1280px) { /* 2xl+ */ }
```

---

## Touch Targets

### Minimum Sizes

- Buttons: 44px x 44px minimum
- Links in navigation: 44px height minimum
- Form inputs: 48px height recommended
- Icon buttons: 44px x 44px with padding

### Spacing

- Between touch targets: 8px minimum
- Padding around tappable areas: 12px minimum

---

## Typography Scaling

### Fluid Typography

```css
/* Base: 16px at 375px, scales to 18px at 1280px */
font-size: clamp(1rem, 0.9rem + 0.5vw, 1.125rem);

/* Headings scale more dramatically */
--text-h1: clamp(2rem, 1.5rem + 2.5vw, 3.5rem);
--text-h2: clamp(1.5rem, 1.25rem + 1.25vw, 2.5rem);
--text-h3: clamp(1.25rem, 1.1rem + 0.75vw, 1.75rem);
```

---

## Layout Patterns

### Stack to Grid

```css
.grid {
  display: grid;
  gap: var(--brand-space-md);
  grid-template-columns: 1fr; /* Mobile: stack */
}

@media (min-width: 768px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

@media (min-width: 1024px) {
  .grid { grid-template-columns: repeat(3, 1fr); }
}
```

### Sidebar Collapse

```css
.layout {
  display: flex;
  flex-direction: column;
}

@media (min-width: 1024px) {
  .layout {
    flex-direction: row;
  }
  .sidebar { width: 280px; flex-shrink: 0; }
  .content { flex-grow: 1; }
}
```

### Hero Responsive

```css
.hero {
  padding: var(--brand-space-xl) var(--brand-space-md);
  text-align: center;
}

@media (min-width: 768px) {
  .hero {
    padding: var(--brand-space-3xl) var(--brand-space-xl);
    text-align: left;
  }
}

.hero-title {
  font-size: var(--text-h1);
  margin-bottom: var(--brand-space-md);
}
```

---

## Container Widths

```css
.container {
  width: 100%;
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 var(--brand-space-md);
}

@media (min-width: 640px) {
  .container { padding: 0 var(--brand-space-lg); }
}

@media (min-width: 1024px) {
  .container { padding: 0 var(--brand-space-xl); }
}
```

---

## Image Handling

```css
img {
  max-width: 100%;
  height: auto;
  display: block;
}

/* Responsive aspect ratios */
.aspect-video { aspect-ratio: 16 / 9; }
.aspect-square { aspect-ratio: 1 / 1; }
.aspect-portrait { aspect-ratio: 3 / 4; }

/* Object fit for containers */
.image-cover {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.image-contain {
  width: 100%;
  height: 100%;
  object-fit: contain;
}
```

---

## Navigation Patterns

### Mobile Menu

```css
.nav {
  display: none; /* Hidden on mobile */
}

.nav-toggle {
  display: flex;
  min-width: 44px;
  min-height: 44px;
}

@media (min-width: 768px) {
  .nav {
    display: flex;
  }
  .nav-toggle {
    display: none;
  }
}
```

### Mobile-First Nav Links

```css
.nav-link {
  display: block;
  padding: var(--brand-space-md);
  min-height: 44px;
  line-height: 44px;
}

@media (min-width: 768px) {
  .nav-link {
    display: inline-flex;
    padding: var(--brand-space-sm) var(--brand-space-md);
  }
}
```

---

## Card Patterns

### Responsive Card Grid

```css
.card-grid {
  display: grid;
  gap: var(--brand-space-md);
  grid-template-columns: 1fr;
}

@media (min-width: 640px) {
  .card-grid { grid-template-columns: repeat(2, 1fr); }
}

@media (min-width: 1024px) {
  .card-grid { grid-template-columns: repeat(3, 1fr); }
}

@media (min-width: 1280px) {
  .card-grid { grid-template-columns: repeat(4, 1fr); }
}
```

### Card Component

```css
.card {
  background: var(--brand-bg-surface);
  border-radius: var(--brand-radius-lg);
  padding: var(--brand-space-md);
  box-shadow: var(--brand-shadow-md);
}

@media (min-width: 768px) {
  .card {
    padding: var(--brand-space-lg);
  }
}
```

---

## Form Patterns

### Responsive Form

```css
.form-group {
  margin-bottom: var(--brand-space-md);
}

.form-input {
  width: 100%;
  min-height: 48px;
  padding: var(--brand-space-sm) var(--brand-space-md);
  font-size: var(--brand-text-base);
}

.form-row {
  display: flex;
  flex-direction: column;
  gap: var(--brand-space-md);
}

@media (min-width: 768px) {
  .form-row {
    flex-direction: row;
  }
  .form-row > * {
    flex: 1;
  }
}
```

---

## Button Patterns

```css
.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 44px;
  min-width: 44px;
  padding: var(--brand-space-sm) var(--brand-space-lg);
  font-size: var(--brand-text-base);
  border-radius: var(--brand-radius-md);
  cursor: pointer;
}

/* Full width on mobile */
.button-block {
  width: 100%;
}

@media (min-width: 640px) {
  .button-block {
    width: auto;
  }
}
```

---

## Testing Checklist

- [ ] Works at 375px (iPhone SE)
- [ ] Works at 390px (iPhone 14)
- [ ] Works at 768px (iPad portrait)
- [ ] Works at 1024px (iPad landscape)
- [ ] Works at 1280px+ (desktop)
- [ ] Touch targets are 44px minimum
- [ ] Text is readable without zoom
- [ ] No horizontal scroll
- [ ] Images scale proportionally
- [ ] Navigation is accessible on mobile
- [ ] Forms are usable on touch devices
- [ ] Content hierarchy clear at all sizes

---

## Design Agent Integration

When generating responsive components:

1. **Start mobile-first** - Base styles for 375px
2. **Add breakpoints progressively** - Only add media queries when layout changes
3. **Use CSS tokens** - All spacing via --brand-space-* variables
4. **Test at key breakpoints** - 375px, 768px, 1024px, 1280px
5. **Validate touch targets** - All interactive elements 44px minimum

### Output Template

```html
<style>
  /* Mobile-first base styles */
  .component {
    /* Default (mobile) styles */
  }

  @media (min-width: 768px) {
    .component {
      /* Tablet+ adjustments */
    }
  }

  @media (min-width: 1024px) {
    .component {
      /* Desktop+ adjustments */
    }
  }
</style>
```

---

*Reference: responsive-patterns.md | BOF Framework*
