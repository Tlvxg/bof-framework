# BOF Session State

<!--
  STATE.md - Tracks current session state for the Business Operations Framework.

  PURPOSE: This file is read when resuming work. It tells the framework:
  - What was being worked on
  - Which agent was active
  - What decisions are pending
  - What context was loaded

  WHEN UPDATED: Automatically by BOF when:
  - Starting a new task
  - Switching agents
  - Pausing work
  - Encountering blockers

  NOTE: This is NOT a progress tracker. For completed work, see PROGRESS.md.
  This captures the *current* state only.
-->

**Last Updated:** {YYYY-MM-DD HH:MM}
**Session ID:** {session-YYYYMMDD-HHMMSS}

---

## Current Position

<!-- What's happening right now in the framework -->

| Field | Value |
|-------|-------|
| Active Brand | {Brand name or "Personal"} |
| Current Task | {Brief description of what's being worked on} |
| Assigned Agent | {design / copywriting / marketing / sales / trust / leader} |
| Status | {In Progress / Paused / Waiting for Input / Blocked} |

---

## Active Brief

<!--
  Reference to the current task brief.
  If no active brief, set to "None - awaiting new task"
-->

@briefs/{current-brief}.md

**Brief Summary:** {One-line description of what the brief asks for}

---

## Pending Decisions

<!--
  Decisions waiting for user input before work can continue.
  Remove items once decisions are made.
-->

- [ ] {Decision 1: e.g., "Choose between dark theme or light theme for landing page"}
- [ ] {Decision 2: e.g., "Confirm target audience for campaign"}
- [ ] {Decision 3: e.g., "Approve color palette before proceeding"}

---

## Blockers

<!--
  Anything preventing progress.
  Unlike pending decisions, these are issues not questions.
-->

| Blocker | Impact | Needs |
|---------|--------|-------|
| {e.g., "Missing logo file"} | {e.g., "Cannot complete header design"} | {e.g., "User to provide logo.svg"} |
| {e.g., "Brand colors undefined"} | {e.g., "Design agent cannot proceed"} | {e.g., "Run brand setup first"} |

---

## Context Stack

<!--
  What files the current agent has loaded for context.
  This enables fresh agents to reload the same context when resuming.
-->

**Loaded by current agent:**
- @brands/{active-brand}/BRAND.md
- @briefs/{current-brief}.md
- @{other-relevant-file}.md

**Agent-specific context:**
- @agents/{agent-name}/AGENT.md
- @{agent-specific-resources}

---

## Quick Resume

<!--
  One-liner that tells a fresh agent exactly what to do next.
  Should be specific and actionable.
-->

**Next action:** {e.g., "Complete the Instagram carousel design for the Q1 campaign - 3 of 5 slides done"}

---

## Session History

<!--
  Brief log of what happened this session.
  Helps maintain continuity across context windows.
-->

| Time | Action | Agent | Outcome |
|------|--------|-------|---------|
| {HH:MM} | {Action taken} | {Agent} | {Result} |
| {HH:MM} | {Action taken} | {Agent} | {Result} |

---

*Auto-updated by BOF. Manual edits will be overwritten.*
