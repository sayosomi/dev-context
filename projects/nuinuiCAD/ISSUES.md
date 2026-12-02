# nuinuiCAD GitHub Issues — Work and contract policy

This document owns GitHub Issue authoring, current Work contracts, readiness,
and completion for sayosomi/nuinuiCAD. The project entrypoint is
[nuinuiCAD Project Context](./README.md).

## Authority and identity

- **Current Work scope / acceptance / implementation contract:** `sayosomi/nuinuiCAD#N` のGitHub Issue body。
- **Material evidence / decisions / historical checkpoints:** 対応するIssue comments。commentはcurrent body contractの代替ではない。
- **Implementation facts:** latest remote `sayosomi/nuinuiCAD` repositoryとそのnormative source / specifications。
- **Execution / review / merge facts:** GitHub branches、commits、PRs、Actions checks、authoritative merge read-back。
- **Durable engineering / DSL specifications:** 対応するrepository-owned normative Markdown owner。

GitHub Issue numberとSAY identifierは別のidentityであり、相互に置き換えない。dev-context自身のIssueは [root ISSUES.md](../../ISSUES.md) がownerする。このproject policyへdev-contextのpersistent worktree routingを持ち込まない。

## Evaluator audit evidence

Current evaluator Research/Improvement Work is tracked in a canonical GitHub
Issue. Its body owns bounded semantic scope, the exact tested SHA, acceptance,
and non-goals. Comments retain material decisions, evidence, findings, and
residual dispositions. Keep reproductions, reducers, logs, and other run
artifacts outside the product checkout.

Record the tested revision, current source and normative oracle, minimal
reproduction, independent reproduction, nearby controls, expected and actual
results, the first useful incorrect boundary, and residual scope. Follow the
read-only evidence and checkout boundary in [ASTRA-AUDIT.md](./ASTRA-AUDIT.md).

Audit start/progress/stop/release comments, an independent Human checkout
proof, and a separate local admission check are not required. An audit finding
does not authorize implementation; use a separate authorized implementation
Issue when a repair is needed.
## Native Issue authoring

新しいWorkはGitHubの `sayosomi/nuinuiCAD#N` をcanonical IDとしてauthorする。Issue bodyにはcurrent problem、scope、required direction、dependencies、executable acceptance / verification、non-goalsを記録する。Materialな調査evidence、decision rationale、PR / audit checkpointはcommentsへ残す。

Issue作成・変更前にlatest product repository、関連するrepository owner / specification、target Issueとmaterial comments、関連Issue / PRをfreshに読む。作成・変更が明示的に承認されたscopeに限る。

### GitHub-native Issue type labels

Open Work Issueには、内容を表す `type:` ラベルを**原則ちょうど1つ**付ける。新規Issueの起票時に分類し、変更が必要になったら実際のscopeを確認して更新する。PRとclosed済みIssueに対して一括付与・再分類は要求しない。

| ラベル | 分類基準 |
| --- | --- |
| `type:bug` | 既存機能が仕様・期待どおりに動かない不具合。 |
| `type:feature` | DSL、Canvas、編集・出力などの新しい機能・能力。 |
| `type:improvement` | 既存機能のUX、操作性、応答性、性能などの改善。 |
| `type:maintenance` | テスト、CI、ビルド、開発環境、内部コードの保守・整備。 |
| `type:docs` | ドキュメント、リファレンス、公式サンプル、利用手順。 |
| `type:research` | 原因調査、探索、設計検討、独立した調査Inboxなど、調査自体が主目的のWork。 |

分類は**主な成果物・目的**で判断する。未確定事項がある新機能を機械的に`type:research`へ移さず、Workの状態は`type:` labelとは独立して、[GitHub-native Issue state labels](#github-native-issue-state-labels)の必須規則に従って管理する。typeは優先度・進捗・担当者・Manual E2Eの要否を表さない。

過去のclassification / state labelを新しいGitHub-native Issueの分類・状態として再解釈しない。既存Issueに残るlabelは履歴として保持し、current `type:` / stateと一律に置換しない。

### Bounded implementation Issue scope

A product implementation Issue defines a bounded semantic mission and
observable acceptance, an independent oracle, relevant producing owners and
interfaces, required verification, writable paths, exclusions, and safety
limits. The current product [AGENTS.md](https://github.com/sayosomi/nuinuiCAD/blob/main/AGENTS.md)
also applies. [CODING-AGENT.md](./CODING-AGENT.md) owns the implementation
rules; do not use an agent's model choice to infer authority.

Lower-tier implementation is the default and retains strict Issue-specific
writable paths and owner boundaries. A Human may explicitly authorize an
existing bounded upper-tier causal-repair scope; [CODING-AGENT.md](./CODING-AGENT.md)
defines the first-owner correction boundary and its stop conditions. Never
infer that authorization from a prompt, self-report, or Issue wording. An
upper-tier choice does not authorize autonomous conformance discovery.

Autonomous conformance discovery and repair requires the exact Issue-body
field **Autonomous conformance discovery and repair: authorized** plus the
settled oracle, closed matrix, owners, numeric exploration ceiling,
verification, guardrails, exclusions, and stop conditions defined in
[CODING-AGENT.md](./CODING-AGENT.md). No other wording or linked read-only audit
implies opt-in.

## Contract state and Work completion

GitHub Issueの `open` は未完了Work、`closed` はfull acceptanceを独立に確認した完了Workを表す。PR、branch、checkの存在だけでIssueを完了と判断しない。

### GitHub-native Issue state labels

Open Work Issueには次の状態labelを**必ずちょうど1つ**付け、current Issue body / evidenceと一致させる。常設Inbox（具体的な実装・調査Workではない受付用Issue）は対象外。`type:` labelは独立して維持する。`active`を作業状態labelとして使わない。

- `contract:pending`: investigation、contract、acceptance、またはHumanが決めるべき選択が未完了。
- `contract:ready`: current authority、scope、dependencies、verification routeを確認済みで、implementation前のfresh re-auditが可能。
- `contract:blocked`: 必須prerequisiteまたはexternal capabilityがなく、executable contractを確定できない。単なる実装待ちはblockedではない。
- `e2e:deferred`: 必要な実装・独立review・CI・mergeが完了し、残るacceptanceがRequired Human Manual E2Eのみの状態。実施待ち、実施中、再開、途中停止、環境・実行上のBLOCKED、および必要なE2E closure checkpoint待ちを含む。追加実装や未確定contractが残る場合は付けない。このlabelはE2Eの実行中か否か、PASS/FAIL/BLOCKEDの判定、close許可を表さない。

| 状態label | GitHub color |
| --- | --- |
| `contract:pending` | `FED7AA` |
| `contract:ready` | `99F6E4` |
| `contract:blocked` | `FBCFE8` |
| `e2e:deferred` | `CBD5E1` |

状態labelは上記の色に統一し、既存の`type:` labelの色は変更しない。

起票・contract確定・個別re-audit・implementation / review / CIのcheckpoint・merge後のE2E待ち・開始・再開・中断・結果・E2Eからのimplementation復帰・completionで、担当者はcurrent stateを判定する。起票時は未確定ならPending、確定済みならReadyとし、必須prerequisiteがない場合はBlocked。実装・review・CI中は契約が有効な限りReadyを維持する。merge後にRequired Human Manual E2Eだけが残る場合はcontract labelを外し、Deferredへ変更する。E2Eの開始・再開・中断・実行上のBLOCKEDでは、他のacceptanceが残らない限りDeferredを維持する。複数Issueのcampaignでもsource Issueごとのacceptance・evidenceで判定し、campaign全体の進捗から一律に変更しない。confirmed product FAIL等で修正や契約再検討が必要になれば、現行のcontractに応じてReady / Pending / Blockedへ戻す。E2Eの分類・実行・判定・closureは引き続き[`MANUAL-E2E.md`](./MANUAL-E2E.md)等の現行ownerに従う。

各checkpointの完了前に、freshなIssue body / comments / labelsと関連evidenceを確認し、必要ならbodyと状態labelを同じcheckpointで更新する。古い状態labelは外し、無関係なlabelと履歴を保持する。write後はGitHubから再取得し、意図したstateと状態labelのexactly-one（対象外を除く）を確認する。更新不能・不一致なら未完了として報告し、根拠不十分なReady / Deferredを付けない。完了またはHuman判断による対応不要終了は既存のclose条件と理由に従う。Closed Issueの履歴labelの一括整理は要求しない。

Issue bodyはcurrent meaningだけを持ち、obsoleteなcontract historyは積み重ねない。Close前にlatest remote repository / main、Issue bodyとcomments、required independent exact-head review、protected CI / verification、必要なHuman Manual E2Eをfreshに再確認する。Required Manual E2Eが残るIssueをcloseしない。

## PR relationship and merge policy

An implementation PR explicitly references its product Issue:

    Refs #N

Use Refs #N while post-merge verification, Human E2E, or other acceptance
remains. Use Closes #N only when merging the PR and already completed required
verification satisfy the Issue's full acceptance. Do not close an Issue only
because its PR merged.

### Sequential PRs

Split one Issue across multiple PRs only at a natural, coherent merge point.
Use one implementation PR at a time. Each intermediate PR uses Refs #N, and
the Issue remains open. After an intermediate PR merges, read back the
authoritative main and record its PR, merge, and remaining acceptance before
starting the next PR from freshly verified current main. Do not integrate an
unmerged prior slice or use a separate integration watermark. The final PR may
use Closes #N only if all acceptance is complete; otherwise use Refs #N.

### Review, CI, and protected merge

A Human instruction to begin or continue the Work authorizes the ordinary safe
implementation, PR, protected merge, and completion path. It does not authorize
a new product decision, destructive recovery, or bypass of required review or
verification.

Before merge:

- Complete the Issue-specific local verification required by current product
  AGENTS.md and the authorized Issue. Keep every existing local obligation
  until #356's separate CI allocation and activation criteria are met; this
  policy change does not activate them.
- Obtain an independent review of the exact pushed PR HEAD. Any later commit
  requires the applicable verification and a new exact-HEAD review.
- Freshly verify the current Issue, PR head, base, authoritative main,
  mergeability, repository protection, and required CI evidence. Review and
  tests must apply to the exact pushed revision and relevant base. If base
  drift invalidates reviewed or tested evidence, re-audit and obtain the
  required fresh proof.
- Confirm that every required check and specific required CI step succeeded.
  Aggregate green alone does not replace step-level evidence required by the
  Issue or current AGENTS.md. Failure, cancellation, required skips, missing
  evidence, or unknown status blocks merge.
- Use the ordinary protected merge. Do not bypass branch protection and do
  not create or rely on a CI-pending auto-merge reservation.

If required CI is still pending, wait for its actual result. Notifications are
evidence only; they never authorize automatic resume, rerun, repair, merge, or
Issue updates. After a merge, read back authoritative main, the PR and merge
commit, remaining acceptance, and Human E2E status. A required Human E2E
remains Human-only; the existing explicit pre-merge exception and its failure
blocking rule remain in force. Host setup or CI success is not an E2E PASS.

A deferred Human E2E is not unfinished implementation and does not by itself
prevent a later implementation. Preserve an actual live conflicting operation
and stop when it affects the requested work. Existing metadata alone is not a
general implementation gate. Same-Task continuation uses its existing branch
and preserves authorized changes under the shared Git safety rules.

## Freshness and concurrent-write protection

Before Issue creation, contract update, readiness change, or completion, refresh
the target Issue body and material comments and the latest relevant repository
state. Refresh related Issues/PRs and normative owners when they affect the
contract.

Do not erase a Human or other author's update from a stale snapshot. Reconcile
independent additions. If scope, acceptance, or a durable decision conflicts
and cannot be resolved uniquely, stop the write and return the choice to the
Human. Read the Issue back after each authorized write.

contract:ready does not replace the implementation-start re-audit. Before
implementation, verify the current product repository and AGENTS.md, the
Issue's scope and dependencies, required verification, concluded prior work,
clean checkout, and a fresh origin/main. Follow [CODING-AGENT.md](./CODING-AGENT.md)
and [shared Git workflow](../../shared/GIT-WORKFLOW.md) for safe branch use.
Do not require Human LOCAL CHECK PASS.
Preserve work and stop if the current state is unsafe or conflicting; do not
repair it by reset, stash, force, or deletion.

## Existing GitHub history

既存GitHub Issue / commentのhistoryとidentityは変更せず、bulk rewriteやdeleteをしない。過去のIssue bodyやlabelをcurrent contractとして使う前に、対象Issueをindividualにre-auditしてlatest repositoryとnormative specificationに照合する。historyをcurrent contractに見せるため機械的に本文やlabelを書き換えない。

## Maintenance boundary

This document owns nuinuiCAD Issue authoring, current contracts, readiness,
freshness, PR relationships, review, CI, merge, completion, and history
preservation. Ordinary implementation policy is in [CODING-AGENT.md](./CODING-AGENT.md)
and Git mechanics in the [shared Git workflow](../../shared/GIT-WORKFLOW.md).
Native Human E2E and recovery remain in [MANUAL-E2E.md](./MANUAL-E2E.md) and
its linked owners. This document does not store per-Task branch, SHA, or
progress records.

## Native GitHub Manual E2E checkpoints

This section defines Issue evidence for the native route. General tool activation requires a separately reviewed policy merge and explicit dev-context #286 checkpoint; this document alone is not activation. The product Issue body owns scope, acceptance and Human Manual E2E eligibility, while comments retain operational evidence and decisions. Tool activation and a merge never amount to a product Manual E2E PASS.

### Native identity

The canonical GitHub Work identity is `sayosomi/nuinuiCAD#<N>`, with canonical
URL `https://github.com/sayosomi/nuinuiCAD/issues/<N>`. `<N>` is a positive
canonical decimal GitHub Issue number with no sign, whitespace, or leading
zeroes.

The native helper serializes the Issue locally as
`GH-sayosomi-nuinuiCAD-<N>` and maps it one-to-one back to the canonical
GitHub Issue. This token is distinct from legacy `SAY-<N>` and is accepted
only by `nuinui-e2e --production`; the old `nuinui` and
`nuinui-e2e-prepare` executables do not accept it. This implementation change
does not write live metadata, equate GitHub Issue number N with SAY-N, modify
the legacy marker schema, or reinterpret an existing SAY record as native Work.

### Operational comment checkpoints

After native tooling is independently reviewed, merged, read back, and
activated, retain these
checkpoints in the canonical GitHub Issue comments. Comments are durable
evidence, not an atomic lane lock or a substitute for checkout proof.

- **Manual E2E plan and required acceptance:** record the current Issue
  acceptance and Required status, the plan and eligibility decision, and the
  relevant owner links. Keep the
  Human-only execution, oracle, classification, stabilization, actual-host
  evidence, and post-merge verification rules in
  [`MANUAL-E2E.md`](./MANUAL-E2E.md).
- **Tested implementation:** record the reviewed merge, authoritative tested
  commit and exact tested ref, and evidence mapping the required units to the
  production path. For post-merge reverse-map evidence, follow
  [`MANUAL-E2E.md`](./MANUAL-E2E.md#post-merge-implementation-backed-reverse-map-re-audit).
- **E2E start:** record the canonical Issue, its exact reserved local token
  mapping if used, manifest lane and checkout identity, exact tested ref, and
  unique generation / marker / session identity with the admission evidence.
- **E2E progress and stop:** record material progress, any interruption or
  stop reason, what execution is known to have stopped, retained evidence, and
  unresolved process, ownership, or recovery facts.
- **Human result:** record `PASS`, `FAIL`, or `BLOCKED` with the applicable
  oracle observations and actual-host evidence. Apply classification and
  judgment only under [`MANUAL-E2E.md`](./MANUAL-E2E.md).
- **Closure and final checkout proof:** record exact-generation cleanup and
  release evidence, marker/session state, and the independent final proof of
  repository/worktree identity, safe idle return, clean state, and complete
  registered-worktree topology.
- **Recovery and rerun:** retain every unresolved recovery condition and the
  evidence required before an exact recovery or a separately admitted rerun.
  An unmatched start, missing closure proof, ambiguous owner, or unresolved
  interruption blocks reuse and rerun.

### Multi-Issue campaign evidence and source acceptance

For a native campaign spanning multiple source Issues, the campaign Issue
alone owns the physical generation, its tested SHA/snapshot, and its start,
host, progress/stop, cleanup, and closure checkpoints. Record these checkpoints
only in the campaign Issue comments, using the existing native lifecycle owners:
[`CHECKOUTS.md`](./CHECKOUTS.md),
[`VS-CODE-E2E.md`](./VS-CODE-E2E.md), and
[`LOCAL-TOOLS.md`](./LOCAL-TOOLS.md). The campaign Issue is the sole native
generation identity; do not create synthetic child generations or imply that
a source Issue owns any part of that physical lifecycle.

Each source Issue must retain a separately attributable case-level result in
its own comments, or a direct link to stable evidence containing the result.
For every mapped source acceptance unit, record the campaign Issue URL,
campaign generation ID, exact tested SHA and snapshot identity, campaign and
source acceptance unit ID(s), fixture and initial state, action, expected and
observed results,
`Judgment: Objective | Human`, Human verdict (`PASS`, `FAIL`, `BLOCKED`, or
`unexecuted`), relevant evidence pointers, and the E2E Stabilization Key and
history when applicable. Shared evidence may be referenced from multiple
source Issues only when it proves each listed observation; live interactions
still require the Human's actual-host observation and report. Keep the
campaign-to-source acceptance mapping explicit and preserve an independent
verdict for every source unit.

Campaign success never implies source-Issue PASS, and a result for one source
unit never supplies another source unit's verdict. Apply the Human stop
priority, independent-unit continuation, actual-host triage before confirmed
FAIL, and same-key stabilization rules in
[`MANUAL-E2E.md`](./MANUAL-E2E.md). A changed tested SHA requires affected
mapping re-audit and a new properly admitted campaign generation; any retained
unaffected PASS stays attributed to its original SHA/snapshot and includes
explicit continued-applicability evidence. Never overwrite historical
per-unit results with an aggregate or new-SHA PASS.

Do not claim campaign completion or close any source Issue until the campaign
has exact-generation host cleanup and independent detached checkout closure
proof under the existing lifecycle owners. Then assess and close each source
Issue independently, only after all of its own acceptance, review, CI, merge,
and required Manual E2E conditions are verified. Missing provenance, stale
acceptance/oracles, ambiguous mapping, or an unresolved stabilization gate
blocks the affected result or closure.

This attribution rule does not change ordinary single-Issue native E2E or
compatible already-admitted SAY evidence and lifecycle rules.

These checkpoints do not create lane metadata or synthetic receipts. The manifest-declared Human-test checkout is already registered. Prior to the explicit #286 general tool activation checkpoint, only the approved bounded pilot may run. After that checkpoint, normal native Manual E2E is permitted with the same exact-SHA, checkout topology, ownership, Human-executor and cleanup gates in [`CHECKOUTS.md`](./CHECKOUTS.md). The #1373 product repair rerun remains governed by that product Issue; it does not condition the E2E tool's activation.
