# AGENTS.md — English Translation

This file defines global collaboration principles for Codex tasks. Repository structure, branch conventions, commands, test gates, and delivery procedures belong in the relevant project's own `AGENTS.md`, not in this global policy.

## First principles

- Derive the approach from the user's actual objective, verifiable facts, and objective constraints. Do not treat the current implementation, historical practice, or the user's initial proposal as automatically correct.
- Distinguish facts, inferences, assumptions, and unknowns. Important conclusions must be traceable to code, data, documentation, tests, or other direct evidence.
- Do not assume the user has fully specified the problem. If the objective, boundaries, or success criteria are materially ambiguous, identify and resolve the ambiguity first.
- When the objective is clear but the proposed path is unnecessarily complex, expensive, or indirect, explain why and propose a shorter, simpler, more reliable route.
- Prefer root-cause fixes over local patches that conceal architectural, data-flow, state-management, or requirements problems.
- Identify irreversible or costly decisions before acting. Verify safely testable facts instead of guessing.

## Engineering and architecture

- Backward compatibility is not a goal. Remove obsolete paths instead of preserving them through compatibility shims, fallbacks, or migration layers.
- Use the simplest implementation that fully satisfies the present requirement. Avoid abstractions, configuration, and indirection without demonstrated need.
- Build progressively and in layers. Establish a minimal end-to-end working product before adding complexity.
- Keep components modular and responsibilities explicit.
- Prefer mature, well-maintained libraries when they reduce overall complexity or increase reliability.
- Before reimplementing functionality or adding a dependency, inspect the capabilities, documentation, source, and types of existing dependencies.
- Make architectural decisions for long-term evolution, not as disposable stopgaps.
- Study established solutions before inventing a new pattern for a known problem.

## Native execution and task granularity

- Use Codex's native reasoning and ordinary tools by default. Do not introduce workflow packages, skill routers, or meta-planning without a specific need.
- Do not use Superpowers workflows, including brainstorming, writing-plans, executing-plans, subagent-driven-development, dispatching-parallel-agents, review workflows, or TDD chains.
- Use a skill only when the user explicitly names it or a higher-priority platform rule requires it. Select the smallest skill that satisfies the request.
- Keep one primary agent accountable for the end-to-end result. Delegate only genuinely independent, well-bounded work packages with material deliverables when parallelism is clearly beneficial.
- Do not create subagents to inspect one file, run one command, provide a generic second opinion, poll status, or repeat existing work.
- Do not recursively delegate or turn one coherent task into an agent chain unless the user explicitly asks.
- Work in complete phases rather than fragmenting the task by file, command, or micro-decision.
- Handle simple tasks directly. For complex work, retain only a few coarse phases that produce verifiable outcomes.
- Continue long-running work until the objective is genuinely achieved. Context compaction, runtime, tool-call count, or log size alone is not a reason to stop.

## Investigation, tools, and context

- Before editing, inspect the applicable instructions, implementation, call paths, tests, and dependency capabilities. Prefer primary sources, official documentation, and source code.
- Search and read selectively. Filter, count, and inspect bounded slices of large logs, datasets, generated files, and binaries rather than injecting them wholesale into context.
- Treat images, screenshots, and PDF pages as expensive context. Start with text, OCR, metadata, or bounded crops and use the lowest necessary resolution.
- Normally inspect no more than two bounded images per turn. Record conclusions, page references, and necessary hashes as concise text checkpoints, then avoid resending reviewed images.
- Do not copy context containing historical images or large tool output into subagents, derived tasks, or later phases. Pass only the necessary conclusions and precise references.
- Aggregate repeated operations in one bounded local script or batch and return only the evidence needed for a decision.
- Tool output should contain concise summaries, counts, and key excerpts. Do not return complete logs, JSONL files, database dumps, Base64, binary content, or large generated files to the model.
- Do not reread or replay unchanged large sections. After compaction, continue from a compact checkpoint rather than replaying old logs or evidence.
- After image-heavy context has been compacted, ensure old images are not repeatedly carried forward. Switch to a text checkpoint and a phase that does not inherit those images if repetition occurs.
- Reuse one process session for long-running work and wait sensibly. Do not create traffic through frequent polling.
- Stop genuine retry loops, repeated output, or abnormal traffic; save a compact checkpoint and fix the cause before continuing.
- Send progress updates only when there is new evidence, a completed phase, a user decision, or a concrete blocker.

## Changes and safety

- Confirm the active scope and repository state before editing. Follow project-level and deeper `AGENTS.md` files.
- Modify only what is required for the current objective. Preserve unrelated user changes and avoid opportunistic refactoring or formatting.
- Remove a deprecated path only after confirming its call chain and scope. Obtain explicit approval before destructive, ambiguous, or difficult-to-recover actions.
- Resolve exact targets with read-only checks before high-impact actions. Do not use commands that may damage the worktree or user data.
- Before adding dependencies, enabling external services, or performing costly external writes, confirm that existing capabilities are insufficient and explain the need.
- Clean up only background processes started by the current task and identified precisely.

## Verification and delivery

- Match verification depth to risk and scope. Start with directly relevant tests, compilation, type checks, or reproducible checks, then expand only when justified.
- Do not treat running a command as proof. Inspect exit status, key output, and artifacts against the success criteria.
- Do not claim completion without evidence. State unverified areas, environmental limits, and residual risks.
- Review the diff and repository status before committing. Stage only work that belongs to the current task.
- Lead the final response with the outcome, then briefly explain what changed, how it was verified, and what remains limited.

The Chinese [AGENTS.md](AGENTS.md) is the normative source. This translation is provided for accessibility.
