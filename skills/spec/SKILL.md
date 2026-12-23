---
name: spec
description: Interviews the user about a feature or a new project, then writes docs/SPEC.md with numbered acceptance criteria and docs/PLAN.md with build steps. Use when the user wants a spec, requirements or a plan before any code is written.
---

# Specification and plan

Agree with the user on what to build, for the request they gave with this skill. Do not write application code here.

If docs/SPEC.md or docs/PLAN.md already exists, read it and ask the user whether to extend it or to write the new one under another name. Never replace it without their yes.
- **Extending:** keep the existing criteria and steps, and continue both numberings in the same files. The limits in section 4 apply to the steps you add.
- **Another name:** choose names that do not exist yet, and use them instead of docs/SPEC.md and docs/PLAN.md everywhere below.
- **Either way:** start after the highest AC number used in any spec or test of the project. A criterion whose meaning changes gets a new number, because an old test may still name the old one.

In the plan, name a criterion only in the step that delivers it.

## 1. Read before you ask
Look at the workspace first: README, manifests (package.json, pyproject.toml, requirements.txt, go.mod), the folder layout, the tests. Note the stack, the conventions and what already exists. An empty workspace is a new project.

## 2. Interview the user, in the chat
Ask only what the request and the code do not already answer. Ask two or three questions per message, in plain words, and offer your best guess for each so the user can just confirm. Cover:
- The problem, and who has it.
- What "done" looks like: concrete examples of a correct result, including edge cases and errors.
- What is out of scope.
- Constraints: stack, existing code that must not change, hosting, data, security, deadlines.
- The riskiest or least certain part.
- For a runnable application, agree how the owner can launch it locally and what a clean first run should show. Include the real entry point, a disposable data fixture, and one user-facing readiness check in the plan.
Stop asking when further answers would not change the spec. Never invent an answer: if the user does not know, record it as an open question.

## 3. Write docs/SPEC.md
```markdown
# <name> — Specification
## Problem
## Users
## Out of scope
## Constraints
## Acceptance criteria
- **AC-1**: <one checkable behaviour: situation, action, expected result>
- **AC-2**: …
## Open questions
```
Each criterion is one behaviour a test can prove. Number them AC-1, AC-2… and never reuse a number.

## 4. Write docs/PLAN.md
```markdown
# <name> — Implementation plan
## Step 1: <thin end-to-end slice>
Delivers: AC-1
<what is built, in which files or modules>
## Step 2: <title>
Delivers: AC-2, AC-3
```
Step 1 is always the thinnest slice that runs end to end, so the user can try it before the rest is built. Later steps add criteria in an order where each builds on the last. Three to seven steps; every criterion belongs to a step. In an existing project, name the code each step changes.

## 5. Get approval
Show the user both documents (or tell them to open the files) and ask for corrections. Edit the files until the user approves them. Do not continue without a clear yes.

## 6. After approval
Stop here. Tell the user the plan is ready to build with the `build` skill, name the two files to give it if they are not docs/SPEC.md and docs/PLAN.md, and start building only when they ask for it.
