# Pricing Cards

## Purpose

Pricing card templates that use proven pricing psychology. Design Agent uses these for SaaS, services, and product pricing sections.

## Price Anchoring Principles

### The Psychology

1. **Decoy Effect**: Middle option seems better when flanked by extreme options
2. **Anchoring**: First price seen influences perception of others
3. **Loss Aversion**: "Save $X" is more powerful than "Pay $Y"
4. **Social Proof**: "Most Popular" validates the choice

### Best Practices

- Show 3 options (2 seems limited, 4+ is overwhelming)
- Make desired plan visually prominent
- Show annual savings when offering monthly/annual toggle
- Put enterprise/contact last to anchor high value
- Use crossed-out "original" prices sparingly (overused = ignored)

---

## Standard 3-Tier Layout

```html
<section class="pricing">
  <div class="pricing-header">
    <h2 class="pricing-title">Simple, Transparent Pricing</h2>
    <div class="pricing-toggle">
      <span class="pricing-toggle-label">Monthly</span>
      <button class="pricing-toggle-switch" role="switch" aria-checked="false">
        <span class="pricing-toggle-slider"></span>
      </button>
      <span class="pricing-toggle-label">Annual <span class="pricing-badge">Save 20%</span></span>
    </div>
  </div>

  <div class="pricing-grid">
    <!-- Tier 1: Anchor Low -->
    <div class="pricing-card">
      <div class="pricing-card-header">
        <h3 class="pricing-plan">Starter</h3>
        <p class="pricing-description">For individuals getting started</p>
      </div>
      <div class="pricing-price">
        <span class="pricing-currency">$</span>
        <span class="pricing-amount">9</span>
        <span class="pricing-period">/month</span>
      </div>
      <ul class="pricing-features">
        <li class="pricing-feature">1 user</li>
        <li class="pricing-feature">5 projects</li>
        <li class="pricing-feature">Basic support</li>
        <li class="pricing-feature pricing-feature-disabled">Advanced features</li>
      </ul>
      <button class="btn btn-secondary pricing-cta">Get Started</button>
    </div>

    <!-- Tier 2: Target (Recommended) -->
    <div class="pricing-card pricing-card-featured">
      <div class="pricing-badge-popular">Most Popular</div>
      <div class="pricing-card-header">
        <h3 class="pricing-plan">Professional</h3>
        <p class="pricing-description">For growing teams</p>
      </div>
      <div class="pricing-price">
        <span class="pricing-currency">$</span>
        <span class="pricing-amount">29</span>
        <span class="pricing-period">/month</span>
      </div>
      <ul class="pricing-features">
        <li class="pricing-feature">5 users</li>
        <li class="pricing-feature">Unlimited projects</li>
        <li class="pricing-feature">Priority support</li>
        <li class="pricing-feature">Advanced features</li>
      </ul>
      <button class="btn btn-primary pricing-cta">Get Started</button>
    </div>

    <!-- Tier 3: Anchor High -->
    <div class="pricing-card">
      <div class="pricing-card-header">
        <h3 class="pricing-plan">Enterprise</h3>
        <p class="pricing-description">For large organizations</p>
      </div>
      <div class="pricing-price">
        <span class="pricing-amount">Custom</span>
      </div>
      <ul class="pricing-features">
        <li class="pricing-feature">Unlimited users</li>
        <li class="pricing-feature">Unlimited projects</li>
        <li class="pricing-feature">Dedicated support</li>
        <li class="pricing-feature">Custom integrations</li>
      </ul>
      <button class="btn btn-secondary pricing-cta">Contact Sales</button>
    </div>
  </div>
</section>
```

---

## Pricing Card CSS

```css
.pricing {
  padding: var(--brand-space-3xl) var(--brand-space-lg);
}

.pricing-header {
  text-align: center;
  margin-bottom: var(--brand-space-2xl);
}

.pricing-title {
  font-family: var(--brand-font-heading);
  font-size: var(--brand-text-2xl);
  margin-bottom: var(--brand-space-lg);
}

/* Toggle */
.pricing-toggle {
  display: inline-flex;
  align-items: center;
  gap: var(--brand-space-md);
}

.pricing-toggle-switch {
  width: 48px;
  height: 24px;
  background: var(--brand-bg-surface);
  border-radius: var(--brand-radius-full);
  position: relative;
  cursor: pointer;
  border: none;
}

.pricing-toggle-slider {
  position: absolute;
  top: 2px;
  left: 2px;
  width: 20px;
  height: 20px;
  background: var(--brand-primary);
  border-radius: 50%;
  transition: transform var(--brand-transition-fast);
}

.pricing-toggle-switch[aria-checked="true"] .pricing-toggle-slider {
  transform: translateX(24px);
}

.pricing-badge {
  background: var(--brand-success);
  color: white;
  padding: 2px 8px;
  border-radius: var(--brand-radius-full);
  font-size: var(--brand-text-xs);
  font-weight: var(--brand-font-bold);
}

/* Grid */
.pricing-grid {
  display: grid;
  gap: var(--brand-space-lg);
  grid-template-columns: 1fr;
  max-width: 1200px;
  margin: 0 auto;
}

@media (min-width: 768px) {
  .pricing-grid {
    grid-template-columns: repeat(3, 1fr);
    align-items: start;
  }
}

/* Cards */
.pricing-card {
  background: var(--brand-bg-surface);
  border-radius: var(--brand-radius-lg);
  padding: var(--brand-space-xl);
  position: relative;
}

.pricing-card-featured {
  background: var(--brand-primary);
  color: var(--brand-text-inverse);
  transform: scale(1.05);
  box-shadow: var(--brand-shadow-lg);
}

.pricing-badge-popular {
  position: absolute;
  top: calc(-1 * var(--brand-space-sm));
  left: 50%;
  transform: translateX(-50%);
  background: var(--brand-accent);
  color: white;
  padding: var(--brand-space-xs) var(--brand-space-md);
  border-radius: var(--brand-radius-full);
  font-size: var(--brand-text-xs);
  font-weight: var(--brand-font-bold);
  text-transform: uppercase;
}

.pricing-plan {
  font-family: var(--brand-font-heading);
  font-size: var(--brand-text-xl);
  margin-bottom: var(--brand-space-xs);
}

.pricing-description {
  color: var(--brand-text-secondary);
  font-size: var(--brand-text-sm);
}

.pricing-card-featured .pricing-description {
  color: rgba(255, 255, 255, 0.8);
}

/* Price */
.pricing-price {
  margin: var(--brand-space-lg) 0;
}

.pricing-currency {
  font-size: var(--brand-text-lg);
  vertical-align: super;
}

.pricing-amount {
  font-family: var(--brand-font-heading);
  font-size: var(--brand-text-3xl);
  font-weight: var(--brand-font-bold);
}

.pricing-period {
  color: var(--brand-text-secondary);
}

.pricing-card-featured .pricing-period {
  color: rgba(255, 255, 255, 0.8);
}

/* Features */
.pricing-features {
  list-style: none;
  padding: 0;
  margin: 0 0 var(--brand-space-xl) 0;
}

.pricing-feature {
  padding: var(--brand-space-sm) 0;
  border-bottom: 1px solid var(--brand-bg-light);
}

.pricing-feature::before {
  content: "\2713";
  margin-right: var(--brand-space-sm);
  color: var(--brand-success);
}

.pricing-card-featured .pricing-feature {
  border-color: rgba(255, 255, 255, 0.2);
}

.pricing-card-featured .pricing-feature::before {
  color: white;
}

.pricing-feature-disabled {
  color: var(--brand-text-secondary);
  text-decoration: line-through;
}

.pricing-feature-disabled::before {
  content: "\2717";
  color: var(--brand-text-secondary);
}

/* CTA */
.pricing-cta {
  width: 100%;
}

.pricing-card-featured .pricing-cta {
  background: white;
  color: var(--brand-primary);
}
```

---

## Anchoring Variations

### Crossed-Out Price (Use Sparingly)

```html
<div class="pricing-price">
  <span class="pricing-original">$49</span>
  <span class="pricing-currency">$</span>
  <span class="pricing-amount">29</span>
  <span class="pricing-period">/month</span>
</div>
```

```css
.pricing-original {
  text-decoration: line-through;
  color: var(--brand-text-secondary);
  font-size: var(--brand-text-lg);
  margin-right: var(--brand-space-sm);
}
```

### Value Calculator

```html
<div class="pricing-value">
  <span class="pricing-daily">Less than $1/day</span>
</div>
```

```css
.pricing-value {
  margin-top: var(--brand-space-sm);
}

.pricing-daily {
  font-size: var(--brand-text-sm);
  color: var(--brand-success);
  font-weight: var(--brand-font-medium);
}
```

### Annual Savings Callout

```html
<div class="pricing-savings">
  <span class="pricing-savings-text">Save $60/year</span>
</div>
```

```css
.pricing-savings {
  margin-top: var(--brand-space-xs);
}

.pricing-savings-text {
  font-size: var(--brand-text-sm);
  color: var(--brand-success);
  font-weight: var(--brand-font-bold);
}
```

---

## Feature Comparison Table

For complex products, add a feature comparison table below the cards.

```html
<table class="pricing-comparison">
  <thead>
    <tr>
      <th>Feature</th>
      <th>Starter</th>
      <th>Professional</th>
      <th>Enterprise</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Users</td>
      <td>1</td>
      <td>5</td>
      <td>Unlimited</td>
    </tr>
    <tr>
      <td>Projects</td>
      <td>5</td>
      <td>Unlimited</td>
      <td>Unlimited</td>
    </tr>
    <tr>
      <td>Support</td>
      <td>Email</td>
      <td>Priority</td>
      <td>Dedicated</td>
    </tr>
  </tbody>
</table>
```

```css
.pricing-comparison {
  width: 100%;
  border-collapse: collapse;
  margin-top: var(--brand-space-2xl);
}

.pricing-comparison th,
.pricing-comparison td {
  padding: var(--brand-space-md);
  text-align: center;
  border-bottom: 1px solid var(--brand-bg-surface);
}

.pricing-comparison th {
  font-weight: var(--brand-font-bold);
  background: var(--brand-bg-surface);
}

.pricing-comparison td:first-child {
  text-align: left;
  font-weight: var(--brand-font-medium);
}
```

---

## Dark Theme Pricing

```css
.dark .pricing-card {
  background: var(--brand-bg-surface); /* #1E1E1E */
}

.dark .pricing-card-featured {
  background: var(--brand-primary);
}

.dark .pricing-feature {
  border-color: rgba(255, 255, 255, 0.1);
}

.dark .pricing-comparison th {
  background: #1E1E1E;
}

.dark .pricing-comparison td {
  border-color: rgba(255, 255, 255, 0.1);
}
```

---

## Pricing Psychology Tips

### Order Matters

| Position | Purpose | Example |
|----------|---------|---------|
| Left | Anchor low, establish baseline | $9/mo Starter |
| Center | Target plan, best value | $29/mo Professional |
| Right | Anchor high, make center look reasonable | Custom Enterprise |

### Visual Hierarchy

1. **Featured card stands out** - Different background, slight scale
2. **Price is most prominent** - Largest text on card
3. **CTA buttons differ** - Primary on featured, secondary on others
4. **"Most Popular" badge** - Social proof above featured

### Psychological Triggers

- **"Save X%"** on annual toggle creates urgency
- **"Most Popular"** reduces decision paralysis
- **Enterprise "Contact Sales"** anchors high value
- **Limited features on low tier** motivates upgrade

---

## Pricing Checklist

- [ ] 3 tiers with clear differentiation
- [ ] Middle tier is visually emphasized
- [ ] Annual savings shown if applicable
- [ ] Feature lists are scannable
- [ ] CTAs are clear and consistent
- [ ] Mobile responsive (stacks on small screens)
- [ ] Uses brand tokens throughout
- [ ] Dark theme support included

---

*Reference: pricing-cards.md | BOF Framework*
