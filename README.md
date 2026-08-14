# Codex Agent Governance

> A first-principles `AGENTS.md` for reliable, evidence-driven, and context-efficient coding agents.

[简体中文](README.zh-CN.md) · [Policy (Chinese, normative)](AGENTS.md) · [English translation](AGENTS.en.md) · [Design rationale](docs/design-rationale.md) · [Measurement guide](docs/measurement.md)

## Abstract

Long-running coding agents fail in ways that ordinary style guides do not address. They can mistake inference for fact, preserve obsolete architecture, overwrite unrelated work, amplify context through recursive delegation, replay high-cost images and logs, or report success without verifying the resulting state.

This repository provides a compact governance policy for those failure modes. It treats an agent as a state-changing engineering collaborator rather than a text generator. The policy therefore prioritizes:

1. verifiable evidence over plausible narration;
2. root-cause correction over patch accumulation;
3. one accountable end-to-end owner over agent-chain proliferation;
4. bounded context over repeated transmission of history;
5. scope-preserving edits over opportunistic cleanup;
6. validated outcomes over claims that a command was run.

The policy is intentionally model- and repository-agnostic. Project-specific commands, branch rules, and test gates should remain in a project-level `AGENTS.md`.

## Why this exists

Most agent instructions optimize *what the answer should sound like*. This policy governs *how work is investigated, changed, and verified*.

The central risk is amplification: a modest task can become expensive or unsafe when full history, images, database dumps, tool output, or recursive subagents are repeatedly copied into new reasoning turns. The same mechanism also reduces correctness by burying the current source of truth under stale context.

The policy responds with four controls:

- **Epistemic control** — label facts, inferences, assumptions, and unknowns; trace important conclusions to evidence.
- **Execution control** — keep one primary owner, use coarse work phases, and delegate only bounded independent deliverables.
- **Context control** — inspect selectively, batch repeated operations, checkpoint visual evidence as text, and prevent replay of large unchanged artifacts.
- **State control** — preserve unrelated changes, resolve destructive targets read-only, and verify the actual outcome before declaring success.

## Quick start

### Global installation

```bash
mkdir -p ~/.codex
curl -fsSL \
  https://raw.githubusercontent.com/Furinaaa-Cancan/codex-agent-governance/main/AGENTS.md \
  -o ~/.codex/AGENTS.md
```

Review the file before replacing an existing policy. Global rules should remain general; put repository-specific rules in that repository.

### Repository installation

```bash
curl -fsSL \
  https://raw.githubusercontent.com/Furinaaa-Cancan/codex-agent-governance/main/AGENTS.md \
  -o AGENTS.md
```

Then append only the local facts an agent must know: supported commands, test gates, environment setup, repository boundaries, and release procedures.

## Policy architecture

| Layer | Question answered | Typical failure prevented |
|---|---|---|
| First principles | What is actually true and necessary? | Path dependence, unsupported conclusions |
| Engineering | What is the simplest durable design? | Compatibility shims, speculative abstraction |
| Task granularity | Who owns the outcome and how is work divided? | Agent explosion, duplicated work |
| Context discipline | What information must enter the model? | Replayed images, giant logs, context amplification |
| Change safety | What may be modified? | Unrelated edits, destructive scope drift |
| Verification | What proves completion? | “Command ran” substituted for “result is correct” |

## Observational evidence

The policy was refined after examining a single-workstation trace from long-running software-engineering sessions. To avoid duplicated inherited counters, usage was measured as the difference between the first and final cumulative token event in each newly created task.

| Observation window | Incremental tokens | Approximate raw-text equivalent* |
|---|---:|---:|
| High-amplification day before adoption | 15.04B | 30–60 GB |
| Transition day | 1.49B | 3–6 GB |
| First complete day after adoption | 0.218B | 0.44–0.87 GB |

\* Approximation only, using 2–4 bytes per token for mixed Chinese, English, and code. Cached tokens, transport compression, images, and provider-side state make token volume different from network bytes.

This is an **observational case study, not a causal benchmark**. Workload composition changed between days, the post-adoption window is short, and most input tokens were cache hits. The result motivates the policy but does not prove a universal reduction. See [Measurement](docs/measurement.md) for a reproducible and appropriately qualified evaluation method.

## Threat model

This policy is designed to reduce:

- unsupported or untraceable conclusions;
- uncontrolled delegation and context inheritance;
- repeated high-cost image, PDF, and log transmission;
- accidental modification of unrelated work;
- destructive operations against unresolved targets;
- false completion claims without tests or artifact inspection;
- retry loops and polling that create traffic without progress.

It does **not** provide a hard token quota, sandbox, access-control system, secret scanner, or formal proof of correctness. Those controls belong in the runtime and CI system.

## Adapting the policy

Keep global governance stable and put local operational facts in a project policy. A useful project extension usually includes:

- supported development and test commands;
- branch and release conventions;
- environment and dependency setup;
- database and concurrency invariants;
- security boundaries and destructive-action rules;
- the minimum verification required for each class of change.

Avoid turning `AGENTS.md` into a knowledge dump. Every line is recurring context, so a rule should earn its cost by preventing a realistic failure.

## Evaluation checklist

When comparing this policy with another configuration, measure at least:

- incremental input, cached input, output, and reasoning tokens;
- number and depth of delegated tasks;
- bytes and images injected through tool results;
- number of context compactions and replayed artifacts;
- retries or polls that produced no new evidence;
- unintended files changed;
- relevant tests passed and residual risks disclosed.

Do not sum inherited cumulative counters across forked tasks. Do not treat local session size as network traffic. Do not convert tokens to bytes without labeling the conversion as an estimate.

## Versioning and provenance

- The Chinese [AGENTS.md](AGENTS.md) is normative.
- [AGENTS.en.md](AGENTS.en.md) is a maintained translation.
- Releases use semantic versioning for material policy changes.
- The initial public source file was verified before publication with SHA-256 `ce2d3fe762c93ee127a1bc9835d1cac72ae3102d217fac0beb244c35c683f4f7`.

## Citation

If this policy informs research, evaluation, or an engineering governance document, cite the repository using [CITATION.cff](CITATION.cff).

## Contributing

Contributions should identify a concrete agent failure mode, explain why existing rules do not cover it, and propose the smallest durable change. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) © 2026 Furinaaa-Cancan.
