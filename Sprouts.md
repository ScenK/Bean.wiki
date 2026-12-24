# Sprouts

> Human as planner, AI harness as executor. Once a plan is fixed, Bean can run
> it reliably on a schedule — no one watching.

## The idea

The new AI workflow splits the work: **you plan, the coding agent executes.**
Once a plan is fixed — a set of steps, a schedule — the execution side can be
handed off entirely and delivered reliably by the harness, without you in the
loop for each run. Sprouts are what make that handoff real for Bean.

## Ways to start a sprout

- **Fixed sprout** — runs on a schedule you set (cron-style), no other input
  needed.
- **To-do driven sprout** — you feed it a running list of to-do items instead
  of a fixed instruction. Each pending to-do runs the sprout's whole step
  pipeline, once per item.
- **Watch sprout** — instead of a clock, it polls a feed or a command's output
  and fires on each *new* item. The check itself calls no model (cheap and
  predictable); new items either just notify you or are queued as to-dos for the
  pipeline. Watches aren't time-accurate — anything that must run at a set
  time is a scheduled sprout.
- **After another sprout** — no clock of its own; it starts, or gets a to-do,
  when another sprout's run finishes (see *Sprouts working together*).

The to-do-driven kind is built for a specific shape of work: **queue during
the day, execute at night.** Drop to-dos into the list while you're working,
and Bean drains the queue on its schedule — you wake up to results instead of
babysitting execution.

## Steps chain, each with its own harness

A sprout is a **pipeline of steps**, and each step can pick its own coding
harness, skill, and model — one step on Claude Code with a review skill, the
next on OpenCode with a different model, etc. Steps come in three kinds:
**delegate** (a coding harness does the work), **chat** (Bean's own brain, no
harness), and **command** (a plain shell check — no model, exit 0 is a pass).

Steps aren't independent: **context carries forward** from one step to the
next, so a pipeline can build on its own prior output rather than each step
starting cold. For a to-do-driven sprout, that chaining is scoped **per
to-do** — one item's steps build on each other, but never leak into the next
item's run.

A delegate step that names no model runs on its CLI's **cheapest** model, not
the top of the list that interactive picks start from: nobody is watching an
unattended run, and a premium default once failed every run on a usage-credit
error. Name a model on a step only when it needs coding or long reasoning.

A delegate step can also be made a **verifier**: **plan mode** lets it only
read (Claude or Codex), and **fresh context** hides every earlier step's
output, memories and session from it. Together they keep a reviewer from being
anchored on, or quietly editing, the work it is judging. Such a step can't
continue another step's session, since that would defeat the isolation.

## Gates, branches, and loops

```mermaid
flowchart LR
  T[Trigger: cron / watch / to-do] --> I[Implement]
  I --> R[Review]
  R -- VERDICT: PASS --> S[Sinks: chat, note, notification]
  R -- FAIL, rounds left --> I
  R -- FAIL, out of rounds --> N[Needs attention]
```

A pipeline doesn't have to run straight through. A step can end with a
**PASS/FAIL verdict** that stops the run, jumps to an earlier step (a bounded
loop — implement, review, fix, review again), or sends it elsewhere; a step
can also **pick one of several paths** by name, and a few steps can run
**alongside** each other in parallel. A later delegate step can also
**continue** an earlier step's agent session instead of starting cold. The
verdict is matched strictly, so an ambiguous answer fails rather than
silently passing — an unattended run should stop and ask for you, not guess.

## Sprouts working together

Separate sprouts often depend on each other: don't deploy while the build is
red, triage once the watcher has found something. Ad-hoc marker files did this
with no expiry, no record of who wrote them and no way for you to overrule
them, so it is now declared on the sprout.

```mermaid
flowchart LR
  A[Sprout A] -- writes --> S[Shared signal]
  S -- guards --> B[Sprout B]
  A -- then: start or queue --> C[Sprout C]
  Y[You] -- pin or override --> S
```

- **Signals** are small named values with an optional lifetime. A sprout may
  only write the ones it declares, and you can pin one so your value holds
  while automated reports wait behind it.
- **Guards** hold a sprout while a signal is, or isn't, a given value. A held
  sprout is shown as blocked rather than logged as a run, so checks don't push
  real runs out of history; you can still run it anyway.
- **Handoffs** let a finished run start another sprout or queue a to-do on it.
  The to-do text is yours, never filled in from the run's output, and chains
  are capped so two sprouts can't loop forever.
- **Groups** can be paused together without editing any of the sprouts.

In chat, Bean can only *propose* setting a signal or pausing a group: you
confirm on a card, from the desktop or your own DM. Signal names and values
stay out of shared channels.

## Status goes back to you

Whether a sprout succeeds or fails, its outcome is delivered to the sinks
you've wired up for it — chat (any number of channels or group
conversations per transport, never your own DM), a saved note, a desktop
notification. You don't
have to open Bean and check; the result comes to you. If every-run chat posts
get noisy, a sprout can post to chat **only when a run needs you** — failed
and needs-attention runs still post, while the note, notification and run
history keep every run. (Notify-only watches ignore the rule, since they'd
otherwise be silenced entirely.) In chat, a successful
run's result is told as a short first-person brief in the persona's voice, with
every link, code block and number kept; if the brief can't be trusted it falls
back to the plain digest, and a sink can be set to always post the digest
verbatim. The run record, note and notification always keep the digest itself,
so the audit trail never depends on a rewrite. Every digest posted to chat also
becomes chat context, so you can ask "what did that sprout say?" and Bean can
answer. A run that
stopped on a failed gate is flagged as needing you rather than as a plain
failure. The **Dashboard** is the read side: every sprout's runs as one
newest-first stream, each opening into a step-by-step timeline.

A sprout can also be opted in to **feed Bean's brain**: its results become
material for Bean's own check-ins (see [Seeds](Persona-and-Memory)). That is the
only route to Home — a sprout never posts there directly, and never DMs you
directly either, so Home stays one voice instead of a stream of raw reports.
A sprout whose sinks break this rule can't be saved until it's repaired, and an
older one that does is flagged as needing fixing rather than delivering a
duplicate. Inbox watching is the typical case:
a built-in read-only email-triage skill checks threads and your sent mail so it
doesn't raise false alarms, and Bean decides what is worth telling you.

A built-in **retro** step can review recent runs and draft improvements to the
skills they used. Those land as proposals in the Skills panel — you approve (or
undo) each one; Bean never rewrites a skill on its own.

## Answering a sprout

A sprout that asks you something ("on autopay? unstar it and I'll stop
asking") shouldn't ask again next run. Every chat post records which sprout
produced it, so as the owner you can **reply to the post** and Bean offers a
to-do card for that sprout carrying your answer and the post you replied to.
The sprout's next run claims its pending answers at the start and hands them
to its first chat or delegate step as quoted data (never to a command step, so
an answer can't become shell input); Run now starts that run immediately. A
sprout with no such step doesn't offer the card, and non-owners are refused —
answers steer unattended work, so they stay with the owner.

When a sprout's failure lands in a chat, Bean takes one turn to read the
sprout and its recent runs, then offers a confirm-first fix card (Run now, a
skill edit, or a sprout edit). It never reruns on its own.

## Stopping a run

A scheduled sprout whose time passed while Bean was closed is **not** run late:
a surprise run at a random hour is worse than a missed one. At startup Bean
moves it to its next slot and says so in Home, pointing at *Run now* if you
want that run anyway.

An unattended run still needs an off switch. You can **stop** a running sprout
from its bubble on the avatar, which ends just that run, or from the Sprouts
panel, which cancels all of that sprout's live runs. Every other sprout is left
alone. The in-flight step is
killed, the run is recorded as failed ("Stopped by you at step N") with a
resume footer, and nothing is delivered to sinks. Pending to-dos stay queued
rather than being discarded, so disable the sprout if you want the queue held.
A stop can't be undone by a gate's jump-back loop — stopping means stopping.

*Nighty elfs, working at night — you harvest what they made while you were
asleep.*

---

*Part of the Bean design docs. See [Home](Home) for the full index.*
