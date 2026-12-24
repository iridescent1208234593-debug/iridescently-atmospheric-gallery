# Iridescently Atmospheric Gallery

A standalone Three.js depth gallery. Images come from a directory, their filenames become labels, and their palettes drive a continuous GLSL atmosphere. This is a derivative of [Atmospheric Depth Gallery by Houmahani Kane](https://github.com/houmahani/codrops-depth-gallery), published with its original MIT notice and Codrops attribution.

## Run

Node.js 22.12 or newer is required.

```sh
npm ci
npm test
npm run lint
npm run build
npm run dev
```

Open the local address printed by Vite. `npm run preview` serves a completed `dist/` build. The default input is `sample-images/`, containing four generated PNG fixtures; no third-party gallery collection is bundled.

To use your own images in PowerShell:

```powershell
$env:GALLERY_DIR = 'C:/my-gallery'
npm run dev
```

In other shells, run `GALLERY_DIR=/path/to/my-gallery npm run dev`. Supported files are JPG, JPEG, PNG and WebP, discovered recursively and naturally sorted with Chinese-aware numeric ordering. Original files are read, never renamed or overwritten. File changes refresh the development gallery. Rebuild after changing production inputs.

Builds copy input images to `dist/gallery-files/`. For a separately hosted collection, set `VITE_ASSET_BASE_URL` to the root containing `gallery-files/`; explicit HTTP(S) asset roots avoid local image copying. An unset or empty value uses local build assets.

## What this derivative adds

- Recursive real-image discovery, URL encoding, filename labels and automatic build copies.
- ColorThief 3.5.0 palette analysis in a Worker, OKLCH mood mapping, semantic swatches and transparent-image fallback.
- A bounded neighboring-texture cache with two concurrent loads, cancellation, disposal and palette-result reuse.
- Large-collection motion bounds and lifecycle cleanup; the underlying depth, mood interpolation and shader composition remain the original interaction model.

The source checkpoint was `b91193b1c9d8dbe846ee42600bdaacc6354ad602`, tag `depth-auto-gallery-v1`; subsequent local corrections are included. See [UPSTREAM.md](UPSTREAM.md) and [implementation notes](docs/GALLERY-IMPLEMENTATION.md). This package contains the reusable engine and sample runner, not the private site's navigation, account preferences, music, QR assets, or media collection.

Scroll or swipe through the gallery. Press **D** for debug controls. `?inspect` exposes `window.galleryDebug` for opt-in resource/palette inspection. Browser/WebGL2 support is required. This runner is a visual example and does not promise the host site's autoplay, account features or accessibility controls.

## Ownership and license

Commercial use of original iridescently additions covered by the [current terms](LICENSE) requires separate written permission. The original work by Houmahani Kane retains the [Codrops MIT notice](LICENSE-Codrops.txt). Previous MIT grants, including those for the four bundled synthetic fixtures, remain in force. User media is governed by its own terms.

Built with Three.js, ColorThief, Vite, vite-plugin-glsl and Tweakpane. Preserve their licenses when redistributing. The original color-chip layout credit is [@thisislandscape](https://www.instagram.com/p/DU2JTU_AEwM/?img_index=3). Source repository: https://github.com/iridescent1208234593-debug/iridescently-atmospheric-gallery.
