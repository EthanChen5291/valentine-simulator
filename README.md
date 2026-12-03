# be my valentine

A little hand-drawn, point-and-click film that asks you to be its valentine and then refuses to take no for an answer.

### [▶ Play it](https://valentine-simulator.vercel.app)

Sound on. Desktop works best.

So you want to hand your "special other" a card. What could their answer be?

| The question | The wrong answer |
| --- | --- |
| ![the card, held out, waiting for a yes](docs/media/default.jpg) | ![oh. oh no.](docs/media/scared.jpg) |

There are right answers. There are also incorrect answers. Our service ensures that they choose correctly :)

And when they do, cheers!

<p align="center">
  <img src="docs/media/celebration.jpg" width="640" alt="arms up, confetti everywhere" />
</p>

## What's in here

**10 hand-animated scenes**, drawn, voiced, and scored from scratch — **40+ original assets**: 13 video clips, a dozen painted sprites, and 16 audio tracks synced to the scene.

| | | |
| --- | --- | --- |
| ![](docs/media/gallery-01.jpg) | ![](docs/media/gallery-02.jpg) | ![](docs/media/gallery-03.jpg) |
| ![](docs/media/gallery-04.jpg) | ![](docs/media/gallery-05.jpg) | ![A dark room with the question typed out and yes / no buttons](docs/media/dark.jpg) |

## A few notes on how it's built

A single-page React app — with no backend or UI framework. Just the art, the audio, and a small amount of friendship and happiness!

- Two stacked `<video>` slots swap once the next clip is ready, so cuts between scenes don't flash.
- Clips that need sound keep it in a separate file, started on the same frame as the video.
- Every clip is fetched into memory on load, so the scene changes play instantly.

## Stack

- React + Vite
- ProCreate + ProCreate Dreams
- Dorico
- DaVinci Resolve
- CSS

## Running it

```bash
npm install
npm run dev
```

If you'd like to tune it to your own special other, edit the words in [src/config/script.js](src/config/script.js), then drop your own art and music into [public/assets/](public/assets/) under the filenames listed in [src/config/assets.js](src/config/assets.js). Enjoy!

## Credits

All art, audio, and animation are mine. Code is [MIT](LICENSE); the art, animation and music are not covered by that license and may not be reused without permission.
