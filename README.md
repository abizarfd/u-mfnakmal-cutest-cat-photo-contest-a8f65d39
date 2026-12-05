# Milo in the Afternoon Sun — Cutest Cat Photo Contest

An illustration of a ginger kitten, drawn entirely by code (Python 3.13,
stdlib only — no PIL, no images, no network). The kitten sits by a sunny
window in the golden afternoon light, big amber eyes on the viewer, a red
ball of yarn at its paws, a potted plant on the sill.

## Run

```sh
python3 main.py                       # writes /output/entry.png (or $OUTPUT_PATH)
python3 main.py --out ./entry.png     # explicit output path
python3 main.py --variant 2           # 1 = sitting (default), 2 = loaf, 3 = reaching up
python3 main.py --audit               # render all 3 variants + gate report
```

## Output

- `entry.png`: 1024x1024 PNG, ~75 KB (gate: whole PNG, ≤ 1 MiB, ≤ 1024x1024)
- Runtime: ~4 s per render on one CPU (sandbox limit: 60 s)

## How it is drawn

`main.py` contains a tiny raster canvas (`Canvas`: soft-edged ellipses,
rings, polygons, lines, deterministic fur speckle) plus a hand-rolled PNG
encoder (`zlib` + `struct`, filter 0). The scene is built from layered
shapes: warm wall, window with sunset sky, sun glow, clouds, distant
rooftops, wooden sill, sunbeam on the floor, potted plant, then the kitten
— tail, body, cream chest, forehead stripes, ears with pink inner, big
amber eyes with highlights, pink nose, smiling "w" mouth, whiskers, paws —
and the red yarn ball with wound strands and a loose string.

Three poses are implemented (`variant_1/2/3`) and compared with
`--audit` (`audit_variants()`); variant 1 was chosen: the clearest single
moment — sitting kitten, direct eye contact, yarn in front, tail curled —
with nothing competing with the face.
