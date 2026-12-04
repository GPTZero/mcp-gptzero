# GPTZero

Check whether writing was produced by AI, verify that its citations are real, check it for plagiarism, and proofread it, using your GPTZero account.

## What it does

The plugin connects to the GPTZero MCP server at `https://api.gptzero.me/mcp` and adds four skills:

- **detect-ai-writing**: scans text for AI writing with GPTZero's basic or advanced AI detection, and looks up how many GPTZero words you have left.
- **check-citations**: runs GPTZero's hallucination scan, which checks whether each citation in a document exists online, flags uncited or unsupported claims, and retrieves sources that support or contradict them.
- **check-plagiarism**: runs GPTZero's plagiarism scan, which finds passages that match web pages, articles, and academic sources, and flags claims that are missing citations.
- **proofread**: runs GPTZero's grammar check, which finds spelling, grammar, and clarity issues in English text and suggests a rewrite for each.

The server provides six tools: `ai_detection`, `advanced_ai_detection`, `hallucination_scan`, `plagiarism_check`, `grammar_check`, and `get_usage_stats`.

## Use it

Connect the GPTZero connector and sign in with your GPTZero account. Then paste or attach a document and ask, for example:

- "Check whether this essay was written by AI."
- "Which sentences in this look AI-generated?"
- "Verify that the citations in this paper are real."
- "Is this essay original, or does it match anything online?"
- "Proofread this draft for grammar and clarity."
- "How many GPTZero words do I have left this month?"

The advanced AI scan, the hallucination scan, and the plagiarism scan require a paid GPTZero plan. AI detection results are probabilistic: treat them as one signal, not as proof.

## Data

When you run a scan, the text you ask to scan is sent to GPTZero at `api.gptzero.me`. Each scan uses your GPTZero word credits. AI detection, hallucination, and plagiarism scans are saved to your GPTZero scan history, where you can view them at `app.gptzero.me`; grammar checks aren't saved. The usage lookup reads your plan and word usage for the current billing cycle. The plugin itself stores nothing and sends data nowhere else. See the [GPTZero privacy policy](https://gptzero.me/privacy-policy.html) and [terms of use](https://gptzero.me/terms-of-use.html).

## Support

Visit [support.gptzero.me](https://support.gptzero.me) or email support@gptzero.me.
