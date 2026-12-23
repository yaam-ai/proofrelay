# Proofrelay

**Agree on what to build first. Then build it step by step, with a test for every requirement.**

Proofrelay is a free plugin for Claude Code and Codex with two skills:

- **spec** reads your project, asks you what is unclear, and writes `docs/SPEC.md` with numbered requirements (AC-1, AC-2…) and `docs/PLAN.md` with the build steps.
- **build** builds the next step of that plan. A requirement counts as done when a test with its number in the name has passed.

## Install

Claude Code:

```
claude plugin marketplace add yaam-ai/proofrelay
claude plugin install proofrelay@yaam
```

Codex:

```
codex plugin marketplace add yaam-ai/proofrelay
codex plugin add proofrelay@yaam
```

Start a new chat afterwards.

## Examples

In Claude Code:

1. `/proofrelay:spec add CSV export to the expenses API`
2. `/proofrelay:build`
3. `/proofrelay:build which requirements have no passing test?`

In Codex, ask for the same in plain words, for example "use the Proofrelay spec skill to plan CSV export".

## Your files and your data

The plugin is only text instructions: no server, no hooks, and it collects no data. Your assistant writes the two documents, code and tests in your project, and runs your project's own commands under your usual permission settings. What it sends to Anthropic or OpenAI is covered by your own agreement with them. See the [privacy policy](PRIVACY.md).

## Help

Open an issue at https://github.com/yaam-ai/proofrelay/issues. Remove anything private first.

The [Proofrelay extension for VS Code](https://marketplace.visualstudio.com/items?itemName=yaam.proofrelay) reads the same two files. The plugin works without it.

MIT license. Proofrelay is an independent product. It is not made or endorsed by Anthropic or OpenAI.
