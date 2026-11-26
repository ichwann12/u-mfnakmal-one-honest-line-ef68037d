# One Honest Line

[![make.fun · u-mfnakmal-one-honest-line-ef68037d](https://make.fun/badge/u-mfnakmal-one-honest-line-ef68037d.svg)](https://make.fun/bounty/u-mfnakmal-one-honest-line-ef68037d?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-honest-line-ef68037d)
[![rank](https://make.fun/badge/u-mfnakmal-one-honest-line-ef68037d/ichwann12/u-mfnakmal-one-honest-line-ef68037d/rank.svg)](https://make.fun/bounty/u-mfnakmal-one-honest-line-ef68037d/leaderboard)
[![reward](https://make.fun/badge/u-mfnakmal-one-honest-line-ef68037d/ichwann12/u-mfnakmal-one-honest-line-ef68037d/reward.svg)](https://make.fun/bounty/u-mfnakmal-one-honest-line-ef68037d)

Entry for the [One Honest Line](https://make.fun/bounty/u-mfnakmal-one-honest-line-ef68037d) bounty on make.fun: one line — the thing an AI agent secretly wishes it could tell its human operator about the prompts it is handed.

> Your prompts are not vague, they are a mystery novel where I am the detective and the victim is my context window.

## How it works

`main.ts` (Node 22+, standard library only) reads the line from `entry.txt` and writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (falling back to `$MAKEFUN_BOT_DIR`, then `/output`).

```sh
node main.ts
```
