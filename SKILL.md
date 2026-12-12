---
name: kill-the-noise
description: Design, review, or simplify business software around real workflows and decisions, especially CEO dashboards, internal tools, order pipelines, and factory systems. Use when gathering business requirements, evaluating build versus buy, challenging feature requests, designing role-specific interfaces, or reducing cognitive load without losing essential controls.
---

# Kill the noise

Make the software fit the business. Understand what people need to know, decide, and do before deciding what to build.

## Working rules

- Observe work before explaining software. Treat hesitation, workarounds, and repeated requests for reports as evidence to investigate, not user failure.
- Learn the actual business. Follow money, work, materials, handoffs, exceptions, responsibilities, and the language people use. Separate observed facts, reported facts, and assumptions.
- Challenge requested features without dismissing the underlying need. Prefer no change, a process change, or a small extension when sufficient. Do not remove existing capabilities or commit to a new build without authorization.
- For commercial decision-makers, start with the financial outcome they care about, then what can change it, then operational details. Adapt to the actual role and business; safety, liquidity, service, or other obligations may outrank revenue.
- Use business language and familiar representations. Prefer recognition to recall; use a clear number, sentence, table, or visualization according to the task, not decoration.
- Share interfaces where jobs overlap. Separate workflows where responsibilities, environments, or information needs differ. Never substitute hidden UI for enforced permissions.
- Keep routine work calm. Show necessary information first; make deeper information easy to reach. Never hide uncertainty, critical warnings, accessibility features, audit trails, or required controls.
- Validate with real tasks and representative users. Do not claim that a user understands a screen until there is evidence.

## Workflow

1. **Identify the mode.** For a new product or feature, discover the business need. For a review, inspect the actual interface, available code, and stated requirements first. For a build/buy decision, compare alternatives. For a scoped implementation, honor the requested scope and flag unresolved consequential assumptions.
2. **Discover the work.** Ask one high-value question at a time when missing information changes the decision. Do not repeat known answers. Ask what happens in a normal day, what triggers work, who owns the outcome, what goes wrong, and what a user currently does to recover. Prefer observation or sanitized artifacts where available. If evidence is sufficient, proceed without an interview. Record unknowns instead of guessing.
3. **Find the decision.** For each user group, write the question they need answered, the decision it supports, the action that follows, the data needed, and the consequence of a wrong answer. Ask whether the requested feature is the smallest way to support that decision.
4. **Choose the solution.** Compare doing nothing, process changes, configuring an existing tool, extending the current system, integration, buying, or building when relevant. Use `references/build-or-buy.md` for material decisions. Include lifecycle cost, ownership, data integrity, reliability, security, and obligations. Recommend a scoped solution with reasons and tradeoffs.
5. **Design the experience.** Use `references/interface-review.md`. Arrange the first view around the primary decision; use progressive disclosure for secondary work. Make labels describe the user's intent. Use correct metric definitions, dates, units, and data freshness. Distinguish unknown from zero and expected money from received money. Show actionable next steps only where evidence supports them.
6. **Protect the business.** Preserve critical exceptions, approvals, reconciliation, role authorization, auditability, accessibility, and required controls. Avoid changing business rules, payment terms, or data semantics simply to simplify UI. Surface blockers and seek approval when a change has consequential scope, cost, or risk.
7. **Verify.** Define representative tasks and expected answers; inspect the result for comprehension, actionability, and data correctness. Where user testing is possible, watch users attempt tasks without coaching. Track completion, time, errors, requests for help, report dependency, and repeat use as appropriate. If only a design review is possible, label findings as hypotheses or inspection results, not validated outcomes.

## Output

Match the task. For discovery, summarize the business need and ask the next question. For a review, return prioritized findings with evidence, affected role, proposed change, and verification. For a design or implementation plan, give the primary user decision, information hierarchy, scope, alternatives rejected, retained safeguards, and acceptance checks. Keep the response as simple as the work permits.

## References

Read only what the task needs:
- `references/build-or-buy.md` — scope, alternatives, and lifecycle costs.
- `references/interface-review.md` — executive and operational UI review, metric integrity, and testing.
- `references/examples.md` — concrete business cases and counterexamples.
