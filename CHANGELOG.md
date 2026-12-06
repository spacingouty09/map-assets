# Changelog

Versions follow [CONTRIBUTING.md § 5](CONTRIBUTING.md#5-release-maintainers-after-merge): while 0.x, a minor bump means websites must adapt; a patch is data or content only.

## v0.4.1 (2026-12-06)

Bukit Jalil grows into a full spot: more places, two more building zones, towers for the condos by Pavilion Bukit Jalil, and the Putrajaya Line at its east edge. Same API and JSON shape (new values and optional rules only), so websites need not change code.

- **Spot `bukit-jalil`:** study square grown from 3.6 km to 5.5 km (centre 3.056 N, 101.682 E) so APU, all of MRANTI Park (ex-Technology Park Malaysia) and the places the owner picked at the edges fit; re-pulled from Overpass (OSM data as of 2026-11-27). 45 anchors (was 6): the sports venues, the National Sports Council and Institute, Bukit Jalil City, the park and golf club, MRANTI Park and the companies in it (Astro, MIMOS, IRIS, Novozymes, the Enterprise and Incubator blocks), the IMU and APU campuses, malls, hotels, schools, the hospital, police and fire stations. The golf courses are green areas. Five building zones: `pavilion`, `sports`, `city`, and new `mranti` and `campus`. The Putrajaya Line (`py`) and its stations PY28 and PY31 are inside the square; `meta.railLengthsM` gains `py`.
- **The Park towers:** The Park Sky Residence and The Park 2 were single OSM outlines; they are now drawn as a podium plus four and two towers (building parts with ids `way/<id>#<tower>`), with tower heights cited (CTBUH; Malton via StarProperty) and positions flagged as estimates.
- **Pipeline:** rules.json `estimatedParts` (split a multi-tower outline into a podium and estimated tower rectangles), zone rule `within` (colour the blocks inside OSM areas such as a campus or a business park), `leisure=golf_course` counts as green, and the Overpass query adds named `amenity=university|college|school` and `leisure=stadium|sports_centre` areas. Other spots were not re-pulled; their data is unchanged.

## v0.4.0 (2026-11-24)

The street map and rail of the whole Klang Valley, with a coarse backdrop out to the horizon, for full-screen backgrounds. Additive (a new region, an optional loader argument, optional meta and data fields, a new model method), but it widens the public API, so it is a minor version; websites need not change code.

- **Region (new):** `greater-kl`: Klang / Port Klang to Genting Highlands, Rawang to KLIA and Sepang (2.65–3.46 N, 101.36–101.86 E, about 56 × 90 km; the south edge sits below KLIA so the whole airport is inside), with 11 rail lines and 198 stations across the box (the kuala-lumpur ten plus the Shah Alam Line; ETS and the KLIA Aerotrain left out, Skypark Link suspended). Drawn in the `kuala-lumpur` frame, so it lines up with that region's rail and spots with no offset. Split in two: `loadRegionBasemap('greater-kl')` (inner box, Petaling Jaya to Ampang, full detail: 3.9 MB, 1.1 MB brotli) and `loadRegionBasemap('greater-kl', 'outer')` (the rest, thinned: 2.9 MB, 0.8 MB brotli).
- **Backdrop (new):** `loadRegionBasemap('greater-kl', 'backdrop')`, a coarse map about 150 km around the box (1.30–4.81 N, 100.01–103.21 E): land from the OSM coastline (the rest is sea), forest and green areas over 2 km², built-up areas over 0.5 km², lakes and reservoirs over 0.5 km², motorways and trunk roads; 0.5 MB, 0.2 MB gzip. Inside the box only the land is kept. The extract has no Indonesian data, so Sumatra's coast is drawn as sea. `RegionModel.setBackdrop(b)` / `clearBackdrop()` lay it under the street map in its colours. The backdrop also carries `rail` (KTM Komuter lines 1 and 2 and the ETS past the box, cut exactly where the region's own lines end, drawn by `setBackdrop` and following `setMode` focus) and `exits` (`BackdropExit`: lines that run on far past the map, with a path from KL Sentral to the terminus and the ordered stations past the box: north to Padang Besar plus the Thai stops from a cited source, south via Gemas to JB Sentral and Woodlands Train Checkpoint, Singapore, and the Komuter ends). `pipeline/import-pbf-exits.mjs` imports the main-line track and stations south of Gemas, where OSM has no route relation for the service.
- **API:** `loadRegionBasemap(id, part?: BasemapPart)` (`'inner' | 'outer' | 'backdrop'`); `RegionBasemap.meta` gains optional `frame`, `part`, `box` (the file's box in its frame, m) and `thinned`; `RegionBasemap` gains optional `land` and `urban` (the backdrop only).
- **Pipeline:** region.json `frame` (draw in another region's frame) and `tiles` (Overpass tile grid for a wide box); rules.json `basemap.inner` / `basemap.outer` (split and thin); `pipeline/import-pbf.mjs` builds a region's raw street map from an OSM extract file with osmium-tool when the box is too big for the public Overpass servers (greater-kl: Geofabrik malaysia-singapore-brunei, OSM data as of 2026-11-23); `pipeline/import-pbf-rail.mjs` does the same for the rail; `pipeline/import-pbf-backdrop.mjs` and rules.json `backdrop` build the backdrop (`region:process` writes `data/basemap-backdrop.json`, land assembled from the coastline). `kuala-lumpur` output is byte-identical.

## v0.3.0 (2026-11-23)

A new spot, KLIA, and airfield surfaces. Additive, but `Palette` and the `lines.json` shape gain a field, so this is a minor version (websites need not change code; a website with its own palette can add `aeroway` colours).

- **Spot (new):** `klia`, Kuala Lumpur International Airport: 11.2 km × 11.2 km around the whole aerodrome (all three runways), Mitsui Outlet Park KLIA Sepang and the Sepang International Circuit (Overpass, 2026-11-23).
- **Data:** `lines.aeroways` (only in areas that have them): OSM `aeroway=runway|taxiway|apron` and `highway=raceway`, as centre lines with a width (OSM `width`, else 45 / 23 / 15 m) or as area rings (aprons). New type `Aeroway`.
- **Palette:** optional `aeroway: { runway, taxiway, apron, raceway }`; without it they take the road colours. `LIGHT_PALETTE` and `DARK_PALETTE` include it.
- **Model:** draws aprons, taxiways, runways and race tracks flat between the green and the roads. Study areas wider than 2.4 km get a polygon offset per flat layer and a larger ground plane (no flicker when zoomed out); the city spots are unchanged.
- **Pipeline:** the Overpass query adds aeroways and raceways. Other spots were not re-pulled, so they have no `aeroways` and their data is unchanged.

## v0.2.4 (2026-11-23)

Regions (Kuala Lumpur with every spot on its rail network), places of worship and attractions, and fresh OpenStreetMap data for three spots. Everything is added: no export, `SceneMode`, `Palette` or JSON shape changes, so websites need not adapt.

- **Regions (new):** `regions/<id>/` with `loadRegion(id)` and `RegionModel` (both exported from `@map-assets`; `@map-assets/region` holds the data loaders and journeys alone). `kuala-lumpur`: 10 rail lines (KTM 1 / 2, Ampang, Sri Petaling, Kelana Jaya, KLIA Ekspres / Transit, Monorail, Kajang, Putrajaya), 114 stations, 4 walking changes, motorways, rivers and the Federal Territory boundary, cut from one Overpass pull of the Klang Valley (kept in `regions/klang-valley/raw/` for a later Klang Valley region). Lines that share a track are drawn side by side; the spots are small tiles of their buildings at their real place.
- **Journeys:** `findJourney(region, from, to)` (fewest stops, a change costs 4 stops plus 1 per 100 m walked) and `findJourneys(…)`, every sensible way best first (per set of up to 3 lines; same ride on two lines is one option; options far worse than the best are left out).
- **Street map:** `loadRegionBasemap(id)` and `RegionModel.setBasemap()`: streets (residential and up), water and green areas and 281 place names (towns, suburbs, quarters, neighbourhoods, Chinese names where OSM has them), drawn flat under the network; thinner streets fade out as the view zooms out (`setScale`). While it is laid the spot tiles lose their plain plate, so the streets, river and green run on under their buildings.
- **Pipeline:** `region:fetch` / `region:process`; the street-map pull comes in tiles across Overpass mirrors, resumes after a failure and gives up on a request only after 90 s without data. `data:check` covers the regions.

- **Data:** `facilities.worship` (every OSM `amenity=place_of_worship`, with `religion`, `denomination` and `subtype`) and `facilities.attractions` (named OSM museums, galleries, aquariums, zoos, theme parks, attractions, theatres, cinemas, arts, exhibition and convention centres, libraries, malls and department stores, with a `kind`). Each place says where it is: `own` (a building of its own), `indoor` (an OSM point mapped indoors or on a level other than 0) and `host` (the smallest building outline it stands in, named by the smallest named one; for indoor points with no outline, the nearest named outline within 80 m), so a website can label the ones in the open and list the ones inside other buildings. New types `PlacePos`, `PlaceHost`, `AttractionKind`.
- **Model:** `MapModel.facilityAt` also holds the places of worship and attractions (no markers), so a website can fly to them.
- **Pipeline:** the Overpass query adds places of worship and attractions (`;`-separated tags such as `aquarium;attraction` count). `data:fetch` now skips a mirror whose OSM data is more than 7 days old (one mirror was serving July data) and logs the data's date. Optional rule `placeHosts` (with cited `placeHostNotes`) sets a place's host building when the outlines get it wrong.
- **Re-pulled (2026-10-29):** KLCC, Mid Valley and KL Sentral. KLCC and KL Sentral keep the same buildings, routes and figures; Mid Valley's previous pull predated the facilities query, so it gains the facilities that pull lacked (4 more hotels, 16 car-park entrances, 10 bus stops, 4 station entrances) and four roads; three outlines move slightly, and buildings, routes and figures are unchanged. Bukit Jalil was not re-pulled, so it lists only the places mapped as buildings.
- **Anchors (points outside the square, for direction labels):** KLCC: Pavilion KL, The Intermark, Saloma Link. Mid Valley: Bangsar South, Angkasapuri. KL Sentral: the Old KL Railway Station, the Royal Museum, KL Bird Park, the Royal Malaysia Police Museum and Sri Kandaswamy Kovil.
- **Rules:** KLCC `placeHosts`: Aquaria KLCC is beneath the KL Convention Centre (aquariaklcc.com, fetched 2026-10-29).

## v0.2.3 (2026-10-29)

A model option; the API is unchanged (one new optional rule) and every spot's data files are byte-for-byte the same as v0.2.2.

- **Model: sculpted sections (KLCC):** `rules.model.shapes` draws a building (by OSM name) with a sculpted section instead of one block: roof and underside profiles along its long axis, facade ribbons that sweep with the roofline, and an optional roof oculus. KLCC lists Plaza Ombak KLCC: the wave crest at the north end, the roof sweeping down to about 20 m at the south end, the southern half cantilevered about 12 m over the Stargazing Plaza, eight facade ribbons and the oval roof opening. Read off photos and KPF's concept sketches; illustrative, under the cited 30 m. Other buildings and spots draw as before.

## v0.2.2 (2026-10-29)

A new spot and two optional pipeline rules; the API is unchanged and existing spots' data files are byte-for-byte the same as v0.2.1.

- **New spot: KL Sentral** (`kl-sentral`): a 1.2 km square round Stesen Sentral (KA01 / KJ15) with MR1, MR2 and Muzium Negara MRT (KG15). Ten landmark groups: Stesen Sentral, NU Sentral, Hilton & Le Méridien, the office core, St. Regis & The Sentral Residences, Lot J, the south-west lots, Muzium Negara, the temples and churches of Brickfields, and the monorail depot. Also eight walks from the station; point anchors outside the square (Planetarium Negara, the Islamic Arts Museum, Masjid Negara, Perdana Botanical Gardens; Bangsar, Pasar Seni and Kuala Lumpur stations) for direction labels at its edge; cited heights for 5 buildings and a cited `facts.json`. The Kajang Line is drawn in the `py` slot (`rules.railLines`).
- **Pipeline (optional rules, no effect on existing spots):** zone rules take `ids` (OSM ids, for blocks unnamed in OSM; an outline also brings the building:parts drawn in its place), and cited heights take `osmIds` in place of `osmName` (with a `label` for the log).

## v0.2.1 (2026-10-13)

A new spot and a base-map option; the API is unchanged and existing spots' data files are byte-for-byte the same as v0.2.0.

- **Model: park paths (KLCC):** `rules.model.parkPaths` names green areas (by OSM name) whose ground-level paths are part of the base map, drawn in every view like the roads (faint in the underground view). KLCC lists KLCC Park, so its walkways and jogging track (94 OSM ways, about 6.9 km) show in every chapter. Mid Valley lists none and draws as before.
- **New spot: Bukit Jalil Sports City** (`bukit-jalil`): Pavilion Bukit Jalil, the National Sports Complex (TM Stadium Nasional, Unifi Arena, the aquatic centre, hockey and squash venues), Bukit Jalil City and Bukit Jalil Recreational Park, around SP17 Bukit Jalil, SP19 Awan Besar and SP20 Muhibbah on the Sri Petaling Line (4). Cited heights for 7 buildings (3 of them planned towers under construction) and a cited `facts.json`.
- **Pipeline (optional rules, no effect on existing spots):** `rules.railLines` (spot-specific line-name patterns, tried before the built-in list), `point` anchors (`{ lat, lon }`), and `near` zone rules (building types within a radius of a point). Duplicate zone ids in `rules.zones` are counted once.

## v0.2.0 (2026-10-12)

**Breaking:** map-assets now holds several spots, so websites load one with `loadArea(id)` instead of importing the data directly. Mid Valley's existing data files are byte-for-byte the same as v0.1.3 (it gains a `facilities.json`), and the model draws it pixel for pixel the same way.

- **Spots:** each spot lives in `areas/<id>/` (`area.json`, `rules.json`, `raw/`, `sources/`, `data/`, `height-sources.md`). Mid Valley moved to `areas/klec-midvalley/` with its history. `sources/climate.json` stays shared.
- **New spot: KLCC** (`klcc`): the Petronas Twin Towers, Suria KLCC, KLCC Park, the KL Convention Centre and Ombak KLCC, around KLCC LRT (KJ10) and Persiaran KLCC MRT (PY21). Cited heights for 10 buildings and a cited `facts.json` (opening dates, park area).
- **API:** `listAreas(kind?)` reads the generated spot index (`areas/index.json`); `loadArea(id)` returns an `Area` (data, `station()`, `findPlace()`, `stationDistance()`, `stats`, `facilities`, `facts`), one lazily loaded chunk per spot. `new MapModel(area, opts)` replaces `new MapModel(opts)`. `groundSamples(area)` / `routeSampleSets(area)` take the area. The module-level data exports (`buildings`, `routes`, `meta`, `stats`, `station()`, `ZONES`…) are gone (use the `Area`; `area.zones` replaces `ZONES`); the old `Area` polygon type is now `Polygon`.
- **Pipeline:** spot-specific rules (zones, precincts, landmarks and podiums, route anchors and pairs, KTM relations, rail lines to measure, model hints) moved from code into each spot's `rules.json`. `npm run data:fetch -- <id>`, `npm run data:process [-- <id>]`; `data:check` covers every spot and the generated loaders. New optional inputs: `sources/facts.json`, `sources/overrides.json`.
- **Data:** `facilities.json` per spot (hotels and serviced apartments, car parks and their entrances by type, bus stops with routes, station entrances). Rail lines gain `py` (MRT Putrajaya) and `mr` (KL Monorail).
- **Model:** an underground view (`SceneMode.underground`): tunnels at a schematic depth (4.5 m per OSM layer step) under a see-through ground, section walls, underground stations and trains in the tunnels. Facility markers (`SceneMode.facilities`, `facilityFocus`, `MapModel.facilityAt`). `ModePatch` for partial `setMode()` calls. Mid Valley-only drawing (Skypark, KTM stops, the KJ17 deck, the KL Eco City outline) now comes from its rules.
- **Transit:** Putrajaya Line (12, #FACA05) and KL Monorail (8, #7DBA00) colours and numbers.
- **Repo:** `.github/CODEOWNERS` (each spot's owner reviews it); README, AGENTS.md and CONTRIBUTING.md cover spots, with an "Add a spot" recipe.

Upgrading a website: point the submodule at v0.2.0, load the spot with `loadArea('klec-midvalley')` before building the scene, pass the `Area` to `MapModel` and read data from it (see README "Use it in a website").

## v0.1.3 (2026-10-12)

Docs only; data, API and model are unchanged from v0.1.2.

- Contributors without write access: the fork route with `gh repo fork` in CONTRIBUTING.md § 4, and in AGENTS.md "First-time setup".
- Release steps use annotated tags, and the how-to commands use `vX.Y.Z` in place of a fixed version, so they don't go stale.

## v0.1.2 (2026-10-12)

Docs only; data, API and model are unchanged from v0.1.1.

- The repo is now **public**: no invite or token is needed to clone it or to fetch it as a submodule in CI. Contributors without write access open pull requests from a fork. The code has no licence yet (public to read, all rights reserved); the map data stays under the ODbL.
- README "Quick start with an AI agent": copy-paste setup prompts for any agent (website + map, or map only), and an AGENTS.md "First-time setup" section they hand over to.

## v0.1.1 (2026-10-12)

Tooling only; data, API and model are unchanged from v0.1.0.

- `npm run data:check` (`pipeline/check-data.mjs`) now checks that `data/` is exactly what the pipeline makes from the current `raw/` + `sources/`. Before, it compared with the last commit, so it failed right after a legitimate `data:process`, before you could commit.

## v0.1.0 (2026-10-12)

First release, split out of [noowxela/klec-midvalley-infographic](https://github.com/noowxela/klec-midvalley-infographic) at `f26ec5c` (history kept for the moved files).

- **Data:** `data/` (was `src/data/`) unchanged, regenerated by `pipeline/process-osm.mjs` (was `scripts/`), which now resolves paths from the repo root, so it runs from any directory.
- **Sources:** `sources/height-sources.json` and `sources/climate.json` (were `scripts/height-sources.json` and `src/data/climate.json`).
- **Model:** `MapModel`, the DOM-free part of the infographic's `World` (buildings, ground layers, rail and trains, footways, routes, landmarks, sun light, shade test). It gets colours from a `Palette` (`LIGHT_PALETTE`, `DARK_PALETTE`) instead of CSS variables, and time and motion flags from `update()`.
- **New:** `src/transit.ts` (line colours and numbers, `publicCode()`), `climate` export, `examples/basic`, CI check.
- **Removed:** `fmt()` (UI formatting now lives in each website).
