# APSIS

**A Star Citizen companion in a single HTML file: 3D galaxy and system maps, quantum routes, blueprint sources, mining, ships and crafting.**

![APSIS](preview.png)

*This is an unofficial Star Citizen fan site, not affiliated with the Cloud Imperium group of companies. All content on this site not authored by its host or users are property of their respective owners.*

**Live:** https://gnmrclss.github.io/APSIS/

Or download `index.html` and open it. No server and no account. Everything works offline except the ship photos, which load from the Star Citizen Wiki.

> **Patch 5.0:** the game files for 5.0 are not public yet. APSIS 2.0 runs on `4.10.3-LIVE.13165946`. Weapon damage, shields, new ships and Nyx I will change when the 5.0 data is out.

## What's in it

| | |
|---|---|
| **90** star systems | positions, factions, planets and 135 jump tunnels from the official ARK starmap |
| **225** ships from up to 6 sides | real in-space shots, cut out live by your browser |
| **3** playable systems in 3D | Stanton, Pyro and Nyx at their real coordinates |
| **295** ships and vehicles | hardpoints, stats, in-game price and where to buy |
| **1,619** blueprints | recipe, effect of material quality, and the contracts that give them |
| **412** contracts | the ones that reward blueprints, with faction and required rank |
| **39** materials | signature, instability, resistance, price, location |

## Sections

- **Map.** Bright links are the jumps you can make from where you are; the rest stays in the background. Pick a material and see where it is, with travel time from where you are. Plan a quantum route in one system or across jump points. Switch to the galaxy to plan jumps between systems.
- **Operations.** A crafting list that adds up materials and suggests the fewest stops, a blueprint hunt that ranks contracts by what you're missing, refinery and crafting timers with alerts, crew pay, and backup.
- **Cockpit scanner** (`Alt+S`, or open `#scanner`). Type an RS signature on the numpad and read the ore from across the room. On Chrome and Edge it can float over the game.
- **Voice commands** (`Alt+V`). Say or type "where is Quantainium", "take me to Levski", "timer 20 minutes" or an RS value. Speech recognition depends on the browser; typing always works.
- **Ships.** The real ship, cut out of its photo and floating on a projection table. Drag to change side, switch to hologram, click a weapon to swap it. 67 more ships use the official photo.
- **Compare.** Up to four real ships from the side, all at the same scale.
- **Mining, Crafting, Cities.** Everything from 1.0, on newer data.

### Official 3D ship models

Download the [official Fan Kit](https://robertsspaceindustries.com/en/fankit) and accept its terms. In APSIS open any ship, choose **Modelli 3D** (**3D models** in English) and load the zip as it is. Its 14 models cover 50 ships: 14 exact matches and 36 variants with the same size in the game files, labelled as such.

The models are not in this repo. They stay in each visitor's browser, and nothing is uploaded. Single GLB, OBJ, STL and CTM files work too.

## Where the data comes from

| Layer | Source |
|---|---|
| Ships, components, recipes, quality effects, contracts, positions, amenities | Game files, `4.10.3-LIVE.13165946`, via StarCitizenWiki/scunpacked-data |
| Quantum travel times | Calculated from drive speed and acceleration. They match the reference times in the game data within half a second on 63 drives. Detours around planets, alignment and jump transit are not included |
| Galaxy | Official ARK starmap, via api.star-citizen.wiki |
| Material and ship prices | UEX, 22 Dec 2026 |
| Component prices | UEX, 3 Aug 2026 |
| Marketplace listings | UEX, 1 Aug 2026. A snapshot, with bait listings |
| Abundance per location | SCMINER, patch 4.9 |
| Refining methods | Star Citizen Wiki |
| Ship photos | © Cloud Imperium, loaded from starcitizen.tools |
| Planet surfaces, nebulae and dials | Drawn for APSIS |

3D by [three.js](https://threejs.org) (MIT). Type: Saira and Sofia Sans (OFL).

---

## Hosting your own copy

Everything is static. Put index.html in a repo, turn on GitHub Pages and it's served as-is.

---

## Translation

Ten languages: Italian (source), English, German, French, Spanish, Portuguese, Russian, Chinese, Japanese, Polish.

Translation happens **after** rendering, in the DOM, via a MutationObserver per section. The modules keep emitting Italian and the text gets swapped — which meant no rewrite of hundreds of concatenated strings across three independently-built tools.

Three things make it work beyond a flat dictionary:

- **Segment translation.** Labels like `Ship weapons · G1 · 3 ingredients · 28 min` are assembled piece by piece; the combinations run into the thousands. Each segment is translated on its own and the string reassembled.
- **39 dynamic patterns** for anything with a number in it, since plurals differ per language.
- **Normalisation** of source line breaks and typographic apostrophes, both of which silently broke exact matches.

In-game terms the community uses in English stay in English: hardpoint, blueprint, loadout, quantum drive, SCU, aUEC, RS.

---

## Contributing

Corrections to the data are the most useful thing — especially abundance figures, shop inventories, and anything that shifts between patches. Feature ideas welcome too. Open an issue or a PR.

---

## License

MIT. APSIS is an unofficial tool, not affiliated with Cloud Imperium Games. Star Citizen® is a trademark of Cloud Imperium Rights LLC.

*gnmrclss*

## Trademarks

This site is not endorsed by or affiliated with the Cloud Imperium or Roberts Space Industries group of companies. All game content and materials are copyright Cloud Imperium Rights LLC and Cloud Imperium Rights Ltd.. Star Citizen®, Squadron 42®, Roberts Space Industries®, and Cloud Imperium® are registered trademarks of Cloud Imperium Rights LLC. All rights reserved.
