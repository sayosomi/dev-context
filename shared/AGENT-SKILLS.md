# Shared Agent Skills

この文書は、現在のtaskで承認されている担当が、実際の作業に応じて利用する共通手順のactivation routeとshared blocking-review procedureをownerする。Coding Agentのgeneric skill discovery / selectionはnative harnessとcurrent task / repository instructionsに従う。この文書はimplementation skill registryではない。

Skill instructionsはparent task、project固有の`AGENTS.md`、task contract、repository固有のplan / instructionsを上書きしない。スキルは着手・委任・品質ゲート免除を承認しない。

## Work Packet

`work-packet`（[`skills/work-packet/SKILL.md`](./skills/work-packet/SKILL.md)）

現在のtaskで承認済みの担当が、一時的なhandoff / checkpoint packetをgenerate、refresh、またはvalidateするときに使用する。共通semanticsとpacket内容はlinked skillがownerし、project固有のauthority / state modelは各project ownerへrouteする。

## Review Against Contract

`review-against-contract`

実装後の blocking review 用 skill。
実装に関与していないreviewerがimplementation後およびblocking fix後のrequired blocking reviewをこのprocedureに従って行う。実際にpushした状態を確認し、project固有のreview要件を維持する。

source of truth:

- parent task
- specification
- established plan
- explicit constraints
- acceptance criteria
- explicit non-goals / deferred work

確認すること:

- required behavior の missing implementation
- explicit constraint 違反
- unintended semantic change
- scope creep
- deferred work の先取り
- 不要な compatibility hack
- duplicate architecture
- task 外 refactor
- tests が changed contract を十分固定しているか
- 必要な場合、production path が実際に新実装を使っているか

blocking ではないもの:

- optional cleanup
- naming preference
- speculative robustness
- future improvement
- deferred work
- unrelated pre-existing issue
- 単なる別設計案

blocking issue がなければ PASS。
blocking issue 修正後はその修正と直接影響範囲を確認し、「念のため」で全面 review を何度も繰り返さない。

## Human terminal instructions

現在のtaskで承認済みの担当が、Humanにcopy/pasteして実行してもらうterminal command / shell scriptを生成するときは、[`human-terminal-instructions`](./skills/human-terminal-instructions/SKILL.md)を読み、適用する。
