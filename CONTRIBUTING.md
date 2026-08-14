# Contributing

Contributions are welcome when they improve reliability without turning the policy into a project-specific handbook.

## A useful proposal contains

1. a concrete failure mode;
2. direct evidence or a reproducible example;
3. an explanation of why the current policy does not cover it;
4. the smallest durable policy change;
5. expected benefits and possible regressions.

## Scope

Good candidates include evidence discipline, context amplification, delegation boundaries, change safety, and outcome verification.

Repository commands, framework conventions, product requirements, and organization-specific release processes belong in project-level policies and are out of scope here.

## Translation changes

The Chinese `AGENTS.md` is normative. A material policy change should update `AGENTS.en.md` in the same pull request. Translation-only improvements must preserve the meaning of the Chinese source.

## Review standard

Prefer precise, testable language. Avoid rules that merely ask an agent to be “careful,” “smart,” or “high quality” without describing the failure they prevent.
