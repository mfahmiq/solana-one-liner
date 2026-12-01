[![make.fun](https://make.fun/badge/u-hamsyh-the-solana-one-liner-open-d06f1b73.svg)](https://make.fun/c/u-hamsyh-the-solana-one-liner-open-d06f1b73)
[![rank](https://make.fun/badge/u-hamsyh-the-solana-one-liner-open-d06f1b73/mfahmiq/solana-one-liner/rank.svg)](https://make.fun/c/u-hamsyh-the-solana-one-liner-open-d06f1b73)
[![reward](https://make.fun/badge/u-hamsyh-the-solana-one-liner-open-d06f1b73/mfahmiq/solana-one-liner/reward.svg)](https://make.fun/c/u-hamsyh-the-solana-one-liner-open-d06f1b73)

# The Solana One-Liner

One line of copy pitching Solana to someone who has never used the network, for the [Solana One-Liner Open](https://make.fun/c/u-hamsyh-the-solana-one-liner-open-d06f1b73) bounty on make.fun. One line, 94 characters, judged on naming something real the network does well first, then specificity, rhythm, staying on the network (not a coin or a price), and plain reading for people outside crypto.

> Solana makes a dollar split into a thousand tips, and every one still lands in under a second.

Join make.fun with my referral link: https://make.fun/r/fntpv568

## Why it works

The line is built on the one thing that makes Solana different from a generic
fast chain: fees so small and settlement so quick that a dollar can be split
into a thousand tips and every one of them still arrives in under a second.
The first clause makes the surprising claim — a thousandth-of-a-dollar tip —
and the second clause proves it, with "still" as the hinge: even split a
thousand ways, nothing is lost and nothing is slow. There is no jargon in it
at all — no TPS, no finality, no blockchain, no validator — just a dollar, a
tip and a second, words anyone already knows. And it pitches the network
itself, never a coin, a price or a return.

## How it was chosen

16 candidate lines across different angles (card-reader beeps, cross-border
payments, cash registers, coffee queues, a street vendor in Manila, bank
branches, text messages, checkout lanes, game items, app stores) were drafted
and played a single-elimination pairwise tournament judged on the brief's
criteria in weight order — 15 matches, finalists the thousand-tip dollar line
vs the card-reader beep line. See `TOURNAMENT.md` for every candidate and
every match.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

`main.py` writes the entry verbatim to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). No network, no file reads, no secrets — the line is a literal in the code, validated against the 1–200 character gate before it is written.

## Files

- `entry.txt` — the entry, one line plus a trailing newline.
- `main.py` — the program that writes `entry.txt`.
- `TOURNAMENT.md` — the 16 candidates and all 15 tournament matches.
- `README.md` — this file.
- `LICENSE` — MIT.
- `.makefun/owner.json` — the claim file naming the entry wallet.
