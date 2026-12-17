# Scrape report: Florian Markus's machine (Opus run)

Scrape of public pages (not logged in), 16 Dec 2026. Raw page copies are not committed here; the images and feeds the scrape kept are in `evidence/obsi-27/`.

## Answer

He makes his work on a brush plotter he built himself. It is a large XY gantry plotter, like a pen plotter or CNC router, that moves a real paintbrush over canvas. He places the acrylic paint on the canvas by hand. He also owns a vintage Roland DXY-1300 desktop pen plotter, which he is converting to paint watercolour, and a Bantam Tools NextDraw (the newer AxiDraw-type plotter).

## Facts (his own words, from public pages)

1. Brush Plot article (https://florianmarkus.com/blogs/work/brush-plot, Feb 2024), also in 233 shop listings: "The robot painter is a 2-axis machine capable of covering dimensions of approximately 1300 x 2000 mm. At its end effector, a lightweight servo motor controls a brush, moving it up and down with consistent pressure." and "Before applying the paint, I run the script once with a pen instead of a brush ... the application of paint remains manual."
2. Sakura article (https://florianmarkus.com/blogs/work/sakura, 2026): "Using my custom-built plotter ... The machine follows a complex path generated through brushstroke-specific G-code ... Each piece takes around one day to complete."
3. Layers article (https://florianmarkus.com/blogs/work/layers): "I place the paint while the robot moves the brush."
4. Noise Series article (https://florianmarkus.com/blogs/work/noise-series): the paths come from Perlin-noise vector fields, and "the paint is applied by hand".
5. YouTube "Teaching a Plotter How to Paint" (https://www.youtube.com/watch?v=2XGAR-6tv0U, Aug 2026): "The z-axis has become a big part of that ... I can control how it moves into and away from the surface ... I created the 3D movement of these strokes by hand." So the newer machine has a real Z-axis, not only a servo that lifts the brush up and down.
6. YouTube "Why I Started Collecting Vintage Pen Plotters" (https://www.youtube.com/watch?v=RlWQp4ouI48): "After connecting a Raspberry Pi to the serial port, I can print directly from my MacBook ... Try doing that with an AxiDraw ... I actually based parts of the design of my own plotters on these machines, especially the motor layout. Now I'm working on turning these old machines into watercolor plotters ... replace those [8 pens] with 8 different brushes." The thumbnail shows the label "X-Y PLOTTER DXY-1300", a Roland DG A3 flatbed pen plotter with 8 pens, on an aluminium-extrusion stand.
7. YouTube "My Plotter Can Draw on Anything" (https://www.youtube.com/watch?v=fdj4GPehja4): "put my NextDraw on top of the crate and draw directly onto it with a marker". He also mentions a Silhouette cutter.
8. YouTube "Relaxing Sand Drawing with a Plotter Robot" (https://www.youtube.com/watch?v=zIfFsJBXhWA): he used a plotter drawing in sand to try out shapes for his paintings.
9. The About page calls him an architect and artist who works with digital fabrication. Earlier work used Rhino, Grasshopper, a KUKA 6-axis robot for clay printing and 5-axis CNC milling.

## What the photos show (the scrape's reading of the images)

- Shop preview image (the older brush machine): a long aluminium extrusion gantry on a black frame and a small carriage with an aluminium plate, a servo and a brush clamp. The brush draws through blobs of acrylic placed by hand, and faint pen guide lines from the first pass are visible on the canvas.
- Sakura 02 short (https://www.youtube.com/watch?v=MKnK2ogvUwg): a newer, cleaner build with a large grey/white 3D-printed (looks like FDM) carriage block and a cable drag chain. The aluminium rails are belt-driven with visible GT2-style toothed belts, and there are linear rails or rollers. A thin round brush sits in a separate clamp plate that moves vertically, which matches the Z-axis in fact 5. Round grey pods sit on the bed, possibly for paint or water; that is a guess.
- Layers 01 short (https://www.youtube.com/watch?v=TvMssQSIlDk): the brush sits in an aluminium pen-lift plate with a black knurled thumbscrew clamp, with a servo visible above it. This looks like the AxiDraw/NextDraw-style pen holder.
- Bamboo ink short (https://www.youtube.com/watch?v=G5wkjEdfGp4): a fine brush in a steel carriage with large rollers. The scrape could not tell which machine this is.

## Inference (not stated by him)

- Machine type: a custom XY gantry plotter running G-code, so most likely a GRBL/Marlin/FluidNC-type controller with stepper motors and belt drive. He never names the firmware or controller.
- Generations: v1 (2024) is about 1300 x 2000 mm and lifts the brush with a servo, possibly with an AxiDraw/NextDraw-style pen-lift head. v2 (2025-26) is a 3D-printed carriage with a drag chain and a motorised Z-axis for brush pressure, with its motor layout copied from vintage plotters. The paintings are sold at 400 x 500 mm and 600 x 800 mm.
- Workflow to copy: generate paths in code (Perlin-noise flow fields, or a sakura-tree algorithm, with Rhino/Grasshopper likely given his background), export brushstroke G-code with Z moves for pressure, dry-run with a pen, place acrylic blobs by hand on the pen lines, then run the brush pass.
- To build the same: a GRBL/FluidNC 3-axis CNC kit or a DIY V-slot/linear-rail gantry, plus a servo or small stepper Z with a quick-release brush clamp. openBrushograph is an open DIY brush-gantry design. A NextDraw/AxiDraw would cover the small sizes.

## Access

- florianmarkus.com: fully readable (Shopify product feed and the blog's Atom feed).
- YouTube: readable. The channel page is client-rendered, so 15 titles and descriptions were read from the public RSS feed. No videos were watched; thumbnails only.
- TikTok: only the profile summary was readable ("Digital fabrication enthusiast.", 34.3k followers, 80 videos). No video captions in the static page.
- Instagram: blocked behind a login wall. Not logged in.
- Pinterest: only the profile shell was readable (25 pins, 4 boards). No pin text.
- A web search turned up no outside interviews about his machine.

## Where this differs from the DeepSeek scrape

See `obsi-26-deepseek-scrape.md`. Only this scrape found the Z-axis, the 3D-printed v2 carriage and the Roland DXY-1300 plotters. The DeepSeek scrape found the ABB arm, the palette and the "five plotters and a robot arm" post, which this scrape missed because Instagram was unreadable to it.
