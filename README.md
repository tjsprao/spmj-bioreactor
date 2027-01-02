# S.P.M.J BIOREACTOR 3D SIMULATOR

A browser-based 3D simulator of a lab-scale stirred-tank fermenter, built for learning how to operate one and how fermentation works inside it.

Open `index.html` in a browser, or use the GitHub Pages link for this repository.

## What it does

- 3D model of the fermenter: vessel, impeller, probes, pumps, gauges, rotameter, air pump, chiller, steam supply and control cabinet. Click a part to see how it works.
- Operate it like the real thing: calibrate probes, load medium, sterilize with steam (F0), inoculate, control temperature, pH, dissolved oxygen and foam, feed, sample, and finish with a scored report.
- Parameter-driven engine with 40 organisms and 30+ media (ethanol, biofertilizer, vaccine, antibiotic, monoclonal antibody). Students can also edit a recipe in the media designer and see a prediction before running.
- Data dock at the bottom (minimize, restore, maximize) with live charts, samples and log.
- AI tab (optional, needs your own Anthropic API key): a recipe helper that proposes range-checked parameters for any recipe and organism, a tutor that answers questions using the live run, and a report reviewer. The physics engine still does all the calculations.
- Kinetics window: growth rate, doubling time, death half-life, growth phase, specific rates and yields. It also fits a straight line to the student's own samples to estimate growth rate and lag.

## AI tab: how the key is handled

The page runs on GitHub Pages, which has no server. Each user pastes their own Anthropic API key into the AI tab. It is kept in the browser (session storage, or local storage if they tick "remember") and sent only to api.anthropic.com. It is never part of this repository. Use a key with a small spending limit. AI proposals are clamped to allowed ranges and are estimates, not measured values.

## Limits (please read)

- Constants are generic, textbook-style values. They are not measured or calibrated for a particular strain or machine. Product titers are the roughest numbers.
- Literature cross-checks exist for only 3 organisms so far (E. coli K-12, S. cerevisiae, B. subtilis). Other organisms say so in the Kinetics panel.
- Light-driven organisms (for example BG-11 cyanobacteria) cannot be run.
- It is a teaching tool, not a design or process-validation tool.

## Project layout

There is no server. The engine runs in the browser.

| File | Role |
|---|---|
| `1-frontend-page-and-styles.html` | page, styles, layout |
| `2-frontend-3d-scene.js` | 3D scene (Three.js) |
| `3-backend-media-and-organism-library.js` | components, organisms, media |
| `4-backend-simulation-engine.js` | growth, oxygen, heat, pressure, foam, product, controllers, operator actions |
| `5-frontend-operate-panel.js` | Operate panel and part descriptions |
| `6-frontend-media-designer-and-explain.js` | media designer, prediction, Explain tab |
| `7-frontend-dock-and-kinetics.js` | bottom dock, kinetics, literature list |
| `8-ai-layer.js` | AI tab: recipe helper, tutor, report review |
| `9-frontend-charts-report-and-main-loop.js` | charts, report, guide, main loop |

`index.html` is the files above joined in number order.

## Build

```
sh build.sh
```

This writes one HTML page. To publish, rename it `index.html` and upload it (GitHub Pages: Settings, Pages, deploy from branch `main`, folder `/ (root)`).

Needs internet for Three.js (cdnjs), OrbitControls (jsDelivr) and Google Fonts.

## Planned

- A small server so students do not need their own API key.
- More literature checks, organism by organism.

## License

MIT. See `LICENSE`.
