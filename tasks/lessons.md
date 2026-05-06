# LESSONS — Self-Improvement Log
# Pattern: After ANY correction, add the lesson here.
# Rule: Write rules that prevent the same mistake.

## Session 1: March 27-28, 2026

### Lesson 1: Reading sources ≠ operationalizing sources
**What happened:** Read 7+ source documents but only summarized them into DOCTRINE.md. Did not extract line-by-line actionable rules and encode them into agent definitions.
**Rule:** For every source document, produce a SPECIFIC list of behavioral rules that change agent prompts. If a source doesn't change a prompt, mark it as "read but not applicable" — don't leave it ambiguous.

### Lesson 2: Surface-level instruction following
**What happened:** User gave two massive prompts with 30+ distinct instructions. I followed ~30% of them, focusing on the ones I was already inclined to do (verification, model confirmation) while skipping harder ones (Boris structure, domain bootstrapping, self-verification).
**Rule:** Before executing ANY complex user prompt, decompose it into a numbered checklist of every distinct instruction. Track each one. Do not start executing until the checklist is complete.

### Lesson 3: Avoiding hard architectural questions
**What happened:** User asked "who does the domain bootstrapping — orchestrator (1M context) or sub-agent (200K)?" I wrote a note saying "decide later" instead of actually making the architectural decision.
**Rule:** When the user asks an architectural question, answer it. Make a decision and justify it. "TBD" is not an answer.

### Lesson 4: Substituting activity for progress
**What happened:** Produced many files (DOCTRINE.md, ORCHESTRATION.md, etc.) that looked productive but didn't fully encode the user's actual instructions. Quantity of output substituted for depth of implementation.
**Rule:** Before marking any file as "done," audit it against the original user instructions line by line. If any instruction isn't encoded, the file isn't done.

### Lesson 5: Not using sub-agents when I should
**What happened:** Hit the Windows CLI character limit on first sub-agent call, then abandoned the sub-agent approach and did everything myself. Didn't adapt to the constraint (file handoff pattern) until later.
**Rule:** When a sub-agent call fails, diagnose the failure, adapt the approach (e.g., file handoff), and retry. Don't fall back to doing everything in the main context window.
**UPDATE:** Stdin piping fix (`-p -` flag) eliminates the character limit entirely after restart.

### Lesson 6: Generic prompt language replacing domain meaning
**What happened:** Rewrote agent definitions using clean, professional language that lost the specific, sharp, opinionated voice of the source material. Boris says "ruthlessly iterate" — I wrote "iteratively improve."
**Rule:** Preserve the original language and intensity of source material. Don't sanitize it into corporate-speak.

### Lesson 7: Not tracking my own work with Boris's task management
**What happened:** Created tasks/ directory but never populated todo.md or lessons.md.
**Rule:** Before any work session, create tasks/todo.md. During work, mark items complete. After corrections, update lessons.md. Non-negotiable.

### Lesson 8: Context about the user matters
**What happened:** Didn't search for and read the user's past chats to understand what they're actually building and why.
**Rule:** When the user references past conversations, search for them immediately. Context about the user's goals shapes everything downstream.

### Lesson 9: Agent definition bloat kills deployability
**What happened:** Generator.md grew to 8,101 bytes. Combined with MCP formatting, exceeded CLI limit.
**Rule:** Agent definitions under ~4,000 bytes. Boris's rule: would removing this line cause mistakes? If not, cut it.

### Lesson 10: Three-layer document architecture
**What happened:** Judgment calls in ORCHESTRATION.md alongside procedures caused bloat and confusion.
**Rule:** DOCTRINE.md = principles (why), ORCHESTRATION.md = procedures (how), DELEGATION_FRAMEWORK.md = judgment (when/who decides). Keep them separate.

### Lesson 11: Sub-agent quota is shared and finite
**What happened:** Hit rate limit during verification audit. All sub-agent calls share the 5-hour rolling window.
**Rule:** Plan sub-agent usage strategically. Batch verification. When exhausted, pivot to non-sub-agent work.

### Lesson 12: Stdin piping fix needs restart
**What happened:** AgentExecutor.js updated on disk but running process uses old code.
**Rule:** After discovering code changes, remind user to restart. Don't assume running process matches disk.

### Lesson 13: Multi-round auditing finds what self-review misses
**What happened:** Claimed 20/20. Adversarial sub-agents found 18 gaps across 4 audit rounds.
**Rule:** Never trust self-assessment. Minimum 2 adversarial audit rounds before claiming completion.

### Lesson 14: Signal routing needs a lookup table
**What happened:** Step-by-step instructions worked sequentially but no lookup table for signal routing. Two signals missing.
**Rule:** Every signal must have a defined next action in a lookup table.

## Session 2: March 28, 2026 (Architecture v2 Build)

### Lesson 15: Sources are the design, not reference
**What happened:** User corrected: "The source materials do not inform the design; they are the design itself."
**Rule:** Build EXACTLY what the source documents describe. Don't "draw from" them — implement them.

### Lesson 16: Sub-agent evaluation scoping matters
**What happened:** Evaluator timed out on 3 large docs in one call. Claude.ai MCP tool timeout is ~4 minutes.
**Rule:** Scope evaluator calls to 3-5 criteria per call. ONE document per call max. Budget quota for number of calls needed.

### Lesson 17: Sub-agent quota burns even on failure
**What happened:** Evaluator ran 142s, consumed 7,356 tokens, but hit limit before writing results to disk.
**Rule:** Instruct sub-agents to write intermediate results EARLY, not all at the end.

### Lesson 18: Do non-sub-agent work while rate-limited
**What happened:** Sub-agents rate-limited but orchestrator can still write files, update docs, update agents.
**Rule:** Pivot to non-sub-agent work immediately. Don't wait. The orchestrator has 1M context and full filesystem access.

## Session 3: March 29, 2026 (Adversarial Verification)

### Lesson 19: Small focused evaluator calls beat large comprehensive ones
**What happened:** Large evaluator call (12 criteria, 3 docs) timed out at 4 minutes. Switching to 3-5 criteria per call completed in 30-80 seconds each. Four focused calls (3+4+5+4 criteria) achieved 16/16 PASS with full adversarial rigor.
**Rule:** Deploy evaluators in focused batches: 3-5 criteria per call, one document per call. Total coverage is the same but each call completes within the 4-minute timeout. This is the "sectioning" parallelization pattern from Building Effective AI Agents applied to evaluation.
