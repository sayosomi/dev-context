# dev-context Development

この document は、`sayosomi/dev-context` repository 自体を変更するときの canonical development lifecycle owner である。
repository overview / routing は [root README](./README.md)、複数 project に再利用するmechanicsは [shared development router](./shared/DEVELOPMENT.md) と各 shared owner document、project固有のruleは [`projects/<project>/`](./projects) 配下の owner document が担当する。
GitHub Issue authoring、current contract、contract lifecycle、re-auditは [root ISSUES.md](./ISSUES.md) が担当する。
この document はそれらの全文を複製せず、dev-context self-developmentに固有のauthority、checkout境界、lifecycle、routingを定める。

## Scope and authority

sayosomi/dev-context 自身が変更対象のrepositoryである場合、この document が canonical development lifecycleを定める。

再利用可能なshared mechanicsは既存のownerへrouteする。

- remote / local verification、Git safety、commit、push、pushed-state reviewの詳細: [shared/GIT-WORKFLOW.md](./shared/GIT-WORKFLOW.md)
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

## Checkout and worktree boundary

`/Users/yosomi/Code/dev-context` はproduction / cache / toolbox cloneであり、tracked-file editsには使わない。read-only referenceと、merge後に `main` をfast-forward syncする用途で維持する。

Macの既存local環境で実装する場合は、development checkout `/Users/yosomi/Code/dev-context-dev` を再利用し、Taskごとにclone/worktreeを作ったり既存checkoutを削除したりしない。このMac checkoutを使わない実行方法にも、同じremote/branch・差分・安全確認を適用するが、このパスの存在を前提にしない。

各repositoryでは一度に一つのimplementationを進める。新しいTaskを開始する前に、先行Taskの実装とPRが完了し、merge後のauthoritative `main` をread back済みであることを通常のGit / GitHub状態から確認する。Humanが明示的に中止したTaskの変更やbranchは保持する。未完了の先行Taskがあれば新しいTaskを開始しない。同一Taskの継続は既存branch上でshared Git safetyに従う。

上記Mac checkoutで新しいTaskを実行する場合は、通常のGitで実際のrepository、`origin`、current branch、working-tree statusを確認する。`git rev-parse --show-toplevel` と `git remote get-url origin` でcheckoutが `/Users/yosomi/Code/dev-context-dev`、remoteが `sayosomi/dev-context` であることを確かめ、`git status --short` がcleanであることを確認する。`git branch --show-current` で実際のbranchを把握したうえで `git fetch origin --prune` を実行し、`origin/main` がfresh remote `main` を指すこと、target topic branchがlocal / remoteに既に存在しないことを確認する。条件が合えば、次のように `origin/main` からbranchを作る。

```text
git switch -c <topic-branch> origin/main
```

実際のstateがcleanでない、repository / remoteに不一致がある、またはtarget branchが既にある場合は停止してstateを保持する。開始を成立させるためにreset、stash、force-switch、overwrite、delete / recreateをしない。Task間も既存checkoutをそのまま使い、unrelated stateを削除しない。

## Development lifecycle

Confirm the fresh authoritative remote state, a settled Issue contract, task
scope, required verification, and the ability to do the work safely. Use a
topic branch from verified remote main, preserve unrelated changes, make and
verify only the scoped change, then commit and push it. Direct edits to main
are not part of this lifecycle. Follow the existing Git safety rules rather
than recovering by reset, overwrite or forced updates.

An independent reviewer who did not implement the change performs the
[blocking review against contract](./shared/AGENT-SKILLS.md#review-against-contract)
on the exact pushed candidate. Resolve blocking findings before opening the
ordinary PR. Run applicable required verification, including PR checks, and
merge only after those checks and independent review of the final pushed
candidate pass. Then read back authoritative main and perform applicable
standard-clone sync. Do not bypass
repository protections or substitute implementer self-review for the
independent verdict. Governance changes use trusted pre-change authority and
the [self-modification audit](./ISSUES.md#self-modification-re-audit).

Ordinary actions within the authorized Task and settled scope do not need
separate approval steps. Stop the affected work for unsafe state, conflicting
authority, a material decision that cannot be resolved from current authority,
or a change outside the authorized scope. These rules do not change separate
project or environment safety requirements.

## Validation

validationは変更したresponsibilityに合わせる。universalなsingle suiteを前提にしない。

- Markdown / routing: local link / route consistencyと `git diff --check`。
- Shell / helper: shell syntax、focused regression、必要な場合はcandidate / production isolation。
- Loading / governance: duplicated or conflicting owner auditと、affected routerからのentrypoint / loading-path verification。
- Blocking review: evidenceは必ずpush済みstateに対応させる。

## Merge read-back and standard clone sync

merge後は、最初にauthoritative GitHub `main`をread backし、意図した変更が含まれることを確認する。その後にだけstandard local cloneを同期する。

After independent review, required CI, and merge, first read back authoritative GitHub `main` and verify it contains the intended change. Then update the standard clone `/Users/yosomi/Code/dev-context` with ordinary Git. The executor checks that it is the expected repository, clean, and on local `main`; fetches with `git fetch origin --prune`; verifies fetched `origin/main` matches the verified remote `main` and local `main` is an ancestor; and runs `git merge --ff-only origin/main`. Finally verify `HEAD` equals `origin/main` and the checkout is clean. On divergence, dirty state, or any mismatch, stop and preserve the checkout. If this clone is not accessible, report the pending sync; absence of local access does not invalidate authoritative remote read-back or authorize a different person’s checkout.

## Ownership boundaries

この documentは次を吸収しない。

- project-specific implementation rule
- [shared/GIT-WORKFLOW.md](./shared/GIT-WORKFLOW.md)がすでにownerするshared Git mechanics
- shared documentがすでにownerするCoding Agent prompt / style detail

root `DEVELOPMENT.md`がownerするのは、dev-context repository自身のself-development governanceとroutingだけである。

## Maintenance rule

temporary task stateをこのdocumentへ置かない。将来のself-development ruleが既存のshared / project ownerの責務に属する場合は、そのownerを更新し、root documentへduplicate policyを蓄積しない。
