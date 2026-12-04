---
name: verify-citations
description: Checks the citations and references in a paper, essay, or report with GPTZero's hallucination scan, flags citations that can't be found online and may be fabricated, and reports which sources support or contradict the claims they're cited for. Use when the user asks to verify references, validate a bibliography, check for fake or hallucinated citations, or check whether claims are properly cited.
---

# Verify citations

Use the GPTZero MCP server's `hallucination_scan` to find fabricated citations and check whether cited sources back up the claims in the text.

## Step 1: Get the full text

Use the complete document, including its bibliography or references section. If the user only shared part of it, ask for the rest, since citations without their reference entries can't be checked properly.

## Step 2: Run the scan

Call `hallucination_scan` once with the full text. It requires a GPTZero plan that includes hallucination scans; if it returns a plan error, relay the message.

Long documents can take several minutes. If the result has `status: "running"`, share `scan_url`, tell the user the results will appear there, and don't run the scan again.

## Step 3: Report the results

1. Start from the `summary`: how many citations were checked and how many weren't found online.
2. Flag likely fabricated citations first. For each citation whose verdict isn't "found online", give the citation as written, its verdict, and GPTZero's explanation of why it may not exist.
3. For citations that were found, report which ones support the claims they're cited for, and call out claims whose citation contradicts them or is unclear.
4. List uncited claims. If the scan retrieved sources for them, name the most relevant source titles and URLs.
5. If the document has no citations, share the sources the scan retrieved that support the claims it identified.
6. Link to `scan_url`.

Only suggest sources that the scan returned. Don't invent or recall citations yourself.

## Step 4: Offer to fix the issues

Ask whether the user wants help fixing the problems, for example by replacing a citation that wasn't found with one of the sources the scan returned, or by adding citations for uncited claims.
