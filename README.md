# MiniTroopers leaderboard

Static community leaderboard: 1,000 known armies selected by power, searchable
and sortable by Elo, cost, power, or name. No server or dependencies required.

## GitHub Pages

Create a separate public repository for **this directory only**, push its
`main` branch, then select **Settings → Pages → Deploy from a branch → main → /(root)**.
Do not publish the parent repository.

## Refresh

From the private parent repository:

```bash
python3 tools/publish_leaderboard.py
git -C leaderboard diff
git -C leaderboard add index.html armies.csv .nojekyll README.md
git -C leaderboard commit -m "Update leaderboard"
git -C leaderboard push
```

Only generated leaderboard data is published. Configurations, cookies,
credentials, and account state are not included.
