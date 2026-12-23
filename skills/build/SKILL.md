---
name: build
description: Builds an approved docs/SPEC.md and docs/PLAN.md one step at a time, with a passing test that names each acceptance criterion (AC-1, AC-2). Use when the user asks to build, continue or check a plan written with the spec skill.
---

# Build from the spec

Build the next step of the plan and prove it with tests. The user may name a step, or other files than docs/SPEC.md and docs/PLAN.md.

If the user only asks a question, such as what is done or untested, read the files, run the tests, answer with the table from section 5, and change nothing.

## 1. Check the plan
Read the spec and the plan. If one is missing, stop and offer the `spec` skill. Check that:
- the user has approved both; if you cannot tell, ask;
- every criterion belongs to a step, and every step names only criteria that are in the spec;
- no open question in the spec affects the step you are about to build.
Report a gap and settle it with the user before you build.

## 2. Find the next step
Run the project's tests first. If some already fail, tell the user before you change anything. A new project has none yet: set up a test runner as part of Step 1. The next step is the first one with a criterion that no passing test proves. Read the test: one that names the number but checks something else does not count. If the user named a later step, say which earlier ones are not finished and ask.

## 3. Build that step only
- Follow the conventions of the code that exists.
- Write a test for each criterion of the step, with its number in the test name, for example "AC-3: an empty month exports only the header row". Where a test name cannot hold a hyphen, write `test_ac_3_empty_month` or `TestAC3EmptyMonth`.
- The spec and the plan are fixed while you build. If one has to change, explain why and wait for the user's yes.

## 4. Prove it
Run the whole test suite, plus the project's linter and type check if it has them. When something fails, fix the code. Never weaken, skip or delete a test to make it pass. If you cannot fix it, show the user the real error.
For an application, also start it and try what this step adds. Use the disposable data the plan names, never real data or live services. If the plan names none, ask first.

## 5. Report
Show a table with each criterion built so far, the test that names it, and whether that test passed in the run you just made. A criterion without a passing test is not done: say so. List what you did not check.
After Step 1, ask the user to try the result, and tell them how. After any other step, ask before you start the next one, unless they already told you to continue.

## 6. After the last step
Go through every criterion again, against the code and not only the tests: met or not met, with the evidence.
