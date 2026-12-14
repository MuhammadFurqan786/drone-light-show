# Drone Light Show

Turn any photo into a night-sky drone light show, in one HTML file. Drones lift off a city skyline, gather into a turning globe of lights, then melt into a portrait of whoever is in the picture.

**[Run it live &rarr;](https://muhammadfurqan786.github.io/drone-light-show/)**

No build step, no dependencies, no server. Open `index.html` and it runs.

![The portrait formation](screenshots/03-portrait.jpg)

## What it does

| Stage | What you see |
|---|---|
| Lift-off | Drones rise off the skyline in a scatter of sparks |
| Globe | They gather into an evenly spaced, slowly turning sphere, dimmed by depth so it reads round |
| Morph | The globe eases outward and the drones take their places in the portrait |
| Hold | The formation twinkles while ring fireworks burst behind it |

<p align="center">
  <img src="screenshots/01-liftoff.jpg" width="49%" alt="Drones lifting off the skyline">
  <img src="screenshots/02-globe.jpg" width="49%" alt="Drones gathered into a turning globe">
</p>

## Using it

[Open the live page](https://muhammadfurqan786.github.io/drone-light-show/), or download `index.html` and open it in any modern browser.

- **Choose photo** — or drag an image onto the page, or paste one from the clipboard
- **Replay** — run the whole show again from lift-off
- **Scatter** — blow the swarm apart and watch it reform
- **Save image** — grab the sky as a full-resolution PNG
- **Record** — capture the whole show as a video (WebM), played back in the page
- **Drag the sky** — push the drones around with the cursor

Four light palettes: photo colours, warm white, ice blue, magenta.

### Settings that work

| Control | Good range | What it does |
|---|---|---|
| Drones | 2600–3000 | How many lights fly. Under ~2000 the features break up; over ~3400 the dots merge |
| Light size | 1.75–2.0 | Dot radius. The visible gap between dots is what sells the drone look |
| Detail | 34–42 | How dark a pixel can be before its drone switches off |

Photos that fly well: a plain, even background, head and shoulders filling the frame, soft even light on the face, and a square or portrait crop. A busy background (street, room, foliage) has no single backdrop colour to remove, so the whole rectangle lights up instead of the person — crop or cut out the subject first.

## How it works

Everything is one `<canvas>` and about 600 lines of plain JavaScript.

**Finding the subject.** The photo is drawn to an offscreen canvas at 300px, and the backdrop colour is taken as the *modal* colour of the border pixels — the mode, not the mean, so a dark jacket touching the bottom edge doesn't drag the estimate off. A flood fill runs inward from every border pixel over colours within tolerance of that backdrop. The fill is tried at six tolerances (58 down to 18) and the first one that leaves a sensible subject area (12–90% of the image) wins, so a fill never eats the person. Then only the largest connected non-background blob is kept, which drops stray specks, vignettes and shadow edges.

**Placing the drones.** A real drone show flies an even lattice, not a cloud of points, so the subject's bounding box is walked on a regular grid. The spacing starts at `sqrt(area / wanted)` and is re-solved up to eight times until the lit count lands within 15% of the dial. A node gets a drone when it is inside the subject and either bright enough for the Detail threshold or sitting on a Sobel edge — edges always stay lit, which is what keeps eyes, nose, jaw and lapels readable.

**Flying them.** Each drone is a spring toward a target with heavy damping (`v += (target - pos) * 0.055; v *= 0.80`), plus a cursor repulsion field. Targets come from the sequence: a Fibonacci sphere for the globe phase, rotated about Y and projected with a cheap perspective divide, then an ease-in-out cubic blend into the drone's portrait position. Lights are drawn with `globalCompositeOperation = 'lighter'`, each as a hot core plus a wide faint halo, which is where the bloom comes from.

## Files

```
index.html          the whole thing — markup, styles, script, demo photo
screenshots/        stills from the three stages
```

## Browser support

Works in current Chrome, Safari, Firefox and Edge. `Record` needs `MediaRecorder` and `canvas.captureStream`, which Safari supports but with fewer codecs; the button reports it if the browser can't record. Honours `prefers-reduced-motion` by snapping to formations instead of easing into them.

## Licence

MIT.
