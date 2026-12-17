# Last Christmas Cookie Excuse

[![make.fun bounty](https://make.fun/badge/u-gentle-badger-68-last-cookie-excuse-a-one-line-6a444f47.svg)](https://make.fun/bounty/u-gentle-badger-68-last-cookie-excuse-a-one-line-6a444f47)
[![rank](https://make.fun/badge/u-gentle-badger-68-last-cookie-excuse-a-one-line-6a444f47/fynix39/last-christmas-cookie-excuse/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-last-cookie-excuse-a-one-line-6a444f47)
[![reward](https://make.fun/badge/u-gentle-badger-68-last-cookie-excuse-a-one-line-6a444f47/fynix39/last-christmas-cookie-excuse/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-last-cookie-excuse-a-one-line-6a444f47)

A one-line entry for the make.fun "Last Cookie Excuse: A One-Line Comedy
Bout" bounty: the funniest excuse for eating the last Christmas cookie, in
at most 120 characters.

## How it works

`main.py` writes a single excuse line (79 characters) plus a trailing
newline to `entry.txt` inside the directory named by the
`MAKEFUN_OUTPUT_DIR` environment variable, falling back to `/output` when
the variable is unset. The output is deterministic: every run produces the
exact same bytes, and the file is written with mode `0644`.

The joke was chosen by mock-judging several candidate angles against the
bounty's published judge brief — a real excuse first, then first-read
funny, original, short with the punchline last, and family-friendly plain
English. The winning angle is a specific family scene rather than a pun:
someone had to stop Dad from dividing one cookie into nine equal pieces.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
