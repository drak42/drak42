### Hi, I'm Chris 👋

RC crawlers, 3D printing, and the tools I build to spend less time between a model and a finished print. The software here is free and open source.

| | |
|---|---|
| <a href="https://github.com/drak42/batch_slicer"><img src="https://raw.githubusercontent.com/drak42/batch_slicer/main/docs/images/banner.png" alt="BatchSlicer" width="360"></a> | **[BatchSlicer](https://github.com/drak42/batch_slicer)**<br>Slice whole folders of models with your own OrcaSlicer, Bambu Studio or Creality Print presets: kits on plates, multi-colour matched to the filaments in a Creality CFS, a watch folder with a web page, and sending to Klipper or OctoPrint.<br>`pipx install batchslicer` |
| <a href="https://github.com/drak42/3dprintmon"><img src="https://raw.githubusercontent.com/drak42/3dprintmon/main/docs/images/banner.png" alt="3dprintmon" width="360"></a> | **[3dprintmon](https://github.com/drak42/3dprintmon)**<br>A tray icon that watches your Klipper printers live and tells you when a print finishes, fails, finishes its first layer or is almost done, with thumbnails, quiet hours and the printers you set up in BatchSlicer. Linux, macOS and Windows.<br>`pipx install 3dprintmon` |
| <a href="https://github.com/drak42/stljoiner"><img src="https://raw.githubusercontent.com/drak42/stljoiner/main/docs/images/banner.png" alt="stljoiner" width="360"></a> | **[stljoiner](https://github.com/drak42/stljoiner)**<br>Put split parts back together by matching the faces where they were cut, and save one watertight solid. Web interface and command line.<br>`pipx install stljoiner` |
| <a href="https://github.com/drak42/blendsvg"><img src="https://raw.githubusercontent.com/drak42/blendsvg/main/docs/images/hero.png" alt="BlendSVG" width="360"></a> | **[BlendSVG](https://github.com/drak42/blendsvg)**<br>Cut SVG artwork into a 3D model as flush colour inlays, wrapping it like a sticker, for multi-colour printing. A Blender add-on with a command line. |
| <a href="https://github.com/drak42/clip_creator"><img src="https://raw.githubusercontent.com/drak42/clip_creator/main/docs/media/demo.gif" alt="A short clip of RC crawlers made with clip_creator" width="360"></a> | **[clip_creator](https://github.com/drak42/clip_creator)**<br>Turn a folder of long videos into a short clip for YouTube or WhatsApp, with titles, music, effects and slow-motion replays. Pick the moments yourself, or let it find things like RC cars and make clips from a watch folder. An app, a menu or the command line, on Linux, macOS and Windows. |

#### How they fit together

```
 a model in pieces       your own artwork           the printer              your desk
        │                      │                         ▲                       ▲
   stljoiner  ────────►   BlendSVG   ────────►   BatchSlicer   ── printers ──► 3dprintmon
 rejoin split parts     flush colour inlays    slice with your presets,   watch every print live:
 into one solid         from an SVG, as a      match the CFS, send to     finished, failed, first
 (or separate parts     multi-part 3MF         Klipper or OctoPrint,      layer, almost done, in
  for multi-colour)                            watch folder, web page     the tray
```

Each works on its own; use the steps you need. BatchSlicer and 3dprintmon share one printer list, so each printer is set up once.

#### RC designs on YouMagine

My 3D-printable RC parts and builds are on **[YouMagine, as DraK42](https://youmagine.com/christopher-eslick901)**. Some are free and some are paid.

| | |
|:---:|:---:|
| <a href="https://youmagine.com/designs/909e99c9-0bdf-472e-bdbe-034957cd1b58"><img src="https://raw.githubusercontent.com/drak42/drak42/main/images/sherpette.jpg" alt="Sherpette" width="360"><br><b>Sherpette</b></a> | <a href="https://youmagine.com/designs/2a7658aa-943d-4942-963a-ea3def86c8c1"><img src="https://raw.githubusercontent.com/drak42/drak42/main/images/swamp-boat.jpg" alt="1/10 RC Swamp Boat" width="360"><br><b>1/10 RC Swamp Boat</b></a> |
| <a href="https://youmagine.com/designs/72be2b6c-c074-41cb-817a-dc630e5885e5"><img src="https://raw.githubusercontent.com/drak42/drak42/main/images/hoist-4-post.jpg" alt="RC 4 Post Car Hoist" width="360"><br><b>RC 4 Post Car Hoist</b></a> | <a href="https://youmagine.com/designs/8ba851f4-159e-4108-8c3e-0eac6c22bf12"><img src="https://raw.githubusercontent.com/drak42/drak42/main/images/fj40-hardtop.jpg" alt="FJ40 Hardtop" width="360"><br><b>FJ40 Hardtop</b></a> |

- **Builds**: [Sherpette](https://youmagine.com/designs/909e99c9-0bdf-472e-bdbe-034957cd1b58), the 1/10 Sherp-style amphibious vehicle with soft edges, and the [1/10 RC Swamp Boat](https://youmagine.com/designs/2a7658aa-943d-4942-963a-ea3def86c8c1).
- **Garage**: [2 post hoist](https://youmagine.com/designs/dbc9f638-93e5-4232-ac21-1eb4be506e23) and [4 post car hoist](https://youmagine.com/designs/72be2b6c-c074-41cb-817a-dc630e5885e5).
- **FJ40**: [hardtop](https://youmagine.com/designs/8ba851f4-159e-4108-8c3e-0eac6c22bf12), [hardtop with opening rear doors](https://youmagine.com/designs/2fa3c473-0392-4a4d-b457-991538d4e125), [snorkel](https://youmagine.com/designs/e61a8090-b74a-4fe3-bf6b-33ab2574934f) and [scale roof rack](https://youmagine.com/designs/674fee2a-7803-453f-886d-f81c36e54f99).
- **Wheels, bars and mounts**: [1.9 five-spoke beadlock crawler wheel](https://youmagine.com/designs/a7e7cc45-b5a1-46e1-80b9-3af8620bfae0), [F10-X classic roll bar](https://youmagine.com/designs/2294e066-4c8d-4c98-b01e-e6668300a4fe), [RSC Yota rear bed roll bar](https://youmagine.com/designs/d045e6d8-6d31-4191-9263-0e12cc6d2505) and [light bar mounts for roll cages](https://youmagine.com/designs/2dbad1dc-1b87-4b77-af71-a64ffa51ca83).

#### Guides

Notes and settings from my own bench, written up to be useful to others:

- **[K2 Plus](https://github.com/drak42/k2-3d-printing)** and **[Ender-3 V3 SE](https://github.com/drak42/ender-3-v3-se-3d-printing)**: quality print settings, calibration (what works and what doesn't) and worthwhile modifications, for Creality Print and OrcaSlicer.
- **[Model painting](https://github.com/drak42/model-painting)**: preparing, priming, painting, weathering and sealing plastic kits, PLA and PETG prints and Lexan RC bodies.
- **[Hobbywing](https://github.com/drak42/hobbywing-guides)**: every setting of the Fusion Pro, Fusion Pro Elite, AXE R2 and WP 1080 crawler systems, with LED Program Box codes and trail and crawling recommendations.
- **[DumboRC DDF-350](https://github.com/drak42/dumborc-info)**: the radio's full menu, its receivers, and setting up a crawler with gyro, 4WS, winch and lights.
- **[Traxxas TQi](https://github.com/drak42/traxxas-tqi-info)**: the radio's menu tree and LED codes, its receivers, TSM, Traxxas Link and setting up bashers, trail trucks and crawlers.

Bug reports and ideas are welcome in each project's issues, and if one saves you a print, you can [buy me a coffee](https://buymeacoffee.com/drak42) ☕.
