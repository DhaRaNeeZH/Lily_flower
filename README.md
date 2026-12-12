# Lily Point-Lines

A single-file WebGL animation of a lily plant, rendered entirely using thousands of tiny points and thin lines against a black background.

Built with native HTML, CSS, JavaScript, and WebGL, without external libraries or a build process.

> **Live Demo:** Enable GitHub Pages (`Settings → Pages → Deploy from branch: main`) to host it at `https://dharaneezh.github.io/Lily_flower/`.

## Preview

The following image illustrates the visual output of the project.

![lilies-Lines preview](preview.png)

## What's in the Scene

- **Three fully bloomed lilies:** Each featuring six curved petals arranged in two layers, with pink and crimson gradients, pale edges, and detailed markings.
- **One wilted lily:** Featuring drooping petals and faded yellow-pink tones.
- **One flower bud:** A ribbed, closed bud with green and yellow color transitions.
- **Leaves:** Green leaves procedurally generated from individual points.
- **Branching stems:** Connecting the flowers, bud, and leaves into a single plant structure.
- **Connecting lines:** Subtle lines between nearby surface points, adding depth and structure to the composition.
- **Organic animation:** Slow breathing-like movement, surface ripples, and a fine grain shimmer.

## Technologies Used

- **HTML5** — Canvas and document structure.
- **CSS3** — Full-screen presentation.
- **JavaScript** — Procedural geometry generation and animation logic.
- **WebGL** — GPU-accelerated point and line rendering.

No external libraries or frameworks are required.

## Run It

Simply open `index.html` in a modern browser with WebGL support.

No installation, dependencies, or build step is needed.

If your browser restricts certain operations when opening files directly, serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Controls

| Input              | Effect                                              |
| ------------------ | --------------------------------------------------- |
| Move the mouse     | Gently tilts the whole plant                        |
| Click & drag       | Smoothly orbits 360° around the plant (touch too)   |
| Scroll wheel       | Zooms in and out                                    |
| `1` – `4`          | Switch color palettes (Crimson, Moonlight, Sunset, Bioluminescent) |
| `R`                | Regrow the plant with a new random seed             |
| `S`                | Save a PNG snapshot of the current frame            |
| `Space`            | Pause / resume the animation                        |

## Tweaking It

All settings and scene-generation logic are contained in `index.html`.

| What                       | Where                                                                      |
| -------------------------- | -------------------------------------------------------------------------- |
| Randomized layout          | `DEFAULT_SEED` at the beginning of the script (or press `R` to regrow)   |
| Flower positions and sizes | `F` array inside `buildScene()`                                            |
| Wilted flower              | `wilt` object inside `buildScene()`                                        |
| Bud position and size      | `bud` object inside `buildScene()`                                         |
| Leaf positions and sizes   | `addLeaf()` calls inside `buildScene()`                                    |
| Color palettes             | `PALETTES` array (Crimson, Moonlight, Sunset, Bioluminescent)              |
| Petal shape and curvature  | `petalSurface()` and `petalOpts()`                                         |
| Flower stamens and anthers | `addStamens()`                                                             |
| Point density              | Point counts inside `addPetal()`, `addLeaf()`, `addBud()`, and `addStem()` |
| Connecting lines           | Connection-generation section inside `buildScene()`                        |
| Wobble and shimmer         | `flow()` function in the vertex shader                                     |

## Project Structure

```text
.
├── index.html
├── README.md
└── preview.png
```

## Implementation

The entire animation is contained in a single HTML file.

JavaScript procedurally generates the geometry of the flowers, petals, leaves, buds, and stems. The generated geometry is stored as point and line data and rendered directly through WebGL.

The vertex shader introduces subtle deformation, organic movement, and shimmer effects, giving the plant a continuously animated appearance.
