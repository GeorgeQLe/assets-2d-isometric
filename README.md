# assets-2d-isometric

2D isometric game assets (tiles, buildings, props, characters)

## Stats

- **Total assets**: 1457
- **License**: CC0-1.0 (all Kenney assets are public domain)
- **Source**: [kenney.nl](https://kenney.nl)

## Source Packs

| Pack | Assets | License | Link |
|------|--------|---------|------|
| Kenney Isometric Blocks | 145 | CC0-1.0 | [Link](https://kenney.nl/assets/isometric-blocks) |
| Kenney Isometric Miniature Dungeon | 747 | CC0-1.0 | [Link](https://kenney.nl/assets/isometric-miniature-dungeon) |
| Kenney Isometric Miniature Library | 291 | CC0-1.0 | [Link](https://kenney.nl/assets/isometric-miniature-library) |
| Kenney Isometric Tiles Buildings | 132 | CC0-1.0 | [Link](https://kenney.nl/assets/isometric-tiles-buildings) |
| Kenney Isometric Tiles City | 142 | CC0-1.0 | [Link](https://kenney.nl/assets/isometric-tiles-city) |

## Structure

```
assets-2d-isometric/
├── assets/kenney/    # Organized by source pack
├── previews/         # Pack preview images
├── LICENSES/         # License files per pack
├── manifest.json     # Machine-readable asset index (1457 entries)
├── tags.json         # Genre, theme, style tags
└── README.md
```

## Usage

Browse `manifest.json` for the full asset index. Each entry includes:

```json
{
  "id": "kenney-<pack>/<asset-name>",
  "name": "Human Readable Name",
  "path": "assets/kenney/<pack>/...",
  "source": "Kenney <Pack Name>",
  "sourceUrl": "https://kenney.nl/assets/<pack>",
  "license": "CC0-1.0",
  "tags": [...],
  "fileType": "png|ogg|obj|..."
}
```

## License

All assets are **CC0-1.0** (Creative Commons Zero) — public domain, free for any use including commercial, no attribution required. See `LICENSES/` for original license files from each pack.
