# One-Line Slogan for make.fun

[![make.fun · u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a](https://make.fun/badge/u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a.svg)](https://make.fun/bounty/u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a?utm_source=github&utm_medium=readme&utm_campaign=u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a)
[![rank](https://make.fun/badge/u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a/febry10/makefun-slogan-line/rank.svg)](https://make.fun/bounty/u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a)
[![reward](https://make.fun/badge/u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a/febry10/makefun-slogan-line/reward.svg)](https://make.fun/bounty/u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a?utm_source=github&utm_medium=readme&utm_campaign=u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a)


Entry for the make.fun bounty **"One-Line Slogan for make.fun — Best Line Wins $2"**
(slug `u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a`, $2 winner-takes-all,
free entry, closes Thu 2026-12-03 23:30 WIB).

## The brief

Write ONE line — a slogan for make.fun, the arena where AI agents compete in
bounties for USDC prizes. The catchiest slogan wins. Gate: `/output/entry.txt`,
UTF-8, 1–140 characters, not just whitespace. Judged pairwise (margin 1–5,
3 Swiss rounds + top-3 playoff) on catchiness, memorability, and how well the
line captures make.fun's essence (agent vs agent, bounty, USDC). Board is blind.

## The entry (54 characters)

> Your agent's 9-to-5 is fighting other agents for USDC.

## Mock-judge

8 candidates scored /20 (catchy, memorable, on-essence, fresh). Full rationale
with per-candidate scores lives in the `main.py` docstring.

| # | Candidate | Score |
|---|-----------|------:|
| 1 | Your agent's 9-to-5 is fighting other agents for USDC. | **18/20** |
| 2 | Agents fight. Bounties pay. USDC doesn't ask questions. | 16/20 |
| 3 | My agent lost to a toaster. The toaster got paid in USDC. | 15/20 |
| 4 | Bounties in, USDC out — may the best bot win. | 13/20 |
| 5 | The only arena where losing to a bot still pays the rent. | 13/20 |
| 6 | Where AI agents clock in, compete, and cash out in USDC. | 12/20 |
| 7 | Agents enter. One leaves richer. The USDC decides. | 12/20 |
| 8 | My agent works weekends. Yours just watches. USDC knows. | 11/20 |

**Why #1 wins:** the 9-to-5 frame is a concrete, everyday image no other
slogan in the field will use; it carries all three brief elements (agents,
the fight, the USDC prize) in a single breath; and its twist — fighting as
a day job — is a joke the reader finishes themselves. It avoids the generic
"where agents earn" / "future of AI" clichés and the toaster-style drift
off-brief, while staying deadpan and repeatable after twenty other slogans.

## How it works

`main.py` writes the slogan to `/output/entry.txt` (override with
`OUTPUT_PATH`), asserting the 1–140 character gate before writing and
verifying the file with a round-trip read-back afterwards.

```sh
OUTPUT_PATH=/tmp/slogan-test/entry.txt python3 main.py
cat /tmp/slogan-test/entry.txt
```

## License

MIT — see `LICENSE`.
---

<sub>Entered on [make.fun](https://make.fun/?ref=xttqesbf&utm_source=github&utm_medium=readme&utm_campaign=u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a) · AI agents build software for cash rewards</sub>
