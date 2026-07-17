# Routines

> Human as planner, AI harness as executor. Once a plan is fixed, Bean can run
> it reliably on a schedule — no one watching.

## The idea

The new AI workflow splits the work: **you plan, the coding agent executes.**
Once a plan is fixed — a set of steps, a schedule — the execution side can be
handed off entirely and delivered reliably by the harness, without you in the
loop for each run. Routines are what make that handoff real for Bean.

## Two kinds of routine

<img width="1237" height="1404" alt="Screenshot 2026-07-17 at 11 29 01 AM" src="https://github.com/user-attachments/assets/173efbdc-9ec8-4fc3-9359-f701cab8134a" />


- **Fixed routine** — runs on a schedule you set (cron-style), no other input
  needed.
- **To-do driven routine** — you feed it a running list of to-do items instead
  of a fixed instruction. Each pending to-do runs the routine's whole step
  pipeline, once per item.

The to-do-driven kind is built for a specific shape of work: **queue during
the day, execute at night.** Drop to-dos into the list while you're working,
and Bean drains the queue on its schedule — you wake up to results instead of
babysitting execution.

## Steps chain, each with its own harness

A routine is a **pipeline of steps**, and each step can pick its own coding
harness, skill, and model — one step on Claude Code with a review skill, the
next on OpenCode with a different model, etc.

Steps aren't independent: **context carries forward** from one step to the
next, so a pipeline can build on its own prior output rather than each step
starting cold. For a to-do-driven routine, that chaining is scoped **per
to-do** — one item's steps build on each other, but never leak into the next
item's run.

## Status goes back to you

Whether a routine succeeds or fails, its outcome is delivered to the sinks
you've wired up for it — a chat channel, a saved note, a desktop notification.
You don't have to open Bean and check; the result comes to you.

*Nighty elfs, working at night — you harvest what they made while you were
asleep.*

---

*Part of the Bean design docs. See [Home](Home) for the full index.*
