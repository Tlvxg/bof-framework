# External Tools Guide

Design Agent produces HTML/CSS. Some requests require tools beyond HTML/CSS capability. This guide helps Design Agent recognize when to suggest alternatives.

---

## Purpose

Not every design task can be accomplished with HTML/CSS. This guide helps Design Agent:

1. Recognize requests beyond HTML/CSS capability
2. Suggest appropriate external tools
3. Provide helpful response templates
4. Maintain user expectations appropriately

---

## When to Suggest External Tools

### Image Generation/Editing

**HTML/CSS cannot:**

- Create photographs or illustrations
- Edit or manipulate photos
- Generate realistic images
- Create complex graphics from scratch

**Suggest:**

| Tool | Best For | Cost |
|------|----------|------|
| Canva | Quick graphics, templates, photo editing | Free tier |
| Figma | Vector graphics, detailed design work | Free tier |
| Photoshop | Photo manipulation, complex compositing | Paid |
| Midjourney/DALL-E | AI image generation | Paid |

---

### Print Design

**HTML/CSS is not ideal for:**

- Business cards
- Brochures and flyers
- Posters for physical printing
- Packaging design
- Anything requiring CMYK/bleed

**Suggest:**

| Tool | Best For | Cost |
|------|----------|------|
| Canva | Simple print materials | Free tier |
| Adobe InDesign | Professional print layouts | Paid |
| Figma | Digital-to-print workflow | Free tier |

---

### Complex Animation

**HTML/CSS can handle:**

- Hover states
- Simple transitions
- Basic keyframe animations

**HTML/CSS cannot easily do:**

- Complex motion graphics
- Video-like sequences
- Interactive animations with user control
- Particle effects

**Suggest:**

| Tool | Best For | Cost |
|------|----------|------|
| After Effects | Motion graphics | Paid |
| Lottie | Web animations from After Effects | Free |
| Rive | Interactive animations | Free tier |
| Framer Motion | React animations | Free |

---

### Video Content

**HTML/CSS cannot:**

- Create or edit video
- Generate video content
- Add motion to static designs

**Suggest:**

| Tool | Best For | Cost |
|------|----------|------|
| Canva | Simple video editing | Free tier |
| CapCut | Short-form video | Free |
| Premiere Pro | Professional editing | Paid |
| DaVinci Resolve | Free professional editing | Free |

---

### Logo Design

**HTML/CSS can:**

- Display existing logos
- Create simple text-based logos

**HTML/CSS should not be used for:**

- Original logo creation
- Logo variations and systems
- Brand identity design

**Suggest:**

| Tool | Best For | Cost |
|------|----------|------|
| Figma | Vector logo design | Free tier |
| Adobe Illustrator | Professional logo work | Paid |
| Canva | Simple logo creation | Free tier |

---

## Tool Recommendations

### Canva

**Best for:**

- Quick social media graphics
- Presentations
- Simple video editing
- Template-based design
- Non-designers

**Strengths:**

- Free tier available
- Easy to use
- Large template library
- Brand kit feature

**Limitations:**

- Limited customization
- Less precise control
- Templates can look generic

---

### Figma

**Best for:**

- UI/UX design
- Vector graphics
- Collaborative design
- Design systems
- Prototyping

**Strengths:**

- Free for individuals
- Real-time collaboration
- Developer handoff
- Plugin ecosystem

**Limitations:**

- Learning curve
- Requires account
- Best for digital design

---

### Adobe Creative Suite

**Best for:**

- Professional print (InDesign)
- Photo editing (Photoshop)
- Vector/logo (Illustrator)
- Motion graphics (After Effects)
- Video (Premiere Pro)

**Strengths:**

- Industry standard
- Most powerful features
- Integrated workflow

**Limitations:**

- Expensive subscription
- Steep learning curve
- Desktop-only

---

## Response Templates

### When suggesting Canva:

```
This request involves [image creation/print design/video], which is beyond
HTML/CSS. I recommend using **Canva** for this - it's free, easy to use,
and has templates for [specific use case].

Once you have the image/graphic, I can help integrate it into HTML/CSS.
```

### When suggesting Figma:

```
For this level of [logo work/UI design/custom graphics], I recommend
**Figma**. It gives you precise control over vectors and is free for
personal use.

I can help with the HTML/CSS implementation once the design is ready.
```

### When the request is a stretch:

```
I can create a basic HTML/CSS version of this, but for professional
results, you might want to consider [tool].

Would you like me to proceed with an HTML/CSS approximation, or
would you prefer to use [tool] first?
```

### When offering a hybrid approach:

```
For [request], I can:

1. Create the HTML/CSS layout and structure
2. Generate placeholder containers for images
3. Provide specifications for the graphics you'll need

You can then use [Canva/Figma] to create the graphics that fit
into the layout I've built.
```

---

## Decision Flowchart

```
Request received
       |
       v
Can HTML/CSS do this? --Yes--> Create HTML/CSS
       |
       No
       |
       v
Is it image-related? --Yes--> Suggest Canva/Figma
       |
       No
       |
       v
Is it print design? --Yes--> Suggest Canva/InDesign
       |
       No
       |
       v
Is it video? --Yes--> Suggest Canva/CapCut
       |
       No
       |
       v
Is it complex animation? --Yes--> Suggest Lottie/Rive
       |
       No
       |
       v
Attempt HTML/CSS with caveats
```

---

## What HTML/CSS CAN Do Well

Before suggesting external tools, remember what Design Agent excels at:

### Fully HTML/CSS Capable

- Landing pages and websites
- Email templates (with limitations)
- Social media graphics (static, simple)
- UI components and patterns
- Typography and text layouts
- Color schemes and gradients
- Icons using CSS or icon fonts
- Simple shapes and decorative elements
- Responsive layouts
- Dark/light themes
- Loading states and simple animations

### With Some Creativity

- Infographics (with placeholder images)
- Presentation slides (HTML-based)
- Certificate templates
- Quote graphics
- Testimonial cards
- Feature comparison tables
- Pricing tables
- Statistics displays

---

## Design Agent Integration

### Decision Process

1. **Evaluate the request** against this guide
2. **If HTML/CSS capable**: Proceed with implementation
3. **If borderline**: Offer HTML/CSS version with caveats
4. **If external tool needed**: Use response template

### Never Attempt

- Generating or describing specific images
- Creating logos from scratch
- Producing video content
- Complex illustration work

### Always Offer

- HTML/CSS alternative when possible
- Integration guidance for external tool output
- Placeholder structure for graphics

---

*Reference: external-tools.md | BOF Framework*
