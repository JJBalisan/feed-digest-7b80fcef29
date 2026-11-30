# Marked Read (unlisted)

Daily spoken digest, narrated by the `daily-feed-podcast` scheduled task.
The repo is public because free GitHub Pages needs that, so the feed is
public: the committed `feed.xml` lists every episode and transcript URL, and
anyone who finds the repo can read it. The random name and the page's noindex
meta tag keep it out of search results; they do not make it private.

This repo holds data only: `show.json` (the show's feed settings),
`episodes.json`, `feed.xml`, covers and audio. The task publishes with the
shared kit (`podcast-kit`):
`~/.local/share/threshold-and-bar/bin/publish_episode.py` adds an episode, and
`python3 ~/.local/share/threshold-and-bar/bin/build_feed.py .` rebuilds `feed.xml` by hand.
