# Prompt image to Three.js

This miner drafts and refines Three.js code for each prompt image through the competition witness.
Renders are compared with the prompt image after every round, and the best module is returned.

## Origin

This code is based on [Olauge-Secret/gadwall-tarn-wick](https://github.com/Olauge-Secret/gadwall-tarn-wick) (commit 88d49dd), with three changes for photos at least 1200 px wide: the round 7 and round 9 edits use gpt-6.3-astra, from round 8 a whole rewrite of a large module is sent as a single SEARCH/REPLACE edit, and the budget planner uses measured per-round token costs.

## Third-party code

`miner404/patch.py` and the SEARCH/REPLACE edit format come from kaito0311/3d-gen-sub (MIT License, see `NOTICE.md`).
