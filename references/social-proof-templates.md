# Social Proof Display Templates

## Purpose

Ready-to-use templates for displaying social proof elements - testimonials, client logos, trust badges. All templates use brand tokens and integrate with Design Agent.

---

## Social Proof Hierarchy

Display social proof in order of impact:

### Tier 1: Highest Impact
- Named testimonials with photo
- Video testimonials
- Case study results with metrics
- Awards and certifications

### Tier 2: Strong Impact
- Named testimonials without photo
- Client logo bars (recognizable brands)
- Aggregate reviews (4.9/5 from 500+ reviews)
- Press mentions

### Tier 3: Supporting Proof
- Anonymous testimonials
- Number of clients served
- Years in business
- Industry affiliations

**Selection guidance:** Use highest-tier proof you have. One Tier 1 testimonial beats five Tier 3 mentions.

---

## Testimonial Card Designs

### Style 1: The Classic Card

**Best for:** Homepage, landing pages, general credibility

```html
<div class="testimonial-card classic">
  <div class="quote-mark">"</div>
  <blockquote class="testimonial-text">
    [Testimonial text - 2-3 sentences max]
  </blockquote>
  <div class="attribution">
    <img src="[photo]" alt="[name]" class="avatar" />
    <div class="details">
      <span class="name">[Full Name]</span>
      <span class="role">[Title], [Company]</span>
    </div>
  </div>
</div>
```

```css
.testimonial-card.classic {
  background: var(--brand-bg-surface);
  border-radius: var(--brand-radius-lg);
  padding: var(--brand-space-xl);
  box-shadow: var(--brand-shadow-sm);
}

.quote-mark {
  font-size: 4rem;
  color: var(--brand-primary);
  opacity: 0.3;
  line-height: 1;
  font-family: Georgia, serif;
}

.testimonial-card.classic .testimonial-text {
  font-size: var(--brand-text-lg);
  line-height: 1.6;
  color: var(--brand-text-primary);
  margin: var(--brand-space-md) 0;
}

.testimonial-card.classic .attribution {
  display: flex;
  align-items: center;
  gap: var(--brand-space-sm);
}

.testimonial-card.classic .avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  object-fit: cover;
}

.testimonial-card.classic .name {
  font-weight: var(--brand-font-bold);
  color: var(--brand-text-primary);
  display: block;
}

.testimonial-card.classic .role {
  font-size: var(--brand-text-sm);
  color: var(--brand-text-secondary);
}
```

### Style 2: The Minimal Card

**Best for:** Sidebars, supporting sections, cleaner designs

```html
<div class="testimonial-card minimal">
  <blockquote class="testimonial-text">
    "[Shorter testimonial - 1-2 sentences]"
  </blockquote>
  <cite class="attribution">
    — [Name], [Company]
  </cite>
</div>
```

```css
.testimonial-card.minimal {
  border-left: 3px solid var(--brand-primary);
  padding-left: var(--brand-space-md);
}

.testimonial-card.minimal .testimonial-text {
  font-style: italic;
  color: var(--brand-text-primary);
  line-height: 1.6;
}

.testimonial-card.minimal .attribution {
  font-size: var(--brand-text-sm);
  color: var(--brand-text-secondary);
  margin-top: var(--brand-space-sm);
  font-style: normal;
}
```

### Style 3: The Featured Card (Large)

**Best for:** Hero sections, above the fold, high-impact placement

```html
<div class="testimonial-card featured">
  <div class="testimonial-content">
    <img src="[large-photo]" alt="[name]" class="featured-photo" />
    <div class="testimonial-body">
      <blockquote class="testimonial-text">
        [Longer testimonial - can be 3-4 sentences]
      </blockquote>
      <div class="attribution">
        <span class="name">[Full Name]</span>
        <span class="role">[Title]</span>
        <span class="company">[Company]</span>
      </div>
      <div class="result-highlight">
        <span class="metric">[Key result metric]</span>
      </div>
    </div>
  </div>
</div>
```

```css
.testimonial-card.featured {
  background: var(--brand-bg-surface);
  border-radius: var(--brand-radius-xl);
  padding: var(--brand-space-2xl);
  box-shadow: var(--brand-shadow-md);
}

.testimonial-card.featured .testimonial-content {
  display: grid;
  grid-template-columns: 200px 1fr;
  gap: var(--brand-space-xl);
  align-items: start;
}

.testimonial-card.featured .featured-photo {
  width: 200px;
  height: 200px;
  border-radius: var(--brand-radius-lg);
  object-fit: cover;
}

.testimonial-card.featured .testimonial-text {
  font-size: var(--brand-text-xl);
  line-height: 1.5;
  color: var(--brand-text-primary);
  margin-bottom: var(--brand-space-lg);
}

.testimonial-card.featured .attribution {
  margin-bottom: var(--brand-space-md);
}

.testimonial-card.featured .name {
  font-weight: var(--brand-font-bold);
  font-size: var(--brand-text-lg);
  display: block;
}

.testimonial-card.featured .role,
.testimonial-card.featured .company {
  color: var(--brand-text-secondary);
  font-size: var(--brand-text-sm);
}

.testimonial-card.featured .metric {
  display: inline-block;
  background: var(--brand-primary);
  color: var(--brand-text-inverse);
  padding: var(--brand-space-xs) var(--brand-space-sm);
  border-radius: var(--brand-radius-sm);
  font-weight: var(--brand-font-bold);
  font-size: var(--brand-text-sm);
}

/* Mobile: Stack vertically */
@media (max-width: 768px) {
  .testimonial-card.featured .testimonial-content {
    grid-template-columns: 1fr;
    text-align: center;
  }

  .testimonial-card.featured .featured-photo {
    width: 120px;
    height: 120px;
    margin: 0 auto;
  }
}
```

### Style 4: The Stats Card

**Best for:** Showing quantifiable results alongside testimonial

```html
<div class="testimonial-card stats">
  <div class="stat-highlight">
    <span class="stat-number">[Number]%</span>
    <span class="stat-label">[What improved]</span>
  </div>
  <blockquote class="testimonial-text">
    "[Brief testimonial about the result]"
  </blockquote>
  <cite class="attribution">
    [Name], [Company]
  </cite>
</div>
```

```css
.testimonial-card.stats {
  text-align: center;
  padding: var(--brand-space-xl);
  background: var(--brand-bg-surface);
  border-radius: var(--brand-radius-lg);
}

.testimonial-card.stats .stat-number {
  font-size: 3rem;
  font-weight: var(--brand-font-bold);
  color: var(--brand-primary);
  display: block;
  line-height: 1;
}

.testimonial-card.stats .stat-label {
  font-size: var(--brand-text-sm);
  color: var(--brand-text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  display: block;
  margin-top: var(--brand-space-xs);
}

.testimonial-card.stats .testimonial-text {
  font-style: italic;
  color: var(--brand-text-primary);
  margin: var(--brand-space-lg) 0;
  line-height: 1.6;
}

.testimonial-card.stats .attribution {
  font-size: var(--brand-text-sm);
  color: var(--brand-text-secondary);
  font-style: normal;
}
```

### Style 5: The Video Testimonial Card

**Best for:** High engagement, maximum credibility

```html
<div class="testimonial-card video">
  <div class="video-container">
    <video poster="[thumbnail]" controls>
      <source src="[video-url]" type="video/mp4">
    </video>
    <button class="play-button" aria-label="Play video testimonial">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
        <path d="M8 5v14l11-7z"/>
      </svg>
    </button>
  </div>
  <div class="video-info">
    <span class="name">[Name]</span>
    <span class="role">[Title], [Company]</span>
    <span class="duration">[X:XX]</span>
  </div>
</div>
```

```css
.testimonial-card.video {
  background: var(--brand-bg-surface);
  border-radius: var(--brand-radius-lg);
  overflow: hidden;
}

.testimonial-card.video .video-container {
  position: relative;
  aspect-ratio: 16/9;
  background: var(--brand-bg-dark);
}

.testimonial-card.video video {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.testimonial-card.video .play-button {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: var(--brand-primary);
  color: var(--brand-text-inverse);
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform var(--brand-transition-fast);
}

.testimonial-card.video .play-button:hover {
  transform: translate(-50%, -50%) scale(1.1);
}

.testimonial-card.video .video-info {
  padding: var(--brand-space-md);
  display: flex;
  align-items: center;
  gap: var(--brand-space-sm);
  flex-wrap: wrap;
}

.testimonial-card.video .name {
  font-weight: var(--brand-font-bold);
}

.testimonial-card.video .role {
  color: var(--brand-text-secondary);
  font-size: var(--brand-text-sm);
}

.testimonial-card.video .duration {
  margin-left: auto;
  font-size: var(--brand-text-sm);
  color: var(--brand-text-secondary);
}
```

### Style 6: The Social Proof Card (Reviews)

**Best for:** Aggregate review display, star ratings

```html
<div class="testimonial-card social-proof">
  <div class="rating">
    <div class="stars" aria-label="5 out of 5 stars">
      <span class="star filled">&#9733;</span>
      <span class="star filled">&#9733;</span>
      <span class="star filled">&#9733;</span>
      <span class="star filled">&#9733;</span>
      <span class="star filled">&#9733;</span>
    </div>
    <span class="rating-text">4.9 out of 5</span>
  </div>
  <p class="review-count">Based on [X]+ reviews</p>
  <div class="review-sources">
    <img src="google.svg" alt="Google Reviews" />
    <img src="trustpilot.svg" alt="Trustpilot" />
    <img src="g2.svg" alt="G2" />
  </div>
</div>
```

```css
.testimonial-card.social-proof {
  text-align: center;
  padding: var(--brand-space-lg);
  background: var(--brand-bg-surface);
  border-radius: var(--brand-radius-lg);
}

.testimonial-card.social-proof .stars {
  display: flex;
  justify-content: center;
  gap: 2px;
  margin-bottom: var(--brand-space-xs);
}

.testimonial-card.social-proof .star {
  font-size: 1.5rem;
  color: var(--brand-text-secondary);
}

.testimonial-card.social-proof .star.filled {
  color: #F59E0B; /* Gold - universal star color */
}

.testimonial-card.social-proof .rating-text {
  font-weight: var(--brand-font-bold);
  font-size: var(--brand-text-lg);
}

.testimonial-card.social-proof .review-count {
  color: var(--brand-text-secondary);
  font-size: var(--brand-text-sm);
  margin: var(--brand-space-sm) 0;
}

.testimonial-card.social-proof .review-sources {
  display: flex;
  justify-content: center;
  gap: var(--brand-space-md);
  margin-top: var(--brand-space-md);
}

.testimonial-card.social-proof .review-sources img {
  height: 24px;
  width: auto;
  opacity: 0.6;
  filter: grayscale(100%);
}
```

---

## Testimonial Grid Layouts

### 3-Column Grid

Standard layout for multiple testimonials:

```css
.testimonial-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--brand-space-lg);
}

@media (max-width: 1024px) {
  .testimonial-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .testimonial-grid {
    grid-template-columns: 1fr;
  }
}
```

### Masonry Layout

For testimonials of varying lengths:

```css
.testimonial-masonry {
  columns: 3;
  column-gap: var(--brand-space-lg);
}

.testimonial-masonry .testimonial-card {
  break-inside: avoid;
  margin-bottom: var(--brand-space-lg);
}

@media (max-width: 1024px) {
  .testimonial-masonry {
    columns: 2;
  }
}

@media (max-width: 640px) {
  .testimonial-masonry {
    columns: 1;
  }
}
```

### Carousel/Slider

For limited space or mobile:

```css
.testimonial-carousel {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  gap: var(--brand-space-md);
  padding-bottom: var(--brand-space-md);
  -webkit-overflow-scrolling: touch;
}

.testimonial-carousel .testimonial-card {
  flex: 0 0 300px;
  scroll-snap-align: start;
}

/* Hide scrollbar but keep functionality */
.testimonial-carousel::-webkit-scrollbar {
  display: none;
}

.testimonial-carousel {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
```

### Featured + Supporting Layout

One large testimonial with smaller supporting ones:

```html
<div class="testimonial-featured-layout">
  <div class="primary">
    <!-- Featured card -->
  </div>
  <div class="supporting">
    <!-- 2-3 smaller cards -->
  </div>
</div>
```

```css
.testimonial-featured-layout {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: var(--brand-space-lg);
}

.testimonial-featured-layout .supporting {
  display: flex;
  flex-direction: column;
  gap: var(--brand-space-md);
}

@media (max-width: 768px) {
  .testimonial-featured-layout {
    grid-template-columns: 1fr;
  }
}
```

---

## Logo Bar Patterns

### Style 1: Simple Row

**Best for:** "Trusted by" sections, footer, minimal design

```html
<section class="logo-bar simple">
  <p class="logo-bar-label">Trusted by</p>
  <div class="logo-row">
    <img src="[logo1]" alt="[Company 1]" />
    <img src="[logo2]" alt="[Company 2]" />
    <img src="[logo3]" alt="[Company 3]" />
    <img src="[logo4]" alt="[Company 4]" />
    <img src="[logo5]" alt="[Company 5]" />
  </div>
</section>
```

```css
.logo-bar.simple {
  text-align: center;
  padding: var(--brand-space-xl) 0;
}

.logo-bar-label {
  font-size: var(--brand-text-sm);
  color: var(--brand-text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: var(--brand-space-lg);
}

.logo-row {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: var(--brand-space-2xl);
  flex-wrap: wrap;
}

.logo-row img {
  max-height: 40px;
  width: auto;
  filter: grayscale(100%);
  opacity: 0.6;
  transition: all var(--brand-transition-fast);
}

.logo-row img:hover {
  filter: grayscale(0%);
  opacity: 1;
}
```

### Style 2: Marquee/Scrolling

**Best for:** Many logos, dynamic feel, modern SaaS

```html
<section class="logo-bar marquee">
  <p class="logo-bar-label">Trusted by leading companies</p>
  <div class="logo-track">
    <div class="logo-slide">
      <img src="[logo1]" alt="[Company 1]" />
      <img src="[logo2]" alt="[Company 2]" />
      <img src="[logo3]" alt="[Company 3]" />
      <img src="[logo4]" alt="[Company 4]" />
      <img src="[logo5]" alt="[Company 5]" />
      <img src="[logo6]" alt="[Company 6]" />
    </div>
    <!-- Duplicate for seamless loop -->
    <div class="logo-slide" aria-hidden="true">
      <img src="[logo1]" alt="" />
      <img src="[logo2]" alt="" />
      <img src="[logo3]" alt="" />
      <img src="[logo4]" alt="" />
      <img src="[logo5]" alt="" />
      <img src="[logo6]" alt="" />
    </div>
  </div>
</section>
```

```css
.logo-bar.marquee {
  overflow: hidden;
  padding: var(--brand-space-xl) 0;
  text-align: center;
}

.logo-bar.marquee .logo-bar-label {
  margin-bottom: var(--brand-space-lg);
}

.logo-track {
  display: flex;
  animation: marquee 30s linear infinite;
}

.logo-slide {
  display: flex;
  gap: var(--brand-space-2xl);
  padding: 0 var(--brand-space-xl);
  flex-shrink: 0;
}

.logo-slide img {
  height: 32px;
  width: auto;
  filter: grayscale(100%);
  opacity: 0.5;
}

@keyframes marquee {
  0% { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}

/* Pause on hover */
.logo-bar.marquee:hover .logo-track {
  animation-play-state: paused;
}

/* Reduced motion preference */
@media (prefers-reduced-motion: reduce) {
  .logo-track {
    animation: none;
  }

  .logo-bar.marquee {
    overflow-x: auto;
  }
}
```

### Style 3: Grid with Count

**Best for:** Emphasizing quantity of clients

```html
<section class="logo-bar grid-count">
  <div class="count-header">
    <span class="count-number">500+</span>
    <span class="count-label">businesses trust us</span>
  </div>
  <div class="logo-grid">
    <img src="[logo1]" alt="[Company 1]" />
    <img src="[logo2]" alt="[Company 2]" />
    <img src="[logo3]" alt="[Company 3]" />
    <img src="[logo4]" alt="[Company 4]" />
    <img src="[logo5]" alt="[Company 5]" />
    <img src="[logo6]" alt="[Company 6]" />
  </div>
</section>
```

```css
.logo-bar.grid-count {
  text-align: center;
  padding: var(--brand-space-2xl) 0;
}

.count-header {
  margin-bottom: var(--brand-space-xl);
}

.count-number {
  font-size: 3rem;
  font-weight: var(--brand-font-bold);
  color: var(--brand-primary);
  display: block;
  line-height: 1;
}

.count-label {
  font-size: var(--brand-text-lg);
  color: var(--brand-text-secondary);
}

.logo-bar.grid-count .logo-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: var(--brand-space-xl);
  align-items: center;
  justify-items: center;
  max-width: 800px;
  margin: 0 auto;
}

.logo-bar.grid-count .logo-grid img {
  max-height: 40px;
  width: auto;
  filter: grayscale(100%);
  opacity: 0.6;
  transition: all var(--brand-transition-fast);
}

.logo-bar.grid-count .logo-grid img:hover {
  filter: grayscale(0%);
  opacity: 1;
}
```

### Style 4: Dark Background Bar

**Best for:** Breaking up page sections, high contrast

```html
<section class="logo-bar dark">
  <p class="logo-bar-label">As featured in</p>
  <div class="logo-row">
    <img src="[logo1-white]" alt="[Publication 1]" />
    <img src="[logo2-white]" alt="[Publication 2]" />
    <img src="[logo3-white]" alt="[Publication 3]" />
  </div>
</section>
```

```css
.logo-bar.dark {
  background: var(--brand-bg-dark);
  padding: var(--brand-space-xl) var(--brand-space-lg);
  text-align: center;
}

.logo-bar.dark .logo-bar-label {
  color: rgba(255, 255, 255, 0.7);
}

.logo-bar.dark .logo-row {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: var(--brand-space-2xl);
  flex-wrap: wrap;
}

.logo-bar.dark .logo-row img {
  max-height: 32px;
  width: auto;
  opacity: 0.7;
  filter: brightness(0) invert(1); /* Makes logos white */
  transition: opacity var(--brand-transition-fast);
}

.logo-bar.dark .logo-row img:hover {
  opacity: 1;
}
```

---

## Trust Badge Placement

### Badge Types

```html
<!-- Customer Count Badge -->
<div class="trust-badge customers">
  <span class="badge-icon">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
      <path d="M16 11c1.66 0 2.99-1.34 2.99-3S17.66 5 16 5c-1.66 0-3 1.34-3 3s1.34 3 3 3zm-8 0c1.66 0 2.99-1.34 2.99-3S9.66 5 8 5C6.34 5 5 6.34 5 8s1.34 3 3 3zm0 2c-2.33 0-7 1.17-7 3.5V19h14v-2.5c0-2.33-4.67-3.5-7-3.5zm8 0c-.29 0-.62.02-.97.05 1.16.84 1.97 1.97 1.97 3.45V19h6v-2.5c0-2.33-4.67-3.5-7-3.5z"/>
    </svg>
  </span>
  <span class="badge-text">10,000+ customers</span>
</div>

<!-- Star Rating Badge -->
<div class="trust-badge rating">
  <span class="badge-stars">&#9733;&#9733;&#9733;&#9733;&#9733;</span>
  <span class="badge-text">4.9/5 from 500+ reviews</span>
</div>

<!-- Security Badge -->
<div class="trust-badge security">
  <span class="badge-icon">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
      <path d="M18 8h-1V6c0-2.76-2.24-5-5-5S7 3.24 7 6v2H6c-1.1 0-2 .9-2 2v10c0 1.1.9 2 2 2h12c1.1 0 2-.9 2-2V10c0-1.1-.9-2-2-2zm-6 9c-1.1 0-2-.9-2-2s.9-2 2-2 2 .9 2 2-.9 2-2 2zm3.1-9H8.9V6c0-1.71 1.39-3.1 3.1-3.1 1.71 0 3.1 1.39 3.1 3.1v2z"/>
    </svg>
  </span>
  <span class="badge-text">256-bit SSL Encrypted</span>
</div>

<!-- Guarantee Badge -->
<div class="trust-badge guarantee">
  <span class="badge-icon">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
      <path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
    </svg>
  </span>
  <span class="badge-text">30-day money-back guarantee</span>
</div>

<!-- Award Badge -->
<div class="trust-badge award">
  <span class="badge-icon">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 2L9.19 8.63 2 9.24l5.46 4.73L5.82 21 12 17.27 18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2z"/>
    </svg>
  </span>
  <span class="badge-text">Best of 2024 - Industry Awards</span>
</div>
```

```css
.trust-badge {
  display: inline-flex;
  align-items: center;
  gap: var(--brand-space-xs);
  font-size: var(--brand-text-sm);
  color: var(--brand-text-secondary);
}

.trust-badge .badge-icon {
  display: flex;
  color: var(--brand-primary);
}

.trust-badge.rating .badge-stars {
  color: #F59E0B;
  letter-spacing: -2px;
}

.trust-badge.security .badge-icon {
  color: #10B981; /* Green for security */
}

.trust-badge.guarantee .badge-icon {
  color: #10B981;
}

.trust-badge.award .badge-icon {
  color: #F59E0B;
}
```

### Badge Row Layout

```html
<div class="trust-badge-row">
  <div class="trust-badge customers">...</div>
  <div class="trust-badge rating">...</div>
  <div class="trust-badge guarantee">...</div>
</div>
```

```css
.trust-badge-row {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: var(--brand-space-lg);
  padding: var(--brand-space-md) 0;
}

/* Divider style variant */
.trust-badge-row.divided .trust-badge:not(:last-child)::after {
  content: "";
  display: block;
  width: 1px;
  height: 20px;
  background: var(--brand-text-secondary);
  opacity: 0.3;
  margin-left: var(--brand-space-lg);
}

.trust-badge-row.divided .trust-badge {
  display: inline-flex;
  align-items: center;
}
```

### Where to Place Trust Badges

| Location | Badge Type | Purpose |
|----------|-----------|---------|
| Above the fold | Customer count, star rating | Immediate credibility |
| Near CTAs | Security badges, guarantees | Reduce friction |
| Checkout/Forms | Payment security, privacy | Trust at critical moment |
| Footer | Certifications, awards | Comprehensive credibility |
| Sidebar | Client logos, testimonials | Ongoing social proof |
| Pricing page | Guarantee, customer count | Reduce purchase hesitation |

---

## Placement Best Practices

### Homepage

1. **Logo bar below hero** - Immediate credibility after seeing headline
2. **Featured testimonial in hero or just below** - Personal proof
3. **Testimonial section with 3-6 cards** - Volume of proof
4. **Stats/metrics as social proof** - Quantifiable results

```
+----------------------------------+
| Logo                        CTA  |
|                                  |
| Headline + Subheadline           |
| [Primary CTA]                    |
|                                  |
| --- Trusted by: [logos] ---      |  <- Logo bar immediately after hero
|                                  |
| Featured testimonial             |
|                                  |
| [Testimonial] [Testimonial] [T]  |  <- Grid of 3
|                                  |
| Final CTA with guarantee badge   |
+----------------------------------+
```

### Landing Page

1. **Trust badge above fold** - Quick credibility signal
2. **Testimonial near CTA** - Proof right before action
3. **Case study metrics as proof points** - Results focus
4. **Logo bar before final CTA** - Reassurance before conversion

```
+----------------------------------+
| Logo            [Trust Badge]    |  <- Badge visible immediately
|                                  |
| Headline                         |
| [CTA]                            |
|                                  |
| Feature 1  |  Feature 2          |
| Feature 3  |  Feature 4          |
|                                  |
| --- "Testimonial" - Name ---     |  <- Single powerful quote
|                                  |
| [300% increase] [2x revenue]     |  <- Stats cards
|                                  |
| --- Logo bar ---                 |
| [Final CTA] [Guarantee badge]    |
+----------------------------------+
```

### Pricing Page

1. **"Most popular" badge on recommended tier** - Social proof for choice
2. **Customer count near plans** - Shows adoption
3. **Guarantee badge near CTA** - Risk reversal
4. **Short testimonials per tier** (if possible)

### Checkout Page

1. **Security badges prominent** - Critical for trust
2. **Guarantee reminder** - Risk reversal
3. **Trust badge row** - Multiple signals
4. **Minimal testimonial** - Don't distract from completing purchase

---

## Responsive Considerations

### Mobile Adaptations

**Logo bars:**
- Show 2-3 logos, scroll for more
- Or use marquee for continuous scroll
- Minimum height 32px for touch

**Testimonial cards:**
- Single column, full width
- Reduce padding on mobile
- Featured cards stack image above text

**Trust badges:**
- Horizontal scroll or vertical stack
- Keep touch targets 44px+

```css
/* Mobile-specific adjustments */
@media (max-width: 640px) {
  .logo-row {
    gap: var(--brand-space-lg);
  }

  .logo-row img {
    max-height: 28px;
  }

  .testimonial-card {
    padding: var(--brand-space-lg);
  }

  .trust-badge-row {
    flex-direction: column;
    align-items: flex-start;
  }
}
```

### Accessibility Requirements

- **Alt text for all logos and images** - Describe the company name
- **Sufficient color contrast** - 4.5:1 for text, 3:1 for large text
- **Video testimonials have captions** - Required for accessibility
- **Focus states for interactive elements** - Visible keyboard navigation
- **Reduced motion support** - Pause marquee animations

```css
/* Focus states */
.testimonial-card:focus-within {
  outline: 2px solid var(--brand-primary);
  outline-offset: 2px;
}

/* Screen reader only text */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

---

## Integration with Design Agent

When requesting social proof displays, use this format:

**Request format:**
```
Create a [testimonial card/logo bar/trust badge] for:
- Context: [where it will be used - homepage, landing page, checkout]
- Style: [classic/minimal/featured/stats/video/simple/marquee/grid-count]
- Brand: [reference active brand profile]
- Content: [testimonial text, client names, logos, or badge type]
```

**Example requests:**

```
Create a testimonial section for:
- Context: Homepage below hero
- Style: 3-column grid with classic cards
- Brand: Active brand from STATE.md
- Content:
  1. "The results speak for themselves..." - Sarah Chen, CEO, TechCorp
  2. "Doubled our conversion rate..." - Mike Johnson, Marketing, StartupX
  3. "Best decision we made this year..." - Lisa Park, Founder, GrowthCo
```

```
Create a logo bar for:
- Context: Landing page, above fold
- Style: Simple row with grayscale hover effect
- Brand: Active brand
- Logos: Google, Microsoft, Stripe, Shopify, Slack
```

**Design Agent response:**
1. Load social-proof-templates.md
2. Select appropriate template style
3. Apply brand CSS tokens
4. Generate responsive HTML/CSS
5. Validate against design checklist

---

## Quick Reference: Style Selection

| Need | Testimonial Style | Logo Bar Style |
|------|------------------|----------------|
| High impact, above fold | Featured | Simple row |
| Volume of proof | 3-column grid | Grid with count |
| Limited space | Minimal | Marquee |
| Results-focused | Stats card | Grid with count |
| Maximum credibility | Video | Simple row with hover |
| Sidebar/supporting | Minimal | - |
| Modern SaaS feel | Featured or Stats | Marquee |
| Traditional/professional | Classic | Simple row |

---

*Reference: social-proof-templates.md | BOF Framework*
