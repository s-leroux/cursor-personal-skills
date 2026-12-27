---
name: editorial-review
description: Review the user's text for grammar, spelling, punctuation, vocabulary, and factual errors. Use when the user invokes /editorial-review.
disable-model-invocation: true
metadata:
  version: "1.0.0"
---

Review the user's text for grammar, spelling, punctuation, vocabulary, and factual errors.

## Review scope

Choose the text to review with the first matching rule below. Ignore the later rules after a match:

1. Snippets or files provided in the request, including attached selections
2. Document(s) the user expressly specified
3. The entire active document in the IDE

When the matching rule yields more than one document, review every matching document.

If the review scope is unclear, stop. Describe the ambiguity in the chat and ask the user to clarify.

## Corrections

Apply these corrections to the text in scope, in this order:

1. **Fix grammar, spelling, and punctuation.** These corrections do not need to be listed in the chat.
2. **Fix vocabulary errors.** When a word is misused, replace it with the correct word and report the change in the chat.
3. **Fix factual errors.** Correct the claim and report the change in the chat.

Verify facts and word choice only against information available in the agent context, in the text under review, and in the active IDE project. If a claim is internally inconsistent, or those sources do not support it, report the claim in the chat. Correct a fact only when those sources justify the correction.

## Constraints

- Do not replace words with synonyms, except when correcting a misused word or a factual error.
- Do not make stylistic-only changes.

## Reporting

When possible, apply the corrections in place, either in the IDE editor or in the file on disk. When in-place edits are not possible, provide the corrected text in a fenced code block in the chat.

In the chat, also report any remaining errors or issues, including problems that the rules and constraints above leave uncorrected.

## Styling guidelines

Check that quotes are balanced. Keep quotation marks and other quoting conventions consistent with the original document(s).

Unless the user requests otherwise, or the project uses different conventions, use these defaults:

- Wrap inline code, code symbols, and identifiers in backticks.
- Write mathematical formulas, constants, and literals in KaTeX-compatible LaTeX. Delimit inline math with `$…$` and display math with `$$…$$`. Use backticks for code identifiers and code literals.
