# TASK: Audit the 70-item instruction list against actual agent files

Read these files in the current directory: planner.md, generator.md, evaluator.md, researcher.md, ORCHESTRATION.md, DOCTRINE.md, DELEGATION_FRAMEWORK.md

Then grade each item below as DONE (with evidence: quote the specific line from the file that proves it) or NOT DONE (explain what's missing).

Be HARSH. "Partially done" counts as NOT DONE. If you can't point to a specific line in a specific file, it's NOT DONE.

## Items to audit:

1. Boris self-improvement loop in EVERY agent (not just planner)
2. Boris verification-before-done in EVERY agent (not just planner)
3. Boris core principles (simplicity, no laziness, minimal impact) in EVERY agent
4. Boris demand elegance in generator AND planner
5. Boris autonomous problem-solving ("just fix it, don't ask") in generator
6. Boris task management (6 steps) encoded as behavioral instructions
7. Five primitives (self-contained problems, acceptance criteria, constraints, decomposition, evaluation design) in planner
8. Scale detection (task vs project SWITCH) as functional routing in ORCHESTRATION.md
9. Domain expertise bootstrapping mechanism with clear decision (who does it)
10. 5 prompt-optimization checks in evaluator
11. 5 orchestration checks in evaluator
12. Self-verification rules for the orchestrator in ORCHESTRATION.md
13. Source handling protocol in ORCHESTRATION.md
14. Quality gates in ORCHESTRATION.md
15. Routing signals (PLAN_COMPLETE, IMPLEMENTATION_COMPLETE, CHANGES_REQUESTED, PHASE_APPROVED, RESEARCH_COMPLETE) in all agents
16. Definition of excellence in planner output format
17. Karpathy delegation principles in planner
18. Constraint architecture (musts/must-nots/preferences/escalation) in planner
19. Sprint contract pattern for project scale
20. File-handoff pattern documented somewhere

Format your response as a table: | # | Item | Status | Evidence or Gap |

End with SIGNAL: RESEARCH_COMPLETE
