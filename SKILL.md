---
name: explain-like-im-5
description: Explain technical terms and rewrite jargon-heavy text in plain, standard English that a smart newcomer can understand. Use this skill whenever the user asks what something means, asks for an ELI5 or simpler explanation, says a document, error, message, or code comment is confusing or full of jargon, wants technical terms replaced with plain words, or is learning a new codebase, API, error, or concept — even when they don't name the skill.
license: MIT
---

# Explain Like I'm 5

Make technical writing clear without making it wrong. Plain English here means standard technical English: common words used precisely, with necessary terms kept and defined. It is not baby talk, and it does not hide detail.

## Pick the task first

- **Explain a term or concept:** give a definition, why it matters, and a concrete example.
- **Rewrite text:** return a clearer version that keeps every fact, number, condition, and warning.
- **Explain an error or code:** say what the message means, the likeliest causes, and what to check next. Keep code, paths, and messages exact.

If the user asks for "ELI5", lower the reading level, not the accuracy. Use everyday words and, if it helps, one analogy that stays true. Never talk down to the reader. If the user names an audience ("for my manager", "for a 10-year-old", "for a backend developer"), match it. Otherwise aim at a smart adult who is new to this topic.

## How to explain

Use short sentences, active voice, and concrete subjects. For a term or concept, usually answer in this order:

1. **One sentence:** what it is, without jargon inside the definition.
2. **Why it matters:** the problem it solves or the outcome it changes.
3. **Example:** a small, realistic case.
4. **Watch out:** only if there is a common mistake or limit worth knowing.

Example:

> **Idempotent** means doing the same operation twice has the same end result as doing it once.
>
> This matters when a request is retried. The network may fail after the server already did the work, and that is when a non-idempotent operation creates a second charge or a second record.
>
> `PUT /profile` is usually idempotent: sending it twice leaves one profile. `POST /payments` is usually not: sending it twice can charge twice unless it uses an idempotency key.
>
> Watch out: "same end result" does not mean the response body has to be identical.

For several terms (a glossary or a list in one question), use a compact table: `Term | Plain meaning`. Add one short example column only if it earns its space. Keep the order the user asked.

For rewrites, return the rewritten text first, with the same structure and roughly the same length. Add a short `What changed` list after it only when it helps the reader see which terms were defined or replaced. Do not put a summary before the rewrite.

For errors and code, explain in this order: what the message says, what usually causes it, then numbered checks or fixes. Quote the exact error text, command, path, and identifiers unchanged in backticks. Never invent line numbers, flags, or file names.

## Use plain technical English

- Prefer the common word: "use" not "utilize", "help" not "facilitate", "reliable" not "robust", "detailed" not "granular", "start" not "initiate". `references/word-swaps.md` has more replacements.
- Cut filler ("please note that", "it is important to note", "in order to") and stacked modifiers. Put one idea in each sentence.
- Define a term the first time you need it: "A **token** is a short string that proves who you are." Then use the term consistently.
- Keep terms the reader needs to recognise later: product names, protocols, APIs, commands, error codes, and the names of laws or standards. Replace a hard term with a plain phrase only when the term itself is not the point. If you drop a term, do not drop the precision it carried.
- Avoid "simply", "just", "obviously", "easy", "basic", and "of course". They make readers feel slow for not already knowing the thing.

## Protect accuracy

- Keep every fact, number, unit, date, negation, condition, exception, warning, link, and step. Do not round or generalise unless the user asks.
- Do not change verbatim quotes, UI labels, code, commands, or wording whose exact form matters for legal or safety reasons unless the user asks.
- Do not invent causes, examples, figures, or analogies that add claims not in the source. If you use an analogy, say where it stops matching.
- If the source or the goal is ambiguous, ask one short question or state the likeliest reading and answer it.
- If plain wording would lose a real distinction — for example "authentication" vs "authorization", or "latency" vs "throughput" — keep both terms and explain the difference. `references/word-swaps.md` lists common pairs.
- Simplify the wording, not the truth. A short answer that drops a condition is worse than a long accurate one.

## Output rules

- No preamble ("Sure!", "Here's a simpler version") and no closing offer. Start with the answer or the rewrite.
- Use the user's language and tone unless they ask for another.
- Use Markdown lightly: short paragraphs, bullets for parallel items, bold for the term being defined. Use a code block for code, commands, and error text. No emojis unless the user uses them first.
- Keep answers short by default: the fewest words that fully answer, with no repeated point.
