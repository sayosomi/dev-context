# nuinuiCAD Manual E2E

## Purpose and authority

Manual E2E covers acceptance that requires an actual nuinuiCAD production host or Human visual, UX, design, or experiential judgment. It is **Human-only**: the Human operates the GUI and supplies the product verdict.

The current GitHub Issue owns whether Manual E2E is Required, its tested SHA, per-unit acceptance, fixture, action, expected result, and pending work. Issue comments retain execution decisions and actual-host evidence. Use the repository-local [nuinuiCAD E2E skill](https://github.com/sayosomi/nuinuiCAD/blob/main/.agents/skills/nuinuicad-e2e/SKILL.md) for exact-SHA dogfood build, external fixtures, isolated VS Code launch, and host-specific troubleshooting. [VS-CODE-E2E.md](./VS-CODE-E2E.md) is a short host router.

A successful build, snapshot validation, host spawn, or host-ready message is setup evidence, never a product PASS.

## Required acceptance and per-unit plan

Manual E2E is Required only when acceptance cannot be sufficiently verified by automated checks without a production host, or when acceptance intentionally depends on Human visual or UX judgment. A UI-related change alone does not make it Required.

For each unit, the current Issue plan records:

- an acceptance-unit ID, fixture and initial state;
- the product action and expected observable result;
- `Judgment: Objective | Human` and evidence needed;
- the exact tested full SHA and any applicable stabilization key/history.

`Judgment` describes the oracle, not the executor. Both unit types remain Human-operated. Deterministic terminal or script checks do not become Manual E2E merely because they concern UI code.

Required Manual E2E is post-merge by default. A pre-merge run requires an explicit Issue-contract exception.

## Post-merge implementation-backed reverse-map re-audit

Before a required post-merge Human run, confirm the latest tested SHA and map each affected unit to the actual current production path. The normative product contract defines expected behavior; implementation inspection identifies the entrypoint, host lifecycle/state transition, and observable branch; the Issue plan provides the fixture, action, expected result, and evidence.

Revalidate affected mappings when the tested ref or relevant owner changes. Host-independent deterministic checks belong in automation. Do not weaken the product oracle to match a defect.

## Human results, stops, and reruns

For every unit, record the Human's actual observation as `PASS`, `FAIL`, `BLOCKED`, or `unexecuted`. Separate environment/setup failure from product failure. Preserve relevant transient evidence before closing the test window. Never infer a result from a successful launcher exit.

A Human stop or pause instruction takes priority. Otherwise, after a failure candidate, continue only independent units whose fixture, initial state, path, action, oracle, and evidence remain valid. Mark unfinished units unexecuted; do not infer PASS or FAIL.

Triage actual-host evidence before confirming product FAIL. If a failure repeats under the same E2E Stabilization Key, complete the required cross-owner contract, oracle, production-path, automated-regression, and consolidated-repair re-audit before re-entry. Preserve earlier results and their tested SHA; a merged fix alone is not re-entry evidence.

A required Human result remains an acceptance condition for that Issue. Do not close it until its own required units have actually passed and its other completion requirements are satisfied. If the isolated profile's use or cleanup state is unclear, leave it in place and report the uncertainty.

## Loading rule

Read this document for Manual E2E eligibility, Human judgment, Issue evidence, and result handling. Read the product-owned skill for build and host preparation; load [VS-CODE-E2E-LOCALE.md](./VS-CODE-E2E-LOCALE.md) only when a Japanese-language oracle is required. For the recorded Canvas pointer-input incident, use [VS-CODE-E2E-INPUT-TROUBLESHOOTING.md](./VS-CODE-E2E-INPUT-TROUBLESHOOTING.md).
