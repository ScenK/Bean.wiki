# Core & Shell

> One brain, two halves. The **core** owns everything that has to keep running;
> the **shell** is just the face you talk to it through.

## Why split

Bean's chats, memory, notes, sprouts, bots and coding-agent runs all live in one
per-user data directory (`~/.bean`). That work shouldn't stop when a window
closes, and it shouldn't be tied to the one machine you happen to be sitting at.
So Bean splits into:

- **Core** — the data directory, the brain, the scheduler, the Discord/Teams
  bots, and every delegate and live session. It runs inside the Mac app, or
  headless as **`bean-core`**, a plain Node service with no Electron.
- **Shell** — the desktop avatar and its windows (macOS or Windows). It attaches
  to a local core in-process, or to a remote `bean-core` over SSH.

```mermaid
flowchart LR
  Mac[Mac app shell] -->|in-process| LocalCore[Local core]
  Mac -->|SSH| Core[bean-core]
  Win[Windows shell] -->|SSH| Core
  Core --> Sprouts[Sprouts + reminders]
  Core --> Bots[Discord / Teams bots]
  Core --> Agents[Delegates + live sessions]
```

## Where a core should live

Delegates run on the core's machine, so they need *that* machine's projects,
toolchains, SSH keys and CLI logins. That decides where to run it:

- **Native, on a development machine** — for coding. The core sits next to the
  work and the logins the harnesses already own.
- **Docker, for an isolated chat-and-sprout core** — a household or team bot.
  The container sees only its volume: no projects, no personal logins. That is
  the point, so don't mount a project into it; run a native core instead.

## One scheduler per data directory

Two processes on one data directory would fire every sprout twice. A pid file
can't guard that across a container volume, so the guard is a heartbeat
**lease** inside the data directory's database. A second core (or the desktop
app) on the same directory stands by, says sprouts and reminders are paused, and
takes over when the holder releases the lease or stops heartbeating. Run one
core per data directory.

## Attaching a shell: small, SSH-only door

A core listens only on a private unix socket inside the 0700 data directory — no
TCP port. A remote shell reaches it by piping through `ssh … bean-core attach`,
keys only: Bean never asks for or stores a password.

The socket answers a short **allowlist** — chat turns, agent sessions,
delegates, read-only catalogs, Settings with the API key write-only. Opening
paths, terminals, Mac control and the Terminal.app hand-off are never reachable
remotely, so the shell hides those controls instead of offering buttons that
can't work. One shell attaches at a time; a second machine takes over. A dropped
connection keeps delegates and live sessions running for a while and replays
their output on reconnect.

## Installing and updating

Each release ships a signed `bean-core` tarball alongside the Mac app, with an
installer that sets it up as a launchd (macOS) or systemd (Linux) service.
`bean-core update` verifies the signature before touching anything running, and
asks before stopping busy work; `rollback` swaps back to the previous version.
`bean-core --version` reports the version and the shell/core contract number
without reading any config.

---

*Part of the Bean design docs. See [Home](Home) for the full index.*
