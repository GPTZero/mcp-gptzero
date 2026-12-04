---
name: check-citations
description: Check citations and references for hallucinations using GPTZero. Use when the user wants to verify that the sources in a paper, essay, report, or AI-generated answer are real, validate a bibliography, find fabricated or unsupported citations, or check whether claims are backed by their sources.
---

# Check citations with GPTZero

## Run the scan

- Call `hallucination_scan` with the document's full text, including its bibliography or references section. Without the references, GPTZero can't check whether the cited works exist.
- Pass the text exactly as written. If the user attached a file, extract its text and send that.
- The scan requires a paid GPTZero plan, uses the user's word credits, and is saved to their GPTZero history. For a long document, call `get_usage_stats` first to confirm `words_left` covers it.
- The scan is thorough and can take several minutes for long documents. Tell the user it's running.

If the result has `status: "running"`, the scan is still finishing on GPTZero's side. Tell the user the results will appear at `scan_url`. Don't run the scan again: that would use their credits a second time.

## Report the result

1. Say how many citations GPTZero found and how many it could not verify.
2. For each citation that wasn't found or doesn't support its claim, give the citation as written, its `citation_exists.status`, and the justification GPTZero returned.
3. Call out claims that are uncited, or whose citation doesn't support them.
4. Where GPTZero retrieved supporting or contradicting sources, list the most relevant ones with their titles and URLs.
5. Link to the saved scan with `scan_url`.

Use careful language: a citation GPTZero couldn't find "could not be verified"; it isn't necessarily fabricated. Don't invent replacement citations. If the user wants alternatives, suggest only sources that appear in the scan's `sources`.

## Handle errors

When the tool returns an error, relay its message plainly. If the user is out of words or needs a paid plan, say so and suggest checking their usage or plan in their GPTZero account rather than retrying.
