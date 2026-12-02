# dev-context Development

この document は、`sayosomi/dev-context` repository 自体を変更するときの canonical development lifecycle owner である。
repository overview / routing は [root README](./README.md)、複数 project に再利用するmechanicsは [shared development router](./shared/DEVELOPMENT.md) と各 shared owner document、project固有のruleは [`projects/<project>/`](./projects) 配下の owner document が担当する。
GitHub Issue authoring、current contract、contract lifecycle、re-auditは [root ISSUES.md](./ISSUES.md) が担当する。
この document はそれらの全文を複製せず、dev-context self-developmentに固有のauthority、checkout境界、lifecycle、routingを定める。

## Scope and authority

sayosomi/dev-context 自身が変更対象のrepositoryである場合、この document が canonical development lifecycleを定める。

再利用可能なshared mechanicsは既存のownerへrouteする。

- remote / local verification、Git safety、commit、push、pushed-state reviewの詳細: [shared/GIT-WORKFLOW.md](./shared/GIT-WORKFLOW.md)
- cross-cuttingなHuman write approval gate: [shared/DEVELOPMENT.md](./shared/DEVELOPMENT.md) とこの document のself-development適用
- project-specific policy: [`projects/<project>/README.md`](./projects/nuinuiCAD/README.md) とそこからrouteされるowner document

root READMEはoverview / routerであり、詳細なself-development workflowのownerではない。

## Fresh remote bootstrap

すべての新しいdev-context development taskでは、implementation contractを確定する前にfreshな状態確認を行う。過去chat、handoff text、promptに記載されたSHA、またはlocal cloneを現在のrepository stateとして信頼しない。

最低限、次をfreshに確認する。

- 最新のremote `sayosomi/dev-context` `main`
- root `README.md`
- root `DEVELOPMENT.md`
- root `ISSUES.md`（Issue authoringまたはcontract auditが関係する場合）
- relevantなshared / project owner document
- 関連するcurrent GitHub Issue / PR state

actual dev-context repository stateのauthorityは、latest GitHub remote `sayosomi/dev-context` である。local cloneの内容、過去の管理文書、会話履歴はその代替ではない。

## Source-of-truth hierarchy

責務ごとのsource of truthを混同しない。

```text
actual repository state
  -> latest sayosomi/dev-context remote
dev-context self-development policy
  -> root DEVELOPMENT.md
shared reusable development policy
  -> shared owner documents
project-specific policy
  -> projects/<project>/ owner documents
current Work scope / implementation contract
  -> GitHub Issue body
current Issue evidence / rationale / contract history
  -> GitHub Issue comments
implementation / review state
  -> GitHub branch / commits / PR / checks
```

dev-contextではGitHub Issuesがprimary Work / current-contract authorityであり、Issue authoring / contract / re-auditの詳細は [root ISSUES.md](./ISSUES.md) がownerする。

durable policy documentへcurrent taskのSHA、branch、checkpoint、progress、temporary implementation planを記録しない。

dev-context documentがsayosomi/nuinuiCADなどexternal repositoryのimplemented factを扱う場合、その事実は対象external repositoryでfreshに確認する。dev-contextをexternal repositoryのimplementation authorityとして扱わない。

## Human write approval gate

既存のdev-context write gateをself-development lifecycleへ適用する。[shared/DEVELOPMENT.md](./shared/DEVELOPMENT.md) のgateはcross-cuttingなshared safety requirementであり、別の弱いgateや競合するapproval ruleを作らない。

ChatGPTがdev-context repository fileのcreate / update / deleteを行う前に、Human-approved planを得る。そのplanには最低限、次を含める。

- current state / problem
- change purpose
- target files
- intended change summary

read-only investigationはapproval不要である。approvalは提示したscopeにだけ適用される。target file、responsibility、またはsemantic scopeをmaterially拡大する場合は、write前に更新planを提示して再承認を得る。

## Self-development execution routing

dev-context self-developmentでは、ChatGPTがrepository mutation前のinitial investigationとcomplexity assessmentをownerする。ChatGPTはproposed change scopeとexecution routeをHumanへrecommendし、Humanにtechnical complexityの判断を単独で委ねない。assessmentには少なくとも次を含める。

- affected filesとsemantic owner
- semantic scope
- cross-document consistency requirements
- executable-behavior impact
- validation requirements
- edit sizeとdependency surface
- omissionまたはincorrect direct editingのrisk

Humanはrecommendationを明示的にoverrideできる。override後も選択したroute固有のsafety gate、Human write-approval gate、freshness、review、merge、fail-closed ruleは維持する。

### Luna route

source code、shell helper、test、generated executable behavior、またはその他のprogram behaviorを変更する場合はLunaをdefaultにする。non-code documentation / policy changeでも、multi-owner / multi-file consistency、broad lifecycle change、またはsubstantial omission riskがあり、direct GitHub editingにmeaningful riskがある場合はLunaをrecommendする。dev-context self-developmentではLunaがdefault implementation Coding Agentである。

Luna implementation runは、implementationに必要なterminal work、validation、Git operationsを自らownerする。terminal commandであることだけを理由に、そのworkをHumanへbounceしない。

### Human terminal route

repository file editが不要で、terminal commandを実行して結果を返すだけで完了するtaskはHumanへrouteする。standaloneなread-only audit、context audit / sync / transition operation、その他のlocal command-only taskが含まれる。このruleはactiveなLuna implementation runに必要なterminal workのownerをHumanへ移さない。

### ChatGPT GitHub direct-edit route

ChatGPTがscope narrow、remote repository stateだけで安全に実行・検証可能、local build / test / runtime validation不要、かつconsistency / omission riskがlowとassessmentしたlightweight non-coding repository changeは、ChatGPTがGitHub toolsで直接実行してよい。typo / wording correction、obvious link / routing correction、broader semanticsを変更しないsmall Markdown clarificationなどが例である。

このrouteはdirect `main` editを許可しない。Human write-approval gateを維持し、approval後も `fresh authoritative remote state -> fresh topic branch -> GitHub-tool edit / commit -> pushed-state review -> PR -> required verification -> merge -> authoritative GitHub read-back` の順序を使う。GitHub-direct routeのedit自体は `/Users/yosomi/Code/dev-context-dev` を使わず、standard cloneでも行わない。

## Checkout and worktree boundary

`/Users/yosomi/Code/dev-context` はproduction / cache / toolbox cloneであり、tracked-file editsには使わない。read-only referenceと、merge後に `main` をfast-forward syncする用途で維持する。

`/Users/yosomi/Code/dev-context-dev` は既存のdev-context development checkoutであり、local implementationに再利用する。新しいTaskごとのcloneやworktreeを作らず、既存checkoutを物理削除しない。

各repositoryでは一度に一つのimplementationを進める。新しいTaskを開始する前に、先行Taskの実装とPRが完了し、merge後のauthoritative `main` をread back済みであることを通常のGit / GitHub状態から確認する。Humanが明示的に中止したTaskの変更やbranchは保持する。未完了の先行Taskがあれば新しいTaskを開始しない。同一Taskの継続は既存branch上でshared Git safetyに従う。

新しいTaskでは通常のGitで実際のrepository、`origin`、current branch、working-tree statusを確認する。`git rev-parse --show-toplevel` と `git remote get-url origin` でcheckoutが `/Users/yosomi/Code/dev-context-dev`、remoteが `sayosomi/dev-context` であることを確かめ、`git status --short` がcleanであることを確認する。`git branch --show-current` で実際のbranchを把握したうえで `git fetch origin --prune` を実行し、`origin/main` がfresh remote `main` を指すこと、target topic branchがlocal / remoteに既に存在しないことを確認する。条件が合えば、次のように `origin/main` からbranchを作る。

```text
git switch -c <topic-branch> origin/main
```

実際のstateがcleanでない、repository / remoteに不一致がある、またはtarget branchが既にある場合は停止してstateを保持する。開始を成立させるためにreset、stash、force-switch、overwrite、delete / recreateをしない。Task間も既存checkoutをそのまま使い、unrelated stateを削除しない。

## Development lifecycle

dev-context self-developmentのnormal lifecycleは、まずfresh remote mainとapproved task contractを確認し、ChatGPTがinitial investigation / complexity assessmentを行ってrouteをrecommendする。その後Human write approvalと、必要ならHumanのexplicit overrideを受け、選択したrouteでexecutionする。

```text
fresh remote main
  -> ChatGPT scope / complexity assessment
  -> route recommendation to Human
  -> approved task contract and optional explicit override
  -> selected route
       Luna/local:
         existing dev-context development checkout
           -> inspect clean state and origin -> fetch and verify origin/main
           -> create topic branch from origin/main -> edit -> validation
           -> commit -> push
           -> pushed-state blocking review -> PR -> required verification
           -> merge -> authoritative GitHub read-back
       Human terminal:
         terminal-only operation -> return results
       ChatGPT GitHub direct-edit:
         fresh authoritative remote state -> fresh topic branch
           -> GitHub-tool edit / commit -> pushed-state review -> PR
           -> required verification -> merge -> authoritative GitHub read-back
```

source-code / executable changesはLuna routeをdefaultとし、complexなdocumentation / policy changeもassessmentに応じてLunaへrouteする。Markdown-onlyであることだけを理由にlocal safety lifecycleを省略しない。GitHub-direct routeはlightweight non-coding changeの明示的例外だが、direct `main` editをnormal pathにしない。このtaskではemergency bypassを定義しない。

## Validation

validationは変更したresponsibilityに合わせる。universalなsingle suiteを前提にしない。

- Markdown / routing: local link / route consistencyと `git diff --check`。
- Shell / helper: shell syntax、focused regression、必要な場合はcandidate / production isolation。
- Loading / governance: duplicated or conflicting owner auditと、affected routerからのentrypoint / loading-path verification。
- Blocking review: evidenceは必ずpush済みstateに対応させる。

## Merge read-back and standard clone sync

merge後は、最初にauthoritative GitHub `main`をread backし、意図した変更が含まれることを確認する。その後にだけstandard local cloneを同期する。

After independent review, required CI, and merge, first read back authoritative GitHub `main` and verify it contains the intended change. Then update the standard clone `/Users/yosomi/Code/dev-context` with ordinary Git. The executor checks that it is the expected repository, clean, and on local `main`; fetches with `git fetch origin --prune`; verifies fetched `origin/main` matches the verified remote `main` and local `main` is an ancestor; and runs `git merge --ff-only origin/main`. Finally verify `HEAD` equals `origin/main` and the checkout is clean. On divergence, dirty state, or any mismatch, stop and preserve the checkout. Human terminal execution is a fallback only when the executor lacks local access; sync is not a blanket Human task.

## Ownership boundaries

この documentは次を吸収しない。

- nuinui helperのimplementation architecture
- nuinuiCAD product lane policy
- project-specific implementation rule
- [shared/GIT-WORKFLOW.md](./shared/GIT-WORKFLOW.md)がすでにownerするshared Git mechanics
- shared documentがすでにownerするCoding Agent prompt / style detail

root `DEVELOPMENT.md`がownerするのは、dev-context repository自身のself-development governanceとroutingだけである。

## Maintenance rule

temporary task stateをこのdocumentへ置かない。将来のself-development ruleが既存のshared / project ownerの責務に属する場合は、そのownerを更新し、root documentへduplicate policyを蓄積しない。
