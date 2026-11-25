### Hi, I'm Chris 👋

RC crawlers, 3D printing, and the tools I build to spend less time between a model and a finished print. Everything here is free and open source.

| | |
|---|---|
| <a href="https://github.com/drak42/batch_slicer"><img src="https://raw.githubusercontent.com/drak42/batch_slicer/main/docs/images/banner.png" alt="BatchSlicer" width="360"></a> | **[BatchSlicer](https://github.com/drak42/batch_slicer)**<br>Slice whole folders of models with your own OrcaSlicer, Bambu Studio or Creality Print presets: kits on plates, multi-colour matched to the filaments in a Creality CFS, a watch folder with a web page, and sending to Klipper or OctoPrint.<br>`pipx install batchslicer` |
| <a href="https://github.com/drak42/stljoiner"><img src="https://raw.githubusercontent.com/drak42/stljoiner/main/docs/images/banner.png" alt="stljoiner" width="360"></a> | **[stljoiner](https://github.com/drak42/stljoiner)**<br>Put split parts back together by matching the faces where they were cut, and save one watertight solid. Web interface and command line.<br>`pipx install stljoiner` |
| <a href="https://github.com/drak42/blendsvg"><img src="https://raw.githubusercontent.com/drak42/blendsvg/main/docs/images/hero.png" alt="BlendSVG" width="360"></a> | **[BlendSVG](https://github.com/drak42/blendsvg)**<br>Cut SVG artwork into a 3D model as flush colour inlays, wrapping it like a sticker, for multi-colour printing. A Blender add-on with a command line. |

#### How they fit together

```
 a model in pieces        your own artwork             the printer
        │                       │                           ▲
   stljoiner  ─────────►   BlendSVG   ─────────►   BatchSlicer
 rejoin split parts      flush colour inlays     slice with your presets,
 into one solid          from an SVG, as a       match the CFS, send to
 (or separate parts      multi-part 3MF          Klipper or OctoPrint,
  for multi-colour)                              watch folder, web page
```

Each works on its own; use the steps you need. Bug reports and ideas are welcome in each project's issues, and if one saves you a print, you can [buy me a coffee](https://buymeacoffee.com/drak42) ☕.
