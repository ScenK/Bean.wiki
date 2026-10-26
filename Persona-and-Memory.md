# Persona & Memory

> Who Bean is, how it talks, and what it remembers — all tunable, and nothing
> remembered that you can't see and undo.

## Persona: who Bean is

Bean's persona is deliberately small: a **name** and a set of **style
tags** (defaults: `Bean`, "Warm", "Concise", "Direct"). Those tags compose
directly into the system prompt — "a *warm, concise, direct* desktop coding
companion" — so changing them changes how every reply reads, immediately.

This is the "who we are, why we're here" knob: rename Bean, retag its voice,
and the persona panel reshapes tone across every surface — desktop chat,
Discord, Teams — without touching a single skill or prompt.

## Memory: automatic, but visible and undoable

Bean also remembers things about you — stable preferences, working style,
durable facts about a project or the people/bots you work with. This is what
lets Bean get more useful over time instead of starting cold every
conversation: **the more Bean knows you, the better it can help.**

But *how* it remembers is the deliberate part. Other harnesses often extract
memory implicitly, in the background, with no visibility into what got kept.
Bean keeps the extraction explicit and the result on display:

- When you close a chat (or ask it to remember something directly), Bean runs
  an **explicit extraction pass** over that conversation. Closing never waits
  on it. In Discord and Teams Bean remembers only when you ask, and replies
  with a **Forget** button.
- Whatever it kept surfaces as a bubble on the avatar, and Persona lists it
  under **Just remembered** with a one-tap **Undo** for that whole batch. A
  confirm card on every close would be friction; a visible receipt you can
  reverse keeps the control.
- Only what *you typed* can be remembered. Bean's own replies, delegate
  output, and channel chatter are never evidence, and each fact must quote
  your words — so text from elsewhere can't smuggle itself into memory.
- A fact can be tagged to a specific project, or left global to you. In a
  shared chat, a fact saved in a DM stays private to that person; channel
  facts are shared.
- Small talk, one-off task details, and anything already remembered are
  filtered out — the bar is durable and reusable, not everything that was
  said. A background pass occasionally consolidates duplicates, also undoable.
- Prefer none of it? An **incognito** toggle makes a chat write nothing, and
  automatic memory can be switched off in Settings (explicit "remember this"
  still works).

Everything that *acts* — notes, skills, sprouts, delegated runs — still
follows **propose, show a card, you confirm.** Memory is the one deliberate
exception, because it is low-stakes, reversible, and shown to you afterward.

---

*Part of the Bean design docs. See [Home](Home) for the full index.*
