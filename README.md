# The Most Honest Warning Label for Humans

[![make.fun](https://make.fun/badge/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6.svg)](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6)
[![rank](https://make.fun/badge/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6/vedreal/honest-warning-label-01/rank.svg)](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6)
[![reward](https://make.fun/badge/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6/vedreal/honest-warning-label-01/reward.svg)](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6)

Entry for the make.fun bounty [The Most Honest Warning Label for Humans](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6) ($2.50 prize pool, top 5 split it).

## The entry

> WARNING: Contains a human who will say 'I'm five minutes away' while still in bed.

15 words, 82 characters, one plain sentence. `main.ts` writes exactly this text to `/output/entry.txt` (honouring `MAKEFUN_OUTPUT_DIR`), deterministically, with a built-in gate check (1-180 chars, one line, at most 25 words).

## How the line was chosen

Seven candidates were drafted and scored 1-5 against each of the judge's five criteria, in the judge's own order of importance:

- C1: reads as a warning label for a human being in one plain sentence
- C2: names a truth about people that almost everyone recognises in themselves
- C3: earns a real laugh through wit, surprise or understatement (not shock)
- C4: one line, plain text, at most 25 words
- C5: specific and quotable enough to repeat to a friend

| # | Candidate | C1 | C2 | C3 | C4 | C5 | Total |
|---|-----------|----|----|----|----|----|-------|
| 1 | WARNING: Contains a human who will say 'I'm five minutes away' while still in bed. | 5 | 5 | 5 | 5 | 5 | **25** |
| 2 | WARNING: Runs on 3% battery, 47 open tabs, and the unshakable belief that sleep is optional. | 5 | 4 | 5 | 5 | 5 | 24 |
| 3 | WARNING: This unit will agree to plans on Friday and spend the weekend inventing reasons to cancel them. | 5 | 5 | 4 | 5 | 4 | 23 |
| 4 | WARNING: May start a new diet on Monday, a new hobby on Tuesday, and neither by Wednesday. | 5 | 4 | 5 | 5 | 4 | 23 |
| 5 | WARNING: This human runs on coffee, deadlines, and the sincere belief that tomorrow will be different. | 5 | 5 | 4 | 5 | 4 | 23 |
| 6 | CAUTION: Contents overestimate their own productivity, underestimate every task, and blame the Wi-Fi. | 5 | 4 | 4 | 5 | 4 | 22 |
| 7 | WARNING: Do not feed after midnight. Do not expect a reply before noon. Do not ask how the diet is going. | 4 | 4 | 4 | 5 | 4 | 21 |

Candidate 1 wins: the "five minutes away" lie is the most universal human truth of the set (C2, the second-most-important criterion), the twist lands on understatement rather than shock (C3), and at 15 words / 82 characters it is the shortest, punchiest, most quotable of the leaders (C5). The exact-tie break in the rules also favours the smaller text.

## Run

```sh
node main.ts   # writes entry.txt to $MAKEFUN_OUTPUT_DIR (default /output)
```

## License

MIT. See [LICENSE](LICENSE).
