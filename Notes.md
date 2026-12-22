# Notes

> Bean's answer to chat archives: a two-way, versioned note you can save a
> conversation into, and later bring back to pick up exactly where you left
> off.

## The problem

Most agent products solve "chat archive" by keeping every past thread around
forever and letting you scroll back into any of them. That invites carrying
stale context forward.

Bean's desktop chat does keep a **short-lived history**: each chat is saved as
you go, listed in a sidebar, and pruned after 90 days. Restored chats are
read-only context — pending cards expire, in-flight work shows as
interrupted, images are dropped — and an **incognito** chat is never saved.
That's a convenience for picking a recent thread back up, not an archive.
When you ask, Bean can keyword-search those saved chats for what was said; only
you can, from your own desktop chat or DM, so past talk never surfaces in a
channel.
Bean's take for anything worth keeping long-term: don't archive every thread —
**distill** the ones that matter.

## Two-way notes

A note is a **versioned, saved distillation** of a conversation, not a raw
transcript:

- **Save** — while talking with Bean, ask it to save the conversation (or let
  a substantive discussion wind down) and Bean summarizes it into a note. You
  confirm before anything is written.
- **Bring back** — later, when you want to keep working on that idea, you
  link the saved note back into a new conversation. Its content seeds the
  chat so Bean picks up the thread with full context. **Continue in chat**
  always opens a fresh chat, so it never lands in a conversation that was
  about something else. **Add to current chat** is the deliberate alternative:
  it puts the note into the chat on screen and sends it to whoever is
  actively handling that chat — the live agent session in agent mode, Bean
  otherwise (including once the agent session has ended).
- **Versioned** — continuing a note and saving again updates it in place: a
  new version, with the prior version kept in history. The note evolves
  instead of forking into duplicates.

## Why this design

**Focus.** Each conversation stays about *one thing*. Instead of one sprawling
thread accumulating every topic you've ever discussed, you save a concept out
to its own note and start fresh for the next one — pulling that note back in
only when you return to it.

**No silent context bloat.** Unlike memories (which are always injected into
every prompt), a note does nothing until you explicitly bring it into a
conversation. Notes hold conversation output — summaries, ideas, open
questions — not durable one-line facts about you; those live elsewhere.

## Works everywhere Bean does

Notes aren't tied to the desktop chat window. Since Bean's core logic is
shared across all its surfaces, a note can be saved from — and continued
in — the **built-in chat** or **any external chatops** (Discord, Teams,
etc.). Start a conversation on Discord, save it as a note, then continue it
from the desktop app (or vice versa). On chatops, notes are owner-only: they
aren't scoped per person, so no one else in a channel can read or change them.

---

*Part of the Bean design docs. See [Home](Home) for the full index.*
