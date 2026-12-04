# GPTZero

Check whether writing was produced by AI and verify that its citations are real, using your GPTZero account.

## What it does

The plugin connects to the GPTZero MCP server at `https://api.gptzero.me/mcp` and adds two skills:

- **detect-ai-writing**: scans text for AI writing with GPTZero's basic or advanced AI detection, and looks up how many GPTZero words you have left.
- **check-citations**: runs GPTZero's hallucination scan, which checks whether each citation in a document exists online, flags uncited or unsupported claims, and retrieves sources that support or contradict them.

The server provides four tools: `ai_detection`, `advanced_ai_detection`, `hallucination_scan`, and `get_usage_stats`.

## Use it

Connect the GPTZero connector and sign in with your GPTZero account. Then paste or attach a document and ask, for example:

- "Check whether this essay was written by AI."
- "Which sentences in this look AI-generated?"
- "Verify that the citations in this paper are real."
- "How many GPTZero words do I have left this month?"

The advanced AI scan and the hallucination scan require a paid GPTZero plan. AI detection results are probabilistic: treat them as one signal, not as proof.

## Data

When you run a scan, the text you ask to scan is sent to GPTZero at `api.gptzero.me`. Each scan uses your GPTZero word credits and is saved to your GPTZero scan history, where you can view it at `app.gptzero.me`. The usage lookup reads your plan and word usage for the current billing cycle. The plugin itself stores nothing and sends data nowhere else. See the [GPTZero privacy policy](https://gptzero.me/privacy-policy.html) and [terms of use](https://gptzero.me/terms-of-use.html).

## Support

Visit [support.gptzero.me](https://support.gptzero.me) or email support@gptzero.me.
