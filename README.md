# PocketBase Cookbook — define player identity, private profiles, and entitlement boundaries

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs</strong><br>
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A **PocketBase cookbook** for game backends: player authentication, kit unlocks, leaderboards, and administration. Patterns focus on the ZQM Labs game-backend use case rather than attempting to duplicate the general PocketBase manual. Examples use synthetic accounts and placeholder values only. Never commit real player records, tokens, credentials, or production database files.

## Purpose and scope

Backend patterns for player authentication, private profiles, and server-controlled entitlement boundaries. The reference projector client does not implement the trusted PocketBase endpoint.

## Status

**Status:** Active, public — player-auth guidance, an opt-in API access-test harness, a server-side entitlement-projector transport client, and network-free CI tests. CI validates syntax and client contracts; it does not execute API authorization tests against a live PocketBase instance or prove the separate trusted projector endpoint exists.

**What this repository is:** Practical backend patterns for game auth, entitlement checks, leaderboard integrity, and safe administration.

**What it contributes:** Part of the ZQM Labs game-development portfolio. It complements ZQM Computing's geospatial cookbook series by focusing on game identity, authorization, and backend operations.

**Quality bar:** Every pattern should name its trust boundaries, show how to test both allowed and denied requests, state its PocketBase version assumptions, and document recovery limitations. A test harness is not proof that the target server is configured correctly until it has been run against that server.

## Who this is for

Game developers operating a self-hosted PocketBase backend for players, kits, and leaderboards.

## Prerequisites

- A PocketBase release pinned and recorded for the application
- A web game client that talks to the PocketBase API
- A private administrative access path; do not expose the admin UI publicly
- Two disposable synthetic player accounts and their profiles for the access-test harness

## Quickstart

The live API authorization suite is opt-in and requires a disposable PocketBase instance with two synthetic accounts. Start with the local configuration guards and transport-client tests; follow the pattern README before running any live API tests. Never use production accounts or data.

## Examples / Patterns

### 01 — Player authentication and private profiles (recipe + API harness)

[Open the player-auth recipe](examples/01-player-auth/). Covers the player/profile data model, owner-scoped access rules, client trust boundaries, cross-account denial tests, and operational limits. The optional Node.js test harness checks unauthenticated listing, own-profile access, and cross-player profile denial against a running test instance. Verify rule syntax against the exact PocketBase release before use.

### 02 — Entitlement projector transport client (reference client; trusted endpoint not implemented)

[Open the projector client recipe](examples/02-entitlement-projector/). Provides a dependency-free server-side HTTP client with an allowlisted payload, HTTPS enforcement, timeout, stable idempotency header, and response-version validation. It does not implement the PocketBase endpoint or atomic authorization logic; do not treat it as a complete or production-ready bridge.

### 03 — Kit unlocks (planned)

Separate public catalog metadata from authoritative entitlements. Verify purchases and access on the server; never trust client-supplied kit IDs or unlock flags.

### 04 — Leaderboards (planned)

Validate score submissions, prevent client edits to trusted totals, define tie and replay behavior, and minimize player data in public rankings.

### 05 — Admin and backups (planned)

Private administration, database-plus-upload backup consistency, versioned upgrades, and a rehearsed clean-host restore.

## Cross-service integration

The companion [Stripe Cookbook](https://github.com/ZQM-Labs/stripe-cookbook) handles verified payment events and durable fulfillment. The shared design boundary for paid access is documented in [Entitlement Contract v1](docs/entitlement-contract-v1.md), with an actionable [PocketBase entitlement adapter acceptance contract](docs/entitlement-adapter-implementation.md). These documents specify identity mapping, server-only entitlement writes, idempotent monotonic projection, access-rule tests, failure recovery, and reconciliation requirements. They are design/acceptance contracts, **not** a deployed Stripe-to-PocketBase bridge.

## Repository layout

```text
pocketbase-cookbook/
├── .github/workflows/recipe-checks.yml
├── docs/
│   ├── entitlement-contract-v1.md
│   └── entitlement-adapter-implementation.md
├── examples/
│   ├── 01-player-auth/
│   │   ├── .env.test.example
│   │   ├── tests/
│   │   │   ├── config-guard.test.mjs
│   │   │   └── player-profile-access.test.mjs
│   │   ├── package.json
│   │   └── README.md
│   └── 02-entitlement-projector/
│       ├── tests/
│       │   └── entitlement-projector-client.test.cjs
│       ├── entitlement-projector-client.cjs
│       ├── package.json
│       └── README.md
├── README.md
└── LICENSE
```

## Roadmap

1. Add an opt-in, disposable-instance integration suite for entitlement collection rules, including denied client grants, cross-player reads/writes, and revocation behavior; do not point it at production.
2. Build an executable kit-unlock flow using a server-verified entitlement boundary and the versioned [Entitlement Contract v1](docs/entitlement-contract-v1.md).
3. Add leaderboard submission rules and replay/abuse tests.
4. Add a documented backup-and-restore rehearsal for a clean host.

## Validation

See the workflow and test-boundary notes below. Fixture tests do not prove production authorization or fulfillment.

## Coordinate reference systems and spatial semantics

This repository documents backend identity, access-control, and entitlement patterns; it does not process geographic coordinates, spatial geometry, map projections, or geofences. CRS/SRID, axis order, and spatial units are therefore not applicable to the documented scope. Any future location-bearing profile or game feature must define its coordinate semantics and privacy controls separately.

## Data provenance and licensing

The documented authorization examples use synthetic player accounts and profiles; do not substitute real player data in fixtures. Record the origin, version, and license of any future imported game content or external dataset. Repository code is MIT-licensed; PocketBase, Node.js dependencies, and external services retain their own terms.

## Performance and operational limits

The current tests validate selected authorization and transport contracts; they do not benchmark PocketBase throughput, concurrent profile requests, token/session load, projector retry capacity, or database recovery. The transport client has bounded request behavior, but endpoint availability, rate limits, atomic persistence, and reconciliation are external responsibilities. No production performance or availability claim is established.

## Security

- Treat every browser request as attacker-controlled.
- Derive identity from authenticated server context, not submitted player IDs.
- Keep admin, entitlement, purchase, moderation, and trusted score writes server-controlled.
- Test forbidden access across separate synthetic accounts.
- Keep admin interfaces private and public API exposure minimal.
- Back up database and uploaded files together; test restoration, not just backup creation.
- Do not claim version compatibility until the recipe has been tested against that exact version.
- The opt-in API harness refuses remote hosts by default; remote disposable instances require explicit opt-in.
- Never run destructive or mutation-focused authorization tests against production accounts.

## Relationships

PocketBase owns **player identity and server-enforced access rules** in the reference architecture. It must not infer payment truth from browser state.

| Upstream/downstream concern | Related cookbook | Boundary |
|---|---|---|
| Client behavior that calls protected APIs | [Godot Cookbook](https://github.com/ZQM-Labs/godot-cookbook) | The client may present credentials and request data; it must not choose another user's trusted identity or grant itself access. |
| Regression coverage for player flows | [Playwright Cookbook](https://github.com/ZQM-Labs/playwright-cookbook) | Browser tests validate user-visible behavior; API authorization tests remain necessary for direct requests and cross-account denial. |
| Payment verification and purchase events | [Stripe Cookbook](https://github.com/ZQM-Labs/stripe-cookbook) | Stripe webhook verification and durable order fulfillment are authoritative for payment. PocketBase access should depend on a server-controlled entitlement record, not a redirect or client flag. |

### Integration contract

Before wiring a paid entitlement into PocketBase, specify a stable internal player/customer mapping, product-to-entitlement mapping, server-only write path, idempotency strategy, revocation/refund behavior, and reconciliation procedure. Do not accept owner IDs or entitlement flags as trusted merely because they came from the game client.

The cookbooks are **separate examples, not a turnkey integration**. The current profile harness does not prove deployed collection rules, and the Stripe adapter is not production-certified. Connect them only through an explicitly documented API/data contract and validate against disposable instances with synthetic users and orders.

## Maintenance

Maintained independently by ZQM Labs. The recipe test harness requires Node.js 20+. Revalidate the exact PocketBase version, collection schema/rules, auth behavior, and proxy configuration whenever the API or access model changes. Keep the trusted entitlement endpoint explicitly unimplemented until its contract is implemented and tested on a disposable PocketBase instance.

## Contributing

Contributions should include the target PocketBase version, a clear authorization model, allowed and denied test cases, synthetic data, and known operational limitations. Avoid vague examples that imply a client-side check protects a server resource.

Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). PocketBase, Node.js dependencies, and external services retain their own terms.


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
