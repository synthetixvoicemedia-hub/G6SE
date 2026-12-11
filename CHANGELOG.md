# Changelog

## Beta 0.5.0 (2026-12-10)

- New Characters screen (experimental): give Lucia or Jason the face, hair and body of another story character. 12 looks for Lucia and 20 for Jason, plus each one's default look to put back.
- Three of Lucia's looks (Mandy, Vicki, Valentina) are written the same way as community saves that players report working: look records, the outfit she wears, the render cache and the two outfit pointers. The rest write the look records only and are marked "Not tested".
- G6SE has not tested any look on a PS5 yet. Every change is checked before it is kept: only the planned records, cache and pointers may differ, and every other part of the save must be byte for byte the same.
- The looks and the write method come from Save Garage 1.57.0 (GPL-3.0), ported to JavaScript so the screen needs no extra download. Data in `looks.json`.
- Real people who appear in the game are not offered.
- My save opens with the drop box first; the backup note and the tested list sit under it.
- Characters and police cars are picked from cards. Police car cards show a picture of the model (from GTA Wiki by way of Save Garage; each is credited in `art/CREDITS.md`). Character cards have a picture slot waiting for testers' screenshots.
- Screens use plain `#name` addresses (old `#/name` links still open).
- A short note on every page load says G6SE is free and offers an optional tip. It closes with one tap and locks nothing.
- Character, car and outfit changes download together in one save. Undo all drops them together.

## Beta 0.4.1 (2026-12-09)

- Garage: if the engine doesn't download, it retries without the browser cache, then falls back to backup copies (Pyodide's official server, and the engine from jsDelivr). The error now names the step and file that failed, and the browser.

## Beta 0.4.0 (2026-12-09)

- New Garage screen (experimental): add police cars to your garages, replace a car with one, add a garage to park it in, or turn a car you own into a real police car. 46 police looks, 6 of them tested on PS5 by Save Garage's players.
- The Garage runs Save Garage 1.56.0's garage engine, unchanged, in the browser (Pyodide 314.0.8). Files and licences in `garage/`.
- Car and outfit changes download together in one save (`<name>_g6se.zip` when cars changed).
- Credits: the attribution Save Garage's licence asks for, in the footer and README.

## Beta 0.3.0 (2026-12-07)

- New look: dark sunset theme with a light mode button.
- Four screens instead of one long page: My save, Outfits, Builder and Collection. Phones get a bottom bar.
- Outfits are picture cards with search and clear "Tested on PS5" badges.
- A mannequin in the Builder shows which body areas your outfit covers.
- Put an outfit in a save slot straight from the Builder. A download bar stays in view while you have changes.
- Customizing a ready-made outfit keeps its in-game name.
- The code that reads and writes saves is unchanged.

## Beta 0.2.5 (2026-12-07)

- 21 new story-mission looks built from the game's own outfits (VCIA Takedown, The End of the Road, The Cartel Heist, Fresh Evidence, Maritime Disputes and more), tagged "Not tested".
- Lucia's Coming Home look from Chapter 1 in two versions, tested on PS5 by Save Garage.
- Jason's hospital gown (Discharge Time).
- New note on masks: wear the outfit from a car trunk to keep them on.

## Beta 0.2.4 (2026-12-05)

- 196 pieces are now added in the wear state the game itself uses for them (from Save Garage 1.51.0 data), so custom outfits are less likely to be hidden.
- New tag "Removed by the game on PS5" on untested pieces that a PS5 test dropped from the wardrobe.

## Beta 0.2.3 (2026-12-05)

- "Surprise me" button: opens a random outfit that is tested on PS5.
- Removed the 33 generic game-set outfits. Ready-made outfits are now mission looks, costumes and custom or modded builds only.
- New custom outfit for Lucia: Night Shift (hospital gown + night vision).
- Discord links in the header and footer.

## Beta 0.2.2 (2026-12-05)

- Fixed the look on older Safari and other older browsers (cards, borders and colours were missing).
- Compressed save zips now open in browsers without built-in unzip support.

## Beta 0.2.1 (2026-12-05)

- Proof tags on every piece and ready-made outfit: Tested on PS5, In player wardrobe, Guess, Not tested.
- Removed 38 generic store outfits from the ready-made list. Their pieces are still available.
- Added a note about game patch 1.003.000.
- Fixed credit links.
- Buy Me a Coffee button in the header on phone and PC.
- New warning for Jason's green vest `03fc7fc1`, and a note about Ultimate Edition clothes after the patch.
- Link-preview tags and a favicon.

## Beta 0.2.0

- Renamed to G6SE.
- Real in-game names and colours for 4,538 pieces.
- Outfit-name search across 3,982 game text names.
- Mascot with fox and cat heads; Operation Savage Glory fixed for Jason.
- NPC-only pieces removed (the game drops them).
