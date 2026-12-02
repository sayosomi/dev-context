# nuinuiCAD checkout references

## Scope and declared checkouts

This is a transitional E2E and historical-recovery owner. The existing primary
checkout at /Users/yosomi/Code/nuinuiCAD and existing human-test checkout at
/Users/yosomi/Code/nuinuiCAD-e2e remain required by the current native E2E
helper. LANES.conf remains relevant only to that helper and compatible
historical recovery. This document defines no current implementation or
evaluator-audit route; ordinary implementation is owned by
[CODING-AGENT.md](./CODING-AGENT.md) and Git mechanics by
[shared Git workflow](../../shared/GIT-WORKFLOW.md).

## Native Human Manual E2E

Native GitHub E2E uses only the declared, already registered
`role=human-test` checkout and `nuinui-e2e --production`, never the legacy
SAY helper or implementation lane. The Human alone executes/judges the real
GUI; infrastructure success does not imply product PASS. The complete
[Manual E2E contract](./MANUAL-E2E.md),
[VS Code host isolation](./VS-CODE-E2E.md),
[local tool lifecycle](./LOCAL-TOOLS.md), and
[Issue checkpoints](./ISSUES.md#native-github-manual-e2e-checkpoints)
remain authoritative. No new registration, replacement checkout, automatic
E2E judgment or inferred PASS is permitted.

### Production lifecycle

The live helper requires explicit --production and selects only the canonical
standard-clone executable and versioned manifest. It accepts canonical
sayosomi/nuinuiCAD#N, issue URL, or GH-sayosomi-nuinuiCAD-N identities.
Production rejects caller-supplied manifests/adapters and every
NUINUI_E2E_TEST_* override. The explicit --self-test --manifest mode remains
fixture-only and cannot supply production checkout authority.

For normal host startup, exact snapshot selection and the Human handoff, use
the [canonical one-command Human E2E startup procedure](./VS-CODE-E2E.md#one-command-human-e2e-startup).
This page continues to own Human-test checkout state, native lifecycle and
recovery.

Host readiness is setup evidence, never product PASS. Only the Human performs
and judges Manual E2E in the actual VS Code GUI. host-closure proves and
removes only the owned host resources, binds cleanup to the native generation,
releases the checkout and independently proves final clean detached closure.
For status or interruption, use the printed exact generation with host-status,
host-recover or recover as applicable. Implementation checkout cleanliness
does not prevent exact-generation status, recovery or closure after startup.

The helper does not choose an oracle, operate the GUI, or judge product
behavior.

### Native generation, occupancy and recovery

The native Work identity is the canonical GitHub identity in
[`ISSUES.md`](./ISSUES.md#native-github-manual-e2e-checkpoints).
The native helper stores the reserved `GH-sayosomi-nuinuiCAD-<N>` token and
reverse-maps it exactly to that Issue. The old `nuinui` and
`nuinui-e2e-prepare` executables remain SAY-compatible only; never pass the
native token to them. This implementation creates no live metadata,
reinterprets no existing `SAY-N` record, and does not change the legacy marker
schema.

Native marker and session evidence is strict, generation-scoped,
and mutually consistent. Bind the canonical Issue, reserved local token, exact
manifest lane and checkout identity, immutable tested ref, and unique
generation identity; bind any session to that same generation. Treat the
active marker as current-generation authority and give it precedence over
completed receipts. A receipt cannot override an active marker or session, and
an old SAY marker, session, or receipt cannot be adopted as native state.

Session, process, handoff, and temporary-root ownership must be proved against
that exact generation before any cleanup. Cleanup may affect only the owned
session, processes, handoff, and root. A durable cleanup receipt and its
read-back must precede release completion. A strict release receipt must be
durable and verified before the active marker is removed. Final closure then
requires an independent read-only proof that the exact lane has returned to its
verified manifest-declared idle topology, is clean and detached at the current
authoritative ref, and matches the complete registered-worktree topology.

Only an exact duplicate for the same Issue, lane, tested ref, and generation
may succeed as a read-only no-op after every relevant artifact and ownership
fact is reverified. Near matches, stale or malformed artifacts, interruption,
or uncertain process ownership fail closed. Recovery must use a separately
approved exact-generation procedure with fresh snapshots; never repair state
automatically, infer a generation from a receipt, retry an unsafe mutation, or
remove foreign files or processes. No competing checkout ownership is allowed
at any point.

These native requirements do not change the existing legacy closure order
`cleanup -> e2e-release -> closure-check` or remove its `SAY-N` release gates.
Manual E2E judgment and execution semantics remain owned by
[`MANUAL-E2E.md`](./MANUAL-E2E.md).

## Human terminal and fail-closed boundary

Use [Human terminal instructions](../../shared/skills/human-terminal-instructions/SKILL.md)
for Mac commands; keep read-only inspection separate from mutation and do
not terminate the Human's shell. Commands must establish the exact checkout,
identity and expected state, recheck mutation preconditions, and explain
`BLOCKED` instead of guessing or destructively repairing state. Lost
terminal output is not proof that mutation failed: inspect actual state and
the responsible helper's recorded result before any retry.

No reset, stash, force-switch, forced history rewrite, unexplained cleanup,
metadata deletion, ownership adoption or extra worktree may be used to make
a lane look free. Product fixes never run in the Human-test checkout.
Product implementation follows [CODING-AGENT.md](./CODING-AGENT.md) and
[shared Git workflow](../../shared/GIT-WORKFLOW.md). CI incident reproduction
follows [CI-INCIDENTS.md](./CI-INCIDENTS.md).

## Compatible pre-existing SAY `nuinui` operations — historical reference

The legacy executable, source, tests, persistent metadata, receipts, and
historical GitHub Issue evidence remain preserved for compatible historical
recovery. These files and old metadata do not create a new implementation or
audit route, and metadata existence alone is not a general gate for ordinary
implementation.

When an operation actually targets a pre-existing SAY generation, retain its
original strict schema, claim/Issue/Base/checkpoint identity, lifecycle, and
exact recovery rules only while ownership is proven by current GitHub Issue
evidence and local state. Follow the applicable existing helper and
[LOCAL-TOOLS.md](./LOCAL-TOOLS.md). Never infer an owner from checkout
appearance, automatically clear ambiguous locks or markers, or use a legacy
FREE result to override unresolved evidence for that same operation.
