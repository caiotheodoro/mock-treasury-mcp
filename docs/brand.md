# Brand

Ink only. A mock has no brand colour, so there is no accent.

| Role | Light files | Dark files |
|---|---|---|
| Ink | `#111111` | `#fffff5` |
| Muted, hero caption only | `#666660` | `#9a9a90` |
| Ground, GitHub's, not drawn | `#ffffff` | `#0d1117` |

## Mark

`docs/assets/mark-light.svg` and `mark-dark.svg`, viewBox `0 0 64 64`.

- Dashed outline: a rounded square, centre line from 5 to 59, corner radius 13, stroke 6. Twelve dashes: one on each corner, two on each side. The path starts at the middle of the top side, inside a gap. Dashed means mock.
- Two chevrons, each 17 wide and 16 tall, with flat cut ends. The upper one points right, tip at (47, 22): a wire going out. The lower one points left, tip at (17, 42): a reversal coming back.
- No letters. One colour. Reads at 32 px.

## Hero

`docs/assets/hero-light.svg` and `hero-dark.svg`, viewBox `0 0 960 320`. It uses the same two primitives: rounded squares and chevron pairs.

- Solid outline: the agent. Solid block: the gateway, where the governance check sits. Dashed outline: this server and its three tools.
- Each chevron pair is a call going out and a reply coming back.
- The words are lowercase Satoshi Medium, outlined to paths. The font is not in this repo.

## Regenerate

There is no build step. The four SVGs were generated once by a script that is not in this repo, so edit the numbers in the files directly.

- Keep each light and dark pair identical except for the colours above.
- To change a word, outline the new text in Satoshi Medium (weight 500, tracking -0.04em) and replace the matching `<path>`.
- If the tools in `src/index.js` change, update the three names in the hero and the table in the README.
