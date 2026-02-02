# Component Library

## Purpose

Ready-to-use HTML/CSS components for Design Agent. All components use brand tokens and are responsive by default.

## Usage

1. Copy component code
2. Replace placeholder content
3. Ensure brand tokens are loaded
4. Adjust for specific needs

---

## Buttons

### Primary Button

```html
<button class="btn btn-primary">Call to Action</button>
```

```css
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: var(--brand-space-sm) var(--brand-space-lg);
  font-family: var(--brand-font-body);
  font-weight: var(--brand-font-medium);
  font-size: var(--brand-text-base);
  border-radius: var(--brand-radius-md);
  border: none;
  cursor: pointer;
  transition: all var(--brand-transition-fast);
  min-height: 44px; /* Touch target */
}

.btn-primary {
  background: var(--brand-primary);
  color: var(--brand-text-inverse);
}

.btn-primary:hover {
  background: var(--brand-primary-dark);
}
```

### Secondary Button

```css
.btn-secondary {
  background: transparent;
  color: var(--brand-primary);
  border: 2px solid var(--brand-primary);
}

.btn-secondary:hover {
  background: var(--brand-primary);
  color: var(--brand-text-inverse);
}
```

### Ghost Button

```css
.btn-ghost {
  background: transparent;
  color: var(--brand-text-primary);
}

.btn-ghost:hover {
  background: var(--brand-bg-surface);
}
```

### Button Sizes

```css
.btn-sm {
  padding: var(--brand-space-xs) var(--brand-space-md);
  font-size: var(--brand-text-sm);
  min-height: 36px;
}

.btn-lg {
  padding: var(--brand-space-md) var(--brand-space-xl);
  font-size: var(--brand-text-lg);
  min-height: 52px;
}
```

---

## Cards

### Basic Card

```html
<div class="card">
  <div class="card-body">
    <h3 class="card-title">Card Title</h3>
    <p class="card-text">Card description goes here.</p>
  </div>
</div>
```

```css
.card {
  background: var(--brand-bg-surface);
  border-radius: var(--brand-radius-lg);
  box-shadow: var(--brand-shadow-md);
  overflow: hidden;
}

.card-body {
  padding: var(--brand-space-lg);
}

.card-title {
  font-family: var(--brand-font-heading);
  font-size: var(--brand-text-xl);
  font-weight: var(--brand-font-bold);
  color: var(--brand-text-primary);
  margin-bottom: var(--brand-space-sm);
}

.card-text {
  color: var(--brand-text-secondary);
  line-height: 1.6;
}
```

### Card with Image

```html
<div class="card">
  <img class="card-img" src="image.jpg" alt="Description">
  <div class="card-body">
    <h3 class="card-title">Card Title</h3>
    <p class="card-text">Card description.</p>
    <button class="btn btn-primary">Learn More</button>
  </div>
</div>
```

```css
.card-img {
  width: 100%;
  aspect-ratio: 16/9;
  object-fit: cover;
}
```

### Card Dark Variant

```css
.card-dark {
  background: var(--brand-bg-dark); /* #121212 */
  color: var(--brand-text-inverse);
}

.card-dark .card-title {
  color: var(--brand-text-inverse);
}

.card-dark .card-text {
  color: rgba(255, 255, 255, 0.7);
}
```

---

## Testimonials

### Testimonial Card

```html
<div class="testimonial">
  <blockquote class="testimonial-quote">
    "This product changed everything for us. Highly recommend!"
  </blockquote>
  <div class="testimonial-author">
    <img class="testimonial-avatar" src="avatar.jpg" alt="Jane Doe">
    <div class="testimonial-info">
      <cite class="testimonial-name">Jane Doe</cite>
      <span class="testimonial-role">CEO, Company Inc</span>
    </div>
  </div>
</div>
```

```css
.testimonial {
  padding: var(--brand-space-xl);
  background: var(--brand-bg-surface);
  border-radius: var(--brand-radius-lg);
  border-left: 4px solid var(--brand-primary);
}

.testimonial-quote {
  font-size: var(--brand-text-lg);
  font-style: italic;
  color: var(--brand-text-primary);
  margin-bottom: var(--brand-space-lg);
  line-height: 1.6;
}

.testimonial-quote::before {
  content: '"';
  display: none; /* Quote already in text */
}

.testimonial-author {
  display: flex;
  align-items: center;
  gap: var(--brand-space-md);
}

.testimonial-avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  object-fit: cover;
}

.testimonial-name {
  font-weight: var(--brand-font-bold);
  font-style: normal;
  display: block;
}

.testimonial-role {
  color: var(--brand-text-secondary);
  font-size: var(--brand-text-sm);
}
```

### Testimonial Grid

```css
.testimonial-grid {
  display: grid;
  gap: var(--brand-space-lg);
  grid-template-columns: 1fr;
}

@media (min-width: 768px) {
  .testimonial-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .testimonial-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

---

## Logo Bars

### Client Logo Bar

```html
<section class="logo-bar">
  <p class="logo-bar-title">Trusted by leading companies</p>
  <div class="logo-bar-logos">
    <img src="logo1.svg" alt="Company 1" class="logo-bar-logo">
    <img src="logo2.svg" alt="Company 2" class="logo-bar-logo">
    <img src="logo3.svg" alt="Company 3" class="logo-bar-logo">
    <img src="logo4.svg" alt="Company 4" class="logo-bar-logo">
    <img src="logo5.svg" alt="Company 5" class="logo-bar-logo">
  </div>
</section>
```

```css
.logo-bar {
  text-align: center;
  padding: var(--brand-space-xl) 0;
}

.logo-bar-title {
  color: var(--brand-text-secondary);
  font-size: var(--brand-text-sm);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: var(--brand-space-lg);
}

.logo-bar-logos {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: var(--brand-space-xl);
}

.logo-bar-logo {
  height: 32px;
  width: auto;
  opacity: 0.6;
  filter: grayscale(100%);
  transition: all var(--brand-transition-fast);
}

.logo-bar-logo:hover {
  opacity: 1;
  filter: grayscale(0%);
}
```

---

## CTAs

### Hero CTA

```html
<section class="hero-cta">
  <h1 class="hero-title">Your Compelling Headline</h1>
  <p class="hero-subtitle">Supporting text that explains the value proposition.</p>
  <div class="hero-actions">
    <button class="btn btn-primary btn-lg">Get Started</button>
    <button class="btn btn-secondary btn-lg">Learn More</button>
  </div>
</section>
```

```css
.hero-cta {
  text-align: center;
  padding: var(--brand-space-3xl) var(--brand-space-lg);
  max-width: 800px;
  margin: 0 auto;
}

.hero-title {
  font-family: var(--brand-font-heading);
  font-size: var(--brand-text-3xl);
  font-weight: var(--brand-font-bold);
  color: var(--brand-text-primary);
  margin-bottom: var(--brand-space-md);
}

.hero-subtitle {
  font-size: var(--brand-text-lg);
  color: var(--brand-text-secondary);
  margin-bottom: var(--brand-space-xl);
  line-height: 1.6;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: var(--brand-space-md);
}
```

### Inline CTA

```html
<div class="inline-cta">
  <p class="inline-cta-text">Ready to get started?</p>
  <button class="btn btn-primary">Sign Up Free</button>
</div>
```

```css
.inline-cta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: var(--brand-space-md);
  padding: var(--brand-space-lg);
  background: var(--brand-bg-surface);
  border-radius: var(--brand-radius-lg);
}

.inline-cta-text {
  font-weight: var(--brand-font-medium);
  margin: 0;
}
```

---

## Dark Theme

All components support dark theme by wrapping in `.dark`:

```css
.dark {
  --brand-bg-light: #121212;
  --brand-bg-surface: #1E1E1E;
  --brand-text-primary: #FFFFFF;
  --brand-text-secondary: rgba(255, 255, 255, 0.7);
}
```

```html
<div class="dark">
  <!-- Components automatically adapt -->
</div>
```

---

## Component Checklist

- [ ] Uses CSS tokens (no hardcoded values)
- [ ] Responsive (works at all breakpoints)
- [ ] Touch-friendly (44px minimum targets)
- [ ] Dark theme compatible
- [ ] Accessible (proper contrast, semantic HTML)

---

*Reference: component-library.md | BOF Framework*
