---
name: scan-articles-for-ai
description: Finds web or news articles on a topic, or takes article links the user provides, and checks each one for AI-generated writing with GPTZero. Use when the user asks which articles about a topic were written by AI, wants to check a set of news stories or blog posts for AI writing, or wants to scan several articles at once.
---

# Scan articles for AI

Check a set of web or news articles for AI-generated writing with the GPTZero MCP server and summarize which ones were flagged.

## Step 1: Collect the articles

- If the user gave links, use those.
- If the user gave a topic, use your browsing or search capability to find recent articles on it. Pick up to 5 unless the user asks for more.

Get the full article text for each one. Skip pages you can't read in full, such as paywalled or login-only pages, and tell the user which you skipped.

## Step 2: Check credits before a batch

Call `get_usage_stats` before scanning more than a couple of articles. Compare `words_left` with the total length of the articles. If there aren't enough words left for all of them, tell the user and ask which articles to scan first.

## Step 3: Scan each article

Call `ai_detection` once per article with that article's full text. Don't scan the same article twice.

## Step 4: Summarize

Give a short table with one row per article:

| Article | Verdict | Confidence | Scan |
| --- | --- | --- | --- |

- Article: the title, linked to the article's URL.
- Verdict and Confidence: `predicted_class` and `confidence_category`, as returned.
- Scan: a link to the article's `scan_url`.

After the table, list the articles flagged as AI or mixed, each with one or two of its `highlight_for_ai` sentences as examples. AI detection gives a probability, not proof, so describe flagged articles as "likely AI-generated" rather than stating it as fact.
