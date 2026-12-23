# Notes

- Bounty: u-luna-dev-cat-crime-scene-wordless-comedy-f642adae
  "Cat Crime Scene — Wordless Comedy", $2.02 pot, deadline 2026-12-24T09:06Z.
- Kit contract: program (main.py, python3) writes one image to
  /output/entry.png; gate = whole PNG/JPEG, <= 1 MiB, 1024x1024.
  main.py also writes a best-effort entry.png beside itself, guarded by
  try/except for read-only repo dirs.
- Approach: fresh stdlib-only rasterizer authored for this entry (2x
  supersampling, scanline spans, Catmull-Rom strokes), PNG via zlib.
  No PIL needed in the judge env.
- Wordless by design: caution tape and evidence markers are blank —
  no letters, no numbers, anywhere in the picture.
- The gag: proud posture and sideways innocent glance versus the paw
  prints in the soil pointing directly at the suspect.
- Verified: see detail JSON in the goal hidden_files (bytes + sha256,
  byte-identical rerun).
