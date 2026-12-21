# Viewfinder

Walk through a café courtyard at noon, golden hour, evening or night and see it the way a Canon EOS 90D would: the lens sets the framing, and the aperture and focus set the depth of field and bokeh. Hold still and the image refines from a fast preview to physically correct blur.

- Body: Canon EOS 90D (APS-C)
- Lenses: EF 50mm f/1.8 STM, EF-S 18-55mm f/4-5.6 IS STM, EF-S 24mm f/2.8 STM
- Desktop browsers with mouse and keyboard, and phones and tablets by touch; needs WebGL2 with `EXT_color_buffer_float`

See [SPEC.md](SPEC.md) for the optics model, rendering design and known limitations.

## Controls

| Input | Action |
|---|---|
| Click the view | Capture the mouse (Esc releases it) |
| Mouse | Look around |
| W A S D | Walk (hold Shift to hurry) |
| Q / E | Lower / raise eye height |
| Wheel | Zoom the selected lens, zoom lenses only (Shift ×5) |
| `[` / `]` | Aperture wider / narrower by ⅓ stop |
| `−` / `=` | Focus nearer / farther (Shift ×10) |
| V | Camera view / eye view |
| C | Side by side on / off |
| X | Exposure mode Av / M |
| L | Next lens (side by side: the next one shown) |
| Space (hold) | Lens wheel: release on a lens to select it, left-click to show or hide it side by side |
| T | Time of day: noon, golden hour, evening, night |
| R | Back to spawn |
| Tab (hold) | Details: field of view, hyperfocal distance and more |
| U | Hide / show the HUD |
| H | Help |

Everything is on a game-style HUD over the view, with each setting next to the key that changes it. Bottom left are aperture, focus and exposure, each with a bar: the focus bar is the focus scale with the depth of field lit and a tick for whatever is under the centre AF point. Bottom right is the selected lens, with its focal length and a slot per lens. View, side by side and time of day are top left. Hold Tab for the full readout, or press U for a clean frame.

Side by side (C) floats a small viewfinder per lens in a row along the top of the eye view, with each lens's frame lines on the eye view behind them. Each finder shows its focal length, f-number and shutter speed under it and refines on its own. All lenses share the body's settings: aperture and focus are requests that each lens clamps to its own limits, and each zoom lens keeps its own focal length. The selected lens is the one outlined in amber; L, the wheel and the bottom clusters act on it. V from side by side shows the selected lens full size, and V again comes back. Hold Space for the lens wheel to pick a lens, or click lenses on the wheel to add them to the row or take them out.

Each time of day has its own sky and light level, so the Av shutter speed changes with it (ISO stays at 100). At noon the widest apertures need more than the 90D's 1/8000, so the image overexposes and the shutter speed blinks, as on the camera. An exposure locked in M carries over when you change the time of day. Golden hour loads with the scene; the other skies download the first time you pick them.

The counter in the top-right corner shows how many frames per second the GPU finishes, and their average CPU and GPU time. GPU time needs timer queries: Chrome has them, Safari doesn't, and Firefox only with `webgl.enable-privileged-extensions` set to true in about:config. That pref exposes them, and a few debugging extensions, to every site, so turn it off again after measuring. Rendering follows `requestAnimationFrame`, so fps can't go above the display's refresh rate; GPU time shows how much headroom is left. Once a still image has finished refining, nothing is drawn and the counter reads idle.

While you move, the previews and the eye view drop to as low as half resolution if frames fall below 45 fps, and come back up once they recover. Refined images, and the eye view once you stop, are always full resolution.

### Touch

On a phone or tablet the HUD is the same, but you tap and drag it instead of pressing keys. The UI follows the last input used, so a laptop with a touch screen switches between the two.

| Touch | Action |
|---|---|
| Drag the view | Look around (the scene follows your finger) |
| Thumb on the lower left of the view | Walk: a joystick appears under it; push past the ring to hurry |
| ▲ / ▼ above the lens (hold) | Raise / lower eye height |
| Pinch, or drag the zoom bar | Zoom the selected lens, zoom lenses only |
| Aperture and focus bars | Drag or tap them; ‹ › step once, or keep going while held |
| Exposure row | Av / M |
| Lens slots | Select a lens |
| Lens wheel button | Tap a lens on the wheel, then Select it or show it side by side; tap outside to close |
| Chips, top left | Camera / eye view, side by side, time of day |
| Buttons, top right | Back to spawn, full screen (where the browser allows it), details, hide the HUD, help |
| A finder, side by side | Select its lens |

The HUD is scaled to fit the shorter side of the screen and keeps clear of the notch and home indicator. Landscape gives the bigger view. iPhone Safari can't make a page full screen; added to the home screen, Viewfinder opens without the browser's bars.

Firefox has no parallel shader compilation, so a shader that isn't ready blocks the page. Shaders are built ahead: behind the loading screen, and on a time-of-day switch while the old image is still showing.

URL options:

- `?scene=test` loads the optics test scene: distance cards from 0.5 to 32 m with point sources, and a 1 m card at 2.24 m that exactly fills the 50 mm frame.
- `?debug=1` adds the render mode, sample count and preview scale to the fps counter, draws the predicted bokeh circle around the AF point, and lets keys 1–4 toggle the gather preview, refinement, vignetting and residual blur.
- `?bench=1` runs a benchmark once the scene has loaded, at golden hour and at night, with side by side off: fps and frame times while panning in camera and eye view, the time to refine with one and with two sample batches queued, and the longest frame during the time-of-day switch. Run it in each browser on the same machine to compare them; Copy puts the report on the clipboard. Leave the window alone while it runs (about a minute).

## Development

Requires [Bun](https://bun.sh).

```sh
bun install
bun run dev        # Vite dev server
bun run build      # asset budget check, type check, production build into dist/
bun run lint
```

The scene assets in `public/scene/` are committed, so a fresh clone runs without downloading anything. To regenerate them:

```sh
bun run assets           # download from Poly Haven into .assets-cache/, optimise into public/scene/
bun run assets --force   # redo everything
```

`scripts/assets.manifest.ts` lists the assets and resolutions. Models go through `gltf-transform optimize` (meshopt geometry, WebP textures). `scripts/check-asset-budget.ts` fails the build if `public/scene/` grows past 80 MB.

Quality and performance constants (internal resolution, sample count, blur limits) live in `src/config.ts`.

## Deployment

A static site: point Vercel at the repository. It detects Vite and Bun from `package.json` and `bun.lock`, runs `bun run build` and serves `dist/`.

## Credits

All scene assets are CC0 from [Poly Haven](https://polyhaven.com). Credit isn't required, but thank you to the artists:

| Asset | Used for | Author(s) |
|---|---|---|
| [Outdoor Table Chair Set 01](https://polyhaven.com/a/outdoor_table_chair_set_01) | Café tables | James Ray Cock |
| [Tea Set 01](https://polyhaven.com/a/tea_set_01) | Teapot, cups, plates | James Ray Cock, Rico Cilliers, Jurita Burger |
| [Croissant](https://polyhaven.com/a/croissant) | Hero table | Greg Zaal, Dario Barresi |
| [Potted Plant 04](https://polyhaven.com/a/potted_plant_04) | Table plants | James Ray Cock |
| [Lantern 01](https://polyhaven.com/a/Lantern_01) | Table lanterns | Rajil Jose Macatangay |
| [Ceramic Vase 01](https://polyhaven.com/a/ceramic_vase_01) | Vases | James Ray Cock |
| [Wine Bottles 01](https://polyhaven.com/a/wine_bottles_01) | Bottles on the barrel | Rico Cilliers, Jurita Burger |
| [Gallinera Table](https://polyhaven.com/a/gallinera_table) | Bistro table | Ulan Cabanilla |
| [Gallinera Chair](https://polyhaven.com/a/gallinera_chair) | Bistro chairs | Ulan Cabanilla |
| [Potted Plant 01](https://polyhaven.com/a/potted_plant_01) | Large potted plants | Rico Cilliers |
| [Potted Plant 02](https://polyhaven.com/a/potted_plant_02) | Potted plants | Rico Cilliers |
| [Planter Box 01](https://polyhaven.com/a/planter_box_01) | West-side planters | James Ray Cock |
| [Shrub 03](https://polyhaven.com/a/shrub_03) | Planter shrubs | Rico Cilliers |
| [Flower Gazania](https://polyhaven.com/a/flower_gazania) | Planter flowers | James Ray Cock, Jenelle van Heerden |
| [Coffee Cart 01](https://polyhaven.com/a/CoffeeCart_01) | Coffee cart | Joe Seabuhr |
| [Street Lamp 01](https://polyhaven.com/a/street_lamp_01) | Post lamps | Josh Dean |
| [Street Lamp 02](https://polyhaven.com/a/street_lamp_02) | Wall lanterns | Josh Dean |
| [Painted Wooden Bench](https://polyhaven.com/a/painted_wooden_bench) | Bench | Kirill Sannikov |
| [Wine Barrel 01](https://polyhaven.com/a/wine_barrel_01) | Wine barrel | James Ray Cock |
| [Large Iron Gate](https://polyhaven.com/a/large_iron_gate) | Gate | Josh Dean |
| [Modular Urban Apartments Facade](https://polyhaven.com/a/modular_urban_apartments_facade) | Apartment facades | James Ray Cock |
| [Cobblestone Floor 06](https://polyhaven.com/a/cobblestone_floor_06) | Ground | Amal Kumar |
| [Clay Plaster](https://polyhaven.com/a/clay_plaster) | South wall | Amal Kumar |
| [Venice Sunset](https://polyhaven.com/a/venice_sunset) | Golden-hour sky and lighting | Greg Zaal |
| [Kloofendal 48d Partly Cloudy (Pure Sky)](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky) | Noon sky | Greg Zaal, Jarod Guest |
| [Qwantani Dusk 2 (Pure Sky)](https://polyhaven.com/a/qwantani_dusk_2_puresky) | Evening sky | Greg Zaal, Jarod Guest |
| [Qwantani Night (Pure Sky)](https://polyhaven.com/a/qwantani_night_puresky) | Night sky | Greg Zaal, Jarod Guest |

Rendering uses [three.js](https://threejs.org) and [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh). The depth-of-field techniques follow Haeberli & Akeley, "The Accumulation Buffer" (SIGGRAPH 1990), and Dennis Gustafsson, "Bokeh depth of field in a single pass" (2018).
