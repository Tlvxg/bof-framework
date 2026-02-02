# Multi-Agent Coordination Workflow

## When to Use

Complex deliverables requiring multiple agents:
- Marketing campaign (Design + Copy + Marketing)
- Sales sequence (Sales + Copy)
- Brand launch (Design + Copy + Marketing + Sales)
- Content calendar (Marketing + Copy)

## Coordination Patterns

### Pattern 1: Parallel Independent

Agents work simultaneously, outputs combined at end.

**Use when:** Outputs don't depend on each other
**Example:** Instagram post (Design) + Caption (Copy)

```
Task(prompt="Design post...", subagent_type="general-purpose")
Task(prompt="Write caption...", subagent_type="general-purpose")
# Both run in parallel, combine results
```

### Pattern 2: Sequential Dependent

One agent's output feeds into next.

**Use when:** Output A is input for Output B
**Example:** Brand colors (Design) → Sales page copy (Copy)

```
design_result = Task(prompt="Create brand colors...")
# Wait for design
copy_result = Task(prompt="Write copy using these colors: {design_result}")
```

### Pattern 3: Hub and Spoke

One agent creates foundation, others build on it.

**Use when:** Central asset needed by all
**Example:** Brand profile → Design, Copy, Marketing all use it

```
# Hub: Create foundation
brand_result = Task(prompt="Create brand profile...")

# Spoke: All agents use foundation in parallel
Task(prompt="Design using brand: {brand_result}", subagent_type="general-purpose")
Task(prompt="Write copy using brand: {brand_result}", subagent_type="general-purpose")
Task(prompt="Plan marketing using brand: {brand_result}", subagent_type="general-purpose")
```

## Coordination Process

### Step 1: Decompose Request

Break complex request into agent assignments:
- What can run in parallel?
- What must be sequential?
- What's the critical path?

### Step 2: Create Briefs

One brief per agent, noting:
- Dependencies (what they receive from other agents)
- Outputs (what they produce for other agents)
- Coordination points

### Step 3: Execute with Pattern

**For parallel:**
```
# Spawn all at once
design_task = Task(prompt="...", subagent_type="general-purpose")
copy_task = Task(prompt="...", subagent_type="general-purpose")
marketing_task = Task(prompt="...", subagent_type="general-purpose")

# All return together
```

**For sequential:**
```
# Spawn one, wait, spawn next
design_result = Task(...)
copy_result = Task(prompt=f"Using design: {design_result}...")
```

### Step 4: Aggregate and Review

- Collect all outputs
- Check cross-agent consistency
- Review each against brief
- Loop individual agents if needed

## State Management During Coordination

Update STATE.md with:
- Active agents
- Dependencies
- Completion status

```markdown
## Active Coordination

**Campaign:** Black Friday Launch
**Pattern:** Parallel Independent

| Agent | Task | Status | Output |
|-------|------|--------|--------|
| Design | Hero banner | Complete | /outputs/banner.html |
| Copy | Email sequence | In Progress | — |
| Marketing | Social calendar | Pending | — |
```

## Milestone Triggers for Coordinated Work

Save milestone when:
- Full campaign complete (all agents done)
- Major deliverable package done
- Sequence complete (all emails, all posts)

NOT when:
- Single agent finishes
- Partial campaign

---
*Workflow: Multi-Agent Coordination | BOF Framework*
