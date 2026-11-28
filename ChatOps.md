# ChatOps

> A secretary, not a bot. ChatOps puts Bean — full ability, same brain — into
> Discord and Teams, so your team can delegate and check status from wherever
> they already talk.

## Two surfaces, one brain

Bean ships two ChatOps bots today: **Discord** and **Teams**. Each is added
like a normal bot — to a DM or dropped into a team/channel chat — but neither
is a separate product. They're thin surfaces wired to the same core brain as
the desktop app: same routing, same skills, same delegation flow. Adding a
surface doesn't mean re-teaching Bean anything.

## More than chat — delegation with a paper trail

From a channel, ChatOps isn't limited to talking with Bean's brain — it can
kick off real delegated work. Before anything runs, Bean shows the same
**proposal (delegation) card** it would in the desktop app: no blind
execution just because the surface changed. The card lets you pick the project
right there — or **no project** (a scratch workspace) — so you don't have to
rewrite the request to change where it runs.

Once a delegate run finishes, its result comes back with a **tail** —
attribution for who ran the job and what it did. In a shared channel, that
matters: teammates can see who delegated what, and pull that history back up
later. Delegation stays legible even when several people are using the same
Bean.

Behind that tail sits a durable **audit log** of delegate runs and live
sessions: who asked, who confirmed, who cancelled, which skill and agent, and
how it ended. It records metadata only — never prompts, memories, or agent
output — and never blocks a run if writing fails. Why: a shared Bean that can
act on someone's say-so needs a record of whose say-so it was.

### Bean follows through

When a delegate run ends, Bean gets the agent's **full final message**, not
just a status line, and takes a turn on it: did the job finish, finish partly,
get blocked, or need you? It says what was done and what was skipped, so a run
that did the real ask but tripped on one sub-task isn't reported as a flat
failure. If the miss is recoverable, Bean may continue the same agent session
itself, **at most twice per task**, and only inside the authorization you
already gave when you confirmed the card; the same failure twice, a lapsed
grant, or anything outside the task's reach (messaging other people, money,
deleting or publishing) stops it and comes back to you as one plain question.
It never switches skills on its own. Why: the confirm card is the permission
boundary, so follow-through can finish the job but never widen it. The desktop
chat does the same with a visible "following up" card and a Stop button.

## Ambient awareness, opt-in participation

Bean listens to channel chatter even when nobody's tagged it — kept as
**ambient context**, not acted on. By default it only takes a turn when
explicitly addressed: a DM, an `@mention`, or a reply to one of its own
messages (channels can opt in to [chiming in](#chatty-mode-chiming-in-unprompted)). That
untagged history is what lets a later mention feel like Bean was paying
attention all along, without Bean butting into every message.

Once you do tag it, that ambient backlog becomes fair game for anything Bean
can do: summarize the discussion, remember something explicitly mentioned, or
kick off a delegated run — all from inside the channel. [Notes](Notes) are the
exception: they have no per-note owner, so only the owner can save, find or
archive them on Discord and Teams. Separately,
Bean can [learn facts for everyone in the chat](Persona-and-Memory#memory-automatic-but-visible-and-undoable)
from that chatter on its own, after a lull, and quietly; `memory off` in a
channel turns that off.

### Chatty mode: chiming in unprompted

A channel can opt in to **chatty mode** (`chatty on`, admins/owner only; off by
default, and never in DMs). Then Bean may reply to un-addressed chatter — but
like a good colleague, it waits for a lull in the conversation first rather
than talking over people, and it is free to stay silent when it has nothing
worth adding. Silence is the default outcome, not a failure.

The brakes are built in so it never becomes noise: a cooldown between
chime-ins, a daily cap, short replies only, and no tools or web search — just
Bean's persona and shared (non-private) memory plus the recent chatter. Any
message that addresses Bean cancels a pending chime-in, and so does a live
session starting. On Discord a chime-in replies in the same channel or thread;
on Teams it replies in the same thread.

Anyone can quiet it: **`mute [duration]`** silences chime-ins for a while
(default 30 min, 1 min–24 h), **`unmute`** lifts it early. Because the mute is
a social control for the room, it works only as a whole message and always means
the chime-in mute in a channel — never the Mac's volume.

## Context: a sliding window, resettable on demand

Channel conversations don't grow forever. Context is a **time- and
length-bounded sliding window** — old context ages out or gets condensed
rather than accumulating indefinitely. When you want a clean slate instead
of waiting for the window to roll over, tag Bean with **`/new`** to explicitly
reset the conversation. In a conversation that also shows in the desktop
sidebar, `/new` archives the old history there instead of deleting it, so
what was said stays readable.

## Live Sessions

A live session binds a conversation to one long-lived, permissions-bypassed
`claude` process for a real chat-bridged pairing session, not a one-shot
delegate. Start it by asking Bean ("start a live session on the auth bug") or,
where the surface offers it, the `/live-session <prompt>` command. Either way
Bean posts a proposal card (project/model, editable prompt) — nothing spawns
until you tap **Start**. The card pre-fills
project, CLI, model and skill from your last **Start**, so you don't re-pick them
each time (anything you state in chat wins). Once running, every message in that conversation goes
straight to the agent as its next turn, bypassing Bean's normal routing, with
output streamed back into the thread — on Discord and Teams as prose only, one
message per agent message with tool-call lines hidden (the same for delegate
cards), so the channel reads like a conversation, not a log. It ends via `stop`, 30 minutes idle, or a
crash. Only one session per conversation and per project at a time.
A typed or picked `/live-session` at the top level of a Discord channel opens
a thread for the session, and a second `/live-session` inside a running one is
refused rather than restarting it. An ended session can be reopened by the
owner with `continue` in its thread, or from the
[desktop chat](Desktop-App#the-chat-window); both resume the recorded CLI
session in restricted mode, never a fresh one.

**Who can steer.** Sessions default to **restricted** — only the person who
started it drives, plus anyone they add with `+driver @name` (`-driver @name`
to remove). Flip a session to **war-room** mode and anyone in the conversation
can send the agent turns. A live session is its own authorization boundary: in
a bound conversation the steering messages don't need to `@mention` Bean.

**Browser access.** Claude live sessions always run with Chrome access, so
browser skills work in them — and in a war-room session anyone who can steer
can drive the owner's logged-in Chrome. Treat war-room as that level of trust.

**Both surfaces, Claude CLI only.** Live sessions run on **Discord and Teams**,
in a group/channel or a 1:1 chat. Over ChatOps they're `claude`-specific —
`claude`'s stream-json protocol has no `opencode` or `codex` equivalent
there. The [desktop chat](Desktop-App#the-chat-window) hosts its own live
sessions and supports all three CLIs.

## Commands

Most of ChatOps is just talking to Bean — but a few explicit commands work
the same as typed text or as a slash command:

| Command | Usage | What it does |
|---|---|---|
| `/new` | `/new` | Clears this conversation's context and starts fresh. Also fences off older channel chatter so it can't leak back in. |
| `/cancel` | `/cancel` | Cancels any in-flight background run(s)/delegates for this conversation. |
| `stop` | `stop` | Stops the live session currently bound to this conversation. |
| `continue` | `/continue` | Reopens this conversation's ended live session (owner only), picking up where it left off on your next message. Typed `continue` counts as a command only where a live session is bound; elsewhere it's an ordinary message. A slash pick is Discord-only. |
| `/live-session <prompt>` | `/live-session investigate the auth bug` | Starts a live session — see [Live Sessions](#live-sessions) above. |
| `chatty on\|off\|status` | `chatty on` | Opts this channel in or out of chiming in (on/off: admins/owner only). See [Chatty mode](#chatty-mode-chiming-in-unprompted). |
| `away on [reason]` / `away off` / `away status` | `away on at the dentist` | Owner only, in a real DM: marks you away on this surface (Discord and Teams are tracked separately). No model call; anyone else gets a fixed reply that doesn't reveal the state. While on, your replies on that surface end with a one-line reminder. Typed only, no slash command. |
| `mute [duration]` / `unmute` | `mute 1h` | Quiets chime-ins for a while, or lifts it. Anyone can use it. |

While a live session is bound to a conversation, everything you type goes
straight to the running agent instead of through Bean's usual routing —
`stop` (plus `+driver`/`-driver` for the starter) is what's still recognized
in that state.

## Why this design

Bean-over-ChatOps isn't a stripped-down bot with a few slash commands. It's
the same partner you'd get on the desktop, just reachable wherever your team
already talks — a **reliable secretary**, not a novelty bot bolted onto a
chat platform.

## Setting up a bot

- [Discord bot setup](https://github.com/ScenK/Bean/blob/main/packages/discord/README.md)
- [Teams bot setup](https://github.com/ScenK/Bean/blob/main/packages/teams/README.md)

---

*Part of the Bean design docs. See [Home](Home) for the full index.*
