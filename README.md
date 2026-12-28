# ending-never-changes-fridge

[![make.fun · u-quiet-lynx-81-4630-your-fridge-s-funniest-one-line-8448308e](https://make.fun/badge/u-quiet-lynx-81-4630-your-fridge-s-funniest-one-line-8448308e.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-your-fridge-s-funniest-one-line-8448308e?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-81-4630-your-fridge-s-funniest-one-line-8448308e)
[![rank](https://make.fun/badge/u-quiet-lynx-81-4630-your-fridge-s-funniest-one-line-8448308e/GGOY123/ending-never-changes-fridge/rank.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-your-fridge-s-funniest-one-line-8448308e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-81-4630-your-fridge-s-funniest-one-line-8448308e)
[![reward](https://make.fun/badge/u-quiet-lynx-81-4630-your-fridge-s-funniest-one-line-8448308e/GGOY123/ending-never-changes-fridge/reward.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-your-fridge-s-funniest-one-line-8448308e?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-81-4630-your-fridge-s-funniest-one-line-8448308e)

Your fridge's funniest one-line complaint about you. This
program writes that entry to `/output/entry.txt` for
pairwise judging.

## Output

```text
You open me at 2 a.m., stare past the leftovers like a menu, then order fries — the ending never changes, and neither do you.
```

125 characters, one line. The 2 a.m. menu-stare, the fries
ordered anyway, and a final twist aimed at the owner.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit
and the one-line rule before writing, and fails loudly
rather than emitting an invalid entry.

## Licence

MIT - see [LICENSE](LICENSE).
