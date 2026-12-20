# nuinuiCAD user-facing command contract policy

## Purpose

新しいuser-facing commandを追加・仕様策定するとき、または既存commandのsurfaceを変更するときに、implementation contractへ必ず含める観点を定義する。

Repositoryのdurable engineering ruleはcurrent [`AGENTS.md`](https://github.com/sayosomi/nuinuiCAD/blob/main/AGENTS.md) がauthority。この文書ではallowed Palette scope等のcurrent enumを重複管理せず、Task contractで何を明示するかだけをownerとする。

## Required contract fields

最低限、次を決める。

### Name / title

- internal command IDとcanonical/original command titleは英語を維持する。
- VS Code `contributes.commands[].title`はnative manifest NLSでlocalized displayしてよい。`package.nls.json`の英語値をcanonical/original title、locale-specific package NLSをtranslated presentationとする。
- 非英語のCommand Paletteでは、VS Code native localized-string / alias behaviorによりlocalized titleと英語originalの両方を利用できる形を維持する。独自Command Palette / Quick Pickによる二言語表示を作らない。
- 英語/default localeではcanonical/original英語titleを通常表示し、localizationのためだけに同じ英語を重複表示しない。
- context menu、Ribbon等のsurface-local presentationは各surface contractに従う。command title localizationだけを理由にcommand ID、Palette scope、target semantics、execution semanticsを変えない。

### Palette scope

- current repository `AGENTS.md` が許可するPalette scopeから1つを明示する。
- allowed scope listをこのdev-context文書へ複製しない。repository側でsurface taxonomyが変わった場合はcurrent `AGENTS.md`を読む。
- Task contractではbroad surface relevanceを決める。manifest上の`when` / `enablement`のdurable implementation ruleはcurrent `AGENTS.md`に従う。

### Target availability

Command Paletteへ出すcommandは、Palette scopeとは別にtarget availabilityを明示する。

- `Surface-only`: current surface自体でoperationを開始でき、pre-existing user targetを必要としない。
- `Target-contextual`: operation開始前にcurrent Source / Canvas等のuser targetを必要とする。

Target-contextual commandではcontractに最低限、次を明示する。

- coarse target availabilityとして何を要求するか;
- target / selection semanticsのcanonical ownerは何か。

canonical ownerの再利用、availability projection、fail-closed behavior、execution-time revalidation等のdurable implementation ruleはcurrent `AGENTS.md`をauthorityとし、この文書へ複製しない。

### Context menu

- context menuへ出すかどうかを必ず明示する。
- `Context menu: None`は正当な選択肢。
- context menuへ出す場合は、実際に存在するsurface/contextとvisibility条件を書く。
- Command Palette visibilityとcontext-menu visibilityは別契約として扱う。
- Palette scopeやcommand availabilityだけからcontext-menu presenceを自動推論しない。
- context menuは現在の文脈に合う操作だけを出すため、必要ならselection / caret / semantic stateで絞り込んでよい。

context-menu presenceはproduct / UX contractの一部として扱う。

- current authoritative product rule、または同じsurfaceで確立済みの一貫したpatternから値が一意に決まるなら、ChatGPTが`Context menu: ...`または`None`をcontractへ直接記録してよい。
- context menuへ出す / 出さないの両方が合理的なUX choiceとして残るなら、 [`CONTRACT-DECISIONS.md`](./CONTRACT-DECISIONS.md) に従いユーザー判断を取る。状態と保留は[ISSUES.mdの状態規則](./ISSUES.md#github-native-issue-state-labels)に従う。
- 「Paletteに出るからcontext menuにも出す」「実装できるから出す」は決定理由にしない。

### Source target semantics

Source EditorのnuinuiCAD context commandは、別途明示しない限り、右クリック座標ではなくcurrent caret position (`activeTextEditor.selection.active`) をtarget / semantic contextの基準にする。

別のtarget semanticsが必要なTaskは、実装前にcontractへ明示する。

### Reuse

menu / Ribbon / shortcut / button用にcommand business logicを複製しない。同じcommand implementationを再利用する。

## Existing command changes

既存commandを改修するTaskでも、そのTaskがcommand surfaceを変更する場合は上記観点で再確認する。

## Freshness

command contract策定時はlatest remote repositoryのcurrent manifest、registered command ID、menu contribution、current surface implementationを確認する。

ReadyなIssueの実装前提が別Taskのmergeで変わった場合は、[`ISSUES.md`](./ISSUES.md) と [`CONTRACT-DECISIONS.md`](./CONTRACT-DECISIONS.md) に従ってlatest repositoryを再確認する。既決定のsurface semanticsを変えず一意にrefreshできるなら`contract:ready`を維持し、product / UX decisionが必要なら該当範囲を保留し、理由・判断先・再開条件を記録する。状態は[ISSUES.mdのReady後の規則](./ISSUES.md#github-native-issue-state-labels)に従う。
