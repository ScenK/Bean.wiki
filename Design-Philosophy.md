# Design Philosophy

> How Bean thinks: a small orchestration brain that decides *what* to do, and a
> real coding agent that does it. This page explains the split, why it exists,
> and what makes Bean different.

## The two brains

Bean deliberately separates **deciding** from **doing**.

### The spirit — Bean's orchestration brain

A small, fast model (today `gpt-5-mini`-class) is the always-on brain behind
every conversation. It reads your message, the persona, the skills/projects
catalog, and memories, and decides *what* should happen — which skill, which
project, which instruction. It does **not** write your code.

Why a mini model:

- **Cost.** The orchestration loop runs on every turn, everywhere you talk to
  Bean. A small model keeps that constant chatter cheap.
- **Speed.** Routing and proposal-building must feel instant. A small model
  answers in the latency budget a chat UI needs.
- **Replaceable.** The orchestration brain is intentionally low-demand. That
  leaves the door open to swap in a **local LLM** later — the routing job is
  simple enough that it doesn't need a frontier model, so Bean can run its brain
  fully on-device without a meaningful quality loss.

### The real brain — the delegation agent

The heavy lifting is delegated to a **battle-proven coding harness** running as
a headless agent:

- **OpenCode** — for multi-model flexibility.
- **Claude Code** — for popularity and ecosystem reach.
- **Codex** — another proven harness, selectable per run.
- **Antigravity (`agy`)** — Google's CLI, for Gemini models; it runs in Terminal
  launches and delegate runs, but not as a live session or a read-only (plan) run.
- *(more harnesses as they prove out)*

When a task needs real work, Bean's spirit proposes a *delegate run* and hands
it to one of these harnesses. That's where the actual reasoning, code, and tool
use happen. Commits and PRs a delegate makes are attributed to Bean, not to your
git identity, so it's clear who wrote them; you can change that name and email
in Settings.

## Why stay out of the harness's job

Auth, MCP, local CLI access, and permission controls are **hard, important, and
already solved** by mature coding harnesses — so Bean deliberately stays out of
that territory instead of reinventing it.

These stay the harness's job, not Bean's:

- **Auth** — provider credentials and sessions.
- **MCP** — Model Context Protocol integrations.
- **Local CLI & tools** — sandboxed command execution.
- **Permission controls** — the confirm/allow model.
- *(and whatever else the harness owns end-to-end)*

This is a deliberate build-vs-defer decision. These subsystems are both
time-consuming to build *and* critical to get right (a permission bug is a
security bug). Letting harnesses that are already hardened in production own
this territory saves the build time **and** the far larger cost of getting
safety-critical plumbing wrong.

## How Bean is different

Unlike agent stacks that ship their own end-to-end runtime, Bean is a **thin,
transparent orchestration layer over harnesses you already trust**. It doesn't
compete with OpenClaw or Hermes on owning the whole stack — it competes on
*orchestration and transparency*, and lets the proven harnesses own execution.

## The delegation (proposal) card

Bean's second signature idea: **nothing runs blind.**

<img width="663" height="644" alt="Screenshot 2026-07-17 at 11 00 58 AM" src="https://github.com/user-attachments/assets/80fd2939-33b9-4bf4-92fb-0c4be038e7e2" />

_Screenshot — the UI may have changed since._

Wherever you talk to Bean — desktop chat, Discord, Teams, etc. — a proposed run
is surfaced as a **delegation card** before anything executes. The card makes every
choice explicit and editable:

- **Prompt** — the exact instruction being sent.
- **Harness** — which coding agent (OpenCode / Claude Code / Codex) will run it.
- **Model** — which model the harness will use.
- **Skill & project** — the context the run is scoped to.

You review, adjust, and confirm. The point isn't a confirmation dialog for its
own sake — it's that the whole decision is *legible and controllable*. No hidden
prompt, no silent model choice, no surprise harness.

---

*Part of the Bean design docs. See [Home](Home) for the full index.*
