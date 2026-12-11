---
name: average-commit
description: Splits staged/unstaged changes into multiple focused commits with short, human-sounding messages. Use when the user asks to commit with an "average" commit style, or asks to split a changeset into several commits.
---

# Average Commit

Don't make one giant commit. Group changed files and commit each group separately.

## 1. Inspect

`git status` + `git diff` (or `git diff --staged`) to see what changed. Never commit files the user didn't intend to include — check `git status` for stray untracked files first.

## 2. Group

Bucket files by whichever of these produces the cleanest split for this diff — not all axes apply every time:

- **Concern**: feat / fix / refactor / chore / docs / test / style / perf
- **Domain**: auth, billing, search, etc.
- **Feature**: the specific thing being built/changed
- **Surface**: frontend, backend, api, infra, config

A file touched for unrelated reasons (e.g. an incidental lint fix inside a feature change) goes in its own commit, not bundled in.

## 3. Commit each group

```
git add <files-in-group>
git commit -m "<type>: <message>"
```

- One line, no body, no `-m` second paragraph. Ever.
- Imperative mood, lowercase, no trailing period: `fix: handle empty response`, not `Fixed the issue where response was empty.`
- Omit the scope (`(domain)`) by default — write `feat: add retry logic`, not `feat(auth): add retry logic`. Only add a scope if the user explicitly asks for one.
- Sound human, not generated. No "various improvements", no restating the diff line-for-line, no empty prefixes like `chore: update files`. See the anti-llm-slop skill's git message section for the full list of tells to avoid.
- Confirm the grouping and messages with the user before pushing anything.
