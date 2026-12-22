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

When you've marked yourself [away](ChatOps) on a chat surface, the avatar
shows a small moon pill per surface (`D` Discord, `T` Teams), so the state is
visible without opening the tray or asking in a DM. It reflects the local
core only.

## Delegation, headed

Desktop delegation is different from ChatOps delegation: it launches a
**headed** coding agent (OpenCode / Claude Code) in its own interactive
terminal. You keep working in that terminal exactly like you would running
the CLI yourself — Bean hands off the task, it doesn't hide the tool behind
a black box.

## The chat window

The desktop chat is where Bean's pieces meet:

- **Slash commands.** Typing `/` opens a menu that lists every skill and runs
  a chat skill straight from the composer — no confirm card, because you typed
  the command yourself. Sprouts aren't in the menu; ask Bean to run one. A terminal skill instead
  opens a **pending delegate card**, since a coding agent needs choices Bean shouldn't guess: the card lets you pick
  the project (or a scratch workspace), the CLI, and the model, and it runs
  exactly the CLI shown. Press Enter again to start it. A skill linked to no
  project defaults to scratch, not whichever project is listed first. In
  agent mode (below) there is no card: the skill runs straight in the live
  session. A bare
  `/name` and `/skill:name` both pick a skill; two skills sharing a name are an
  error, never a silent pick.
- **Agent mode.** `@claude`, `@codex`, `@opencode` (or the chip next to the
  composer) hand the chat to a **live agent session**: the same
  permissions-bypassed, long-lived CLI process as ChatOps
  [live sessions](ChatOps#live-sessions), but for all three coding CLIs. Recent
  chat is handed over as context, the agent streams back into the thread, and
  `@bean` or **End** returns to Bean. A leading `@agent` addresses one message
  to that agent (`@agent /skill` runs a skill there); a mention mid-sentence is
  just text, and two mentions are refused. Why `@`: a slash command names an
  action, a mention names *who* you're talking to, and the user row records
  the addressee. A typed `/claude` only hints at `@claude`. Like ChatOps, the thread shows the agent's
  prose and tucks tool-call lines into a collapsed steps tail, so progress
  messages stay readable after the turn ends. A `/skill` typed in agent mode becomes
  the next turn of that session (starting one if none is open) instead of
  opening a delegate card; the agent's own commands still pass through as
  typed. The chip also picks the project and the model (from the CLI's
  model list; locked while a session runs), and each agent remembers its last
  picks — the model is shared with ChatOps, so a choice on one surface becomes
  the default on the other. Bean may also *offer* the hand-off when a
  task looks hands-on; it only starts on your tap. Because a live agent is
  its own authorization boundary, sessions are stopped when the window closes
  or the app quits, and the CLI keeps its own transcript — Bean's memory never
  sees what was said to it.
  Images work here too: a dropped, pasted, or dragged image becomes an
  `[Image #N]` label in the composer, and the agent gets the file's path (all
  three CLIs read images that way). The thread and saved history keep only the
  label, never the path.
- **Plans.** For multi-step hands-on work in a task chat, Bean can propose a
  **plan** as a card: a short sequence of live-agent and exact shell-command
  steps, with bounded retry loops, in one project. It's the Sprout idea
  ([Sprouts](Sprouts)) done in front of you. The card is the grant: what you
  approve is frozen, and only the step transitions it already lists can
  happen, so model text never rewrites a step. A failed command or an
  exhausted loop *pauses* on that step (resume, skip, or stop) rather than
  failing the run, and anything you do in the chat yourself steers the plan
  and pauses it. Plans live in memory only and expire when idle, saying at
  which step. One that expired waiting for your approval can be continued from
  there, keeping finished results but no approvals, so nothing runs until you
  approve again. **Save as
  Sprout** graduates one into an on-demand sprout with the approvals dropped.
  Before proposing a plan Bean checks your existing sprouts, and a matching
  one wins: it proposes a to-do or a sprout run instead of re-inventing the
  steps. When you're away from the chat, a finished or failed plan or agent run
  raises a desktop notification (never the output itself); clicking it opens
  that chat.
- **Continue live.** A finished delegate card, or an ended live session, can
  be resumed in the CLI's own session instead of starting over. The same goes
  for an ended ChatOps live session synced into the sidebar: the desk reopens
  it and the thread sees it reopen.
- **History.** Chats are saved as you go and listed in a sidebar (new chat,
  switch, delete; 90-day retention; incognito never saves). Switching swaps
  chats in place; a chat with work in flight (a request, delegate or live
  session) stays loaded but hidden and keeps running, with a spinner while
  busy and an unread dot when something lands. A chat with an open agent
  session also carries a quiet green bar, so a bar *without* a spinner means
  the agent is waiting for you; clicking its task bubble on the avatar jumps
  to that chat. Idle hidden chats are dropped
  at a later switch, and closing the window counts work across all chats
  before stopping it. See [Notes](Notes) for why this isn't a permanent
  archive.
- **ChatOps conversations.** Your Discord and Teams conversations also show
  up in the sidebar (badged by surface) so you can read the transcript and
  type a turn at the desk. The turn goes through the bot, which posts it in
  the thread and answers there: the desk is another way into the same
  [ChatOps](ChatOps) conversation, not a separate chat. These chats aren't
  saved to desktop history or memory, and are read-only while the bot isn't
  running.
  When someone resets the conversation with `/new`, the earlier history stays
  in the sidebar as an archived, read-only entry (never Continue live, even
  with the bot running) and the current chat starts fresh.

## Real UIs, not a TUI

Projects, notes, skills, sprouts, persona, and chat all get their own
**desktop UI** — find them, edit them, define new ones, from windows built
for the job. That's a deliberate contrast with the TUI most agent harnesses
settle for: a UI you can actually see and click through beats a terminal
menu you have to learn.

## macOS today, more later

The full local app is **macOS-only**: Electron keeps the door open, but only the
Mac build runs its own core. A **Windows** shell exists too, remote-only: it has
no local core and always attaches to a [`bean-core`](Headless-Core) over SSH.
**PRs welcome** for more.

---

*Part of the Bean design docs. See [Home](Home) for the full index.*
