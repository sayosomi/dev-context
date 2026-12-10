# nuinuiCAD Evaluator Audit Policy

## Authority and scope

This document owns bounded, read-only research into nuinuiCAD compiler, evaluator, and language-service semantic correctness. It does not authorize implementation. The current GitHub Issue defines the audit scope, exact tested revision, acceptance, and non-goals; [ISSUES.md](./ISSUES.md) owns Issue evidence and lifecycle. Current product source and the normative specification remain authoritative for actual and expected behavior, respectively.

Use the existing primary checkout only after prior work has concluded and its state can be safely prepared for the exact revision authorized by the Issue. Verify the checkout identity, exact tested SHA, and clean state. Do not create a separate checkout, mutate tracked product source, or switch/reset unfinished work. If the existing checkout cannot safely support the audit, preserve it and stop. Put harnesses, reducers, logs, outputs, caches, and evidence outside the checkout. Do not target foreign systems, use credentials or privilege escalation, or bypass security or platform restrictions.

## Evidence and boundaries

For each retained finding, provide:

- the exact tested product SHA and bounded semantic question;
- current normative contract and the relevant source or evaluator owner;
- a minimal valid reproducer and independent reproduction;
- nearby passing controls that isolate the behavior;
- expected and actual results, reduction, and the first useful incorrect compiler, evaluator, or transport boundary that can be established;
- production Node-to-persistent-Rust evidence when evaluator parity is involved;
- defect-family grouping and explicit residual dispositions.

TypeScript/Rust agreement does not rule out a shared compiler or lowering defect. Do not claim a passing result for cells contaminated by a retained defect. Mark each residual as uncontaminated, possibly contaminated, or blocked by a retained family, with the reason. Continue only where results remain trustworthy at the same revision.

At the end, report the actual tested SHA and verify that the checkout has no tracked or untracked modifications. Keep all evidence outside the checkout. No release receipt, topology proof, or Human terminal audit is required.

## Bounded exploration

One run covers one bounded correctness domain. Follow a tighter limit stated in the Issue; otherwise stop when the selected matrix completes or the first of these default ceilings is reached:

- 3 independently retained defect families;
- 40 distinct compiler-accepted programs;
- 80 production persistent-Rust requests.

Each family counts only after it meets the evidence threshold above. Stop earlier if isolation fails, a product or specification decision is needed, a retained defect contaminates the remaining domain, or the execution boundary becomes invalid. No mandatory multi-agent pass or model escalation is required.

## Findings and continuation

Return retained findings and all residual dispositions to ChatGPT for triage. A finding never authorizes a fix: confirm it through evidence, then use a separate authorized Bug or repair Issue under [IMPLEMENTATION.md](./IMPLEMENTATION.md). After a repair, test the new exact revision as a new audit run; never combine evidence from different SHAs as if it came from one run. A subsequent run may continue in the same conversation when its context remains useful, but must use fresh revision-bound evidence.

## Work shaping

State the owned local target and correctness purpose explicitly. Use a semantic or behavioral invariant, such as source-order invariance, equivalent-program consistency, cross-feature consistency, revision isolation, or reference/identity preservation. Do not ask for repo-wide unknown-defect hunting. Unknown-defect discovery is allowed only inside the selected domain.

Define a bounded stopping condition before each run. For each retained mismatch, stop investigation of that family at reproducible evidence, nearby controls, reduction, and the first useful incorrect boundary needed for triage. Then classify remaining matrix cells as uncontaminated, possibly contaminated, or blocked by the retained family. Return early if the family cannot be isolated, a contract decision is required, contamination is broad enough to undermine the remaining domain, or the execution boundary fails.

Use terminology that accurately describes the task, such as semantic conformance, property/metamorphic correctness, cross-feature consistency, or regression exploration when those are the actual goals. Do not cosmetically rename a security task or add wording whose purpose is to evade classification. If a platform restriction blocks a run, stop and report it rather than weakening or obscuring the task boundary.
