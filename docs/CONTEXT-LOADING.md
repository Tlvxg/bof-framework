# Context Loading Pattern

## Principle

Each agent starts with fresh context containing ONLY what they need.
No accumulated cruft from previous work.

This ensures:
- Agents operate at peak quality without context pollution
- Consistent behavior regardless of session history
- Predictable and manageable context usage
- Each agent specializes effectively

---

## How It Works

### 1. Agent Activation

When Leader delegates to an agent:
1. Leader creates BRIEF.md with task details
2. Agent's AGENT.md is loaded (defines what to read)
3. Agent loads files listed in "Files to Read" section
4. Agent receives the BRIEF.md with task
5. Agent begins work with fresh, focused context

### 2. What Gets Loaded

Each agent's AGENT.md specifies two categories:

**Required Files**
- Must read before any task
- Typically includes brand profile and core references
- Loaded automatically on every activation

**Optional Files**
- Read if relevant to current task
- Loaded conditionally based on brief requirements
- Examples: research docs, previous work samples

### 3. Context Hierarchy

```
ALWAYS LOADED:
+---------------------------+
|   Agent's own AGENT.md    |  <- Defines role and capabilities
+---------------------------+
|   Current BRIEF.md        |  <- Task to complete
+---------------------------+
|   Brand profile           |  <- Brand-specific context (if applicable)
+---------------------------+

CONDITIONALLY LOADED:
+---------------------------+
|   Required files list     |  <- From AGENT.md "Files to Read > Required"
+---------------------------+
|   Optional files          |  <- From AGENT.md "Files to Read > Optional"
|   (when relevant to task) |     Based on brief content
+---------------------------+
```

---

## Implementation

When spawning an agent subagent:

```
1. Read agent's AGENT.md
2. Extract "Files to Read" section
3. Parse Required and Optional lists
4. Load all Required files
5. Check brief for keywords matching Optional file conditions
6. Load relevant Optional files
7. Include current BRIEF.md
8. Spawn agent with this focused context
```

### Fresh Context Benefits

| Benefit | Description |
|---------|-------------|
| No pollution | Agent doesn't see irrelevant work from other agents |
| Consistent | Same input always produces same quality output |
| Predictable | Leader knows exactly what context each agent has |
| Peak quality | Agent can focus entirely on their specialty |

---

## Example

### Design Agent Activation

**Scenario:** Leader assigns Design Agent to create Instagram carousel for Q1 campaign.

**Context Loading:**
1. Loads: Design Agent AGENT.md (role definition)
2. Loads: DESIGN.md (research reference) - from Required list
3. Loads: Brand profile (colors, fonts, identity) - from Required list
4. Loads: Current BRIEF.md (carousel task details)
5. Does NOT load: Sales templates, Marketing playbooks, Copywriting guidelines

**Result:** Design Agent has exactly what it needs - no more, no less.

### Copywriting Agent Activation

**Scenario:** Leader assigns Copywriting Agent to write email sequence.

**Context Loading:**
1. Loads: Copywriting Agent AGENT.md (role definition)
2. Loads: Brand voice guide - from Required list
3. Loads: Messaging frameworks - from Required list
4. Loads: Current BRIEF.md (email sequence task)
5. Does NOT load: Design specs, Marketing calendars, Sales scripts

---

## Context Stack in STATE.md

When work is paused, STATE.md captures the current context:

```markdown
## Context Stack

**Loaded by current agent:**
- @brands/acme/BRAND.md
- @briefs/q1-carousel-brief.md
- @research/DESIGN.md

**Agent-specific context:**
- @agents/design/AGENT.md
- @assets/brand-assets.md
```

This enables a fresh agent to reload the exact same context when resuming work.

---

## Templates Reference

The context loading pattern relies on these templates from `~/.claude/skills/bof/templates/`:

| Template | Role in Context Loading |
|----------|------------------------|
| AGENT.md | Defines "Files to Read" (Required/Optional) |
| BRIEF.md | Contains current task details |
| STATE.md | Captures loaded context for resume |

---

*Reference: CONTEXT-LOADING.md | BOF Framework*
