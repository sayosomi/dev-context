# nuinuiCAD-specific Agent Procedures

Generic Coding Agent skill discovery and selection use the agent's native harness with the current task contract and repository instructions. This document does not prescribe implementation skills. Read it for the repository-owned Manual E2E skill boundary or the project-specific work-packet authority overlay. Shared ChatGPT procedures are routed by [`../../shared/AGENT-SKILLS.md`](../../shared/AGENT-SKILLS.md).

## Inactive historical procedure: nuinuiCAD Luna MCP-backed Manual E2E

> **Inactive / historical only.** Current Manual E2E is Human-only under [`MANUAL-E2E.md`](./MANUAL-E2E.md). Predeclaring `Executor: Luna` does not authorize execution. Any reconsideration must follow the existing [reactivation gate](./LUNA-E2E-PLAYBOOK.md#reactivation-gate); this document does not duplicate that gate.

`nuinuicad-luna-mcp-e2e`

repository-owned skill: `sayosomi/nuinuiCAD/.agents/skills/nuinuicad-luna-mcp-e2e/SKILL.md`

以前は、predeclaredされた`Executor: Luna`のObjective Manual E2E unitを、manifest-declared Human-test laneのisolated VS Code production host上で実行するためのskillとして扱われた。現在の実行手順ではない。

実行モデル:

```text
Playwright/CDP = deterministic VS Code UI operation / DOM-accessibility observation
nuinuiCAD MCP = exact-current structured product state / evidence
Computer Use = required GUI / pixel-only gapだけのbounded fallback
Luna = operate -> observe -> compare with predeclared oracle -> record evidence
Human = transport or Human-judgment executor when required
```

このskillはexecution procedureを提供するがauthorityを置き換えない。

- classification / executor / PASS-FAIL-BLOCKED: [`MANUAL-E2E.md`](./MANUAL-E2E.md)
- declared checkout / lane: [`CHECKOUTS.md`](./CHECKOUTS.md) + [`../../shared/DECLARED-LANE-EXECUTION.md`](../../shared/DECLARED-LANE-EXECUTION.md)
- isolated VS Code host: [`VS-CODE-E2E.md`](./VS-CODE-E2E.md)
- Luna prompt / tested-state / evidence / retry: [`LUNA-E2E-PLAYBOOK.md`](./LUNA-E2E-PLAYBOOK.md)
- current fixture / oracle: current GitHub Issue Manual E2E plan

LunaへManual E2E operator roleの中でimplementation fix、root-cause redesign、test-plan redesign、missing oracleの発明、Human judgmentをさせない。

## Inactive historical Manual E2E selection

This selection record is not a current loading or execution route. Current Manual E2E remains Human-only, and a predeclared `Executor: Luna` does not authorize execution. See the existing [reactivation gate](./LUNA-E2E-PLAYBOOK.md#reactivation-gate); this document does not duplicate it.

Historically, the former `Executor: Luna` VS Code Manual E2E used:

- `nuinuicad-luna-mcp-e2e`
- `MANUAL-E2E.md`
- `VS-CODE-E2E.md`
- `LUNA-E2E-PLAYBOOK.md`

`Judgment: Human` / `Executor: Human` unit、implementation、blocking-fix、open-ended investigationにはE2E skillを使わない。

## Work packet overlay

共通のpacket semanticsは [`../../shared/skills/work-packet/SKILL.md`](../../shared/skills/work-packet/SKILL.md) がownerする。nuinuiCAD側では、そのshared skillを使い、次のproject-specific authority / state modelだけをoverlayする。

- Read [`projects/nuinuiCAD/README.md`](./README.md) first as the nuinuiCAD project entrypoint before applying this project-specific authority / state overlay.
- current Work / contract authorityはGitHub Issue bodyとする。Materialなevidence / decisionsはIssue commentsに記録し、execution factsはGitHub commits / PRs / checksから確認する。
- repository / declared-lane / checkpoint stateは [`CHECKOUTS.md`](./CHECKOUTS.md)、[`CODING-AGENT.md`](./CODING-AGENT.md)、およびshared declared-lane ownerに従う。
- active interim routingは [`CODEX-ONLY-INTERIM.md`](./CODEX-ONLY-INTERIM.md) がActiveな場合に読み、現在のruleを記録する。
- recipient / executorごとのroutingは [`CHAT-COORDINATOR.md`](./CHAT-COORDINATOR.md)、[`CHAT-WORKFLOW.md`](./CHAT-WORKFLOW.md)、[`IMPLEMENTATION-SLICING.md`](./IMPLEMENTATION-SLICING.md)、[`MANUAL-E2E.md`](./MANUAL-E2E.md)、[`LOCAL-TOOLS.md`](./LOCAL-TOOLS.md) のうちrelevantなownerを読む。
- `nuinui` local-state evidenceとManual E2Eのcurrent oracleは、shared packet contractに必要な場合だけproject ownerからfreshに取得する。
- nuinuiCAD固有のdeclared-lane、checkpoint、Manual E2E、recipient / executor terminologyをshared skillへ戻さない。

このoverlayはshared skillのfreshness、unknown preservation、no-guessing、no-write、stop-condition semanticsを弱めない。policy本文をpacketへ複製せず、競合・stale evidence・不明ownerは推測で埋めず停止する。

すべてのskillはparent task、repository `AGENTS.md`、current GitHub Issue contract、declared-lane policyを上書きしない。
