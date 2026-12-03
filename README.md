# The One Percent Excuse

[![make.fun · u-pad1221-the-one-percent-excuse-81abf91a](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-percent-excuse-81abf91a)
[![rank](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/satriax30-commits/makefun-one-percent-excuse/rank.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-percent-excuse-81abf91a)
[![reward](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/satriax30-commits/makefun-one-percent-excuse/reward.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-percent-excuse-81abf91a)

The funniest excuse a laptop gives for dying at one percent battery — in
one line, in the laptop's own voice. This laptop is a martyr, not a victim:
it donated its last 1% through the USB port so its owner's phone could order
tonight's pizza, and now it goes dark before the driver even arrives.

> I donated my last 1% to your phone through the USB port — it needed 4% to order tonight's pizza, and now I'm the one going dark before the driver arrives.

## Run it

```sh
/home/hatch/workspace/makefun/node22/bin/node main.ts
```

This writes the single entry line to `/output/entry.txt` (or to
`$MAKEFUN_OUTPUT_DIR/entry.txt` when set). Deterministic: no clock, no
randomness, no network, no file reads — the entry is a fixed constant, so
every run produces byte-identical output.
