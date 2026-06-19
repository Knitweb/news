# knitweb/news

**The Knitweb chemistry knowledge graph, told as an evolving news story.**

Published live at **https://5mart.ml/news**.

- `story/the-story-of-matter.md` — the living narrative: every node (concept) and edge (relation) in the woven Knitweb graph, retold from first principles in a logical build-up order (matter → atoms → bonding → reactions → … → nuclear). We keep adding to it as the graph grows.
- `public/index.html` — the rendered news page (static; deploys to `5mart.ml/news`).
- `tools/render.py` — regenerate the page from the story + the live graph.

## How it's woven
Each concept was proposed in **MOLGANG**, confirmed by a peer **quorum** (pulses), and woven as a **Fiber** into the shared fabric — anchored to OriginTrail. The story is just that fabric, read aloud in order. Source graph: 448 concepts (EN/RU/ZH/AR), 948 typed relations.

## Publish
The story regenerates from `/tmp/explorer-graph.json` (the live p2p-synced graph) and deploys to `~/www/news/` on the 5mart.ml node.
