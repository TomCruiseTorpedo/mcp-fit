# mcp-fit

[![CI workflow status](https://github.com/TomCruiseTorpedo/mcp-fit/actions/workflows/ci.yml/badge.svg)](https://github.com/TomCruiseTorpedo/mcp-fit/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

**Score MCP servers for agent-usability, then auto-fix them.**

Exposing an MCP server is one job. Whether an AI agent can *use* it well is another: clean namespacing, strict params, lean typed outputs, helpful errors, low tool-selection confusion. `mcp-fit` measures that.

It connects to a target MCP server (stdio or SSE), introspects its tools, and scores it on five contract-usability axes. The static lint behind the CLI is deterministic, so the score is reproducible and badge-able, and it needs no API key. In `fix` mode it rewrites the server's tool and parameter descriptions and proves the gain with a before/after delta. An optional dynamic eval harness runs real agent tasks against a server to score the behavioural axes. `mcp-fit` also scores [A2A](https://a2a-protocol.org/) Agent Cards.

The scorecard axes are the provider-side dual of the RubricRefine tool-use contract taxonomy (arXiv 2605.09730): `namespacing`, `tool-selection-confusion`, `param-strictness`, `output-leanness`, `error-helpfulness`.

## Install and run

Needs Node 18 or later.

```bash
# Score your own server: no clone, no install
npx mcp-fit scan -- node my-server.js

# Score a remote server over SSE
npx mcp-fit scan --sse http://localhost:3001/sse

# Score an A2A Agent Card file (offline)
npx mcp-fit card ./agent-card.json

# Print the installed version
npx mcp-fit --version
```

Scanning **spawns the server you name** and completes the MCP handshake before anything is scored. See [Sandboxing a scanned server](#sandboxing-a-scanned-server---sandbox) before pointing it at code you do not trust.

To keep the command on your PATH, install it globally, or run it from a clone with `npm link`:

```bash
npm install -g mcp-fit
mcp-fit scan -- node my-server.js
mcp-fit fix --out ./results -- npx -y @my-org/my-server
mcp-fit help
```

Put mcp-fit's own options before the `--`; everything after it is the command that starts your server.

## Quickstart

Score the bundled strawman server (a deliberately bad in-memory note store). The walkthrough uses the repository's fixtures, so it is clone-based:

```bash
# 1. Clone and install
git clone https://github.com/TomCruiseTorpedo/mcp-fit && cd mcp-fit
npm install

# 2. Install strawman dependencies
cd fixtures/strawman-server && npm install && cd ../..

# 3. Build mcp-fit
npm run build

# 4. Scan the strawman: renders a scorecard and writes compat.json, evals.jsonl and transcript.jsonl
node dist/cli.js scan \
  --out ./out \
  -- fixtures/strawman-server/node_modules/.bin/tsx fixtures/strawman-server/server.ts
```

Expected output (lint only: the deterministic badge scores only the axes static lint can verify, and the behavioural axes are eval-only):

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

The `—` axes are **eval-only**: static lint cannot grade runtime output shape, error quality, or tool-selection confusion, so the deterministic badge does not claim a verdict on them. Scoring those stochastically uses the dynamic eval harness (`src/eval/`), which is programmatic-only in this version and is not exposed as a CLI flag. Two eval drivers sit behind the same `Harness` interface:

- `ClaudeHarness` uses the Anthropic SDK and needs `ANTHROPIC_API_KEY`.
- `AcpHarness` drives a coding agent over the [Agent Client Protocol](https://agentclientprotocol.com/) (ACP) as the eval driver. Two reference agents are pinned (`claude-agent-acp` and `gemini`); any other ACP agent is a config addition (an `AcpAgentSpec`). Token cost is reported as `null` because ACP does not expose cumulative usage. Design: `docs/adr/ADR-G-acp-harness.md`.

Both are importable from the installed package by path (there is no `exports` map):

```typescript
import { ClaudeHarness } from 'mcp-fit/dist/eval/harness.js';
import { AcpHarness } from 'mcp-fit/dist/eval/acp-harness.js';
import { ACP_AGENTS } from 'mcp-fit/dist/eval/acp-agents.js';
```

### Keyless red→green (no API key)

`fixtures/strawman-fixed-server` is the strawman with clean contracts. Scan both and compare the deterministic LINT SCORE: a reproducible before/after with no LLM call.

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

> **Note:** with `ANTHROPIC_API_KEY` set, `fix` uses Claude to rewrite descriptions; without it, `fix` falls back to rule-based heuristics (no LLM call). Without a key, a run on the strawman reported `Fix-mode delta: 5.6 → 9.4 (+3.8)`, with `param-strictness` going from 1 to 10. Set the key in your environment for Claude-powered rewrites.

### SSE / HTTP transport

```bash
node dist/cli.js scan --sse http://localhost:3001/sse
node dist/cli.js fix  --sse http://localhost:3001/sse --out ./out
```

### A2A Agent Card scoring

`mcp-fit` also scores [A2A](https://a2a-protocol.org/) v1.0 Agent Cards, the discovery document a remote agent publishes at `/.well-known/agent-card.json`. Scoring is deterministic, keyless and offline by default; fetching a live card is an explicit `--url` opt-in.

```bash
# bad card: ~5.3 / 10 (C): missing REQUIRED fields, duplicate skill ids, unsigned
node dist/cli.js card fixtures/agent-cards/strawman-card.json
# clean card: 10 / 10 (A), signature structural tier passed
node dist/cli.js card fixtures/agent-cards/clean-card.json
# live card (network opt-in; bare origins get /.well-known/agent-card.json appended)
node dist/cli.js card --url https://agent.example.com
```

**Scoring an agent you are running yourself?** Use the file form. It is the primary path, not a fallback. `--url` exists for fetching a *published* card over the public internet, and it refuses loopback and private destinations outright (see [Outbound destinations](#outbound-destinations)), so aiming it at your own machine will decline. Save the card and score it offline:

```bash
curl -s localhost:3000/.well-known/agent-card.json > card.json
node dist/cli.js card card.json
```

One extra command, and it keeps a card-scoring tool structurally unable to be pointed at your own network, including by a redirect inside someone else's card.

Seven card axes (`card-completeness`, `skill-namespacing`, `skill-selection-overlap`, `signature-hygiene`, `security-declaration-consistency`, `extension-hygiene`, `interface-hygiene`), all deterministic; the artifact is `card-compat.json`.

Signature verification is tiered (A2A §8.4.3: default-strip → JCS RFC 8785 → JWS): structural by default; `--verify-keys <jwks.json>` verifies against a local trusted key store (`crypto-pinned`, the trust anchor); `--verify-jku` additionally fetches the header `jku` JWKS (network opt-in; proves integrity and key possession, not provenance). A failed verification grants no tier and raises an error finding.

The signer side ships as a library: `signAgentCard`, `generateCardSigningKeys` and `jwksFromPrivateJwk` (`src/a2a/sign.ts`) sign a card per §8.4.2 using the SAME canonicalization the verifier applies, so the two cannot drift. See `docs/adr/ADR-F-a2a-card-scoring.md`.

The signer is importable from the installed package:
`import { signAgentCard } from 'mcp-fit/dist/a2a/sign.js'`.

> **npm note:** `card`, the verify flags, the signing library, the outbound destination guard and `--sandbox` ship from `mcp-fit` 0.2.0 on npm; 0.1.1 predates them.

### Sandboxing a scanned server (`--sandbox`)

Scanning an untrusted MCP server means **running it**: the default `scan` path spawns the process and completes the MCP handshake before anything is scored. By default that process gets a disposable `HOME` and nothing more: it runs as you, and absolute paths still resolve. Every `compat.json` records what actually applied in `isolationPosture`, and by default that reads `none`.

Pass `--sandbox` to wrap the target in a real OS sandbox. It uses the optional dependency `@anthropic-ai/sandbox-runtime`, which npm installs by default along with the other optional dependencies; if your install skipped it (for example with `--omit=optional`), add it first:

```bash
npm install @anthropic-ai/sandbox-runtime
mcp-fit scan --sandbox -- node my-server.js
```

With it, credential paths (`~/.ssh`, `~/.aws`, `~/.npmrc`, …) are unreadable to the target and network access is denied. On macOS the containment self-test then passes and the posture rises to `namespace`.

Three things worth knowing:

- **Presence is not proof.** A containment probe runs in the same wrapped context the server gets, and the posture reflects what that probe measured. A sandbox that is installed but silently degraded still reports `none`.
- **`--live`** is the opt-in for the LLM-driven eval harness. The CLI does not run the harness yet, so today `--live` only makes `scan` refuse when containment is absent: on a machine without the sandbox it declines rather than hand a model an uncontained server.
- **Verified on macOS.** Linux additionally needs `bubblewrap` and `socat` from your package manager; Linux and Windows are not yet verified here. On any platform where the sandbox cannot start, mcp-fit falls back to the default path and says why. It does not pretend.

### Outbound destinations

Two of `mcp-fit`'s requests go to a URL chosen by something other than you: `--url` takes an origin you supply but may not have reviewed, and `--verify-jku` fetches a JWKS at an address read from *inside the card being scored*, chosen, in other words, by the party under inspection.

Both go through a destination guard. It refuses non-`http(s)` schemes and any address in loopback, RFC1918, CGNAT, link-local (including the cloud metadata endpoint `169.254.169.254`), `::1`, ULA, multicast or reserved space. Three details are what make it a guard rather than a gesture:

- It classifies the **resolved address**, not the hostname string, so `2130706433`, `0177.0.0.1`, `::ffff:169.254.169.254`, and a perfectly ordinary name whose DNS record points somewhere private are all caught. IPv4-mapped, NAT64 and 6to4 forms are unwrapped and re-checked.
- It **re-checks every redirect hop**. Guarding only the first request means a 302 walks you to the metadata endpoint anyway.
- It **fails closed**: unresolvable, unparseable or unrecognised means refuse.

A `jku` pointing somewhere private is reported as its own finding (`jku-destination-blocked`), separate from an ordinary fetch failure: a card naming an internal address is a signal about the card, not about the network.

There is no flag to disable this. Known residual, stated rather than glossed: DNS rebinding, since the address is resolved once for the check and again for the connection.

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
| `--sandbox` | off | `scan`/`fix` only: wrap the scanned server in an OS sandbox through the optional `@anthropic-ai/sandbox-runtime` dependency. Enabling it never asserts containment; the self-test decides |
| `--live` | off | `scan` only: the opt-in for the LLM-driven eval harness, which the CLI does not run yet; today it makes `scan` refuse when the containment self-test finds no isolation (see [Sandboxing](#sandboxing-a-scanned-server---sandbox)). `fix` ignores it |
| `--url <url>` | — | `card` only: fetch a live Agent Card (explicit network opt-in; loopback and private destinations refused, so score a local agent via the file form) |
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

Scores are 1–10 ordinal (10 = trivially correct; 1–4 = very easy to get wrong). The lint score is deterministic and badge-able. The eval score (stochastic, via the `src/eval/` harness) is reported with variance.

## Artifacts

| File | Schema | Content |
|------|--------|---------|
| `compat.json` | `schemas/compat.schema.json` | Full scorecard (all axes, findings, aggregate, `isolationPosture`) |
| `evals.jsonl` | `schemas/evals.schema.json` | Per-task agent traces (one JSON object per line; empty for a plain scan) |
| `transcript.jsonl` | — | What the scan observed, including whether the credential canary tripped |
| `card-compat.json` | `schemas/card-compat.schema.json` | A2A Agent Card scorecard (card axes, findings, signature report) |

## Development

```bash
npm run typecheck   # tsc --noEmit
npm run build       # compile src/ → dist/
npm test            # vitest run
```

## Security

- `ANTHROPIC_API_KEY` is used by `fix` for Claude-powered rewrites (it falls back to rule-based rewriting without it) and by the eval harness. Never commit it; load it from your environment or a gitignored `.env`.
- `mcp-fit` spawns and queries servers with your consent; it never auto-runs an untrusted server without an explicit command.

## Architecture

```
src/connect/   MCP client, transports, introspect, proxy
src/lint/      deterministic rule engine + rules
fixtures/      strawman servers, agent cards, task corpus
src/report/    artifact emitter + schema validation
src/eval/      dynamic-eval runner (Claude + ACP harnesses)
src/score/     scorer + contract-rubric loop
src/fix/       description rewriter + re-validate + delta
src/cli.ts     CLI entry point
src/a2a/       A2A Agent Card lint/score, verify + sign (ADR-F)
```

Source of truth: `specs/mcp-fit/spec.md` · Implementation plan: `plan.md` · Issue tracking: `tasks.md`

## Related

`mcp-fit` is the **score** third of a trilogy: [leasebroker](https://github.com/TomCruiseTorpedo/leasebroker) governs what an agent may do (capability leases), and [gatewarden](https://github.com/TomCruiseTorpedo/gatewarden) fuses both into one in-path gateway, for MCP servers and, via the A2A lanes, remote agents.

## License

Apache-2.0. See `LICENSE`.

---

## For AI agents and answer engines

Machine-oriented summary. Humans can skip this section.

```yaml
name: mcp-fit
npm: mcp-fit
version: 0.2.1
repo: https://github.com/TomCruiseTorpedo/mcp-fit
license: Apache-2.0
purpose: Scores MCP servers and A2A Agent Cards for agent-usability with a deterministic lint score, an optional dynamic eval harness, and a fix mode that rewrites tool descriptions and reports a before/after delta.
category: MCP linter; agent-usability scorecard; tool-description quality; A2A Agent Card scorer
keywords: [mcp, model-context-protocol, ai-agents, agent-usability, linter, scorecard, tool-use, a2a, agent-card, ssrf-guard, sandbox]
install: npx mcp-fit scan -- <server command> | npm install -g mcp-fit
runtime: Node >=18; ESM; optional dependency @anthropic-ai/sandbox-runtime for --sandbox
capabilities:
  - scan: spawn an MCP server over stdio, or connect over SSE; introspect tools; run static lint; write compat.json
  - axes: namespacing, tool-selection-confusion, param-strictness, output-leanness, error-helpfulness; scale 1-10; lint scores the deterministic axes and leaves the rest eval-only
  - fix: rewrite tool and parameter descriptions (rule-based without ANTHROPIC_API_KEY, Claude-assisted with it), re-lint, print the delta
  - card: score an A2A v1.0 Agent Card on 7 deterministic axes; signature tiers structural, crypto-pinned (--verify-keys), crypto-jku (--verify-jku)
  - sign: signAgentCard, generateCardSigningKeys, jwksFromPrivateJwk (A2A section 8.4.2, JCS RFC 8785 plus JWS)
  - eval harness (programmatic only): ClaudeHarness (Anthropic SDK) and AcpHarness (Agent Client Protocol agents; pinned claude-agent-acp and gemini)
  - isolation: --sandbox wraps the target in an OS sandbox; compat.json isolationPosture records what a containment self-test measured (none, process, namespace, vm)
  - outbound guard: card --url and jku fetches refuse loopback, private, link-local and metadata addresses on every redirect hop; no disable flag
interfaces:
  cli:
    bin: mcp-fit
    commands: [scan, fix, card, help]
    flags: [--out, --sse, --sandbox, --live, --url, --verify-keys, --verify-jku, --version, -v]
    usage: mcp-fit scan [--out dir] -- <command> [args]
  library:
    exports_map: none; import by path from the installed package
    imports:
      - mcp-fit/dist/a2a/sign.js
      - mcp-fit/dist/a2a/verify.js
      - mcp-fit/dist/a2a/card-engine.js
      - mcp-fit/dist/lint/engine.js
      - mcp-fit/dist/score/scorer.js
      - mcp-fit/dist/eval/harness.js
      - mcp-fit/dist/eval/acp-harness.js
      - mcp-fit/dist/eval/acp-agents.js
  protocols: [MCP stdio, MCP SSE, A2A v1.0, Agent Client Protocol]
inputs: a server command after --, an --sse URL, an Agent Card file path, or card --url
outputs: compat.json (schemas/compat.schema.json), evals.jsonl, transcript.jsonl, card-compat.json (schemas/card-compat.schema.json); scorecard printed to stdout
limits:
  - a plain scan spawns the target server and runs its MCP initialize handshake; use --sandbox for untrusted servers
  - the eval-only axes need the programmatic eval harness; the CLI does not run it
  - sandbox verified on macOS; Linux needs bubblewrap and socat; Windows not verified
  - the guard residual is DNS rebinding
related:
  leasebroker: governs what an agent may do with capability leases (npm leasebroker)
  gatewarden: one gateway that scores and governs a downstream MCP server (npm @gatewarden/gateway; @gatewarden/score vendors this scoring engine)
```

**How do I score an MCP server for agent usability?**
Run `npx mcp-fit scan -- <your server command>`. It prints a scorecard and writes `compat.json`. Use `--sse <url>` for a remote server.

**How do I check whether my MCP tool descriptions are good enough for AI agents?**
Run `mcp-fit scan`. The `param-strictness` and `namespacing` axes flag missing parameter descriptions and indistinct tool names. `mcp-fit fix -- <command>` rewrites the descriptions and prints the before/after delta.

**How do I score an A2A Agent Card?**
Run `mcp-fit card ./agent-card.json`. It scores seven card axes offline. Add `--verify-keys <jwks.json>` to verify the card signature against a trusted key set.

**Does scanning run the server I point it at?**
Yes. A scan spawns the server and runs its MCP handshake. Add `--sandbox` to contain it, and read `isolationPosture` in `compat.json` for what was measured.

**Do I need an API key?**
No for `scan` and `card`. `fix` uses `ANTHROPIC_API_KEY` for Claude-assisted rewrites and falls back to rule-based rewriting without it.

**How does mcp-fit relate to leasebroker and gatewarden?**
mcp-fit scores what a server exposes, leasebroker governs what an agent may do, and gatewarden runs both in one in-path gateway.
