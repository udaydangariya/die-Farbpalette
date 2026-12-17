Scrape transcript (DeepSeek run) — Florian Markus machine identification
Retrieved 2026-12-16, UTC 20:00-20:30. Public pages only, not logged in.

SOURCE 1 — https://florianmarkus.com/blogs/work/brush-plot (dated 20 Feb 2024)
"The robot painter is a 2-axis machine capable of covering dimensions of approximately 1300 x 2000 mm. At its end effector, a lightweight servo motor controls a brush, moving it up and down with consistent pressure. While the robot's precise movements generate intricate patterns where colors seamlessly merge, the application of paint remains manual."
"Before applying the paint, I run the script once with a pen instead of a brush."
Second paragraph on the same page: "The robot painter is a 2-axis robot capable of reaching dimensions of approximately 600 x 800 mm."

SOURCE 2 — https://florianmarkus.com/blogs/work/sakura (dated 19 Apr 2026)
"Using my custom-built plotter, I explore new ways of working with a brush, focusing on the stroke itself."
"The machine follows a complex path generated through brushstroke-specific G-code, translating the intricate form of a sakura tree into movement."
"Each piece takes around one day to complete."

SOURCE 3 — https://florianmarkus.com/blogs/work/noise-series (dated 10 Mar 2024)
"Much like in my other pieces, the paint is applied by hand"

SOURCE 4 — product pages, e.g. https://florianmarkus.com/products/acrylic-10-276
Repeat the Brush Plot paragraph verbatim; fields: Medium "Acrylic on canvas", Size "60 x 80 cm / 24 x 32\"", Origin Haarlem.

SOURCE 5 — https://florianmarkus.com/pages/about
"architect and artist based in Haarlem, The Netherlands ... challenges digital fabrication technologies"
Earlier career work on the same site is Studio RAP, Rotterdam: CNC 5-axis milling, KUKA 6-axis ceramic printing, Grasshopper/Rhino.

SOURCE 6 — YouTube channel https://www.youtube.com/@FlorianMarkus
Channel description: "Architect / Digital fabrication enthusiast"
Video NShZpGwDqxw "Starry Night", 26 May 2025, description:
"Starry Night is part of my ongoing Noise Series, where painting meets robotic precision. In this piece, I use generative code and a plotter robot to paint flowfields inspired by Van Gogh's iconic style. The patterns are generated using Perlin noise..."
"🎨 Technique: Acrylic on paper, plotted with robot"
"🧠 Tools: Generative code (Processing), Perlin noise"
"🤖 Machine: Bantham tools NextDraw"
Video zIfFsJBXhWA "Relaxing Sand Drawing with a Plotter Robot", 29 Sep 2026:
"Slow video of my plotter drawing patterns in sand"
"I originally used this setup as a way to explore different shapes and geometries for my paintings."

SOURCE 7 — Instagram @florianmarkus_ (285k followers; bio "Architect / Artist Based in Haarlem, The Netherlands")
Reel DgI7WyDRmrE, 24 Nov 2026:
"Having the ABB in the studio makes it hard not to start new projects all the time and try out new ideas."
"This is about the fifth iteration of the pastel pickup mechanism, and it seems to be working. You only have to align it once, and from then on it'll pick up the pastel perfectly every time. The robot has a lead-through function, which makes it a lot easier to teach tools and work objects."
"The goal is to develop a more elaborate wrist movement to use the pastel in much the same way as you would by hand. At the moment, there's a lot of movement around axis six, which is a little slow."
Reel DgQjSLsxLYx, 27 Nov 2026:
"First test of the automatic palette for my next Sakura series. This painting consists of about 30,000 blossom strokes and takes about a day to complete, so this is the first 18%."
"I always found it quite limiting to work with a fixed number of colours, so I built a synchronised palette that mixes colours as the plotter is painting. I can now change the colour every few strokes or even for each individual stroke."
Post Dfh9G0RkZc- (carousel, 9 Nov 2026):
"...keeping five plotters and a robot arm running..."
Reel DgSudQlR6c6, 28 Nov 2026: "Apex 01 / Acrylic on canvas / 600 x 700 mm"; top comment "What machine is this".
Reel DgZ3dkCx5u5, 1 Dec 2026: "Revolve 01 / Acrylic on canvas / 600 x 800 mm".
Reel DgU6y9BRWn5, 29 Nov 2026: "Synthesize 01 / Acrylic on linen/ 1000 x 1300 mm".

SOURCE 8 — TikTok @florianmarkus_ (34.3k followers, 1.8M likes; bio "Digital fabrication enthusiast.")
Hashtags on the earliest posts, Nov 2023 - Feb 2024: #axidraw (IDs 7333752469035470112, 7332425360258190624, 7332388595317198113, 7331431658052144417, 7334804192571198753).
Sizes named in captions: 600 x 800 mm (many), 1000 x 1300 mm (7405963375248723232), 1000 x 1400 mm (7422038857169767713), 1200 x 1500 mm (7471408503471557910).
Tags on later posts: #robotart #aiart #augementedart #paintingrobot #plotterart.

SOURCE 9 — Pinterest de.pinterest.com/florianmarkus_ : boards "Acrylic" (84 pins, board title "84 Acrylic ideas in 2026 | acrylic, 10 things, digital fabrication"), "Starry Night", "Wheat Field". No machine text on the profile.

MACHINE REFERENCE — Bantam Tools NextDraw 2234
https://bantamtools.com/products/bantam-tools-nextdraw-2234 — "22×34\" (ANSI D) / A1 size drawing area", "brushless pen lift motor", "auto-homing", "Central beam machined from billet 6061 aluminum".
22 × 34 in = 559 × 864 mm, so a 600 x 800 mm canvas sits inside it; 1000-1500 mm and the 1300 x 2000 mm in the article exceed it.

LOCAL FRAME INSPECTION (no vision in the scraping model; frames described by a local qwen2.5vl:3b model through ollama)
Brush Plot video (mp4 from florianmarkus.com CDN), frames every second: metal extrusion frame, two parallel rails, vertical travelling beam, brush held in a servo clamp above a canvas; no brand plate legible.
IG reel DgI7WyDRmrE frames: white industrial arm, ABB logo visible on the arm, multi-joint, tool on the flange over a flat sheet.

BLOCKS
- Instagram stories/highlights (incl. "The Studio", "Brush Plot") show a sign-up wall without login.
- TikTok returns no caption data to a plain HTTP fetch; read through the task browser.
- YouTube needs a consent cookie for a plain fetch.

ADDITION (Starry Night video + one more arm frame)
- YouTube NShZpGwDqxw downloaded with yt-dlp (7.53 MiB, 72 s, 720p) and sampled at 1 frame per 2 s: a flat plotter over paper, no legible brand plate in the sampled frames.
- The same video re-fetched at 1080p, muxed locally and sampled again at one frame per 3 s: still no readable word, sticker or logo on the machine or its electronics.
- IG reel DgI7WyDRmrE frame a23 shows the pendant/teaching screen with the entries "Move", "v100", "z200", "oilPastel", "WObj" — RAPID-style speed/zone/work-object fields, i.e. the arm is programmed conventionally by him.
