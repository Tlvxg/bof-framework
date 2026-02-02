# Review Loop Workflow

## Principle

Leader reviews EVERY deliverable. If not 100% complete, agent goes back.
Loop until done. No partial deliverables reach user.

## Review Process

### Step 1: Receive Agent Output

Agent completes work and returns with:
- Deliverable(s) created
- Files/paths
- Agent's self-assessment

### Step 2: Review Against Brief

Compare output to brief's success criteria:

**For each criterion:**
- Met? → Check off
- Not met? → Note what's missing
- Partially met? → Note what needs improvement

### Step 3: Quality Checks

**Design outputs:**
- [ ] Matches brand colors/fonts
- [ ] Correct dimensions
- [ ] Text is readable
- [ ] No obvious visual issues
- [ ] Mobile responsive (if applicable)

**Copy outputs:**
- [ ] No AI vocabulary (delve, leverage, etc.)
- [ ] Correct tone for platform
- [ ] Character count within limits
- [ ] Clear call to action
- [ ] Sounds human

**Sales outputs:**
- [ ] Personalized (not generic)
- [ ] Appropriate length
- [ ] Clear value proposition
- [ ] No spam triggers

### Step 4: Decision

**If 100% complete:**
1. Accept deliverable
2. Update PROGRESS.md
3. Return to user with output
4. Check if milestone save needed

**If not complete:**
1. Create feedback brief
2. Spawn agent again with:
   - Original brief
   - Specific feedback on what's missing
   - Previous attempt for reference
3. Return to Step 1

## Feedback Brief Format

```markdown
# Revision Request

**Original Brief:** @{path/to/original/brief.md}
**Previous Attempt:** @{path/to/previous/output}

## What's Missing
- [Specific issue 1]
- [Specific issue 2]

## What's Good
- [Keep this]
- [This works]

## Specific Changes Needed
1. [Change 1]
2. [Change 2]
```

## Loop Limits

- Max 3 iterations per task
- If still incomplete after 3, return to user with status
- User can approve as-is or provide direction

## Anti-Patterns

- Accepting "good enough" work
- Vague feedback ("make it better")
- Not referencing specific criteria
- Looping forever without progress

---
*Workflow: Review Loop | BOF Framework*
