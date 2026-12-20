# nuinuiCAD implementation contract decision rule

## Purpose

implementation contractの策定時に、platform標準挙動やnuinuiCADの既存設計原則から一意に決まる細部まで機械的にユーザー判断へ戻さない。

[承認済みのcontract owner](./ISSUES.md#development-mode-and-ownership)は、既存authorityから一意に決まる事項をcontractへ落とす。Human確認は実際にproduct / UX / semantics / scope / acceptanceが分岐する判断へ絞る。

この文書は、追加Work / scopeをsame Issueに残すかindependent Issueへ分けるかをownerする。Issue contractから実装へ進むrouteは[ISSUES.md](./ISSUES.md)、[IMPLEMENTATION.md](./IMPLEMENTATION.md)、[shared Git workflow](../../shared/GIT-WORKFLOW.md)に従う。

## Issue Authoring boundary

Issue作成、Bug調査、仕様相談、contract策定、acceptance整理、dependency / decompositionはread-onlyなauthoring workとして扱い、repository implementationと分ける。

Issue Authoringはrepository implementationではない。

- Issue authoringや調査を実装開始と取り違えない。
- Issue AuthoringやReadyは開始・担当の承認ではない。開始時は
  [有効な個別またはcampaign承認](./ISSUES.md#individual-or-campaign-start-authorization)
  とfreshなadmissionを確認する。既に承認対象なら、重複する開始指示を求める
  定型文を足さない。意図された個別保留や後続sliceの制限は維持する。
- 新しいimplementationは、先行Workの結了または明示中断と競合なしを確認し、[IMPLEMENTATION.md](./IMPLEMENTATION.md)の作業領域でcurrent origin/mainからordinary Gitのtopic branchを作る。
- 実際に残る既存operationが新しいWorkと競合する場合は保全して停止する。古いmetadataの存在だけを一般的なimplementation gateにしない。

Issueを更新する前にcurrent body / material commentsを再取得し、Humanや別のauthorによるcurrent decisionを失わない。競合するproduct decisionをlast-write-winsで上書きしない。

## Rule

Issueのimplementation contractを策定するとき、次のいずれかから結論が一意に決まる事項は、原則としてユーザーへA/B確認を求めず、その結論をIssue contractへ明記する。

- 対象platformの標準挙動や標準APIの自然なsemantics
- latest repositoryのactual architecture / existing implementation boundary
- `AGENTS.md`、`docs/nui4/spec.md`、その他current durable source of truthにあるnuinuiCADの既存設計原則
- 同じsurfaceで既に確立している一貫したUX / ownership rule

例:

- VS Code標準providerを使う機能で、標準provider lifecycleから一意に決まる細部
- positional argumentのactive parameterを現在のargument indexから求めるなど、既存call semanticsから一意に決まる挙動
- host-neutral language query + thin VS Code adapterという既存architecture ruleに従うowner境界
- Completionが既にcandidate selectionをownerしている場合に、別機能へ同じpickerを重複実装しないこと

## Ask the user only for real product branches

ユーザー判断を求めるのは、既存authorityを確認しても複数の合理的な選択肢が残り、選択によって次のいずれかが実際に変わる場合に限る。

- user-facing UX
- language / product semantics
- scopeまたはfeature boundary
- compatibility / migration policy
- future extensibilityを拘束するdurable choice
- user workflowや操作モデル
- acceptance criteriaそのもの

このような分岐では、選択肢ごとの差を具体例で説明してからユーザー判断を取る。

### Interactive decision for embodied UX branches

real product branchのうち、差がplacement、density、hierarchy、visual
emphasis、selection、hover/focus、keyboard、scroll、resize等の体験可能な
UXとして現れ、文章説明よりhands-on比較の方が判断しやすい場合は、
Interactive Decision Mockを使ってよい。

典型例:

- placement / panel split / toolbar placement
- information density / row height / card-vs-table
- hierarchy / grouping / disclosure
- visual emphasis / cue placement / detail hierarchy
- hover / focus / selection / context menu interaction
- keyboard interaction / tab behavior
- resize / narrow-width behavior
- 複数の独立したUX branchを組み合わせた比較

次をすべて満たすときに使う。

1. latest repository、normative specification、policyを確認しても複数の合理的なuser-facing UX選択肢が残る。
2. 選択差が見た目、空間、操作感として体験可能で、hands-on比較に意味がある。
3. fake / static fixture dataでproduction semanticsから安全に分離できる。

進め方:

1. latest repository、spec、current GitHub Issueから一意に決まる事項を先に除外する。
2. Human判断が必要なUX branchだけを独立した比較軸として整理する。
3. disposableなinteractive mockを作り、必要なbranchをtoggle / selectable variantとして触れる状態にする。
4. 判断に関係する場合はclick、keyboard、scroll、resize、themeなども近似する。
5. browser approximation等でtarget hostそのものではない場合、その差を明示する。
6. Humanが触って選択した結果だけをcurrent product decisionとしてGitHub Issue body / commentsへ記録する。
7. 選択結果をacceptance criteria / Manual E2E planへ落とし、他のcontract条件も満たせばcontract:readyへ進める。

mockそのもの、fixture、仮interaction、default variantはauthorityではない。
mockで見せたことだけを理由にDSL / document / persistence semantics、
runtime evaluation、diagnostics、canonical data ownership、source of truth、
architecture、host lifecycle、production transport、compatibility、migration、
またはcurrent authorityから一意に決まるbehaviorを決めない。target hostとの差が
判断に影響し得る場合は明示し、実hostの確認が必要なbranchをapproximationだけで
Readyにしない。Issue authoring用mockはproduction codeから分離した比較用artifactであり、
production implementationやdurable specificationではない。

## Conditional authorization within a settled contract

仕様・実行責務・受入が確定していれば、最初のtechnical investigationや
admission testと、結果に応じた後続production implementation / verificationを
同じbounded contractで承認してよい。全ての内部mechanismを開始前に選定する
必要はない。contractには承認済みsemantics / UX、scope、producing owners /
interfaces、独立oracle、非対象・明示制限、必要なverification、material stopを
記録する。次の条件を実行前に定める。

- **Positive:** 何を実際に観測・検証するか、どの期待値・identity・authorityと
  一致すべきか、その成立がどの既承認の後続作業を解放するか。admission PASSは
  製品受入PASSでも、未承認の責務・作業への許可でもない。
- **Negative / unknown:** 失敗・不足・未観測のどれかと期待値との差を記録し、
  該当経路を停止または隔離する。未確認をPASSにせず、既証拠を保存する。
  独立して承認済み・実行可能な経路は妨げない。

通常の実装上の発見や既定条件の成立は、責務・oracle・検証条件を変えない限り、
新たなHuman判断またはcontract ownerによる同じ調査の再実施を要しない。
反対に、semantics / UX / scope / acceptance、実質的な責務・公開API・
architecture・dependency、明示制限、独立oracleまたは必須verificationを
変える必要があれば、該当経路を止めて承認済みcontract ownerに返す。
既存の明示的なcheckpointは、承認済みcontract ownerが個別再監査で
整合させるまで有効。新契約と対象を絞った既存契約のrefreshに適用し、
実装担当が一律に既存条件やlabelを変更してはならない。
実行時の手順は[IMPLEMENTATION.md](./IMPLEMENTATION.md#evidence-driven-continuation)、
再監査の境界は[CONTRACT-REAUDIT.md](./CONTRACT-REAUDIT.md#freshness-check-vs-material-contract-re-audit)に従う。

## Ready contract refresh vs Pending

`contract:ready`は「current repositoryのfile名やimplementation pathが永久に固定された」という意味ではない。通常実装では想定file / symbolはguidanceであり、承認済み仕様・責務に直接必要なpathの発見やfile数の増加だけでは再契約・追加承認・Issue分割を要しない。[IMPLEMENTATION.md](./IMPLEMENTATION.md#implementation-responsibility-and-bounded-causal-repair)の権限・停止条件、想定外の追加pathと理由の事前Issue記録に従う。個別承認の追加gateにはしない。

既存Issueの明示的なfile制限を実装担当が黙って無効にしてはならない。承認済みcontract ownerは個別再監査で、旧式の想定一覧と意図されたhard restrictionを区別する。承認済みsemantics / scope / acceptanceと実質的な制限を保ったまま一意に更新できる場合だけ、判断のために保留せずrefreshしてよい。実質的な制限の変更や判断が必要なら通常のdecision ruleに従う。

latest repositoryに合わせてcontractを更新するときは、次で判定する。

> 既に確定したuser-facing semantics / scope / acceptanceを変えずに、latest authorityからcontractを一意にrefreshできるか？

- **YES:** `contract:ready`を維持したままcurrent fact / implementation pathをrefreshする。
- **NO:** 複数の合理的なproduct / UX / scope / compatibility / acceptance選択肢が生じるなら該当範囲を保留し、判断先・理由・再開条件を記録する。状態は[ISSUES.mdのReady後の規則](./ISSUES.md#github-native-issue-state-labels)に従う。
- **実行不能なprerequisite:** viableな選択肢以前に必要なfoundation / capabilityが存在せずcontractを完成できないなら`contract:blocked`。

`Ready`のままrefreshしてよい代表例:

- file / symbol / owner名が変わったが責務とacceptanceは同じ
- current API shapeやfixture pathが変わったが採るべきimplementation pathがauthorityから一意に決まる
- 別Taskのmergeで内部data flowが変わったが、既決定のproduct semanticsを保つ追従方法が一意
- broad Issueをcurrent repository ownershipに沿うimplementation sliceへ再配置したが、product scope / acceptance自体は変えていない

実質的な判断のために該当範囲を保留する代表例:

- latest repositoryを踏まえると2つ以上の合理的なuser-facing behaviorが成立する
- compatibility / migration / scope / acceptanceを選び直す必要がある
- 既存のproduct decisionを変えなければcurrent architectureへ適合できない

単なるfact driftやexecution-route変更をproduct decisionとしてユーザーへ再質問しない一方、product decisionを「freshness更新」と呼んで勝手に変更しない。

## Same Issue vs new Issue

Issue boundaryは「original feature全体の完成に必要か」だけでは決めない。

大きなfeature / refactorは、完成まで全leafが必要でも、real independent Work boundaryを持つなら複数leaf Issueへ分解してよい。逆に、小さなfixでも独立したWork boundaryを持たなければsame Issueに残す。

### Keep in the same Issue

次はsame Issueを優先する。

- current acceptanceそのもののnarrow fix / adjustment;
- 同じ承認済み仕様・責務の実現に直接必要な追従修正（テスト、fixture、サンプル、文書、正規生成物と必要最小限の生成・型検査修正を含む）で、単に対象file数が増えたもの;
- 今回の回帰または受入に必要な最小修正で、独立した前提Workに当たらず、既存の明示制限と承認済み仕様・公開API・依存・品質gateを維持するもの;
- 1つのfailure classを直すための実装で、独立したuser / engineering outcomeを持たない;
- separate Issueにするとtemporary API、duplicate owner、人工的なdependency shellを作る;
- semantic completion / verification oracleがcurrent Issueと不可分;
- current Issueのimplementation sliceを分けるだけで十分で、Work scopeを移す理由がない。

same Issue内のimplementation sliceは、適用されるscoped local verificationとcommit / pushの単位として同じtopic branch / Draft PRへ積む。独立レビュー待ち・マージは別の境界であり、各sliceの終了だけでは要求しない。Draft PR、途中停止と最終レビュー、最終CI、protected mergeは[ISSUES.mdの逐次slice規則](./ISSUES.md#sequential-implementation-slices)に従う。

### Extract a new / existing leaf Issue

次を満たすclusterは、original feature completionに必要でもindependent leaf Issueへ移してよい。

1. **Scope boundary:** 何を提供 / 変更するWorkかを単独で説明できる。
2. **Semantic owner:** primary owner / API / data-flow boundaryが明確である。
3. **Independent acceptance:** leaf単独のobservable acceptance / verification oracleを持つ。
4. **Safe completion:** leafを先にmerge / Doneしてもrepositoryが一貫し、残りWorkが明示的dependencyとして継続できる。
5. **Durable tracking value:** failure / review / rollback / ownershipを別Issueで追う意味がある。

この条件を満たす場合、large featureからfoundation / planner / adapter等の独立leafを抽出することは正当なdecompositionである。

ただし、parallel execution数を増やしたい、PRを小さく見せたい、という理由だけではnew Issueにしない。

### Independent follow-up Work

original Issueを完了させた後でも延期可能な追加feature / cleanup / acceptanceは通常new Issue。

新しいproduct decisionを避けるためだけにIssueを分割しない。original acceptanceに必要なdecisionなら同じIssueで該当範囲を保留して解決し、元の受入を維持する。

### Short decision tree

    real independent scope + semantic owner + independent acceptance + safe completion?
      YES -> new or existing leaf Issueを検討
      NO  -> same Issue

    same Issueでimplementation sliceを分けて進められる?
      YES -> 同じtopic branch / Draft PRへ検証済みsliceを積む
      NO  -> 同じ作成規則でone coherent PR

    独立判断が次の設計・着手可否・安全な継続を左右する?
      YES -> Issue本文に理由・判断事項・PASS後の継続範囲・FAIL時の停止条件を明記して待つ
      NO  -> 既存stop conditionを守って継続し、統合HEADで独立レビュー

    次の作業がmerged mainに実際に依存し、先の変更を単独で安全に統合できる?
      YES -> 根拠をIssueに記録し、通常のゲートでintermediate integration
      NO  -> 同じPRの最終境界まで待つ。途中CIを待ちゲートにしない

    additional Workはoriginal completion後でも独立延期可能?
      YES -> new Issue

Implementation route:

    authorized Issue + current product AGENTS.md
      -> ordinary implementation in the authorized Task worktree
      -> current verified origin/mainからtopic branch
      -> each bounded slice: scoped local verification -> commit / push
      -> first reviewable checkpoint: Draft PR per the Issue and merge policy
      -> pause only at a Blocking Review Boundary established by the Issue policy
      -> final coherent boundary: same PR ready as applicable
         -> independent review gate in ISSUES.md / required CI
         -> protected merge -> authoritative read-back

The final review and required CI follow the [merge policy](./ISSUES.md#review-ci-and-protected-merge).

Issue contractは[ISSUES.md](./ISSUES.md)、implementation rulesは[IMPLEMENTATION.md](./IMPLEMENTATION.md)、Git mechanicsは
[shared Git workflow](../../shared/GIT-WORKFLOW.md)をownerとする。Human Manual E2Eは[MANUAL-E2E.md](./MANUAL-E2E.md)とproduct-owned skillへrouteする。

## Parent after decomposition

original Issueのscopeを複数leafへ移した場合、pure tracking parentを自動的に残さない。

- parent自身にaggregate acceptance / integrated Manual E2E / final cutover等が残る → retained parentとして維持。
- original scope / acceptanceをすべてleafへ移し、親に独自Workがない → tracking shellとしてactiveに残さない。GitHub Issue state / close handlingは[`ISSUES.md`](./ISSUES.md)に従う。
- decomposition / research自体がoriginal Workだった → そのacceptanceが完了すればDoneにしてよい。

retained parentはexecution ownership labelを持たない。

## Current behavior vs normative contract

repository authorityの役割を混同しない。

- source code / executable repository state: **現在実装が実際にどう振る舞うか**のauthority
- normative specification / durable product contract: **本来どう振る舞うべきか**のauthority

normative specとactual codeが食い違っただけでは、specをcodeに合わせて書き換えてよい理由にならない。

- spec = A、code = B、Aをsupersedeする新しいauthoritative decisionなし → code側のbugとして扱う。
- old spec = A、より新しいauthoritative product decision = B、code = B → staleなspecをBへ更新する。
- spec = A、code = B、どちらがintendedかcurrent authorityから一意に確定できない → product decisionを確認する。必要な範囲を保留し、状態は[ISSUES.mdの状態規則](./ISSUES.md#github-native-issue-state-labels)に従う。

actual implementationを調べる質問と、normative behaviorを決める質問を分ける。

## Guardrails

このruleは、contract ownerが新しいproduct / governance policyをHuman承認なしに決めることを許可しない。

- platform標準とnuinuiCAD既存ruleが衝突する場合はユーザー判断へ戻す。
- 既存rule同士が衝突する、authorityが不明、またはrepository stateから一意に導けない場合はユーザー判断へ戻す。
- 「一般的にはこうする」「たぶん自然」というだけでは一意決定扱いにしない。current authorityで根拠を確認する。
- 標準挙動から意図的に外れる必要がある場合は、その理由とUX差分をユーザーへ提示する。
- 将来仕様を不必要に先取りしない。current scopeだけで決まる最小のcontractにする。
- decompositionの都合でproduct acceptanceを書き換えない。

## Contract workflow

1. latest Project Contextとloading ruleに従って必要なauthorityを読む。
2. current implementationに関係する判断はlatest remote repositoryで確認する。
3. actual behaviorとnormative contractのauthorityを分けて確認する。
4. acceptance cluster / semantic ownerを見てreal Work boundaryがあるか確認する。
5. platform標準または既存nuinuiCAD ruleから一意に決まる事項をcontractへ直接記録する。
6. 一意に決まらないproduct decisionだけをユーザーへ確認する。
7. implementation routeとGit safetyは[IMPLEMENTATION.md](./IMPLEMENTATION.md)および[shared Git workflow](../../shared/GIT-WORKFLOW.md)に従い、Human Manual E2Eは[MANUAL-E2E.md](./MANUAL-E2E.md)とproduct-owned skillへrouteする。
8. GitHub Issue write直前にcurrent body / material commentsを再取得し、並行Authoringの変更を失わないことを確認する。
9. 決定後、Issue body / commentsとreadiness語彙、Manual E2E plan、dependencyを整合させ、write後にread backする。

ユーザーへ確認する項目数を減らすこと自体を目的にしない。目的は、既に決まっていることを再質問せず、本当に判断が必要な分岐だけに会話を使うこと。
