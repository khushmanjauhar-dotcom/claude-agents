# EVALUATION CONTRACT: ORCHESTRATION.md v5 Audit

## Document to Evaluate
ORCHESTRATION.md (in current directory)

## Success Criteria (grade each PASS/FAIL with evidence)

1. Contract negotiation phase present as Step 3 with generator proposal → evaluator review → orchestrator declares CONTRACT_AGREED
2. Three-mode classification (task/sprint/research) with distinct execution paths for each
3. Context curation protocol: explicit table showing what each agent receives and does NOT receive
4. Evaluator isolation: evaluator sees CONTRACT + OUTPUT only — never the plan, never research briefs, never prior evaluator feedback
5. 12-signal routing table: DOMAIN_GAP, RESEARCH_COMPLETE, PLAN_COMPLETE, CONTRACT_PROPOSED, CONTRACT_REVIEWED, CONTRACT_AGREED, IMPLEMENTATION_COMPLETE, CHANGES_REQUESTED, PHASE_APPROVED, SPRINT_COMPLETE, ESCALATION, ERROR/TIMEOUT
6. Quality gate (Step 6) combines scoring function (hard thresholds) AND orchestrator judgment (can override)
7. Post-max-iteration protocol: 3 cycles hard cap, then present best version + feedback, user decides
8. Sprint mode protocol: transition, cross-sprint curation, synthesis step, backtrack policy
9. Research mode has its own protocol separate from task/sprint
10. Adaptive complexity: components can be simplified or skipped when model capability makes them unnecessary
11. Communication protocol: standard files listed with purpose and lifecycle
12. Prompt quality checklist present for pre-deployment verification

## CRITICAL: Write results to EVALUATOR_FEEDBACK.md IMMEDIATELY after grading each criterion, not at the end. This prevents data loss if you hit limits.
