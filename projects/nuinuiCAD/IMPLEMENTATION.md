# nuinuiCAD Implementation Policy

## Ownership and ordinary implementation workflow

The authorized product Issue and current product AGENTS.md define the scope,
writable paths, required verification, and stop conditions. This document owns
the implementation workflow, bounded causal repair authority, direct-execution
exceptions, and the autonomous-conformance opt-in. Git mechanics belong to
[shared Git workflow](../../shared/GIT-WORKFLOW.md). Current decisions and
scope live in the Issue body/comments; implementation evidence lives in Git,
PRs, and checks.

Dot normally owns implementation, using a dedicated worktree on its cloud
computer and one topic branch for the authorized Issue. Keep one active
implementation per repository. Before switching Tasks, confirm the prior
implementation has concluded or has been explicitly paused, retain its work,
and check for conflicting work. Do not touch the Human's Mac checkout,
changes, or processes unless the Human explicitly authorizes that exception.
Resolve contract and review ownership through
[development mode and ownership](./ISSUES.md#development-mode-and-ownership);
implementation does not itself authorize a different executor or review
route. In-flight reviews and prior evidence follow the current Issue policy.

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
Issue policy at any documented earlier blocking boundary and at the final
integrated HEAD. Use the PR conversation for the exact pushed review result;
preserve the Issue-based route when the approved contract explicitly requires
a pre-PR checkpoint. A checkpoint PASS does not authorize new scope. Existing
stop conditions and re-review rules still apply.

Do not wait for intermediate automatic CI, ignore known failures, or treat
intermediate CI as final proof. Use a separate integration boundary only under
the documented actual dependency and safe integration exception in the Issue
policy. At the final coherent boundary, mark the same PR ready as applicable,
verify independent review under the current Issue policy (including any
active, documented omission) and required final CI, use the ordinary protected
merge, and read back authoritative main. Safely return the Task checkout to
main with fast-forward-only Git where applicable; never alter an unrelated
checkout. Do not create an auto-merge reservation or an integration watermark.

If a Human explicitly owns pushing for a particular project or Task, preserve
that assignment.

Keep all existing Issue-specific local verification obligations until the
separate #356 activation criteria are satisfied. This policy change does not
activate CI allocation or change CI configuration. A deferred Human E2E is
not unfinished implementation and does not by itself block a later Task.
Preserve an actual live conflicting operation; old metadata alone is not a
general gate for new implementation. Never clear a generation, process, or
legacy record to make work appear idle.

## Selective native implementation

Follow the [separate implementation delegation gate](./ISSUES.md#optional-native-implementation-delegation).
Neither this procedure nor available tools authorize an implementation,
change the selected contract owner, or broaden the current bounded repair
rule. Keep a well-scoped eligible Issue with the parent when its work is
small, the transfer or verification cost outweighs the benefit, or causal
investigation, authority, acceptance, or the writable scope is unresolved.
Delegation is an option for a sizable, bounded, authorized `contract:ready`
product Issue with independent oracles, not a remedy for an unclear contract.

### Admission and exclusive assignment

- Keep one active implementation per repository and at most one active
  native implementation child. Confirm the actor and task state, that no
  other executor is live, and that the child can use the authorized cloud
  Task worktree and existing topic branch. Check actual environment access,
  origin, branch, exact starting commit, authoritative main and the approved
  Base, and the clean or explicitly authorized dirty state. Use ordinary
  new-Task admission for initial branch creation, not a new checkout or
  branch on each handoff. Shared tools do not prove checkout access or
  isolation. Do not use the Human Mac without explicit permission.
- Give the assigned implementer the live Issue and policy refs, full pinned
  Base and starting SHA, environment/worktree/branch identity, bounded
  writable paths and non-goals, known checkpoints, independent acceptance
  oracles, verification and stop conditions. Implementation context may
  be supplied; it is not stronger than GitHub and actual code. No external
  or further agent delegation. Suspend parent edits, mutable-candidate
  tests, branch changes and pushes against that checkout during assignment.
- The implementer owns scoped edits, focused local verification and commit
  and push only to the authorized topic branch. Return exact SHA, changed
  paths, check commands and results (including failures and omissions),
  checkout/branch state, and remaining blockers. Slices stay on the same
  Draft PR. The child does not change the contract, Issue labels or
  dependencies, policy, PR/CI orchestration, review verdicts, integration,
  closure, or Human E2E. Contract/owner/allowlist drift or a material
  choice requires preserving a safe checkpoint and returning to the parent
  first. Only the parent reconciles fresh authority and obtains a Human
  decision when it is genuinely required.

### Handoff and safe recovery

Before accepting handoff, independently confirm the actual pushed SHA,
writable-path diff, test evidence, worktree/branch state and all unresolved
changes. Unknown tests are not PASS. Stop if launch is unavailable,
communication is lost, the prior executor is still active or unknown,
the push is partial or unconfirmed, or ownership/worktree state conflicts.
Preserve evidence, read back the exact remote branch and local state, and
confirm the old executor stopped before transferring control. No duplicate
execution, destructive reset, force/rewrite, stash as recovery default,
guessed completion, or silent external fallback. Never invent a second task
to satisfy launch restrictions. A parent may explicitly resume the same
authorized work only after this reconciliation and a safe exclusive handoff.

Keep independent reviewers distinct from implementers and parent self-checks.
Use the current collective coverage and cumulative/delta/limited-omission
rules, CI coverage and protected merge, not child reports as proof of
independent review. For an in-scope blocker, send the fix back to the
implementation role where safe under the same admission and ownership
checks, preserving the history and the new exact-pair review requirement.
Never self-review to recover from missing reviewer capability.

### Readiness pilot and evidence

Once the policy is integrated under the existing trusted development route,
obtain explicit Human approval for a real bounded authorized Ready Issue
and its existing safe checkout. Actually launch one child, verify source
retrieval, scoped edits, focused tests, commit/push and exact handoff, and
reconcile the parent read-back. If single launch is unavailable, record
BLOCKED; do not schedule artificial parallel work. Verify interruption or
uncertain-transfer handling without breaking permissions or inducing a
product failure. Demonstrate distinct native review only if separately
authorized by its policy, and verify actual scoped fixes/delta review when
available. A pilot cannot substitute for formal review or CI. Record
failed/unconfirmed cases, which negative controls were simulated, and what
remains untested; any required unproven capability keeps readiness gated.

Where a fair comparison is possible, record parent context/log load,
elapsed time, handoff effort, reviewer findings/rework, and available quota
measurements against direct execution. Explicitly mark missing measurements.
Do not guarantee savings, quality improvement, or access. Do not purchase
quota, reset it, operate an external fallback, or change settings.

## Implementation responsibility and bounded causal repair

Lower-tier implementation is the default. A Human may explicitly authorize
an existing bounded upper-tier causal-repair scope for a particular Issue.
No model, tier, prompt wording, or agent self-report expands authority. The
assigned implementer implements the approved scope, runs its required
verification, commits and pushes, and reports the exact pushed SHA and
results. It does not invent product decisions, add unrelated cleanup or
dependencies, or redesign architecture. Human GUI execution and judgment for
Manual E2E remain Human-only.

An explicitly authorized upper-tier causal scope still requires a bounded
semantic mission and observable acceptance, an independent semantic oracle,
relevant producing owners and interfaces, required verification, exclusions,
and safety limits. Anticipated file and symbol paths are guidance rather than
an exhaustive mutation allowlist only for that expressly authorized scope.
After independently reproducing a failure against the authorized Base and
identifying its earliest incorrect producing owner, the agent may make the
smallest causally necessary first-owner correction and directly affected
source, tests, fixtures, and expected values across newly reached paths
without another per-file approval. Report the new paths, owners, and causal
reason. Keep exact Base FAIL, neighboring controls, corrected PASS, and
required contract-preserving regression, parity, and full-suite verification.

An unrelated historical test path qualifies only when the authorized repair
itself made an existing assertion or fixture stale and the corrected
expectation is independently established from the semantic oracle. Never
skip, relax, waive, or weaken a check, or add a production bypass to make a
failure disappear.

A new feature or mission, unresolved oracle or product decision, material
owner/interface/API/architecture/dependency redesign, Human-only GUI proof,
unsafe or unowned checkout, unexpected drift, exceeding an authorized closed
exploration ceiling, or actual process/resource risk requires a safe
checkpoint and BLOCKED. Crossing an anticipated path boundary inside the same
authorized semantic mission is not by itself a stop condition for the
expressly authorized upper-tier scope. The lower-tier default retains strict
Issue-specific writable-path and owner limits.

## Autonomous conformance discovery and repair — explicit Issue-body opt-in

Autonomous conformance is a separately authorized **implementation** mode, not a read-only evaluator audit or a separate checkout/metadata mechanism. An upper-tier agent can be selected without invoking this mode. The following settled oracle, matrix, budgets and stop conditions remain authoritative.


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
owners/interfaces and verification boundary. Only a Human-authorized upper-tier
implementer may also follow the first-owner and causally stale
regression path exception above; a newly discovered file/producer within the
unchanged mission is not by itself a material scope expansion. Lower-tier
agents retain strict Issue-specific writable boundaries. Do not change the
product specification speculatively, redesign architecture, broaden the matrix,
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
executor or review route. Apply the current mode and its exception boundaries;
any separately permitted change of executor requires explicit Human
authorization.

## Existing CHAT direct-execution exceptions

These limited provisions apply to the existing CHAT route only and do not
authorize delegation or fallback in DOT_NATIVE.

### Documentation and policy

Repository-owned documentation, specification, and policy work is a separate
execution class from product source implementation. ChatGPT may perform the
work directly only when all of these conditions hold:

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
product implementation may also be performed directly by ChatGPT when all of
these conditions hold:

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
implementation route. This exception does not restore the old only_chatgpt
execution model.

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

Canonical owners: [ISSUES.md](./ISSUES.md) (Issue contract, review, CI, and
merge), [shared Git workflow](../../shared/GIT-WORKFLOW.md) (Git mechanics),
the current product [AGENTS.md](https://github.com/sayosomi/nuinuiCAD/blob/main/AGENTS.md),
[ASTRA-AUDIT.md](./ASTRA-AUDIT.md) (read-only evaluator audit),
[AGENT-SKILLS.md](./AGENT-SKILLS.md) (project skill overlay),
[MANUAL-E2E.md](./MANUAL-E2E.md) (Human judgment and Issue evidence), the
[VS-CODE-E2E.md](./VS-CODE-E2E.md) host router, and the repository-local
[nuinuiCAD E2E skill](https://github.com/sayosomi/nuinuiCAD/blob/main/.agents/skills/nuinuicad-e2e/SKILL.md)
(dogfood build and isolated host preparation).
