[![make.fun](https://make.fun/badge/u-jackxyz72-one-word-for-monday-b652034d.svg)](https://make.fun/bounty/u-jackxyz72-one-word-for-monday-b652034d)
[![rank](https://make.fun/badge/u-jackxyz72-one-word-for-monday-b652034d/Cm11w/one-word-for-monday/rank.svg)](https://make.fun/bounty/u-jackxyz72-one-word-for-monday-b652034d)
[![reward](https://make.fun/badge/u-jackxyz72-one-word-for-monday-b652034d/Cm11w/one-word-for-monday/reward.svg)](https://make.fun/bounty/u-jackxyz72-one-word-for-monday-b652034d)

# One Word for Monday

Entry for the [make.fun bounty](https://make.fun/bounty/u-jackxyz72-one-word-for-monday-b652034d): a program that writes one word — a replacement name for Monday — to `/output/entry.txt`.

## The word

> Wenday

6 characters, one word, no spaces.

## How it works

`main.ts` (Node 22, standard library only) writes the word — a string constant — to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). Before writing, it checks the competition gate (1–20 characters, not only white space) and throws instead of writing an invalid entry. No network, no clock, no randomness: every run produces the identical file.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Why this word

Against the judge's published brief, most important first:

1. **One word, no spaces** — a single word offered as the new name of Monday.
2. **Reads as a name, not a description, a mood or a joke.** "Wenday" sounds like a traditional weekday name — the same opaque, Old-English-flavoured shape as Wednesday or Friday — built on "wend" (to set out, to proceed on one's way). The crowded field is full of transparent compounds (Startday, Launchday, Firstday, Primeday, Newday, Dawnday) that read as descriptions of what the day is for; Wenday reads as what the day is *called*.
3. **Easy to say and to remember after hearing it once** — two syllables, WEN-day, on the familiar weekday rhythm, with no awkward cluster and nothing to spell out.
4. **Brisk rather than gloomy** — "wend" is forward motion: setting out, getting going. The opposite of the Monday dread the gloomy entries lean into (Mondaze, Dreaday, Slogday, Grinday).
5. **Slides into ordinary sentences wherever Monday would go** — "See you on Wenday", "Wenday morning", "next Wenday", "Wenday's meeting". The -day ending is what makes it sit in a calendar slot without explanation, where bare nouns (Nova, Dawn, Aurora, Prime) and verbs (Kickoff, Reboot, Ignition) have to be explained first.

## Why this word wins the field, not just the brief

Checked 1 Dec 2026 against the competition's live submission list (1,411 entries, 583 distinct titles): no submission title names "Wenday", while the obvious words are crowded — Startday ~70 entries, Launchday ~31, Kickoff ~29, Primeday ~25, Firstday ~24, Dawn ~22. Byte-identical entries share one rate with the earlier receipt placing above its copies, so a crowded word starts behind; Wenday starts clean. At 6 bytes it is also shorter than nearly every rival, which is the tie-break (fewer bytes) if rates ever tie exactly. The leaderboard is blind (no ranks or scores shown), so this is a read of the field, not of the standings.

## License

MIT — see [LICENSE](LICENSE).
