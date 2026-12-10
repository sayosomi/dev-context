# nuinuiCAD shared CI incident escalation

## Purpose

Use this procedure when a shared main or common CI infrastructure failure is more likely than a regression in the current Issue. An ordinary failure plausibly caused by the current diff remains an Issue regression. The purpose is to identify a shared failure with evidence, not to allocate another checkout.

## When to enter

Strong signals include:

- the same required job or step fails in multiple independent PRs;
- the failing owner is outside the current Issue diff and correlates with a change on main;
- the same failure signature occurs on latest main or an unrelated branch;
- the current change has no plausible causal path to the failing owner.

A single PR failure in an owner directly changed by that PR is not a shared incident by itself.

## Incident authority

Before local reproduction, identify:

- the repository;
- workflow run URL or ID;
- failing head SHA;
- failing job and step;
- the exact command for the failing step;
- the workflow definition and setup sequence at the failing SHA.

The relevant environment authority is the workflow that ran at the failing head SHA, not a later workflow on main.

## Web evidence first

Do not use local execution as the first fallback. Inspect available run, job, log, artifact, diff, workflow, source, and test evidence first. If the web evidence establishes the exact failure and likely cause, do not reproduce it locally.

## Ordinary-checkout reproduction

If local reproduction is necessary, use the existing primary checkout only after prior work has concluded and the checkout is clean. Verify the repository identity and preserve the previously verified branch and SHA. If actual unresolved work or a live conflicting operation remains, preserve it and diagnose from logs only; stop if more checkout access is required. Do not allocate another checkout, worktree, or clone, and do not terminate processes to make one available.

## Environment matching

Match the failing revision and workflow environment as closely as the local platform allows:

- exact failing SHA;
- Node and Rust toolchains;
- lockfile installation;
- environment variables;
- prerequisite build or fixture generation;
- exact failing CI command.

Record OS, architecture, or environment differences that cannot be matched. A local PASS does not establish that the CI failure is absent.

## Reproduction sequence

1. Confirm prior work is concluded, the primary checkout is clean, and its current branch and SHA are recorded.
2. Fetch the remote and safely prepare the existing checkout for the exact failing revision using ordinary Git.
3. Reproduce the failing workflow's setup in the same order.
4. Run the exact failing CI command first.
5. Identify the failing file, suite, test, and first relevant error.
6. Repeat only a bounded number of times when evidence suggests a race or flake, and state why each repeat is useful.
7. Return the evidence to the current Issue or incident owner.
8. Return the checkout to its previously verified state with an ordinary safe Git operation. If that is no longer safe, preserve the actual state and report it; do not force a cleanup.

Never use reset, stash, force, or deletion to manufacture a clean starting or return state.

## If local does not reproduce

Do not mark the incident resolved because a local run passed. Record any platform or environment mismatch and, only when evidence supports a race, perform a bounded repeat. Otherwise report that the failure was not reproduced locally.

## From diagnosis to fix

Do not begin a product change from a detached diagnostic state. If a fix is needed, use an approved product Issue and the ordinary implementation workflow in [IMPLEMENTATION.md](./IMPLEMENTATION.md) and [shared Git workflow](../../shared/GIT-WORKFLOW.md). Keep CI workflow behavior unchanged unless a separately authorized Issue owns that change.
