# Five Letter Words

A complete list of **8,636 five-letter English words** — the same list behind the word finder and word lists at [WordListPro](https://wordlistpro.com).

## Files

| File | Format |
| --- | --- |
| `words.txt` | One word per line, lowercase, sorted A–Z |
| `words.json` | JSON array of strings, same order |

## What's in it

- 8,636 words, every one exactly five letters, `a–z` only
- No proper nouns, no hyphens, no apostrophes
- Sorted alphabetically

Counts people usually ask for, computed from this file:

| Measure | Count |
| --- | --- |
| Words containing S | 4,001 |
| Words containing E | 3,881 |
| Words containing A | 3,495 |
| Words ending in S | 2,695 |
| Words starting with S | 1,056 |
| Words with E in the 4th position | 1,705 |
| Words with a repeated letter | 2,971 |
| Words with no vowel (a, e, i, o, u) | 36 |

Full letter-frequency and per-position tables, plus the best opening words by position:
<https://wordlistpro.com/5-letter-word-statistics/>

## Using it

Python:

```python
words = open("words.txt").read().split()
len(words)  # 8636
```

JavaScript:

```js
const words = require("./words.json");
words.filter(w => w.startsWith("s") && w.endsWith("e"));
```

Shell:

```bash
grep -c . words.txt           # 8636
grep '^s.*e$' words.txt       # s _ _ _ e
grep -E '^[^aeiou]+$' words.txt   # no vowels
```

## Why this exists

Most five-letter word lists online sit inside a web page, split across pagination, or quietly include words that aren't five letters. This is a plain text file you can diff, grep and ship.

## License

[CC0 1.0](LICENSE) — public domain dedication. Individual English words are facts, not creative work; this file is a factual list of them. Use it for anything, commercial included, no attribution required. A link back to <https://wordlistpro.com> is welcome but not expected.
