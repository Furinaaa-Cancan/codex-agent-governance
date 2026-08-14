# Design rationale

## Governance instead of prompting style

An agent policy should constrain engineering behavior without prescribing one rigid reasoning trace. This policy therefore specifies evidence, scope, safety, and verification invariants while leaving implementation choices open.

## Why one accountable primary agent

Delegation is useful when work packages are independent. It becomes harmful when every inspection or command creates a new agent that inherits the full history. Besides cost, excessive delegation fragments ownership: no single agent retains responsibility for whether the integrated result is correct.

The policy keeps delegation available but makes it exceptional and outcome-oriented.

## Why visual context is explicitly bounded

Images and rendered document pages carry much more context than short textual findings. Replaying the same image after every compaction adds cost without adding evidence. The policy therefore converts completed visual inspection into a compact checkpoint containing conclusions, locations, and hashes.

This is not a ban on visual reasoning. Original-resolution inspection remains appropriate when pixel-level facts are material.

## Why large tool output stays local

The model rarely needs a complete database dump, JSONL log, or build log. A local bounded query can usually return counts, key rows, error excerpts, and provenance. Keeping bulk data local both reduces context and improves the signal-to-noise ratio.

## Why log size is not itself a stop condition

Stopping because a task is old or its log is large can abandon an otherwise solvable objective. The correct response is to stop *amplification*: replace repeated history with a compact checkpoint, retain source references, and continue from the verified state.

True retry loops, repeated output, and abnormal traffic are separate failure conditions and should be stopped immediately.

## Why verification is outcome-based

A successful command is only evidence that a process exited. It does not prove that the intended state changed, unrelated state was preserved, or the generated artifact is usable. Verification must therefore inspect the relevant state, tests, or artifacts in proportion to risk.

## Global and project policy separation

Global policy should change rarely. Commands, environments, branch names, database rules, and release procedures change with each project and should remain close to that project. This separation reduces global context and prevents stale operational instructions from leaking across repositories.
