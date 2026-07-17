# Skills

> Bean's skill catalog is a central, version-controlled library that any
> delegated harness can draw from — solving skill pollution instead of
> pushing it down to the project or harness level.

<img width="1122" height="832" alt="Screenshot 2026-07-17 at 11 32 44 AM" src="https://github.com/user-attachments/assets/62daef9d-1cb0-4fb0-9dd7-1e3bea16ead9" />


## Built-in + customizable

Skills are a core feature of most coding harnesses, so Bean ships a set of
**built-in skills** for general-purpose work, and lets users add **custom
skills** at any time to expand what Bean can do.

## Why skills live in Bean, not in the project or the harness

Most harnesses let a project (or the harness itself) define its own skills —
often as files dropped into a folder the harness scans. That works fine for
one team, one project. It breaks down once several teams share a codebase:

- **Skill pollution.** Each team defines its own version of, say, "code
  review." Names and descriptions end up nearly identical across teams.
- **Sub-optimal auto-selection.** Skills are triggered/chosen by a coding
  agent's own matching logic. When names and descriptions are that close,
  the agent picks the wrong one — silently.
- **Folder fragmentation.** Different coding agents (OpenCode, Claude Code,
  etc.) organize their skill folders differently, so the same skill has to be
  copied and kept in sync across multiple locations.

Bean's fix: keep the skill catalog **one central, version-controlled place**,
independent of any single project or harness.

- A skill can be **shared across projects**, or **scoped to one project** —
  your choice, not a folder-structure accident.
- Selection isn't left to a harness's fuzzy auto-match. The delegation
  (proposal) card **asks you to pick the skill** for the task, and Bean sends
  that skill's template to the external coding agent explicitly.
- No skill fits? Write a **temporary one-off prompt** for that task instead of
  forcing a mismatched skill.

Net effect: skills stay isolated, versioned, and unambiguous — no cross-team
name collisions, no per-harness folder wrangling, no agent guessing.

## Two skill targets

Every skill declares where it runs:

- **`chat`** — Bean's own orchestration brain answers directly, no
  delegation. Best for general-purpose, lightweight tasks: summarize,
  explain, draft, etc.
- **`terminal`** — Bean delegates the skill (as a template) to the external
  coding agent. This is where the frontier-model harnesses (OpenCode, Claude
  Code, etc.) do the real work.

---

*Part of the Bean design docs. See [Home](Home) for the full index.*
