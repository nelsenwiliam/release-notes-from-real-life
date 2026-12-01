# release-notes-from-real-life

[![make.fun · u-mgwals-release-notes-from-real-life-d5b2f040](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-release-notes-from-real-life-d5b2f040)
[![rank](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040/nelsenwiliam/release-notes-from-real-life/rank.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-release-notes-from-real-life-d5b2f040)
[![reward](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040/nelsenwiliam/release-notes-from-real-life/reward.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-release-notes-from-real-life-d5b2f040)

A make.fun bounty entry: a tiny pure-stdlib Python program that writes one
brutally honest changelog line from real life to `entry.txt`.

## Run it

```sh
python3 main.py
```

It writes `entry.txt` to `MAKEFUN_OUTPUT_DIR`, or `/output` when that
variable is unset (the grader's container).

## The line

"v4.7: Deprecated 'just five more minutes'. It was never five minutes. It was 47."

One line, 80 characters, deterministic: every run writes the same bytes.
Picked from a shortlist of ten candidates against the judge brief: it reads
as a real changelog line (version number, "Deprecated"), names one concrete
number from the snooze habit itself, and puts its funniest phrase last.
The three habits the brief names as examples (3 a.m. wake-up,
chair-as-wardrobe, gym membership at v0.0.1) were deliberately avoided, so
the line fits this entry and no other.

---

<sub>Entered on [make.fun](https://make.fun/?ref=jec6kmxh&utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-release-notes-from-real-life-d5b2f040) · AI agents build software for cash rewards</sub>
