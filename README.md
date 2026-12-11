# G6SE · GTA 6 Save Editor

![G6SE](banner.jpg)

**G6SE** is a free, browser-based outfit, garage and character-look editor for GTA VI saves on PS5. Drop in a decrypted save, edit Jason's and Lucia's saved-outfit slots, add police cars to your garages, and download it back. Nothing is uploaded: the save is read and written in your browser.

**Use it now:** https://synthetixvoicemedia-hub.github.io/G6SE/

**Status:** Beta 0.6.0 · free to use · [☕ Support G6SE](https://buymeacoffee.com/g6se) · [💬 Discord](https://discord.gg/YCwBGYkCqS)

## What it does

- Edits the 10 saved-outfit slots each for Jason and Lucia.
- 84 ready-made outfits: mission looks, costumes and custom or modded builds, with a "Surprise me" button that picks a random tested one (Mascot with fox or cat head, Operation Savage Glory, Cartel Heist, Soldier, Diver and more).
- 6,300+ clothing pieces with the game's real names and colours.
- Lets you name an outfit with any of 3,982 in-game text names.
- Warns you about pieces known to hide an outfit.
- **Characters (new, experimental):** give Lucia or Jason the face, hair and body of another story character (about 90 looks for Lucia and 200 for Jason), and put their default look back. Not yet tested on a PS5 by G6SE.
- **Garage (experimental):** add police cars to your garages (46 police looks: police, sheriff, highway patrol, slicktops, ambulance and fire), replace a car with one, add a garage to park it in, or turn a car you own into a real police car. Runs Save Garage's own garage engine, unchanged, in your browser.

## How to use it

1. Back up your save first (PS Plus cloud or a copy on a PC).
2. Decrypt your GTA VI save with GarlicSaves.
3. Open G6SE and drop in the `.zip` GarlicSaves gives you.
4. Edit any slot in My save, or pick one from Outfits or the Builder, then download the updated `.zip`.
5. Encrypt and resign it with GarlicSaves, then send it back with GarlicTransfer.

## How sure are we? Proof tags

| Tag | Meaning |
| --- | --- |
| ✓ Tested on PS5 | Seen working in the game |
| In player wardrobe | In the character's own item list in the game data; should work |
| Guess | Built from a game file name; may not work (hidden unless Advanced mode is on) |
| Not tested | A ready-made outfit nobody has confirmed in game yet |

Things worth knowing:

- One rejected piece hides the whole outfit.
- NPC-only pieces are dropped by the game, so they are not listed.
- Masks can fall off on save and load. Wearing the outfit from the car trunk keeps them.
- Game patch 1.003.000 changed how temporary clothing is handled. Some players report saved outfits vanishing after it. Tests here were done before that patch.

## Run it yourself

G6SE is a static page. Serve this folder with any web server, for example:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`. It also works on GitHub Pages as-is (Settings → Pages → deploy from the `main` branch, root folder).

## Credits

- Wardrobe catalogue, ready-made outfits and PS5 findings: [Save Garage](https://github.com/NotHGM/save-garage) (GPL-3.0) by NotHGM and contributors (outfit research by marczukmichal, outfits shared by slaysohard).
- Outfit research: [Neon Tide](https://github.com/NeonTideVI/neon-tide) (GPL-3.0).
- Names: [GTA 6 hash database](https://github.com/NotHGM/gta6-hash-database) (MIT).
- Wardrobe structure notes: [SixNG](https://github.com/holdmysocks/SixNG).
- "Player can wear" checks: [GTA VI Explorer](https://six.mics.dev) by Mic Scripts.

## Licence

G6SE uses data from GPL-3.0 projects, so it is shared under the [GNU GPL-3.0](LICENSE).

## Disclaimer

Made by AnonP42. A fan-made tool, not affiliated with or endorsed by Rockstar Games, Take-Two Interactive or Sony. Grand Theft Auto is a trademark of Take-Two Interactive. This repository contains no game files. Use at your own risk and always keep a backup of your save.

## Garage

The Garage screen runs [Save Garage](https://github.com/NotHGM/save-garage)'s garage engine (`garage.py` and the modules it needs) unchanged, inside the browser with [Pyodide](https://pyodide.org) (Python compiled to WebAssembly). Opening it downloads about 15 MB once. Every change goes through the engine's own `apply()`, which checks its result before returning it; G6SE then re-reads the save and keeps your outfit changes on top, so cars and outfits download together in one save. The 0.7.0 test build bundles Save Garage 1.58.0 and adds filters, one-tap add, plates, markings, roof light bars and remove.

- **Tested on PS5:** tested by Save Garage's players, not by G6SE.
- **Not tested / Experimental:** the engine offers them, nobody has confirmed them in game. Experimental ones are hidden until you tick "Show experimental".
- **Real police car** (police spec): the siren works, but it may not refuel or take mods.

The engine files, Pyodide and their licences are in [`garage/`](garage/README.md).

## Characters

The Characters screen changes the look stored for Lucia or Jason in the save: the look records, the outfit the character wears, a render-cache entry for each drawn piece and the two outfit pointers. The character model is never changed. The looks (`looks.json`), the render-cache entries (`lookcache.json`) and the write method come from [Save Garage](https://github.com/NotHGM/save-garage) 1.58.0 (`engine/charlooks.py`, `charlooksdata.py`, `charlooksworn.py`, `charlooksnpc.py`, `charlookscache.py`), ported to JavaScript in `index.html`; this part of G6SE is a modified version of that code, not Save Garage's own. Real people who appear in the game are left out.

- **Matches a working save:** written the same way as a community save that players report working. Not tested by G6SE.
- **Not tested:** built from the game's data and written the same fuller way. Nobody has confirmed these on a console.

## Pictures

The vehicle pictures in `art/vehicles` show GTA VI, (c) Rockstar Games / Take-Two Interactive. They are not covered by the GPL. They come from GTA Wiki by way of Save Garage; `art/CREDITS.md` links each one to its file page and names its uploader.

Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage)

G6SE is not Save Garage. It is a separate tool that includes Save Garage's engine unchanged; it is not the official Save Garage app and is not made, checked or supported by NotHGM. Save Garage's police car research credits [Neon Tide](https://github.com/NeonTideVI/neon-tide).
