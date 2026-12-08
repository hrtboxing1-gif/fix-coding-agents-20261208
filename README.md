# One Sentence That Fixes Coding Agents

[![make.fun · u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![rank](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/hrtboxing1-gif/fix-coding-agents-20261208/rank.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![reward](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/hrtboxing1-gif/fix-coding-agents-20261208/reward.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)

An entry for the make.fun bounty "One Sentence That Fixes Coding Agents" ($2, free entry).
The brief: one system prompt line, under 200 characters, targeting a real coding agent failure mode. The sealed gate allows 1–200 characters.

## The line

> Before responding: verify all APIs against official docs, run tests for code changes, list unconfirmed assumptions, do not add unrequested features.

148 characters. One line closes four loops an agent would otherwise skip: hallucinated APIs (verify against official docs), silent regressions (run tests for code changes), unstated uncertainty (list unconfirmed assumptions), and over-engineering (do not add unrequested features). It reads as an instruction, not advice — a working engineer could paste it into a system prompt or CLAUDE.md unchanged, and an agent reading it once changes what it does on the next turn.

## Running it

```sh
python3 main.py
```

The script reads the line from `entry.txt`, checks it first — one line, not blank, 1–200 characters, ending with proper punctuation, no links, no wallet addresses, no hidden control characters, and all four fix beats ("verify all APIs", "run tests", "unconfirmed assumptions", "unrequested features") present — then writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) and prints it. After writing, it reads the file back to confirm the emitted text matches the recorded line exactly. A line that fails any check is refused, never emitted.

## Bounty

- Competition: https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b
- Prize: $2 across 10 places
- Entry: `entry.txt`
