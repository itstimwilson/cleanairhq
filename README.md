# Overcut usage snapshots

Written once an hour by the "Usage snapshot" workflow on `main`. Each line is GitHub's public
download counters for Overcut's releases at that moment:

- `k`: totals across all releases. `exe`, `zip`, `feed` are downloads of the installer, the zip
  and the update feed (the installer count includes in-app updates). `install`, `day`, `week`,
  `month`, `ping` and `live` are the app's anonymous usage count: one download of
  `install.txt` per new install, one of `day.txt` per copy per UTC day it is used (and so on for
  weeks and months), and one of `ping.txt` (or `live.txt` when on track) every 10 minutes
  while it runs.
- `v`: the same usage counters per release, which gives the version spread.

`hourly.jsonl` keeps the last 14 days; `daily.jsonl` keeps the first snapshot of every UTC day.
No names, IDs or addresses are in here: only counts that GitHub already shows on the releases.
