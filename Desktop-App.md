# Desktop App

> Bean lives in Electron on purpose: a zero-setup Node environment, a
> menu-bar presence instead of a window you have to manage, and full desktop
> UIs for everything a TUI usually makes you fight with.

<img width="296" height="440" alt="Screenshot 2026-07-17 at 11 33 29 AM" src="https://github.com/user-attachments/assets/a1357dc6-8068-4099-9e0f-07adaf78395a" />

_Screenshot — the UI may have changed since._

## Why Electron

Bean ships as an Electron app — a **fully contained, version-controlled Node
environment**. That's a deliberate choice, not a default: you don't need to
set up or maintain a local runtime before Bean works. Install the app, it
runs.

## A menu-bar presence, not a window

Bean is an `LSUIElement` app — no Dock icon, no window chrome by default. It
sits in the **menu bar**, where you control ChatOps channels (start/stop
Discord or Teams from there) and get **auto-updates** without thinking about
it.

The avatar itself is the desktop-pet piece: it can sit at the corner of your
screen, and **dragging a URL from your browser onto it** kicks off a
skill-based delegation immediately — no window to open first, no form to
fill in.

## Delegation, headed

Desktop delegation is different from ChatOps delegation: it launches a
**headed** coding agent (OpenCode / Claude Code) in its own interactive
terminal. You keep working in that terminal exactly like you would running
the CLI yourself — Bean hands off the task, it doesn't hide the tool behind
a black box.

## Real UIs, not a TUI

Projects, notes, skills, sprouts, persona, and chat all get their own
**desktop UI** — find them, edit them, define new ones, from windows built
for the job. That's a deliberate contrast with the TUI most agent harnesses
settle for: a UI you can actually see and click through beats a terminal
menu you have to learn.

## macOS today, more later

Bean is **macOS-only** right now. Being Electron-based means the door to
other platforms is architecturally open — it's a matter of packaging and
platform-specific polish, not a rewrite. **PRs welcome.**

---

*Part of the Bean design docs. See [Home](Home) for the full index.*
