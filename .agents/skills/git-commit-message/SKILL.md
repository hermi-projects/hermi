---
name: git-commit-message
description: Write or revise Git commit messages in ASD-STE100 style with a required Jira ID. Use when the user asks to commit, write or review a commit message, or pick a commit type, even if they don't mention 'Jira'.
metadata:
  domain: software-engineering
  commit-message-style: ASD-STE100
---

# Git Commit Message

## Steps

1. Require the Jira ID:
   - Use an uppercase Jira ID (example: `PROJ-123`).
   - Stop and ask the user if no Jira ID is given; never invent or omit it.
2. Select an approved type:
   - Choose from `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `build`, `ci`, `perf`, or `revert`.
   - See [the commit types and examples reference](references/commit-types-and-examples.md) for type definitions.
3. Compose the message in ASD-STE100 style:
   - Format the subject as `<JIRA-ID> <type>: <lowercase summary>` with no trailing period.
   - Use short, direct statements without first-person pronouns or hedging language.
   - Add one blank line before an optional body that explains what changed and why.
   - Wrap body lines at 200 characters or fewer, and include a footer only when needed (such as `BREAKING CHANGE:`).
   - See [the commit types and examples reference](references/commit-types-and-examples.md) for sample commit messages.
4. Verify before output:
   - Count the full subject line (including the Jira ID) and keep it at 50 characters or fewer.

## Gotchas

* Lowercase Jira IDs (such as `proj-123`) fail style checks; always output uppercase `PROJ-123`.
* Adding the Jira ID shrinks the available characters for the summary—recount the whole line so it stays at or below 50 characters.
* Multiple Jira IDs crowd the 50-character subject limit; confirm which single ID applies or account for every character in the count.

