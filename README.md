# PSI · Cottrell Family Preserve in 3D · AGIKS treatment map

**PSI** (Point-cloud Structure & Inventory) is PPLT-AGIKS's 3D model of current land cover, built from airborne lidar. This one covers the Westerly Land Trust's Cottrell Family Preserve on Christian Hill Road in Westerly, Rhode Island (21.85 acres, two assessor lots), with the invasive treatment map from the 17 December 2026 site walk laid over it. Every tree 5 m and taller stands as its own 3D crown; you can colour the ground by a modeled invasive understory, the shrub layer, sunlight under the canopy in summer and in spring, aerial photos, land cover and tree measurements.

Produced by PPLT AGIKS, Pocasset Pokanoket Land Trust, for the Westerly Land Trust, December 2026. **The treatment plan is a draft** for the Westerly Land Trust's review before any work is contracted.

## Using the model

**Top bar**

- **Property:** flies to the preserve and opens its card (area, light, tree counts, tallest tree, treatment totals, land cover).
- **Colour by:**
  - *Invasives & light:* modeled invasive understory; shrub layer (leaf-off lidar, any species); sunlight under the canopy in summer (modeled leaves); sunlight before leaf-out in spring.
  - *Aerial photos:* summer photo (USDA NAIP, July 2023); leaf-off photo (RIGIS, March 2026); ground relief (hillshade).
  - *Trees & land cover:* land cover; height above ground; leaf type; tree condition; height growth 2011–2022.
- **Canopy:** *3D crowns* (draped with the photo in the photo and light modes), *Points* (the raw lidar canopy), or *Off*, which leaves the returns below 5 m and 5 m trunk stubs so the understory shows. Until you set it by hand it follows the mode: off for the understory and light modes, crowns for the rest.
- **Treatment map:** lays the four treatment areas (outlined) and their severity patches (Low, Moderate, High, Severe) over any colour mode. The crowns above a patch take its colour too.

**Toolbar under the view**

- **Point size**, **Vertical ×** (1–3× exaggeration), **Show** (hide returns above 10, 5, 2 or 1 m, or show the ground only), **Full detail on zoom** (loads every 2022 return in 64 m tiles near the camera), **Edge shading** (darkens depth breaks so banks and the stream channel stand out), **Parcel lines**, **Tallest 25** (highlights the 25 tallest trees), **Reset view**.

**Clicking**

- **A tree:** its height (m and ft), treetop elevation, ground at its base, crown diameter, area, base height and hull volume, leaf type, condition, height growth since 2011, summer greenness, the summer and spring light under its crown, the treatment area and patch below it, and the modeled understory class there. *Isolate this tree* shows the tree's own lidar returns alone, shaded by height; *Copy location* copies its treetop latitude and longitude.
- **Any other spot:** the treatment area and patch there, the modeled understory class, summer and spring light at 2 m, the shrub layer, and the land cover.

**Side panel**

- **Scene:** area, light at the shrub layer, canopy change since 2011, how many returns are shown.
- **Invasives:** mapped infestation by treatment area, the modeled understory classes with how they tested, and how dense the shrub layer is in each light class.
- **Treatment plan:** a card for each area with where it runs, the species and how much of each (● scattered, ●● patchy, ●●● dense), the mapped infestation, the method, water and other notes, and a *Fly to* button; then the methods by species and what is not in this job.
- **Sunlight under the canopy**, **Legend**, **Trees** (the tallest 25, each a button), **Land cover**, and **Sources and limits**.

**URL parameters**, for linking to a view:

| Parameter | Values | Effect |
|---|---|---|
| `area` | `CF-1`, `CF-2`, `CF-3`, `CF-4` | Flies to that treatment area with the treatment map on |
| `mode` | `und`, `shr`, `sun`, `spr`, `naip`, `photo`, `relief`, `lc`, `hag`, `leaf`, `cond`, `gr` | Colour mode (default `shr`, the shrub layer) |
| `canopy` | `crowns`, `points`, `off` | How the canopy shows |
| `treat` | `0` | Opens with the treatment map off |
| `property` | `cottrell` | Flies to the preserve and opens its card |

For example, `?area=CF-3&mode=photo` opens on the gate thicket over the March 2026 leaf-off photo.

To run it yourself, serve the folder over HTTP (it loads its data with `fetch`): `python3 -m http.server 8000`, then open http://localhost:8000.

## What the data says

**A closing, wet, deciduous forest.**
- 21.85 acres (8.84 ha): 7.53 ha deciduous trees, 0.49 ha shrub and vine thicket, 0.32 ha grass (the small field), 0.23 ha evergreen trees, 0.17 ha bare ground and trail, 0.08 ha water and 0.02 ha dead or dying trees (0.5 m land cover).
- 2,182 trees 5 m and taller have their tops on the preserve. The tallest is 29.7 m (97 ft) and the median is 22.1 m. 1,803 are deciduous, 55 evergreen and 323 mixed or uncertain by leaf type. 1,935 look healthy, 68 stressed or declining and 10 dead or dying; 169 crowns are too small to judge.
- The canopy has been closing. On ground the 2011 lidar covers (8.7 ha), canopy 5 m and taller went from 77% in 2011 to 93% in 2022, and woody cover 2 m and taller from 82% to 96%. The canopy rose by 2 m or more on 5.35 ha and dropped by as much on 0.61 ha, and no crown 5 m or taller present in 2011 is gone.
- About half the preserve is wet. RIDEM maps about 4.8 ha as forested wetland and 0.5 ha as riverine open water, against 3.4 ha of upland; NRCS maps 4.8 ha of hydric soils, mostly Rippowam and Walpole. The Pawcatuck River runs along the north and northeast line, and a small stream runs north through the preserve from the south line.

**Light and the shrub layer.**
- In full leaf, the top of the shrub layer (2 m up) gets a median 4.9% of open-sky light (mean 7.7%) and about 0.3 hours of direct sun a day, against 14.2 hours in the open. 49% of the preserve is in shade (2–5%) and 41% in partial shade (5–15%). This is modeled, since no leaf-on lidar covers the preserve.
- Before leaf-out, from early April to early May, the median is 36%. Shrubs that leaf out before the canopy, burning bush and barberry among them, get that spring light.
- Under the canopy, the shrub layer is densest in deep shade (19% of near-ground returns) and thins to 12% in part sun, so here it doesn't follow the light. The deep-shade thicket is likely the wetland's native shrubs, such as the spicebush the field notes describe downstream; the lidar can't tell species apart.

**Invasives sit at the edges and along the stream.**
- The walk mapped 20,550 ft² of infestation in 23 patches across four treatment areas, 1,644 ft² of it high or severe. Almost all of the high and severe ground (1,400 ft²) is the tangle between the field and the gate.
- The four areas are the field edge, the gate thicket, the east line (next to a neighbouring lot the notes call severely infested) and the stream corridor: open edges and a seed source next door, with the stream carrying the rest.
- The modeled invasive understory puts 0.88 ha in its high class, 0.58 ha of it without a mapped patch. About three-quarters of that unmapped ground is in the southeast quarter, around the field, the gate, the east line and the stream: the first places to walk next.

## The treatment plan (draft, 18 December 2026)

| Area | Where | Size | Mapped infestation | Program species | Notes |
|---|---|---|---|---|---|
| CF-1 North of the field | North of the small field, from the blue trail east to the property line | 14,054 ft² (0.32 ac) | 7,375 ft² | Burning bush (patchy), Japanese barberry (scattered) | Within 100 ft of the river and the mapped forested wetland: water rule |
| CF-2 East line, gate to southeast corner | A 10 m strip inside the east line, gate to the southeast corner | 6,828 ft² (0.16 ac) | 5,057 ft² | Burning bush (patchy) | Water rule applied to be safe (standing water, hydric soils). Continues onto the neighbouring lot: not in this job |
| CF-3 Gate thicket | Between the field and the gate | 5,132 ft² (0.12 ac) | 3,819 ft², 1,400 high or severe | Burning bush (dense), Oriental bittersweet (patchy), Japanese barberry (scattered) | Hydric soils under most of it: keep ruts and drag paths out. Multiflora rose cut back only to reach targets |
| CF-4 Stream corridor | 10 m each side of the stream, south line to where spicebush takes over | 26,491 ft² (0.61 ac) | 4,299 ft², 244 high or severe | Burning bush (patchy), Japanese barberry (patchy) | Water rule. Stop where spicebush takes over; leave the spicebush and mountain laurel |

The job: 52,505 ft² (1.21 acres), cut-stump from late summer to early spring. Burning bush and barberry: cut-stump the large plants with a dauber, pull seedlings and small plants by hand or with a weed wrench. Bittersweet: cut the vines low, treat the stumps, leave the cut vines hanging. Near water (CF-1, CF-2, CF-4): RIDEM Freshwater Wetlands rules apply; only herbicide labeled for use near water. Cut-stump assumes the Westerly Land Trust allows herbicide; if it chooses hand removal only, every method is mechanical. Crews work around the stone walls and move no stones.

Not in this job: the neighbouring lot east of the line (it needs that owner's written OK); autumn olive, mugwort and multiflora rose beyond cutting for access, which are outside the program's seven species; the narrow strip between the two lots, which neither lot covers on the assessor map (confirm ownership first); and the native spicebush, mountain laurel and forested wetland downstream of CF-4.

## How it was made

- **Lidar:** USGS 3DEP Rhode Island statewide QL1, 29 March 2022 (leaf-off), for the model; USGS Northeast (ARRA-LFTNE), spring 2011 (leaf-off), for change. Ground and canopy models at 0.5 m.
- **Trees:** marker-controlled watershed on the 0.5 m canopy model from treetops 5 m and up, with a search window that grows with tree height. Crowns traced in 12 directions per slice, in 3–8 slices from the crown base up. Height is the treetop above the ground under it.
- **Leaf type and condition:** how much of the leaf-off lidar each crown stops, with leaf-off greenness (March 2026 photo, April 2011 colour-infrared); condition from summer NAIP greenness against crowns of the same leaf type and height. Remote-sensing classes, not species.
- **Sunlight:** 1 m voxels of lidar returns with light interception from MacArthur–Horn gap fractions; rays traced toward the sun every half hour on three days a season and from 84 directions of an overcast sky, combined as 55% direct and 45% diffuse. Spring uses the bare 2022 canopy. Summer adds modeled leaves to the leaf-off crowns (leaf area index 4.5 in deciduous crowns, half that in mixed crowns, 2 in growth 2–5 m tall).
- **Shrub layer:** the share of the 2022 leaf-off returns below 2 m that sit 0.5–2 m above the ground, on 1 m cells smoothed over about 4 m.
- **Treatment map:** the Westerly Land Trust's field notes and 28 phone photos from the 17 December 2026 walk. Photos with a location fix within 17 m were placed where taken, three weaker fixes by their time between good fixes, and two were left out. With no GPS tracks or patch corners, every edge is approximate: each photo covers the ground it faces, out to 15–21 m, and each area runs to the limits the notes give. Severity weighs photo density (60%), the lidar shrub layer at eye height (25%) and the number of program species (15%). The photos and their positions are not published.
- **Modeled invasive understory:** gradient-boosted trees on 34 inputs at 2 m (the photos, the lidar canopy and shrub layer, the modeled light), trained on the mapped patches against the rest of the preserve and tested on whole 50 m blocks held out of training. The top 10% of the preserve held 37% of the mapped infestation and the top 30% held 70% (AUC 0.78). Classes: high (the top 10%), elevated (the next 20%), low (the rest).
- **Other sources:** RIGIS orthophotography (March 2026 leaf-off, 3 in; November 2025; December 2024; April 2025; July 2019; April 2011 colour-infrared); USDA NAIP, 11 July 2023. Lot lines: Town of Westerly tax parcels, plat/lots 8-8 and 8-6 (assessor lines, not a survey). Hydrology: RIDEM 1:5,000 streams and freshwater wetlands, NWI (2014), NRCS hydric soils (2025). Coordinates EPSG:6348 (NAD83(2011) / UTM 19N); elevations NAVD88.

## Limits

- Every treatment edge is approximate, and the photos cover the stream only near the line between the two lots; the upstream corridor rests on the field notes alone.
- The modeled understory is weak: it learned from one walk whose patches follow the walked route, and only 6 of the held-out blocks hold any patches. Read it as a pointer to where to look, not a survey.
- Summer light is modeled without leaf-on lidar, and neither season is checked against light meters: read the percentages as estimates and the pattern as the result.
- Trees are found automatically: touching crowns can merge, one crown can split, and understory trees under taller canopy are not counted. Nothing here identifies species.

## License

© 2026 Pocasset Pokanoket Land Trust. All rights reserved: see `LICENSE`. The source lidar and imagery remain available from their providers.
