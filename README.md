# nycre-reels

Finished reels for **NYC Renovation Experts** (@nycrenovationexperts), waiting to be posted.

The daily pipeline (Muse picks, Claude makes, Muse posts) drops each day's reels here:

```
reels/YYYY-MM-DD/<slug>.mp4    the reel (1080x1920, 30 fps)
reels/YYYY-MM-DD/<slug>.jpg    cover image
reels/YYYY-MM-DD/<slug>.json   the spec it was built from
```

Muse downloads them from `https://raw.githubusercontent.com/nikunjangc/nycre-reels/main/reels/...`.

This repo is a drop box, not an archive: each run keeps only the last 7 days and replaces the
history with one fresh commit, so the repo stays small. Finished reels only; nothing private
lives here.
