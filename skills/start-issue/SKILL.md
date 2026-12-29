---
name: start-issue
description: Start work on a tracker issue by resolving its provider and identifier, loading the issue, persisting the current issue for later skills, checking the git branch, and proposing a short plan. Use when the user invokes /start-issue, for example /start-issue GitHub issue #999.
disable-model-invocation: true
metadata:
  version: "1.0.0"
---

Start work on one tracker issue. Load it, persist its identity, check the branch, and propose a short plan. Do not implement.

## Invocation

**Required.**

Use this skill only when the user invokes `/start-issue`.

Recommended usage:

```text
/start-issue GitHub [issue] #999
```

Parse the text after `/start-issue` with the first matching form:

1. `<provider> issue <identifier>`
2. `<provider> <identifier>`
3. `<identifier>` — only when the provider is already unambiguous from the repository remote, the current issue marker, or the user request

`<provider>` is the issue management system (`GitHub`, `Jira`, `Linear`, …). The word `issue` is optional. `<identifier>` is the token that provider and its MCP understand (`#999`, `999`, `PROJ-123`, or an issue URL).

Any remaining text is extra task context. Keep it for the plan. Do not treat it as a second issue.

If the provider or identifier is missing or ambiguous, stop. Ask for the missing value. Do not guess.

## Resolve

**Required.**

Normalize the identifier to the provider's canonical form. For GitHub, that form is `#<number>`.

Fetch the issue with the first available source:

1. The provider MCP, when it is connected
2. The provider CLI, when the MCP is missing (`gh issue view` for GitHub)
3. The issue URL, when the user supplied one and the earlier sources fail

If the issue cannot be fetched, stop. Report why. Do not invent a title, body, or plan. Do not persist a current issue.

Record:

- `CURRENT_ISSUE_PROVIDER`
- `CURRENT_ISSUE_ID` (canonical identifier)
- `CURRENT_ISSUE_TITLE`
- `CURRENT_ISSUE_URL` when the fetch returns one
- `CURRENT_ISSUE_STATE`

## Persist

**Required.**

Persist the current issue for the rest of this conversation. Later skills may read these records:

1. **Conversation marker.** End the reply with this HTML comment, and no other current-issue marker:

```html
<!-- current-issue provider="<CURRENT_ISSUE_PROVIDER>" id="<CURRENT_ISSUE_ID>" -->
```

2. **Chat title.** Call `cursor-app-control.rename_chat` once with `{"title": "<title>"}`. Use this title, truncated to 200 characters:

```text
<CURRENT_ISSUE_ID>: <short issue title>
```

Do not ask for confirmation. If the tool is missing or fails, say so plainly and continue. Do not claim the chat was renamed.

A later `/start-issue` in the same conversation replaces both records.

## Branch

**Required.**

Check whether the current git branch already matches the current issue.

The branch matches when its name contains `CURRENT_ISSUE_ID` as a distinct token. Ignore a leading `#`. `issue/999`, `issue/999-fix-login`, `issue-999`, `gh-999`, and `999-fix-login` all match `#999`. `1999-fix` and `fix-1999` do not.

- If the branch matches, keep it. Do not create another branch.
- If the branch does not match, propose a new branch name. Do not create the branch, switch branches, or create a worktree unless the user agrees.
- If the working tree is dirty and the branch does not match, say so in the proposal.

When proposing a name, follow the repository's existing branch names when they are clear. Otherwise use `issue/<id>-<short-slug>` if possible, `issue/<id>-<short-slug>` otherwise.

## Plan

**Required.**

After a successful fetch:

- summarize the issue in the chat;
- based on the codebase, report closed, stale, obsolete, or already fixed statements from the issue's description and comments;
- write a short plan to deal with the issue;
- wait for the user before implementing or creating a branch.

Do not edit files, commit, push, or open a pull request in this turn.

## Reply

**Required.**

- Name the provider, identifier, title, and state.
- State whether the current branch matches, and include the branch proposal when it does not.
- Give the short plan.
- End with the conversation marker from **Persist**.
