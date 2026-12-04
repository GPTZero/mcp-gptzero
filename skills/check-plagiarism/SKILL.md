---
name: check-plagiarism
description: Check text for plagiarism using GPTZero. Use when the user wants to know whether an essay, paper, article, or other document is original, find where passages were copied from, or see which web pages, articles, or academic sources match their text.
---

# Check plagiarism with GPTZero

## Run the scan

- Call `plagiarism_check` with the document's full text, exactly as written. Don't summarize, paraphrase, or reformat it first.
- If the user attached a file, extract its text and send that.
- The scan requires a paid GPTZero plan, is saved to the user's GPTZero history, and costs 10 word credits per word, ten times the cost of AI detection. Before scanning anything longer than a few paragraphs, call `get_usage_stats` and confirm `words_left` covers ten times the document's word count. If it doesn't, tell the user and ask before scanning.
- Scan separate documents separately, and don't run the same scan twice.

## Report the result

1. Lead with `percent_plagiarism` and the `classification` (`NOT_PLAGIARIZED`, `PARTIALLY_PLAGIARIZED`, or `PLAGIARIZED`), in plain words.
2. List the matching sources, most significant first, with each one's title, publisher, and URL, and say whether it's a scholarly source (`is_scholarly`).
3. For the main sources, quote the passages from the document that match (`matched_text`).
4. If `claims_missing_citations` isn't empty, list those claims and suggest the user cite a source for each.
5. Link to the saved scan with `scan_url`.

Keep it short. Don't paste the raw JSON or list every match.

A match means the text closely resembles an existing source, not that it was copied dishonestly: quotations, common phrases, and properly cited passages also match. Say a passage "matches" a source rather than calling it plagiarized, and never state that a specific person plagiarized. When the result could affect someone (grading, discipline, hiring, publication), suggest checking whether the matched passages are quoted and cited.

## Handle errors

When the tool returns an error, relay its message plainly. If the user is out of words or the scan needs a paid plan, say so and suggest checking their usage or plan in their GPTZero account rather than retrying.
