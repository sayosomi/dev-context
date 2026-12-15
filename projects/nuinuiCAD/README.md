# nuinuiCAD Project Context

Repository: sayosomi/nuinuiCAD

This README is the concise project router. Current SHA, branch, Task progress, and implementation plans belong in the current GitHub Issue and repository state. Read only the owners relevant to the current work.

## Current routes

- **Assignments and quality gates:** [ISSUES.md](./ISSUES.md#development-mode-and-ownership) governs authorization and continuity. Product [Verification](https://github.com/sayosomi/nuinuiCAD/blob/main/docs/development/VERIFICATION.md) owns quality gates. Loading Context does not select or change the execution route.

- **Ordinary implementation:** The authorized product Issue and current [product AGENTS.md](https://github.com/sayosomi/nuinuiCAD/blob/main/AGENTS.md) define semantic scope, explicit restrictions, and required verification. [IMPLEMENTATION.md](./IMPLEMENTATION.md) owns implementation policy; [shared/GIT-WORKFLOW.md](../../shared/GIT-WORKFLOW.md) owns Git mechanics. Use the authorized Task checkout; do not alter another person's checkout without explicit authorization.
- **Issue contract and decisions:** [ISSUES.md](./ISSUES.md), [CONTRACT-DECISIONS.md](./CONTRACT-DECISIONS.md), and [CONTRACT-REAUDIT.md](./CONTRACT-REAUDIT.md) own Issue authoring, current contract, decision boundaries, and targeted re-audit.
- **Read-only evaluator audit:** [ASTRA-AUDIT.md](./ASTRA-AUDIT.md) owns bounded semantic scope, evidence, and finding handoff. An audit does not authorize product source edits or require a separate checkout.
- **Human-only Manual E2E:** [MANUAL-E2E.md](./MANUAL-E2E.md) owns Human judgment and Issue evidence. Use the product-owned [nuinuiCAD E2E skill](https://github.com/sayosomi/nuinuiCAD/blob/main/.agents/skills/nuinuicad-e2e/SKILL.md) for exact-SHA dogfood build and isolated VS Code launch; [VS-CODE-E2E.md](./VS-CODE-E2E.md) is a short host router. Host readiness is not product PASS.
- **Host input troubleshooting:** [VS-CODE-E2E-INPUT-TROUBLESHOOTING.md](./VS-CODE-E2E-INPUT-TROUBLESHOOTING.md) preserves the observed pointer-input diagnostic; the product skill links to its host setup troubleshooting reference.

## Sources of truth

- **Current Work scope and acceptance:** canonical GitHub Issue body. Material decisions and evidence belong in Issue comments; implementation and review facts come from branches, commits, PRs, checks, and authoritative merge read-back. See [ISSUES.md](./ISSUES.md).
- **Product implementation and engineering authority:** the latest remote sayosomi/nuinuiCAD and its current [AGENTS.md](https://github.com/sayosomi/nuinuiCAD/blob/main/AGENTS.md). [ARCHITECTURE.md](https://github.com/sayosomi/nuinuiCAD/blob/main/ARCHITECTURE.md), [docs/nui1/spec.md](https://github.com/sayosomi/nuinuiCAD/blob/main/docs/nui1/spec.md), and [docs/dsl.md](https://github.com/sayosomi/nuinuiCAD/blob/main/docs/dsl.md) remain product-owned sources in that repository.
- **Implementation and audit policy:** the project owners linked above, plus the shared Git workflow for Git operations. Do not copy their procedures into this router.

## Loading by task

For development work, read the [shared development workflow](../../shared/DEVELOPMENT.md), the current product [AGENTS.md](https://github.com/sayosomi/nuinuiCAD/blob/main/AGENTS.md) and the relevant owner for the actual task phase. For changes to dev-context itself, follow the root [DEVELOPMENT.md](../../DEVELOPMENT.md) and [ISSUES.md](../../ISSUES.md), not product checkout policy.

| Task / condition | Read only the relevant owner(s) |
| --- | --- |
| Ordinary implementation and safe same-Task continuation | [IMPLEMENTATION.md](./IMPLEMENTATION.md), [shared Git workflow](../../shared/GIT-WORKFLOW.md), current product AGENTS.md, and the authorized Issue |
| New Work, Issue readiness, contract or decision re-audit | [ISSUES.md](./ISSUES.md), [CONTRACT-DECISIONS.md](./CONTRACT-DECISIONS.md), and [CONTRACT-REAUDIT.md](./CONTRACT-REAUDIT.md) as applicable; current Issue and repository |
| Fixed-revision read-only evaluator audit | [ASTRA-AUDIT.md](./ASTRA-AUDIT.md) and [ISSUES.md](./ISSUES.md) |
| GitHub PR linking, independent review, CI, and merge | [ISSUES.md PR relationship and merge policy](./ISSUES.md#pr-relationship-and-merge-policy), [product Verification policy](https://github.com/sayosomi/nuinuiCAD/blob/main/docs/development/VERIFICATION.md#independent-review) |
| Human Manual E2E | [MANUAL-E2E.md](./MANUAL-E2E.md), [ISSUES.md](./ISSUES.md), and the product-owned [nuinuiCAD E2E skill](https://github.com/sayosomi/nuinuiCAD/blob/main/.agents/skills/nuinuicad-e2e/SKILL.md); use [VS-CODE-E2E-LOCALE.md](./VS-CODE-E2E-LOCALE.md) only for a Japanese-locale oracle |
| VS Code pointer-input host issue | [VS-CODE-E2E-INPUT-TROUBLESHOOTING.md](./VS-CODE-E2E-INPUT-TROUBLESHOOTING.md) and the matching product-skill troubleshooting section |
| User-facing command addition or change | [COMMAND-CONTRACTS.md](./COMMAND-CONTRACTS.md) |
| Generic Coding Agent skill discovery | Use the agent's native harness with the current task contract and repository instructions; this router does not prescribe implementation skills |
| Shared authoring and reviewer-reference procedures (as applicable to the authorized role) | [Shared Agent Skills](../../shared/AGENT-SKILLS.md) only when generating a work packet, performing a blocking review, or preparing Human terminal instructions; use the project-specific [work-packet overlay](./AGENT-SKILLS.md#work-packet-overlay) only when applicable |

Shared [Agent Prompt Style](../../shared/AGENT-PROMPT-STYLE.md) controls prompt formatting; [shared Coding Agent Workflow](../../shared/CODING-AGENT-WORKFLOW.md) controls prompt completeness. Load relevant owners based on the actual phase rather than all rows in advance.

## Maintenance

Keep this file a concise router. Update links only when a canonical owner or loading condition changes; do not add procedures here.
