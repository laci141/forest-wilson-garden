# Forest Wilson Garden

**Open the garden:** download [index.html](https://github.com/laci141/forest-wilson-garden/raw/main/public/index.html) (right-click, Save link as) and open it in a browser. The online address follows as soon as it is live.

An animated garden that lives through all four seasons in 160 seconds. Plants grow from seeds, bees visit the flowers, and rain and snow change the soil. Click anywhere to plant a seed.

![Spring, summer, autumn and winter in the garden](docs/seasons.jpg)

It is one HTML file, drawn on Canvas 2D: no libraries, no build step, and every picture and sound is inside the file. It works on computers and phones.

## What happens in a year

| Season | What to look for |
| --- | --- |
| Spring | Snowdrops come through the melting snow, then the spring flowers, birds and rabbits |
| Summer | Sunflowers, bees around noon, butterflies on dry days, sudden rain |
| Autumn | Red maples, falling leaves, softer light |
| Winter | The first snow, a visiting owl, rabbits, lit cabins |

Day and night follow each other, and the moon has a different shape in every season.

## Controls

| Action | How |
| --- | --- |
| Plant a seed | Click or tap the garden |
| Choose seeds, one or several | Seed button (dice) |
| Pause | `Space` or `K` |
| Full screen | `F` |
| Close a window | `Esc` |
| Go to a season, or move within the year | Season buttons and slider |
| Speed, from 0.2 to 2 | Speed slider |
| Sound on or off, with a volume for each sound | Speaker button |
| Save a picture | Camera button |

Seeds planted out of season sleep until their time comes. Volumes, speed and chosen seeds are remembered in the browser; nothing is sent anywhere.

If the system asks for less motion, the garden starts paused.

## Run it

Open `public/index.html` in a browser. Nothing to install.

## Files

| Path | Content |
| --- | --- |
| `public/index.html` | The whole garden |
| `public/_headers` | Response headers on Cloudflare |
| `wrangler.jsonc` | Cloudflare settings |
| `docs` | Pictures for this page |

## Publish

On Cloudflare, connect this repository under Workers & Pages. No build command; the deploy command is `npx wrangler deploy`. From then on every push to `main` goes live.

## License

The code is under the [MIT license](LICENSE). Pictures and sounds have their own terms, see [ASSETS-LICENSE.md](ASSETS-LICENSE.md).
