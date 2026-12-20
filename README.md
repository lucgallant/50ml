# 50 mL: the YT624 gearbox oil deep dive

Source for **https://50ml.lgworks.ca**, the companion site to LGWorks episode 33,
"The End of the Worm Gear Oil Debate".

Which oil goes in the Yamaha YT624 auger gearbox? The manual says 50 mL of
10W-30 engine oil. This site has the short answer for three cold climates, plus
the tools and the report behind it.

| Page | What it is |
|---|---|
| `index.html` | Landing page |
| `visuals/oil-map.html` | Oil map: viscosity against temperature for each oil |
| `visuals/flowchart.html` | Pick-your-oil flowchart (click-through) |
| `visuals/gear-wear.html` | Gear-wear ranking by case and by season |
| `visuals/power-flow.html` | Power-flow diagram and weakest-link ladder |
| `visuals/3d-model.html` | 3D cutaway of the auger drive |
| `report/` | Technical report (PDF) |

Every page is plain HTML with no build step. GitHub Pages serves the `main`
branch root, and `CNAME` points it at 50ml.lgworks.ca.

Independent owner research for the YT624 only. Not made or endorsed by Yamaha.
No sponsors.

**Status:** the full site is staged under `test/` for checking on the live domain
(https://50ml.lgworks.ca/test/). The root `index.html` stays the coming-soon page until
the video is live; then `test/` moves to the root.
