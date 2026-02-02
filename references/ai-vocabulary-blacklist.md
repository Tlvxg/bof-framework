# AI Vocabulary Blacklist

Words and phrases that signal AI-generated content. Copywriting Agent NEVER uses these in output. All agents reference this for copy validation.

---

## Purpose

AI detectors and human readers quickly spot AI-generated content through overused vocabulary patterns. This blacklist prevents those patterns from appearing in any BOF output.

Every agent MUST check their output against this list before delivery.

---

## The Blacklist

### Overused Transition Words

| Word/Phrase | Why It Fails |
|-------------|--------------|
| delve / delving into | Humans rarely use this word in casual writing |
| moreover | Overly formal, sounds like an essay |
| furthermore | Academic tone, not conversational |
| nevertheless | Stiff, archaic feel |
| henceforth | Nobody talks like this |
| thereby | Legal/academic register |
| therein | Same as above |
| wherein | Formal legal language |
| thus | Overly formal connector |
| hence | Academic essay marker |

### Corporate Buzzwords

| Word/Phrase | Human Alternative |
|-------------|-------------------|
| leverage (verb) | use, apply, build on |
| utilize | use |
| synergy / synergize | working together, combined effect |
| streamline | simplify, speed up, make easier |
| optimize | improve, make better |
| holistic | complete, full, overall |
| robust | strong, reliable, solid |
| seamless | smooth, easy, simple |
| cutting-edge | latest, newest, advanced |
| state-of-the-art | modern, current, top-of-line |
| best-in-class | leading, top-performing |
| world-class | excellent, top-tier |
| scalable | grows with you |

### AI-Signature Phrases

These phrases are dead giveaways of AI-generated content:

| Phrase | What to Do Instead |
|--------|-------------------|
| "In today's fast-paced world..." | Start with the actual point |
| "It's important to note that..." | Just say it |
| "In conclusion..." | Don't announce you're concluding |
| "At the end of the day..." | Get to the point |
| "When it comes to..." | Name the thing directly |
| "In the realm of..." | In [specific field] |
| "In essence..." | [Just state the essence] |
| "Needless to say..." | If needless, don't say it |
| "Without further ado..." | Delete and continue |
| "Let's dive in..." | Start diving |
| "That being said..." | Remove entirely |
| "It goes without saying..." | Then don't say it |
| "In order to..." | To |
| "As such..." | So |
| "With that in mind..." | Skip and continue |
| "It is worth noting that..." | Just note it |

### Fake Enthusiasm

| Word | Problem | Better Option |
|------|---------|---------------|
| absolutely (as emphasis) | Overused filler | Remove or use "yes" |
| definitely | Empty intensifier | Remove or be specific |
| certainly | Sounds uncertain actually | Remove or commit |
| incredibly | Hyperbolic | Use specific metrics |
| extremely | Vague intensity | Use specific metrics |
| truly | Empty emphasis | Remove |
| very | Often unnecessary | Use stronger word or remove |
| really | Often unnecessary | Use stronger word or remove |
| amazing | Overused to meaningless | Be specific about what's good |
| awesome | Overused to meaningless | Be specific about what's good |
| wonderful | Generic positive | Be specific about what's good |
| fantastic | Generic positive | Be specific about what's good |
| exceptional | Generic positive | Be specific about what's good |

### Vague Value Words

| Word/Phrase | What to Say Instead |
|-------------|---------------------|
| foster / fostering | build, grow, create, develop |
| enhance / enhanced | improve, boost, add |
| empower / empowering | help, enable, give [specific ability] |
| elevate / elevated | raise, improve, lift |
| transform / transformative | change, shift, convert |
| revolutionize / revolutionary | change, introduce, update |
| innovative / innovation | new, creative, original approach |
| game-changing | significant, impactful, [be specific] |
| groundbreaking | new, first, unprecedented |
| paradigm shift | major change, new approach |
| disruptive | new approach, different method |
| unlock | enable, allow, give access to |
| unleash | release, enable, start |
| catalyze | start, begin, trigger |

### Passive Hedging

| Phrase | Problem | Fix |
|--------|---------|-----|
| "It is worth noting that..." | Weak intro | Just state the thing |
| "One might argue that..." | Uncommitted | State your position |
| "It could be said that..." | Evasive | Say it directly |
| "There are various ways to..." | Vague | List the specific ways |
| "Many people believe..." | Unsupported claim | Cite source or state opinion |
| "It is widely known..." | Unsupported claim | Cite source or prove it |
| "Studies have shown..." | Which studies? | Cite specific study |
| "Experts say..." | Which experts? | Name them or remove |
| "It's no secret that..." | Cliche | State the fact |
| "The fact of the matter is..." | Filler | State the fact |

### Overused Connectors

| Word | Alternative |
|------|-------------|
| Additionally | Also, And, Plus |
| Subsequently | Then, After, Next |
| Consequently | So |
| Ultimately | In the end, Finally |
| Essentially | At its core, Basically |
| Fundamentally | At its core, Basically |
| Accordingly | So |
| Furthermore | Also, And |
| Henceforth | From now on |
| Notwithstanding | Despite, Even though |

---

## Why These Fail

### Pattern Recognition

AI detectors and humans spot:
- Unusual word frequency (humans rarely say "delve" or "leverage")
- Perfect grammar with no contractions
- Overly formal transitions between ideas
- Vague value propositions without specifics
- Passive voice patterns
- Hedging and fence-sitting language
- Hyperbolic enthusiasm without substance

### Human Writing Patterns

Real human writing:
- Uses contractions naturally (I'm, you're, we'll, don't, can't)
- Mixes sentence lengths (short. Then a medium one. Occasionally longer for detail.)
- Has slight imperfections (intentional fragments. Starting with "And.")
- Takes clear positions instead of hedging
- Uses specific examples and numbers
- Sounds like someone talking

---

## Human Alternative Patterns

| AI Pattern | Human Alternative |
|------------|-------------------|
| "leverage your expertise" | "use what you know" |
| "foster meaningful connections" | "build real relationships" |
| "in today's fast-paced world" | (just start with the point) |
| "It's important to note that..." | (just say it) |
| "utilize this opportunity" | "take this chance" |
| "enhance your experience" | "make it better" |
| "unlock your potential" | "grow your skills" or "get better at" |
| "embark on a journey" | "start" or "begin" |
| "navigate the complexities" | "handle the hard parts" |
| "at the end of the day" | (remove entirely) |
| "robust solution" | "solid fix" or "reliable option" |
| "seamless integration" | "works together easily" |
| "game-changing innovation" | "new approach that [specific benefit]" |
| "empower your team" | "help your team [do specific thing]" |
| "transform your business" | "change how you [specific change]" |

---

## Quick Check

Before outputting any copy, scan for:

- [ ] No words from The Blacklist sections above
- [ ] Uses contractions naturally (I'm, you're, we'll, can't)
- [ ] Active voice dominant (80%+ of sentences)
- [ ] Specific beats vague (numbers, names, details)
- [ ] Short sentences mixed with medium
- [ ] Conversational tone appropriate for brand
- [ ] No throat-clearing intros
- [ ] No hedge phrases

---

## Integration

This blacklist is used by:

- `copywriting-agent.md` - Validates all copy output
- `brand-validation.md` - Universal validation step
- `humanization-checklist.md` - Comprehensive human-sounding check

### Validation Process

1. Write copy
2. Run blacklist scan (Ctrl+F for common offenders)
3. Replace any matches with human alternatives
4. Read aloud - does it sound like a person talking?
5. If yes, proceed. If no, revise.

### When Brand Voice Requires Formal Language

Some brand voices legitimately use formal language. In these cases:

- Still avoid AI-signature phrases (they sound AI, not formal)
- Still avoid vague value words (be specific even in formal register)
- Formal doesn't mean stuffed with buzzwords
- Check: "Would a professional human in this industry actually say this?"

---

*Reference: ai-vocabulary-blacklist.md | BOF Framework*
