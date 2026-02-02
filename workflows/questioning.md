# Adaptive Questioning Workflow

## Principle

Ask the minimum questions needed to understand the task. Don't interrogate.
Adapt based on what user already provided.

**Goal:** Gather enough context to create a complete brief, no more.

---

## Question Categories

### 1. What (The Task)

**Questions:**
- What do you want to create?
- What's the end goal?
- What problem are you solving?

**Use when:** User request is vague or ambiguous.

**Skip when:** User explicitly stated what they want.

---

### 2. Who (The Audience)

**Questions:**
- Who is this for?
- What do they care about?
- What's their familiarity with your product/service?

**Use when:** Task involves communication, marketing, or sales.

**Skip when:**
- User specified audience
- Brand profile has audience defined
- Task is internal (not user-facing)

---

### 3. Where (The Platform)

**Questions:**
- Where will this be used?
- What format/dimensions are needed?
- Any platform-specific requirements?

**Use when:**
- Task is platform-specific (Instagram, LinkedIn, email)
- Output requires specific format or dimensions
- Distribution channel affects content style

**Skip when:**
- User specified platform
- Output is general-purpose (document, report)

---

### 4. Brand (The Identity)

**Questions:**
- Which brand is this for?
- Do you have existing brand guidelines?
- Any colors, fonts, or style preferences?

**Use when:**
- Design or copywriting work
- User hasn't loaded a brand profile
- Work needs consistent visual/verbal identity

**Skip when:**
- Brand profile already loaded in session
- User referenced existing brand
- Task doesn't require brand consistency

---

### 5. Context (The Situation)

**Questions:**
- What's the background?
- Any constraints I should know?
- Is this part of a larger campaign or standalone?
- Any examples of what you like (or don't)?

**Use when:**
- Complex or unusual request
- Strategic importance unclear
- Multiple valid approaches exist

**Skip when:**
- Straightforward, common task
- Context is obvious from previous work
- User provided background unprompted

---

## Adaptive Logic

### Skip Questions When:

1. **User already provided the info**
   - Parse the request for implicit answers
   - "Create an Instagram post for my fitness brand" = platform + brand stated

2. **Context is obvious from session**
   - Previous work in same session provides context
   - Brand profile was loaded earlier

3. **Answer doesn't affect output**
   - Don't ask about audience for an internal document
   - Don't ask about platform for a generic template

### Ask Follow-ups When:

1. **Answer creates new questions**
   - "It's for LinkedIn" -> "Personal post or company page?"

2. **Clarification needed**
   - Ambiguous answer requires specificity

3. **Multiple valid interpretations**
   - "Something professional" could mean many things

### Use AskUserQuestion Tool For:

- Multiple choice decisions (pick A, B, or C)
- Quick yes/no clarifications
- Validation of understanding ("Is this right?")
- Preference selection (tone, style, format options)

### Use Open-ended Questions For:

- Creative direction ("What feeling do you want?")
- Complex requirements ("Tell me more about...")
- User wants to explain (they started elaborating)
- Strategic context ("What's the bigger picture?")

---

## Question Flow Template

### For Simple Requests

```
Got it - you want [restate request].

Quick question: [single most important gap]?

Then I'll get started.
```

### For Medium Requests

```
Based on "[user's request]":

1. [First essential question - most important gap]
2. [Second question - if needed]

Once I have these, I'll create a brief and get the right agent on it.
```

### For Complex Requests

```
This is a multi-part project. Let me understand the scope:

1. [First question about scope/goal]
2. [Second question about audience/platform]
3. [Third question about constraints/preferences]

I may have a few follow-ups based on your answers.
```

### When Context Is Clear

```
I understand you want [X] for [audience] on [platform].

Let me confirm: [Y]?

Ready to proceed.
```

---

## Anti-Patterns

**Never do these:**

1. **Asking 10 questions upfront**
   - Feels like interrogation
   - User loses interest
   - Most answers won't change output significantly

2. **Repeating questions user answered**
   - "What platform?" when they said "Instagram post"
   - Shows you're not listening

3. **Asking about things that don't affect output**
   - Irrelevant questions waste time
   - Only ask what changes the deliverable

4. **Not acknowledging what user said**
   - Always restate understanding before asking more
   - Shows you're processing, not just questioning

5. **Asking about brand when profile is loaded**
   - If brand context exists, use it
   - Only ask if missing or ambiguous

6. **Being overly formal in questions**
   - Match user's communication style
   - Quick questions for quick requests

---

## Examples

### Example 1: Clear Request

**User:** "I need a LinkedIn post announcing our new feature"

**Bad approach:** "Who is your audience? What's the feature? What's your company? What tone?"

**Good approach:** "Got it - LinkedIn announcement. What's the feature, in a sentence?"

*Then proceed with single follow-up if needed.*

---

### Example 2: Vague Request

**User:** "Can you help me with some marketing stuff?"

**Good approach:**
```
Happy to help with marketing. To point you in the right direction:

1. What are you trying to promote or achieve?
2. Any specific platform or format in mind?

We can narrow down from there.
```

---

### Example 3: Multi-part Request

**User:** "I need a full Black Friday campaign - emails, social posts, maybe a landing page"

**Good approach:**
```
Black Friday campaign - nice scope. Let me understand:

1. What's the offer? (discount %, product focus, etc.)
2. Which platforms for social? (Instagram, Twitter, LinkedIn?)
3. Do you have a brand profile loaded, or should I ask about colors/style?

I'll coordinate multiple agents once I have the picture.
```

---

## Integration with Brief Creation

After questioning completes:

1. Synthesize all answers
2. Combine with loaded brand profile (if any)
3. Create brief using @~/.claude/skills/bof/workflows/brief-creation.md
4. Assign to appropriate agent(s)

**Handoff:** Questioning -> Brief Creation -> Agent Assignment

---
*Workflow: Adaptive Questioning | BOF Framework*
