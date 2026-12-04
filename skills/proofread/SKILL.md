---
name: proofread
description: Proofreads English text with GPTZero's grammar check, finding spelling, grammar, and clarity issues and suggesting a rewrite for each. Use when the user asks to proofread a draft, fix grammar or spelling mistakes, or make their writing clearer.
---

# Proofread

Use the GPTZero MCP server's `grammar_check` to find and fix spelling, grammar, and clarity issues.

## Step 1: Get the text

Use the complete text the user shared. `grammar_check` supports English only; if the text is in another language, tell the user instead of calling it.

## Step 2: Choose the mode and run the check

Call `grammar_check` with the text and a `mode`:

- `"grammar"` when the user only wants spelling and grammar fixes.
- `"clarity"` when they want wordy or unclear sentences tightened.
- `"both"` otherwise, which is the default.

If the text is longer than the tool's character limit, split it at paragraph breaks and check each part in order.

## Step 3: Present the issues

Show the issues in a table with the columns Check, Suggestion, and Reason, one row per issue, then a 1-2 sentence plain-language explanation of each. If there are no issues, say so.

## Step 4: Apply fixes when asked

When the user wants a corrected version, replace each `excerpt` at its `document_offset` with its `suggestion`. A grammar issue and a clarity issue for the same sentence are alternatives: apply one, or apply the grammar fix and run the clarity check again on the result. Don't change anything the check didn't flag.
