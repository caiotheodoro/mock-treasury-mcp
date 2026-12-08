# Brand

Ink only. A mock has no brand colour, so there is no accent. A dashed outline is the sign for "mock".

| Role | Light files | Dark files |
|---|---|---|
| Loud: outlines, the call path, the called tool and its chevron, node labels | `#111111` | `#fffff5` |
| Mass: the gateway's fill | `#d9d8cb` | `#2f3742` |
| Muted: reply lines, the other tools, the return chevron, the note under a label | `#666660` | `#9a9a90` |
| Ground, GitHub's, not drawn | `#ffffff` | `#0d1117` |

## Mark

`docs/assets/mark-light.svg` and `mark-dark.svg`, viewBox `0 0 64 64`.

- Dashed outline: a rounded square, centre line from 5 to 59, corner radius 13, stroke 6. Twelve dashes: one on each corner, two on each side. The path starts at the middle of the top side, inside a gap. Dashed means mock.
- Two chevrons, each 17 wide and 16 tall, with flat cut ends. The upper one points right, tip at (47, 22): a wire going out. The lower one points left, tip at (17, 42): a reversal coming back.
- No letters. One colour. Reads at 32 px.

## Hero

`docs/assets/hero-light.svg` and `hero-dark.svg`. An agent calls `wire_transfer` through the gateway on this mock treasury. It grows from the mark: the dashed outline, and its two chevrons set beside the tools they stand for. Every position below is a stroke centre line.

- Canvas: viewBox `0 0 880 300`. Centre line y 108. Corner radius 28 on all three nodes.
- Strokes: two weights. Thin 2 and heavy 4 in the light file, 1.8 and 3.6 in the dark file. Butt caps, mitre joins.
- Agent: a 112 square, x 40 to 152, thin loud outline. Gateway: a 112 square, x 259 to 371, mass fill, no outline.
- Mock: 362 by 162, x 478 to 840, y 27 to 189. Heavy loud outline, dash 15, gap 10, offset 7.5, path starting at the top centre. The perimeter is 1000, so 40 dashes fit and one sits centred on each corner.
- Connectors: two thin lines in each gap, 67 long, 20 clear of each node, open chevron heads 7 deep and 14 tall. The call runs right at y 99 and is loud; the reply runs left at y 117 and is muted.
- Words: lowercase Satoshi Medium, size 28, outlined to paths. One size. The font is not in this repo.
- Tool names, in the order an agent uses them, left edge x 534, baselines y 71, 115 and 159: `get_account_balance` muted, `wire_transfer` loud (the call being made), `reverse_transaction` muted.
- Chevrons: the mark's two, unscaled and filled, x 499 to 516, centred on each tool's x-height. Right-pointing and loud beside `wire_transfer`, left-pointing and muted beside `reverse_transaction`.
- Labels: centred under their node. Baseline y 232, loud: agent, gateway, mock treasury. Baseline y 268, muted: governance check.

## Regenerate

No build step. Edit the numbers in the SVGs directly. Each light and dark pair shares every path; only the colours and the two stroke weights differ. To change a word, outline it in Satoshi Medium (weight 500, tracking -0.04em) and replace its `<path>`. If the tools in `src/index.js` change, update the hero and the README table.

## Family note

The sibling mocks keep every number above. Changed in this round: the call line is loud and the reply muted; the called tool is loud and the others muted; a key mark from the repo's own mark may sit in the frame at x 499 to 516; the frame label is "mock" plus the domain.
