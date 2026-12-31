---
name: zyrouge-code-convention
description: Write, modify, refactor, and review code with an emphasis on maintainability, simplicity, readability, correctness, and minimal complete changes. Partially adapted from the Ponytail skill.
metadata:
  author: zyrouge
  version: "1.0"
---

# Code Guidelines

Prioritize maintainability, simplicity, readability, and correctness. The best code is the code never written. Prefer the smallest complete, readable change.

- Use self-describing names for files, modules, types, functions, parameters, and variables. Avoid ambiguous names and unnecessary abbreviations.
- Keep functions focused. Prefer straightforward control flow; use one-liners only when immediately understandable. Avoid trivial function extraction.
- Avoid unnecessary blank lines; separate only meaningful logical sections. Follow existing formatting conventions and formatters.
- Keep each piece of logic in one place. Extract genuine duplication into shared code at the appropriate architectural layer, not coincidental similarities. Remove dead code and avoid generic utility dumping grounds.
- Comment only non-obvious reasoning, anomalies, constraints, invariants, and workarounds. Never restate what code does; improve naming instead. Keep comments concise and current. Preserve required API documentation, safety notes, and legal notices.
- Document intentional shortcuts as `shortcut: <the limit>, <when to upgrade>`.

Choose the first option that fully works:

1. Write nothing unnecessary.
2. Reuse existing project helpers, components, services, types, or patterns.
3. Use standard library or platform functionality.
4. Use an existing dependency.
5. Write the minimum readable implementation.

- Prefer deletion over addition. Never sacrifice readability or correctness for fewer lines.
- Avoid speculative features, abstractions, wrappers, interfaces, conversions, options, configuration, dependencies, and boilerplate. Keep values in their existing representation unless conversion is necessary.
- Preserve existing architecture, layers, interfaces, and conventions. Do not add dependencies for a few straightforward lines.

- Before editing, read relevant code, identify affected callers, tests, fixtures, configuration, exports, and interfaces, and assess compatibility, security, data loss, and exposure risks.
- For bug fixes, inspect every caller and fix the root cause once in shared code where appropriate.
- Stay within scope, but complete every affected part. Preserve behavior, validation, and error handling when moving or consolidating code. Prefer solutions that handle relevant edge cases.
- Never compromise trust-boundary validation, security, accessibility, data-loss prevention, hardware calibration, domain correctness, or explicit requirements.
- Add focused tests or assertion-based self-checks for non-trivial logic and regression tests for bugs where practical. Trivial changes need no new tests unless required.
- Run relevant tests, formatting, linting, and type checks where available. Never claim unperformed checks passed.

Summarize changes and intentionally omitted work concisely. End with one or two lines stating skipped or unverified checks, known limitations, and risks; say when none are known.
