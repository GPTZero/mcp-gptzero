---
name: identify-ai-writing
description: Checks a draft, essay, paper, or other document for AI-generated writing with GPTZero, explains the overall result, and points out the passages with the strongest AI and human signals. Use when the user asks whether text was written by AI, wants to know which parts of a document look AI-generated, or wants a deeper AI check on a long paper.
---

# Identify AI writing

Use the GPTZero MCP server to check whether a document was written by AI and explain which passages drive the result.

## Step 1: Get the full text

Use the complete text the user shared or attached. If they only described a document, ask them to paste it or attach it. Don't scan a summary or an excerpt you wrote yourself.

## Step 2: Choose the scan

- Call `ai_detection` for a quick verdict, which is the default.
- Call `advanced_ai_detection` when the user asks for a deeper or more accurate check, wants to know which sentences look most AI-written, or is checking a long paper. It requires a GPTZero plan that includes advanced scans; if it returns a plan error, relay the message and offer `ai_detection` instead.

Scan the document once, then answer follow-up questions from that result. Scans use credits from the user's plan.

## Step 3: Explain the result

1. Lead with the verdict (`predicted_class`: human, ai, or mixed) and its `confidence_category`, then the class probabilities exactly as returned.
2. Flag the sections with the strongest AI signals:
   - From `ai_detection`, quote the sentences where `highlight_for_ai` is true.
   - From `advanced_ai_detection`, quote the sentences designated `"ai"` with the highest `interpretability_value`.
3. Flag the sections with the strongest human signals, such as the sentences designated `"human"` with the highest `interpretability_value`, or the lowest `generated_prob`.
4. Quote only the few sentences that matter. Don't paste every sentence or the raw JSON.
5. Link to `scan_url` so the user can see the full scan in GPTZero.

AI detection gives a probability, not proof. When the result is mixed or the confidence is low, say so plainly instead of overstating it.
