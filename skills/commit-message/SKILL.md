---
name: commit-message
description: Propose a short git commit title and body from staged and working-tree changes. Use when the user invokes /commit-message.
disable-model-invocation: true
metadata:
  version: "1.2.3"
---

Propose a short commit title + body message for the changes (staged and in the working tree).

## Identification

**Required.**

Ignore the untracked files in the working tree.

**Best-effort.**

Use what you can find to identify the commit message structure, purpose, and implementation details:

- Inspect the previous commit messages to find the project's commit message structure. Also check `AGENTS.md`, `CONTRIBUTING.md`, and `README.md`.
- Identify if the commit is stand-alone or part of a larger feature/bugfix commit chain.
- Identify the **current issue** and its status using the latest `current-issue` conversation marker, then the **context**, the **branch name** and the **issue tracker** (GitHub, Jira, etc.).
- Look at the **branch name** and the **current issue** to find clues about the **purpose** of the commit.
- Identify the **implementation details** using the **commit history**, the **codebase**, and **diff tools**.

## Commit message

**Required.**

The default structure of the commit message is:

- **title** (one line, mandatory). It starts with an action verb (e.g. `Add`, `Fix`, `Refactor`, `Update`, `Remove`, `Move`, `Rename`, `Change`, `Improve`, `Optimize`, `Simplify`, `Refine`, ...), focuses on the **purpose** of the commit, and is 50 characters or less.
- **body** (optional).
- **trailer** (optional).

This is the default structure. It SHOULD be adjusted to the structure of the commit message used in the project.

The **body** is not present for small, trivial fixes (e.g. typos). Otherwise, add one blank line between the **title** and the **body**.

The **body**, if present, is composed of the following sections in order:

1. **purpose** (mandatory). One short paragraph, or bullet points, documenting the purposes of the changes. Use one short paragraph when the changes share one purpose. Use bullet points with a leading `- ` when the changes have different purposes, one bullet per purpose.
2. **relation with the current issue** (optional). If the commit is related to the **current issue**, summarize the relation in a short paragraph.
3. **implementation details** (optional). Add comments or implementation details if the user requires them, or if they are required for a better understanding of the **purpose**. Ignore trivial implementation changes. Ignore comments that paraphrase the code or bring little to no added value.

The different **body** sections are separated by one blank line.

Wrap body lines at 72 characters. Do not wrap a line before 67 characters. These minimum and maximum wrapping lengths are more constraining than the default structure. Adjust them only if it is obvious from the commit history, the context, the documentation (`AGENTS.md`, `CONTRIBUTING.md`, `README.md`), or the user's request that the project uses different rules.

If the commit allows closing the **current issue**, add a close issue comment as a **trailer** (e.g. `Close #<issue-number>` or `Fix #<issue-number>` for GitHub, `Resolve #<issue-number>` for Jira). Choose the appropriate comment based on the issue tracker and the project's conventions. If the **trailer** is present, add one blank line before it.

## Post-check

**Required.**

- If the **body** paraphrases the **title**, remove it.
- If the **body** paraphrases the code, remove it.
- If the **body** is empty, remove it.
- If a paragraph covers several topics, split it into multiple paragraphs or use a bullet list instead.

## Styling guidelines

**Required.**

Unless the user requests otherwise, or the project uses different conventions, use the following styling guidelines:

- Quote inline code and symbols with backticks.
- Never start a line with a `#` character.

## Reply

**Required.**

- Answer as Markdown source in a code block.
- Trim whitespace at the start/end of the commit message.
