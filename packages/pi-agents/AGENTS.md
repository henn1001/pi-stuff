# pi-agents

Vendored fork of [`mavam/pi-agents`](https://github.com/mavam/pi-agents) (`docs/design.md` documents core abstractions).

Before modifying this package or syncing upstream, read [FORK.md](FORK.md).
Preserve its fork invariants unless the user explicitly changes them.
It is the source of truth for upstream provenance and the sync procedure.

## Architecture & validation

- Only `src/host`, `src/agents`, and `src/ui/attach.ts` may import `@earendil-works/pi-durable`; everything else goes through `AgentService`.
- Keep user-facing docs under `docs/` in sync with behavior changes; keep `README.md` concise.
- Validate with `bun run typecheck` and `bun run biome:check` from `packages/pi-agents`. Root `oxfmt`, `oxlint`, and `tsconfig.json` intentionally ignore `packages/pi-agents` to avoid formatting churn against upstream.

## Test safety

- Never run the vendored upstream test suite, including package-wide `bun test`, `bun run test`, or scripts that invoke them. Tests create fixtures under `$HOME/.agents/skills`; if the test preload is skipped, they can create or overwrite skills in the user's real home directory. Use typecheck and Biome validation instead.
