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

- Bean reviews a conversation as one **episode**, not message by message: after
  a chat has been quiet for about 10 minutes, or sooner when you switch away,
  close it or quit (you can also ask it to remember something directly).
  Closing never waits on it, and lines already reviewed aren't saved twice.
  One model call reads the whole exchange and writes each memory in Bean's own
  words, as a self-contained sentence. In Discord and Teams the same pass runs
  automatically: in a **DM**, facts are saved private to the speaker (per
  turn, since the reply context is gone by the time a lull fires); in a
  **channel or thread**, Bean waits for a lull, then saves facts for everyone
  from what members said. A save is acknowledged lightly — one plain line in a
  DM (no fact text, no buttons); channel capture is silent after a one-time
  notice — and to undo one you just ask Bean to forget it. `memory off` in a channel (admins) stops
  channel capture.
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
- Recall is a selection once memory grows large, so Bean is told when facts
  were left out and can search the rest, then forget what it finds. That works
  only for the owner, in typed desktop chats (not off the record or linked to a
  Discord thread) and their own 1:1 DMs: looking everything up shouldn't be
  open to a room.
- Why synthesis instead of quoting: a single quoted sentence turns into
  fragments ("Done.", "OK"), and can't hold a correction turned into a rule, or
  a plan one person proposed and another accepted. Bean sees every speaker, so
  an "OK" lands next to what it agreed to. The bar is whether it would change
  how Bean helps next week, in another conversation; most episodes save nothing.
- Each memory carries a **kind**: preference, decision, moment or plan (no kind
  means a plain fact). Decisions and moments are kept on purpose, the way an
  attentive assistant's notebook would: it lets Bean say "last time you chose
  …", or remember that a milestone was a good day and how you felt about it. A
  decision stays tied to what it was about ("for triage, you chose …") rather
  than becoming a general rule. Recall shows the day Bean *noted* a decision or
  moment and tells the model to say so, because a decision may have changed
  since. The background pass only merges memories of the same kind, replaces a
  decision only when a later one supersedes it, never drops a moment, and
  refuses a merge that would grow into a long document.
  Plans and deadlines carry an **expiry**, so they stop being recalled once
  they've passed. Credentials are redacted and override-shaped text is
  refused. Guests never trigger capture.
- Saved notes and recalled memories reach the model as **user-role data**,
  never as system instructions, and a memory header says they never authorize
  a tool, an action, or skipping a confirmation — so stored text, including
  text from other speakers, can't carry system authority.
- A fact can be tagged to a specific project, or left global to you. In a
  shared chat, a fact saved in a DM stays private to that person. Channel facts
  are shared inside that channel and on the owner's own surfaces, but not
  recalled in other channels or a member's DM — an owner's "OK" to a colleague
  shouldn't resurface elsewhere.
- Small talk, step-by-step task instructions, and anything already remembered
  are filtered out — the bar is what helps Bean follow your work over weeks,
  not everything that was said. Product, workflow and team decisions are kept;
  temporary code or PR detail (UI copy tweaks, timeouts, ticket breakdowns,
  debugging checks) is dropped unless you explicitly ask Bean to remember it.
  A background pass (**Dream**) applies the same boundary: it consolidates
  duplicates, drops follow-ups that have gone stale or a clearly misfiled
  moment, and never deletes a real decision just for being old. It runs after
  enough new saves, when its rules have changed, or after a week without one (a
  week-only run deletes very little). Each run is undoable from Persona, and the
  daily digest adds a one-line "Tidied memory" summary — counts only, never the
  deleted text.
- Talking to a live agent counts too: what *you* typed to it can be remembered
  when the chat closes. In a Discord/Teams live session the owner's
  steering is captured privately to the owner; a co-driver's never is.
- Prefer none of it? An **incognito** toggle makes a chat write nothing (no memory, no saved
  history — turning it on also deletes what was already saved), and
  automatic memory can be switched off in Settings (explicit "remember this"
  still works).

## Seeds: Bean noticing things on its own

Memory is what Bean knows; **Seeds** are what Bean is *watching*. Seeds are the
one follow-up list: Bean takes a quiet look at your recent conversations,
memories and the results of sprouts you opted in, and keeps a short list (at
most ten awake) of things worth following up — a loose end, a deadline coming up, a
pattern. Say "keep an eye on X" or "remind me about Y" in chat and Bean plants
the seed right away, so open-ended follow-ups live where you can see them
instead of in a skill's private notes. When one is worth saying out loud, Bean
posts a **check-in** to Home (and your DM) in its own voice. Home is where Bean
speaks; sprouts don't post there themselves.

The control is deliberately yours, not Bean's:

- **A dial, not a switch.** Settings has a proactivity level (off, low, medium,
  high) that sets how often Bean looks and the minimum gap between check-ins,
  and there are never any between 10 PM and 7 AM. Bean never turns the dial
  down on its own; ignoring check-ins changes nothing until you do.
- **Visible and reversible.** Home shows the current Seeds; you can mark one
  done, let it go, undo, or start a chat about it. Your action always beats
  Bean's own update.
- **Not now isn't never.** Ask Bean, in Home or your own DM, to leave a Seed
  until a day. It stays quiet about it until then (unless it's on that day's
  schedule), and the snooze ending counts as news.
- **Opt-in sources.** A sprout only feeds Bean's thinking if you tick "let Bean
  watch what this finds" on it, and only your own 1:1 DM can set that —
  a teammate's chat can't opt your sprouts in. A new result wakes Bean to look
  soon after the run, and when nothing has changed it makes no model call at
  all. Such a sprout is also handed your open Seeds, checks them with its own
  tools, and reports back on each, so Bean settles a seed from evidence.
- **Tool-free by design.** The check-in is a single model call with no tools
  and no web search, reading only memories that are yours or shared, and
  everything it reads arrives as data. It can notice and suggest; it can't
  act. Anything that acts still goes through a card you confirm.

Your **schedule** is the one thing Bean watches that is deliberately *not* a
Seed. When a calendar-reading sprout's result lists meetings, Bean keeps them
as timed events beside the Seeds, so a routine meeting never takes a slot on
the follow-up list or waits on the check-in cooldown. Back-to-back meetings
(gaps up to 15 minutes) count as one block and get one heads-up, about ten
minutes before it starts — never for a meeting already under way, and overnight
only for ones you've accepted. In Home or your own DM you can also ask what's
coming up, or mute one event's heads-up. Once a day Bean can also relay today's
schedule, and surface invitations you haven't answered. Like check-ins, these
only tell you; nothing is accepted or declined on your behalf.

Everything that *acts* — notes, skills, sprouts, delegated runs — still
follows **propose, show a card, you confirm.** Memory is the one deliberate
exception, because it is low-stakes, reversible, and shown to you afterward.

---

*Part of the Bean design docs. See [Home](Home) for the full index.*
