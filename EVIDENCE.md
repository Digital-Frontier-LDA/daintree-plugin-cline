# EVIDENCE — digitalfrontier.cline 0.1.0 (draft)

Static handback evidence for a **draft**: uncommitted declarative source on
`feat/cline-harness-20261212` (base `dee1837`). There is **no `.dntr` archive and no
commit**: nothing here was packaged, installed, activated or committed, and nothing in
this file or in this package was produced by running Cline, Daintree, an installer, a
build, or a network call.

## Attribution

- **This plugin**: an independent Digital Frontier integration for the Cline CLI.
  `plugin.json` lists Digital Frontier as author, role `Maintainer` — the maintainer of
  this integration.
- **The CLI**: Cline is the upstream CLI, owned by its upstream; it is named only as the
  CLI's provenance. This draft does not imply Cline ownership of this plugin, nor does it
  claim any CLI-specific referral, routing or detection by or to the CLI.

## Provenance (as given in the registration instruction; not re-verified here)

- **npm**: public wrapper package `cline` (not the workspace package `@cline/cli`),
  published **3.0.76**,
  SRI `sha512-gDi+WV2rKaRXOfGPwfehHJIUhEZpwbSBhI9D4Mgu+KEhrxnJey2JzbTX5pA8HloTqZZD7KyUAWeP9lwU7MLAaQ==`.
- **Upstream source**: `cli-v3.0.76`, peeled to `2a0f0485807a95c181bf8077da5689101f8b3cb1`.
- **Known regression risk**: since 3.0.75 an unqualified one-shot can default to YOLO.
  This is why the manifest carries `--plan` in `args` for every launch and registers no
  auto-approval flag anywhere.

## Pinned sources read (all local reads; no network)

Daintree documentation, copied locally into PA scratch and read there before any edit:

1. `…/p8-next-cli-evidence.cNFTKmzF/daintree/agent-brief.md`
2. `…/p8-next-cli-evidence.cNFTKmzF/daintree/getting-started.md`
3. `…/p8-next-cli-evidence.cNFTKmzF/daintree/contribution-excerpt.txt`
4. `…/p8-next-cli-evidence.cNFTKmzF/daintree/schema-excerpt.txt`

Their examples were **not** run; they are source evidence only.

Pinned Daintree source (schema-revision ground truth, read locally in the scratch copy):

- `daintree-65dbea3a71e9cf6dc4f312cea5387f400000689e` — Daintree **0.54.0**, the
  immutable commit `65dbea3a` referenced by the manifest's `$schema`:
  `https://raw.githubusercontent.com/daintreehq/daintree/65dbea3a71e9cf6dc4f312cea5387f400000689e/schemas/plugin.schema.json`
  (also the source of the `authors` object shape: `name` required; `url`, `email`, `role`
  optional, at most 10 authors — used for the Digital Frontier / Maintainer entry).

## Upstream Cline citations (from the registration instruction; files at the peeled commit)

- `commands/program.ts:24-48,115-136` — `--plan` and `--tui` flags.
- `utils/startup-settings.ts:11-40` — explicit `--plan` takes priority over defaults.
- `main.ts:1185-1230` — TUI initial-prompt handling.
- `main.ts:1234-1257` — one-shot exit after reply.
- `main.ts:881-903`, `utils/startup-settings.ts:42-51` — tool auto-approval is resolved
  **independently** of plan mode.
- `main.ts:112-125` and entry code — raw `argv` is inspected **before** the parser;
  therefore no safe value for an arbitrary leading option, subcommand, or a universal `--`
  barrier can be inferred from the pinned upstream, and none is declared.

## What the manifest is (static)

- Standalone, user-scope declarative plugin: **no `scope` field** (Daintree rejects
  `contributes.agents` in project scope, so the scope key is omitted entirely).
- Exactly **one** capability: `agent:register`.
- Exactly **one** `contributes.agents` entry: id `cline`, `command` `cline`,
  `args` `["--plan"]`, color, original icon `./icons/cline.svg`,
  `packages.npm` `cline`, and `initialPromptForm` for both modes.
- `authors`: one entry, Digital Frontier, role `Maintainer`.
- `engines.daintree` `>=0.54.0`; `$schema` pinned to the immutable `65dbea3a` revision.
- No `main`, no `dist/`, no `package.json`, no code of any kind.

## Fixture list

`fixtures/launch-v1.json` (inert JSON, `schemaVersion: 1`), one file.

**The key distinction the fixture encodes:** when a Daintree launch caller passes extra
flags, the **append position is known** (Daintree 0.54 appends them after the form's
substituted prompt value), but with no terminator the **parser role of the appended tokens
on the CLI side is unknown** — the CLI's pre-parser raw-argv inspection means the CLI may
read them as options, subcommand words or data. No behavior is asserted for them; the
only refusal involved is the **offline gate** (the CLI not found for the offline
launch), not a parser refusal.

| Section | Contents |
| --- | --- |
| `launches` (4) | no-prompt interactive; no-prompt headless; prompt interactive (`--tui {prompt}`); prompt headless (positional, `exits-after-reply`). All projected `expectedArgv` arrays, all `held: true`. |
| `promptForms` (5) | `empty`/default (no-prompt adds nothing in either mode); `plain`; `quoted` (prompt substituted as one argument — quoted form, no second shell quoting); `optionLike` (leading `-` word; Daintree's argv projection is declared, upstream handling **held**); `subcommandLike` (registered-subcommand-like word, e.g. `resume`; declared as a single positional, no `subcommand` field, upstream handling **held**). |
| `fixtureOnly` | `readyTui` — fixture-only: a launched interactive pane that has reached its ready TUI, then a separate delivery (a follow-up prompt delivered to the ready pane). No execution of either step; the ready-TUI turn and the delivery are distinct held cases. `discovery` — a guard: no help, `--help`, `-h` or missing-binary discovery launch is projected, declared or executed; how the CLI discovers itself offline is not a declared or verified behavior. |
| `negatives` (5) | missing detection (no `detection` declared → no detection launch); missing resume (no `resume` declared); unsupported capability (only `agent:register` exists); approval (no bypass/auto-approval flag in the manifest); **flags-after-form (revised)** — Daintree 0.54 appends caller flags after the substituted VALUE with no terminator; the append position is known, the CLI parser role is unknown, and no parser refusal is asserted — the only refusal named anywhere is the offline gate. |
| `cancellation` (1) | fixture-only record: no cancellation control is declared (no resume block, no restore args, no session identity); live-pane cancellation is a held runtime control. Separate fixture entry, distinct from the input forms. |
| `holds` (9) | runtime; plan-not-every-tool (no tool-safety claim of any kind); yolo-default; no-universal-barrier; provider; effective-effort; daintree-projection; offline-refusal; no-cli-referral (no CLI-specific referral or routing claim; no CLI, tests, network or shell of any kind were run). |

## Holds (explicit)

**Separation of evidence kinds** — different claims that must not be merged:

1. **Daintree projection** (static, untested): the argv arrays are what this manifest's
   declaration produces at Daintree 0.54.0, schema revision `65dbea3a…`, including the
   known append position of caller flags. Nothing ran.
2. **Pinned upstream mode** (static, cited): `--plan`, `--tui`, TUI initial prompt, and
   one-shot exit-after-reply are Cline 3.0.76 behavior at the peeled commit, per the
   citations above.
3. **Unknown parser role vs offline refusal**: without a terminator, the CLI's parser
   role for tokens appended behind the prompt value is unknown and asserted as nothing;
   an offline Daintree refusing to find the CLI (the offline gate) is the only refusal in
   scope, and it is not a statement about parser behavior or about the CLI's actual
   support.
4. **Runtime holds**: no process started, no launch observed, no pane driven, no ready-TUI
   turn observed, no delivery executed. Every `expectedBehavior` in the fixture is a held
   case, including the no-prompt headless launch (the form is declared for the mode; its
   no-prompt behavior is not asserted beyond the projection).

**Capability holds** — declared by nothing in this manifest and asserted by nothing here:

- no unsupported detection (no `detection` block);
- no resume (no `resume` block);
- no native-path guessing (no `nativePaths`);
- no context injection (`supportsContextInjection` not set; defaults to `false`);
- no MCP (no `launchMcp`; no MCP calls; Daintree hands this agent no MCP servers);
- no bypass (no `permissionBypassArgs`);
- no auto-approval flag anywhere in the manifest, and **no tool-safety claim**:
  `--plan` does not disable every tool and does not preserve any particular effective
  approvals; auto-approval is resolved independently (`main.ts:881-903`,
  `startup-settings.ts:42-51`) — the uncertain effective tool auto-approval stays a
  distinct hold;
- no provider configuration, no no-fallback provider claim, no effective-effort claim
  (no `settings` at all);
- no CLI-specific referral or routing claim of any kind;
- no code, no `dist/`, no `package.json`, no install/build/package invocation,
  no interpreter or Bash use, no vendor CLI/version/smoke check, no settings or prompt
  file reads, no secret reads, no network, no MCP calls, no delegates, no commit,
  no push, no publication, no archive, no activation.

**Behavioral holds** (not claimed, per the pinned upstream citations):

- No safe arbitrary leading-option or subcommand values are inferred, and no universal
  `--` barrier is declared (`main.ts:112-125`; raw-argv pre-parser inspection). For the
  option-like and registered-subcommand-like records the fixture declares Daintree's argv
  projection and holds the upstream handling.

## Out of scope / not done

No `bd` workflow (task tracking is the owner's outside this handback); no commit, push or
publication performed from this session; `.claude/`, `.planning/` and `audit-logs/` are
excluded by `.dntrignore` only — they were neither created nor touched by this work.
