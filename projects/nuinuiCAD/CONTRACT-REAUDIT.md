# nuinuiCAD individual GitHub Issue contract re-audit

## Purpose and authority

This document defines targeted re-audits of individual GitHub Issue contracts against the latest product repository and current nuinuiCAD policy. Re-audit one Issue at a time; do not bulk relabel Issues.

Current Issue body, comments, freshness, labels, and completion are owned by [ISSUES.md](./ISSUES.md). Product decisions and decomposition are owned by [CONTRACT-DECISIONS.md](./CONTRACT-DECISIONS.md). Implementation is owned by [IMPLEMENTATION.md](./IMPLEMENTATION.md) and uses Git mechanics from [shared Git workflow](../../shared/GIT-WORKFLOW.md). Native Human E2E remains under [MANUAL-E2E.md](./MANUAL-E2E.md) and its linked owners. Historical ownership ambiguity never authorizes mutation.

## Freshness check vs material contract re-audit

At a normal start or continuation, refresh the current Issue and applicable
ownership, repository/branch/PR state, safety, and required prerequisites.
Check that the approved contract still applies and that the agreed evidence
permits the next already-authorized step. Record material findings at the
normal Issue/PR checkpoint; completing a slice, changing sessions, confirming
expected technical evidence, or discovering in-scope details is not itself
a reason to repeat the full audit or move to Pending.

Use an individual contract re-audit when the
[material decision rule](./CONTRACT-DECISIONS.md#conditional-authorization-within-a-settled-contract)
requires one, an existing explicit checkpoint calls for it, or needed
authority and conditions cannot be confirmed. Keep written restrictions
until the authorized contract owner reconciles them. If a contract deliberately
requires an intermediate material re-audit, record the decision/risk and
why local verification plus final integrated review cannot suffice, what the
decision permits on PASS, and what FAIL must stop. An independent review has
its own exact-candidate requirement under
[ISSUES.md](./ISSUES.md#sequential-implementation-slices); it does not stand
in for a contract decision. Stop an affected path on unresolved technical
prerequisite/proof, safety, conflict or authority issues; preserve other
independently authorized work. This distinction does not relax the initial
freshness, concurrent-write or completion checks below.

## Individual re-audit

Do not keep an old contract:ready text or label solely because it already exists. Read the target Issue and fresh current authorities; check the relevant items:

- latest Project Context and current durable rules;
- the latest remote sayosomi/nuinuiCAD implementation, owner, API, data flow, and supported surface;
- repository normative specifications or policies and the Issue's current semantics and acceptance;
- current Issue body, material comments, related Issues, and PRs, including which older decisions remain valid;
- whether recently merged work made some scope complete, partial, duplicate, superseded, or unnecessary;
- dependencies, blockers, parent/child links, and same-Issue decomposition;
- need for Manual E2E, its oracle and fixture, and the Human executor;
- the bounded implementation mission, approved specification and acceptance,
  independent oracle, relevant responsibilities, explicit restrictions,
  behavior to preserve, verification and ordinary Git/PR route; no exhaustive
  anticipated path inventory is required.

Apply the semantic-scope rule in [IMPLEMENTATION.md](./IMPLEMENTATION.md#implementation-responsibility-and-bounded-causal-repair) to new contracts and individual implementation-start re-audits. Distinguish an outdated anticipated path list from an intentional hard restriction. Only the authorized contract owner may refresh an existing Issue; retain Ready if the refresh uniquely preserves approved semantics, scope, acceptance and substantive restrictions. Do not silently remove an explicit restriction or reassign active work. Resolve material changes through [CONTRACT-DECISIONS.md](./CONTRACT-DECISIONS.md#ready-contract-refresh-vs-pending). Check that failure classification, necessary generation/type-check follow-through and pre-change Issue evidence for unexpected additional paths follow the implementation policy. Separate independent prerequisites and unrelated pre-existing defects; do not turn either a path list or an unrelated defect into an automatic stop gate. Do not bulk rewrite or relabel Issues.

Keep decisions that remain consistent with current authority and make stale, contradictory, over-specified, or under-specified parts explicit. If current authority leaves multiple reasonable product choices, pause the affected scope, record the reason and restart condition, and route the re-audit through the [authorized contract owner](./ISSUES.md#development-mode-and-ownership), who returns the actual decision to the Human. Use the [canonical Issue state rule](./ISSUES.md#github-native-issue-state-labels): Pending is only for Work not yet Ready; a missing mandatory prerequisite uses Blocked. If only Human E2E remains, use the state rule in [ISSUES.md](./ISSUES.md#github-native-issue-state-labels).

Existing metadata or an unclear historical owner is not a general implementation gate. Preserve actual unresolved work or live conflicting operations; do not infer ownership or clear state from an old record.

## Freshness and concurrent-write guard

Immediately before changing an Issue, refresh its body and material comments, the latest repository and relevant normative owners, and related Issue/PR state. Preserve decisions added by a Human or another author after the audit snapshot.

Reconcile independent additions. If scope, acceptance, or a durable decision conflicts and cannot be resolved uniquely, do not write a stale update; return the decision to the Human. After an authorized Issue write, fetch it again and confirm the body, comments, labels, and open/closed state match the intended current record.

Record substantive, Issue-specific findings. As applicable, include the current implementation owner, decisions kept or assumptions updated, code/spec/Issue discrepancies with evidence, scope moved or superseded, dependencies and decomposition, unresolved Human choices, and the current Manual E2E or automated verification shape. Keep current contract in the Issue body and material evidence or rationale in comments; do not copy chat transcripts.

## Completion

At the same checkpoint:

1. Update the Issue body to the current valid contract and record necessary evidence or rationale in comments.
2. Keep the state label consistent with current evidence under [ISSUES.md](./ISSUES.md#github-native-issue-state-labels).
3. Reassess Manual E2E, dependencies, and Issue boundaries.
4. If implementation remains, confirm its ordinary workflow in [IMPLEMENTATION.md](./IMPLEMENTATION.md) and [shared Git workflow](../../shared/GIT-WORKFLOW.md).
5. Before closing, independently confirm latest repository main, Issue body/comments, required review and verification, all acceptance, and required Human Manual E2E. A merge alone does not close unfinished Work.
6. Read back any Issue write and verify the state label.

If re-audit is complete but a product decision remains open, keep the affected scope paused and apply the [canonical Issue state rule](./ISSUES.md#github-native-issue-state-labels). If the Work is no longer needed, is duplicate, or moved to another scope, follow the Issue lifecycle rules; do not force it back to Ready.
