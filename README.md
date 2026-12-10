# Lotus Point-Lines

A single-file WebGL animation of a lotus plant, rendered entirely using thousands of tiny points and thin lines against a black background.

Built with native HTML, CSS, JavaScript, and WebGL, without external libraries or a build process.

## Preview

The following image illustrates the visual output style of the project (originally from the lily scene).

![lilies-Lines preview](preview.png)

## What's in the Scene

- **Three fully bloomed lotuses:** Each featuring overlapping cupped petals arranged in three concentric layers, with creamy-blush to rose and crimson gradients, pale luminous edges, longitudinal veins, a central dimpled seed pod receptacle, and a golden stamen crown.
- **One wilted lotus:** Featuring drooping petals and faded yellow-pink parchment tones around a dried seed pod.
- **One flower bud:** A plump, teardrop-shaped closed lotus bud with green-to-cream and rose-crimson color transitions.
- **Leaves:** Circular scalloped peltate lotus pads procedurally generated from individual points with radial veins.
- **Branching stems:** Connecting the flowers, bud, wilted bloom, and lotus pads into a single plant structure.
- **Organic animation:** Slow breathing-like movement, surface ripples, and a fine grain shimmer.

## Technologies Used

- **HTML5** — Canvas and document structure.
- **CSS3** — Full-screen presentation.
- **JavaScript** — Procedural geometry generation and animation logic.
- **WebGL** — GPU-accelerated point and line rendering.

No external libraries or frameworks are required.

## Run It

Simply open `lotus.html` in a modern browser with WebGL support.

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

| Input                    | Effect                                                           |
| ------------------------ | ---------------------------------------------------------------- |
| Drag with mouse          | Freely rotates the plant 360° in any direction (with inertia)    |
| Drag / pinch with finger | 360° rotation and pinch zoom on touch-enabled devices            |
| Mouse wheel              | Zoom in / out                                                    |
| `Arrow` keys / `WASD`    | Continuously rotate 360° left, right, up, or down                |
| `Q` / `E`                | Roll 360° counter-clockwise / clockwise                          |
| `R` or double-click      | Reset orientation and zoom                                       |
| `Space`                  | Pause / resume the organic animation                             |

## Tweaking It

All settings and scene-generation logic are contained in `lotus.html`.

| What                       | Where                                                                      |
| -------------------------- | -------------------------------------------------------------------------- |
| Randomized layout          | `_s` seed at the beginning of the script                                   |
| Flower positions and sizes | `F` array inside `buildScene()`                                            |
| Wilted flower              | `wilt` object inside `buildScene()`                                        |
| Bud position and size      | `bud` object inside `buildScene()`                                         |
| Leaf positions and sizes   | `leaves` array and `addLeaf()` calls inside `buildScene()`                 |
| Color palette              | `C` object                                                                 |
| Petal shape and curvature  | `petalSurface()` and `petalOpts()`                                         |
| Seed pod and stamens       | `addStamens()`                                                             |
| Point density              | Point counts inside `addPetal()`, `addLeaf()`, `addBud()`, and `addStem()` |
| Wobble and shimmer         | `flow()` function in the vertex shader                                     |

## Project Structure

```text
.
├── lotus.html
├── lily.html
├── README.md
└── preview.png
```

## Implementation

The entire animation is contained in a single HTML file.

JavaScript procedurally generates the geometry of the lotus blooms, seed pods, stamens, petals, peltate leaves, bud, and stems. The generated geometry is stored as point and line data and rendered directly through WebGL.

The vertex shader introduces subtle deformation, organic movement, and shimmer effects, giving the plant a continuously animated appearance.
