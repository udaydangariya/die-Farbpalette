# Parts and buy links for the brush plotter (900 × 1200 mm build)

Parts come from the parts list in `sources/obsi-28-machine-rnd-card.html` (section 5), plus the brass-part buy list in `../../Brush-plotter-brass-parts-RevA.pdf`. Germany and EU shops are listed first; non-EU shops are marked.

How the prices were checked on 17 Dec 2026:

- **Seen on the page:** the price was read on the shop page itself.
- **Seen in search:** the price came from a search snippet, not a page that was opened.
- **Not verified:** the link is real, but no price was confirmed. Check the shop before ordering.

Prices change. Re-check them before ordering.

## Frame and motion

| Part | Spec (from the card) | Qty | Buy link | Price | Why it fits |
|---|---|---|---|---|---|
| 2040 V-slot aluminium, Y rails | 20 × 40 mm, B-type slot 6 (V-slot) | about 8 m total | [Dold Mechatronik, 20 × 40 B-Typ Nut 6](https://www.dold-mechatronik.de/Aluminiumprofil-20x40-B-Typ-Nut-6) (1000, 1200, 1500 and 2000 mm lengths) | not verified | The slot type matches the V-slot wheels and the 2020/2040 gantry plates the brass drawings were made for. Motedis also sells these: [Motedis aluminium profiles](https://www.motedis.de/de/Aluprofile). |
| Aluminium 40 × 40 for the X beam | the card says 2080 or 4040; a 4040 is stiffer for 2 m spans | 1 | [Dold Mechatronik, 40 × 40 I-Typ Nut 5](https://www.dold-mechatronik.de/Aluminiumprofil-40x40-I-Typ-Nut-5) | not verified | A 40 × 40 beam sags less than a 20 × 40 beam over a long span, which the card warns about. |
| Linear rails MGN12H | 2 × 1200 mm + 1 × 1000 mm (Y and X); MGN9 150 mm for Z | 4 | [eBay.de listing, MGN12H rail](https://www.ebay.de/itm/402563229488) | not verified | Rails are the standard miniature size. **Gap:** no EU shop listing with a 1200 mm MGN12H was found in this pass. Dold's catalogue pages that were opened did not list an MGN12H rail. |
| GT2 belt and 20-tooth pulleys | the card says 9–10 mm belt; GT2 kits sold for hobby machines are usually 6 mm | about 7 m | [eBay.de, 5 m GT2 belt with 20-tooth pulleys](https://www.ebay.de/itm/184577292816) | not verified | Cheap and widely available. **Check the width:** a 6 mm belt does not match the 9–10 mm in the card, so fix the width before buying. |
| Drag chain | 10 × 20 mm cable chain | about 2 m | [RS Components DE, Igus e-chain 20 × 10.5 mm, 1 m](https://de.rs-online.com/web/p/kabelkanale/7202786) | about €26.71 net per metre (€31.78 incl. VAT), seen in search | The nearest Igus size. The card's 10 × 20 mm is close; this chain is 10.5 mm high. Dold also sells e-chain: [Dold e-chain CK15, 20 mm wide](https://www.dold-mechatronik.de/Energieketten-CK15-20mm-breit). |
| Printed parts (carriage, brackets, brush clamp) | PETG, about 2 kg | 2 kg | [Prusament PETG](https://www.prusa3d.com/de/category/prusament-petg/) | not verified | Prusa is the Czech supplier the card names. Any PETG that prints well on your printer will do. |
| Bed | 18 mm birch plywood | 1 | no link: buy locally | not checked | The card suggests a local hardware store. Cut to 1040 × 840 mm for the 900 × 1200 mm working area. |
| Screws, T-nuts, brackets | M5 and M3 kit; the brass drawings call for M5 drop-in T-nuts (6 × 10.3 × 4.4 mm) | 1 set | [Motedis, slot nuts and accessories](https://www.motedis.de/de/Nutprofil-Zubehoer) | not verified | Motedis sells the matching slot nuts, so the T-nut fits the same slot. |

## Electronics

| Part | Spec (from the card) | Qty | Buy link | Price | Why it fits |
|---|---|---|---|---|---|
| NEMA 17 stepper | 1.8°, 45 Ncm, 2 A bipolar | 3–4 | [StepperOnline 17HS16-2004S1 (1 m cable)](https://omc-stepperonline.com/nema-17-bipolar-45ncm-64oz-in-2a-42x42x40mm-4-wires-w-1m-cable-and-connector.html) | not verified (the shop blocked the page fetch) | 45 Ncm holds the gantry on belts with room to spare. Four motors cover X, Y1, Y2 and a stepper Z. **Note:** a StepperOnline listing for 45 Ncm shows 1.5 A on another variant, so confirm the part number. |
| Controller: ESP32 with 4 stepper drivers, FluidNC | the card asks for FluidNC with four drivers | 1 | [Elecrow 4x CNC controller, ESP32 with 4 TMC2209](https://www.elecrow.com/4x-cnc-controller-integrated-esp32-and-tmc2209.html) | $49.00 on the page (the page also shows $34.90, not explained) | It has four TMC2209 drivers on the board, which covers X, Y1, Y2 and Z. **Check two things:** the seller ships from China, so EU import duty and VAT apply, and the Tindie listing for the same board names grbl_esp32 firmware, not FluidNC. Confirm FluidNC support before ordering. |
| Stepper driver modules (only if the controller has none) | TMC2209, up to 2 A | 4 | [BIGTREETECH TMC2209 V1.3 at 3djake.ch (Switzerland, not EU)](https://www.3djake.ch/de-CH/bigtreetech/stepper-motor-driver) | CHF 6.90 each, from search | Not needed with the Elecrow board above. Listed for completeness. Berrybase and Reichelt had no TMC2209 listing in this pass. |
| Brush lift servo (v1 style) | MG90S metal-gear micro servo | 1 | [eBay.de, MG90S metal-gear servo, 10-pack](https://www.ebay.de/itm/177523897092) | about €3–26 depending on pack size, from search | Small, cheap, and the card's v1 lift. **Gap:** Reichelt and Berrybase had no MG90S listing in this pass; the card's shop names are unverified. |
| Power supply | Mean Well LRS-150-24: 24 V, 6.5 A | 1 | [Reichelt, LRS-150-24 (MW LRS-150-24)](https://www.reichelt.de/de/de/shop/produkt/schaltnetzteil_geschlossen_150_w_24_v_6_5_a-202987) | not legible in the saved page | 24 V and 6.5 A match the card's supply for four NEMA 17 motors. **Check the input range:** RS lists 240–370 V DC only, while DigiKey and Octopart list 85–264 V AC plus DC. The Reichelt page should show which one applies. |
| Mushroom E-stop | 22 mm, normally-closed contact in the motor supply | 1 | [Conrad AT, pilztaster 1786375](https://conrad.at/de/f/pilztaster-1786375.html) | not verified | An E-stop in the 24 V line cuts the motors. Conrad (Austria) is EU. An eBay listing from a Conrad seller showed €36.99 for an Eaton M22-PVLT30, but the quantity was unclear. |
| Home switches × 4 | microswitch | 4 | no link found in this pass | not checked | Reichelt and Conrad are the card's shops. Search their catalogues for a 4-pin microswitch with roller lever. |
| Motor and signal wiring | 4-core shielded motor cable, ferrules, JST/XH connectors | 1 set | no link found in this pass | not checked | Reichelt is the card's shop. |
| Raspberry Pi 5, 8 GB (optional host) | the card says Pi 4 or 5 at €50–80 | 1 | [BerryBase, Raspberry Pi 5 8 GB](https://www.berrybase.de/en/raspberry-pi-5-8gb-ram) | €189.00 on the page | Optional: a laptop can send G-code over USB instead. **The card is wrong here:** the 8 GB Pi 5 costs about €189, far above the €50–80 the card gives. A Pi 4 or a 4 GB Pi 5 would be cheaper. |

## Painting supplies

| Part | Spec (from the card) | Qty | Buy link | Price | Why it fits |
|---|---|---|---|---|---|
| Synthetic brushes, rounds and flats | sizes 2–12 | 6–10 | [Boesner, acrylic paints and brushes](https://www.boesner.com/acrylfarben) (category page) | not verified | Boesner is the shop the card names. The category page loaded, but no brush product was checked. |
| Heavy-body acrylic | Golden or Liquitex heavy body, 6–8 tubes | 6–8 | [Modulor, Golden Heavy Body](https://modulor.de/en/golden-acrylic-paint-heavy-body.html) | €13.90–35.90 across the page's sizes; size per price not confirmed | Golden heavy body is the thick paint the card describes. Liquitex Heavy Body comes in 59 ml tubes from Pen Store, at €12.50 (price group 1) to €21.51 (group 4), seen in search. Boesner was not checked. |
| Stretched canvas 60 × 80 cm | cotton, 60 × 80 cm | 3–5 | [toom, Lefranc & Bourgeois 60 × 80 cotton](https://toom.de/p/keilrahmen-klassisch-weiss-baumwolle-60-x-80-cm/4730805) | not verified | A white cotton 60 × 80 cm frame, the size his most common canvas uses. Gerstaecker was not found in this pass. Hornbach (Austria) also sells one: [Hornbach 60 × 80 cm](https://www.hornbach.at/p/keilrahmen-60x80-cm/5139526/). |

## Brass parts (Rev A drawing pack, page 1)

The brass parts BP-01 to BP-06 are machined from CW614N free-cutting brass. The drawing pack says to buy these instead of making them:

| Part | Spec | Qty | Buy link | Price | Why it fits |
|---|---|---|---|---|---|
| Guide rods | Ø6 h6 silver steel, 65 mm | 2 | no link found in this pass | not checked | The drawing pack calls for steel, not brass, for the guide rods. |
| Compression springs | ID 6.5 mm, wire 0.5–0.6 mm, free length 30 mm | 2 | no link found in this pass | not checked | They press the brush onto the canvas. |
| Screws | 2× M5×20, 4× M3×5, 1× M4×40, 1× M3×10 | 1 set | Motedis or Dold (see above) | not verified | Standard metric hardware. |
| Brass parts BP-01 to BP-06 | CW614N free-cutting brass, ISO 2768-m | 1 set | no link found in this pass | not checked | Needs a machining service or a brass stockist. The drawing pack is in this repository. |

## Not in the build

- **Bantam Tools NextDraw 2234:** €2,406 at RobotShop EU (card, not re-checked in this pass). It is an off-the-shelf comparison only, not part of the build.
- **Sim's shopping list (Uno, CNC shield V3, A4988, 12 V supply, €141):** this is the simulation's list. It conflicts with the card's list (ESP32 with FluidNC, TMC2209, 24 V). Choose one controller and power design before buying.

## Gaps to close before ordering

1. Confirm FluidNC runs on the Elecrow board, or choose a FluidNC board that ships to the EU.
2. Confirm the belt width (6 mm or 9–10 mm) against the pulley and frame plan.
3. Find a 1200 mm MGN12H in an EU shop, or plan the Y rails around the lengths that are in stock.
4. Check the Mean Well input range on the Reichelt page.
5. Re-check every price on the day you order.
