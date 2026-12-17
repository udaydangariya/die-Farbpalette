# Brush plotter R&D: sources, findings and parts

Research behind the brush plotter in this repository: what a comparable painting plotter looks like, how it is put together, and where to buy the parts. The three files at the top of the repository are unchanged.

## What is here

| Path | What it is |
|---|---|
| `parts-and-links.md` | Every part in the build, with spec, quantity, buy link, price and why it fits. Germany and EU shops first. |
| `sources/obsi-28-machine-rnd-card.html` | The research card: the machine, a comparison of the two scrapes, the parts list, the wiring, ten assembly steps and reference builds. Picture paths point to `evidence/obsi-28/`. |
| `sources/obsi-26-deepseek-scrape.md` | Scrape of public pages by one search run (DeepSeek). Found the ABB arm, the palette and the "five plotters" post. |
| `sources/obsi-27-opus-scrape.md` | Scrape of the same pages by a second run (Opus). Found the Z-axis, the 3D-printed v2 carriage and the Roland plotters. |
| `evidence/obsi-26/` | Transcript with the quotes, dates and addresses, plus the photos and screenshots the scrape kept. |
| `evidence/obsi-27/` | Blog and YouTube feeds, product photos and thumbnails the scrape kept. Raw page HTML and JSON were left out: they only held the text already quoted in the report. |
| `evidence/obsi-28/` | Two photos of his machines, used by the card. |

## The machine, in short

The Florian Markus machine is a home-built XY gantry plotter. It moves a real brush over canvas, and the paint is placed by hand. The first machine (2024) covers about 1300 × 2000 mm and lifts the brush with a servo. The second (2026) has a 3D-printed carriage, a drag chain and a motorised Z-axis for brush pressure. The two scrapes agree on this. They disagree about the ABB arm, the palette and the Roland plotters, as the two source files explain.

## Checking the three repository files

| File | What it is | Result |
|---|---|---|
| `README.md` | Project description and the live page link. | Describes the simulation and the brass drawings accurately. |
| `index.html` | The simulation: a 3D model of the plotter, a shopping list and an animated painting run. It loads three.js r128 and the Google font from the internet. | Its script parses. The page loads, but the 3D view is blank and the painting run never starts (see below). |
| `Brush-plotter-brass-parts-RevA.pdf` | Seven-page drawing pack for the brass parts. Page 1 lists the parts, the buy-don't-make items and the brush-head assembly. | Page 1 read. Pages 2–7 were not read. |

### The simulation does not run as delivered

Served from localhost and opened in a browser, the page throws an uncaught `TypeError: Cannot read properties of undefined (reading 'x')` on the first animation frame. The error comes from `headTo`, called by `tick`, called by `loop`.

The cause is in the animation loop. `last` is set when the script loads, and the first frame's timestamp can come before it. That makes `dt` negative. Then `T` is negative, the step index becomes negative, and `paths[0].pts[i]` is undefined. The exception stops the loop before `rd.render` runs, so the canvas stays blank.

I tested the cause on a scratch copy only, with the repository file unchanged. Clamping `dt` to zero (`Math.max(0, …)`) makes the model render and the pencil sketch draw. The screenshots from this check (blank 3D panel before, model and sketch after) are kept with the task's evidence, not committed. The one-line fix is for the repository owner to apply.

The simulation's parts list also disagrees with the card. The simulation uses an Arduino Uno, a CNC Shield V3 with four A4988 drivers and a 12 V supply, for €141. The card uses an ESP32 running FluidNC, four TMC2209 drivers and a 24 V supply, for €550–1,100 in total. Pick one design before ordering.

## Where the card was wrong or unverified

I checked the card's parts list against shop pages and search results (see `parts-and-links.md`). These points need a decision or a check:

1. **Host computer price.** The card gives €50–80 for a Raspberry Pi 4 or 5. An 8 GB Pi 5 is €189.00 at BerryBase, as seen on the page.
2. **Belt width.** The card asks for a 9–10 mm GT2 belt. The GT2 kits sold on the marketplaces are mostly 6 mm. Fix the width against the pulley plan.
3. **Controller firmware.** The card asks for FluidNC. The only four-axis ESP32 board with built-in TMC2209 drivers that I found (Elecrow) is listed on Tindie with grbl_esp32 firmware. Confirm FluidNC support before buying, and note that the seller ships from China.
4. **Rails.** The card asks for 1200 mm MGN12H rails. No EU shop listing for that length was found.
5. **MG90S servo.** The card names Reichelt and Berrybase. Neither had an MG90S listing in this pass; eBay.de did.
6. **Not checked.** The card's NextDraw comparison (€2,406 at RobotShop EU), the Boesner and Gerstaecker prices, and most of the Dold and Motedis prices were not re-checked.

## Reading order

1. `parts-and-links.md`, for what to buy and where.
2. `sources/obsi-28-machine-rnd-card.html`, for the design and the assembly steps. It is HTML that uses the app's theme variables, so it looks plain outside the app; the text and figures still read.
3. The two scrape reports, for where the sources agree and differ.

Prices and stock were read on 17 Dec 2026 and will change.
