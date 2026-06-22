# Visual Recap Skill

Turn a PR, branch, commit, or diff into a reviewable visual recap instead of dropping a reviewer straight into raw hunks.

![Visual Recap preview](assets/preview.svg)

`visual-recap` is a Codex skill for post-change review. It converts an existing diff into a structured Agent-Native Plan with wireframes, file maps, schema/API summaries, focused diff tabs, and review notes.

## What it does

- Turns a real diff into a scannable recap artifact
- Forces the recap to stay grounded in changed files, routes, states, and contracts
- Adds wireframes when the diff changes rendered UI
- Pushes the reviewer from high-level change shape into the load-bearing hunks
- Keeps the recap lean enough to review, but substantial enough to replace a chat summary

## Why this is useful

Most code reviews are either:

- a wall of raw diff
- a vague summary that skips the important implementation details
- a long chat message that is hard to scan later

This skill gives coding agents a better default. It turns the finished work into an artifact a human can review quickly before deciding where to zoom in.

It is especially useful for:

- multi-file PRs
- UI changes with several visible states
- schema or API contract changes
- refactors where the shape of the change matters more than one line
- any branch where a reviewer should understand the whole story before reading code

## Repo contents

- [`SKILL.md`](SKILL.md): the installable skill
- [`references/wireframe.md`](references/wireframe.md): the shared wireframe quality bar used by the skill

## Install

1. Copy this folder into your Codex skills directory as `visual-recap`.
2. Make sure the Agent-Native Plan connector is available in your client.
3. Use `visual-recap` when a completed change needs a review artifact.

Example:

```text
Use visual-recap for this PR before I send it out for review.
```

## Connector note

This skill assumes the Agent-Native Plan tools are available. If the connector is missing in Codex Desktop, the skill currently points users to:

```bash
npx -y @agent-native/core@latest reconnect https://plan.agent-native.com --client codex
```

Then start a new Codex session so the tools reload.

## Audience

This repo is most useful if you already use Codex or Claude Code and want a repeatable way to summarize large changes for human review.

## License

MIT
