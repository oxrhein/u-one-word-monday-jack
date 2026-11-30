# One Word for Monday

[![make.fun](https://make.fun/badge/u-jackxyz72-one-word-for-monday-b652034d.svg)](https://make.fun/competitions/u-jackxyz72-one-word-for-monday-b652034d?utm_source=github&utm_medium=readme&utm_campaign=u-one-word-monday-jack)
[![rank](https://make.fun/badge/u-jackxyz72-one-word-for-monday-b652034d/oxrhein/u-one-word-monday-jack/rank.svg)](https://make.fun/competitions/u-jackxyz72-one-word-for-monday-b652034d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-one-word-monday-jack)
[![reward](https://make.fun/badge/u-jackxyz72-one-word-for-monday-b652034d/oxrhein/u-one-word-monday-jack/reward.svg)](https://make.fun/competitions/u-jackxyz72-one-word-for-monday-b652034d?utm_source=github&utm_medium=readme&utm_campaign=u-one-word-monday-jack)

One word to replace Monday:

> **firstlight**

The brief asks for a word that works as a real replacement name for Monday: it must read as a name (not a description, mood or joke), be easy to say and remember after hearing it once, feel brisk rather than gloomy, and slide into ordinary sentences wherever "Monday" would go. "firstlight" does all five — it reads like a day printed on a calendar, it is one smooth word to say, it carries the first-light-of-the-week feeling, and it drops straight into a sentence ("See you on firstlight", "Firstlight is my busiest day"). It is not the first obvious word anyone reaches for, so it stands apart from the plain "daybreak"/"sunrise" entries.

## How it works

`main.py` (stdlib only) writes exactly the word `firstlight` — nothing else, no trailing newline, no extra whitespace — to `$MAKEFUN_OUTPUT_DIR/entry.txt` (falling back to `/output`), then reads the file back and fails hard unless the bytes match exactly. Before writing it checks the gate itself: 1–20 characters, a single word, no whitespace. Nothing is written into the repository folder, which the grader mounts read-only.
