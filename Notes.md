# Notes

> Bean's answer to chat archives: a two-way, versioned note you can save a
> conversation into, and later bring back to pick up exactly where you left
> off.

## The problem

Bean's chat is a **single thread** — there's no history browser, no list of
past conversations to reopen. Most agent products solve "chat archive" by
keeping every past thread around and letting you scroll back into any of
them.

Bean deliberately doesn't do that. Chat archives are useful, but they also
invite carrying stale context forward, and most harnesses already split
conversation history out of the coding harness itself. Bean's take: don't
archive every thread — **distill** the ones worth keeping.

## Two-way notes
<img width="572" height="679" alt="Screenshot 2026-07-17 at 11 16 51 AM" src="https://github.com/user-attachments/assets/66379644-eda4-4710-a72e-5aef7db66808" />
<img width="1080" height="763" alt="Screenshot 2026-07-17 at 11 15 27 AM" src="https://github.com/user-attachments/assets/94d07640-0a96-46c9-a7d6-85d3681a4459" />

A note is a **versioned, saved distillation** of a conversation, not a raw
transcript:

- **Save** — while talking with Bean, ask it to save the conversation (or let
  a substantive discussion wind down) and Bean summarizes it into a note. You
  confirm before anything is written.
- **Bring back** — later, when you want to keep working on that idea, you
  link the saved note back into a new conversation. Its content seeds the
  chat so Bean picks up the thread with full context.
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
from the desktop app (or vice versa).

---

*Part of the Bean design docs. See [Home](Home) for the full index.*
