# Marble World

A small world in a glass sphere, and the tools and studies that build it. Live at <https://objk.dev/Marble-World/>.

![Marble World](game/cover.jpg)

Pieces move here one at a time as they are published. Each is a self-contained HTML page with nothing to install or build.

| Path | What it is |
| --- | --- |
| `index.html` | The landing page, listing every piece published so far. |
| `game/` | Marble World 1.1, the game: tend or wreck a small living world in a glass sphere. |
| `tools/model-manager/` | The Model Manager: browse every model the world draws, edit any part, export as OBJ. |

## Adding a piece

1. Copy its folder in under `game/`, `rounds/`, `studies/` or `tools/`, keeping the path it has in the working repo.
2. Add a `cover.jpg` in that folder (16:10).
3. Add an entry for it to `index.html`.
4. Commit and push. GitHub Pages publishes it in about a minute.

Published copies never carry the owner's first name: it becomes "Designer". The pre-commit hook in the working clone refuses any commit whose text files contain it; pictures have to be checked by eye.
