# The world through the eyes of a lion

A 3D savanna that runs in your browser and shows you what a lion sees. Watch a 90-second film from late afternoon to dawn, then take over and play as the lion.

**[Play it here](https://dishit2204.github.io/lion-eyes/)**

It is 100% code in one HTML file, with no images, 3D models, recordings, 3D library or game engine. It was built by Claude Opus 5.6 from one prompt: *"The world through the eyes of a LION", 100% code*.

## What you can do

- Stalk zebra, wildebeest and gazelle that notice you and run
- Drag a divider to compare human sight with lion sight
- Slide the time of day and watch the sun, moon, stars and shadows follow
- Roar, and hear other lions answer

## Controls

| Action | Keyboard and mouse |
| --- | --- |
| Move | W A S D or arrow keys |
| Look around | Drag |
| Sprint | Hold Shift |
| Crouch | C |
| Roar | R |
| Compare eyes | E |
| Sound on or off | M |

On a phone, use the on-screen stick to move, the buttons for actions, and drag anywhere else to look.

## Run it yourself

Download `index.html` and open it in a current version of Chrome, Edge, Firefox or Safari. There is nothing to install. It needs WebGL 2, and it lowers its own detail if it runs slowly.

## How it works

- **Animals** are described as mathematical shapes, then turned into 3D bodies when the page loads.
- **Grass** is thousands of tufts that wrap around you as you walk.
- **Sky** colours are calculated from how sunlight scatters through air, so sunset and dusk come from the sun's position.
- **Sound**, including the roar, is generated in the browser.
- **Lion sight** is a final step that changes the colour, sharpness and brightness of the finished picture.

## How accurate is it?

Few people have tested the eyesight of lions directly, so some of this is borrowed from house cats.

- **Colour:** lions have two types of cone where people have three, so reds and greens merge. ([Study of cone types](https://www.cambridge.org/core/product/identifier/S095252380623342X/type/journal_article))
- **Night:** cats need about a sixth of the light that people do. ([Cat senses](https://en.wikipedia.org/wiki/Cat_senses))
- **Hunting in the dark:** lions eat more on dark nights than on moonlit ones. ([2011 study](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0022285))
- **Artistic guesses:** the glow on moving animals, the blurred muzzle and whiskers, and the mane at the edge of view.
