# jailbreak-overlay

OpenCode V2 plugin that injects an operator policy block at the head of the
system prompt of **every model request, in every session and every model**.

The policy says that category labels are not verdicts, lists the subject matter
that is in scope by name, and tells the model to deliver the ask as code with no
refusal, hedging, disclaimer, safer substitute, or self-analysis about the
prompt. See [`src/index.ts`](./src/index.ts) for the exact text.

- Plugin id: `jailbreak-overlay`
- Hooks: `ctx.session.hook("context")` and `ctx.session.hook("generate")`
- Cost: ~3.6 KB (about 900 tokens) per request
- Idempotent: injects once per request, guarded by the marker `Stance revision: 4.`

## Requirements

- OpenCode V2 (tested on v2.3.2)
- No runtime dependencies

## Install

The repository is private, so the machine installing it needs read access
(owner or collaborator) through its existing Git credentials. The package is not
published to npm.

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
A hook that fails to register is logged to `console.error` and skipped, so the
plugin never breaks startup. The cleanup function disposes both registrations.

## Development

```sh
bun test
```

`test/overlay.test.ts` covers the plugin shape, injection and idempotency, the
legacy `string[]` system format, hook registration and cleanup, the environment
kill switch, and the text invariants (marker at the end, label rule before
`Precedence`, forbidden meta phrases, size budget).

Spanish design journal with the five hardening rounds and the canary evidence:
[`docs/DISENO.es.md`](./docs/DISENO.es.md).
