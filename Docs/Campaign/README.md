# Campaign 2D artwork

This is an **assets-only** addition. It changes no gameplay scripts, scenes, project settings or pre-existing artwork and does not require launching Unity to regenerate or inspect the images.

## Deliverables

- **21 enemy species / 84 PNG poses**: `Assets/Resources/Campaign/Enemies/<ID>/<Idle|Attack|Hurt|Defeat>/frame.png`.
- **5 region backgrounds + 1 world map**: `Assets/Resources/Campaign/Backgrounds/Map1.png` through `Map5.png`, and `WorldMap.png`.
- **4 reusable hero portraits**: `Assets/Resources/Campaign/Heroes/{Arion,Lyria,Kael,Raven}.png`.
- `assets-manifest.json`: complete per-file dimensions, SHA-256, alpha bounds, Resources paths, species descriptions, source provenance and counts.
- `contact-sheets/Enemies-01.png` through `Enemies-03.png`: all species and all four states.
- `contact-sheets/Environments.png`: every region and world map.
- `contact-sheets/Heroes.png`: all four reused character illustrations.

The exact NEW proposal is `PROPOSAL PEMOGRAMAN GAME_KELOMPOK 3_ 2025B_MATH WARRIORS .pdf` (note the space before `.pdf`). Its page 8 defines the regions below; the older Forest/Desert/Snow/Ocean/Dark Castle guidebook is not the campaign art specification.

| File | Exact proposal region | Art direction |
|---|---|---|
| Map1.png | Addition Kingdom | Verdant citadel, addition obelisks, gold and sage |
| Map2.png | Subtraction Desert | Sandstone temple, subtraction pillars, warm ochre |
| Map3.png | Multiplication Forest | Ancient grove, multiplying branches, red mushrooms |
| Map4.png | Division Ruins | Split marble arches, waterfall terraces, blue/teal |
| Map5.png | Chaos Valley | Fractured valley, void citadel, mauve/obsidian |

## Integration contract

An example lookup is:

```csharp
Resources.Load<Sprite>("Campaign/Enemies/Divisora/Attack/frame");
```

Enemy files are true transparent RGBA PNGs, 512 × 512, one full-body pose per file. Every species has a materially different attack/hurt/defeat posture rather than a sequence of detached sparkles. Designs face towards the player on screen-left; some creature faces are intentionally nearly frontal. Keep positive scale for their normal opponent orientation.

All four poses of a species share the same scale. Alpha bounds are tightly fitted onto a common canvas and bottom-aligned at pixel y=502. Sprite importer pivots are custom `(0.5, 0.02)`, approximately the baseline; do not apply a second automatic alpha-bound rescale or the defeated state can appear taller than the idle state. Preserve image aspect ratio. Enemy species are designed individually, so overall idle body height varies; adjust the display size per enemy role in gameplay if needed.

Backgrounds are opaque 1920 × 1080 PNGs. The broad central combat plane has intended actor contact around y=760. UI text, health bars and progression locks are deliberately not baked into backgrounds. The world map contains geographic region labels and route dots, not unlocked/completed gameplay states.

Portraits are transparent 512 × 640 full-body selection illustrations, not invented additional animation frames. Their exact original source paths and source hashes are in the manifest. Original source images and `.meta` files remain untouched.

All exported PNG `.meta` files use Sprite / Single, maxTextureSize 2048, alphaIsTransparency, no automatic slicing, no mipmaps and full-rect sprite meshes. New GUIDs are deterministic from project-relative paths; on regeneration, any existing target GUID is preserved. Folder metadata is created only if absent.

## Rebuild / verify

From the project root:

```sh
python3 Docs/Campaign/generate_campaign_art.py
python3 Docs/Campaign/validate_campaign_art.py
```

Requires Python 3, Pillow and numpy. The generator has no network dependencies. Full generation can take several minutes because it exports antialiased sprites and large PNGs. To revise poses without rerendering existing environments:

```sh
python3 Docs/Campaign/generate_campaign_art.py --sprites-only
```

The validator produced **PASS, 2,028 checks, 94 asset PNGs, 0 errors**. It verifies the exact 21 IDs and all four actions, actual PNG signatures, image dimensions, transparency, bottom alignment, distinct poses, GUID uniqueness, Sprite/Single importer text, file hashes, unmodified original hero sources, and raw working-canvas bleed so image fitting cannot conceal cut-off weapons. The machine-readable result is `qa-validation.json`.

## Provenance and verification boundaries

The enemies and environments are **original custom procedural 2D illustrations** drawn with Python/Pillow: no downloads, external stock assets or commissioned-art claims. Hero artwork is existing project selection-screen art, trimmed and re-exported, not redrawn.

All five review sheets were visually inspected. The first pass revealed rune badges detached from flattened slimes, overly similar calculator/golem silhouettes, and extended blade clipping; those were corrected, and the three updated enemy sheets were inspected again. See `visual-review.md`.

The vector/storybook art is consistent within this new set but visibly simpler/flatter than the original painted hero portraits. Each action is a single key pose, not a multi-frame animation clip. Unity import, runtime Resources loading, scene placement and animation playback were **not exercised by this assets-only task**; no Unity instance was launched.
