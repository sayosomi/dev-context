# nuinuiCAD Implementation Policy

## Ownership and ordinary implementation workflow

The authorized product Issue and current product AGENTS.md define the semantic
scope, explicit restrictions, required verification, and stop conditions.
This document owns the implementation workflow, bounded semantic-scope and
causal repair authority, direct-execution exceptions, and the
autonomous-conformance opt-in. Git mechanics belong to
[shared Git workflow](../../shared/GIT-WORKFLOW.md). Current decisions and
scope live in the Issue body/comments; implementation evidence lives in Git,
PRs, and checks.

Use a dedicated authorized worktree and one topic branch for the Issue.
Keep one active implementation per repository. Before switching Tasks,
confirm the prior implementation ended or is explicitly paused, preserve its
work and check for conflict. Do not touch a person's unrelated checkout,
changes or processes without authorization. Apply the
[current authorized route](./ISSUES.md#development-mode-and-ownership); implementation does not assign a different route.
Preserve live reviews and still-valid evidence under the Issue rules.

For a new Task, verify that origin points to sayosomi/nuinuiCAD, that the
development worktree is clean and owned by the Task, and that no competing
implementation is active. Fetch origin, verify the authoritative origin/main,
and create the topic branch from that exact revision. Reuse a safe current
Task worktree and branch rather than reconstructing them unnecessarily. When
an authorized checkout needs a main update, use only a normal fast-forward
against verified origin/main. If a branch or checkout cannot be updated
safely, preserve its state and report the actual condition. Do not use reset,
stash, force-switch, force-push, or rebase as default recovery.

A same-Task continuation uses its existing branch and preserves authorized
dirty changes under the shared Git safety rules. Do not start a different Task
on unresolved work. Use the [project Issue and merge policy](./ISSUES.md#sequential-implementation-slices)
to distinguish the Implementation Slice, Blocking Review Boundary, and
Integration Boundary. Complete applicable local verification, commit, and
push at each slice. Open the Draft PR targeting `main` at the first real
reviewable pushed diff, then stack approved slices on that branch and PR.

Do not pause for independent review at every local checkpoint. Follow the
Issue's authorized review and integration boundaries. Intermediate automatic
CI is not the final candidate's evidence; do not ignore known failures.
Apply [Verification](https://github.com/sayosomi/nuinuiCAD/blob/main/docs/development/VERIFICATION.md) for the required checks,
review, integration and read-back. Safely restore a Task checkout with
fast-forward-only Git where applicable; leave other checkouts untouched.

If a Human explicitly owns pushing for a particular project or Task, preserve
that assignment.

Use the local/CI allocation and activation evidence in
[Verification](https://github.com/sayosomi/nuinuiCAD/blob/main/docs/development/VERIFICATION.md). This document neither changes
that allocation nor changes CI. A deferred Human E2E is
not unfinished implementation and does not by itself block a later Task.
Preserve an actual live conflicting operation; old metadata alone is not a
general gate for new implementation. Never clear a generation, process, or
legacy record to make work appear idle.

## Evidence-driven continuation

Within the approved responsibilities, exclusions and oracle, the assigned
implementer performs the contract's bounded investigation and verification,
chooses ordinary implementation details, and checks the
[pre-agreed continuation conditions](./CONTRACT-DECISIONS.md#conditional-authorization-within-a-settled-contract).
Use the actual production path; record the exact input/revision, expected and
observed evidence, unresolved boundary, and next authorized step in the
existing Issue/PR checkpoint. When the agreed positive condition is satisfied
and fresh state allows it, continue the already-authorized work in the
same Task and keep Ready for remaining valid scope. Do not ask the contract
owner to re-run normal technical investigation or seek another Human
instruction solely at a local checkpoint or session/slice boundary.

If evidence is negative, missing, mismatched or unknown, do not weaken the
oracle or bypass production to treat it as PASS. Stop or isolate that path;
stop also if current authority, conflict, prerequisite, safety, or a material
contract boundary is not satisfied. Preserve evidence and continue only work
that is independently authorized and non-conflicting. Do not override an
explicit existing checkpoint, expand the approved exploration or assignment,
or substitute local verification for required independent review and CI.
Use the [Issue boundary rules](./ISSUES.md#sequential-implementation-slices)
and the [material re-audit policy](./CONTRACT-REAUDIT.md#freshness-check-vs-material-contract-re-audit).

<a id="selective-native-implementation"></a>

## Safe implementation handoff

Use a handoff within the [current authorized assignment policy](./ISSUES.md#optional-native-implementation-delegation).
No separate per-handoff approval or agent-specific activation is required
inside that policy. Do not infer authorization from review assignments.
It is not a remedy for an unclear contract, acceptance, authority or semantic
scope. Keep one active implementation per repository and one writer for an
assigned candidate. Do not transfer while a prior owner's status is unknown.

### Admission and exclusive assignment

- Verify actual access, repository and origin, branch ownership, exact Base
  and starting SHA, authoritative main, and clean or specifically authorized
  dirty state. Use the current Task worktree and branch. Shared tools are not
  proof of access, isolation or exclusivity.
- Give the implementer the live Issue, trusted policy, exact starting state,
  bounded semantic scope, explicit restrictions and exclusions, checkpoints,
  independent acceptance oracles, checks and stop conditions. Other participants
  do not mutate that candidate, run tests against its mutable checkout, or
  push on its assigned branch
  during the handoff.
- The implementer edits, verifies and pushes only the authorized change to
  the assigned topic. Return exact SHA, paths, commands/results (including
  failed or omitted checks), checkout/branch state and blockers. A limited
  handoff does not assign contract or Issue changes, PR/CI, review, merge,
  closure, or Human E2E. Stop at a safe checkpoint if authority, ownership,
  scope or material decisions change.

### Handoff and safe recovery

Independently verify the pushed SHA, actual diff, check evidence, branch and
checkout state, and unresolved changes before accepting the handoff. If
access, communication, push or checkout state is uncertain, preserve changes
and evidence, read back remote and local state, and confirm the old assigned
writer has stopped before transferring control. Do not duplicate or assume
completion. No destructive reset, force/rewrite, or stash as default recovery.
An authorized owner can resume only after a proven exclusive handoff.

For required review or correction use [Verification](https://github.com/sayosomi/nuinuiCAD/blob/main/docs/development/VERIFICATION.md#independent-review).
An implementation handoff is not independent review evidence.

<a id="readiness-pilot-and-evidence"></a>

### Task-specific capability and evidence

Establish actual access and the capability to carry out the authorized Task's
required edits, verification, commit/push and safe hand-back. Verify the
required capabilities when applicable, including safe handling of failure or
interruption; do not assume unobserved capabilities. Preserve observed,
simulated and untested distinctions. If the necessary access, capability or
exclusive ownership cannot be verified, stop safely. Historical trials are
not proof of current capability, and a separate agent-specific pilot or
activation is not an additional gate within an authorized assignment policy.
Neither handoff evidence nor an implementation self-check replaces independent
review or required CI. The reviewer must be independent of the implementer.

## Implementation responsibility and bounded causal repair

The assigned implementer implements the approved scope, runs its required
verification, commits and pushes, and reports the exact pushed SHA and
results. The same bounded semantic-scope rule applies to every authorized
implementer; model, tier, prompt wording, or self-report does not expand
assignment or authority. Do not invent product decisions, add unrelated
cleanup or dependencies, or redesign architecture. Human GUI execution and
judgment for Manual E2E remain Human-only.

The Issue defines the approved change, bounded semantic mission, observable
acceptance, independent semantic oracle, relevant owners and interfaces,
required verification, behavior to preserve, exclusions, and safety limits.
Anticipated file and symbol paths are guidance, not an exhaustive mutation
allowlist. Respect explicit hard path restrictions. The implementer may edit
source, tests, fixtures, snapshots and expected values, official samples,
documentation, and generated artifacts directly necessary for the approved
change, including newly reached paths and processing layers. Change normative
specifications only to reflect the approved specification; use existing
generation procedures for generated artifacts. Required outputs of an existing
authorized generation command and the minimum supporting code changes needed
to generate or type-check those outputs may cross anticipated paths, subject
to the approved specification, public API, dependency, quality-gate and
explicit restriction boundaries. No additional per-file approval is required
within this authority.

For a Bug, independently reproduce the failure against the authorized Base,
identify its earliest incorrect producing owner, and make the smallest
causally necessary first-owner correction and directly affected regression
changes. Preserve exact Base FAIL, neighboring controls, corrected PASS,
and required contract-preserving regression, parity, and full-suite
verification. For an approved feature or specification change, establish the
new expected behavior independently from the approved specification and use
it to justify the necessary implementation and follow-through changes. A
historical assertion or fixture may change only where the approved change
makes it stale and the new expectation follows from that independent oracle.
Never skip, relax, waive, or weaken a check, delete coverage to manufacture
PASS, or add a production bypass to make a failure disappear.

Crossing an anticipated path boundary or increasing the file count is not
itself a stop condition or a reason to divide the Issue. For an unexpected
additional change, briefly record the newly reached paths and rationale in
the current Issue before proceeding; this is evidence, not a per-file approval
request. Record actual changes in ordinary PR evidence. Do not require an
exhaustive advance or retrospective per-file ledger or a new quality gate.

For a newly discovered failure, compare fresh authoritative main with the
work candidate, recording the exact revisions and evidence. Distinguish:

- A regression introduced by the current work: establish the earliest
  incorrect producing owner and causal evidence, make the smallest in-scope
  repair and add applicable regression verification and nearby controls.
- A failure whose minimum repair is necessary for approved acceptance:
  establish the causal evidence and first incorrect owner; repair it within
  the approved specification, public API, dependency, quality-gate and
  explicit restriction boundaries, with applicable regression verification
  and controls. If it is an independent necessary prerequisite, separate it
  into its own Issue and handle it under an eligible authorized contract.
  For repairs needed to pass the current PR's review or CI, follow the
  [same-PR repair rule](./ISSUES.md#review-and-ci-repairs-in-the-same-pr)
  instead of splitting the repair as a prerequisite.
- An unrelated pre-existing defect that does not impede acceptance: check for
  duplicates, record it in a separate Issue under applicable Issue-authoring
  authority, and continue the original work. Do not fix it in the candidate.

For the first two cases, record unexpected additional paths and reasons in
the Issue before proceeding. No individual Human approval is required for
these bounded corrections. Preserve the approved specification, public API,
dependencies, quality gates and explicit restrictions. Reverify the repaired
candidate using the independent oracle. If classification or an independent
oracle cannot be established, preserve evidence and return the unresolved
contract decision rather than guessing.

A new feature or mission outside the approved scope, unresolved oracle or
product decision, unapproved UX/compatibility/acceptance change, material
owner/interface/API/architecture/dependency redesign, violation of an explicit
hard restriction, Human-only GUI proof, unsafe or unowned checkout, unexpected
drift, conflicting authority, exceeding an authorized closed exploration
ceiling, or actual process/resource risk requires a safe checkpoint and
BLOCKED. Return material choices to the authorized contract owner. Existing
explicit Issue restrictions remain binding until that owner reconciles them
under the contract decision and re-audit rules. This ordinary authority does
not authorize autonomous conformance discovery.

## Autonomous conformance discovery and repair — explicit Issue-body opt-in

Autonomous conformance is a separately authorized **implementation** mode, not a read-only evaluator audit or a separate checkout/metadata mechanism. Ordinary implementation authority does not invoke this mode. The following settled oracle, matrix, budgets and stop conditions remain authoritative.


The current implementation Issue body must contain the explicit field
`Autonomous conformance discovery and repair: authorized` and define every
item below before the mode can start. This is plain Issue-body text, not a new
label or metadata authority. Do not infer authorization from words such as
“audit,” “debug,” “test,” or “conformance,” from a linked read-only audit, or
from historical audit findings.

- **Settled semantic oracle:** cite the current normative nui1 contract and
  state the exact expected semantics needed to judge the cases. If expected
  behavior is ambiguous or requires a product/spec decision, do not opt in.
- **Closed exploration matrix:** enumerate the allowed inputs, transformations,
  endpoints, and other dimensions precisely enough to establish when every
  cell is complete. Do not authorize repo-wide or otherwise open-ended search.
- **Semantic owners and boundaries:** identify the primary compiler,
  evaluator, transport, or language-service owners in scope, plus any relevant
  reference and production paths. Do not delegate new owner or architecture
  choices to the implementer.
- **Bounded distinct exploration:** provide a numeric ceiling on distinct
  compiler-accepted exploratory programs, or an equally explicit countable
  exploration-unit ceiling appropriate to the closed matrix. A distinct new
  exploratory input consumes capacity once; reruns of the same input and
  existing or unrelated suite fixtures run for verification do not consume
  additional exploratory capacity. The ceiling constrains *new exploration*,
  not the number of times authorized cases may be verified. There is no
  automatic defect-family-count stop.
- **Verification is not a cumulative count budget:** do not require hard
  numerical ceilings for canonical compiler invocation attempts, production
  persistent-Rust stdio requests, or repeats of focused regression, parity,
  build, CI, and full-suite verification. These executions may be counted and
  reported for diagnostics and cost awareness, but their totals alone must
  never stop required retesting, independent review, or completion. Human-run
  and agent-run verification obey the same scope and safety contract; changing
  the executor does not bypass or expand the exploration boundary.
- **Execution guardrails:** retain per-test and per-process timeouts, bounded
  individual harness runs, resource and memory safety, detection of
  non-progressing or repeating failures, and explicit process cleanup. On
  actual hangs, resource exhaustion, or other safety failures, preserve a
  safe pushed checkpoint and stop for diagnosis. Prefer existing runner
  controls; do not add a new quota or ledger, promise endless execution, or
  waive platform limits. read-only evaluator audits retain their own
  separate per-run accepted-program and Rust-request budgets unchanged.
- **Acceptance and verification:** define expected results, required controls,
  reproduction and regression evidence, and the criteria for matrix
  completion. State which production/reference parity checks apply.
- **Exclusions and stop conditions:** name out-of-scope semantics, owners,
  surfaces, resources, and decisions. Require a safe checkpoint if the oracle,
  matrix, owner, checkout, or contract becomes ambiguous, if work would exceed
  the authorized exploration-unit ceiling, or if a process hangs, resources
  are exhausted, required execution cannot progress safely, or a
  product/architecture decision is needed.

One assigned implementer owns the complete in-scope
loop for the Issue: generate discriminating compiler-valid cases and calculate
expected results; run the applicable reference/production checks; independently
reproduce and reduce each suspected defect with nearby passing controls; locate
the useful incorrect boundary; add deterministic regressions; make the smallest
owner-correct fix; and reverify the affected cells against the corrected
candidate. Continue across multiple distinct defect families until the closed
matrix is complete or a real stop condition applies. Exhausting the distinct
exploration ceiling stops *new exploratory inputs*, not required re-execution
of already authorized cases or necessary regression and full-suite checks.
If completing the matrix would require new exploration beyond that ceiling,
preserve a safe pushed checkpoint and return the contract decision to the selected contract owner.
A defect-family count or accumulated compiler/Rust/test invocation count
alone never stops verification. Do not report cells contaminated by a known
defect as evidence; rerun affected cells on the corrected candidate.
One Issue may cover multiple in-scope defects; do not automatically create a
separate Bug Issue for each family.

Keep edits and tests within the Issue's authorized semantic mission,
owners/interfaces, explicit restrictions, and verification boundary. Apply
the ordinary bounded semantic-scope and first-owner repair rules above;
a newly discovered necessary file or producer within the unchanged mission
is not by itself a material scope expansion. The explicit exploration matrix,
limits, and exclusions still apply. Do not change the product specification
speculatively, redesign architecture, broaden the matrix,
use external resources, or claim a Human-only GUI result. If the semantic
mission/owner/interface contract materially changes, preserve a safe checkpoint
and return the decision to the selected contract owner. Record each distinct family, test seed,
expected and actual result, exact candidate revision, completed and residual
matrix cells, source changes, verification, and Git checkpoints in the existing
Issue/PR surfaces.

This mode follows the ordinary implementation workflow in the authorized
Task worktree, with the required local verification, independent review,
protected PR/CI, and Human Manual E2E requirements. It does not use the
read-only audit's fixed-SHA boundary, reservations, or final checkout proof.
Manual E2E remains Human-only. This mode does not authorize a different
executor or review assignment. Follow the current authorized assignment and
its boundaries; do not infer new authority from this mode.

<a id="existing-chat-direct-execution-exceptions"></a>

## Limited direct-execution eligibility

These scope checks apply only to assignments already permitted by the
current authorized route. They do not assign an executor or authorize a
route change, delegation, or fallback.

### Documentation and policy

Repository-owned documentation, specification, and policy work is a separate
execution class from product source implementation. An authorized direct
assignment is eligible only when all of these conditions hold:

- The target is limited to repository-owned documentation or policy, such as
  docs, AGENTS.md, README.md, ARCHITECTURE.md, or CHANGELOG files.
- No source code, test code, fixture, build configuration, CI, runtime behavior,
  or generated artifact changes.
- Before editing, the Human explicitly approves a plan naming the target files,
  current problem, purpose, and intended change.
- The approved plan may include new product, UX, architecture, engineering, or
  operational rules when those decisions are stated in the plan.
- The latest remote repository, current management/specification state, and
  relevant policy owners are checked before editing.
- Read-only or focused documentation/policy consistency checks are sufficient;
  no source implementation test-debug loop is needed.
- The work remains within the approved documentation/policy scope.

Use ordinary Git, PR, independent review under the current Issue policy,
required CI, and protected merge. This exception does not waive those requirements. If source, tests,
generated output, broad implementation debugging, or work beyond the approved
plan becomes necessary, stop and return to the ordinary implementation route.
Do not commit a new policy or product rule without explicit Human approval.

### Narrow CI and repository-tooling work

A narrow, uniquely determined CI/tooling-only change that is independent of
product implementation is eligible for a direct assignment only when all
of these conditions hold:

- The target is limited to a CI workflow/configuration, repository-only
  automation/tooling, or narrow wiring of an existing repository check.
- It does not change product source, runtime or DSL semantics, fixtures,
  generated artifacts, or product build output/packaging semantics.
- The latest remote repository makes the intended narrow change unambiguous.
- Before editing, the Human explicitly approves a plan naming the target files,
  current problem, purpose, and intended change.
- Focused CI/tooling verification is sufficient; no broad test-debug loop is
  needed.
- Manual E2E is not required.
- The change does not need conflict resolution, integration-heavy work, or
  ambiguous failure diagnosis.

A typical case is adding one existing repository check to an existing CI job.
Use ordinary Git, PR, independent review under the current Issue policy,
required CI, and protected merge. Check remote freshness and target-file freshness immediately before
editing. If drift changes the intended scope or verification route, stop and
reassess. If product source, broad debugging, conflict resolution, or excluded
work becomes necessary, stop direct execution and return to the ordinary
implementation route. Eligibility does not authorize a different executor.

## Terminal operation and Human E2E

The assigned implementer runs routine terminal operations in the authorized
Task worktree. Human terminal assistance is limited to an approved, bounded command
when the agent lacks the required local capability; follow the shared Human
terminal instructions. Human assistance does not transfer source ownership.
Do not use Human exact-fix or integrate-clean operations as an implementation
route.

Human alone launches and judges actual GUI Manual E2E under [MANUAL-E2E.md](./MANUAL-E2E.md).
Do not edit product source from the test host or its isolated profile. A
confirmed E2E product failure returns to an authorized Issue and ordinary
implementation in the authorized Task worktree; rerun affected units against the new
exact tested revision.

## Continuity

Use the current GitHub Issue for scope and decisions and current Git branches,
commits, PRs, and checks for implementation facts. Same-Task continuation uses
the existing branch and preserves authorized work. Reconstruct current facts
from GitHub and the repository; no chat role or handoff record changes Work
status, branch, SHA, or E2E state.

Canonical owners: [ISSUES.md](./ISSUES.md) (Issue contract and Work lifecycle),
[Verification](https://github.com/sayosomi/nuinuiCAD/blob/main/docs/development/VERIFICATION.md) (quality gates), [shared Git workflow](../../shared/GIT-WORKFLOW.md) (Git mechanics),
the current product [AGENTS.md](https://github.com/sayosomi/nuinuiCAD/blob/main/AGENTS.md),
[ASTRA-AUDIT.md](./ASTRA-AUDIT.md) (read-only evaluator audit),
[AGENT-SKILLS.md](./AGENT-SKILLS.md) (project skill overlay),
[MANUAL-E2E.md](./MANUAL-E2E.md) (Human judgment and Issue evidence), the
[VS-CODE-E2E.md](./VS-CODE-E2E.md) host router, and the repository-local
[nuinuiCAD E2E skill](https://github.com/sayosomi/nuinuiCAD/blob/main/.agents/skills/nuinuicad-e2e/SKILL.md)
(dogfood build and isolated host preparation).
