# Layout Patterns

Eye-tracking research shows users scan content in predictable patterns. Design Agent uses these patterns to create high-converting layouts.

---

## Purpose

This reference provides Z-pattern and F-pattern layout templates with copy-paste implementations. Use these patterns to guide user attention toward key actions.

---

## Z-Pattern

### When to Use

- Landing pages with clear CTAs
- Pages with limited content
- Marketing/promotional pages
- Above-the-fold hero sections

### The Pattern

```
+----------------------------------+
| 1. Logo          ->        2. CTA |  <- Top scan (left to right)
|     \                             |
|       \                           |  <- Diagonal (top-right to bottom-left)
|         \                         |
|           \                       |
| 3. Key Visual      ->    4. Action|  <- Bottom scan (left to right)
+----------------------------------+
```

### Implementation

```html
<section class="z-pattern">
  <header class="z-top">
    <div class="z-1">
      <!-- Logo/Brand -->
      <img src="logo.svg" alt="Brand" class="logo">
    </div>
    <div class="z-2">
      <!-- Secondary CTA/Nav -->
      <nav>
        <a href="#features">Features</a>
        <a href="#pricing">Pricing</a>
        <button class="btn-secondary">Sign In</button>
      </nav>
    </div>
  </header>

  <main class="z-middle">
    <!-- Hero content, images, trust signals -->
    <div class="hero-content">
      <h1>Main Headline Here</h1>
      <p>Supporting subheadline with key value proposition.</p>
    </div>
  </main>

  <footer class="z-bottom">
    <div class="z-3">
      <!-- Supporting info -->
      <p class="trust-signal">Trusted by 10,000+ companies</p>
    </div>
    <div class="z-4">
      <!-- PRIMARY CTA - Most important position -->
      <button class="btn-primary">Get Started Free</button>
    </div>
  </footer>
</section>
```

```css
.z-pattern {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  padding: var(--brand-space-xl);
}

.z-top, .z-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.z-middle {
  flex: 1;
  display: grid;
  place-items: center;
  text-align: center;
}

/* Position 1: Logo/Brand Identity */
.z-1 {
  /* Top-left - first thing seen */
}

/* Position 2: Navigation/Secondary CTA */
.z-2 {
  display: flex;
  gap: var(--brand-space-md);
  align-items: center;
}

/* Position 3: Supporting Information */
.z-3 {
  color: var(--brand-text-secondary);
}

/* Position 4: PRIMARY CTA - Most Important */
.z-4 .btn-primary {
  font-size: var(--brand-text-lg);
  padding: var(--brand-space-md) var(--brand-space-xl);
}
```

### Key Placements

| Position | Location | Purpose | Examples |
|----------|----------|---------|----------|
| 1 | Top-left | Brand identity | Logo, company name |
| 2 | Top-right | Navigation, secondary action | Menu, Sign In |
| 3 | Bottom-left | Supporting copy, features | Trust signals, benefits |
| 4 | Bottom-right | **PRIMARY CTA** | Get Started, Buy Now |

---

## F-Pattern

### When to Use

- Content-heavy pages
- Blog posts and articles
- Search results
- Product listings
- Any text-heavy layout

### The Pattern

```
+----------------------------------+
| ################################ |  <- First horizontal scan (full width)
| ##############                   |  <- Second horizontal scan (shorter)
| #                                |
| #  Content continues...          |  <- Vertical scan down left edge
| #                                |
| #                                |
| ##########                       |  <- Occasional horizontal scan
| #                                |
+----------------------------------+
```

### Implementation

```html
<article class="f-pattern">
  <header class="f-top">
    <h1>Main Headline Spans Full Width</h1>
    <p class="lede">Strong opening paragraph gets full attention.
       This is where you hook the reader with your key message.</p>
  </header>

  <div class="f-body">
    <aside class="f-left">
      <!-- Scannable elements in left gutter -->
      <nav class="toc">
        <h2>Contents</h2>
        <ul>
          <li><a href="#section1">Section 1</a></li>
          <li><a href="#section2">Section 2</a></li>
          <li><a href="#section3">Section 3</a></li>
        </ul>
      </nav>
    </aside>

    <main class="f-content">
      <section id="section1">
        <h2>First Section Heading</h2>
        <p>Body content goes here. Users scan less carefully
           as they move down and right.</p>
      </section>

      <section id="section2">
        <h2>Second Section Heading</h2>
        <p>Use subheadings to catch scanning eyes.</p>
        <ul>
          <li>Bullet points</li>
          <li>Draw attention</li>
          <li>Back to content</li>
        </ul>
      </section>
    </main>
  </div>
</article>
```

```css
.f-pattern {
  max-width: 1200px;
  margin: 0 auto;
  padding: var(--brand-space-xl);
}

/* First horizontal scan - maximum impact */
.f-top h1 {
  font-family: var(--brand-font-heading);
  font-size: var(--brand-text-4xl);
  font-weight: var(--brand-font-bold);
  line-height: var(--brand-leading-tight);
  margin-bottom: var(--brand-space-md);
}

/* Second horizontal - strong opening */
.f-top .lede {
  font-size: var(--brand-text-xl);
  color: var(--brand-text-secondary);
  line-height: var(--brand-leading-relaxed);
  max-width: 65ch;
}

.f-body {
  display: grid;
  grid-template-columns: 200px 1fr;
  gap: var(--brand-space-2xl);
  margin-top: var(--brand-space-2xl);
}

/* Left edge - vertical scanning */
.f-left {
  position: sticky;
  top: var(--brand-space-xl);
  align-self: start;
}

.f-left h2,
.f-left h3 {
  font-size: var(--brand-text-sm);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--brand-text-secondary);
}

/* Main content area */
.f-content h2 {
  font-family: var(--brand-font-heading);
  font-size: var(--brand-text-2xl);
  margin-top: var(--brand-space-2xl);
  margin-bottom: var(--brand-space-md);
}

.f-content p {
  line-height: var(--brand-leading-normal);
  margin-bottom: var(--brand-space-md);
}

/* Break up scanning with lists */
.f-content ul {
  padding-left: var(--brand-space-lg);
  margin: var(--brand-space-md) 0;
}

@media (max-width: 768px) {
  .f-body {
    grid-template-columns: 1fr;
  }

  .f-left {
    position: static;
    order: 2;
  }
}
```

### Key Placements

| Zone | Location | Purpose | Examples |
|------|----------|---------|----------|
| Top horizontal | Full width header | Most important headline | H1, key message |
| Second horizontal | Below header | Supporting info | Lede paragraph, byline |
| Left vertical | Left edge, down page | Scannable anchors | Subheadings, icons, bullets |
| Right area | Main content | Detailed content | Body text (users scan less here) |

---

## Combined Patterns

### Hero (Z) + Content (F)

Common landing page structure:

1. Hero section uses Z-pattern
2. Below-fold content uses F-pattern
3. Final CTA section returns to Z-pattern

```html
<!-- Z-pattern hero -->
<section class="hero z-pattern">
  <header class="z-top">
    <div class="z-1"><img src="logo.svg" alt="Brand"></div>
    <nav class="z-2"><!-- nav items --></nav>
  </header>
  <main class="z-middle">
    <h1>Transform Your Business</h1>
    <p>Subheadline with value proposition</p>
  </main>
  <footer class="z-bottom">
    <span class="z-3">Trusted by 10k+ companies</span>
    <button class="z-4 btn-primary">Start Free Trial</button>
  </footer>
</section>

<!-- F-pattern features -->
<section class="features f-pattern">
  <h2>Why Choose Us</h2>
  <p class="lede">Everything you need to succeed.</p>
  <div class="f-body">
    <aside class="f-left">
      <!-- Feature categories -->
    </aside>
    <main class="f-content">
      <!-- Detailed features -->
    </main>
  </div>
</section>

<!-- Z-pattern closing CTA -->
<section class="cta z-pattern">
  <div class="z-middle">
    <h2>Ready to Get Started?</h2>
    <p>Join thousands of happy customers.</p>
  </div>
  <footer class="z-bottom">
    <span class="z-3">No credit card required</span>
    <button class="z-4 btn-primary">Start Your Free Trial</button>
  </footer>
</section>
```

---

## Pattern Selection Guide

| Content Type | Pattern | Reason |
|--------------|---------|--------|
| Landing page hero | Z | Clear CTA path |
| Product page | F + Z | Browse features, then buy |
| Blog/Article | F | Text scanning |
| Pricing page | Z | Compare then convert |
| Dashboard | F | Data scanning |
| Marketing email | Z | Quick scan to CTA |
| About page | F | Story telling |
| Contact page | Z | Quick action needed |

---

## Testing Checklist

Before finalizing any layout:

- [ ] Primary CTA is in high-attention zone (Z-4 or F-top)
- [ ] Headline is in first scan path
- [ ] Left edge has scannable content (F-pattern)
- [ ] Visual flow leads to desired action
- [ ] Mobile layout maintains pattern logic
- [ ] Trust signals near CTAs

---

## Design Agent Integration

When creating layouts:

1. **Ask about content type** to select pattern
2. **Default to Z-pattern** for conversion-focused pages
3. **Default to F-pattern** for content-focused pages
4. **Combine patterns** for full landing pages

### Pattern Application

```
User: "Create a landing page for my SaaS"
Agent: Uses Z-pattern hero + F-pattern features + Z-pattern CTA

User: "Create a blog post layout"
Agent: Uses F-pattern throughout

User: "Create a pricing comparison page"
Agent: Uses Z-pattern with comparison table in middle
```

---

*Reference: layout-patterns.md | BOF Framework*
