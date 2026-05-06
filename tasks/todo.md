# TODO — Architecture v2 Sprint
# Last updated: March 29, 2026 (Session 3 continued)

## Session 3: Agent Updates + Adversarial Verification

### Completed
- [x] Deployed evaluator on ORCHESTRATION.md v5 (Call 1: 3/3 PASS — contract negotiation, context curation, signal routing)
- [x] Deployed evaluator on ORCHESTRATION.md v5 (Call 2: 4/4 PASS — quality gate, post-max, sprint mode, adaptive complexity)
- [x] Deployed evaluator on all 4 agent files (Call 3: 5/5 PASS — contract modes, file I/O, grades against contract)
- [x] Deployed evaluator on cross-document consistency (Call 4: 4/4 PASS — signals, principles, authorities)
- [x] Total adversarial verification: 16/16 PASS
- [x] Updated generator.md: contract proposal mode + execution mode + file I/O
- [x] Updated evaluator.md: contract review mode + grades CONTRACT not plan + file I/O
- [x] Updated planner.md: trimmed 5.9→4.3KB, contract awareness, DOMAIN_GAP signal
- [x] Updated researcher.md: file output, consistent signals
- [x] All agent files within size budget (4.3/3.5/4.1/2.8 KB)
- [x] Updated tasks/lessons.md with lessons 15-18
- [x] EVALUATOR_FEEDBACK.md written with full adversarial audit results
- [x] HANDOFF.md updated with full source catalog, constraints, and verified status

## Session 2: Architecture Rebuild (Completed)
- [x] All 4 source documents read and analyzed
- [x] Architecture v2 designed and built
- [x] ORCHESTRATION.md v5, DELEGATION_FRAMEWORK.md v2, DOCTRINE.md v2 written

## Open Items
- [ ] Full pipeline test — run real task through v2 (classify → plan → contract → generate → evaluate → gate)
- [ ] Stdin piping confirmation — test long prompts after restart
- [ ] Stanford Prompt Report (not yet uploaded)
- [ ] GAN loop automation (P1-3) — manual orchestrator routing still required
- [ ] Source accounting table (P2-14) — partially addressed by HANDOFF source catalog
- [ ] Specialist agents for specific use cases (TBD)
- [ ] Evaluator calibration with few-shot examples per domain
