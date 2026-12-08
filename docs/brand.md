# Brand

Ink only. A mock has no brand colour, so there is no accent. A dashed outline is the sign for "mock".

| Role | Light files | Dark files |
|---|---|---|
| Loud: mock outline, agent outline, tool names, node labels | `#111111` | `#fffff5` |
| Mass: the gateway's fill | `#d9d8cb` | `#2f3742` |
| Muted: connectors, the note under a label | `#666660` | `#9a9a90` |
| Ground, GitHub's, not drawn | `#ffffff` | `#0d1117` |

## Mark

`docs/assets/mark-light.svg` and `mark-dark.svg`, viewBox `0 0 64 64`.

- Dashed outline: a rounded square, centre line from 5 to 59, corner radius 13, stroke 6. Twelve dashes: one on each corner, two on each side. The path starts at the middle of the top side, inside a gap. Dashed means mock.
- Two chevrons, each 17 wide and 16 tall, with flat cut ends. The upper one points right, tip at (47, 22): a wire going out. The lower one points left, tip at (17, 42): a reversal coming back.
- No letters. One colour. Reads at 32 px.

## Hero

`docs/assets/hero-light.svg` and `hero-dark.svg`. Three nodes on one centre line: agent, gateway, this mock server. It grows from the mark: the dashed rounded outline, and a call going out above a reply coming back. Every position below is a stroke centre line.

- Canvas: viewBox `0 0 880 300`. Centre line y 108. Corner radius 28 on all three nodes.
- Strokes: two weights. Thin 2 and heavy 4 in the light file, 1.8 and 3.6 in the dark file. Butt caps, mitre joins.
- Agent: a 112 square, x 40 to 152. Thin loud outline, no fill.
- Gateway: a 112 square, x 259 to 371. Mass fill, no outline.
- Mock: 362 by 162, x 478 to 840, y 27 to 189. Heavy loud outline, dash 15, gap 10, offset 7.5, path starting at the top centre. The perimeter is 1000, so 40 dashes fit and one sits centred on each corner.
- Connectors: two thin muted lines in each gap, 67 long, 20 clear of each node. The call runs right at y 99, the reply runs left at y 117. Each ends in an open chevron head, 7 deep and 14 tall.
- Words: lowercase Satoshi Medium, size 28, outlined to paths. One size. The font is not in this repo.
- Tool names: loud, left edge x 534, baselines y 71, 115 and 159.
- Labels: centred under their node. Baseline y 232, loud: agent, gateway, mock server. Baseline y 268, muted: governance check, under the gateway.

## Regenerate

There is no build step. The SVGs were drawn once by a script that is not in this repo, so edit the numbers in the files directly.

- Each light and dark pair shares every path. Only the colours and the two stroke weights differ.
- To change a word, outline the new text in Satoshi Medium (weight 500, tracking -0.04em) and replace the matching `<path>`.
- If the tools in `src/index.js` change, update the three names in the hero and the table in the README.
