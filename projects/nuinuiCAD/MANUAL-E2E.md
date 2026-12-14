# nuinuiCAD Manual E2E

## Purpose and authority

Manual E2E covers acceptance that requires an actual nuinuiCAD production host or Human visual, UX, design, or experiential judgment. It is **Human-only**: the Human operates the GUI and supplies the product verdict.

The current GitHub Issue owns whether Manual E2E is Required, its tested SHA, per-unit acceptance, fixture, action, expected result, and pending work. Issue comments retain execution decisions and actual-host evidence. Use the repository-local [nuinuiCAD E2E skill](https://github.com/sayosomi/nuinuiCAD/blob/main/.agents/skills/nuinuicad-e2e/SKILL.md) for exact-SHA dogfood build, external fixtures, isolated VS Code launch, and host-specific troubleshooting. [VS-CODE-E2E.md](./VS-CODE-E2E.md) is a short host router.

A successful build, snapshot validation, host spawn, or host-ready message is setup evidence, never a product PASS.

## Required acceptance and per-unit plan

Manual E2E is Required only for acceptance that cannot be sufficiently verified by automated checks or intentionally requires Human visual, UX, design, or experiential judgment. A UI-related change alone does not make it Required. Prioritize appearance, legibility, interaction feel, usability, and perceived responsiveness where Human judgment adds evidence; objective production-host checks are exceptions when equivalent automation is insufficient. This does not make performance measurement or an otherwise optional check mandatory.

At Issue authoring, implementation verification / independent review, and the pre-execution re-audit (including previously deferred Issues), classify each acceptance unit by the evidence it needs. Remove from Manual E2E any unit sufficiently covered by automation, identifying the actual test, relevant production path, independent oracle, conditions and applicable execution evidence. A passing CI summary, test name, or mocked-away owner is not sufficient evidence of equivalence. Plan coverage at authoring and verify actual coverage and results before treating acceptance as satisfied. Prefer adding or strengthening feasible automated checks over delegating missing deterministic coverage to the Human; for a remaining `Judgment: Objective` manual unit, record why automation cannot sufficiently establish its oracle. Keep genuinely distinct paths, conditions and acceptance criteria. Do not change the product oracle or mark a non-executed Human result PASS when reclassifying a unit; record the revised verification route and evidence.

For each unit, the current Issue plan records:

- an acceptance-unit ID, fixture and initial state;
- the product action and expected observable result;
- `Judgment: Objective | Human` and evidence needed;
- the exact tested full SHA and any applicable stabilization key/history.

`Judgment` describes the oracle, not the executor. Both unit types remain Human-operated. Deterministic terminal or script checks do not become Manual E2E merely because they concern UI code.

### Minimize Human actions within an Issue

Keep Manual E2E ownership and results per Issue and per acceptance unit. Within that Issue, design the shortest valid sequence of actions that supplies the required observations: share fixtures, compatible initial states, and common action prefixes; observe multiple units during the same action or continuous scenario wherever their oracles remain valid. For example, one Reference Pick invocation, selection and confirmation can supply separate observations of visibility, ease of targeting, and interaction feel. Record the shared action once and map each unit to its observation and evidence; do not ask the Human to repeat an action merely to collect a separate verdict. Avoid unnecessary reloads, restarts, resets, and repeated normal/error/boundary combinations that automation adequately covers. If repeated actions, distinct cold/warm states or separate setups are necessary, document the specific distinct oracle, condition, invalidated state or stabilization requirement that makes them necessary. Preserve all required coverage and evidence; an unobserved unit remains unexecuted. Existing multi-Issue campaign attribution is unchanged.

## Execution eligibility and modes

Required Manual E2E may start after implementation is complete, all currently required local verification has passed, the changes are committed and pushed, and independent AI review has passed for the exact pushed HEAD. PR creation, required PR CI success, and merge are not prerequisites for E2E; ordinary PR CI and Human E2E may proceed concurrently. Legacy post-merge-only timing in an existing Issue does not override this eligibility rule solely because it predates the flexible E2E policy. Reconcile that wording during the affected Issue's current re-audit; preserve any separately authorized case-specific technical prerequisite, acceptance, and Human deferral. For already merged work, confirm the corresponding reviewed and integrated changes in the intended tested revision.

- Normal mode: after independent review PASS, offer E2E and begin when the Human is available, without waiting for CI. If the Human defers an individual run, continue the ordinary development lifecycle without waiting.
- Deferred mode: honor a Human session-level instruction to defer E2E across subsequent Issues. Do not interrupt development with per-Issue reconfirmation or E2E offers. Honor the Human's later instruction to change the mode or resume testing. Do not introduce persistent mode management or automated execution.

Required E2E remains an Issue acceptance condition, not a blanket merge prerequisite. Follow [ISSUES.md](./ISSUES.md#review-ci-and-protected-merge) for merge and failure blocking, and preserve any actual conflicting operation under the existing Git safety rules.

## Implementation-backed reverse-map re-audit

Before any required Human run, whether before or after merge, confirm the intended exact tested SHA and map each affected unit to its actual production path at that revision. The normative product contract defines expected behavior; implementation inspection identifies the entrypoint, host lifecycle/state transition, and observable branch; the Issue plan provides the fixture, action, expected result, and evidence.

Before merge, use an immutable snapshot of the exact independently reviewed pushed HEAD (the PR HEAD when a PR exists; otherwise the remote topic-branch HEAD intended for the PR). After merge, use an exact immutable snapshot containing the intended changes. For a deferred multi-Issue campaign, prefer a shared fresh main snapshot containing all intended changes, with per-Issue and per-unit attribution under [ISSUES.md](./ISSUES.md#multi-issue-campaign-attribution). Follow the product-owned E2E skill for snapshot and checkout safety.

When a correction commit, base drift, or merge changes the revision, re-audit affected mappings and compare the relevant owners, dependencies, production paths, and acceptance oracles against the original tested revision. Retain a result as current acceptance evidence only when its continued validity is demonstrated; record the comparison and retain its original tested SHA and evidence. Rerun each affected unit or unit whose continued validity is uncertain. A SHA change alone does not require rerunning every unit. For any new PR HEAD, follow applicable verification, independent review, and required CI under the [merge policy](./ISSUES.md#review-ci-and-protected-merge). A merge-policy omission does not satisfy this document's actual exact-HEAD review requirement for starting Human E2E.

Host-independent deterministic checks belong in automation. Do not weaken the product oracle to match a defect.

## Human results, stops, and reruns

For every unit, record the Human's actual observation as `PASS`, `FAIL`, `BLOCKED`, or `unexecuted`. Separate environment/setup failure from product failure. Preserve relevant transient evidence before closing the test window. Never infer a result from a successful launcher exit.

A Human stop or pause instruction takes priority. Otherwise, after a failure candidate, continue only independent units whose fixture, initial state, path, action, oracle, and evidence remain valid. Mark unfinished units unexecuted; do not infer PASS or FAIL.

Triage actual-host evidence before confirming product FAIL. An unresolved product failure candidate or confirmed product FAIL blocks merge until triaged, corrected as needed, and appropriately reverified; incomplete testing or a purely environment/setup BLOCKED result does not itself block merge. If a failure repeats under the same E2E Stabilization Key, complete the required cross-owner contract, oracle, production-path, automated-regression, and consolidated-repair re-audit before re-entry. Preserve earlier results and their tested SHA; a merged fix alone is not re-entry evidence.

A required Human result remains an acceptance condition for that Issue. Do not close it until its own required units have actually passed and its other completion requirements are satisfied. If the isolated profile's use or cleanup state is unclear, leave it in place and report the uncertainty.

## Loading rule

Read this document for Manual E2E eligibility, Human judgment, Issue evidence, and result handling. Read the product-owned skill for build and host preparation; load [VS-CODE-E2E-LOCALE.md](./VS-CODE-E2E-LOCALE.md) only when a Japanese-language oracle is required. For the recorded Canvas pointer-input incident, use [VS-CODE-E2E-INPUT-TROUBLESHOOTING.md](./VS-CODE-E2E-INPUT-TROUBLESHOOTING.md).
