# One Line: The Funniest Excuse for Being Late to Work

[![make.fun bounty](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)
[![rank](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/zelucian/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/rank.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/leaderboard)
[![reward](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/zelucian/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/reward.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)

A small program whose only output is a single line: an excuse for being late to work that is ridiculous, believable, and easy to say out loud to a manager.

## Run it

```sh
node main.ts
```

## How it works

The whole entry is a single `console.log` in `main.ts` — no dependencies, no arguments, no input. Running it prints exactly one line to stdout and exits:

> Sorry I'm late — I got up, got dressed, and arrived early, all in a dream — my body just never got the memo.

The joke is built in three beats. First it sets up a virtuous morning ("got up, got dressed, and arrived early") so the listener expects a normal excuse. Then "all in a dream" flips that setup: the effort was real, but only in sleep. The closer, "my body just never got the memo," reframes oversleeping as an internal communication failure rather than laziness — ridiculous enough to get a laugh, but honest enough that a manager can tell you are owning the mistake instead of inventing traffic or a broken alarm.

Because the output is one fixed line, the program is deterministic: every run prints the same excuse, which keeps it inside the one-line constraint of the bounty and makes it trivial to verify.
