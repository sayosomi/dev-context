# nuinuiCAD GitHub Issues — Work and contract policy

この文書は `sayosomi/nuinuiCAD` のGitHub Issue authoring、current Work contract、readiness、completionをownerする。移行全体の承認と履歴は [dev-context #268](https://github.com/sayosomi/dev-context/issues/268)、入口は [nuinuiCAD Project Context](./README.md) がownerする。

## Activation boundary

C1 GitHub Issues Work authority is active after its coordinated owner PR was
merged and authoritative GitHub `main` was read back.

The separate D1 general Git-only route becomes effective only after its
coordinated policy PR is independently reviewed, merged, read back on
authoritative dev-context `main`, and recorded as the activation checkpoint in
[dev-context #268](https://github.com/sayosomi/dev-context/issues/268). The
completed #1374 pilot was one-off operational proof under a Human-waived
policy-amendment prerequisite, not strict compliance with the unchanged
pre-activation policy and not general activation. Until the general checkpoint
is recorded, do not start ordinary GitHub-native implementation. After it, use
the Git-only route without a separate per-Task approval or activation step.

Reservation-free fixed-SHA audits are the normal route for new GitHub-native
Research/Improvement evaluator Work only after the D2-C policy PR is
independently reviewed and merged, its changes are read back on authoritative
dev-context `main`, and a separate explicit activation checkpoint is recorded
in #268. The D2-B pilot supplied historical operational proof, but neither its
completion nor D1 implementation activation activates the evaluator route.
Until all D2-C activation conditions are met, do not start a new
reservation-free evaluator audit. The D2-B SHA remains historical evidence,
not a fixed revision for later audits.

## Authority and identity

- **Current Work scope / acceptance / implementation contract:** `sayosomi/nuinuiCAD#N` のGitHub Issue body。
- **Material evidence / decisions / historical checkpoints:** 対応するIssue comments。commentはcurrent body contractの代替ではない。
- **Implementation facts:** latest remote `sayosomi/nuinuiCAD` repositoryとそのnormative source / specifications。
- **Execution / review / merge facts:** GitHub branches、commits、PRs、Actions checks、authoritative merge read-back。
- **Durable engineering / DSL specifications:** 対応するrepository-owned normative Markdown owner。

GitHub Issue numberとSAY identifierは別のidentityであり、相互に置き換えない。dev-context自身のIssueは [root ISSUES.md](../../ISSUES.md) がownerする。このproject policyへdev-contextのpersistent worktree routingを持ち込まない。

## Evaluator audit checkpoints

Current evaluator Research/Improvement Work is tracked in a canonical GitHub
Issue. The Issue body owns its current bounded semantic scope, acceptance, and
non-goals. Comments retain material decisions, fixed-revision evidence,
residual dispositions, and operational checkpoints.

Use explicit comment headings and record:

- `Evaluator audit start`: canonical Issue, existing checkout identity,
  branch, exact fixed SHA, bounded scope, absolute evidence location outside the
  checkout, executor, and explicit confirmation that the checkout is
  available with no unfinished implementation or competing audit.
- `Evaluator audit progress`: fixed SHA, current scope, absolute evidence location,
  retained findings, residual dispositions, and any remote-main drift. The
  audit SHA and scope remain fixed for that run; a required change stops it and
  requires a new admission.
- `Evaluator audit stop`: stop reason/outcome, confirmation that all audit
  execution using the checkout has stopped, and retained evidence/residuals.
- `Evaluator audit final checkout proof`: unchanged repository/worktree
  identity, branch `main`, HEAD equal to the original fixed SHA, clean tracked
  and untracked state, complete declared/registered two-checkout topology,
  unchanged detached Human E2E checkout and idle state, current read-only
  legacy ownership exclusion state with no unresolved owner or malformed
  required record, and retained evidence/residuals. Record remote-main
  drift without incorporating it. This is Sol's executor proof, not
  independent verification and not a release checkpoint.
- `Independent final checkout verification PASS`: ChatGPT posts this
  checkpoint on the canonical product evaluator Research/Improvement Issue
  immediately in the same continuation after independently accepting the
  Human's complete output from the one read-only verification block. The block
  is prepared after Sol's final audit report and executor checkout proof, uses
  the current run's external evidence directory and original fixed SHA, and is
  executed once by the Human without a separate approval round. No additional
  verifier agent is required. ChatGPT assesses the returned output itself and
  does not claim to have run the local checker.

  Record, without exposing secrets: the current run identity, evidence
  directory, and original fixed SHA; the complete `LANES.conf` / registered
  topology result; each checkout's lane, absolute path, canonical repository
  identity, declared role and idle policy, and verified state (`main` at the
  exact fixed SHA and clean; `human-e2e` detached at its unchanged admission
  HEAD and clean/idle); the current read-only legacy ownership and audit
  exclusion state, with no active claim, lock, release-pending state,
  reservation, malformed or missing required record, or ambiguous owner;
  the retained report, evidence, and matching start, any progress, stop,
  and executor-proof checkpoints; and the process/occupancy conclusion
  that audit-owned processes stopped and no conflicting or unexplained
  activity involves either checkout. A historical metadata snapshot or
  recursive fingerprint comparison is not required. State explicitly that
  this PASS ends the audit-specific exclusion for both checkouts.

  This checkpoint establishes physical checkout reuse eligibility only. It
  does not close the Research Issue or admit a later implementation, evaluator
  audit, or Manual E2E operation. Keep the Research Issue open while residual
  scope remains; any later operation requires its own separate fresh
  admission. On `BLOCKED`, error, incomplete output, or ambiguity, do not post
  this PASS and do not lift the exclusion.

Issue comments are operational checkpoints, not atomic or machine-enforced
locks. An unmatched audit-start comment, missing executor proof, missing
independent PASS, or ambiguous execution state blocks implementation, another
audit, Manual E2E, and checkout transition until explicit investigation and
complete independent post-audit verification resolve it. A stop or executor
proof comment alone is not proof that either checkout is safe to reuse.
Detailed physical admission and recovery remain owned by
[`CHECKOUTS.md`](./CHECKOUTS.md).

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

### Tier-specific native D1 implementation scope

Native D1 implementation Issueは、boundedな**semantic mission / observable acceptance**、独立したsemantic oracle、関連するproducing owner / interface、required verification、non-goals、safety/stop limitsを具体的に記載する。

**Humanが実際のUIで上位implementation Coding Agentを明示選択した場合だけ**、Issue中の想定source file/symbol一覧は調査のguideであり、修正可能なpathの網羅的allowlistではない。independent Base FAILとfirst-incorrect producing ownerの証拠に基づく必要最小限の横断修正、および正当な修正によって古くなったhistorical regression fixture/assertionの意味的に検証済みの更新は、[`CODING-AGENT.md`](./CODING-AGENT.md)の制約下で追加のper-file Human approvalなしに実施できる。新しいpath/ownerと因果関係は報告する。新機能・別mission・materialなsemantic/architecture/API/依存関係変更まで許可するものではない。

**下位Coding Agentには従来のIssue-specificな厳格なwritable file/owner boundariesを明示して維持する。** 事前に許可していないpathやmaterial scopeへ進む前に従来どおりescalateする。Issueの表現、prompt、agent自身の申告から上位tierを推定しない。Humanによる当該Taskの上位tier選択を確認できない場合は、下位tierの厳格な境界を適用する。executor/tierを途中変更する場合はChatGPT/Humanがtier-specificなcontractを再確認してから追加mutationする。

上位tierの選択だけでautonomous conformance discoveryは始められない。closed matrix、独立oracle、budgetおよび**別個のIssue本文の完全一致opt-in** `Autonomous conformance discovery and repair: authorized` が必要。D2-Cのfixed-SHA read-only auditはimplementationに変わらず、compatible pre-existing SAYやcheckout、review、CI、Human Manual E2Eのgateも緩和しない。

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

Implementation PRは対応するGitHub Issueを明示的にreferenceする。

```text
Refs #N
```

Post-merge verification、follow-up audit、またはその他のacceptanceが残る場合は`Refs #N`を使う。PR mergeと、すでに完了したrequired verificationだけでIssueのfull acceptanceを満たす場合に限り、次を使ってよい。

```text
Closes #N
```

Acceptanceが未検証のまま、PRがmergeされたという理由だけでIssueを自動closeしない。

### Sequential PRs

同一Issueに対する複数のsequential PRは[`IMPLEMENTATION-SLICING.md`](./IMPLEMENTATION-SLICING.md)に従う。

- Intermediate PRは`Refs #N`を使い、coherentなmerge checkpointを作り、Issueをcloseしない。
- Intermediate merge後は、PR URL、verified checkpoint、remaining acceptanceをGitHub Issue commentへ記録し、次sliceの開始前にintended baseを確認する。
- Final PRはfull-acceptance条件を満たす場合だけ`Closes #N`を使う。Human Manual E2Eが残る場合は`Refs #N`を使い、Issueをopenのままにする。

### Review, CI, and merge authorization

HumanによるWork開始またはexecution track継続の指示は、normal safe implementation、PR operation、protected merge、completion recordを認可し、intermediate / final PRごとの追加merge approvalやper-Task D1 activationは要求しない。新しいproduct / UX / scope decision、contract readinessの喪失、unresolved required failure、unsafe owner / interference conflict、destructive operation、ambiguous stateでは停止する。

Mergeまたはauto-merge reservationごとに:

- Sliceのmerge checkpointとrequired focused verificationを満たす。
- Coding Agentのself-reportではなく、pushed exact HEADを独立reviewする。後続のpushed code changeには適用されるverificationとexact-HEAD re-reviewが必要。
- Canonical Issue、PR/head/base、authoritative remote `main`、relevant post-integration drift、mergeability、required protection / CIをfreshに確認する。[`IMPLEMENTATION-SLICING.md`](./IMPLEMENTATION-SLICING.md)のintegration watermarkと`NON-INTERFERING` drift ruleに従い、`main`が進んだだけで定例reintegrateしない。
- Unresolved blocker、failed / unproven required checks、head/base ambiguity、unexpected ownership / contract changeがあればmergeしない。Branch protectionをbypassせず、agent報告のCI evidenceを代用しない。

Required CIがすでに成功している場合はauto-mergeを要求しない。PR、reviewed HEAD、current `main`、drift、required CI、mergeability、existing authorizationをfreshに確認してordinary protected mergeを行う。CI failure、cancellation、unresolved / skipped required check、unknown statusはmergeの許可にならない。

### GitHub Actions auto-merge reservation — CI pending

`sayosomi/nuinuiCAD`でrequired `CI`がqueued / in progressの間に、pushed exact HEADへのindependent blocking reviewが`PASS`なら、ChatGPTはOWNER-authored PR Conversation commentを1回だけ投稿してよい。本文は次の4行を正確に使い、SHAは40文字のlowercaseとする。

```text
/auto-merge-reviewed
head=<reviewed 40-character lowercase SHA>
base=<fresh authoritative main 40-character lowercase SHA>
review=PASS
```

`review=PASS`は実際のChatGPT blocking reviewを表す。Commentはreviewの代替ではなく、repository OWNERである`sayosomi`だけが投稿する。WorkflowはPR contextからPR numberを取得する。

投稿前にfresh GitHub stateから次を証明する。

- PRはopen、non-draft、`main`向けで、head / base両repositoryが`sayosomi/nuinuiCAD`。Reviewed HEADはcurrent PR headと一致する。
- `base`はcurrent authoritative `main` SHAと一致する（PR `baseRefOid`だけでは不足）。Reservationでは通常のnon-interfering driftと異なり、current `main`がreviewed HEADのancestorであり、mergeabilityが一意で、既存reservationがない。
- Actual protected required checkはGitHub Actions Appの`CI`。Reviewed HEADに対応するunambiguousな`pull_request` CI workflow runだけがpendingで、CI job failureはなく、required `CI` aggregatorは未完了である。Workflowが進行中と明確なら、aggregator checkがまだ現れていない事実だけではreservationを妨げない。
- 欠落、複数、または曖昧なrun、status、permission、API data、check、identity、protection proofはfail closedする。

OWNER commentは[`.github/workflows/auto-merge-reviewed.yml`](https://github.com/sayosomi/nuinuiCAD/blob/main/.github/workflows/auto-merge-reviewed.yml)を起動する。Workflowはmutation直前にeligibilityを再確認し、`enablePullRequestAutoMerge(expectedHeadOid, mergeMethod: MERGE)`で**予約だけ**を行う。`mergePullRequest`、`gh pr merge --auto`、force/admin/bypass、direct-merge fallbackによる直接mergeは禁止する。

Reservation成功は、workflowのsuccess outputとfresh PR read-backの両方が`auto_merge.merge_method=merge`および`enabled_by=github-actions[bot]`を示す場合だけ認める。Comment投稿やworkflow開始だけでは証明にならない。Workflow failure、ambiguous state、unexpected reservationでは、再投稿・cancel・置換の前に調査する。

Reservation mutation前にrequired CIが完了した場合、workflowはfail closedし、直接mergeしない。Fresh evidenceがordinary merge条件とexisting authorizationを満たす場合だけ、別のordinary merge routeを使える。Head / main drift、identity ambiguity、CI failureはharmlessなCI-completion raceではない。

### Notification, resume, and completion

Verified reservation後、chatでCIを待ったりpollしたりせず、そのexecution trackを終了する。Required CIがgreenになればGitHubがprotected mergeを行う。[`discord-bot-automerge-reconcile.yml`](https://github.com/sayosomi/nuinuiCAD/blob/main/.github/workflows/discord-bot-automerge-reconcile.yml)はbot mergeをreconcileし、Discord通知とdurable GitHub receiptを記録し、通知漏れにはbounded scheduled fallbackを持つ。[`discord-merge-notification.yml`](https://github.com/sayosomi/nuinuiCAD/blob/main/.github/workflows/discord-merge-notification.yml)もCI failureを通知する。

Discord success / failure通知はautomatic resume、rerun、repair、merge、Issue / status updateを許可しない。Humanの明示的resume後に限り、fresh PR/head/base/CI/contract/authoritative-merge evidenceから継続する。Failureをflakyと決めつけたりblind retryしたりせず、既存のCI incidentとblocking-fix ownership ruleに従う。

PR reservationまたはmergeだけではIssueをcloseしない。Merge確認後にauthoritative `main`、PR / merge commit、remaining acceptance、Human Manual E2E stateをread backする。Required Manual E2EはHuman-onlyでpost-mergeがdefaultであり、残る間はIssueをopenにする。明示的なpre-merge E2E exceptionが未解決failureを返した場合はmergeをblockする。Host preparation、CI、PR mergeはE2E PASSではない。

## Freshness and concurrent-write protection

Issue作成、contract更新、readiness変更、completionの直前に、対象Issue body / material commentsとlatest repository stateをread backする。related Issue / PRやnormative ownerがcontractに影響する場合もfreshに確認する。

Humanまたは別chatのwriteをstale snapshotから消さない。独立した追記はreconcileし、scope / acceptance / decisionが競合して一意に統合できない場合はwriteを止めてHuman判断を求める。write後もIssueを再取得して内容・stateを確認する。

`contract:ready`はimplementation開始許可ではない。implementation直前にcurrent owner、dependencies、acceptance、latest repository、execution routeを再auditする。fact driftだけでcontract choiceが変わらなければReadyを保ってrefreshする。Materialな選択が発生すればPendingへ戻し、必須prerequisiteを失えばBlockedにする。一般activation checkpoint後のimplementation startupは、current Issue contractと既存Git-only safety policyに従う。contract readinessはWorkの状態であり、D1に追加のper-Task approval / activationを要求しない。

## Existing GitHub history

既存GitHub Issue / commentのhistoryとidentityは変更せず、bulk rewriteやdeleteをしない。過去のIssue bodyやlabelをcurrent contractとして使う前に、対象Issueをindividualにre-auditしてlatest repositoryとnormative specificationに照合する。historyをcurrent contractに見せるため機械的に本文やlabelを書き換えない。

## Maintenance boundary

本documentはGitHub Issueのauthoring、current contract、readiness、freshness、PR linking / review / CI / merge、completion、history preservationをownerする。Cutover checkpointは[#268](https://github.com/sayosomi/dev-context/issues/268)、checkout / implementation lifecycleは[`CHECKOUTS.md`](./CHECKOUTS.md)、[`EXECUTION-HANDOFF.md`](./EXECUTION-HANDOFF.md)、および各role ownerが定める。個別TaskのSHA、branch、progressをこのdurable policyへ保存しない。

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
