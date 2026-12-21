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

<a id="development-mode-and-ownership"></a>

## Assignment and decision authority

Work follows the currently authorized execution and independent review
assignments. This Context defines executor-neutral requirements, not executor
selection or agent-specific operating settings. Keep agent-specific modes,
delegation settings, launch parameters, environment preferences, usage limits,
and autonomous progression in the controlling external instructions rather
than duplicating them here. Loading Context, tool discovery, a Ready label,
or past trials do not authorize a new assignment or fallback. Reconcile live
or uncertain assignments before proceeding; no duplicate execution.

The Human owns product, UX, semantic, scope and acceptance choices,
authorizations and Manual E2E. The assigned contract owner resolves what
follows uniquely from fresh authority and returns only real decisions to the
Human. Follow [contract decisions](./CONTRACT-DECISIONS.md),
[re-audit](./CONTRACT-REAUDIT.md) and concurrent-write rules. Before
implementation, confirm authorization, Issue body and material comments,
dependencies, semantic scope and explicit restrictions, verification and safe
checkout. Ready alone is not permission to start or to broaden scope.

### Individual or campaign start authorization

Use explicit current Human authorization for the individual Work or for a
bounded ongoing autonomous campaign that covers it. Campaign authorization in
the controlling external instructions can cover eligible current and future
Ready Issues; confirm that it still applies within its declared executor,
scope, duration, and restrictions. For an eligible Ready Issue with fresh,
safe admission and exclusive ownership, that authorization is sufficient:
do not request another routine individual start instruction. A Ready label,
Context loading, authorship, review authority, an earlier trial, or an
inferred campaign is not start authorization. Do not use a revoked, expired,
or out-of-scope campaign.

Honor real Issue-specific holds, unresolved Human decisions or prerequisites,
restricted or unapproved later slices, and genuine safety/access or ownership
conflicts. A limited Ready investigation/test slice is not authority for
later product edits. Stop and record the specific blocker for that Issue;
consider other independently eligible Work only if the same controlling
authorization and safe ownership permit it. No duplicate execution,
automatic reassignment, fallback, or changes to review, verification,
integration, Manual E2E or completion gates.

<a id="native-cutover-readiness-and-pilot"></a>

<a id="evidence-before-changing-an-execution-route"></a>

### Evidence and assignment changes

A proposed policy cannot authorize its own integration or activation. Follow
trusted current authority, including explicit Human approval for a material
change to the authorized assignment policy. Verify actual Task-specific
capabilities and access; do not infer capability or authority from a
historical trial, a simulation, or a tool name. Preserve existing assignments
and still-valid independent evidence; reconcile Issue-specific requirements
before replacing an assignment. Do not change settings or infer a fallback.
Within an already authorized assignment policy, do not impose a separate
agent-specific pilot or activation gate. Preserve historical trial and
activation records, distinguishing observed, simulated and untested cases.

<a id="optional-native-implementation-delegation"></a>

### Authorization to hand off implementation

An implementation handoff must fall within the current authorized assignment
and delegation policy. No additional per-handoff Human approval or
agent-specific pilot is required within that authority. Review authority alone
is not implementation authority. Verify actual Task-specific capability,
access and exclusive ownership under [safe implementation handoff](./IMPLEMENTATION.md#selective-native-implementation);
stop if these cannot be established.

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

開始条件は[既存の開始承認規則](#individual-or-campaign-start-authorization)へ
routeし、既にその権限で開始できる場合に別のHuman開始指示を求める定型文を
追加しない。実際の個別保留・承認境界は具体的に記録する。既存Issueは、承認済み
contract ownerがmaterially affectedなopen Issueだけを個別に再監査する。
本文・material comments・関連PR/assignment・依存・最新mainを照合し、重複
開始条件だけを修正してIssueごとの判定とread-backを残す。曖昧な制限、既存
履歴、acceptance、後続slice、状態labelを一括で変更しない。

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

A product implementation Issue defines a bounded semantic mission, the
approved specification or behavior change, observable acceptance, an
independent oracle, relevant producing owners and interfaces, required
verification, behavior to preserve, exclusions, and safety limits. The current
product [AGENTS.md](https://github.com/sayosomi/nuinuiCAD/blob/main/AGENTS.md)
also applies. [IMPLEMENTATION.md](./IMPLEMENTATION.md) owns the implementation
rules and stop conditions.

Anticipated files and symbols are guidance, not an exhaustive mutation
allowlist. Specify a hard path restriction only where the Issue needs one.
Authority follows the approved mission and responsibilities, not the
implementer's model, tier, or the number of affected files. Necessary
implementation and verification follow-through within the approved mission
does not require per-file approval or a new Issue. Apply the generation,
type-check, newly discovered failure classification, and prior Issue-recording
rules in [IMPLEMENTATION.md](./IMPLEMENTATION.md#implementation-responsibility-and-bounded-causal-repair).
This does not authorize new semantics, new responsibilities, or autonomous
conformance discovery. Existing explicit restrictions remain binding until
reconciled by the [authorized contract owner](#development-mode-and-ownership)
under [contract decisions](./CONTRACT-DECISIONS.md) and
[re-audit](./CONTRACT-REAUDIT.md).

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

- `contract:pending`: 一度もReadyになっておらず、investigation、contract、acceptance、またはHumanが決めるべき選択が未完了。
- `contract:ready`: 通常はcurrent authority、scope、dependencies、verification routeを確認済みで、implementation前のfresh re-auditが可能。一度ReadyになったWorkの判断待ちなどでは、下記の規則で現在のlabelもReadyとし、該当範囲を明示的に保留する。label自体は実装許可ではない。
- `contract:blocked`: 必須prerequisiteまたはexternal capabilityがなく、executable contractを確定できない。単なる実装待ちはblockedではない。
- `e2e:deferred`: 必要な実装・独立review・CI・mergeが完了し、残るacceptanceがRequired Human Manual E2Eのみの状態。実施待ち、実施中、再開、途中停止、環境・実行上のBLOCKED、および必要なE2E closure checkpoint待ちを含む。追加実装や未確定contractが残る場合は付けない。このlabelはE2Eの実行中か否か、PASS/FAIL/BLOCKEDの判定、close許可を表さない。

| 状態label | GitHub color |
| --- | --- |
| `contract:pending` | `FED7AA` |
| `contract:ready` | `99F6E4` |
| `contract:blocked` | `FBCFE8` |
| `e2e:deferred` | `CBD5E1` |

状態labelは上記の色に統一し、既存の`type:` labelの色は変更しない。

起票・contract確定・個別re-audit・implementation / review / CIのcheckpoint・merge前後のE2E待ち・開始・再開・中断・結果・E2Eからのimplementation復帰・completionで、担当者はcurrent stateを判定する。起票時は未確定ならPending、確定済みならReadyとし、必須prerequisiteがない場合はBlocked。merge前はE2Eの実施・保留・環境/setup BLOCKEDの有無にかかわらずcurrent contract state labelを維持し、契約が有効な限りReadyとする。merge後にRequired Human Manual E2Eだけが残る場合はIssueをopenのままcontract labelを外し、Deferredへ変更する。merge後のE2Eの開始・再開・中断・環境/setup BLOCKEDでは、他のacceptanceが残らない限りDeferredを維持する。複数Issueのcampaignでもsource Issueごとのacceptance・evidenceで判定し、campaign全体の進捗から一律に変更しない。product failure candidateはtriageし、confirmed product FAIL等で修正や契約再検討が必要になれば、下記のReady後の規則に従い、必要な実装・調査を再開する。E2Eの分類・実施時期・保留モード・判定・closureは引き続き[`MANUAL-E2E.md`](./MANUAL-E2E.md)等の現行ownerに従う。

**Ready後の規則。** 一度ReadyになったIssueをPendingに戻さない。承認済み受入の不具合やreview / CI失敗は同じIssueで是正し、元の受入・制限・必須検証を弱めない。未決の実質的な判断で進めない場合は、該当範囲を止め、理由・判断先・再開条件をIssueに記録する。必須prerequisiteまたはexternal capabilityが欠ける場合は既存のBlocked規則を適用する。一度Readyになったopen Workは、必須の実行前提が欠けるBlocked、または残る受入がRequired Human Manual E2EだけのDeferredに該当しない限り、現在のlabelを `contract:ready` とする。判断待ちはそのlabelで該当範囲の保留を明記し、判断が解決しfresh re-auditで既存の実装開始条件を満たすまで、保留範囲を実装しない。Blockedの前提が解消された場合も、別の必須前提が欠けず、Required Human Manual E2Eだけの状態でもなければReadyへ戻す。独立した判断が残るならReadyのままその範囲を保留する。Deferredから製品対応が必要になった場合も同じ規則で判定する。現行の必須受入が未達ならDoneにしない。独立した別原因・別の成果は、関連リンクと本当に必須の依存を持つ別Issueへ分ける。元の受入を黙って外さず、元の受入がすべて完了したら別件だけを理由に保留せずDoneにする。

各checkpointの完了前に、freshなIssue body / comments / labelsと関連evidenceを確認し、必要ならbodyと状態labelを同じcheckpointで更新する。古い状態labelは外し、無関係なlabelと履歴を保持する。write後はGitHubから再取得し、意図したstateと状態labelのexactly-one（対象外を除く）を確認する。更新不能・不一致なら未完了として報告し、根拠不十分なReady / Deferredを付けない。完了またはHuman判断による対応不要終了は既存のclose条件と理由に従う。Closed Issueの履歴labelの一括整理は要求しない。

Issue bodyはcurrent meaningだけを持ち、obsoleteなcontract historyは積み重ねない。Close前にlatest remote repository / main、Issue bodyとcomments、[review evidence required by the merge policy](#review-ci-and-protected-merge)、protected CI / verification、必要なHuman Manual E2Eをfreshに再確認する。Required Manual E2Eが残るIssueをcloseしない。

#### Review and CI repairs in the same PR

現在のPRのレビュー・CIを通すために直す必要がある失敗は、原因を切り分けたうえで、同じIssue・同じPRで是正する。既存テストのフレーキーな挙動やテストハーネスの欠陥に原因があっても、その失敗を理由に別Issue・別PRを作ったり、先行マージを要求したりしない。原因・再現・検証は同じPRに記録し、既存の合格条件や必須検証を緩めない。今回のPRのレビュー・CIを解決する作業とは独立して、別の製品挙動や別の成果を直す必要が確認された場合だけ、元の受入を外さず、関連リンク付きの別Issueにする。

#### GitHub native Issue Dependencies の登録・維持

他Issueの未解決の必須prerequisiteを理由に `contract:blocked` とする場合、current Issue bodyに依存先と必要な成果を具体的に記載し、GitHub native Issue Dependenciesの **Blocked by** を必ず登録する。依存するIssueがBlocked by側、先行Issueがその逆向きのBlocking側となる。登録前に実際の既存関係を確認し、同一関係を重複登録しない。単なる関連・参照・実装順序・将来の条件付きsliceを必須依存に変換しない。独立して開始できるcurrent executable scopeを、後続sliceだけに必要な関係で一律にブロックしない。外部capability等、他Issueではない必須前提でBlockedとなる場合は具体的な理由を本文に明記し、架空の依存先を作らない。

依存先を分割・移管する場合は、旧Issueのcloseを必要な成果のmain統合とみなさない。current contractが必要とする成果の実際の後継ownerを確認し、影響するopen Issueごとに本文とnative dependencyを移管する。必要な後継関係を登録し、置き換えられた旧関係を個別に整理する。解消済み・誤登録の関係もcurrent contractと統合証拠に基づいて個別に判断し、無関係な関係や有効な履歴は保持する。native dependencyのopen/closed表示自体は状態label判定のauthorityではない。必要な修正がmainに統合された後の状態は次節に従い、先行IssueのE2E保留だけを一律の実装ゲートにしない。

起票、依存変更、分割・移管、状態更新の同一checkpointで、最新のIssue body / material comments、関連Issue / PR、authoritative main、native dependencyを照合し、必要な本文・関係・exactly-one state labelを整合させる。既存のfreshness / concurrent-write guardと権限を維持する。変更後はGitHubから本文、依存関係の向きと対象、状態labelを再取得して確認する。先行Issueのprotected merge / authoritative main read-back、E2E結果、failure triage、prerequisite resolutionでは、そのnative Blocking関係とcurrent Issue bodyを使って影響先を特定し、次節の個別再監査を行う。

native dependencyの取得・更新は、操作をサポートするconnectorを優先する。connectorに必要な機能がない場合は、既に認証され、対象repositoryで必要な権限と現在の作業承認を持つ担当Dotが、標準のGitHub CLI / REST APIで取得・更新してよい。操作前に対象repository、依存するIssueと先行Issueそれぞれの一意なID、Blocked byの向き、current contract上の必須性と既存関係、追加・削除の承認範囲を照合し、操作後はGitHubで関係・向き・本文・状態labelを再取得して確認する。認証・権限が不明、操作が拒否・失敗、read-backが不能・不一致の場合は別のcredentialや経路で拒否を迂回せず停止し、該当関係とcheckpointの未完了を記録する。必要な場合だけ、対象Issueと依存先を明示したCLI / REST API操作をHumanに提示し、実行結果とGitHub read-backを求める。コマンドの提示や本文の記載だけを登録済み・検証済みと扱わず、未確認を根拠にReadyへ変更したり、既存の実装開始・review・CI・merge gateを緩和したりしない。

#### 必須依存先の状態判定

依存待ちのIssueは、先行Issueのopen/closedや状態labelではなく、current contractが必要とする修正のauthoritative mainへの統合状況と残る必須前提で判定する。

- 必須依存先の修正が未統合なら `contract:blocked`。複数の必須依存先のうち1件でも必要な修正が未統合ならBlockedを優先する。自Issueの単なる実装順番待ちとは区別する。
- 全必須修正が統合済みで、依存先の必要なHuman E2E、契約再監査または判断が残る場合は、未Readyなら `contract:pending`、既Readyなら上記のReady後の規則に従って該当作業を保留する。先行Issueがopenまたは`e2e:deferred`であることだけをBlockedの理由にしない。ただし別の必須prerequisiteやexternal capabilityが利用不能なら既存のBlocked規則を適用する。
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

**Executable contract (authorization unit).** Prefer one contract for the
whole bounded Work, or the largest genuinely settled acceptance cluster.
Before Ready, group practical cases that share a causal mechanism, semantic
owner, and independent acceptance oracle. This is one Work, not one Issue
per witness. Local implementation and verification may be sliced; stack
them on one Draft PR and run independent review and required CI on the final
coherent candidate before protected merge. This does not waive any required
check, Human E2E, safety stop, or the existing intermediate integration exception.
Use the [conditional authorization rule](./CONTRACT-DECISIONS.md#conditional-authorization-within-a-settled-contract)
to cover a bounded investigation, implementation, and verification when
they can be authorized together. The Issue body identifies which paths are
currently executable, which later steps are already conditionally authorized,
and which remain outside the current contract. Ready follows still-valid
executable scope; it does not certify acceptance or change assignment.

**Implementation Slice (work unit).** A slice is a bounded unit of
implementation, applicable scoped local verification, and commit/push. Stack
approved slices for the same Work on one topic branch and one Draft PR. Open
the Draft targeting `main` at the first reviewable checkpoint with a real
pushed diff, not before. Keep focused tests, diff checks, and explicit
local-only verification at the applicable slices. A file, owner, assignee,
session, successful admission checkpoint, or commit boundary does not by
itself require contract re-audit, a new Human instruction, Pending, or an
independent review. Preserve scoped tests and record the evidence and next
authorized step in the Issue/PR; a passed admission test is not completed
product acceptance.

**Blocking Review Boundary (pause for independent judgment).** By default,
review the integrated pushed HEAD where the coherent behavior can be checked
end to end. An earlier blocking review is exceptional: the independent
result must settle a material question or risk that scoped local evidence
and a final integrated review cannot safely cover. In the Issue body record
the decision/risk, why these normal checks cannot suffice, the exact question
and scope to review, what already-authorized work PASS permits, and what
FAIL must stop or send back. A review boundary is not itself a contract
re-audit, Pending transition, or Human checkpoint. Keep all existing scope,
oracle, authority, conflict, and safety stop conditions. A PASS does not
expand authority or waive explicit restrictions. Reviewers may divide their investigation, but
the verdict must cover the full review target at the exact pushed HEAD.
Judge the actual diff against the authorized mission, responsibilities,
exclusions, explicit restrictions, and independent oracle, not merely an
anticipated path list. Confirm that changed expectations follow the approved
contract and that unaffected behavior and required verification are preserved.

Request and record each applicable independent review in the same PR
conversation: exact pushed HEAD, PASS or FAIL, and blocking findings count and
details. If the approved contract explicitly requires a pre-PR checkpoint,
preserve that exception and use the Issue as the review record; proactively
check it for the exact verdict. A checkpoint PASS does not pass a later HEAD.
Apply the independent review and evidence requirements below, including
applicable product-owned quality-gate conditions.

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

Authorization to begin or continue Work includes the ordinary scoped
implementation, PR, protected integration and completion path; it is not
authorization for new product choices, destructive recovery or a gate waiver.
Use the current authorized assignments and follow the product
[Verification](https://github.com/sayosomi/nuinuiCAD/blob/main/docs/development/VERIFICATION.md) for all local, review, CI,
integration and authoritative main read-back gates. Apply the
[Human E2E acceptance procedure](./MANUAL-E2E.md#execution-eligibility-and-modes)
to the relevant units and remaining Issue acceptance.

A deferred Human E2E is not unfinished implementation and does not alone
prevent a later Task. Preserve an actual live conflicting operation. Old
metadata alone is not proof of a conflict. Keep same-Task work on its
existing branch under the shared Git safety rules.

<a id="native-independent-review-orchestration"></a>

#### Coordinating independent evidence

Prepare one review target covering the authorized integration boundary.
Hand off the canonical Issue, contract decisions, exact revisions, actual
changed paths and assigned boundaries. Use
[Verification](https://github.com/sayosomi/nuinuiCAD/blob/main/docs/development/VERIFICATION.md#independent-review) and its linked reviewer procedure for
what qualifies as evidence. The assigned reviewer owns their verdict; a
handoff note or coordination summary does not replace it.

<a id="in-flight-chat-independent-review-and-dot-coordination"></a>

#### In-flight review and drift

Keep an active assignment with its current owner. A new commit or Base
change is not permission for a second concurrent request on the same PR
scope. Reconcile active, stale, blocked or unconfirmed work before a safe
retry or reassignment. Apply the exact-pair, delta and full-review rules
in [Verification](https://github.com/sayosomi/nuinuiCAD/blob/main/docs/development/VERIFICATION.md#independent-review); preserve prior records as history.

#### Limited independent re-review omission

The [limited omission in Verification](https://github.com/sayosomi/nuinuiCAD/blob/main/docs/development/VERIFICATION.md#independent-review) is the sole product
rule. [Its activation record](https://github.com/sayosomi/dev-context/issues/381#issuecomment-7596165054)
does not activate any execution route. Follow the
[Manual E2E procedure](./MANUAL-E2E.md#execution-eligibility-and-modes)
for starting Human checks.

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
