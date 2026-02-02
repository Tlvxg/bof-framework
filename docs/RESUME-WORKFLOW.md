# Resume Workflow

## Principle

Work can be paused and resumed at any milestone without loss.
STATE.md + PROGRESS.md + MILESTONES.md together enable this.

These three files form a complete picture:
- STATE.md: Where we are right now (current session)
- PROGRESS.md: What's done and pending (all time)
- MILESTONES.md: Significant completed work (archive)

---

## Resume Types

### 1. Resume Current Session

User returns to continue active work within the same session or shortly after.

**Steps:**
1. Read STATE.md for current position
2. Check "Quick Resume" section for next action
3. Load context stack from STATE.md
4. Continue from where stopped

**Example:**
```
User: "Where were we?"

Leader reads STATE.md:
- Active Brief: briefs/q1-carousel.md
- Assigned Agent: Design Agent
- Quick Resume: "Complete the Instagram carousel - 3 of 5 slides done"

Leader responds: "You were working on an Instagram carousel.
3 slides are done. Ready to continue with slide 4?"
```

---

### 2. Resume from Milestone

User wants to continue from specific completed work.

**Steps:**
1. Read MILESTONES.md to find target milestone
2. Load milestone's deliverables for context
3. Review "Resume Context" section in milestone
4. Create new brief building on milestone
5. Continue building on completed work

**Example:**
```
User: "I want to create more content like that Q1 campaign"

Leader reads MILESTONES.md:
- Finds M-003: Q1 Social Campaign
- Reviews deliverables: 5 Instagram posts, 3 Twitter threads
- Checks Resume Context: Brand profile, original brief

Leader responds: "Found your Q1 Social Campaign (M-003).
It included 5 Instagram posts and 3 Twitter threads.
What would you like to create next - more social content,
or adapt this for a different channel?"
```

---

### 3. Resume After Long Break

User returns after significant time away (days/weeks).

**Steps:**
1. Read PROGRESS.md for overall status
2. Review recent milestones in MILESTONES.md
3. Check STATE.md for any pending decisions/blockers
4. Leader asks clarifying questions if context unclear
5. Continue or start fresh based on user preference

**Example:**
```
User: "It's been a while - what's the status?"

Leader reads all three files:
- PROGRESS.md: 12 tasks complete, 3 in progress, 5 pending
- MILESTONES.md: Last milestone was brand identity package (2 weeks ago)
- STATE.md: Paused mid-email-sequence, has pending decision

Leader responds: "Welcome back! Here's where things stand:
- Your brand identity package is complete (M-005)
- You were mid-way through a sales email sequence (3/5 emails done)
- There's a pending decision: Should email #4 focus on urgency or social proof?

Want to continue the email sequence, or start something new?"
```

---

## State Files Relationship

```
STATE.md              PROGRESS.md           MILESTONES.md
(current session)     (all tasks)           (completed work)
      |                    |                      |
      |   "What's now?"    |   "What's done?"     |   "What's saved?"
      |                    |                      |
      +--------------------+----------------------+
                           |
                     Resume Point

Resume Current Session: STATE.md -> Quick Resume -> Continue
Resume from Milestone: MILESTONES.md -> Find entry -> Build on it
Resume After Break: PROGRESS.md -> Overview -> Decide direction
```

---

## When State Updates

| Event | STATE.md | PROGRESS.md | MILESTONES.md |
|-------|----------|-------------|---------------|
| Task started | Update current position | Update "In Progress" | - |
| Task completed | Update quick resume | Move to "Completed" | - |
| Milestone reached | Update position | Update counts | Add new entry |
| Session paused | Capture full context | - | - |
| Agent switched | Update assigned agent | - | - |
| Blocker encountered | Add to blockers list | Move to "Blocked" | - |
| Decision pending | Add to pending list | - | - |

---

## Example: Complete Resume Flow

**Scenario:** User returns after a break to continue work.

**1. Leader reads STATE.md:**
```markdown
Active Brand: Acme Corp
Current Task: Sales email sequence
Assigned Agent: Copywriting Agent
Status: Paused

Quick Resume: "Complete sales email sequence - 3/5 emails done"

Pending Decisions:
- [ ] Choose tone for email #4: urgency vs social proof

Context Stack:
- @brands/acme/BRAND.md
- @briefs/sales-email-sequence.md
```

**2. Leader reads PROGRESS.md:**
```markdown
## In Progress
| Task | Agent | Progress |
|------|-------|----------|
| Sales email sequence | Copywriting | 3/5 emails |

## Completed
- [x] Brand voice guide - 2026-01-15
- [x] Welcome email sequence - 2026-01-18
```

**3. Leader summarizes and asks:**
```
"You were working on a 5-email sales sequence for Acme Corp.
3 emails are complete:
- Email 1: Observation
- Email 2: Problem
- Email 3: Trigger

Before continuing with email #4, I need your input:
Should it focus on urgency ('Act now before X') or
social proof ('Others like you have seen Y results')?

Once you decide, I'll have the Copywriting Agent continue."
```

---

## Milestone Save Triggers

**SAVE as milestone when:**
- Complete campaign/sequence finished (not single post)
- Full asset package delivered (not single asset)
- Significant deliverable completed (landing page, not one section)
- Content calendar for period (week/month, not single day)

**Do NOT save as milestone for:**
- Single item in a series (one email of a sequence)
- Partial work (draft, incomplete)
- Iterations (revision 2 of 5)
- Quick tasks (single social post)

**Why this matters:**
- Prevents milestone bloat (too many entries)
- Each milestone is meaningful and resumable
- Quality bar for "significant work"

---

## Templates Reference

Resume workflow relies on these templates from `~/.claude/skills/bof/templates/`:

| Template | Role in Resume | Key Sections |
|----------|---------------|--------------|
| STATE.md | Current session state | Quick Resume, Context Stack, Pending Decisions |
| PROGRESS.md | All-time task tracking | Completed, In Progress, Blocked |
| MILESTONES.md | Significant work archive | Resume Context, Files Created |

---

*Reference: RESUME-WORKFLOW.md | BOF Framework*
