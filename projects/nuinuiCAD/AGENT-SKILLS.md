# nuinuiCAD-specific Agent Procedures

Generic Coding Agent skill discovery and selection use the agent's native harness with the current task contract and repository instructions. This document owns only the project-specific work-packet overlay and routing to the Human Manual E2E procedure.

## Human Manual E2E

Manual E2E remains Human-only. The current product Issue owns required acceptance, tested SHA, fixtures, per-unit expected results, and pending work. [MANUAL-E2E.md](./MANUAL-E2E.md) owns Human judgment and Issue evidence. Use the repository-local [nuinuiCAD E2E skill](https://github.com/sayosomi/nuinuiCAD/blob/main/.agents/skills/nuinuicad-e2e/SKILL.md) for dogfood build, exact snapshot launch, and isolated VS Code setup; load its [troubleshooting reference](https://github.com/sayosomi/nuinuiCAD/blob/main/.agents/skills/nuinuicad-e2e/references/troubleshooting.md) only when needed.

Host setup, a successful build, or a process spawn is not a product PASS. The Human confirms the real Extension Development Host, fixture, requested locale when applicable, and each declared observable result. If an isolated profile's use is unclear, leave it in place and report the uncertainty.

Historical E2E and legacy-operation evidence remains in its existing GitHub Issues and local records. It is not a current launch or implementation route.

## Work packet overlay

The shared [work-packet skill](../../shared/skills/work-packet/SKILL.md) owns packet mechanics. For nuinuiCAD, apply only these project-specific authority and state rules:

- Read [`projects/nuinuiCAD/README.md`](./README.md) first as the project entrypoint.
- Use the current GitHub Issue body for Work scope and contract, Issue comments for material evidence and decisions, and GitHub commits, PRs, and checks for execution facts.
- Follow [IMPLEMENTATION.md](./IMPLEMENTATION.md) and the [shared Git workflow](../../shared/GIT-WORKFLOW.md) for implementation scope and ordinary Git operations.
- For Human Manual E2E, use [MANUAL-E2E.md](./MANUAL-E2E.md), [ISSUES.md](./ISSUES.md), and the product-owned skill above. Keep fixture preparation and host launch with that product skill.
- Do not place temporary branch, SHA, progress, or E2E session state in a work packet. Preserve unknown local state and stop on actual conflicting work.

This overlay does not weaken shared freshness, preservation, no-guessing, no-write, or stop-condition rules. Skills do not override the parent task, repository AGENTS.md, current Issue contract, or ordinary Git safety.
