# Social Media Dimensions

Platform-specific dimensions for social media graphics. Design Agent references this when creating social-optimized outputs.

---

## Purpose

Social media platforms display images at specific dimensions and aspect ratios. This reference ensures Design Agent outputs are optimized for each platform's requirements.

---

## Instagram

### Feed Posts

| Format | Dimensions | Aspect Ratio | Notes |
|--------|------------|--------------|-------|
| Square | 1080 x 1080 | 1:1 | Most common, safe choice |
| Portrait | 1080 x 1350 | 4:5 | Maximum vertical space |
| Landscape | 1080 x 566 | 1.91:1 | Wide format, less common |

### Stories & Reels

| Format | Dimensions | Aspect Ratio |
|--------|------------|--------------|
| Stories | 1080 x 1920 | 9:16 |
| Reels | 1080 x 1920 | 9:16 |

### Carousel

- Same dimensions as feed posts
- Up to 10 slides
- Maintain consistent style across slides

---

## LinkedIn

### Feed Posts

| Format | Dimensions | Aspect Ratio |
|--------|------------|--------------|
| Single Image | 1200 x 627 | 1.91:1 |
| Square | 1200 x 1200 | 1:1 |
| Portrait | 1080 x 1350 | 4:5 |

### Carousel (Document)

- 1080 x 1080 or 1080 x 1350
- PDF format recommended
- Up to 300 pages

### Company Page

| Element | Dimensions |
|---------|------------|
| Cover | 1128 x 191 |
| Logo | 300 x 300 |

---

## Twitter/X

### Tweet Images

| Format | Dimensions | Aspect Ratio |
|--------|------------|--------------|
| Single | 1200 x 675 | 16:9 |
| Two Images | 700 x 800 each | 7:8 |
| Four Images | 700 x 800 each | 7:8 |

### Header

- 1500 x 500
- Safe zone in center for profile overlap

---

## Facebook

### Feed Posts

| Format | Dimensions | Aspect Ratio |
|--------|------------|--------------|
| Landscape | 1200 x 630 | 1.91:1 |
| Square | 1200 x 1200 | 1:1 |
| Portrait | 1080 x 1350 | 4:5 |

### Cover Photo

- 820 x 312 (desktop)
- 640 x 360 (mobile)
- Design for both viewports

---

## YouTube

| Element | Dimensions | Notes |
|---------|------------|-------|
| Thumbnail | 1280 x 720 | 16:9, high contrast text |
| Channel Banner | 2560 x 1440 | Safe area: 1546 x 423 |

---

## Pinterest

| Format | Dimensions | Aspect Ratio |
|--------|------------|--------------|
| Standard Pin | 1000 x 1500 | 2:3 |
| Long Pin | 1000 x 2100 | 1:2.1 |
| Square Pin | 1000 x 1000 | 1:1 |

---

## TikTok

| Format | Dimensions | Aspect Ratio |
|--------|------------|--------------|
| Video/Image | 1080 x 1920 | 9:16 |

---

## Best Practices

### Safe Zones

- Keep critical content away from edges (10% margin)
- Account for UI overlays (profile pics, buttons)
- Test on actual platform before finalizing

### File Formats

- PNG for graphics with text
- JPEG for photos (80% quality)
- Keep under 5MB for most platforms

### Text Legibility

- Minimum 16pt equivalent for body text
- High contrast between text and background
- Limit text to 20% of image area (Facebook rule)

---

## Quick Reference Matrix

| Platform | Square | Portrait | Landscape | Stories |
|----------|--------|----------|-----------|---------|
| Instagram | 1080x1080 | 1080x1350 | 1080x566 | 1080x1920 |
| LinkedIn | 1200x1200 | 1080x1350 | 1200x627 | - |
| Twitter/X | - | - | 1200x675 | - |
| Facebook | 1200x1200 | 1080x1350 | 1200x630 | - |
| Pinterest | 1000x1000 | 1000x1500 | - | - |
| TikTok | - | - | - | 1080x1920 |

---

## Design Agent Integration

When a user requests social media content:

1. **Ask which platform(s)** if not specified
2. **Default to square** (1:1) for multi-platform compatibility
3. **Use portrait** (4:5) for maximum engagement on feed
4. **Use 9:16** for Stories/Reels/TikTok content

### Multi-Platform Output

When creating for multiple platforms, provide:

```
Platform-specific versions:
- Instagram Square: 1080 x 1080
- LinkedIn Single: 1200 x 627
- Twitter: 1200 x 675
```

---

*Reference: social-media-dimensions.md | BOF Framework*
