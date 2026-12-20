---
name: interrogate
description: Point adversarial workers at a change or design to make it fail, and report as findings only the failures you rerun and see against the real code. Use it for an adversarial review, a stress test or a hunt for blind spots; it reports and does not fix.
disable-model-invocation: true
---

# Interrogate

Read [the shared agreement](../../references/working-agreement.md). The target is never modified:
adversaries reproduce failures in isolated copies, and this skill only reports. Fixes go through
[implement-task](../implement-task/SKILL.md) when they are authorized.

## Set the target

Use the scope the user gives. Without one, use the branch's diff from its merge base with the base
branch, plus uncommitted and untracked files. Record the base, the head and whether the working tree
is part of the scope.

Write down in your own words what the change is meant to achieve and what must keep working, drawing
on the user's request, the commit messages and the PR description. Only if these leave the purpose
unclear, ask the user.

Follow the [interrogate method](../../references/interrogate.md) for authorized functional
checks, confirmation, reporting and cleanup. For a broader review across code, tests, errors,
types and specification, the separate entry point is [code-review](../code-review/SKILL.md).
