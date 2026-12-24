# Bean — Design & Concepts

<div align="center">
  <img src="https://github.com/ScenK/Bean/blob/main/docs/icon.png?raw=true" alt="Bean app icon" width="128" height="128" />
  <blockquote>I'll do whatever I can suggest; if not, the task is delegated to an external agent.</blockquote>
</div>

Bean is an LSUIElement menu-bar agent app (Electron, built via
`electron-builder`'s `--mac` target) that orchestrates real coding agents. Talk
to it anywhere (desktop, Discord, Teams, etc.), and Bean proposes a run you
review and confirm before anything executes.

These pages capture Bean's **design intent and core concepts** — the *why* behind
the architecture, meant to outlive any single implementation detail.

## Pages

- **[Design Philosophy](Design-Philosophy)** — the two-brain split (mini
  orchestration model + delegated coding harness), why Bean stays out of
  auth/MCP/CLI/permission territory that harnesses already own, and the
  delegation (proposal) card.
- **[Skills](Skills)** — built-in + custom skills, why the catalog lives in
  Bean instead of the project or harness (skill pollution), and the two skill
  targets (`chat` vs `terminal`).
- **[Notes](Notes)** — Bean's answer to chat archives: two-way, versioned
  notes you save a conversation into and later bring back, instead of a
  permanent thread archive (chat history is short-lived).
- **[Sprouts](Sprouts)** — scheduled, to-do-driven, watch-triggered, and
  chained pipelines where each step picks its own harness/skill/model, context chains
  between steps, PASS/FAIL gates branch or loop, and results land back in your
  chat sinks.
- **[Persona & Memory](Persona-and-Memory)** — tune Bean's name and tone, and
  why memory is written per conversation, shown to you, and undoable
  — never saved silently.
- **[ChatOps](ChatOps)** — Discord & Teams surfaces: delegation with
  attribution, ambient channel listening, and a resettable sliding-window
  context.
- **[Core & Shell](Headless-Core)** — why Bean splits into a core (data,
  scheduler, bots, agent runs) and a shell, how a headless `bean-core` runs
  anywhere, and the SSH-only door a desktop shell attaches through.
- **[Desktop App](Desktop-App)** — why Electron, the menu-bar/desktop-pet
  experience, drag-a-URL delegation, headed terminal handoff, the chat window
  (slash commands, live agent mode, history), and full UIs instead of a TUI.

*More pages coming as this is a multi-session effort.*
