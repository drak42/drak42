### Hi, I'm Chris 👋

RC crawlers, 3D printing, and the tools I build to spend less time between a model and a finished print. Everything here is free and open source.

| | |
|---|---|
| <a href="https://github.com/drak42/batch_slicer"><img src="https://raw.githubusercontent.com/drak42/batch_slicer/main/docs/images/banner.png" alt="BatchSlicer" width="360"></a> | **[BatchSlicer](https://github.com/drak42/batch_slicer)**<br>Slice whole folders of models with your own OrcaSlicer, Bambu Studio or Creality Print presets: kits on plates, multi-colour matched to the filaments in a Creality CFS, a watch folder with a web page, and sending to Klipper or OctoPrint.<br>`pipx install batchslicer` |
| <a href="https://github.com/drak42/3dprintmon"><img src="https://raw.githubusercontent.com/drak42/3dprintmon/main/docs/images/banner.png" alt="3dprintmon" width="360"></a> | **[3dprintmon](https://github.com/drak42/3dprintmon)**<br>A tray icon that watches your Klipper printers live and tells you when a print finishes, fails, finishes its first layer or is almost done, with thumbnails, quiet hours and the printers you set up in BatchSlicer. Linux, macOS and Windows.<br>`pipx install 3dprintmon` |
| <a href="https://github.com/drak42/stljoiner"><img src="https://raw.githubusercontent.com/drak42/stljoiner/main/docs/images/banner.png" alt="stljoiner" width="360"></a> | **[stljoiner](https://github.com/drak42/stljoiner)**<br>Put split parts back together by matching the faces where they were cut, and save one watertight solid. Web interface and command line.<br>`pipx install stljoiner` |
| <a href="https://github.com/drak42/blendsvg"><img src="https://raw.githubusercontent.com/drak42/blendsvg/main/docs/images/hero.png" alt="BlendSVG" width="360"></a> | **[BlendSVG](https://github.com/drak42/blendsvg)**<br>Cut SVG artwork into a 3D model as flush colour inlays, wrapping it like a sticker, for multi-colour printing. A Blender add-on with a command line. |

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

#### Guides

Notes and settings from my own bench, written up to be useful to others:

- **[K2 Plus](https://github.com/drak42/k2-3d-printing)** and **[Ender-3 V3 SE](https://github.com/drak42/ender-3-v3-se-3d-printing)**: quality print settings, calibration (what works and what doesn't) and worthwhile modifications, for Creality Print and OrcaSlicer.
- **[Model painting](https://github.com/drak42/model-painting)**: preparing, priming, painting, weathering and sealing plastic kits, PLA and PETG prints and Lexan RC bodies.
- **[Hobbywing](https://github.com/drak42/hobbywing-guides)**: every setting of the Fusion Pro, Fusion Pro Elite, AXE R2 and WP 1080 crawler systems, with LED Program Box codes and trail and crawling recommendations.
- **[DumboRC DDF-350](https://github.com/drak42/dumborc-info)**: the radio's full menu, its receivers, and setting up a crawler with gyro, 4WS, winch and lights.
- **[Traxxas TQi](https://github.com/drak42/traxxas-tqi-info)**: the radio's menu tree and LED codes, its receivers, TSM, Traxxas Link and setting up bashers, trail trucks and crawlers.

Bug reports and ideas are welcome in each project's issues, and if one saves you a print, you can [buy me a coffee](https://buymeacoffee.com/drak42) ☕.
