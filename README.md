# Ruleplay

Early 3D studies for a board game guide. Each page shows pieces from a different game, built in code with [Three.js](https://threejs.org).

This is an experiment. The guide itself, with rules and instructions, isn't built yet.

| Mahjong tiles | Property cards | Ra tiles |
|---|---|---|
| ![Three mahjong dragon tiles, with the white dragon stacked on the green one](docs/mahjong.png) | ![Three action cards fanned out: Sly Deal, Deal Breaker and Just Say No](docs/cards.png) | ![Three rounded tiles in purple, pale blue and red](docs/ra-tiles.png) |
| `index.html` | `mono-deal.html` | `ra-sandbox.html` |
| The tiles jump every 7 seconds, as if someone thumped the table. | The cards close into a stack, then spring back open. | Drag to spin them. They slow down after you let go. |

There are no image files behind the pieces. The tile faces and cards are drawn on a canvas, then placed on 3D shapes.

## Try it

Download the project and open any of the three `.html` files in your browser. There is nothing to install, but you need to be online because Three.js and the fonts load from the web.

## Credits

This is a personal study. It isn't connected to or endorsed by the makers of these games. The cards are based on Monopoly Deal, by Hasbro. The rounded tiles are based on Ra, designed by Reiner Knizia.

The fonts are Hina Mincho and Jost, from Google Fonts.
