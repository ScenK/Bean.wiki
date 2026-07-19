# ChatOps

> A secretary, not a bot. ChatOps puts Bean — full ability, same brain — into
> Discord and Teams, so your team can delegate and check status from wherever
> they already talk.

## Two surfaces, one brain

<img width="475" height="272" alt="Screenshot 2026-07-17 at 10 56 48 AM" src="https://github.com/user-attachments/assets/fb42de1b-fd51-4459-928e-694036995ad3" />


Bean ships two ChatOps bots today: **Discord** and **Teams**. Each is added
like a normal bot — to a DM or dropped into a team/channel chat — but neither
is a separate product. They're thin surfaces wired to the same core brain as
the desktop app: same routing, same skills, same delegation flow. Adding a
surface doesn't mean re-teaching Bean anything.

## More than chat — delegation with a paper trail

From a channel, ChatOps isn't limited to talking with Bean's brain — it can
kick off real delegated work. Before anything runs, Bean shows the same
**proposal (delegation) card** it would in the desktop app: no blind
execution just because the surface changed.

Once a delegate run finishes, its result comes back with a **tail** —
attribution for who ran the job and what it did. In a shared channel, that
matters: teammates can see who delegated what, and pull that history back up
later. Delegation stays legible even when several people are using the same
Bean.

## Ambient awareness, opt-in participation

Bean listens to channel chatter even when nobody's tagged it — kept as
**ambient context**, not acted on. It only takes a turn when explicitly
addressed: a DM, an `@mention`, or a reply to one of its own messages. That
untagged history is what lets a later mention feel like Bean was paying
attention all along, without Bean butting into every message.

Once you do tag it, that ambient backlog becomes fair game for anything Bean
can do: summarize the discussion, save a note, remember something explicitly
mentioned, or kick off a delegated run — all from inside the channel.

## Context: a sliding window, resettable on demand

Channel conversations don't grow forever. Context is a **time- and
length-bounded sliding window** — old context ages out or gets condensed
rather than accumulating indefinitely. When you want a clean slate instead
of waiting for the window to roll over, tag Bean with **`/new`** to explicitly
reset the conversation.

## Commands

Most of ChatOps is just talking to Bean — but a few explicit commands work
the same as typed text or as a slash command:

| Command | Usage | What it does |
|---|---|---|
| `/new` | `/new` | Clears this conversation's context and starts fresh. Also fences off older channel chatter so it can't leak back in. |
| `/cancel` | `/cancel` | Cancels any in-flight background run(s)/delegates for this conversation. |
| `/stop` | `/stop` | Stops the live session currently bound to this channel. |
| `/live-session <prompt>` | `/live-session investigate the auth bug` | Proposes a chat-bridged live coding session — a running `claude` agent you converse with turn by turn. Posts a card to pick project/CLI/model and edit the prompt before Start. |

While a live session is bound to a channel, everything you type goes straight
to the running agent instead of through Bean's usual routing — `/stop` is the
only command still recognized in that state.

**Live sessions are Discord + Claude CLI only, today.** The slash command only
registers when `claude` is detected on `PATH` — it speaks claude's
stream-json turn protocol, which `opencode` has no equivalent for yet. Teams
support is stubbed out (untested, out of scope for now). PRs welcome for
Teams and other-CLI live session support.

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
