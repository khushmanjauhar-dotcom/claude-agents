# ORCHESTRATOR HANDOFF — GAN Sub-Agent Pipeline Project
# Upload this file to a new Claude chat to continue the project.
# Read this ENTIRE document before responding to the user.
# This document is ITERATIVE — improve it every session.

---

## Architecture

- **Path:** Claude Desktop (Windows) → MCP connector → sub-agents-mcp (Node.js via npx.cmd) → claude.cmd CLI
- **Auth:** OAuth via $20/mo Pro subscription. No API key. No charges.
- **Model:** Claude Opus 4.6, effort: max (verified — see proof section)
- **Orchestrator context:** 1M tokens. **Sub-agent context:** 200K each, fresh every call.
- **Sub-agents CANNOT spawn other sub-agents.**
- **MCP tool call timeout:** ~4 minutes from Claude.ai side. Keep evaluator prompts focused (3-5 criteria per call).

### Config Locations
- MCP config: `C:\Users\kj\AppData\Roaming\Claude\claude_desktop_config.json`
- Settings: `C:\Users\kj\.claude\settings.json`
- Agent definitions: `C:\Users\kj\Downloads\claude-agents\`
- MCP logs: `C:\Users\kj\AppData\Roaming\Claude\logs\mcp-server-sub-agents.log`
- MCP env vars: `CLAUDE_CODE_EFFORT_LEVEL=max`, `LOG_LEVEL=debug`, `EXECUTION_TIMEOUT_MS=600000`

### Hard Constraints
1. **CLI character limit:** ~8,191 chars. Stdin piping fix on disk (`-p -` flag) may eliminate this after restart. Until confirmed, use file-handoff for prompts over ~6,000 chars.
2. **Agent .md file size:** ~4,000 bytes target (Boris rule: every line must earn its place). Current sizes: planner 4.3KB, generator 3.5KB, evaluator 4.1KB, researcher 2.8KB.
3. **MCP tool timeout:** ~4 minutes from Claude.ai. Evaluator calls must be scoped to 3-5 criteria max per call.
4. **Sub-agent quota:** Shared 5-hour rolling window with Claude.ai chat and Claude Code. Plan usage strategically. Rate limit resets noted in MCP logs.
5. **GAN feedback loop:** Max 3 revision cycles. Hard cap. After 3: present best version + evaluator feedback, user decides.
6. **Context curation:** Each agent sees ONLY what its role requires. Evaluator never sees the plan. Generator never sees research briefs.

### Proof Chain (all verified with server-side evidence)
- Model: `modelUsage: {"claude-opus-4-6": {...}}` in API billing response
- Effort: `EFFORT_ENV_VAR: 'max'`, `EFFORT_IN_SPAWN_ENV: 'max'` in spawn debug logs
- Extended thinking: `type:"thinking"` blocks with cryptographic `signature` fields
- Subscription: `apiKeySource:"none"`, `rateLimitType:"five_hour"`

---

## Source Documents (these ARE the design — not reference)

The architecture is built from these documents. They are not inspiration. They are the engineering spec.

### 1. Anthropic Harness Design Paper (Mar 24, 2026)
- **File:** `Harness_design_for_long-running_application_development___Anthropic.pdf` (23 pages)
- **Status:** PRIMARY BLUEPRINT. The single most important source document.
- **What it gave us:**
  - Three-agent architecture: planner → generator → evaluator (p. 7)
  - Contract negotiation: "Before each sprint, the generator and evaluator negotiated a sprint contract: agreeing on what 'done' looked like" (p. 7)
  - Planner stays at product level: "the concern that if the planner tried to specify granular technical details upfront and got something wrong, the errors in the spec would cascade" (p. 7)
  - Evaluator calibration: "I watched it identify legitimate issues, then talk itself into deciding they weren't a big deal and approve the work anyway" (p. 13)
  - Adaptive complexity: "every component in a harness encodes an assumption about what the model can't do on its own" (p. 13)
  - Sprint construct and when to remove it (p. 14)
  - Communication via files: "one agent would write a file, another agent would read it" (p. 8)
  - Hard threshold evaluation: "Each criterion had a hard threshold, and if any one fell below it, the sprint failed" (p. 12)
  - The evaluator is worth the cost when the task sits beyond solo capability (p. 14)
  - The space of harness combinations moves as models improve, not shrinks (p. 18)

### 2. Building Effective AI Agents (Anthropic)
- **File:** `Building_Effective_AI_Agents__Anthropic.md`
- **What it gave us:**
  - Workflow patterns: routing, orchestrator-workers, evaluator-optimizer, parallelization
  - "Find the simplest solution possible, and only increase complexity when needed"
  - Evaluator-optimizer pattern: "one LLM call generates a response while another provides evaluation and feedback in a loop"
  - Agent-computer interface design: tool documentation matters as much as prompts
  - Three core principles: simplicity, transparency, careful ACI design

### 3. Effective Harnesses for Long-Running Agents (Anthropic, Nov 2025)
- **File:** `Effective_harnesses_for_long-running_agents__Anthropic.md`
- **What it gave us:**
  - Initializer + coding agent pattern (two-agent predecessor to our three-agent system)
  - Incremental progress: work one feature at a time
  - Fresh context windows: "each new session begins with no memory of what came before"
  - Progress files and git-based state management
  - Feature list with JSON status tracking (passes: true/false)
  - Four failure modes table: premature completion, undocumented bugs, untested features, environment confusion

### 4. GAN Architecture (Goodfellow et al. / Wikipedia)
- **File:** `Generative_adversarial_network_-_Wikipedia.md`
- **What it gave us:**
  - Core adversarial dynamic: "the generator is not trained to minimize the distance to a specific target, but rather to fool the discriminator"
  - Two-player zero-sum game: generator's gain is discriminator's loss
  - The discriminator evaluates candidates without knowing the generator's strategy
  - Evolutionary arms race analogy: both networks improve through competition
  - Applied to our system: the generator doesn't match a reference — it satisfies the evaluator's rubric. The evaluator doesn't check against a known-good output — it grades independently.

### 5. Context Engineering Diagram (Image 1)
- **What it gave us:**
  - The curation arrow: from "possible context" to "context window" — not everything goes in
  - Agent context window structure: system prompt + selected docs + memory file + selected tools + user message + history
  - The distinction between prompt engineering (single-turn, everything in window) and context engineering (multi-turn, curation required)

### 6. Harness Comparison Table (Image 2)
- **What it gave us:**
  - Four harness types mapped to our three modes: coding harness → task, dark factory → sprint, auto research → research, orchestration → orchestrator role
  - Each type has different: optimization target, input, output, quality gate, key precondition, tools

### Other Sources Operationalized:
- **Boris Cherny:** Plan-first, 2.5k token CLAUDE.md, self-improvement loop, verification-before-done, demand elegance, every line earns its place
- **Karpathy/Andrew:** Task vs project scale, acceptance criteria, constraint architecture, taxonomy-first, metric+guardrail
- **Five primitives:** Self-contained problems, acceptance criteria, constraints, decomposition, evaluation design
- **Five divergences + Two architectures:** Fresh context, structured artifacts, progressive disclosure
- **Four skills:** Specification engineering, context-without-intent anti-pattern (Klarna)
- **Ralph Wiggum method:** One item per loop, primary window as scheduler

---

## What's Deployed

### 3 Architecture Documents (all verified by adversarial evaluator — 16/16 PASS)
| File | Version | Purpose |
|------|---------|---------|
| ORCHESTRATION.md | v5 | 8-step pipeline, 3-mode classification, contract negotiation, 12-signal routing, context curation, adaptive complexity, sprint/research protocols |
| DELEGATION_FRAMEWORK.md | v2 | Decision authority, priority hierarchy, quality thresholds, 10 failure modes, context curation authority, contract authority |
| DOCTRINE.md | v2 | 14 principles, 12 anti-patterns, prompting/evaluation/harness doctrine |

### 4 Core Agents (all verified by adversarial evaluator — 5/5 PASS)
| Agent | Size | Role | Signals |
|-------|------|------|---------|
| planner.md | 4.3KB | Phase 0 assessment, five primitives, contract-aware criteria, spec-grade plans | PLAN_COMPLETE, DOMAIN_GAP |
| generator.md | 3.5KB | Two modes: contract proposal + execution. File I/O. Root-cause on feedback. | CONTRACT_PROPOSED, IMPLEMENTATION_COMPLETE, DOMAIN_GAP, ESCALATION |
| evaluator.md | 4.1KB | Two modes: contract review + output grading. Grades against CONTRACT not plan. | CONTRACT_REVIEWED, PHASE_APPROVED, CHANGES_REQUESTED |
| researcher.md | 2.8KB | Domain bootstrapping. Structured briefs to RESEARCH_BRIEF.md. | RESEARCH_COMPLETE |

### Task Management
- `tasks/todo.md` — Checkable items. Update every session.
- `tasks/lessons.md` — 18 lessons with prevention rules across 3 sessions.

### Pipeline Files
| File | Purpose | Lifecycle |
|------|---------|-----------|
| CURRENT_PLAN.md | Planner's output | Created Step 2, lives until task complete |
| CURRENT_CONTRACT.md | Agreed contract between generator and evaluator | Created Step 3, lives until task complete |
| GENERATOR_OUTPUT.md | Generator's deliverable | Created Step 4, overwritten each cycle |
| EVALUATOR_FEEDBACK.md | Evaluator's assessment | Created Step 5, overwritten each cycle |
| RESEARCH_BRIEF.md | Researcher's output | Created Step 1, overwritten per request |
| SPRINT_N_OUTPUT.md | Approved sprint output (sprint mode) | Created on approval, never overwritten |
| SPRINT_CONTEXT.md | Curated accumulated context (sprint mode) | Updated each sprint transition |

### Other Files
- `USER_GUIDE.md` — First pipeline deliverable (14/14 PASS). Keep as proof.
- `HANDOFF.md` — This file. Iterative session continuity.
- Deletable: `TASK_REWRITE_*.md`, `LESSONS_LEARNED.md`

---

## How the Pipeline Works (v2)

```
User request
  → STEP 0: Orchestrator classifies (shape × scale × expertise)

  MODE SELECTION:

  TASK MODE (single pass):
    → [STEP 1 if DOMAIN_GAP: Researcher → RESEARCH_BRIEF.md]
    → STEP 2: Planner → CURRENT_PLAN.md (PLAN_COMPLETE)
    → STEP 3: Contract negotiation:
        Generator reads plan → proposes contract → CURRENT_CONTRACT.md (CONTRACT_PROPOSED)
        Evaluator reviews contract (CONTRACT_REVIEWED)
        Orchestrator declares CONTRACT_AGREED
    → STEP 4: Generator executes → GENERATOR_OUTPUT.md (IMPLEMENTATION_COMPLETE)
    → STEP 5: Evaluator grades against CONTRACT → EVALUATOR_FEEDBACK.md
        → PHASE_APPROVED or CHANGES_REQUESTED
    → STEP 6: Quality gate: scoring fn + orchestrator judgment
    → STEP 7: If CHANGES_REQUESTED: feedback loop (max 3 cycles)
    → STEP 8: Present to user

  SPRINT MODE (multi-chunk):
    → STEP 2: Planner → multi-sprint spec
    → For each sprint N:
        → STEP 3: Contract negotiation
        → STEP 4: Generator → sprint deliverable
        → STEP 5: Evaluator → grade
        → STEP 6-7: Quality gate + feedback loop
        → Save SPRINT_N_OUTPUT.md, curate SPRINT_CONTEXT.md
    → Synthesis: integrate all sprint outputs → evaluate integration

  RESEARCH MODE (knowledge synthesis):
    → Researcher → RESEARCH_BRIEF.md → orchestrator evaluates completeness
    → If gaps: Researcher again with refined questions
    → If complete: present or feed into task/sprint mode
```

### Complete Signal Routing Table (12 signals)
| Signal | Emitted By | Next Action |
|--------|-----------|-------------|
| DOMAIN_GAP | Any agent | Pause pipeline → researcher → resume |
| RESEARCH_COMPLETE | Researcher | Pass brief to planner (Step 2) |
| PLAN_COMPLETE | Planner | Write plan → begin contract (Step 3) |
| CONTRACT_PROPOSED | Generator | Route to evaluator for review |
| CONTRACT_REVIEWED | Evaluator | If gaps: one revision. If clean: CONTRACT_AGREED |
| CONTRACT_AGREED | Orchestrator | Deploy generator for execution (Step 4) |
| IMPLEMENTATION_COMPLETE | Generator | Route to evaluator (Step 5) |
| CHANGES_REQUESTED | Evaluator | If <3 cycles: feedback to generator. If =3: escalate |
| PHASE_APPROVED | Evaluator | Quality gate (Step 6) → present or next sprint |
| SPRINT_COMPLETE | Quality gate | Save output, curate context, advance |
| ESCALATION | Any agent | Surface to user with context |
| ERROR/TIMEOUT | Any agent | Log → retry simplified → escalate with partial output |

### Context Curation Protocol
| Agent | Receives | Does NOT Receive |
|-------|----------|-----------------|
| Researcher | Domain gap description, prior briefs | Pipeline state, other agents' output |
| Planner | User request, research brief, prior sprint outputs | Evaluator feedback, generator output |
| Generator | Plan, contract, evaluator feedback (if loop), sprint context | Research briefs, planner internals |
| Evaluator | Contract, generator output | Plan, research briefs, prior evaluator feedback, sprint history |

---

## Lessons Learned (18 total — prevent these)

1. Reading ≠ operationalizing. Each source must change a prompt or be marked N/A.
2. Decompose user prompts into numbered checklists BEFORE executing.
3. Answer architectural questions — "TBD" is not an answer.
4. Substituting activity for progress. Audit against instructions before marking done.
5. Diagnose sub-agent failures and adapt (file handoff), don't abandon.
6. Preserve source language intensity. "Ruthlessly iterate" ≠ "iteratively improve."
7. Track own work with Boris task management. Non-negotiable.
8. Context about the user matters — search past chats when referenced.
9. Agent file bloat kills deployability. Keep under ~4,000 bytes.
10. Three-layer doc separation: DOCTRINE (why) / ORCHESTRATION (how) / DELEGATION (who decides).
11. Sub-agent quota is shared. Plan strategically, batch verification.
12. Stdin piping fix needs restart to activate.
13. Multi-round auditing finds what self-review misses. Minimum 2 rounds.
14. Signal routing needs a lookup table, not just sequential steps.
15. Sources ARE the design, not reference. Build what they describe.
16. Scope evaluator calls to ONE document or 3-5 criteria per call (4-min timeout).
17. Sub-agent quota burns even on failure. Instruct early writes.
18. Do non-sub-agent work while rate-limited. Don't wait.

---

## First Actions in a New Session

1. Read this document completely.
2. Read `tasks/todo.md` and `tasks/lessons.md`.
3. Ask the user what they want to work on.
4. Decompose their request into a numbered checklist before executing.
5. Classify: shape × scale × expertise.
6. Route through the pipeline (or handle directly if simple).
7. At session end, produce an updated HANDOFF.md.

---

## Current Status (as of Session 3, March 29, 2026)

### Architecture v2: COMPLETE AND VERIFIED
- ORCHESTRATION.md v5: 16/16 PASS (adversarial evaluator, 4 calls)
- All 4 agent files: 5/5 PASS (adversarial evaluator, contract-aware)
- Cross-document consistency: 4/4 PASS (signals, principles, authorities)
- Total adversarial verification: 25/25 PASS

### Open Items
- [ ] **Full pipeline test** — run a real task through v2 pipeline end-to-end (classify → plan → contract → generate → evaluate → gate)
- [ ] **Stdin piping confirmation** — test long prompts after restart to confirm CLI limit elimination
- [ ] **Stanford Prompt Report** — user referenced, not uploaded
- [ ] **GAN loop automation (P1-3)** — the evaluate→feedback→regenerate loop still requires manual orchestrator routing
- [ ] **Source accounting table (P2-14)** — partially addressed by source catalog above
- [ ] **Specialist agents** — to be created when specific use cases emerge
- [ ] **Evaluator calibration** — few-shot examples per domain needed as use cases arise
