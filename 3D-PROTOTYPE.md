# G6SE 3D Wardrobe — compatibility prototype

This is an isolated, read-only proof of concept. It does not change `index.html`, the save engine, or any save file.

## What it tests
- Loads the Save Garage `save-garage-web3d/1` manifest from `https://savegarage.dev/assets3d/manifest.json`.
- Loads Lucia/Jason base GLB files and the web-tier garment GLBs listed in that manifest.
- Uses Three.js 0.170.0 and the meshoptimizer decoder for the manifest's meshopt-compressed GLB files.
- Maps garment skin bones to the character skeleton by bone name where names match.
- Lets you rotate/zoom, switch character, search the G6SE catalogue, and preview/remove garments by slot.

## Run it
From the extracted `G6SE-main` folder, start a local web server:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000/3d-wardrobe-prototype.html`.

Do not open it as a `file://` URL; browsers block the local catalogue fetch in that mode.

## Known limitations — not production-ready
This first pass is a compatibility spike, not a finished wardrobe:
- It does not implement Save Garage's full `viewer3d.js` rendering pipeline.
- It does not yet apply garment hide masks, exact game stance/body-shape poses, hair-strand rendering, HD tiers, garment fade/cache management, or all special rig grafting rules.
- It previews one garment per manifest slot and does not write anything to a save.
- Some clothing models may not align correctly until the full bone-parent/rest-pose compatibility logic and hide masks are implemented.
- The remote manifest/model host may change or deny third-party use. Do not publish this feature as part of G6SE until the Save Garage maintainer has confirmed permission for third-party asset requests. No game-derived model files are bundled or redistributed here.

## Sources and notices
The manifest format and model-host behaviour are documented in Save Garage's API documentation:
https://github.com/NotHGM/save-garage/blob/main/docs/API.md

Save Garage's 3D viewer source is GPL-3.0 with additional terms in its `NOTICE`; this prototype does not copy that viewer source. G6SE already credits and includes Save Garage engine components in its existing `garage/README.md`.

Save Garage's hosted models are game-derived assets. Their public availability and CORS headers do not, by themselves, establish permission to mirror or redistribute them. This prototype only requests them from the existing host at runtime.

Three.js 0.170.0 is loaded from jsDelivr under its MIT licence. Meshoptimizer's decoder is loaded from jsDelivr under its MIT licence.
