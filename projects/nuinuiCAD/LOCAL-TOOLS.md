# nuinuiCAD local tools

## Purpose and authority

This document identifies the current native Human E2E helper, retained implementation helper files awaiting dependency-safe removal in Slice C, and historical recovery boundaries. It does not define a current implementation-admission route.

- [Project router](./README.md): choose the relevant owner.
- [CODING-AGENT.md](./CODING-AGENT.md) and [shared Git workflow](../../shared/GIT-WORKFLOW.md): ordinary implementation and Git mechanics.
- [CHECKOUTS.md](./CHECKOUTS.md): native Human E2E ownership/recovery and compatible historical state.
- [VS-CODE-E2E.md](./VS-CODE-E2E.md) and [MANUAL-E2E.md](./MANUAL-E2E.md): isolated host preparation and Human-only GUI execution/judgment.

The checkout-check and handoff-check executables, sources, generators, and tests remain temporarily because their dependencies require removal together in Slice C. They are retained artifacts, not a current implementation route. Do not invoke them for new implementation admission.

## Active: native GitHub Human E2E (nuinui-e2e --production)

projects/nuinuiCAD/scripts/nuinui-e2e is the active native helper after the
[#286 activation checkpoint](https://github.com/sayosomi/dev-context/issues/286).
It uses the existing registered human-e2e checkout and signed Microsoft VS
Code isolated-host adapter. New GitHub-native work never uses legacy
nuinui e2e-start or nuinui-e2e-prepare.

For the canonical normal-startup command, snapshot/build boundary and Human
handoff, see [One-command Human E2E startup](./VS-CODE-E2E.md#one-command-human-e2e-startup).
This page keeps the native helper command inventory and legacy boundary.

| Purpose | Commands |
| --- | --- |
| Normal startup | ready |
| Read-only state | status, host-status |
| Exact-generation recovery/closure | host-cleanup, host-recover, host-closure, release, recover, closure |

See the canonical VS-CODE-E2E procedure for normal startup. The individual
commands above remain available for diagnosis and established workflows.

Production rejects caller-supplied manifests/adapters, NUINUI_E2E_TEST_*
overrides and unregistered or unexpected worktrees. Exact-generation
ownership and cleanup receipts remain mandatory. The Human-test checkout
cannot be replaced, registered again, or used for product source fixes.

## Command results and fail-closed recovery

The executable that actually ran owns its result and its recovery boundary:

| Executable | Durable result directory in the resolved dev-context Git directory |
| --- | --- |
| Legacy `nuinui` | `nuinui-command-result-v1` |

`nuinui last-result` reads **only its own store**. A result record is evidence, **not** permission to override checkout ownership, native E2E markers, session authority, claims, locks, or receipts. Read-only diagnostics do not replace a tracked mutation result.

If a mutation was interrupted, its output is missing, or ownership/artifact identity is unclear, inspect the appropriate `last-result` and the actual checkout/owner evidence before any independently reviewed exact recovery. `INCOMPLETE`, malformed/stale evidence, and near-matches block. Do not blindly retry, switch helpers as fallback, infer an owner, clear metadata, delete foreign processes, reset/stash/force, or treat another helper's result as proof. A genuine exact duplicate/no-op success does not justify extra repetitive checks.

## Legacy SAY compatibility — historical, not a new-work route

The versioned nuinui and nuinui-e2e-prepare executables, generators,
sources, and tests remain checked in for compatible historical recovery.
Their admission, handoff, integration, audit, and E2E lifecycle commands are
not the current implementation, evaluator-audit, or Human E2E startup route.
New Work follows its GitHub Issue contract, [CODING-AGENT.md](./CODING-AGENT.md), and [shared Git
workflow](../../shared/GIT-WORKFLOW.md).

If a recovery operation actually targets an existing legacy generation, use
the exact historical identity and state evidence in the current Issue together
with the original compatible helper and the safety rules in
[CHECKOUTS.md](./CHECKOUTS.md) and this document. Preserve ambiguous or
interrupted state; do not infer ownership, clear metadata, or treat old
metadata alone as a general implementation gate. The legacy last-result
store remains separate from native E2E results.

## Helper development and fallback

Checked-in production helpers are generated artifacts, not dynamic runtime source loading. Their existing `generate-nuinui`, `generate-nuinui-e2e`, and `generate-nuinui-e2e-prepare` scripts plus the associated `*-src/` directories own assembly; do not patch a production generated executable without its source/generator process. Maintain tested candidate identity, exact Git blob and installed-executable identity, isolated supported success/failure regression, reviewed promotion, and authoritative read-back. Never test a candidate's mutating commands on an occupied live product lane.

The **32,768-byte** source-size architecture limit and its actual source discovery/exceptions are enforced by `projects/nuinuiCAD/scripts/test-nuinui-source-budget`; avoid duplicating that test's evolving path inventory here. Historical artifact SHA/version or promotion logs are not current installed-helper identities.

If an active helper is missing, stale, broken, or returns `BLOCKED`, stop; do not silently use old `nuinui`, handcraft an alternative native E2E lifecycle, or weaken admission. Diagnose through the responsible owner and, only when explicitly authorized, use the existing [CHECKOUTS.md](./CHECKOUTS.md) and [Human terminal instructions](../../shared/skills/human-terminal-instructions/SKILL.md) for a bounded exact recovery/repair command. A reusable helper change requires separate review and approval, not an ad-hoc workaround.
