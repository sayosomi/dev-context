# VS Code Japanese locale E2E

Use the product repository's [nuinuiCAD E2E skill](https://github.com/sayosomi/nuinuiCAD/blob/main/.agents/skills/nuinuicad-e2e/SKILL.md) for Japanese-locale host preparation. Add `--locale ja` only when the current Issue's expected result requires Japanese UI:

```bash
npm run dogfood:launch -- --tested-sha "$TESTED_SHA" --isolated --locale ja "$FIXTURE"
```

The Human confirms Japanese text in the final Extension Development Host before judging product behavior. The launcher may first show a preparation window while VS Code creates its locale metadata; close only that window when the launcher instructs you, then judge the final host. Setup failure or a non-Japanese final host is environment `BLOCKED`, not a product FAIL.

Follow the skill's troubleshooting instructions for language-pack validation or first-launch problems. Do not switch a live host's display language and restart it as a substitute for a fresh exact-SHA isolated launch.

Historical locale observations remain in their original product GitHub Issue comments; they do not change current acceptance or prove a current PASS.
