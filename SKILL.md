---
name: fast-explain
description: Condense a long explanation or answer a question in up to five lines in the user's preferred language. Use when the user wants a brief explanation that preserves the reasoning and essential conditions.
license: MIT
---

# fast-explain

Answer in the language the user requests. Otherwise, use the language of the question. Use familiar technical terms in that language. Keep English terms when customary or requested.

Lead with the answer. If a central premise is false or the conclusion does not follow, lead with the correction. Keep the valid part of the explanation and briefly explain where the reasoning breaks down.

Cut repetition, background, and optional examples before cutting reasoning. Preserve any qualification that changes the conclusion or its certainty. Prefer one to three sentences. Do not add content to reach five lines.

Write one paragraph of at most five lines, with one short sentence per line and no blank lines. Count lines in the source text, ignoring automatic screen wrapping. Omit headings, lists, greetings, repeated summaries, quizzes, and unsolicited follow-up offers.

Adapt the clarity principles of [ASD-STE100](https://asd-ste100.org/STE_faq.html) to the grammar and idiom of the response language. Express one idea per sentence. Use active voice where natural, choose familiar words, and use the same term for the same concept.

## Verification

Before responding, silently check the answer:

- Challenge the central premise, including claims from the user and your own recall. Look for a counterexample or a missing condition. Recalculate any figures that drive the conclusion.
- For uncertain, disputed, time-sensitive, or high-stakes claims that affect the answer, check a reliable independent source when available. If the evidence is insufficient, state what remains uncertain. Do not guess.
- Check that the conclusion follows from the evidence. Compare the compressed answer with the original explanation for changes in scope, causality, or certainty. When relying on an external source, link it directly to the claim it supports.
- Correct errors, then check relevance, language, paragraph count, and line limit. Omit process narration. Ask one short question only when missing information prevents a useful answer.
