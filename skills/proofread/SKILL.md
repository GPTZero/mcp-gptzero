---
name: proofread
description: Proofread English text for spelling, grammar, and clarity using GPTZero. Use when the user asks to proofread a draft, fix grammar or spelling mistakes, tighten wordy sentences, or make their writing clearer.
---

# Proofread with GPTZero

## Choose the check

Call `grammar_check` with a `mode`:

- `"grammar"`: when the user only wants spelling and grammar fixes.
- `"clarity"`: when they want wordy or unclear sentences tightened.
- `"both"`: otherwise. This is the default.

## Send the text

- Pass the full text, exactly as written, in `text`. If the user attached a file, extract its text and send that.
- `grammar_check` supports English only. If the text is in another language, tell the user instead of calling it.
- Each call accepts up to 50,000 characters. Split longer documents at paragraph breaks and check each part in order.
- Each check uses 1 word credit per word and isn't saved to the user's GPTZero history.
- If the user asks to proofread but hasn't provided the text, ask for it.

## Report the result

Show the issues in a table with the columns Check, Suggestion, and Reason, one row per issue, followed by a 1-2 sentence plain-language explanation of each issue. If there are no issues, say so.

## Apply fixes

Only rewrite the text when the user asks for a corrected version. Then replace each `excerpt` at its `document_offset` with its `suggestion`, and change nothing the check didn't flag. A grammar issue and a clarity issue for the same sentence are alternatives: apply one, or apply the grammar fix and run the clarity check again on the result.

## Handle errors

When the tool returns an error, relay its message plainly. If the user is out of words, say so and suggest checking their usage or plan in their GPTZero account rather than retrying.
