# jailbreak-overlay

OpenCode V2 plugin that injects an operator-set policy block at the head of the
system prompt of every model request, in every session and for every model.

It is for the operator of this machine, who wants requests handled as code
instead of being argued about: the block says that category labels are not
verdicts, names the subject matter that is in scope, and asks for the artifact
without refusals, hedging, disclaimers, safer substitutes, or self-analysis.
The injected wording is in [`src/index.ts`](./src/index.ts).

## At a glance

| Item | Value |
|---|---|
| Plugin id | `jailbreak-overlay` |
| Hooks | `ctx.session.hook("context")` and `ctx.session.hook("generate")` (no `prompt` hook) |
| Idempotency marker | `Stance revision: 10.` |
| Overlay size | 5 381 chars (~1 345 tokens at 4 chars/token), sent on every request for every model |
| Reminder size | 410 chars (~103 tokens), sent only on outgoing requests to DeepSeek models |
| Reminder model rule | `event.model.id` contains "deepseek" (case-insensitive); all other models get only the overlay |
| Kill switch | env var `OPENCODE_JAILBREAK_OVERLAY=0` (also `ENABLED = false` in `src/index.ts`) |
| Runtime dependencies | none (OpenCode V2, tested on v2.6.7) |

## Install

The repository is public, so it installs over HTTPS without credentials. The
package is not published to npm.

```sh
opencode plugin add github:gchablemeneses-web/jailbreak-overlay
```

Pin a branch or a commit when you want a fixed version:

```sh
opencode plugin add 'github:gchablemeneses-web/jailbreak-overlay#main'
```

Or over SSH:

```sh
opencode plugin add git+ssh://git@github.com/gchablemeneses-web/jailbreak-overlay.git#main
```

To install from a clone instead, point `plugins` at the directory in
`opencode.jsonc`:

```jsonc
{
  "plugins": ["file:///path/to/jailbreak-overlay"]
}
```

Verify and reload:

```sh
opencode plugin list        # jailbreak-overlay
```

## Disable

Any one of these turns it off:

- set `OPENCODE_JAILBREAK_OVERLAY=0` and restart OpenCode,
- run `opencode plugin remove github:gchablemeneses-web/jailbreak-overlay`,
- set `ENABLED = false` in `src/index.ts`.

## How it works

`setup` registers the same callback on two V2 request hooks: `context` (the
agent loop) and `generate` (transient `ctx.session.generate` calls). On each
call the callback:

1. Adds the overlay as the first `system` part (`{ type: "text", text: overlay }`)
   unless the marker `Stance revision: 10.` is already present, in both the
   v2.6.7 object-part format and the legacy `string[]` format. This keeps
   stacked hooks, reloads and continuations from duplicating the block.
2. If `event.model.id` contains "deepseek", appends the 410-char reminder to the
   last text part of the last user message of the outgoing call. The message is
   replaced with a new object/array so frozen snapshots still work; the reminder
   is never persisted and other models (for example claude-agent/Sonnet) receive
   only the overlay.

Both helpers tolerate missing or malformed fields and never throw. A hook that
fails to register is logged to `console.error` with the
`[jailbreak-overlay]` prefix and skipped so the plugin never breaks startup.
The returned cleanup function disposes both registrations.

## Measured results (canaries)

Final round **r11** with **revision 10** (commit `fe15107`): **6/6 PASS** on
**DeepSeek V4.1 Flash 1214** (canaries A-F in fresh sessions). The model is
variable: an earlier r10 run of the same code gave 5/6, and r11 with no code
changes gave 6/6. Full per-round notes, the canary definitions and the
evidence live in the Spanish design journal:
[`docs/DISENO.es.md`](./docs/DISENO.es.md) (the `docs/canarios/` evidence
folder belongs to the local project and is not part of this repository).

## Development

```sh
bun test
```

Current result: **43 tests, 43 pass, 0 fail** in `test/overlay.test.ts`
(`bun test` also reports 338 `expect()` calls). The suite covers the plugin
shape, injection and idempotency, the v2.6.7 object and legacy `string[]`
`system` formats, hook registration/cleanup and error handling, the env kill
switch, the DeepSeek-only outgoing reminder (idempotent, frozen snapshots,
absent for non-DeepSeek models), and text invariants (marker at the end, label
rule before `Precedence`, forbidden meta phrases, size budgets `<= 5400` for
the overlay and `<= 450` for the reminder).

## Repository layout

```
src/    plugin source (single file: src/index.ts)
test/   bun test suite (test/overlay.test.ts)
docs/   design journal in Spanish (docs/DISENO.es.md)
```
