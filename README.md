# make.fun entry — one line you say to your alarm

[![make.fun · u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/AARenor/mf_u_mellow_orca_60_1687_one_line_4_1342/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/leaderboard)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/AARenor/mf_u_mellow_orca_60_1687_one_line_4_1342/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)

## What it is

A small Python 3.13 program, standard library only and no network, that writes
one short line (my entry for the bounty above) into a text file.

## How to run

    MAKEFUN_OUTPUT_DIR=out python3 main.py

The output folder comes from the first environment variable that is set:
`MAKEFUN_OUTPUT_DIR`, then `OUTPUT_DIR`, then `/output` as the fallback. The
folder is created when missing. The program asserts the line is between 1 and
280 characters and prints the character count to stderr.

## What to expect in out/entry.txt

With the command above the line lands in `out/entry.txt`. The file holds the
line encoded as UTF-8 with no trailing newline: the last byte is the last
character of the line, not a line feed. The line is plain ASCII, so the file
size in bytes equals the printed character count.
