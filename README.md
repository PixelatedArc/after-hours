# After Hours

A 3D night tennis game that runs in the browser. One match under the floodlights: first to 7 points, win by 2.

Made by ZFR.

## Play

- Move: mouse, drag on touch screens, or the arrow keys
- Serve: click, tap or Space
- Pause: Esc

Where the ball meets your racket sets the angle of the return, and every hit is a little faster than the last. After each point the court gives way to a full-colour photo.

## How it's built

One `index.html` file with no build step. The 3D scene uses [three.js](https://threejs.org) r128, loaded from cdnjs. Sound is made in the browser with the Web Audio API, so there are no audio files.

To run it locally, serve the folder with any static server, for example:

```
python -m http.server 8765
```

To deploy it to Cloudflare Workers (static assets):

```
npx wrangler deploy
```

## Photo credits

The photos come from [Unsplash](https://unsplash.com) and are used under the Unsplash License.

- Ben Hershey: `img/ball-dark.jpg`
- AJ Alao: `img/night-rally.jpg`, `img/under-lights.jpg`, `img/floodlit-courts.jpg`
- Jim Weatherford: `img/in-action.jpg`
- Renith R: `img/ready.jpg`
- Alex Viau: `img/court-line.jpg`
