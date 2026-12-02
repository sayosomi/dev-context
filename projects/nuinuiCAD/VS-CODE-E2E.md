# VS Code Manual E2E host router

Product-owned build and launch behavior lives in the repository-local [nuinuiCAD E2E skill](https://github.com/sayosomi/nuinuiCAD/blob/main/.agents/skills/nuinuicad-e2e/SKILL.md). Use that skill to prepare external `.nui` fixtures, build only the exact clean tested SHA when its immutable snapshot is missing, and launch that snapshot in an isolated VS Code profile.

The normal Human E2E launch uses the product's dogfood commands:

```bash
npm run dogfood:launch -- --tested-sha "$TESTED_SHA" --isolated "$FIXTURE"
```

For an Issue whose oracle requires Japanese UI, add `--locale ja` as described by the skill. Do not fall back to a prior snapshot after validation failure.

The Human confirms the printed SHA, snapshot path, Extension Development Host, fixture, and requested locale before acting. Only the Human operates and judges the declared product units. Record each actual result in the canonical Issue; setup and launch success are not product PASS.

Close only the test VS Code window. If an isolated profile may still be in use, leave it in place and report the uncertainty. For Japanese setup details, see [VS-CODE-E2E-LOCALE.md](./VS-CODE-E2E-LOCALE.md). For the recorded pointer-input issue, see [VS-CODE-E2E-INPUT-TROUBLESHOOTING.md](./VS-CODE-E2E-INPUT-TROUBLESHOOTING.md).
