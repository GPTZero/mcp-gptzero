---
name: detect-ai-writing
description: Check whether text was written by AI using GPTZero. Use when the user asks if an essay, assignment, article, email, or other writing is AI-generated, human-written, or mixed, wants to know which sentences look AI-written, or asks how many GPTZero words or credits they have left.
---

# Detect AI writing with GPTZero

## Choose the scan

- `ai_detection`: the default. Use it for a fast verdict on whether text is human, AI, or mixed.
- `advanced_ai_detection`: use it when the user asks which sentences drive the verdict, wants a sentence-by-sentence explanation, or asks for the most accurate scan. It requires a paid GPTZero plan; if it fails for that reason, offer the basic scan instead.
- `get_usage_stats`: use it when the user asks about remaining words or credits, and before scanning a long document or several documents, so you can confirm `words_left` covers the scan.

Every scan uses the user's word credits and is saved to their GPTZero history, so don't run the same scan twice and don't scan text the user didn't ask about.

## Send the text

- Pass the document's full text, exactly as written, in `text`. Don't summarize, translate, correct, or reformat it first: edits change the result.
- If the user attached a file, extract its text and send that.
- Scan separate documents separately rather than joining them into one scan.
- If the user asks for a scan but hasn't provided the text, ask for it.

## Report the result

1. Lead with the verdict (`predicted_class`) and how confident it is (`confidence_category`).
2. Give the document-level probabilities from `class_probabilities` as percentages.
3. Point to the sentences that matter:
   - Basic scan: quote a few sentences where `highlight_for_ai` is true.
   - Advanced scan: quote the sentences with `interpretability_designation` of `"ai"` and the highest `interpretability_value`, and mention any strongly human-leaning ones.
4. Link to the saved scan with `scan_url`.

Keep it short. Don't paste the raw JSON or list every sentence.

AI detection is probabilistic. Present the result as a signal, not proof, and never state that a specific person cheated or used AI. When the result could affect someone (grading, discipline, hiring, publication), suggest weighing it alongside other evidence, such as earlier drafts or a conversation with the writer.

## Handle errors

When a tool returns an error, relay its message plainly. For example, if the user is out of words or the scan needs a paid plan, say so and suggest checking their usage or plan in their GPTZero account. Don't retry a scan that failed for one of those reasons.
