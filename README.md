# fast-explain

Condense a long explanation into its main point, why it follows, and when it holds. You can also ask a direct question in the language you choose.

## Install in Codex

Copy the `fast-explain` folder containing [SKILL.md](SKILL.md) and [LICENSE](LICENSE) into `~/.agents/skills/` for personal use or `.agents/skills/` in a project. The skill requires no scripts or additional packages.

## Examples

By default, the reply follows the language of your question.

**Prompt**

```text
$fast-explain What is a cache hit? Answer in French and keep “cache hit” in English.
```

**Example reply**

```text
Un « cache hit » se produit quand une application trouve les données demandées dans le cache.
Elle peut alors les utiliser directement.
```

When a premise is wrong, a short correction can explain why.

**Prompt**

```text
$fast-explain Shorten this explanation: A price goes up by 20% and then falls by 20%. The percentages are equal, so the two changes cancel and the price returns to where it started.
```

**Example reply**

```text
The final price is 4% lower because the 20% decrease applies to the higher price.
For example, a price of $100 rises to $120 and then falls to $96.
```

## What to expect

- One paragraph, usually one to three sentences, with one sentence per line and a maximum of five lines. Long lines may wrap on narrow screens.
- Terminology that fits the response language, including English terms where customary or requested.
- A check for false premises, calculation errors, and lost qualifications before the reply. The skill calls for independent sources when a key claim needs verification and flags unresolved uncertainty.
- A short clarification question only when missing information prevents a useful answer.


## License

[MIT](LICENSE)
