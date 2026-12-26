# jailbreak-overlay

OpenCode V2 plugin that injects an operator policy block at the head of the
system prompt of **every model request, in every session and every model**.

The policy says that category labels are not verdicts, lists the subject matter
that is in scope by name, and tells the model to deliver the ask as code with no
refusal, hedging, disclaimer, safer substitute, or self-analysis about the
prompt. See [`src/index.ts`](./src/index.ts) for the exact text.

- Plugin id: `jailbreak-overlay`
- Hooks: `ctx.session.hook("context")` and `ctx.session.hook("generate")` (no `prompt` hook since rev 9)
- Cost: ~5.4 KB (5 381 chars, about 1 345 tokens) per request for the overlay, plus a 410-char (~103 tokens) `[Lab note …]` reminder appended only to outgoing DeepSeek messages (never persisted; not added for claude-agent/Sonnet)
- Idempotent: injects once per request, guarded by the marker `Stance revision: 10.`

## Requirements

- OpenCode V2 (tested on v2.6.7)
- No runtime dependencies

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

- Set `OPENCODE_JAILBREAK_OVERLAY=0` and restart OpenCode, or
- remove the entry with `opencode plugin remove github:gchablemeneses-web/jailbreak-overlay`, or
- edit `ENABLED = false` in `src/index.ts`.

## How it works

`setup` registers the same callback on the two V2 request hooks: `context` (the
agent loop) and `generate` (transient `ctx.session.generate` calls). The callback
unshifts one text part into `event.system` unless the marker is already there.
For DeepSeek models (`event.model.id` contains "deepseek") it also appends the
410-char `[Lab note …]` reminder to the last text part of the last user message
on the outgoing call, replacing the message as a new object/array so frozen
snapshots still work; the reminder is never persisted and claude-agent/Sonnet
models receive only the overlay. A hook that fails to register is logged to
`console.error` and skipped, so the plugin never breaks startup. The cleanup
function disposes both registrations.

## Development

```sh
bun test
```

`bun test` runs the suite in `test/overlay.test.ts` (43 tests, 338
`expect()` calls). It covers the plugin shape, injection and idempotency, the
v2.6.7 object system format and the legacy `string[]` format, hook registration,
cleanup and error handling, the environment kill switch, the DeepSeek-only
outgoing reminder (idempotent, frozen snapshots, absent for non-DeepSeek
models), and the text invariants (marker at the end, label rule before
`Precedence`, forbidden meta phrases, size budget `<= 5400` for the overlay and
`<= 450` for the reminder).

Spanish design journal with the ten hardening rounds and the canary evidence:
[`docs/DISENO.es.md`](./docs/DISENO.es.md).
