# daintree-plugin-cline

A standalone user-scope Daintree plugin — an **independent Digital Frontier draft**
registering the **Cline** CLI (the public npm package `cline`, published 3.0.76) as a
named, launchable agent in Daintree. Attribution: Cline is the upstream CLI, owned by its
upstream; this plugin is an independent integration **for** that CLI, not a Cline project
artifact. Digital Frontier maintains this plugin (manifest author, role `Maintainer`).

It is declarative: the whole plugin is a manifest plus an original icon. There is no code,
no build step, and no network activity of its own.

## Draft status

These are **uncommitted declarative source files** in the worktree
(`feat/cline-harness-20261212`, base `dee1837`). There is **no produced `.dntr` archive and
no activation** in Daintree: nothing here has been packaged, installed, activated or run.
The members below are **proposed package members only** — what an archive would contain if
one were built — not a built or installed artifact.

## What it declares

- Exactly one `contributes.agents` entry, agent id `cline`, command `cline` (resolved on
  `PATH`; `packages.npm` names the public npm package `cline` so an install location `PATH`
  misses can be found).
- `capabilities: ["agent:register"]` — the single capability the `agents` contribution
  requires, surfaced to the user at install time.
- `authors`: Digital Frontier, role `Maintainer` — the maintainer of this integration; the
  CLI's ownership is attributed to its upstream.
- Base launch arguments `[ "--plan" ]` for **every** launch. Since 3.0.75 an unqualified
  one-shot can default to YOLO; this draft therefore registers no unguarded positional form
  and no auto-approval flag. No `permissionBypassArgs` and no literal enabling flag appear
  anywhere in the manifest.
- `initialPromptForm` for both launch modes (pinned upstream mode of Cline 3.0.76):
  - **interactive**: `["--tui", "{prompt}"]` — a Daintree launch with a prompt opens the
    Plan-mode TUI with the prompt; without a prompt the bare `cline --plan` TUI opens.
  - **headless**: `["{prompt}"]` with `caveat: "exits-after-reply"` — a one-shot in Plan mode.
- `engines.daintree: ">=0.54.0"` and the immutable `65dbea3a` schema reference
  (`65dbea3a71e9cf6dc4f312cea5387f400000689e`).

Plan mode is a CLI mode, not a Daintree gate: the CLI resolves its tool auto-approval
independently of `--plan`, so this manifest does not claim that Plan mode disables every
tool, preserves any particular effective approvals, or is in any sense tool-safe. Effective
tool auto-approval at the pinned version is the CLI's own and is held (see `EVIDENCE.md`).
No CLI-specific referral, routing or detection behavior is claimed.

## Static shape (not runtime-verified)

The manifest declares only fields the pinned `65dbea3a` schema accepts (`agent:register`
plus the one `agents` entry with `id`, `name`, `command`, `args`, `color`, `iconId`,
`packages` and `initialPromptForm`), and it declares no code entry point, so there is
nothing for Daintree to execute.

It is **not** runtime-verified: no Cline process was started, no launch was observed in
either mode, and no Daintree pane was driven. The launch behavior above is a projection of
the manifest against the pinned upstream mode; every such behavior is a held case in
`EVIDENCE.md`, and `fixtures/launch-v1.json` holds the projections as inert JSON.

## Proposed package members

If packaged, the `.dntr` would contain exactly:

- `plugin.json` — the manifest;
- `icons/cline.svg` — an original, simple, abstract agent mark (no upstream logo, artwork or
  wordmark);
- `README.md` — this file.

`EVIDENCE.md` and `fixtures/` are excluded by the root `.dntrignore` (along with local
`.claude/`, `.planning/` and `audit-logs/` state, which this plugin never creates or
touches); they exist for the static handback only and are not package members.

## What this draft deliberately does not do

- No permission bypass, no `permissionBypassArgs`, no auto-approval flag anywhere in the
  manifest, and no tool-safety claim of any kind.
- No `detection` block (no prompt or session detection), no `resume` block (no session
  restore or resume), no `executableNames` guessing. No CLI-specific referral is claimed.
- No `launchMcp` (no MCP configuration or MCP calls), no `supportsContextInjection`
  (no context injection).
- No provider configuration, no `settings` (no no-fallback provider, no effort knobs).
- No code, `dist/`, `package.json`, install/build/package invocation, interpreter or Bash,
  no network, no secret reads, no delegates.
- No archive produced, no activation, no commit, no push, no publication.

## Files

| File | Role |
| --- | --- |
| `plugin.json` | The only functional member: one `agent:register` capability, one agent. |
| `icons/cline.svg` | Original abstract icon, named by the agent's `iconId`. |
| `README.md` | This file; states draft status, static shape, proposed package members and holds. |
| `EVIDENCE.md` | Provenance, attribution, pinned-source citations, fixture list and all holds. Excluded from any future package. |
| `fixtures/launch-v1.json` | Inert JSON: `schemaVersion: 1`, both launch modes, prompt-form projections, ready-TUI and discovery guards, negatives and holds. Excluded from any future package. |
| `.dntrignore` | Keeps `EVIDENCE.md`, `fixtures/`, `.claude/`, `.planning/` and `audit-logs/` out of any packaged `.dntr`. |
