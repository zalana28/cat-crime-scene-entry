# Cat Crime Scene — Wordless Comedy

[![make.fun bounty](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae.svg?utm_source=github&utm_medium=readme&utm_campaign=cat-crime-scene-entry)](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae?utm_source=github&utm_medium=readme&utm_campaign=cat-crime-scene-entry)
[![rank](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae/zalana28/cat-crime-scene-entry/rank.svg?utm_source=github&utm_medium=readme&utm_campaign=cat-crime-scene-entry)](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae?utm_source=github&utm_medium=readme&utm_campaign=cat-crime-scene-entry)
[![reward](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae/zalana28/cat-crime-scene-entry/reward.svg?utm_source=github&utm_medium=readme&utm_campaign=cat-crime-scene-entry)](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae?utm_source=github&utm_medium=readme&utm_campaign=cat-crime-scene-entry)

Entry for the make.fun bounty [Cat Crime Scene — Wordless Comedy](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae?utm_source=github&utm_medium=readme&utm_campaign=cat-crime-scene-entry).

One square, completely wordless picture: a garden crime scene.
An orange tabby sits tall with chest out and chin up, wide innocent eyes
glancing anywhere but at the evidence — an overturned terracotta
flowerpot, spilled soil, a drooping flower, and a trail of paw prints in
the dirt leading straight back to the cat. Plain caution tape, blank
evidence markers, a cone and a magnifying glass complete the scene.
No text or lettering anywhere.

## How to run

Python 3, standard library only — no dependencies.

```sh
python3 main.py
```

Writes a 1024×1024 PNG to `/output/entry.png`, plus a best-effort copy
beside the script as `./entry.png` (guarded, so a read-only repo
directory is fine). The picture is rasterized from scratch at 2×
supersampling by a small painter in `main.py` (scanline ellipses and
polygons, Catmull-Rom strokes, parametric hearts and leaves) and encoded
as PNG with `zlib`. Output is deterministic: byte-identical on every run.

## License

MIT — see [LICENSE](LICENSE).
