---
name: open-issue
description: Start work on a tracker issue by resolving its provider and identifier, loading the issue, persisting the current issue for later skills, checking the git branch, and proposing a short plan. Use when the user invokes /open-issue, for example `/open-issue GitHub issue #999`.
disable-model-invocation: true
metadata:
  version: "1.1.1"
---

Start work on one tracker issue. Load it, check the branch, persist its identity, and propose a short plan. Do not implement the issue.

## Conventions

**Required.**

When applying this skill, follow these conventions:

- Statements marked as **Required.** are mandatory. Do not skip them.
  If a **Required.** statement fails, _stop_ and report the error. Do not invent a title, body, or plan. Do not persist a current issue.
- Statements marked as **Best-effort.** must be tried at least once. Do not skip them.
  If a **Best-effort.** statement succeeds, report the success.
  If a **Best-effort.** statement fails, fail silently. Do not report the failure.
  A **Best-effort.** statement is not critical. Whatever the result, continue processing this skill.
- Statements marked as **Optional.** may be skipped or applied.
  Depending on the user request, the context, the project configuration, the project's requirements or documentation (`AGENTS.md`, `CONTRIBUTING.md`, `README.md`), or the provider's capabilities, an **Optional.** statement may be skipped or tried.
  If an **Optional.** statement is skipped, do not report the skipped statement.
  If an **Optional.** statement is tried, proceed as if it were a **Best-effort.** statement.

**Required.**

**Conflicting requirements** are requirements that contradict requirements defined in this skill or in other skills. **Conflicting requirements** can apply to any of the statements described in this skill, even if not explicitly stated.

**Conflicting requirements** have a higher priority than the requirements defined in this skill. They are disambiguated by prioritizing the sources according to the following priority list (from highest to lowest):

1. Explicit user request;
2. Existing user preferences stated earlier in the conversation;
3. The project's requirements or documentation (`AGENTS.md`, `CONTRIBUTING.md`, `README.md`);
4. The project configuration;
5. Your knowledge of the context;
6. The provider's capabilities and limitations.

## Invocation

### Parsing the user request

**Required.**

Use this skill only when the user invokes `/open-issue`.

Recommended usage:

```text
/open-issue GitHub [issue] #999
```

Parse the text after `/open-issue` with the first matching form:

1. `<provider> issue <identifier>`
2. `<provider> <identifier>`
3. `<identifier>` — only when the provider is already unambiguous from the repository remote, the current issue marker, the context, the project configuration, or the user request

- `<provider>` is the issue management system (`GitHub`, `Jira`, `Linear`, …).
  The user may provide the `<provider>` name regardless of its case or provide it as an abbreviation. In that case, normalize it to the canonical form (e.g. `github` or `gh` → `GitHub`).
- The word `issue` is an optional keyword.
- `<identifier>` is the token that the provider and its MCP understand (`#999`, `999`, `PROJ-123`, or an issue URL) to unambiguously identify the issue. Normalize the identifier to the provider's canonical form. For GitHub, that form is `#<number>`.

Normalization example: `From gh, /open-issue 999` ≡ `/open-issue GitHub #999`.

Any remaining text is extra task context. Keep it for the plan or to adjust this skill's behavior. Do not treat it as a second issue. This skill works only on one issue at a time.

**Note:** A later `/open-issue` in the same conversation replaces the current issue. If that happens, _warn the user_ and wait for confirmation before continuing.

### Handling ambiguous user requests

**Required.**

If the user request is ambiguous, not conforming to the requirements of the **Parsing the user request** section, or does not supply the required information in a recoverable way, stop. _Ask for the missing value(s)_. Do not guess.

## Processing the user request

**Required.**

Unless there are **Conflicting requirements**:

- Process the user request strictly according to the subsections below.
- Process the subsections in order.

When there are **Conflicting requirements**, follow the priority list in **Conventions**.

### Fetch the issue

**Required.**

Fetch the issue and its associated comments and metadata (tags, labels, status, etc.) from the first available source:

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

### Check the branch

**Required.**

Check whether the current git branch already matches the current issue.

The branch matches when its name contains `CURRENT_ISSUE_ID` as a distinct token. Ignore a leading `#`. `issue/999`, `issue/999-fix-login`, `issue-999`, `gh-999`, and `999-fix-login` all match the issue `#999`. `1999-fix` and `fix-1999` do not.

- If the branch matches, keep it. Do not create another branch.
- If the branch does not match, propose a new branch name. Do not create the branch, switch branches, or create a worktree unless the user agrees.
- If the working tree is dirty and the branch does not match, say so in the proposal.

When proposing a name, follow the repository's existing branch names when they are clear.
Otherwise use `issue/<id>-<short-slug>` when the repository uses `/` in branch names, and `issue-<id>-<short-slug>` otherwise.

### Process and update the issue

**Required.**

After a successful fetch:

- **Required.** prepare a summary of the issue, including changes and decisions made in the issue's comments — do not invent anything, discard weasel words, replace confusing or ambiguous language with clear and precise language, replace generic language and abstract requirements with concrete tasks;
- **Required.** based on the codebase, report closed, stale, obsolete, or already fixed statements from the issue's description and comments;
- **Best-effort.** if the provider allows it and if the issue is currently unassigned, assign the issue to the current user;
- **Best-effort.** if the provider allows it and if the issue is "open", "todo", "backlog", "planned", "waiting for", or any equivalent meaning it is not yet started, set the issue to "in progress" or equivalent;
- **Optional.** you may search on the Internet for the suitable process. Example: ["how to set an issue to in progress on GitHub"](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/about-issue-statuses).
- **Best-effort.** if the provider allows it, and if the issue's description contains checkboxes, update the issue's description to tick the already completed tasks (if any);
- **Required.** prepare a short plan to deal with the issue.
- **Required.** refresh the `CURRENT_ISSUE_*` records if the fetch or the updates changed them.

**Required.**

- Do not implement or create a branch in this turn.
- Do not edit files, commit, push, or open a pull request in this turn.

### Persist the issue

**Required.**

Persist the current issue for the rest of this conversation. Later skills may read these records:

- `CURRENT_ISSUE_PROVIDER`
- `CURRENT_ISSUE_ID` (canonical identifier)
- `CURRENT_ISSUE_TITLE`
- `CURRENT_ISSUE_URL` when the fetch returns one
- `CURRENT_ISSUE_STATE`

1. **Required.** **Conversation marker:**
   End the reply with this HTML comment, and no other current-issue marker:

   ```html
   <!-- current-issue provider="<CURRENT_ISSUE_PROVIDER>" id="<CURRENT_ISSUE_ID>" title="<CURRENT_ISSUE_TITLE>" url="<CURRENT_ISSUE_URL>" state="<CURRENT_ISSUE_STATE>" -->
   ```

   If `CURRENT_ISSUE_URL` is empty, set `url` to an empty string.

2. **Best-effort.** **Chat title:** Call `cursor-app-control.rename_chat` once with `{"title": "<title>"}`.
   Use this title, truncated to 200 characters:

   ```text
   <CURRENT_ISSUE_ID>: <short issue title>
   ```

   Do not ask for confirmation. Whatever the outcome, do not report the result to the user and _continue processing_. This step overrides the **Best-effort.** success-report rule.

### Reply

**Required.**

- Name the provider, identifier, title, assignee(s), and state of the issue.
- Give the summary of the issue including changes and decisions made in the issue's comments.
- List the closed, stale, obsolete, or already fixed features or tasks from the issue's description and comments.
- List the remaining features or tasks to implement in topological order based on their dependencies (where prerequisites appear before dependent tasks). Break ties by relative priority (highest priority first). If any circular dependencies (cycles) exist, notify the user.
- State whether the current branch matches, and include the branch proposal when it does not.
- Give the short plan to deal with the issue.
- End with the conversation marker from the **Persist the issue** section.
