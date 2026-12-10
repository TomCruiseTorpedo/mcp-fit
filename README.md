# mcp-fit

[![CI](https://github.com/TomCruiseTorpedo/mcp-fit/actions/workflows/ci.yml/badge.svg)](https://github.com/TomCruiseTorpedo/mcp-fit/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

**Score MCP servers for agent-usability — then auto-fix them.**

Plenty of tools let you *expose* an MCP server. None tell you whether it is actually *agent-friendly*: clean namespacing, strict params, lean typed outputs, helpful errors, low tool-selection confusion. `mcp-fit` does.

It connects to a target MCP server, scores it across five contract-usability axes, runs real agent tasks against it, and — in `fix` mode — rewrites the server's tool and parameter descriptions to measurably raise that score, proving the gain with a before/after delta.

The scorecard axes are the provider-side dual of the RubricRefine tool-use contract taxonomy (arXiv 2605.09730): `namespacing`, `tool-selection-confusion`, `param-strictness`, `output-leanness`, `error-helpfulness`.

## Quickstart

Score the bundled strawman server (a deliberately bad in-memory note store):

> Scanning **your own** server needs no clone → `npx mcp-fit scan -- <your-server-command>`. The walkthrough below uses the repo's bundled strawman fixture, so it is clone-based.

```bash
# 1. Clone and install
git clone <repo-url> mcp-fit && cd mcp-fit
npm install

# 2. Install strawman dependencies
cd fixtures/strawman-server && npm install && cd ../..

# 3. Build mcp-fit
npm run build

# 4. Scan the strawman — renders a scorecard and writes compat.json + evals.jsonl
node dist/cli.js scan \
  --out ./out \
  -- fixtures/strawman-server/node_modules/.bin/tsx fixtures/strawman-server/server.ts
```

Expected output (lint-only — the deterministic badge scores only the axes static lint can verify; behavioural axes are eval-only):

```
┌────────────────────────────────────────────────────────────┐
│  mcp-fit scorecard · strawman v0.1.0 (stdio)               │
├────────────────────────────────────────────────────────────┤
│  Axis                             Score   Grade Findings   │
├────────────────────────────────────────────────────────────┤
│  namespacing                      9  /10  A     0err 1warn │
│  tool-selection-confusion         —  /10  ·     eval-only  │
│  param-strictness                 1  /10  F     7err 0warn │
│  output-leanness                  —  /10  ·     eval-only  │
│  error-helpfulness                —  /10  ·     eval-only  │
├────────────────────────────────────────────────────────────┤
│  LINT SCORE (deterministic)   5.6 / 10                     │
│  WEIGHTED AGGREGATE           5.6 / 10  [grade: C]         │
└────────────────────────────────────────────────────────────┘
```

The `—` axes are **eval-only**: static lint cannot grade runtime output shape, error quality, or tool-selection confusion, so the deterministic badge does not claim a verdict on them. Scoring those stochastically uses the dynamic eval harness (`src/eval/`), which is currently programmatic-only — not yet exposed as a CLI flag. Two eval drivers exist behind the same `Harness` interface: `ClaudeHarness` (Anthropic SDK, needs `ANTHROPIC_API_KEY`) and `AcpHarness` (drives any [Agent Client Protocol](https://agentclientprotocol.com/) registry coding agent — Claude Code, Gemini CLI, and 25+ others — as the eval driver; token cost is reported as `null` because ACP does not expose cumulative usage). By default `AcpHarness` runs each agent with a disposable HOME and an allowlisted environment, so your own agent configuration, skills and MCP servers do not colour its scores; the agent receives only the credentials it declares (for `claude-agent-acp`, `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`). ACP tasks can also check that an agent correctly makes no tool calls, and grade a closed set of reported values against both an answer key and the server's actual output (ADR-G8).

### Keyless red→green (no API key)

`fixtures/strawman-fixed-server` is the strawman with clean contracts. Scan both and compare the deterministic LINT SCORE — a reproducible before/after with no LLM call:

```bash
# install the fixed-server fixture's deps (first time only)
cd fixtures/strawman-fixed-server && npm install && cd ../..

# bad: 5.6 / 10  (param-strictness F)
node dist/cli.js scan -- fixtures/strawman-server/node_modules/.bin/tsx fixtures/strawman-server/server.ts
# fixed: 10 / 10  (A)
node dist/cli.js scan -- fixtures/strawman-fixed-server/node_modules/.bin/tsx fixtures/strawman-fixed-server/server.ts
```

> See `sample-artifacts/` for a pre-generated `compat.json` and `evals.jsonl` from the strawman run.

### Auto-fix mode

Generate improved descriptions and show the before/after delta:

```bash
node dist/cli.js fix \
  --out ./out \
  -- fixtures/strawman-server/node_modules/.bin/tsx fixtures/strawman-server/server.ts
```

> **Note:** with `ANTHROPIC_API_KEY` set, `fix` uses Claude to rewrite descriptions; without it, `fix` falls back to rule-based heuristics (no LLM call). Set the key in your environment for Claude-powered rewrites.

### SSE / HTTP transport

```bash
node dist/cli.js scan --sse http://localhost:3001/sse
node dist/cli.js fix  --sse http://localhost:3001/sse --out ./out
```

### A2A Agent Card scoring

`mcp-fit` also scores [A2A](https://a2a-protocol.org/) v1.0 Agent Cards — the discovery
document a remote agent publishes at `/.well-known/agent-card.json`. Deterministic,
keyless, and offline by default; fetching a live card is an explicit `--url` opt-in.

```bash
# bad card: ~5.3 / 10 (C) — missing REQUIRED fields, duplicate skill ids, unsigned
node dist/cli.js card fixtures/agent-cards/strawman-card.json
# clean card: 10 / 10 (A), signature structural tier passed
node dist/cli.js card fixtures/agent-cards/clean-card.json
# live card (network opt-in; bare origins get /.well-known/agent-card.json appended)
node dist/cli.js card --url https://agent.example.com
```

**Scoring an agent you are running yourself?** Use the file form — it is the
primary path, not a fallback. `--url` exists for fetching a *published* card
over the public internet, and it refuses loopback and private destinations
outright (see [Outbound destinations](#outbound-destinations)), so aiming it at
your own machine will decline. Save the card and score it offline:

```bash
curl -s localhost:3000/.well-known/agent-card.json > card.json
node dist/cli.js card card.json
```

One extra command, and it keeps a card-scoring tool structurally unable to be
pointed at your own network — including by a redirect inside someone else's card.

Seven card axes (`card-completeness`, `skill-namespacing`, `skill-selection-overlap`,
`signature-hygiene`, `security-declaration-consistency`, `extension-hygiene`,
`interface-hygiene`) — all deterministic; artifact is `card-compat.json`.

Signature verification is tiered (A2A §8.4.3: default-strip → JCS RFC 8785 → JWS):
structural by default; `--verify-keys <jwks.json>` verifies against a local trusted
key store (`crypto-pinned` — the trust anchor); `--verify-jku` additionally fetches
the header `jku` JWKS (network opt-in; proves integrity + key possession, not
provenance). A failed verification grants no tier and raises an error finding.

The signer side ships as a library: `signAgentCard` / `generateCardSigningKeys` /
`jwksFromPrivateJwk` (`src/a2a/sign.ts`) sign a card per §8.4.2 using the SAME
canonicalization the verifier applies — the two cannot drift. See
`docs/adr/ADR-F-a2a-card-scoring.md`.

> **npm note:** the published `mcp-fit` package (0.1.1) predates the A2A card
> lane, the outbound destination guard and `--sandbox` — `card`, the verify flags,
> the signing library and those two are on `main` and will ship in 0.2.0. Until
> then, use the clone-based commands above.

### Sandboxing a scanned server (`--sandbox`)

Scanning an untrusted MCP server means **running it** — the default `scan` path
spawns the process and completes the MCP handshake before anything is scored.
By default that process gets a disposable `HOME` and nothing more: it runs as
you, and absolute paths still resolve. Every `compat.json` records what actually
applied in `isolationPosture`, and by default that reads `none`.

Install the optional dependency and pass `--sandbox` to wrap the target in a
real OS sandbox:

```bash
npm install @anthropic-ai/sandbox-runtime
mcp-fit scan --sandbox -- node my-server.js
```

With it, credential paths (`~/.ssh`, `~/.aws`, `~/.npmrc`, …) are unreadable to
the target and network access is denied. On macOS the containment self-test then
passes and the posture rises to `namespace`.

Three things worth knowing:

- **Presence is not proof.** A containment probe runs in the same wrapped
  context the server gets, and the posture reflects what that probe measured. A
  sandbox that is installed but silently degraded still reports `none`.
- **`--live`** (the LLM-driven eval harness) is refused outright when
  containment is absent, so on a machine without the sandbox it will decline
  rather than hand a model an uncontained server.
- **Verified on macOS.** Linux additionally needs `bubblewrap` and `socat` from
  your package manager; Linux and Windows are not yet verified here. On any
  platform where the sandbox cannot start, mcp-fit falls back to the default
  path and says why — it does not pretend.

### Outbound destinations

Two of `mcp-fit`'s requests go to a URL chosen by something other than you:
`--url` takes an origin you supply but may not have reviewed, and `--verify-jku`
fetches a JWKS at an address read from *inside the card being scored* — chosen,
in other words, by the party under inspection.

Both go through a destination guard. It refuses non-`http(s)` schemes and any
address in loopback, RFC1918, CGNAT, link-local (including the cloud metadata
endpoint `169.254.169.254`), `::1`, ULA, multicast or reserved space. Three
details are what make it a guard rather than a gesture:

- It classifies the **resolved address**, not the hostname string — so
  `2130706433`, `0177.0.0.1`, `::ffff:169.254.169.254`, and a perfectly ordinary
  name whose DNS record points somewhere private are all caught. IPv4-mapped,
  NAT64 and 6to4 forms are unwrapped and re-checked.
- It **re-checks every redirect hop**. Guarding only the first request means a
  302 walks you to the metadata endpoint anyway.
- It **fails closed**: unresolvable, unparseable or unrecognised means refuse.

A `jku` pointing somewhere private is reported as its own finding
(`jku-destination-blocked`), separate from an ordinary fetch failure — a card
naming an internal address is a signal about the card, not about the network.

There is no flag to disable this. Known residual, stated rather than glossed:
DNS rebinding, since the address is resolved once for the check and again for
the connection.

### After `npm link` or `npm install -g mcp-fit`

```bash
mcp-fit scan -- node my-server.js
mcp-fit fix  -- npx -y @my-org/my-server --out ./results
mcp-fit help
```

## CLI reference

```
mcp-fit scan [--out <dir>] -- <command> [args...]
mcp-fit scan [--out <dir>] --sse <url>
mcp-fit fix  [--out <dir>] -- <command> [args...]
mcp-fit fix  [--out <dir>] --sse <url>
mcp-fit card <path/to/agent-card.json> [--out <dir>] [--verify-keys <jwks.json>] [--verify-jku]
mcp-fit card --url <url> [--out <dir>] [--verify-keys <jwks.json>] [--verify-jku]
mcp-fit help
mcp-fit --version
```

| Option | Default | Description |
|--------|---------|-------------|
| `--out <dir>` | `.` | Directory for emitted artifacts |
| `--sse <url>` | — | SSE transport URL (instead of `-- cmd`) |
| `--url <url>` | — | `card` only: fetch a live Agent Card (explicit network opt-in; loopback and private destinations refused — score a local agent via the file form) |
| `--verify-keys <jwks.json>` | — | `card` only: verify signatures against a trusted JWKS (`crypto-pinned` tier) |
| `--verify-jku` | off | `card` only: also fetch the header `jku` JWKS (`crypto-jku` tier; network opt-in) |
| `--version`, `-v` | — | Print the installed version (just the number) and exit 0. Replaces the subcommand; read from `package.json` at runtime |

## Scorecard axes

| Axis | Lineage | Measures |
|------|---------|----------|
| `namespacing` | tool-choice | tools distinguishable; documented path obvious |
| `tool-selection-confusion` | tool-choice | overlapping / ambiguous tools that mislead selection |
| `param-strictness` | call-signature | unambiguous signatures; clear required args |
| `output-leanness` | output-contract | typed values vs labeled prose / token bloat |
| `error-helpfulness` | provider-only | errors that guide recovery vs opaque failures |

Scores are 1–10 ordinal (10 = trivially correct; 1–4 = very easy to get wrong).
The lint score is deterministic and badge-able. The eval score (stochastic, via the `src/eval/` harness) is reported with variance.

## Artifacts

| File | Schema | Content |
|------|--------|---------|
| `compat.json` | `schemas/compat.schema.json` | Full scorecard (all axes, findings, aggregate) |
| `evals.jsonl` | `schemas/evals.schema.json` | Per-task agent traces (one JSON object per line) |
| `card-compat.json` | `schemas/card-compat.schema.json` | A2A Agent Card scorecard (card axes, findings, signature report) |

## Development

```bash
npm run typecheck   # tsc --noEmit
npm run build       # compile src/ → dist/
npm test            # vitest run
```

## Security

- `ANTHROPIC_API_KEY` — used by `fix` for Claude-powered rewrites (falls back to rule-based without it) and by the eval harness. Never commit it; load from your environment or a gitignored `.env`.
- `mcp-fit` spawns and queries servers with your consent; never auto-runs an untrusted server without an explicit command.

## Architecture

```
src/connect/   MCP client, transports, introspect, proxy    B-001
src/lint/      deterministic rule engine + rules             B-002
fixtures/      strawman servers, agent cards, task corpus    B-003
src/report/    artifact emitter + schema validation          B-004
src/eval/      dynamic-eval runner (Claude + ACP harnesses)  B-005
src/score/     scorer + contract-rubric loop                 B-006
src/fix/       description rewriter + re-validate + delta    B-007
src/cli.ts     CLI entry point                               B-008
src/a2a/       A2A Agent Card lint/score, verify + sign      ADR-F
```

Source of truth: `specs/mcp-fit/spec.md` · Implementation plan: `plan.md` · Issue tracking: `tasks.md`

## Related

`mcp-fit` is the **score** third of a trilogy: [leasebroker](https://github.com/TomCruiseTorpedo/leasebroker)
governs what an agent may do (capability leases), and [gatewarden](https://github.com/TomCruiseTorpedo/gatewarden)
fuses both into one in-path gateway — for MCP servers and, via the A2A lanes, remote agents.

## License

Apache-2.0 — see `LICENSE`.
