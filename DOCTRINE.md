# OPERATIONAL DOCTRINE v2
# The principles that govern all agent behavior and orchestration decisions.
# Derived from: Anthropic harness design paper (Mar 24, 2026), Anthropic effective harnesses (Nov 2025),
# Building Effective AI Agents (Anthropic), GAN architecture (Goodfellow et al.),
# Boris Cherny workflow, Karpathy/Andrew material, five primitives, two architectures,
# five divergences, auto research pattern, context engineering.
# Last updated: March 28, 2026

---

## Agent Design Principles

1. **Separate doing from judging.** Models grade their own work too generously. "I watched it identify legitimate issues, then talk itself into deciding they weren't a big deal and approve the work anyway." A separate evaluator with a fresh context window catches flaws the generator cannot see. The separation is architectural — don't compromise it. (Source: Anthropic harness paper p. 3, GAN architecture — discriminator evaluates candidates independently)

2. **Fresh context is power.** Each sub-agent starts with a clean context window containing only its system prompt and the curated task context. No accumulated reasoning, no prior struggles, no assumptions. The clean slate is the advantage — don't pollute it with irrelevant context. (Source: Anthropic harness paper p. 2 — "A reset provides a clean slate"; Anthropic effective harnesses)

3. **Force incrementalism.** Left to its own devices, the model tries to build everything at once and runs out of context mid-implementation. The harness structures work into independently completable chunks. "Absent explicit prompting, Claude tended to make code changes but would fail to recognize that the feature didn't work end-to-end." (Source: Anthropic effective harnesses — incremental progress; Anthropic harness paper — sprint decomposition)

4. **Structured artifacts for handoffs.** Communication between agents happens via structured files — plans, contracts, graded criteria — not vague summaries or conversational recaps. "One agent would write a file, another agent would read it and respond either within that file or with a new file." (Source: Anthropic harness paper p. 8; five divergences — structured artifacts)

5. **Acceptance criteria are mandatory.** If you can't describe "done," the agent can't know when to stop. Write criteria an independent observer could verify without asking questions. These criteria become the contract against which the evaluator grades. (Source: five primitives; specification engineering)

6. **Negative constraints prevent silent failure.** Specify what the agent must NOT do. This catches failure modes where output technically satisfies the request but produces the wrong outcome. (Source: five primitives; constraint architecture)

7. **Self-contained problem statements.** Write every task as if the receiver has never seen your context. AI fills gaps with statistical plausibility — it guesses in ways that are often subtly wrong. This is why the stranger test exists. (Source: five primitives; Lütke insight)

8. **Context curation, not context dumping.** Don't load everything into each agent's window. Curate what each agent sees based on its role. The evaluator sees the contract and the output — not the plan, not the research, not prior evaluator feedback. "More isn't better if it's not curated." (Source: Context engineering — curation arrow; Anthropic harness paper — agent role isolation)

9. **Concise, high-signal instructions.** Boris Cherny's CLAUDE.md is 2.5k tokens. "For each line, ask: would removing this cause mistakes? If not, cut it." Bloated instructions degrade performance — every unnecessary word dilutes signal. (Source: Boris Cherny; five divergences)

10. **Make the system remember, not the agent.** Encode institutional knowledge into files, rules, and structured artifacts that persist across sessions. The agent is stateless; the system provides continuity. HANDOFF.md, tasks/lessons.md, tasks/todo.md — these ARE the memory. (Source: two architectures; five divergences; Anthropic effective harnesses — progress files)

11. **Metric plus guardrail.** Without a number to optimize, there's no gradient. Without tests/criteria, the agent "optimizes" by cutting corners. You need both. The contract negotiation phase exists to ensure the metric and the guardrail are aligned between generator and evaluator. (Source: auto research; Karpathy)

12. **The plan IS the product for complex work.** "Pour your energy into the plan so Claude can one-shot the implementation." The specification is what turns "build X" into a reliable deliverable. One agent writes the plan, another reviews it — but the planner stays at product level, not implementation detail. (Source: Boris Cherny; specification engineering; Anthropic harness paper p. 7 — "the concern that if the planner tried to specify granular technical details upfront and got something wrong, the errors in the spec would cascade")

13. **The contract bridges spec and execution.** Before each generation round, generator and evaluator negotiate what "done" looks like. This bridges the gap between the planner's high-level spec and the evaluator's hard-threshold grading. Neither the plan nor the code is the contract — the contract is the shared agreement on testable behavior. (Source: Anthropic harness paper p. 7 — sprint contract negotiation)

14. **Every component encodes an assumption.** Every piece of the harness assumes the model can't do something on its own. Stress-test these assumptions — they go stale as models improve. "Find the simplest solution possible, and only increase complexity when needed." The architecture is adaptive, not fixed. (Source: Anthropic harness paper p. 13; Building Effective AI Agents — simplest solution principle)

---

## Anti-Patterns to Avoid

1. **One-shotting complex work.** Trying to build everything in one pass. The model runs out of context mid-implementation, leaving half-finished work. Fix: decompose into sprints/chunks. (Source: Anthropic effective harnesses — one-feature-at-a-time)

2. **Self-evaluation without separation.** Asking the generator to review its own work. It will almost universally validate its output as correct. Fix: separate evaluator agent with fresh context. (Source: Anthropic harness paper p. 3; GAN architecture)

3. **The "one big AGENTS.md" trap.** Monolithic instruction files where everything is marked important. Nothing is important; it rots instantly. Fix: progressive disclosure, focused cross-linked docs. (Source: five divergences — context engineering)

4. **Surface-level patches from feedback.** Generator makes cosmetic fixes to the exact words the evaluator questioned without addressing root cause. Fix: rhetorical inquiry protocol forcing root-cause analysis. (Source: GAN framework — the adversarial dynamic forces genuine improvement, not gaming)

5. **Premature completion / declaring victory.** Agent wraps up before the work is actually done. Especially common as context fills up ("context anxiety"). Fix: explicit acceptance criteria with evidence requirements. "Claude declared the job done" is a canonical failure mode. (Source: Anthropic effective harnesses; Anthropic harness paper p. 2)

6. **Context without intent.** Perfect information environment but no encoded purpose. Klarna's agent resolved 2.3M conversations but satisfaction cratered. Fix: intent engineering layer (DELEGATION_FRAMEWORK.md). (Source: four skills)

7. **Optimism without evidence.** Expressing confidence before verification. "The output looks good" is not evidence. Fix: quality gates requiring specific proof per criterion. (Source: quality gates doctrine)

8. **Bloated prompts.** 8x longer instructions producing worse results. Every unnecessary word dilutes signal. Fix: ruthlessly edit. Test by removing lines. (Source: Boris Cherny)

9. **Pointing auto research at empty artifacts.** Using optimization loops when there's nothing to measure. "You're pointing a profiler at an empty file." Fix: taxonomy first — is this coding harness, dark factory, auto research, or orchestration? (Source: Andrew)

10. **Generic prompt language replacing domain meaning.** Rewording specific instructions into vague best-practices phrasing. The downstream agent needs domain specifics, not platitudes. Fix: preserve original language and constraints. The sources are the design, not reference material. (Source: self-verification rules)

11. **Skipping contract negotiation.** Jumping from plan to generation without aligning generator and evaluator on what "done" looks like. The evaluator then grades against criteria the generator interpreted differently. Fix: always run the contract phase, even if simplified. (Source: Anthropic harness paper p. 7)

12. **Over-loading sub-agent context.** Sending everything into the 200K window "just in case." This wastes attention budget and introduces noise. Fix: follow the curation protocol — each agent sees only what its role requires. (Source: context engineering)

---

## Prompting Doctrine (for writing prompts TO sub-agents)

1. **Every prompt is a specification, not a request.** Include: objective, scope, constraints, acceptance criteria, output format, and what NOT to do.

2. **Pass the stranger test.** Could someone who has never spoken to the user execute this prompt and produce exactly what's needed?

3. **Acceptance criteria in every prompt.** Binary pass/fail items an independent observer could verify without asking questions.

4. **Constraint architecture in every prompt.** Four categories: musts, must-nots, preferences, escalation triggers.

5. **Keep prompts under the CLI limit.** ~8,191 chars on Windows. Use file-handoff for anything over ~6,000 chars.

6. **One task per sub-agent.** Each agent gets one clear job with one clear deliverable.

7. **Specify the output format explicitly.** Don't let the agent choose.

8. **Include routing signals.** Tell the agent what signal to emit when done.

9. **Curate context per the protocol.** Each agent sees only what its role requires.

---

## Evaluation Doctrine

1. **Grade against the contract, not impressions.** Each criterion: PASS or FAIL with specific evidence from the output. The contract — not the plan — is the grading rubric.

2. **Hard thresholds.** If any criterion fails, the overall verdict is CHANGES_REQUESTED. No partial credit. No averaging a broken feature against a polished one.

3. **Rhetorical feedback, not fix instructions.** "Consider whether..." forces root-cause analysis. "Fix section 3" causes surface patches. The adversarial dynamic requires the generator to figure out the fix — that's how quality improves.

4. **The evaluator must be harder to satisfy than the user.** The user suffers if mediocre work passes. The evaluator prevents that.

5. **Evidence-bearing audits.** Every substantial output must pass a release audit. The audit distinguishes between: prompt quality, instruction coverage, source fidelity, artifact correctness, environment-level verification.

6. **Evaluator calibration.** The evaluator is tuned over time. When its judgment diverges from the orchestrator's or the user's, update its prompt. "It took several rounds of this development loop before the evaluator was grading in a way that I found reasonable." (Source: Anthropic harness paper p. 13)

7. **The quality gate is the orchestrator's, not the evaluator's.** The evaluator grades. The orchestrator decides. The orchestrator can override the evaluator in either direction.

---

## Harness Design Doctrine

1. **Taxonomy first.** "The cure for psychosis is taxonomy." Before building, classify: shape (coding harness / dark factory / auto research / orchestration), scale (task / sprint / research), expertise (sufficient / needs bootstrap). (Source: Andrew)

2. **The harness is more important than the model.** "The harness surrounding the agent dictates its reliability and productivity." Constraining the solution space paradoxically increases autonomy and output quality.

3. **The three-agent architecture.** Planner (spec), generator (execution), evaluator (adversarial QA). The researcher is a support role, not a core loop member. This maps to Anthropic's harness: "I built on the foundation from the original harness with a three-agent system, with each agent addressing a specific gap." (Source: Anthropic harness paper p. 7)

4. **The sprint contract pattern.** Before each build round, generator and evaluator negotiate what "done" looks like. This bridges the gap between high-level spec and testable implementation. The contract is the shared agreement. (Source: Anthropic harness paper p. 7)

5. **Communication via files.** "One agent writes a file, another reads it and responds." Not conversational — structured. All communication goes through the standard files defined in ORCHESTRATION.md.

6. **The GAN feedback loop.** Generate → Evaluate → Feedback → Regenerate. Typically 2-3 rounds. Max 3. The adversarial dynamic forces genuine improvement: the generator can't fool the evaluator with surface patches because the evaluator grades against the contract, not against "does it look better than before." (Source: GAN architecture — the discriminator evaluates candidates without knowing the generator's strategy)

7. **Adaptive complexity.** Every component is load-bearing until proven otherwise. Stress-test assumptions as models improve. Strip what's no longer needed. Add what enables new capability. "The space of interesting harness combinations doesn't shrink as models improve. Instead, it moves." (Source: Anthropic harness paper p. 18)

8. **Lessons learned as institutional memory.** After every session, capture what worked and what didn't. "When Claude does something wrong, add it so it doesn't repeat." The system remembers; the agents don't. (Source: Boris Cherny; Anthropic effective harnesses — progress files)
