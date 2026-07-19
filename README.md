# Turbulent Inversion Lens Hover Effect

A full-screen hover effect built with [Three.js](https://threejs.org/) and a custom WebGL shader. Move your cursor over the image and a jagged, turbulent circle follows it, revealing a second image underneath.

It's a fun effect to learn from if you're new to shaders — this README explains how to run it and how everything fits together, even if you've never touched WebGL before.

## What you need before starting

- [Node.js](https://nodejs.org/) version 18 or newer (this also installs `npm`)
- A code editor (e.g. [VS Code](https://code.visualstudio.com/))
- Basic comfort using a terminal

Check your Node version with:

```bash
node -v
```

## Getting started

1. **Clone the repository**

   ```bash
   git clone https://github.com/Gowtham-R03/turbulent-inversion-lens-hover-effect.git
   cd turbulent-inversion-lens-hover-effect
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start the dev server**

   ```bash
   npm run dev
   ```

   Vite will print a local URL (usually `http://localhost:5173`) — open it in your browser and hover over the image.

4. **Build for production** (when you're ready to deploy)

   ```bash
   npm run build
   ```

   The optimized output is written to a `dist/` folder, ready to be hosted anywhere that serves static files.

## Project structure

```
.
├── index.html        # Page markup — holds the two <img> tags used as textures
├── styles.css         # Fullscreen layout for the effect container
├── script.js          # Sets up Three.js, loads the textures, tracks the mouse
├── shaders.js          # The GLSL vertex/fragment shaders that draw the effect
├── vite.config.js      # Build tool configuration
└── public/
    ├── front.png       # Image shown by default
    └── back.png        # Image revealed under the cursor
```

## How the effect works

- `index.html` has one `.inversion-lens` container with two images inside: `.base-image` (shown normally) and `.reveal-image` (hidden underneath).
- `script.js` loads both images as Three.js textures and draws a single full-screen rectangle (`PlaneGeometry`) using a custom `ShaderMaterial`.
- The fragment shader in `shaders.js` calculates the distance from every pixel to the cursor, distorts that distance with layered noise ("turbulence") to make the edge look jagged instead of a clean circle, and blends between the two images based on that distorted distance.
- `script.js` also smooths the cursor position and the reveal radius over time (`lerp`), which is what gives the effect its soft, trailing feel instead of snapping instantly.

## Customizing it

**Swap the images:** replace `public/front.png` and `public/back.png` with your own images (any common format works — `.png`, `.jpg`, `.webp`), keeping the same file names, or update the `src` paths in `index.html` to match new file names.

> Tip: because the effect stretches images to fill the whole screen, use images that are at least as wide as the screens you expect visitors to use (e.g. 1920px+) — smaller images will look blurry when scaled up.

**Tweak the feel:** open `script.js` and adjust the `config` object at the top:

| Setting               | What it does                                              |
| --------------------- | ---------------------------------------------------------- |
| `maskRadius`           | Size of the circular reveal area                            |
| `maskSpeed`            | How fast the turbulence pattern animates                    |
| `lerpFactor`           | How quickly the reveal circle catches up to the cursor       |
| `radiusLerpSpeed`      | How quickly the circle grows/shrinks on hover enter/exit      |
| `turbulenceIntensity`  | How jagged/rough the reveal edge looks                        |

While the dev server is running, a small **Controls** panel appears in the top-right corner of the page — drag those sliders to preview `maskRadius` and `turbulenceIntensity` changes live without editing code.

## Tech stack

- [Three.js](https://threejs.org/) — WebGL rendering
- [Vite](https://vitejs.dev/) — dev server and build tool
- [lil-gui](https://lil-gui.georgealways.com/) — the live debug control panel

## License

ISC
