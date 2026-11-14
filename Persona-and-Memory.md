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
facts about a project or the people/bots you work with, and what you're
working on now: current work, decisions, commitments, deadlines and plans
(saved as **Follow-ups**). This is what
lets Bean get more useful over time instead of starting cold every
conversation: **the more Bean knows you, the better it can help.**

But *how* it remembers is the deliberate part. Other harnesses often extract
memory implicitly, in the background, with no visibility into what got kept.
Bean keeps the extraction explicit and the result on display:

- After each message you type, and again when you close a chat, Bean runs an
  **explicit extraction pass** over the conversation (you can also ask it to
  remember something directly). Closing never waits on it, and a turn already
  captured isn't saved twice. In Discord and Teams the same pass runs
  automatically: in a **DM**, facts are saved private to the speaker; in a
  **channel or thread**, Bean waits for a lull, then saves facts for everyone from
  what members said. Each save comes with a **Forget** button (DMs), or a quiet
  🧠 reaction on Discord. `memory off` in a channel (admins) stops channel
  capture.
- Whatever it kept shows as a **Memory updated** receipt in the chat with a
  one-tap **Undo**, and Persona lists it under **Just remembered**. A confirm
  card on every turn would be friction; a visible receipt you can reverse keeps
  the control. Persona's memory list is searchable, shows when each fact was
  saved, and marks private ones with a 🔒.
- Asking Bean to forget something works the same way, in any phrasing or
  language: a tiny intent check decides whether you really asked to remember or
  forget, so a stray word can't delete anything. The receipt lists only what was
  actually deleted (a **Forgot** row with **Undo**), and a fact you just forgot
  isn't re-saved when the chat closes.
- Only what *the speaker said* can be remembered. Bean's own replies, delegate
  output, audio transcripts, and forwarded or quoted text are never evidence,
  and each fact must quote a member's own words — so text from elsewhere can't
  smuggle itself into memory. Guests never trigger capture.
- Saved notes and recalled memories reach the model as **user-role data**,
  never as system instructions, and a memory header says they never authorize
  a tool, an action, or skipping a confirmation — so stored text, including
  text from other speakers, can't carry system authority.
- A fragment can be unreadable on its own ("only in staging after deploys"), so
  a saved fact may carry a short **context label** — a topic built from words in
  the conversation, shown on recall as `[re: …]` and marked as a topic note, not
  your words. A label that doesn't check out is dropped and the fact is still saved.
- A fact can be tagged to a specific project, or left global to you. In a
  shared chat, a fact saved in a DM stays private to that person; channel
  facts are shared and carry the speaker's name (`Alice: …`).
- Small talk, step-by-step task instructions, and anything already remembered
  are filtered out — the bar is what helps Bean follow your work over weeks,
  not everything that was said. A background pass occasionally consolidates
  duplicates and drops follow-ups that have gone stale, also undoable.
- Talking to a live agent counts too: what *you* typed to it can be remembered
  when the chat closes, while the agent's own output is only background
  context, never a source. In a Discord/Teams live session the owner's
  steering is captured privately to the owner; a co-driver's never is.
- Prefer none of it? An **incognito** toggle makes a chat write nothing (no memory, no saved
  history — turning it on also deletes what was already saved), and
  automatic memory can be switched off in Settings (explicit "remember this"
  still works).

Everything that *acts* — notes, skills, sprouts, delegated runs — still
follows **propose, show a card, you confirm.** Memory is the one deliberate
exception, because it is low-stakes, reversible, and shown to you afterward.

---

*Part of the Bean design docs. See [Home](Home) for the full index.*
