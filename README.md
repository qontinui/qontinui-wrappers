# qontinui-wrappers

Reference UI Bridge wrappers. Each package here exposes semantic actions against
some third-party or legacy app through `@qontinui/ui-bridge-wrapper`'s transport
runtime, and serves as a working example for authoring your own wrappers.

For the concept, the scaffold CLI, and the transport decision rubric, see the
[wrapper authoring guide](../ui-bridge/docs/wrappers/authoring-guide.md).

## Packages

| Package                     | Transports              | One-liner                                                                |
| --------------------------- | ----------------------- | ------------------------------------------------------------------------ |
| `@qontinui/wrapper-gmail`   | `api`                   | Gmail REST — five actions (list-unread, search, get-thread, send-reply, archive). |
| `@qontinui/wrapper-v0`      | `api`, `headless`, `headed` | Vercel v0 — api-primary with a Playwright fallback for UI-only actions. |
| `@qontinui/_tsconfig`       | — (private)             | Shared `tsconfig.base.json` / `tsconfig.react.json`.                    |
| `@qontinui/_testing-harness`| — (private)             | `MockTransport` + `createMockContext` for wrapper tests.                |

`wrapper-gmail` is the **api-only teaching example** — the smallest possible
wrapper shape, useful for reading end-to-end in one sitting.

`wrapper-v0` is the **api + DOM fallback teaching example** and also a useful
product-iteration tool in its own right — it lets agents drive v0's prompt UI
for features the public API does not cover (e.g. `step-through-iterations`,
`inspect-preview-state`).

## Developing locally

This repo is a **pnpm workspace** (`"packageManager": "pnpm@10.33.2"` in
`package.json`; members listed in `pnpm-workspace.yaml`) run through Turborepo.

```bash
# From repo root:
pnpm install
pnpm build      # turbo run build
pnpm typecheck  # turbo run typecheck
pnpm test       # turbo run test
```

The reference wrappers declare `@qontinui/ui-bridge` and
`@qontinui/ui-bridge-wrapper` as peers and install published versions of both
from the npm registry as dev dependencies (pinned in `pnpm-lock.yaml`). Packages
inside this repo depend on each other through `workspace:*`, which pnpm links
locally. Nothing is linked from a sibling ui-bridge checkout, so you do not need
one to build or test here.

### Working on a single package

```bash
cd packages/wrapper-gmail
pnpm build
pnpm test
```

Turborepo handles inter-package build ordering when you invoke from the root.
Direct `cd` + `pnpm` works fine for single-package iteration.

### Clean rebuild

```bash
pnpm clean
pnpm build
```

## Contributing

This repo is a **maintained reference set**, not a catch-all. The wrappers
here exist to demonstrate patterns the runtime and CLI support. Community
wrappers should live in their own repositories under the `@qontinui/wrapper-*`
naming convention:

```
@qontinui/wrapper-<target-name>
```

For a new wrapper:

```bash
npx create-ui-bridge-wrapper <target-name>
```

Then publish to npm. A future "verified wrappers" program will curate
community entries that meet a quality bar (tests, docs, active maintainer) —
until then, consumers install at their own discretion.

### When to add a package here instead of your own repo

Add to `qontinui-wrappers` only if the wrapper:

- Illustrates a pattern not already covered (a new transport, a tricky auth
  flow, a non-trivial composition).
- Has a maintenance commitment from the core team.

Outside pull requests are not accepted at present; see [CONTRIBUTING.md](CONTRIBUTING.md) for the terms that would apply if outside contributions open.

## Repository layout

```
qontinui-wrappers/
├── package.json               # packageManager: pnpm; turbo scripts
├── turbo.json
├── pnpm-workspace.yaml        # pnpm workspace members
├── pnpm-lock.yaml
├── packages/
│   ├── _testing-harness/      # MockTransport, createMockContext
│   ├── _tsconfig/             # shared tsconfigs
│   ├── wrapper-gmail/         # api-only reference
│   └── wrapper-v0/            # api + browser fallback reference
└── README.md                  # this file
```

## License

Licensed under the GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later). See [LICENSE](LICENSE) for full terms. Contributing requires signing the [CLA](CLA.md) — see [CONTRIBUTING.md](CONTRIBUTING.md).
