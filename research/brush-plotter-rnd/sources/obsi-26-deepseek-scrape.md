# Scrape report: which machine Florian Markus paints with (DeepSeek run)

Scrape of public pages (not logged in), 16 Dec 2026. Quotes and dates come from the pages themselves. The full quotes, addresses and reproduction steps are in `evidence/obsi-26/transcript.md`.

## Answer

The "machine" is not one bought product. He works with small purpose-built two-axis Cartesian plotter robots, an AxiDraw-lineage pen plotter that he runs a brush in, and with one ABB six-axis industrial arm that he taught to pick up pastel. Both are heavily customised by him: a servo brush clamp, an automatic mixing palette, and a drive to make the arm move like a wrist.

## Facts (quoted, with addresses)

1. Brush Plot project page, https://florianmarkus.com/blogs/work/brush-plot (20 Feb 2024): "The robot painter is a 2-axis machine capable of covering dimensions of approximately 1300 x 2000 mm. At its end effector, a lightweight servo motor controls a brush, moving it up and down with consistent pressure." Also: "Before applying the paint, I run the script once with a pen instead of a brush." A second paragraph on the same page: "a 2-axis robot capable of reaching dimensions of approximately 600 x 800 mm."
2. Sakura page, https://florianmarkus.com/blogs/work/sakura (19 Apr 2026): "Using my custom-built plotter... The machine follows a complex path generated through brushstroke-specific G-code." "Each piece takes around one day to complete."
3. YouTube, https://www.youtube.com/watch?v=NShZpGwDqxw ("Starry Night", 26 May 2025), description: "Machine: Bantham tools NextDraw" and "Tools: Generative code (Processing), Perlin noise". The channel description is "Architect / Digital fabrication enthusiast".
4. YouTube, https://www.youtube.com/watch?v=zIfFsJBXhWA (29 Sep 2026): "Slow video of my plotter drawing patterns in sand."
5. Instagram, https://www.instagram.com/florianmarkus_/reel/DgI7WyDRmrE/ (24 Nov 2026): "Having the ABB in the studio makes it hard not to start new projects all the time... This is about the fifth iteration of the pastel pickup mechanism... The robot has a lead-through function, which makes it a lot easier to teach tools and work objects... there's a lot of movement around axis six."
6. Instagram, /reel/DgQjSLsxLYx/ (27 Nov 2026): "I built a synchronised palette that mixes colours as the plotter is painting. I can now change the colour every few strokes or even for each individual stroke."
7. Instagram, /p/Dfh9G0RkZc-/ (9 Nov 2026): "...keeping five plotters and a robot arm running..."
8. TikTok @florianmarkus_: the first posts, Nov 2023 to Feb 2024, are tagged #axidraw. Canvas sizes in captions: 600 x 800 mm (many), 1000 x 1300 mm, 1000 x 1400 mm, 1200 x 1500 mm. Later tags: #robotart #paintingrobot #plotterart.
9. The Brush Plot text is repeated on every product page, e.g. https://florianmarkus.com/products/acrylic-10-276.
10. Bantam Tools NextDraw 2234 reference, https://bantamtools.com/products/bantam-tools-nextdraw-2234: "22x34" (ANSI D) / A1 size drawing area", "brushless pen lift motor", "Central beam machined from billet 6061 aluminum". Drawing area 559 x 864 mm.

## Inference (the scrape's own reasoning, not stated by him)

- The small machine is a Bantam Tools NextDraw, the successor to the AxiDraw plotter: the #axidraw tags, the explicit "Bantham tools NextDraw" line, and the AxiDraw-style two-rail/vertical-beam build all point that way. A 600 x 800 mm canvas fits its 559 x 864 mm area.
- The large plotter that reaches 1300 x 2000 mm, and the 1000-1500 mm canvases posted between 2024 and 2026, exceed any NextDraw, so that one is self-built or heavily modified. This matches his phrase "custom-built plotter".
- Which machine made which painting is not stated anywhere public, and the ABB arm's model number is not given. Only "ABB" is visible on the arm in his clips.
- Palette mechanism, brush clamp and pastel pickup are his own builds. The plotter's software side is generative code (Processing, Perlin noise) that becomes G-code.

## Key visible components (from photos and video, described by a local vision model)

Aluminium extrusion gantry, two parallel rails, vertical travelling beam, servo-driven brush clamp, canvas on a flat bed. The sand-drawing setup is the same plotter over a sand table. The arm is white, on a pedestal, multi-jointed, with a pastel pickup on its flange and the ABB logo on the body.

The scraping model could not view images itself, so the pictures in `evidence/obsi-26/` are labelled from their source pages and the vision model's descriptions, not checked by eye.

## Access limits

Instagram stories and highlights sit behind a sign-in wall. TikTok serves no text to a plain fetch. No login was used.

## Where this differs from the Opus scrape

See `obsi-27-opus-scrape.md` and the comparison in `obsi-28-machine-rnd-card.html`. Only this scrape found the ABB arm, the palette and the "five plotters and a robot arm" post. The Opus scrape found the Z-axis, the 3D-printed v2 carriage and the Roland plotters.
