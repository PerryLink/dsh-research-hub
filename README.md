# dsh-research-pack (`dsh-research-hub` Mirror)

English | [简体中文](README-zh.md)

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![Node](https://img.shields.io/badge/node-%5E24.22.3%20%7C%7C%20%3E%3D26.13.1-brightgreen.svg)](package.json) [![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

<!-- automd:compat -->
Verified on DeepSeek Harness `dsh-v0.3.0-rc.4` · Node `>=24.9.0 <25` · Auxiliary sync mirror of `PerryLink/dsh-research-pack`
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> npm 累计下载量：**956**（2026-12-19 至 2026-12-21，[官方 API 核验](https://api.npmjs.org/downloads/point/2026-12-19:2026-12-21/dsh-research-pack)；npm 官方口径，含 CI/镜像/爬虫）
<!-- /automd:npm-downloads -->

![dsh-research-pack real DSH Web UI screenshot showing Research Suite installed with 13 total and 13 running components](docs/assets/dsh-research-suite-plugins-card-2026-12-13.png)

## Overview

This repository is the auxiliary sync mirror of [PerryLink/dsh-research-pack](https://github.com/PerryLink/dsh-research-pack) (npm: [dsh-research-pack](https://www.npmjs.com/package/dsh-research-pack)); please use the core repository for issues and releases. `dsh-research-pack` bundles twelve PerryLink DeepSeek Harness research plugins under one dependency tree and `cordis.patch.yml`, and adds the read-only `research_doctor` health check for `.research-rep`.

## Quick Start

Install the complete bundle in one command:

```sh
dsh plugin --profile <name> add dsh-research-pack
dsh --profile <name> --dump-config | grep -E 'research|cite-verify|doc-anchor|statcheck|claim-check|sr-ledger|meta-analysis|manuscript|retraction|repro-audit|library'
```

Then ask the agent to run `research_doctor`. A healthy profile reports `research_doctor: ok`, both `researchEvidence` and `researchReport` services active, and the latest record as `(sealed)`.

## Core Capabilities

- **One-command 12-plugin bundle**: Mounts `dsh-research-core`, `dsh-claim-verify`, `dsh-cite-verify`, `dsh-doc-anchor`, `dsh-library`, `dsh-manuscript-check`, `dsh-meta-analysis`, `dsh-repro-audit`, `dsh-research-report`, `dsh-retraction-watch`, `dsh-sr-ledger`, and `dsh-statcheck` as one coordinated layer.
- **Read-only store diagnostics (`research_doctor`)**: Verifies `ctx.researchEvidence` and `ctx.researchReport` mounts, inspects all six REP JSONL journals (`snapshots`, `evidence`, `evidence-checks`, `claims`, `verdicts`, `audits`), and summarizes sealed `records/*.rep.json` files.
- **Actionable remediation hints**: Returns structured `hints[]` pinpointing missing store roots, unsealed records, malformed journals, or unmounted services.

## How It Works

![dsh-research-pack workflow diagram](docs/assets/dsh-research-suite-flow-v5-light.svg)

A single `dsh plugin add` installs the bundle patch containing twelve member plugin rows plus the `research_doctor` row. At runtime, member plugins mount `researchEvidence`, `researchReport`, and their domain tools, while `research_doctor` performs read-only inspection of `.research-rep`.

## Commands, Tools & UI

- `research_doctor` — Inspects mounted services, the six REP JSONL journals, and sealed records in `.research-rep` (accepts an optional per-call `root` override).
- Member plugin tools remain registered by their respective packages; see [docs/configuration.md](docs/configuration.md) for the complete 12-plugin roster.

## Configuration

Key options: `enabled` (`true`), `root` (`".research-rep"`), and `maxScanBytes` (`16777216`). Full configuration and check-field details are in [docs/configuration.md](docs/configuration.md).

## Security Boundaries, Permissions & Known Limitations

- **Strictly read-only doctor**: `research_doctor` never creates, repairs, rewrites, or deletes REP files or journals; malformed journals are reported as `error`, while an absent store root is reported as `warn`.
- **Zero telemetry and zero network**: The bundle doctor reads only local files and `ctx.get`.
- **Chat preset restriction**: DSH `0.3.0-rc.4` limits the built-in Chat preset to `web_search` and `web_fetch`, so host-level bundle tools are offered in Standard sessions rather than Chat sessions.

## Compatibility

- **DeepSeek Harness**: `>=0.3.0-rc.4 <0.4.0-0` (verified on `dsh-v0.3.0-rc.4`).
- **Node.js**: `>=24.9.0 <25` (ESM only).
- **Peers**: `@deepseek-ai/cordis`, `@deepseek-ai/dsh-tools`, `@deepseek-ai/schemastery`.

## Extensions & Advanced Usage

- **Core repository & mirror**: Issues, PRs, and releases are tracked in [PerryLink/dsh-research-pack](https://github.com/PerryLink/dsh-research-pack); the `dsh-research-hub` npm meta package depends on `dsh-research-pack`.
- **Scoped research preset**: For an opt-in industry-research persona, apply `dsh-industry-research`'s `presets/industry-research.patch.yml` via `--patch`.

## FAQ

- **Where should I file issues or pull requests?** Use the core repository at [PerryLink/dsh-research-pack](https://github.com/PerryLink/dsh-research-pack); `dsh-research-hub` is an automated sync mirror.
- **Does `research_doctor` automatically fix malformed JSONL journals?** No. It is strictly read-only and reports malformed lines with remediation hints.

## Ecosystem & Interoperability

Part of the PerryLink DeepSeek Harness plugin family. Browse the full catalog in [docs/family.md](docs/family.md).

## Development & License

```sh
pnpm run check
```

Licensed under [Apache-2.0](LICENSE). Security policy in [SECURITY.md](SECURITY.md).

<!-- automd:footer -->
© PerryLink contributors · Apache-2.0
<!-- /automd:footer -->
