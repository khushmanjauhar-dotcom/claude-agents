# Using the Multi-Agent Pipeline

## What Is the Pipeline?

When you send a request to your assistant, it can do more than just answer in one shot. The pipeline is a behind-the-scenes team of specialized agents (think of them as focused workers, each with a single job) that collaborate to produce higher-quality results than any single pass could achieve.

Here is the core idea: one agent plans the work, another executes it, and a third reviews the result with fresh eyes. This separation matters because an agent reviewing its own work tends to overlook its own mistakes — the same way a writer benefits from an editor who didn't write the draft. The reviewer acts as an independent quality checker, catching flaws the builder cannot see in its own output.

The pipeline activates automatically when your request is complex enough to benefit from this structured approach. You do not need to use any special syntax, commands, or formatting. Just describe what you need in plain language.

## When Should You Use It?

The pipeline handles two scales of work:

**Tasks** are single deliverables that can be completed in a focused session. Writing a report, analyzing a dataset, drafting a marketing strategy, or creating a detailed comparison — these are all task-scale work. The pipeline will plan it, build it, and review it in one streamlined pass.

**Projects** are larger efforts with multiple deliverables or phases. Building a complete application, conducting research from multiple angles, or developing a strategy with an implementation plan — these benefit from being broken into sprints (smaller, manageable chunks that each get planned, built, and reviewed independently). Sprint outputs are then assembled into the final deliverable.

Use the pipeline when quality matters more than speed. If you need a quick, casual answer, a straight response works fine. But when you want a polished, thorough result — something you would confidently share with others — the pipeline's plan-build-review cycle delivers a noticeably stronger product.

## How to Phrase Your Request

You do not need special syntax to activate the pipeline. Just describe what you want in your own words. The more detail you provide about what you are looking for, the better the result. Here are three ready-to-use examples:

> Write a 1,000-word guide explaining how renewable energy tax credits work for small business owners. Use plain language, include at least three real-world examples, and organize it so someone with no financial background can follow along.

> I need a competitive analysis comparing the top four project management tools for remote teams. Cover pricing, key features, integrations, and ease of use. Present the comparison in a table and end with a recommendation based on a 20-person team with a moderate budget.

> Create a three-phase marketing launch plan for a mobile fitness app targeting adults aged 25-40. Each phase should cover messaging, channels, budget allocation, and success metrics. The plan should be detailed enough that a marketing coordinator could execute it without follow-up questions.

Notice what these prompts have in common: they state the goal, specify the audience, set boundaries on format or length, and describe what a good result looks like. You do not have to hit all of these every time, but the more guidance you give, the more precisely the pipeline can plan and execute.

If the pipeline encounters a topic where it needs deeper knowledge before it can produce quality output, it automatically deploys a researcher agent to gather domain expertise first. This happens seamlessly — you do not need to request it. The researcher investigates the subject, assembles key findings, and hands that knowledge off to the planning stage so your final output is grounded in solid information rather than guesswork.

## What Happens Behind the Scenes

When your request enters the pipeline, it moves through a structured sequence of steps.

First, the system classifies your request. It determines the type of work, whether it is task-scale or project-scale, and whether it already has enough knowledge to proceed or needs to research the topic first.

If the topic requires specialized expertise, the researcher agent investigates it and delivers a focused brief of findings, constraints, and key terminology that informs everything downstream.

Next, a planner agent takes your request (along with any research) and builds a detailed execution plan. This plan includes the exact structure the output must follow, specific success criteria (clear pass-or-fail checkpoints) the result must meet, and a list of things the output must avoid. Think of it as a blueprint precise enough that someone with no background could follow it.

A generator agent then executes that plan, building the actual deliverable piece by piece. Before handing off, the generator checks its own work against every success criterion in the plan.

An evaluator agent then reviews the output with completely fresh eyes. It grades each criterion as pass or fail, citing specific evidence from the output. This evaluator has no stake in the work and no memory of building it, so it catches problems the generator missed.

If the evaluator finds issues, it sends targeted questions back to the generator that force deeper fixes — not surface-level patches. The generator revises and resubmits. This review cycle can happen up to a maximum of three times to ensure quality without endless loops.

Once the evaluator approves, the polished final output is delivered to you.

## What the Signals Mean

As the pipeline runs, agents use routing signals (short status markers) to communicate handoffs between stages. You may see these appear in the output. Here is what each one means:

| Signal | Sent By | What It Means |
|--------|---------|---------------|
| RESEARCH_COMPLETE | Researcher | Background investigation is finished and findings have been handed to the planner. |
| PLAN_COMPLETE | Planner | The execution blueprint is finalized and ready for the generator to build against. |
| IMPLEMENTATION_COMPLETE | Generator | The deliverable has been built and self-checked. It is now moving to quality review. |
| CHANGES_REQUESTED | Evaluator | The review found issues. The generator will receive feedback and revise the work. |
| PHASE_APPROVED | Evaluator | All quality criteria passed. The output is approved and ready for delivery to you. |
