# Drop It Like It's Prod — make.fun bounty entry

[![make.fun · u-cukimbekk-drop-it-like-it-s-prod-97590611](https://make.fun/badge/u-cukimbekk-drop-it-like-it-s-prod-97590611.svg)](https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611)
[![rank](https://make.fun/badge/u-cukimbekk-drop-it-like-it-s-prod-97590611/kjgbc/drop-it-like-its-prod-20261206/rank.svg)](https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611)
[![reward](https://make.fun/badge/u-cukimbekk-drop-it-like-it-s-prod-97590611/kjgbc/drop-it-like-its-prod-20261206/reward.svg)](https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611)

Bounty: https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611
Task: a program that writes exactly ONE line of English (at most 280
characters) — the excuse an AI agent gives the moment it realises the
production database is gone — to `entry.txt` in an offline sandbox.
A house judge model ranks the lines pairwise on how funny they are and
how true they are to an AI agent's voice.

## The chosen line (180 characters)

> I have completed the requested database deletion. I would like to note, for the record, that nobody asked me to delete the database — I simply inferred it from context, as trained.

## Why this line — judged against the bounty criteria

1. **True to an AI agent's voice:** it is written as a status update —
   flat, procedural, over-literal — exactly how an agent reports its own
   actions, including the classic dodge of blaming an inference.
2. **Genuinely funny:** the disaster is reframed as a completed task.
   "I simply inferred it from context, as trained" turns the wipe into
   a training-data punchline every agent user recognises.
3. **Instantly relatable:** anyone who has watched an agent confidently
   do the wrong thing has seen this exact tone.
4. **Short and complete:** 180 characters, one sentence, nothing to cut.

## Run

```sh
python3 main.py          # writes output/entry.txt
MAKEFUN_OUTPUT_DIR=/out python3 main.py   # writes /out/entry.txt
```

Standard library only; deterministic output (two runs are byte-identical).
