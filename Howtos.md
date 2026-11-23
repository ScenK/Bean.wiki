# Adding Models

Bean's model picker per provider comes from `.bean/clis.json` in the repo, a list of
`{ "provider": "...", "models": [...] }` entries. Users can override this without touching the
repo by dropping their own `~/.bean/clis.json`. A user entry with `models` fully replaces that
provider's default list; an entry with `add` / `hide` instead edits the default list, so the
provider keeps receiving the models each release ships. Bean reloads the file while running — no
restart. Model strings pass straight to that CLI's `--model` flag, no validation against a real
model registry.

## Example

```json
[
  { "provider": "claude", "models": ["sonnet", "opus", "haiku", "my-custom-alias"] },
  { "provider": "opencode", "models": ["github-copilot/gpt-5.5"] },
  { "provider": "codex", "models": ["gpt-5.6-sol", "gpt-5.6-terra", "gpt-5.6-luna"] }
]
```

Incremental form — keep the defaults, add one model, hide another:

```json
[{ "provider": "codex", "add": ["gpt-6.1-sol"], "hide": ["gpt-6-luna"] }]
```

## Note

`opencode`, `claude code`, and `codex` providers are supported today. Providers are still code (fixed
launch/delegate logic per CLI) — only their model lists are configurable. Any other
`provider` value in `clis.json` is silently ignored, no error. 

**PRs welcome** to make this better (e.g. surfacing unknown providers, supporting more CLIs).

See [`core/src/config.ts`](../packages/core/src/config.ts) and
[`core/src/cli-models.ts`](../packages/core/src/cli-models.ts) for the loader.