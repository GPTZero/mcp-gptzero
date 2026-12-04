# GPTZero

Connect [GPTZero](https://gptzero.me) to ChatGPT, Claude, Codex and other AI assistants to check whether text was written by AI, verify citations, scan for plagiarism and proofread, using your existing GPTZero plan.

This repository packages the GPTZero MCP server as a plugin for the ChatGPT and Claude directories. The server itself is hosted by GPTZero.

## Server URL

```txt
https://api.gptzero.me/mcp
```

You sign in with your GPTZero account the first time your assistant connects. No API key is needed. See the [MCP docs](https://docs.gptzero.me/mcp) for setup steps in each assistant.

## Tools

- `ai_detection`: checks whether text is human-written, AI-generated or mixed.
- `advanced_ai_detection`: a slower, more accurate AI scan that explains which sentences drive the result.
- `hallucination_scan`: checks that citations exist and that claims are supported by their sources.
- `plagiarism_check`: finds passages that match web pages, articles and academic sources.
- `grammar_check`: finds spelling, grammar and clarity issues in English text and suggests a rewrite for each.
- `get_usage_stats`: gets your word usage for the current billing cycle.

Advanced AI detection, hallucination scans and plagiarism checks need a GPTZero plan that includes them. Scans use credits from your plan; see [how credits are calculated](https://support.gptzero.me/articles/8011707113-how-are-credits-used-calculated).

## Skills

| Skill | What it does |
| --- | --- |
| [`identify-ai-writing`](skills/identify-ai-writing/SKILL.md) | Explains an AI detection verdict and the passages with the strongest AI and human signals |
| [`verify-citations`](skills/verify-citations/SKILL.md) | Flags fabricated citations and claims their sources don't support |
| [`scan-articles-for-ai`](skills/scan-articles-for-ai/SKILL.md) | Finds web or news articles and checks each one for AI writing |
| [`proofread`](skills/proofread/SKILL.md) | Fixes spelling, grammar and clarity issues |

## Layout

- `.mcp.json`: the hosted MCP server
- `.codex-plugin/plugin.json`: ChatGPT and Codex manifest, including directory listing and review details
- `.claude-plugin/plugin.json`: Claude manifest
- `skills/`: workflow skills bundled with the plugin
- `assets/`: icons

## Support

[support.gptzero.me](https://support.gptzero.me) or team@gptzero.me. See our [privacy policy](https://gptzero.me/privacy-policy.html) and [terms of use](https://gptzero.me/terms-of-use.html).
