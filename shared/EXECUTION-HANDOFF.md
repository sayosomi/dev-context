# Execution handoff authority

## Purpose

This document defines how an implementation prompt identifies the current run and prevents stale task context from becoming expected repository state. It owns expected-state provenance, not prompt style, Git mechanics, or project-specific startup behavior.

Use the current GitHub Issue and its material comments for scope and decisions, the latest repository state for implementation facts, and the explicit current-task prompt for the expected values that the executor must verify. Previous chats, retained context, and earlier slices do not supply current state.

## Current-run identity

Include only identity needed to distinguish this run under the current project contract:

- the canonical Issue or task;
- the implementation phase or slice when relevant;
- the expected repository, checkout, branch, base, or commit when the project contract requires them;
- an exact project-owned startup command and its inputs only when the project owner requires that command.

Do not add shared execution-state protocols here. A project-specific owner may define bounded startup checks for its own workflow; those checks do not change Git authority.

## Prompt and startup checks

The current prompt should carry exact expected values and the task's accepted verification boundary. Do not copy old checkpoint values as current expectations.

When a project owner requires a local startup command, provide its exact invocation from that owner and use it only for the checks it defines. Do not invent a replacement command or infer additional identity fields from a successful result.

## Stale execution context

If repository observations conflict with the current expected state, stop before mutation and report both the expected source and actual repository evidence. Do not repair a mismatch with reset, stash, force-switch, rebase, or guessed recovery.

Typical conflicts include an unexpected checkout, branch, base, commit, or working-tree state. A prompt or startup check never overrides actual Git state or the current Issue contract.

## Expected and actual reporting

Keep provenance clear:

- values from the current Issue or explicit task prompt are expected values;
- values read from the repository are actual values;
- values recalled from prior conversation or agent memory are not current expectations.

## Freshness layering

The project owner and shared Git workflow define the required freshness checks. In general:

1. refresh the current Issue and material decisions;
2. inspect the authoritative repository state required by the task;
3. put only the resulting current expectations in the prompt;
4. have the executor verify those expectations against the actual checkout before mutation.

## Maintenance rule

Keep this document limited to expected-state provenance for current implementation handoffs. Project-specific operations, Human E2E, Git commands, implementation slicing, and prompt formatting remain with their existing owners.
