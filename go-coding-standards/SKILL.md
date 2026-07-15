---
name: go-coding-standards
description: Apply project-aware Go coding standards when creating, modifying, reviewing, or explaining Go code, tests, modules, APIs, and project structure. Use for Go implementation and refactoring tasks, Go code reviews, requests to check coding conventions, and questions about the rule set. Filter every rule by its applicability conditions and cite stable rule IDs in review findings or explanations.
---

# Go Coding Standards

Apply the repository's Go rules without treating framework-specific or project-specific guidance as universal.

## Workflow

1. Identify the task mode: generate, modify, review, or explain.
2. Read [references/applicability.md](references/applicability.md) before applying any rule.
3. Establish only the project facts relevant to the task: code kind, project kind, build system, technologies, local conventions, and change boundary.
4. Load only the domain references selected by the routing table below.
5. Filter rules whose applicability conditions are not satisfied.
6. Apply rule levels according to the task mode.
7. Cite stable rule IDs when reporting a violation, recommendation, exception, or standards answer.

Do not turn a rule into a hard requirement when its required project fact is unknown. State the missing condition when it materially changes the result; otherwise omit the inapplicable rule.

## Rule levels

- **Mandatory**: Satisfy when generating code. Do not introduce or worsen violations when modifying code. Report change-triggered violations during review.
- **Preferable**: Follow by default when generating or modifying code. During review, report only when the current change has a concrete benefit and allow documented project reasons to override it.
- **Optional**: Apply only when it clearly improves the result or the user requests a comprehensive review. Do not report it by default.

Respect the current change boundary. Do not expand a focused task into unrelated legacy cleanup unless an existing issue creates a correctness, security, or operability risk for the current change.

## Domain routing

- Read [references/style.md](references/style.md), [references/naming.md](references/naming.md), and [references/comments.md](references/comments.md) for Go source generation or modification.
- Read [references/errors.md](references/errors.md) for error, panic, recover, Goroutine, logging, or observability work.
- Read [references/control.md](references/control.md) for conditions, loops, ranges, switches, returns, or complex branches.
- Read [references/functions.md](references/functions.md) for signatures, parameters, defer, locks, receivers, function size, nesting, or magic values.
- Read [references/dependencies.md](references/dependencies.md) for `go.mod`, `go.sum`, vendor, module paths, service README files, interface tests, or change size.
- Read [references/tests.md](references/tests.md) for `*_test.go`, mocks, test data, table-driven tests, HTTP tests, or resource-backed tests.
- Read [references/design.md](references/design.md) for cross-package design, architecture, refactoring, duplication, logging design, or broad readability reviews.
- Read [references/naming.md](references/naming.md) for Protobuf definitions.

Routes may overlap. Load every domain directly relevant to the changed behavior, but do not load all references reflexively.

## Task behavior

### Generate or modify

Apply mandatory rules and applicable preferable rules while preserving established project conventions. If a mandatory rule cannot be followed, explain the concrete exception rather than silently deviating.

### Review

Prioritize behavioral defects and risks. For a standards-specific finding, include the rule ID and explain why its applicability condition is satisfied. Do not report formatting that the configured Go formatter already resolves unless the checked result is noncompliant.

### Explain

Distinguish hard constraints, defaults, and optional improvements. Include relevant exceptions and project facts so the answer does not overstate the rule.
