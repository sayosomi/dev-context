# nuinuiCAD GitHub Issues — Work and contract policy

This document owns GitHub Issue authoring, current Work contracts, readiness,
completion, and project-specific development mode and review orchestration
for sayosomi/nuinuiCAD. The project entrypoint is
[nuinuiCAD Project Context](./README.md).

## Authority and identity

- **Current Work scope / acceptance / implementation contract:** `sayosomi/nuinuiCAD#N` のGitHub Issue body。
- **Material evidence / decisions / historical checkpoints:** 対応するIssue comments。commentはcurrent body contractの代替ではない。
- **Implementation facts:** latest remote `sayosomi/nuinuiCAD` repositoryとそのnormative source / specifications。
- **Execution / review / merge facts:** GitHub branches、commits、PRs、Actions checks、authoritative merge read-back。
- **Durable engineering / DSL specifications:** 対応するrepository-owned normative Markdown owner。

Historical comments may contain legacy SAY identifiers. Treat them only as historical evidence, not as a current Work identity or launch route. dev-context自身のIssueは [root ISSUES.md](../../ISSUES.md) がownerする。このproject policyへdev-contextのpersistent worktree routingを持ち込まない。

## Development mode and ownership

For nuinuiCAD Work, this project policy controls role and review routing
where shared defaults differ. Task-specific owners retain their substantive
rules; a legacy executor name in a reference does not authorize a different
route. This does not change the self-development lifecycle for the dev-context
repository itself.

- **`Development Mode: CHAT`** is the default when the Human has not set a
  mode. Keep the existing Chat contract and independent review workflow.
  The parent Dot implements and coordinates under the authorized product
  contract; the current, explicitly Human-selected Codex review exception
  remains available only as described in the merge policy below.
- **`Development Mode: DOT_NATIVE`** requires an explicit Human selection
  after the [cutover readiness gate](#native-cutover-readiness-and-pilot).
  The parent Dot owns investigation, UX and contract authoring, re-audit,
  implementation responsibility, PR/CI, review orchestration, protected merge
  and Issue management. Direct implementation is the default; optional
  delegation requires the [separate implementation delegation gate](#optional-native-implementation-delegation).
  Native reviewers own independent blocking review only. Do not delegate work to Chat,
  Codex, Work or Muse, use an ordinary proxy handoff, review your own
  implementation, or buy/reset quota. Dispatch or capability failure does
  not authorize a fallback. Ask the Human for an explicit route decision
  when a genuine exception is needed; do not switch silently.
- Select the mode from current Human-controlled Dot instructions, not a PR,
  an Issue label, a candidate document, tool availability, or a past trial.
  An unset mode defaults to CHAT; invalid or conflicting values, or a
  requested DOT_NATIVE mode without verified readiness, block affected
  route-dependent actions. Report the conflict rather than guessing or
  duplicating in-flight work.

The Human owns actual product/UX/semantic/scope/acceptance decisions,
authorizations and Human Manual E2E in either mode. The selected contract
owner is ChatGPT in CHAT and the parent Dot in DOT_NATIVE. That owner
resolves details that follow uniquely from fresh authorities; return real
decisions to the Human, not mechanical authority checks. Follow the existing
authoring, [decision](./CONTRACT-DECISIONS.md),
[re-audit](./CONTRACT-REAUDIT.md), and concurrent-write rules. A Ready label
or an authored contract is not implementation admission, write authorization,
or a mode change. Recheck current authorization, Issue body, material
comments, dependencies, scope, writable paths, verification, and safe
checkout before implementation. No owner may invent new product or governance
decisions without Human approval.

### Native cutover readiness and pilot

Policy landing is not activation. Both the trusted product review procedure
and this project policy must be merged and independently read back on
authoritative main under the existing trusted review and merge rules. A
candidate rule cannot authorize its own review or merge. Keep CHAT until
the Human explicitly changes it after verified readiness.

With separate explicit Human authorization, run a native pilot after both
policy read-backs on a suitable **unmerged** PR. Use real independent
assignments and exact Base/HEAD. Observe actual launch with history disabled,
independent source and policy retrieval, each reviewer's own authorized
normal PR Conversation post and exact read-back, and the parent's independent
read-back and coverage check. Verify a real fix/delta or equivalent safe
real delta case, plus stale and failed/unconfirmed result handling. Do not
create an artificial product defect, mutate without authorization, launch
Codex/Work as a test, or substitute this pilot for the current required
merge-review route. Record actual capability limits and repeatability,
and available usage measurements only; do not claim unmeasured savings
or stronger isolation than observed. Read-only trials do not prove posting
or delta handling. If a required capability is unproven, readiness is BLOCKED.

Record the readiness checkpoint with actual evidence. Before proposing the
exact replacement of the relevant Dot instruction from CHAT to DOT_NATIVE,
confirm the current instruction and preserve unrelated constraints; never
edit the setting automatically. Only the Human performs the switch. Before
using the new route, reconcile each in-flight contract, review and PR,
including Issue-specific reviewer requirements. Keep active sessions and
still-valid exact-revision evidence, resolve ownership and pending requests
without duplicate dispatch, and do not bulk invalidate or rewrite history.
This change does not remove Discord, external proxies or CI/Human
notifications; cleanup requires separate authorization after proven cutover.

### Optional native implementation delegation

Default to direct parent implementation. After DOT_NATIVE has been separately
activated, the Human may also explicitly activate selective native
implementation delegation, only after the delegation policy is integrated
and read back and its own readiness pilot is complete. Either activation
alone is insufficient for normal delegated implementation. The parent
selects between direct work and eligible native implementation under
[selective native implementation](./IMPLEMENTATION.md#selective-native-implementation),
not by defaulting every task to delegation.

The parent keeps investigation, contract decisions and re-audit, Issue
writes, orchestration, PR/CI, independent review coordination, protected merge
and closure. A native implementer owns only the authorized implementation
and handoff, never its independent blocking review. Native reviewers remain
distinct, start with `fork_turns: none`, retrieve their own authority, and post
and read back their own exact-pair verdicts under the current independent
review policy. Select the number by actual coverage, not by implementation
assignment. Do not replace a missing verdict with the implementer's check or
parent aggregation. The current CI, protected-merge, and Human E2E gates
remain unchanged.

This opt-in is not part of the native review cutover readiness gate above.
It does not alter CHAT, its explicit review exceptions, the formal route
during a pilot, or the dev-context self-development lifecycle. A separately
Human-authorized pilot may test this implementation lane after policy
integration while CHAT remains formal; neither the pilot nor a candidate
rule activates the lane. Record measured results and unresolved capability
in the governing Issue. Keep normal delegation disabled if the required
evidence is incomplete. Only the Human activates the optional lane after
verified readiness; suggest only a targeted change to the current user-edited
instruction, keeping unrelated settings untouched.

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
also applies. [IMPLEMENTATION.md](./IMPLEMENTATION.md) owns the implementation
rules; do not use an agent's model choice to infer authority.

Lower-tier implementation is the default and retains strict Issue-specific
writable paths and owner boundaries. A Human may explicitly authorize an
existing bounded upper-tier causal-repair scope; [IMPLEMENTATION.md](./IMPLEMENTATION.md)
defines the first-owner correction boundary and its stop conditions. Never
infer that authorization from a prompt, self-report, or Issue wording. An
upper-tier choice does not authorize autonomous conformance discovery.

Autonomous conformance discovery and repair requires the exact Issue-body
field **Autonomous conformance discovery and repair: authorized** plus the
settled oracle, closed matrix, owners, numeric exploration ceiling,
verification, guardrails, exclusions, and stop conditions defined in
[IMPLEMENTATION.md](./IMPLEMENTATION.md). No other wording or linked read-only audit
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

起票・contract確定・個別re-audit・implementation / review / CIのcheckpoint・merge前後のE2E待ち・開始・再開・中断・結果・E2Eからのimplementation復帰・completionで、担当者はcurrent stateを判定する。起票時は未確定ならPending、確定済みならReadyとし、必須prerequisiteがない場合はBlocked。merge前はE2Eの実施・保留・環境/setup BLOCKEDの有無にかかわらずcurrent contract state labelを維持し、契約が有効な限りReadyとする。merge後にRequired Human Manual E2Eだけが残る場合はIssueをopenのままcontract labelを外し、Deferredへ変更する。merge後のE2Eの開始・再開・中断・環境/setup BLOCKEDでは、他のacceptanceが残らない限りDeferredを維持する。複数Issueのcampaignでもsource Issueごとのacceptance・evidenceで判定し、campaign全体の進捗から一律に変更しない。product failure candidateはtriageし、confirmed product FAIL等で修正や契約再検討が必要になれば、現行のcontractに応じてReady / Pending / Blockedへ戻す。E2Eの分類・実施時期・保留モード・判定・closureは引き続き[`MANUAL-E2E.md`](./MANUAL-E2E.md)等の現行ownerに従う。

各checkpointの完了前に、freshなIssue body / comments / labelsと関連evidenceを確認し、必要ならbodyと状態labelを同じcheckpointで更新する。古い状態labelは外し、無関係なlabelと履歴を保持する。write後はGitHubから再取得し、意図したstateと状態labelのexactly-one（対象外を除く）を確認する。更新不能・不一致なら未完了として報告し、根拠不十分なReady / Deferredを付けない。完了またはHuman判断による対応不要終了は既存のclose条件と理由に従う。Closed Issueの履歴labelの一括整理は要求しない。

Issue bodyはcurrent meaningだけを持ち、obsoleteなcontract historyは積み重ねない。Close前にlatest remote repository / main、Issue bodyとcomments、[review evidence required by the merge policy](#review-ci-and-protected-merge)、protected CI / verification、必要なHuman Manual E2Eをfreshに再確認する。Required Manual E2Eが残るIssueをcloseしない。

#### GitHub native Issue Dependencies の登録・維持

他Issueの未解決の必須prerequisiteを理由に `contract:blocked` とする場合、current Issue bodyに依存先と必要な成果を具体的に記載し、GitHub native Issue Dependenciesの **Blocked by** を必ず登録する。依存するIssueがBlocked by側、先行Issueがその逆向きのBlocking側となる。登録前に実際の既存関係を確認し、同一関係を重複登録しない。単なる関連・参照・実装順序・将来の条件付きsliceを必須依存に変換しない。独立して開始できるcurrent executable scopeを、後続sliceだけに必要な関係で一律にブロックしない。外部capability等、他Issueではない必須前提でBlockedとなる場合は具体的な理由を本文に明記し、架空の依存先を作らない。

依存先を分割・移管する場合は、旧Issueのcloseを必要な成果のmain統合とみなさない。current contractが必要とする成果の実際の後継ownerを確認し、影響するopen Issueごとに本文とnative dependencyを移管する。必要な後継関係を登録し、置き換えられた旧関係を個別に整理する。解消済み・誤登録の関係もcurrent contractと統合証拠に基づいて個別に判断し、無関係な関係や有効な履歴は保持する。native dependencyのopen/closed表示自体は状態label判定のauthorityではない。必要な修正がmainに統合された後の状態は次節に従い、先行IssueのE2E保留だけを一律の実装ゲートにしない。

起票、依存変更、分割・移管、状態更新の同一checkpointで、最新のIssue body / material comments、関連Issue / PR、authoritative main、native dependencyを照合し、必要な本文・関係・exactly-one state labelを整合させる。既存のfreshness / concurrent-write guardと権限を維持する。変更後はGitHubから本文、依存関係の向きと対象、状態labelを再取得して確認する。先行Issueのprotected merge / authoritative main read-back、E2E結果、failure triage、prerequisite resolutionでは、そのnative Blocking関係とcurrent Issue bodyを使って影響先を特定し、次節の個別再監査を行う。

使用中のconnectorがnative dependencyの取得・更新に対応していない場合は、対象Issueと依存先を明示したGitHub CLI / REST API操作をHumanに提示し、実行結果とGitHub read-backを求める。操作不能・未実行・未確認・不一致の場合は該当関係とcheckpointの未完了を記録する。コマンドの提示や本文の記載だけを登録済み・検証済みと扱わない。依存関係を確認できないことから根拠なくReadyへ変更したり、既存の実装開始・review・CI・merge gateを緩和したりしない。

#### 必須依存先の状態判定

依存待ちのIssueは、先行Issueのopen/closedや状態labelではなく、current contractが必要とする修正のauthoritative mainへの統合状況と残る必須前提で判定する。

- 必須依存先の修正が未統合なら `contract:blocked`。複数の必須依存先のうち1件でも必要な修正が未統合ならBlockedを優先する。自Issueの単なる実装順番待ちとは区別する。
- 全必須修正が統合済みで、依存先の必要なHuman E2E、契約再監査または判断が残る場合は `contract:pending`。先行Issueがopenまたは`e2e:deferred`であることだけをBlockedの理由にしない。ただし別の必須prerequisiteやexternal capabilityが利用不能なら既存のBlocked規則を適用する。
- 依存先のHuman E2E完了が実装前提でなく、その他の必須前提・contract・verification routeが確定していれば、fresh re-auditによりBlockedから直接Readyへ移行してよい。先行IssueのE2Eを一律の実装ゲートにしない。
- 依存先のconfirmed product FAIL等によって必須の追加修正が必要になり、まだ統合されていない場合はBlockedへ戻す。未解決のproduct failure candidateは既存のtriageとsafety規則に従い、未検証のReadyを付けない。
- 自Issue自身の実装・独立review・CI・mergeが完了し、残るacceptanceがRequired Human Manual E2Eのみなら`e2e:deferred`。依存先のE2E待ちとは区別する。

依存先のmerge、E2E結果、failure triage、またはprerequisite resolutionのcheckpointでは、影響を受けるopen Issueを特定して個別に再監査する。実際のPR merge、authoritative main、current Issue body / material commentsとacceptance evidenceをfreshに確認し、依存条件と状態labelを同じcheckpointで整合させる。変更後のread-backとexactly-one state labelの確認は上記の既存規則に従う。根拠不足や更新不能は未完了として報告し、Issueを機械的に一括relabelしない。

## PR relationship and merge policy

An implementation PR explicitly references its product Issue:

    Refs #N

Use Refs #N while post-merge verification, Human E2E, or other acceptance
remains. Use Closes #N only when merging the PR and already completed required
verification satisfy the Issue's full acceptance. Do not close an Issue only
because its PR merged.

### Sequential implementation slices

**Implementation Slice (work unit).** A slice is a bounded unit of
implementation, applicable scoped local verification, and commit/push. Stack
approved slices for the same Work on one topic branch and one Draft PR. Open
the Draft targeting `main` at the first reviewable checkpoint with a real
pushed diff, not before. Keep focused tests, diff checks, and explicit
local-only verification at the applicable slices. A file, owner, assignee,
session, or commit boundary does not by itself require an independent review.

**Blocking Review Boundary (pause for independent judgment).** By default,
review the integrated pushed HEAD where the coherent behavior can be checked
end to end. Pause earlier only if the independent result determines the next
design or whether the next slice may start, or is needed to continue safely.
In the Issue body record why that boundary is needed, the question and scope
to review, what already-authorized work a PASS allows to continue, and when
a FAIL requires stopping. Keep all existing scope, oracle, authority,
conflict, and safety stop conditions. A PASS does not approve new scope or
writable paths. Reviewers may divide their investigation, but the verdict must
cover the full review target at the exact pushed HEAD.

Request and record each applicable independent review in the same PR
conversation: exact pushed HEAD, PASS or FAIL, and blocking findings count and
details. If the approved contract explicitly requires a pre-PR checkpoint,
preserve that exception and use the Issue as the review record; proactively
check it for the exact verdict. A checkpoint PASS does not pass a later HEAD.
Apply the independent review rules below, including their activation and
evidence requirements.

**Integration Boundary (protected merge).** Normally integrate only the final
coherent state of the same PR. Integrate earlier only if the next work
actually depends on merged `main` and the earlier change is demonstrably safe
to integrate independently. Record the dependency, the reason for the
boundary, and its evidence in the Issue. Apply the normal integration gates
to any permitted intermediate merge.

Do not wait on automatic CI between slices, substitute it for required final
CI, or ignore known failures. At the final coherent boundary, use the same PR
and mark it ready for review as applicable. Before the ordinary protected
merge, satisfy independent blocking review for the final HEAD under the rules
below, applicable local verification, and required CI. The final review
covers the whole applicable contract, including non-goals, ownership and
architecture, independent oracles, regressions and production paths; resolve
blocking findings before integration. After merge, read back authoritative
`main` and record the merge and remaining acceptance. Use `Closes #N` only
when full acceptance is satisfied; use `Refs #N` otherwise. Existing Human
Manual E2E and Issue closure requirements remain in force.

### Review, CI, and protected merge

A Human instruction to begin or continue the Work authorizes the ordinary safe
implementation, PR, protected merge, and completion path. It does not authorize
a new product decision, destructive recovery, or bypass of required review or
verification.

Select the authorized route in [Development mode and ownership](#development-mode-and-ownership).
In CHAT, Chat is the default independent reviewer and follows the latest
project README loading rules; CI and review may run in parallel. Only when
the Human explicitly selects Codex for CHAT review, wait for every required
CI check to succeed on the final current HEAD before initial or repeat
review, then send the request directly to the existing cloud review session.
Use the repository-local [independent review skill](https://github.com/sayosomi/nuinuiCAD/blob/main/.agents/skills/nuinuicad-independent-review/SKILL.md)
from a trusted revision in the approved scope, and apply the existing
[in-flight Chat rules](#in-flight-chat-independent-review-and-dot-coordination)
when applicable. In DOT_NATIVE use the orchestration below. All routes retain
the product Verification gates and reviewer-written records. The implementation
owner is not the independent reviewer.

Before merge:

- Complete the local verification required by current product AGENTS.md and the
  authorized Issue. The split policy takes effect only when the product and
  dev-context policy changes have merged and been verified on authoritative
  main, and [dev-context #356](https://github.com/sayosomi/dev-context/issues/356)
  records its explicit activation checkpoint. Neither this policy change nor
  the product policy merge alone activates it. Until then keep all existing
  local obligations; afterward keep explicit, local-only, and unproven gates
  under their existing contracts.
- Verify collective independent PASS for the exact live Base and pushed PR
  HEAD, with actual reviewer records and full applicable coverage, or the
  active, limited exception below. A single reviewer can establish this
  coverage. A later commit requires applicable verification and fresh
  exact-pair review unless the limited exception is proven and recorded.
- Freshly verify the current Issue, PR head, base, authoritative main,
  mergeability, repository protection, and required CI evidence. Review (or the
  active documented exception) and tests must apply to the exact pushed
  revision and relevant base. If base drift invalidates reviewed or tested
  evidence, re-audit and obtain the
  required fresh proof.
- At handoff, identify required coverage from the Issue and product AGENTS.md,
  including gaps in automatic CI selection. CI must run on the PR targeting
  `main`; a topic push is not evidence. For uncovered supported gates, specify
  the smallest necessary non-empty subset of `full-node`, `parity`, and `rust`
  in the exact PR HEAD Git trailer `CI-Verification:`. The trailer adds to
  automatic selection; absence does not waive a required gate. Recheck the
  coverage and trailer on every new HEAD. Do not force-push, touch unrelated
  files, or add speculative empty commits to obtain coverage.
- Verify the actual pull-request workflow run and attempt against the current
  pushed PR HEAD and event Base. Match that pair to the classifier's head/base
  and tested synthetic merge commit; verify its ordered parents and current
  PR merge ref, and the automatic, requested, and effective flags against the
  independent coverage requirements. The current pushed HEAD and tested merge
  commit are distinct identities. Separately verify the actual review of the
  current pushed HEAD or the active, recorded omission linked to the last
  actually reviewed Base and HEAD. Neither the old reviewed HEAD nor its CI
  can substitute for the current pair. A rerun or drift requires fresh
  applicable evidence when prior proof no longer applies.
- Confirm each required check and individual CI step ran and succeeded for
  that revision. Step selection, self-reported results, or aggregate green
  alone are not execution evidence. Required skips, missing or unknown
  evidence, mismatched heads/bases/tested refs, ambiguous attempts, failure,
  cancellation, or pending work block merge. Distinguish intentional skips
  of inapplicable gates. Correct insufficient coverage through normal
  authorized correction, applicable verification, and re-review; do not
  blindly retry or bypass protection.
- Block merge for any unresolved product failure candidate or confirmed
  product FAIL. Triage actual-host evidence, correct the product as needed,
  and obtain the applicable fresh verification and independent review before
  merging. Do not treat a product failure as mere deferral or setup BLOCKED.
- Required Human E2E that is wholly or partly unexecuted, deferred, or blocked
  solely by environment/setup does not itself block merge if every other
  required merge gate passes and no unresolved product failure candidate or
  confirmed product FAIL remains.
- Use the ordinary protected merge. Do not bypass branch protection and do
  not create or rely on a CI-pending auto-merge reservation.

If required CI is still pending, do not merge. Human E2E may proceed in
parallel under the [Manual E2E eligibility and mode rules](./MANUAL-E2E.md#execution-eligibility-and-modes).
Honor session-level and individual deferral without waiting for E2E or
repeatedly asking the Human to confirm deferral. Notifications are evidence
only; they never authorize automatic resume, rerun, repair, merge, or Issue
updates. After a merge, read back authoritative main, the PR and merge
commit, remaining acceptance, and Human E2E status. Re-audit the validity of
any prior E2E results against the integrated revision under
[MANUAL-E2E.md](./MANUAL-E2E.md#implementation-backed-reverse-map-re-audit).
Required E2E remains Human-only and mandatory for Issue closure, not a
blanket merge gate. Host setup or CI success is not an E2E PASS.

A deferred Human E2E is not unfinished implementation and does not by itself
prevent a later implementation. Preserve an actual live conflicting operation
and stop when it affects the requested work. Existing metadata alone is not a
general implementation gate. Same-Task continuation uses its existing branch
and preserves authorized changes under the shared Git safety rules.

#### Native independent review orchestration

1. **Prepare one pinned review.** Finish the authorized coherent slices and
   self-check the contract, tests and actual paths. Use the final coherent
   HEAD by default and retain any required earlier blocking boundary. Pin
   the repository, canonical Issue and material decisions, PR or approved
   pre-PR checkpoint, and full Base/HEAD. List stable packet IDs, changed
   paths/hunks, contract and acceptance coverage, owner/interface checks,
   verification and non-goals. The manifest is a navigation index, not
   evidence. CI may run in parallel; avoid avoidable changes to the
   candidate while review is in flight.
2. **Dispatch genuinely independent work.** Choose the fewest reviewers that
   can cover the actual work. Usually the implementation/contract and
   test/verification scopes are distinct; one is valid only when dispatch
   is supported and covers everything, and more only for a substantive
   decomposition. Do not invent tasks to satisfy a dispatch constraint.
   Give every changed hunk, acceptance boundary and cross-packet interface
   an accountable reviewer; overlap does not fill a gap. Record each
   actual native launch and actual `fork_turns: none`. Give reviewers only
   their task, authoritative references, exact pair and scope, and prior
   independent evidence pointers for a delta. No inherited implementation
   conversation, reasoning or conclusions, and no peer verdict exchange
   during review. Shared tool access is not sandbox isolation. If required
   dispatch or coverage is not possible, report BLOCKED without fallback.
3. **Require independent evidence and publication.** Each reviewer retrieves
   current Context, canonical Issue/material decisions and trusted product
   skill independently, and inspects actual pinned code/diff and independent
   oracles. Each independently refreshes the pair and posts and reads back
   their own authorized exact-pair verdict/status under the product procedure,
   normally in PR Conversation. Preserve the expressly approved pre-PR
   Issue route when applicable. The reviewer cannot implement, change
   contracts, labels or PR status, run CI, merge, perform Human E2E, or
   delegate. Failed posting/read-back is not completion, and the parent
   cannot post a substitute.
4. **Aggregate verified records, not assertions.** The parent reads the
   actual records, verifies their read-back and scope, pair, all required
   PASS results and zero unresolved blockers. Missing, unconfirmed, stale,
   incomplete, unknown or conflicting evidence blocks integration. A FAIL
   also blocks: retain all findings, fix only authorized scope, obtain
   applicable fresh verification and request exact-pair review. Never
   suppress or edit independent findings. Recheck live pair and material
   contract. On drift, OUTDATED, failed dispatch or posting, reconcile
   existing state before stopping or retrying safely; no concurrent
   duplicate requests for the same scope.
5. **Re-establish coverage after a correction.** Use the actual prior
   independent records and coverage, cumulative changes since their
   reviewed HEAD, all prior blockers and directly affected paths and
   interfaces. Repartition when helpful without losing coverage. Confirm
   earlier evidence only through independent review of its applicability.
   Widen or use a full current review when Base, contract, owner, impact,
   evidence or prior coverage invalidates the delta proof. Do not call an
   old verdict current. Preserve only the already activated narrow
   omission below; never omit the first review or waive CI. Follow the full
   protected merge, Human E2E and authoritative main read-back gates above.

#### In-flight Chat independent review and Dot coordination

This procedure applies only to Chat independent review. It does not change
the explicitly selected Codex route or the trusted pinned-review skill's
OUTDATED handling.

Chat verifies the current PR Base and HEAD at review start and pins the
inspected evidence to those full commit SHAs. Immediately before posting a
verdict, refresh the PR Base and HEAD and material contract decisions.

- If only HEAD has changed before posting, do not post the superseded
  pair's verdict. Continue in the same Chat: retrieve the current pair,
  inspect all additional changes and directly affected paths, revisit prior
  findings, and establish that the earlier inspection still applies.
  If delta completeness, ancestry, contract consistency, or prior coverage
  cannot be established, perform a full review of the current pair.
- If Base has changed, perform a full review of the current Base/HEAD pair,
  not just a HEAD delta. Reassess material contract changes and widen to a
  full review whenever the earlier evidence is invalidated.
- Repeat the review and immediately-before-posting freshness check until
  the inspected pair and current PR pair match. If required evidence or
  independent judgment cannot be established, report the specific BLOCKED
  status instead of guessing PASS or FAIL.

Post one normal PR conversation verdict for the actually reviewed pair,
recording full Base and HEAD SHAs, PASS/FAIL, blocking count, and blocking
findings as applicable. Read back the posted record. A change after the
final freshness check, including during posting, makes that record
historical rather than current; if drift is observed, identify the stale
record explicitly. Never transfer its verdict to another pair.

While a Chat review request is outstanding, Dot does not send a second
request for the same PR because its Base or HEAD changes. The existing Chat
owns the in-flight review. A terminal BLOCKED result, posting failure,
unconfirmed result, or unavailable session requires explicit reconciliation
of its status and recovery; do not assume a verdict or blindly duplicate
a still-live request.

After a result has been posted, Dot refreshes the PR Base and HEAD and
compares them with the actual review record before relying on it. A later
HEAD change is evaluated under the current exact-HEAD review requirement
and the active, limited omission policy below; a later Base change requires
a new independent review of the full current pair. An outstanding review
is not an omission, and a prior PASS is not an actual review of a later
HEAD. Do not merge without the existing independent review, verification,
CI, freshness, and protected merge gates.

#### Limited independent re-review omission

The [product Verification policy](https://github.com/sayosomi/nuinuiCAD/blob/main/docs/development/VERIFICATION.md#independent-review)
defines the product-side guard. Until both corresponding policy changes are
merged and read back on their authoritative main branches and the explicit
[activation checkpoint](https://github.com/sayosomi/dev-context/issues/381)
is verified, keep actual independent review on the exact HEAD. This policy
PR itself uses actual exact-HEAD independent review; it cannot use the
exception it introduces.

Never omit the first independent review. After activation, omission is
available only when the last **actual** independent review established
collective PASS, no findings remain unresolved, the PR Base matches that reviewed Base, and
the cumulative changes from that actually reviewed HEAD to the current
pushed HEAD consist solely of one of these cases:

1. Identical contents of all tracked files, with only an additive
   `CI-Verification:` request for required CI. No CI configuration or condition
   changes.
2. Only explanatory comments or prose typo/presentation corrections that the
   diff proves have no effect on specification, execution, or verification.

Do not reset the comparison to an intermediate omitted HEAD. Review the
current exact HEAD if Base, behavior, specification, dependencies, test
verdicts or detection power, CI configuration or conditions change, or if
the effect or evidence is unclear. Use the existing delta or full review
procedure when re-review is required.

Record the prior actual independent PASS's Base/HEAD and review record, the
current pushed HEAD, and the inspected cumulative-diff rationale in the PR.
Do not present an earlier PASS as an actual PASS of the current HEAD.
Current-HEAD required CI, local verification, freshness, ordinary protected
merge and existing Human E2E eligibility, judgment and closure requirements
are unchanged. An omission never substitutes for actual exact-HEAD review
when [Human Manual E2E](./MANUAL-E2E.md) requires that evidence.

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
Issue's scope and dependencies, required verification, concluded or explicitly
paused prior work with no active conflict, a clean Task checkout, and a fresh
origin/main. Follow [IMPLEMENTATION.md](./IMPLEMENTATION.md)
and [shared Git workflow](../../shared/GIT-WORKFLOW.md) for safe branch use.
Do not require Human LOCAL CHECK PASS.
Preserve work and stop if the current state is unsafe or conflicting; do not
repair it by reset, stash, force, or deletion.

## Existing GitHub history

既存GitHub Issue / commentのhistoryとidentityは変更せず、bulk rewriteやdeleteをしない。過去のIssue bodyやlabelをcurrent contractとして使う前に、対象Issueをindividualにre-auditしてlatest repositoryとnormative specificationに照合する。historyをcurrent contractに見せるため機械的に本文やlabelを書き換えない。

## Maintenance boundary

This document owns nuinuiCAD Issue authoring, current contracts, readiness,
freshness, PR relationships, review, CI, merge, completion, and history
preservation. Ordinary implementation policy is in [IMPLEMENTATION.md](./IMPLEMENTATION.md)
and Git mechanics in the [shared Git workflow](../../shared/GIT-WORKFLOW.md).
Human Manual E2E judgment and Issue evidence remain in [MANUAL-E2E.md](./MANUAL-E2E.md)
and the product-owned [nuinuiCAD E2E skill](https://github.com/sayosomi/nuinuiCAD/blob/main/.agents/skills/nuinuicad-e2e/SKILL.md).
This document does not store per-Task branch, SHA, or progress records.

## Human Manual E2E issue evidence

The current product Issue body defines Manual E2E scope, Required or Not
Required status, tested SHA, per-unit oracle, and remaining acceptance. Execution eligibility follows [MANUAL-E2E.md](./MANUAL-E2E.md#execution-eligibility-and-modes); PR creation, CI success, and merge are not start gates, and legacy post-merge-only timing wording is reconciled under that owner. Issue
comments retain execution decisions and actual-host evidence. The Human alone
operates and judges the GUI. Follow [MANUAL-E2E.md](./MANUAL-E2E.md) for
judgment and result handling, and the repository-local [nuinuiCAD E2E skill](https://github.com/sayosomi/nuinuiCAD/blob/main/.agents/skills/nuinuicad-e2e/SKILL.md)
for dogfood build and isolated host setup. Setup readiness, build success, or
host launch is never a product PASS.

### Plan, tested build, and per-unit result

At Issue authoring, implementation verification / independent review, and pre-execution re-audit (including existing `e2e:deferred` Issues), apply the [Manual E2E selection and action-minimization policy](./MANUAL-E2E.md#required-acceptance-and-per-unit-plan). Record the evidence-backed verification route of reclassified units in the current Issue contract and the rationale/evidence in comments. A remaining automation gap is not Human PASS or completed acceptance. If no Required Human Manual E2E remains after an individual re-audit, close only after all other completion requirements and replacement verification evidence are satisfied; reconcile the Issue body and state label under the existing state rules. Do not mass-reclassify or close deferred Issues without individual evidence.

Before execution, keep a current Issue plan with each required unit's ID,
fixture and initial state, action, expected observable result, evidence
needed, and `Judgment: Objective | Human`. Map compatible units to the same action sequence within the Issue, and record why any repeated action or separate setup is necessary under [the Manual E2E plan policy](./MANUAL-E2E.md#minimize-human-actions-within-an-issue). Preserve separate per-unit observations and verdicts even when the action is shared. Confirm the exact tested 40-digit
SHA and map affected acceptance to the current production path under
[MANUAL-E2E.md](./MANUAL-E2E.md#implementation-backed-reverse-map-re-audit).
Use the product skill's exact-SHA launcher and external fixture procedure;
do not fall back to an older snapshot or a retired dev-context helper route.

For each unit, record the actual Human observation as `PASS`, `FAIL`,
`BLOCKED`, or `unexecuted`, plus the tested SHA, snapshot identity, fixture,
action, expected and observed result, and evidence pointer. Keep setup or
environment failure distinct from product failure. A changed tested SHA
requires the affected-owner, dependency, production-path, and oracle
comparison defined in [MANUAL-E2E.md](./MANUAL-E2E.md#implementation-backed-reverse-map-re-audit).
Preserve the original tested SHA and evidence for each retained result and
record why it remains valid; rerun affected or uncertain units. Do not
replace per-unit results with an aggregate result or invalidate all results
solely because the SHA changed.

### Multi-Issue campaign attribution

A campaign Issue may coordinate a shared tested snapshot and Human test
window for units belonging to several source Issues. Keep an explicit mapping
from each campaign unit to its source Issue and acceptance-unit ID. Each source
Issue retains its own verdict or a direct link to stable evidence containing
that verdict. For each mapped result, preserve the campaign Issue URL, tested
SHA and snapshot identity, unit IDs, fixture and initial state, action,
expected and observed result, judgment, verdict, evidence pointer, and the
applicable E2E Stabilization Key/history.

Campaign success never implies a source-Issue PASS, and one source unit's
result never supplies another's. Shared evidence is reusable only when it
proves every attributed observation. Human stop/pause instructions take
priority; preserve collected evidence and mark unfinished units unexecuted.
Before closing any Issue, verify its own required review, CI, merge, acceptance,
and Human Manual E2E result. If an isolated profile's use or cleanup state is
unclear, leave it in place and report the uncertainty.
