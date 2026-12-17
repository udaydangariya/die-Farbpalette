# Electronics from Chinese vendors

Parts for the 900 × 1200 mm brush plotter from `../../Brush-plotter-brass-parts-RevA.pdf` and section 5 of `sources/obsi-28-machine-rnd-card.html`, priced on Chinese vendor sites: AliExpress, 1688 and LCSC, with the MKS, BIGTREETECH and PiBot stores.

`parts-and-links.md` lists German and EU shops first. This file is the other half: the same parts where they are cheapest, and the three gaps that list leaves open (a 4-axis FluidNC board, a 1200 mm rail, a shielded motor cable).

## How the prices were read, on 17 December 2026

- Prices are in euro, shown to a shopper in Germany, and include VAT. AliExpress adds import duty at checkout, as the pages state.
- Ratings are the listing's stars and review count. The seller's positive-feedback share is the stronger signal and is given with the seller.
- Reads are public pages, no sign-in. Prices change; re-check before ordering.

## What changed against the card

The card lists an ESP32 board with four drivers and notes that an MKS DLC32 has only three. The boards below are the four-driver answer: a FluidNC board with six stepper outputs and a separate servo output exists and ships from China. The card's "Fruugo / eBay.de, Ooznest" line for the controller is the weak row in the EU list; this file replaces it.

## Controller

| Part | Qty | Link | Price and shipping | Seller and rating | Why it fits |
|---|---|---|---|---|---|
| PiBot FluidNC GrblHAL ESP32-S3, 6+1 axes, V5.88 | 1 | [PiBot 6+1 axis FluidNC board](https://de.aliexpress.com/item/1005012518691220.html) | €67.69, + €6.32 shipping, delivery 28 Dec – 5 Jan | PiBot Electronics Store, 98.1% positive; listing 5.0 from 32 reviews, 287 sold | Six stepper outputs plus one servo output on one board: X, Y1, Y2, Z and the brush lift. FluidNC is the firmware it ships with, so the pin map matches the plotter's axes without a breakout. |
| PiBot FluidNC ESP32, V4.96 Pro | 1 | [PiBot V4.96 Pro](https://de.aliexpress.com/item/1005009158748067.html) | €63.39, free shipping | PiBot Electronics Store; 4.9 from 73 reviews, 594 sold | Cheaper fallback of the same family if the 6+1 board is out of stock. Fewer outputs, so the servo needs a spare axis. |
| MKS DLC32 V2.1 | 1 | [MKS DLC32 V2.1](https://de.aliexpress.com/item/1005004617130208.html) | €5.89, free shipping | 4.8 from 233 reviews, over 1,800 sold | Only three drivers, as the card says. Correct choice if Y runs on one motor and the brush lift stays a servo, and the cheapest way to a GRBL board. |
| MKS TinyBee | 1 | [MKS TinyBee](https://de.aliexpress.com/item/1005009032587664.html) | €16.49, free shipping | Victory 3D Store, 97.3% positive; 4.9 from 56 reviews | Five drivers and an ESP32, so it covers the axes. Ships with Marlin; the FluidNC port for it is discussed on the V1 Engineering forum, so budget time for flashing. |

## Stepper drivers

| Part | Qty | Link | Price and shipping | Seller and rating | Why it fits |
|---|---|---|---|---|---|
| BIGTREETECH TMC2209 V1.3 | 4 | [BTT TMC2209 V1.3](https://de.aliexpress.com/item/33028050145.html) | €5.39 each, free shipping over €10, delivery 22–25 Dec | BIG TREE TECH CO.,LTD Store, the manufacturer; 4.9 from 288 reviews, over 4,000 sold | 2 A, UART, quiet at the low belt speeds a brush pass uses. Needed only if the controller has empty driver sockets; the PiBot boards come populated, so four spares are enough. |
| MKS TMC2209 | 4 | [MKS TMC2209](https://de.aliexpress.com/item/1005006956790172.html) | €5.89 each, free shipping over €10 | 5.0 from 13 reviews, 147 sold | Same job from the MKS store, if the rest of the order is MKS. |

## Stepper motors

| Part | Qty | Link | Price and shipping | Seller and rating | Why it fits |
|---|---|---|---|---|---|
| NEMA 17, 48 mm, 2 A, 65 N·cm | 3–4 | [NEMA 17 65 N·cm](https://de.aliexpress.com/item/1005009871350727.html) | €10.59 each, free shipping over €10 (met at four) | ChgImposs Store, 96.6% positive; 4.9 from 52 reviews | More torque than the 45 N·cm the card asks for, which a 2 m belt span wants. Body is 48 mm, so check the carriage pocket before ordering. |
| NEMA 17, 40 mm, 1.5 A, 42 N·cm | 3–4 | [Usongshine 17HS4401](https://de.aliexpress.com/item/1005008459399126.html) | €10.29 each, free shipping over €10 | 4.9 from 289 reviews, over 3,000 sold | The card's 45 N·cm figure is between this and the motor above. Shorter body fits a slimmer carriage. |

## Brush lift

| Part | Qty | Link | Price and shipping | Seller and rating | Why it fits |
|---|---|---|---|---|---|
| MG90S servo, metal gear | 1 | [MG90S servo](https://de.aliexpress.com/item/1005013031605221.html) | €3.79 single, free shipping over €10 | Star Sprint Store; 4.9 from 40 reviews, 460 sold | Version 1 of the reference machine lifts the brush with this servo. Metal gears survive being held against the canvas. Buy two: it is the part that wears out. |

## Power supply

| Part | Qty | Link | Price and shipping | Seller and rating | Why it fits |
|---|---|---|---|---|---|
| Mean Well LRS-150-24, 24 V, 6.5 A | 1 | [LRS-150-24](https://de.aliexpress.com/item/1005008555555701.html) | €20.79, shipping shown at checkout | Shop1103439511 Store; 4.4 from 9 reviews | The card's supply for four 2 A motors. Sellers on AliExpress mix real Mean Well units with copies: ask for the original and check the input range on arrival. |

## Endstops

| Part | Qty | Link | Price and shipping | Seller and rating | Why it fits |
|---|---|---|---|---|---|
| Micro switch, roller lever, 1 NO / 1 NC, SPDT | 20 | [20 micro switches](https://de.aliexpress.com/item/1005009066234512.html) | €2.99 for 20, free shipping over €10 | Audio plug&connector Store, 98.7% positive; 4.9 from 41 reviews, 467 sold | Four are needed for the home positions; the rest are spares. Roller lever survives the gantry brushing past better than a bare plunger, and the seller states an EU safety certificate. |

## Wiring

| Part | Qty | Link | Price and shipping | Seller and rating | Why it fits |
|---|---|---|---|---|---|
| Shielded TRVVP drag-chain cable, 22 AWG, 4-core | 5 m | [Shielded 4-core cable](https://de.aliexpress.com/item/4000961010807.html) | €9.99 and up by length, free shipping over €10 | NIQEZNIL Wire And Cable Specialty Store; 4.9 from 21 reviews | Four cores match a bipolar motor; the shield keeps the motor pulses out of the endstop lines. Rated for the drag chain, unlike plain hook-up wire. |

JST-XH housings, Dupont ends and ferrules came from no single listing in this pass; buy the assortment kit with the cable or from the EU list.

## Motion parts the EU list could not fill

| Part | Qty | Link | Price and shipping | Seller and rating | Why it fits |
|---|---|---|---|---|---|
| GT2 6 mm belt, 5 m, with two 20-tooth pulleys and clamps | 1 kit | [GT2 belt and pulley kit](https://de.aliexpress.com/item/1005010130013870.html) | €8.39, free shipping | KUFAN 3D Printer Store, 98.0% positive; 4.8 from 32 reviews, 367 sold | A kit rather than loose parts. 6 mm is what the market sells; the card's 9–10 mm still has to be settled before ordering, so measure the pulley plan first. |
| MGN12 linear rail with MGN12H carriage, length to 1200 mm | 3 | [MGN12 rail, 1200 mm option](https://de.aliexpress.com/item/1005013142309030.html) | €12.19 at the short length, the 1200 mm variant costs more; + €4.60 shipping | MMNQ Store; few sales | Closes the gap the EU list leaves: no German shop listed a 1200 mm MGN12H in that pass. |

## Component level at LCSC

[LCSC](https://www.lcsc.com/product-detail/TMC2209-LA-T_C2150710.html) lists the bare TMC2209-LA-T chip, part C2150710, at $1.9732 for one and $1.7364 from 1,000, with 6,194 in stock. Worth it only for someone who wants to solder drivers on the board; a populated stepstick above costs less than the chip plus a PCB.

## Wholesale at 1688

[1688](https://s.1688.com/selloffer/offer_search.htm?keywords=TMC2209) is readable without a sign-in and shows the same TMC2209 modules at ¥11 to ¥19 from suppliers with 400+ units on hand. It is the wholesale side of the market: prices are before consolidation, and an EU buyer needs a forwarder or agent, so it pays off only for a batch, not for one machine.

Taobao needs a sign-in for results and was not read.

## Still open

1. Confirm the PiBot 6+1 board is really FluidNC-flashed in the version sold, not GrblHAL only, and get the pin map before wiring.
2. Settle the belt width (6 mm against the card's 9–10 mm).
3. Ask the rail seller for the 1200 mm price and for straightness tolerance.
4. Check every listing again on order day: stock, VAT and duty.
