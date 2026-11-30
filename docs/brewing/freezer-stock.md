# Freezer Stock — Roasted Bean Inventory (brewing-agent lookup table)

> **AGENT LOOKUP TABLE — structured for the brewing process, not for human reading.** This is the
> precursor inventory for the brewing workflow: PURCHASED roasted coffees that have been degassed,
> whole-bean-Agtron-read, dosed into 15g vials, and frozen — but not yet brewed. The brewing entry
> surfaces (`.claude/skills/brew/SKILL.md`, `docs/prompts/start-brew.md`) consult this at brew time.
>
> **How to use at brew time (PURCHASED coffees only — self-roasted pulls the roasted-bean state
> from the DB via get_green_bean + get_bean_pipeline instead):**
> 1. Match by **roaster + coffee name** — the `##` heading (`<Roaster> — <Coffee>`) is the lookup
>    key. Match on substrings; tolerate word-order / punctuation drift.
> 2. On a **HIT**, seed the Coffee Brief from the record. The load-bearing pull is the **whole-bean
>    Agtron** — USE IT as the roasted-bean color; do NOT ask the operator to re-measure. Also pull
>    the spec URL, process, variety, elevation, rest window, and notes.
> 3. On a **MISS**, proceed normally (fetch the Coffee URL / ask the operator). This doc is a
>    brew-session convenience cache, NOT the source of truth — the brew row still carries the
>    authoritative data, and a miss is expected (see Maintenance).
>
> **Per-entry field shape** (consistent across every entry):
> `## <Roaster> — <Coffee>` · **Country** · **Region/Farm** · **Producer** · **Variety** ·
> **Process** · **Elevation** · **Agtron** · **Status** · **URL** · **Notes**.
>
> **Agtron field semantics** (the load-bearing field):
> - `NN.N (color descriptor)` — whole-bean Agtron taken at dose-out. Authoritative; use directly.
> - `pending` (paired with **Status:** `Resting`) — purchased + resting, not yet dosed; Agtron not
>   measured yet. Ask the operator if a color reading is needed.
> - `(reading lost — not saved)` / similar — measured but not captured; treat as unknown.
>
> **Status:** `Frozen` = dosed into 15g vials + frozen (Agtron taken) · `Resting` = purchased,
> resting out of the freezer, not yet dosed (Agtron pending).
>
> **Maintenance:** complete going forward (every newly-frozen coffee is added at pack-time, via
> the [`freezer-stock` skill](.claude/skills/freezer-stock/SKILL.md) - "add a roasted bag to my
> freezer") but intentionally NOT backfilled - older freezer coffees may be absent. A miss is
> normal.
>
> **"Landed, not frozen" convention (2026-07-17, RP6 audit item P6T3-AI-1):** a just-arrived bag
> destined for a named use (a research-track protocol doc, a planned brew arc) SHOULD be entered
> at arrival with **Status:** `Resting` + **Agtron:** `pending`, not deferred to pack-time -
> otherwise the bag has no inventory surface and a protocol doc naming it can't be verified
> (Phase 2b's kickoff false-alarmed on exactly this). Bags with no named use may still wait for
> pack-time as before.

> **Location marker (office lane, 2026-09-01):** entries physically at the OFFICE freezer carry an
> optional `**Location:** Office (<n> vials as of <date>)` field on the Agtron/Status line; no
> Location field = home freezer (the default). Vial counts are PRESUMPTIVE scoping hints only —
> the office freezer is shared-space volatile and the physical count + per-vial weigh at Step 0 is
> the real mitigation ([office-lane.md § Inventory reality](docs/skills/research-coordinator/cluster/office-lane.md)).
> Update counts opportunistically; never trust them. Office-frozen bags may carry **Agtron:**
> `pending (frozen unmeasured — no CM-200 at office)` — Frozen but unreadable until vials travel
> home; treat as unknown at brew time.
>
> **Office stock index (presumptive, as of 2026-09-01 — operator's written physical list, 15g doses each; optimized brew linked where one exists):**
> - Moonwake — Finca Anaya Sergio Aranda Gomez Cinnamon Sugarcane Tabi — 11+, as of 2026-10-07 (1 vial used in the office brew) · [brew](https://www.latentcoffee.com/brews/bc003865-eb58-4d88-a356-47cf16276e06)
> - Moonwake — La Dinastia Wilder Lazo Lemongrass Yellow Honey Gesha — 0, as of 2026-10-20 (RP10 T2 consumed all 8) (optimized brew locked 2026-09-24, [brew 23b48be7](https://www.latentcoffee.com/brews/23b48be7-064b-4e47-9440-029e105b0cb3); RP9 Track 3 control)
> - Picolot — S201 Overture: Tower (Elida Estate Torre Gesha Natural DRD) — 12 (added 2026-09-11, net new, no brews)
> - Picolot — S203 Agricola Geisha 36-hr CF Ox Natural — 50 g remaining, as of 2026-11-30 (RP10 T3 close; operator to confirm vial state) · [brew](https://www.latentcoffee.com/brews/87689687-90d8-41cd-8f82-7f802e1075f0) · reserved as RP10 research control
> - MAME — La Palma y El Tucán Geisha Natural (Brian Quan Comp Expression) — 4 (added 2026-09-11, net new, no brews)
> - MAME — Janson Lot 1035 Geisha Anaerobic (Brian Quan Comp Expression) — 4 (added 2026-09-11, net new, no brews)
> - MAME — Abu Lot 3345 Geisha Natural (Brian Quan Comp Expression) — 4 (added 2026-09-11, net new, no brews)
> - MAME — Auromar Lot 3 Geisha Washed (Brian Quan Comp Expression) — 4 (added 2026-09-11, net new, no brews)
> - MAME — Mi Finquita Geisha Natural Wine Globe (Brian Quan Comp Expression) — 4 (added 2026-09-11, net new, no brews)
> - Moonwake — Tabaco Pata Juanito Navarro Washed SL9 — 1, as of 2026-10-05 (operator physical count) · [brew](https://www.latentcoffee.com/brews/10c46241-00d0-40fb-8c7e-54fb32e4f97e) — RP9 Track 2 control
> - Moonwake — Project One Light Blue Iris (Yeast Anaerobic Honey Catimor) — 6 · [brew](https://www.latentcoffee.com/brews/f404e3b0-3d43-4da0-8e29-38c9ddad4494) — RP9 Track 1 will consume
> - Hydrangea — Guadalupe Hill Auction Lot Washed Sidra — 5 · [brew](https://www.latentcoffee.com/brews/f466bfe1-35d9-4fde-801e-5d0578d0d483)
> - Moonwake — Ngoma Station J.M.V. Usekanabagoyi Washed (Rwanda) — 4 · [brew](https://www.latentcoffee.com/brews/80512a64-70fe-49d6-afbf-fe55d1940a50)
> - Moonwake — Zarza Bella Vista Advanced Natural Gesha — 3 · [brew](https://www.latentcoffee.com/brews/e560bc72-088e-4179-a782-41f9e5c1d1d1)
> - Moonwake — El Pilón Ilde Burbano Anaerobic Washed Pink Bourbon — 3 · [brew](https://www.latentcoffee.com/brews/8cc88312-3bee-453f-8965-e98d957f8c5e)
> - Moonwake — El Placer Sebastian Ramirez CM White Honey + Yeast Gesha — 3 · [brew](https://www.latentcoffee.com/brews/99ce6fa9-3681-41de-9307-98a0b7a0fee4)
> - Picolot — Lovely Vuelta (Simba's Comp Edition, Elida Washed DRD Gesha) — 3 · [brew](https://www.latentcoffee.com/brews/b3bef612-e486-4a69-92dc-a4683da77b07)
> - Picolot — The Forbidden: Garrido Mokkita Cold Room (#21) — 3 · [brew](https://www.latentcoffee.com/brews/7ad09c9b-35c3-4635-88eb-248bb38b42bc)
> - Picolot — Blue Butterfly: Kotowa Silvia Marina Geisha Natural (#27) — 3 · no optimized brew on record (operator couldn't locate one; none found in DB either — first brew open call)
> - Colibri — Finca La Reserva Gesha (Anaerobic Honey) — 3 · [brew](https://www.latentcoffee.com/brews/0b708859-a9af-4b57-a13a-5ea6c3afabf4)
> - Picolot — Emerald PL#015: Garrido Mokka Natural — 2 · [brew](https://www.latentcoffee.com/brews/ffc37dab-dce5-4246-bd82-d8d517a1f31a)
> - Moonwake — Blooms Abel Dominguez Washed Catuai — 2 · [brew](https://www.latentcoffee.com/brews/fd2f0a72-83e9-4d6f-ad9c-4aca75287a98)
> - Coffee with Dongze — Enzyflow Honey 映雪 YinXue (Hachi × Yunnan × Terroir Maximus) — 1 · [brew](https://www.latentcoffee.com/brews/2729194b-14be-4c70-bd22-50716fd98ad0)
> - TM Coffee — Brazil Anaerobic Natural Gesha (Daterra) — 1 · [brew](https://www.latentcoffee.com/brews/9abeb327-6eef-42bf-980d-8a243e9ceb26)
> - Moonwake — La Laja James Fernández Mosto Thermal Shock Natural Pink Bourbon — 2 × 227 g bags (454 g, ~30 doses), resting until 2026-12-08 (roasted 2026-11-10) / not yet dosed (added 2026-11-16, net new, no brews)
>
> Consumed (off the list 2026-09-01): El Oasis + Project One Peach — fully consumed in prior research (RP8). Not every office coffee has a full entry below (the doc is deliberately not backfilled) — the index is the office-complete surface; entries carry the marker where they exist.

**Total coffees:** 138

---

## Hydrangea Coffee Roasters — Gesha Natural DRD El Burro Lot 15

**Country:** Panama · **Region/Farm:** Chiriquí, El Burro (Lamastus Family Estates), 1550-1800 m · **Producer:** Lamastus family · **Variety:** Gesha · **Process:** Natural DRD (darkroom-dried ~30 d) · **Elevation:** 1550-1800 m · **Agtron:** pending · **Status:** Resting · **URL:** — · **Notes:** Roasted 2026-06-28. RP6 Phase 2b water-verification coffee (19 brews, ~285 g of 456 g used; water.md § 6 row 3 - primary straight MgCl₂ @ GH 44 / KH 0, variant 4:1 MgCl₂:CaSO₄). Mango/violet/strawberries; markedly better at day-19 rest than day-12. First entry under the "landed, not frozen" convention.

## Moonwake Coffee Roasters — Sebastian Ramirez El Placer — CM White Honey + Yeast Gesha (Brian Quan Collab)
**Country:** Colombia · **Region/Farm:** Quindío / El Placer · **Producer:** Sebastian Ramirez
**Variety:** Gesha · **Process:** CM White Honey + Yeast Inoculated · **Elevation:** 1800 m
**Agtron:** 85.1 (Very light color) · **Status:** Frozen (15g doses) · **Location:** Office (3 vials as of 2026-09-01)
**URL:** https://moonwakecoffeeroasters.com/products/sebastian-ramirez-el-placer-cm-white-honey-yeast-gesha-colombia-brian-quan-collab
**Notes:** Collab with Picolot & Newbery St. Roast rest: 4–6 wks.

## Datura Coffee — HiU Los Lajones Bambu Geisha Natural
**Country:** Panama · **Region/Farm:** Boquete, Chiriqui / Los Lajones Estate · **Producer:** Graciano Cruz (HiU Coffee Farms)
**Variety:** Geisha · **Process:** Natural · **Elevation:** 1870–2100 m
**Agtron:** 76.4 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://daturacoffee.com/products/hiu-los-lajones-bambu-geisha-natural
**Notes:** Bambu section of Los Lajones. Top BOP lots historically.

## Hydrangea Coffee Roasters — Sudan Rume — Natural — La Isabela
**Country:** Costa Rica · **Region/Farm:** West Valley / La Isabela · **Producer:** Max Salazar
**Variety:** Sudan Rume · **Process:** Natural · **Elevation:** 1550–1700 m
**Agtron:** 81.7 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://hydrangea.coffee/products/sudan-rume-natural-la-isabela
**Notes:** Tastes like strawberry, grape candy, baking spices. Sold out / archived.

## Purus Roastery — Viet Nam Zanya DW — Arabica Double Washed
**Country:** Vietnam · **Region/Farm:** Langbiang, Lac Duong, Lam Dong · **Producer:** Zanya Coffee / Smallholders
**Variety:** Mixed Arabica · **Process:** Double Washed · **Elevation:** 1500–1650 m
**Agtron:** 72.7 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://www.instagram.com/p/DUWvcwBkbeO/
**Notes:** Extra light roast. Flavors peak 3–12 wks post-roast. Notes: lime, tamarind, pu-erh tea. Roast date on bag: 20/11/25.

## Substance Café — Panama Mi Finquita Geisha Washed
**Country:** Panama · **Region/Farm:** Los Pozos, Tierras Altas, Chiriqui / Mi Finquita · **Producer:** Ratibor & Tessie Hartmann
**Variety:** Geisha · **Process:** Washed · **Elevation:** 1650–2000 m
**Agtron:** 86.7 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://www.substancecafe.com/product/panama-mi-finquita-geisha-washed/
**Notes:** First crop from Hartmanns for Substance; direct import. Crop 2025.

## Substance Café — Ethiopia Burtukaana Goro Bedesa
**Country:** Ethiopia · **Region/Farm:** Hambela Wamena, Guji / Goro Bedessa Washing Station · **Producer:** Wete Ambela Coffee Export PLC
**Variety:** Heirloom landrace · **Process:** Natural · **Elevation:** 2370 m
**Agtron:** 90.4 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://www.substancecafe.com/product/ethiopia-burtukaana-goro-bedesa/
**Notes:** 400–600 smallholder farms. Imported via Nordic Approach. Crop 2025.

## Hydrangea Coffee Roasters — Sudan Rume — Natural — Henry Bonilla, Noscoffee
**Country:** Colombia · **Region/Farm:** El Pital, Huila / Finca La Florida · **Producer:** Henry Bonilla (via NOSCOFFEES)
**Variety:** Sudan Rume · **Process:** Natural (72hr oxidation + 24hr sealed fermentation) · **Elevation:** 1850 m
**Agtron:** 83.2 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://hydrangea.coffee/products/sudan-rume-natural-henry-bonilla
**Notes:** 72hr oxidation + 24hr sealed-can fermentation. 20-day dry.

## Hydrangea Coffee Roasters — Costa Rica Volcan Azul SL28
**Country:** Costa Rica · **Region/Farm:** West Valley / Volcan Azul · **Producer:** Alejo Castro
**Variety:** SL28 · **Process:** Anaerobic Natural · **Elevation:** 1500 m
**Agtron:** 85.7 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://hydrangea.coffee/products/costa-rica-volcan-azul-sl28
**Notes:** Mulled red wine, date, floral. 200+ yr family tradition. Award-winning. Sold out / archived.

## Picolot — Picolot #10: Aguacatillo 2100 — Elida Estate Washed DRD PA2404
**Country:** Panama · **Region/Farm:** Barú Volcano National Park / Elida Estate (Aguacatillo section) · **Producer:** Lamastus Family
**Variety:** Gesha · **Process:** Washed (DRD PA2404) · **Elevation:** 2100 m
**Agtron:** 87.7 (Very light) · **Status:** Frozen (15g doses)
**URL:** https://picolot.shop/products/picolot-10-aguacatillo-2100
**Notes:** One of highest growing areas on Elida. 8-hectare native forest plot.

## Substance Café — Panama Finca Deborah Illumination 2025
**Country:** Panama · **Region/Farm:** Chiriqui, Volcán / Finca Deborah · **Producer:** Jamison Savage
**Variety:** Geisha · **Process:** CM Washed (Carbonic Maceration + pulped honey drying) · **Elevation:** 2000 m
**Agtron:** 83.2 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://www.substancecafe.com/product/panama-finca-deborah-illumination-2025/
**Notes:** Extended CM in CO2-infused tanks. BRIX 21–24. Reposo rest. Crop 2025.

## Hydrangea Coffee Roasters — Gesha Natural — El Velo — Hacienda La Esmeralda
**Country:** Panama · **Region/Farm:** El Velo, Boquete, Chiriqui / Hacienda La Esmeralda · **Producer:** Peterson Family
**Variety:** Gesha · **Process:** Natural · **Elevation:** 1650–1900 m
**Agtron:** 79.9 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://hydrangea.coffee/products/gesha-natural-el-velo-hacienda-la-esmeralda
**Notes:** 50-hectare El Velo farm. Planted 2012. Multiple exotic accessions.

## Flower Child Coffee — Ernedis Rodriguez — Sidra
**Country:** Colombia · **Region/Farm:** Gigante, Huila / El Paraiso · **Producer:** Ernedis Rodriguez
**Variety:** Sidra (Bourbon Sidra / Ethiopian Landrace) · **Process:** Washed (84hr dry ferment, greenhouse dried 18–25 days) · **Elevation:** 1840 m
**Agtron:** 68.1 (Medium light color) · **Status:** Frozen (15g doses)
**URL:** https://flowerchildcoffee.com/products/ernedis-rodriguez-1
**Notes:** Crop Aug 2025. Notes: plum, white nectarine, lychee, violet. Evaluate cool.

## Moonwake Coffee Roasters — Alo Hatessa Mini Station — Anaerobic Natural Landrace — Ethiopia
**Country:** Ethiopia · **Region/Farm:** Alo Village, Sidama Bensa / Hatessa Mini Station · **Producer:** Tamiru Tadesse (Alo Coffee)
**Variety:** 74158 landrace · **Process:** Anaerobic Natural · **Elevation:** 2350–2550 m
**Agtron:** 83.7 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://moonwakecoffeeroasters.com/products/alo-hatessa-mini-station-anaerobic-natural-landrace-ethiopia
**Notes:** Tamiru Tadesse — 2021 Ethiopia Cup of Excellence #1. Rest 3–4 wks.

## Shoebox Coffee — Kenya Ngomano Washed
**Country:** Kenya · **Region/Farm:** Machakos County / Ngomano Coffee Factory · **Producer:** Smallholder cooperative
**Variety:** SL28, SL34, Batian, Ruiru 11 · **Process:** Washed · **Elevation:** 1700–1800 m
**Agtron:** 78.4 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://shoebox.coffee/products/kenya-ngomano-washed
**Notes:** Ngomano Farmers' Cooperative. 48hr fermentation, raised-bed dry.

## Shoebox Coffee — Burundi Ninga Hill
**Country:** Burundi · **Region/Farm:** Muramvya Province / Ninga Washing Station · **Producer:** Smallholders (Long Miles Coffee Project)
**Variety:** Red Bourbon / Mibirizi field blend · **Process:** Washed · **Elevation:** 1800–2000 m
**Agtron:** 73.5 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://shoebox.coffee/products/burundi-ninga-hill
**Notes:** Long Miles Coffee Project. Remote hill, own borehole water. Single ferment.

## Shoebox Coffee — Burundi Mutana Hill Washed
**Country:** Burundi · **Region/Farm:** Kayanza / Heza Washing Station (Mutana Hill) · **Producer:** Smallholders (Long Miles Coffee Project)
**Variety:** Red Bourbon / Mibirizi field blend · **Process:** Washed · **Elevation:** 1800–2000 m
**Agtron:** 71.1 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://shoebox.coffee/products/burundi-mutana-hill-washed
**Notes:** Long Miles Coffee Project. Double fermentation (12hr dry + 24hr wet).

## Shoebox Coffee — Burundi Munyinya Hill Washed
**Country:** Burundi · **Region/Farm:** Muramvya Province / Bukeye Washing Station (Munyinya Hill) · **Producer:** Smallholders (Long Miles Coffee Project)
**Variety:** Red Bourbon / Mibirizi field blend · **Process:** Washed · **Elevation:** 1760–1960 m
**Agtron:** 73.2 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://shoebox.coffee/products/burundi-munyinya-hill-washed
**Notes:** Bukeye station. Coffee Scout agronomist programme. Strict ripeness.

## Substance Café — Panama Finca Sophia Lot 129 — Natural Geisha
**Country:** Panama · **Region/Farm:** Chiriqui, Volcán / Finca Sophia (Colibrí area) · **Producer:** Willem Boot / Kelly Hartmann
**Variety:** Geisha · **Process:** Natural · **Elevation:** 2026 m
**Agtron:** 82.7 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://www.substancecafe.com/product/panama-finca-sophia-lot-129/
**Notes:** Colibrí area mid-harvest. Crop 2025. One of highest farms in Panama.

## Archers Coffee — Ethiopia — Elto Elora Station River Flow Washed CF10
**Country:** Ethiopia · **Region/Farm:** Arbegona & Bona Village, Sidama Bensa / Elora Washing Station · **Producer:** Eliyas Dukamo & Atiklit Dejene (Elto Coffee)
**Variety:** 74158 landrace · **Process:** Washed (River Flow CF10) · **Elevation:** 2400 m
**Agtron:** 84.9 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://archerscoffee.com/products/ethiopia-elto-elora-station-river-flow-washed-cf10
**Notes:** CF10 = Cold Ferment 10°C. Notes: white peach, lychee, papaya, mandarine.

## Hydrangea Coffee Roasters — Gesha — Luna Bermudez — Finca El Paraiso
**Country:** Colombia · **Region/Farm:** Cauca / Finca El Paraíso · **Producer:** Samuel Diego Bermudez
**Variety:** Gesha · **Process:** Double Fermentation Thermal Shock (anaerobic cherry + pulped stage w/ Gesha yeast culture, thermal shock wash) · **Elevation:** 1930 m
**Agtron:** 80.0 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://hydrangea.coffee/products/luna-bermudez
**Notes:** egg waffle, blueberry, high mountain oolong. Balanced Intensity expected (El Paraíso pattern).

## Shoebox Coffee — Colombia Marlon Bolaños Gesha Washed
**Country:** Colombia · **Region/Farm:** Huila / The Three Coffee Farmers (Bolaños family) · **Producer:** Marlon Bolaños (w/ brothers Pedro & Hemerson)
**Variety:** Gesha · **Process:** Washed (48hr submerged in-cherry + 48hr dry ferment, raised-bed dried 10–15 days) · **Elevation:** 1600–1800 m
**Agtron:** 84.6 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://shoebox.coffee/products/colombia-marlon-bolanos-gesha-washed
**Notes:** Advanced fermentation washed. Notes: yellow fig, pineapple, bergamot. No archive precedent — first brew open call.

## Shoebox Coffee — Colombia Durley Sánchez Pink Bourbon Washed
**Country:** Colombia · **Region/Farm:** Palestina, Huila / Durley Sánchez (via LaREB) · **Producer:** Durley Sánchez
**Variety:** Pink Bourbon · **Process:** Washed (overripe picking, 60–80hr closed dry mass fermentation, greenhouse dried 15 days) · **Elevation:** 1650 m
**Agtron:** 84.3 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://shoebox.coffee/products/colombia-durley-sanchez-pink-bourbon-washed
**Notes:** LaREB collective. Notes: limoncello, pine needle, jasmine pearl. Clarity-First likely starting point.

## Picolot — Picolot #13: Weird Classy — Taiwan Honey Gesha
**Country:** Taiwan · **Region/Farm:** Taiwan / Royal Bean Geisha Estate · **Producer:** Tseng Fu-Sen
**Variety:** Gesha · **Process:** Honey (dry ferment 5°C / 24hrs → slow dried → machine dry 35°C / 72hrs → sun dried → post-ripening rest) · **Elevation:** 1200 m
**Agtron:** 69.3 (Medium light color) · **Status:** Frozen (15g doses)
**URL:** https://picolot.shop/products/picolot-13-taiwan-honey-gesha
**Notes:** Rest 3+ wks. Notes: sage, lavender honey, black tea, bay leaves, super sweet. Picolot = Balanced→Full; Orea/Kalita 95°C declining, fast/fast/slow pour structure.

## Hydrangea Coffee Roasters — 74158 Anaerobic Natural — Basha Bekele, Kokose
**Country:** Ethiopia · **Region/Farm:** Sidama, Bensa, Bombe / Kokose collection site · **Producer:** Basha Bekele
**Variety:** 74158 (Walega) · **Process:** Anaerobic Natural (cherry flotation, slow raised-bed drying) · **Elevation:** 2250 m
**Agtron:** 87.8 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://hydrangea.coffee/products/74158-anaerobic-natural-basha-bekele-kokose
**Notes:** 12ha semi-forested farm + 3 collection sites. 126 smallholders. Notes: cantaloupe, passionfruit, blueberries.

## DAK Coffee Roasters — Neon Milk — Colombia
**Country:** Colombia · **Region/Farm:** Huila / Finca La Florida · **Producer:** Henry Bonilla
**Variety:** Pink Bourbon · **Process:** Hibiscus Cultured Washed (hibiscus co-ferment + selected yeasts, thermal rinse) · **Elevation:** 1750 m
**Agtron:** 84.8 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://www.kofio.co/coffee/colombia-neon-milk-200g-dak-coffee-roasters/20058
**Notes:** Dutch roaster (Amsterdam). Notes: strawberry milkshake, hibiscus, white sugar. Same producer as Hydrangea Sudan Rume Henry Bonilla.

## Terraform Coffee — Ecuador — Clara Luz — Sidra
**Country:** Ecuador · **Region/Farm:** Quilanga, Loja / Finca Clara Luz · **Producer:** Servio Lenin González Jiménez
**Variety:** Sidra (Ethiopian Landrace) · **Process:** — · **Elevation:** 1720 m
**Agtron:** 62.4 (Medium light color) · **Status:** Frozen (15g doses)
**Notes:** ⚠️ No link found / process unknown — fill in when available. Cup of Excellence top 5 (2021), Taza Dorada #1 (2022, 92.65). Sidra introduced 2014.

## Terraform Coffee — Kenya — Thunguri, SL28 & SL34
**Country:** Kenya · **Region/Farm:** Nyeri / Thunguri Washing Station · **Producer:** 1,000+ smallholder farmers (CMS programme)
**Variety:** SL28 & SL34 · **Process:** Natural · **Elevation:** 1900 m
**Agtron:** 77.0 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://www.terraformcoffee.com/products/kenya-thunguri-sl28-sl34-1
**Notes:** Harvest Jan 2026. Notes: purple grapes, pineapple, mixed berries. Interesting: natural-processed SL28/SL34 from Nyeri.

## Hydrangea Coffee Roasters — SL34 — Natural — Hacienda La Esmeralda
**Country:** Panama · **Region/Farm:** Boquete, Chiriqui / Hacienda La Esmeralda · **Producer:** Peterson Family
**Variety:** SL34 · **Process:** Natural · **Elevation:** 1650–1900 m
**Agtron:** 79.4 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://hydrangea.coffee/products/sl34-natural-hacienda-la-esmeralda
**Notes:** SL34 is unusual variety for La Esmeralda (primarily known for Gesha). Natural process. No archive precedent — first brew open call.

## Lazy Schnauzer Coffee — The Profound Adventure — Ethiopia Alo Coffee Bona Zuria (Very Light Roast)
**Country:** Ethiopia · **Region/Farm:** Bona Zuria, Sidama (Bensa zone) / Bona Zuria Washing Station · **Producer:** Tamiru Tadesse (Alo Coffee)
**Variety:** 74110, 74112, 74158 landraces · **Process:** Washed · **Elevation:** 2100–2300 m
**Agtron:** 70.4 (Medium light color) · **Status:** Frozen (15g doses)
**URL:** https://lazyschnauzer.coffee/products/the-profound-adventure-ethiopia-alo-coffee-bona-zuria-very-light-roast
**Notes:** Tamiru Tadesse — Alo Coffee (2020). 2021 Ethiopia CoE #1 winner. Station at 2280–2380m. Very light roast label explicit.

## Special Guests Coffee — CGLE Colombia — Sudan Rume — Natural
**Country:** Colombia · **Region/Farm:** Las Margaritas, Valle del Cauca / Finca Las Margaritas · **Producer:** Rigoberto & Luis Eduardo Herrera (Café Granja La Esperanza)
**Variety:** Sudan Rume · **Process:** Natural (48hr silo ferment, 28-day solar dry, 3-month stabilisation rest) · **Elevation:** 1570–1760 m
**Agtron:** 71.7 (Light color) · **Status:** Frozen (15g doses)
**Notes:** ⚠️ No store link — subscription release. CGLE Las Margaritas. Notes: blueberry, stem ginger, light brown sugar, lemongrass. Variety-driven Clarity-First likely.

## Ripsnorter (NL) — INTEGO — Rwanda Anaerobic Natural
**Country:** Rwanda · **Region/Farm:** Nyamasheke / Gasharu Coffee Farm · **Producer:** 1,650 local farmers (Gasharu Coffee Farm collective)
**Variety:** Red Bourbon · **Process:** Anaerobic Natural · **Elevation:** 1600–2100 m
**Agtron:** 80.4 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://ripsnorter.nl/products/intego-rwanda-anaerobic-naturalintego-rwanda-anaerobic-natural
**Notes:** Dutch roaster. 1,650 farmer collective. Balanced Intensity expected (anaerobic natural Red Bourbon).

## Moonwake Coffee Roasters — Project One Light Blue Iris — Yeast Anaerobic Honey Catimor — China
**Country:** China · **Region/Farm:** Mangshi / DeHong, Yunnan / Project One Light farm · **Producer:** Olina Cai (Project One Light / 单向光计划)
**Variety:** Catimor · **Process:** Yeast Anaerobic Honey (controlled yeast ferment + honey process, sun-dried 2 wks) · **Elevation:** 1300–1500 m
**Agtron:** 77.6 (Light color) · **Status:** Frozen (15g doses) · **Location:** Office — RP9 Track 1 consumed all 5 research vials (closed 2026-09-14); 0 research vials remain. The 2026-09-01 count was 6, so at most 1 non-research vial may remain — confirm at freezer before planning a brew on this coffee.
**URL:** https://moonwakecoffeeroasters.com/products/project-one-light-blue-iris-yeast-anaerobic-honey-catimor-china
**Notes:** POL founded 2021. Rest 4–6 wks (Moonwake standard). Notes: stewed pear, sugarcane, lychee. No archive precedent — first brew open call. RP9 T1 validated preparation (2026-09-14, track archive is canonical): 1:10 SWORKS valve concentrated cup (EG-1 5.9, 95°C, bloom 45g Dial 0 45s → Dial 5, pour to 150g at 0:45, natural drain) + 7-10g own-tail splash (valve close, tared 100g follow-pour through spent bed, taste-fit within window) + standard Apax cup-dosing (1 JAMM + 1 TONIK). Signature-method candidate.

## Moonwake Coffee Roasters — Light Roast — Finca La Piragua — Natural Red Stripe Bourbon — Colombia
**Country:** Colombia · **Region/Farm:** Acevedo / Palestina, Huila / Finca La Piragua · **Producer:** Alexander Vargas
**Variety:** Red Stripe Bourbon (natural mutation of Red Bourbon, discovered Huila 2015) · **Process:** Natural (barrel fermentation) · **Elevation:** 1600–1800 m
**Agtron:** 88.2 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://moonwakecoffeeroasters.com/products/light-roast-finca-la-piragua-natural-red-stripe-bourbon-colombia
**Notes:** Multiple CoE finalist. 10ha farm. Rest 4–6 wks (Moonwake standard). Notes TBD. Pair with dark roast version for comparison.

## Moonwake Coffee Roasters — DARK ROAST — Finca La Piragua — Natural Red Stripe Bourbon — Colombia
**Country:** Colombia · **Region/Farm:** Acevedo / Palestina, Huila / Finca La Piragua · **Producer:** Alexander Vargas
**Variety:** Red Stripe Bourbon (natural mutation of Red Bourbon, discovered Huila 2015) · **Process:** Natural (barrel fermentation) · **Elevation:** 1600–1800 m
**Agtron:** 60.1 (Medium color) · **Status:** Frozen (15g doses)
**Notes:** ⚠️ No URL found. Dark roast of same lot as light roast above. Notes: chocolate truffle, cherry, Grand Marnier. Darkest coffee in inventory (60.1). Strategy TBD at brew time.

## Robert Asami (individual roaster) — CGLE Colombia — Natural Gesha
**Country:** Colombia · **Region/Farm:** Las Margaritas, Valle del Cauca / Finca Las Margaritas · **Producer:** Rigoberto & Luis Eduardo Herrera (Café Granja La Esperanza)
**Variety:** Gesha · **Process:** Natural · **Elevation:** 1700–2000 m
**Agtron:** 62.0 (Medium light color) · **Status:** Frozen (15g doses)
**Notes:** ⚠️ No URL — individual roaster. Darkest Gesha in inventory at 62.0. Strategy open call at brew time.

## Substance Café — Gesha Village Lot 44 — Natural — Ethiopia
**Country:** Ethiopia · **Region/Farm:** Bench Maji Zone / Gesha Village Coffee Estate · **Producer:** Rachel Samuel & Adam Overton (Gesha Village)
**Variety:** Gori Gesha, Gesha 1931, Ilubabor · **Process:** Natural · **Elevation:** 1931–2040 m
**Agtron:** 88.5 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://www.substancecafe.com/product/ethiopia-gesha-village-lot-44/
**Notes:** Agroforestry shade, virgin forest loamy soil. Substance = Balanced→Full. Nordic Approach import.

## Substance Café — Ethiopia Kelloo Wete Konga Washed
**Country:** Ethiopia · **Region/Farm:** Konga Woreda, Yirgacheffe / Wete Kebele Washing Station · **Producer:** Smallholders via Wete Ambela Coffee Export PLC
**Variety:** Heirloom landrace · **Process:** Washed · **Elevation:** 2050 m
**Agtron:** 79.0 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://www.substancecafe.com/product/ethiopia-kelloo-wete-konga/
**Notes:** Nordic Approach import. Harvest 2025. Notes: lemon, lavender, violette. Clarity-First likely.

## Robert Asami (individual roaster) — Colombia Wilder Lazo — 300hr Anaerobic Washed Gesha
**Country:** Colombia · **Region/Farm:** — · **Producer:** Wilder Lazo
**Variety:** Gesha · **Process:** Anaerobic Washed (300hr)
**Agtron:** 71.7 (Light color) · **Status:** Frozen (15g doses)
**Notes:** ⚠️ No URL — individual roaster. 300hr anaerobic washed is extremely extended. No archive precedent — full open call.

## BM Coffee — Cold Fermentation Washed — Flying Pumas — Los Pozos — Panama
**Country:** Panama · **Region/Farm:** Los Pozos / Silla de Pando, Volcán, Chiriquí / Flying Pumas · **Producer:** Jaime Pérez & Alvaro Sosa (Flying Pumas)
**Variety:** Gesha · **Process:** Cold Fermentation Washed · **Elevation:** 1650–2200 m
**Agtron:** 80.9 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://bm-coffee.com/
**Notes:** ⚠️ No product URL found. 178ha farm, 60ha coffee + 118ha forest. Notes: lemongrass, jasmine, red grape, caramel toffee.

## DAK Coffee Roasters — Pink Floyd — Colombia
**Country:** Colombia · **Region/Farm:** Huila / Finca Las Flores · **Producer:** Jhoan Vergara (w/ brothers Carlos & Diego)
**Variety:** Red Bourbon · **Process:** Anaerobic Washed (sealed tank fermentation) · **Elevation:** 1750 m
**Agtron:** 77.3 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://www.kofio.co/coffee/colombia-pink-floyd-dak-coffee-roasters/19884
**Notes:** 2019 Master of Coffee winner. Farm est. 1990. Notes: pink gummies, lollipop, vanilla ice cream. Same roaster as Neon Milk.

## Exposure Therapy Coffee — Bolivia Floripondio — Washed SL34
**Country:** Bolivia · **Region/Farm:** Samaipata, Santa Cruz / El Fuerte farm · **Producer:** Los Rodriguez Family
**Variety:** SL34 · **Process:** Washed (disinfected, pulped, washed, 'coco box' dryer 2 wks + guardiola finish to 11.5% RH, rested then milled at Agricafe La Luna) · **Elevation:** 1710 m
**Agtron:** 80.1 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://www.exposuretherapycoffee.com/shop/p/bolivia-floripondio
**Notes:** cocoa husk tea, wild honey, lavender, tart blackberry as cools. Roast date: 4/14/26. Coco box = steel cocoa-pod dryers with warm air flow.

## Newbery Street Coffee Roasters — Jaroon Khunlao — Double Honey — Chiang Rai, Thailand
**Country:** Thailand · **Region/Farm:** Khun Lao Village, Mae Kha Jan District, Chiang Rai · **Producer:** Jaroon Jaipin
**Variety:** Chiang Mai variety (SL28 × Caturra × Híbrido de Timor) · **Process:** Double Honey · **Elevation:** 1200 m
**Agtron:** 80.5 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://newberyst.com/products/jaroon-honey
**Notes:** Pack Katisomsakul (Boston). Notes: black tea, apricot, caramel, milk tea/oolong aftertaste. Pack develops these longer for sweetness.

## Moonwake Coffee Roasters — Pepe Jijón — Finca Soledad — Wave Natural CF Sidra — Ecuador
**Country:** Ecuador · **Region/Farm:** Imbabura (Intag Valley) / Finca Soledad · **Producer:** Pepe Jijón
**Variety:** Sidra (Ethiopian Landrace) · **Process:** Wave Natural CF (72hr submerged cherry GrainPro ferment, depulped, 28-day cold dehydration) · **Elevation:** 1515 m
**Agtron:** 77.2 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://moonwakecoffeeroasters.com/products/pepe-jijon-finca-soledad-wave-natural-cf-sidra-ecuador
**Notes:** Rest 4–6 wks. Notes: peach soda, strawberry yogurt, pineapple, hibiscus. Same producer as Ordinary SyOxy Sidra.

## Moonwake Coffee Roasters — Tamiru Tadesse Alo Coffee — DRD Natural 74158 — Ethiopia
**Country:** Ethiopia · **Region/Farm:** Sidama, Bensa / Alo Washing Station · **Producer:** Tamiru Tadesse (Alo Coffee)
**Variety:** 74158 landrace · **Process:** DRD Natural (Depulped Raised-bed Dried natural) · **Elevation:** 2400–2550 m
**Agtron:** 73.4 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://moonwakecoffeeroasters.com/products/tamiru-tadesse-alo-coffee-drd-natural-74158-ethiopia
**Notes:** Rest 4–6 wks. 2021 Ethiopia CoE #1. Same producer as Moonwake Alo Hatessa + Lazy Schnauzer Bona Zuria. Third Alo lot in inventory.

## Prodigal Coffee — Caminos del Inka — Anaerobic Washed Gesha — Peru
**Country:** Peru · **Region/Farm:** Cusco · **Producer:** Samuel Smith Perez
**Variety:** Gesha · **Process:** Anaerobic Washed (48hr open-tank, raised-bed dried 15–20 days)
**Agtron:** 70.6 (Medium light color) · **Status:** Frozen (15g doses)
**URL:** https://getprodigal.com/products/caminos-del-inka
**Notes:** peach, orange, creamy. Rest before dosing.

## Moonwake Coffee Roasters — Las Palmas Brayan Alvear — Guanabana Washed Caturra — Colombia
**Country:** Colombia · **Region/Farm:** Huila / Finca Las Palmas · **Producer:** Brayan Alvear
**Variety:** Caturra · **Process:** Guanabana Co-Ferment Washed (multi-stage: oxidation, mosto+panela+molasses, then guanabana cultures) · **Elevation:** 1600 m
**Agtron:** 83.8 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://moonwakecoffeeroasters.com/products/las-palmas-guanabana-coferment-caturra-colombia
**Notes:** Rest 2–3 wks. Notes: piña colada, pink laffy taffy, cherimoya. Fun co-ferment.

## Moonwake Coffee Roasters — Ilde Burbano El Pilon — Anaerobic Washed Pink Bourbon — Colombia
**Country:** Colombia · **Region/Farm:** Palestina, Huila / El Pilon · **Producer:** Ilde Burbano
**Variety:** Pink Bourbon · **Process:** Anaerobic Washed (depulped, 24hr anaerobic, double washed, 10–25 day dry) · **Elevation:** 1740 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (3 vials as of 2026-09-01)
**URL:** https://moonwakecoffeeroasters.com/products/ilde-burbano-el-pilon-anaerobic-washed-pink-bourbon-colombia
**Notes:** Rest 4–6 wks. Notes: green grape, blackberry, bergamot.

## Moonwake Coffee Roasters — Jhonatan Gasca Zarza Bella Vista — Advanced Natural Gesha — Colombia
**Country:** Colombia · **Region/Farm:** Bruselas, Huila / Zarza Bella Vista · **Producer:** Jhonatan & Johan Gasca
**Variety:** Gesha · **Process:** Advanced Natural (24hr enzymatic basket + 48hr anaerobic + 60°C thermal shock + 10–15 day dry) · **Elevation:** 1800 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (3 vials as of 2026-09-01)
**URL:** https://moonwakecoffeeroasters.com/products/jhonatan-gasca-zarza-bella-vista-advanced-natural-gesha-colombia
**Notes:** Rest 3–4 wks. Notes: concord grape, champagne, dole whip. Zarza thermal shock pattern.

## Picolot — Picolot #20: Comp Edition — Altieri Geisha CHOMBI Natural Dry Fermentation
**Country:** Panama · **Region/Farm:** Alto Quiel, Baru Volcano / MIMA Estate (CHOMBI plot) · **Producer:** Altieri
**Variety:** Geisha (Green Tip) · **Process:** Natural Dry Fermentation (4-day African bed → 3-day GrainPro dark ferment → 28-day greenhouse dry) · **Elevation:** 1800 m
**Agtron:** pending · **Status:** Resting (agtron pending)
**URL:** https://picolot.shop/products/picolot-comp-edition-altieri-gn-df-chombi
**Notes:** Rest 4+ wks. Notes: stonefruit, blood orange, sweet cherry, syrupy, elegant when cool. ~1.5ha volcanic plot.

## Picolot — Picolot #21: Simba's Competition Coffee — Garrido Mokkita Cold Room
**Country:** Panama · **Region/Farm:** Boquete / Garrido Specialty Coffee (Finca Cantera / Volcancito / Margarita / Los Rosales) · **Producer:** Garrido family (mother & daughters)
**Variety:** Mokkita · **Process:** DRD Natural (floated → 3-day African beds → dark drying room) · **Elevation:** 1400 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (3 vials as of 2026-09-01)
**URL:** https://picolot.shop/products/simbas-competition-coffee-garrido-mokkita-bop
**Notes:** Rest 6+ wks (roasted 3/7, needs 6+ wks). 2026 US National Brewer's Cup coffee. Notes: hibiscus/raisin hot → nectarine/cardamom warm → fruit tart/hibiscus cold.

## Picolot — Picolot #27: Blue Butterfly — Kotowa Silvia Marina Geisha Natural 124 6-NT
**Country:** Panama · **Region/Farm:** El Salto / Kotowa (Silvia Marina farm) · **Producer:** Silvia Marina (Kotowa)
**Variety:** Geisha · **Process:** Natural (15-day thick-layer African bed → static dryer 45°C / 2 days) · **Elevation:** 1900 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (3 vials as of 2026-09-01)
**URL:** https://picolot.shop/products/picolot-kotowa-silvia-marina-geisha-natural
**Notes:** Rest 4+ wks. Notes: blueberry, yellow fruits, tropical, pine/spearmint, emerald acidity. Kotowa provenance.

## Helm Coffee — Panama El Burro Lot 16 — Natural Gesha
**Country:** Panama · **Region/Farm:** Volcán Barú, Chiriquí / Lamastus El Burro Estate · **Producer:** Lamastus Family Estates
**Variety:** Gesha · **Process:** Natural · **Elevation:** 1700 m
**Agtron:** 83.3 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://helmcoffeeroasters.com/products/panama-el-burro-lot-16-natural-gesha
**Notes:** peach, lemon candy, CapriSun, lavender. Over half the estate inside Volcán Barú National Park. Cherries take 5+ yrs to fruit.

## Helm Coffee — Colombia Nogales Nativo — Colombia — Anaerobic Washed
**Country:** Colombia · **Region/Farm:** Pitalito, Huila / Los Nogales · **Producer:** Oscar Hernandez
**Variety:** Colombia · **Process:** Anaerobic Washed (depulped, hermetic tank + mosto culture, 18°C, raised-bed 15 days + 30-day GrainPro stabilisation) · **Elevation:** 1850 m
**Agtron:** 62.6 (Medium light) · **Status:** Frozen (15g doses)
**URL:** https://helmcoffeeroasters.com/collections/frontpage/products/colombia-los-nogales-colombia-caturra
**Notes:** strawberry, rose, white chocolate, kumquat. Variety per bag label = Colombia (Helm web listing says "Colombia & Caturra"; bag is canonical). Biotechnology-focused farm.

## Helm Coffee — Colombia Nogales Mystic — Yellow Bourbon — Anaerobic Washed
**Country:** Colombia · **Region/Farm:** Pitalito, Huila / Los Nogales · **Producer:** Oscar Hernandez
**Variety:** Yellow Bourbon · **Process:** Anaerobic Washed (depulped, hermetic tank + mosto culture, 18°C, raised-bed 15 days + 30-day GrainPro stabilisation) · **Elevation:** 1850 m
**Agtron:** 87.1 (Very light) · **Status:** Frozen (15g doses)
**URL:** https://helmcoffeeroasters.com/collections/frontpage/products/colombia-los-nogales-yellow-bourbon
**Notes:** lemon-lime, apples, pink florals, peach tea. Same farm/process as Nativo — good comparison pair.

## Glitch Coffee and Roasters — Ethiopia Sidama Tamiru Alo Berry "Under Screen" — Natural 74165
**Country:** Ethiopia · **Region/Farm:** Bensa, Sidama / Alo Station · **Producer:** Tamiru Tadesse (Alo Coffee)
**Variety:** 74165 (Alo Berry micro-bean) · **Process:** Natural (traditional under-screen/shade drying) · **Elevation:** 2380–2470 m
**Agtron:** 77.4 (Light) · **Status:** Frozen (15g doses)
**URL:** https://shop.glitchcoffee.com/products/ethiopia-sidama-tamiru-alo-berry-under-screen
**Notes:** 74165 = ultra-small bean, limited high-altitude area. Notes: grape, red wine, chocolate. 4th Tamiru/Alo lot in inventory.

## Hydrangea Coffee Roasters — Gesha Washed Franceschi Lot 232 — Panama
**Country:** Panama · **Region/Farm:** Volcán, Chiriquí / Franceschi Coffee · **Producer:** Carlos Franceschi & Jean Paul Langenstein
**Variety:** Geisha · **Process:** Washed · **Elevation:** 1600–1800 m
**Agtron:** 83.8 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://hydrangea.coffee/products/gesha-washed-franceschi-lot-232
**Notes:** navel orange, honeysuckle, white tea. Carlos Aguilera Franceschi = grandson of Carmen Estate founder. New smaller artisan project.

## Big Sur Coffee — Ethiopia Washed Sewda Premium — Guji
**Country:** Ethiopia · **Region/Farm:** Oddo Shakisso, Benti Korba, Guji / Sewda Washing Station · **Producer:** Testi Specialty Coffee (Faysel Abdosh)
**Variety:** Ethiopian Heirloom · **Process:** Washed · **Elevation:** 1900–2100 m
**Agtron:** 74.6 (Light) · **Status:** Frozen (15g doses)
**URL:** https://bigsurcafe.com/products/25-26-new-season-ethiopia-washed-sewda-premium
**Notes:** Harvest Dec 2025–Jan 2026. Notes: magnolia, honey peach, bergamot, lime, watermelon juice. 2026 origin trip selection.

## Big Sur Coffee — Ethiopia Triple Fermentation Washed Faysel Abdosh Premium — Guji Hambella
**Country:** Ethiopia · **Region/Farm:** Deri, Deri Kidame, Hambella Wamena, Guji / Faysel Abdosh Washing Station · **Producer:** Testi Specialty Coffee (Faysel Abdosh)
**Variety:** Ethiopian Heirloom · **Process:** Triple Fermented Washed (24hr whole-cherry anaerobic + 12hr dry ferment + 12hr cold-water wet ferment) · **Elevation:** 2350–2400 m
**Agtron:** 77.2 (Light) · **Status:** Frozen (15g doses)
**URL:** https://bigsurcafe.com/products/25-26-new-season-ethiopia-triple-fermentation-washed-faysel-abdosh-premium
**Notes:** Harvest Dec 2025–Jan 2026. Notes: floral, lychee, honey peach, white grape. Darkroom controlled drying.

## Big Sur Coffee — Ethiopia Sidama Bura Keramo Gara Agena G1 Premium Washed
**Country:** Ethiopia · **Region/Farm:** Hayissa Olocho, Bura Keramo, Sidama / Gara Agena Washing Station · **Producer:** Testi Specialty Coffee (Faysel Abdosh)
**Variety:** 74158 · **Process:** Washed (36hr wet fermentation + 21-day raised-bed dry) · **Elevation:** 2035–2250 m
**Agtron:** 77.7 (Light) · **Status:** Frozen (15g doses)
**URL:** https://bigsurcafe.com/products/25-26-new-season-ethiopia-sidama-bura-keramo-gara-agena-g1-premium-washed-150g
**Notes:** Harvest Dec 2025–Jan 2026. Notes: mangosteen, lime, apricot. Geta River-side station.

## Moonwake Coffee Roasters — Deiro Garcia Finca Lord Voldemort — Panela Yeast Washed Caturra Chiroso — Colombia
**Country:** Colombia · **Region/Farm:** Pitalito, Huila / Finca Lord Voldemort · **Producer:** Deiro García Botina
**Variety:** Caturra Chiroso · **Process:** Panela Yeast Washed (panela + yeast culture fermentation, washed) · **Elevation:** 1800 m
**Agtron:** 76.7 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://moonwakecoffeeroasters.com/products/deiro-garcia-finca-lord-voldemort-panela-yeast-washed-caturra-chiroso-colombia
**Notes:** Rest 2–3 wks. Deiro = former microbiologist, creates own yeast/fruit cultures. Same farm as Ombligon + Gesha Lemongrass lots.

## BM Coffee — Hacienda El Obraje — Caturra Washed — Colombia
**Country:** Colombia · **Region/Farm:** Tangua, Nariño / Hacienda El Obraje · **Producer:** Pablo Andres Guerrero
**Variety:** Caturra · **Process:** Washed (20hr whole-cherry bag ferment → depulped → 24hr dry ferment → washed twice → 16-day raised-bed dry) · **Elevation:** 2200 m
**Agtron:** 76.6 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://bm-coffee.com/
**Notes:** ⚠️ No product URL — BM Coffee homepage used. Pablo Guerrero, 2021 CoE #1 winner. Roasted 04/05/26. Notes: pomelo, white grape, almond, brown sugar.

## SEY Coffee — Candelaria Santos — Tres De Mayo — Caturra Washed — Peru
**Country:** Peru · **Region/Farm:** Northern Peru / Tres De Mayo · **Producer:** Candelaria Santos
**Variety:** Caturra · **Process:** Washed (floated, depulped day-of-harvest, 32hr dry ferment, washed, raised-bed dried)
**Agtron:** 77.9 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://www.seycoffee.com/products/2026-candelaria-santos-tres-de-mayo-peru
**Notes:** Northern Peru, rare for SEY. Cup: cherry, panela, apple. Clarity-First starting point (Caturra washed, traditional method).

## Untold Coffee Lab — Brazil Fazenda Um — Wush Wush Natural (WWNAT)
**Country:** Brazil · **Region/Farm:** Sul de Minas / Fazenda Um · **Producer:** Stefano Um
**Variety:** Wush Wush · **Process:** Natural (Dark drying) · **Elevation:** 1000–1260 m
**Agtron:** 65.4 (Medium light color) · **Status:** Frozen (15g doses)
**URL:** https://www.untoldcoffeelab.com/products/brazil-fazenda-um-wush-wush-natural-wwnat
**Notes:** Wush Wush in Brazil is highly unusual — Ethiopian landrace grown in Sul de Minas. Lower elevation than typical Wush Wush. No archive precedent.

## DAK Coffee Roasters — Bellini — Colombia Geisha
**Country:** Colombia · **Region/Farm:** Huila / field blend smallholders · **Producer:** Multiple smallholders (Huila)
**Variety:** Geisha · **Process:** Washed
**Agtron:** 78.5 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://www.kofio.co/coffee/colombia-bellini-geisha-125g-dak-coffee-roasters/20019
**Notes:** Field blend of Geisha from several high-altitude Huila smallholders. Rest 3–4+ wks. Notes: white grape, watermelon, fruit loops, honeysuckle. Same roaster as Neon Milk + Pink Floyd.

## Newbery Street Coffee Roasters — Billy Maemon — Natural — Chiang Rai, Thailand
**Country:** Thailand · **Region/Farm:** Maemon Mountain, Chiang Rai · **Producer:** Billy (2nd-gen Maemon Mountain farmer)
**Process:** Natural · **Elevation:** 1350 m
**Agtron:** 86.9 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://newberyst.com/products/pre-order-billy-maemon
**Notes:** Maemon Mountain = shaded, rich soil. Billy improving processing for specialty. Notes: honey, mixed berries, natural dried banana. Same roaster as Jaroon Khunlao.

## SEY Coffee — Ruarai AA Separation — SL28 & SL34 — Washed — Kenya
**Country:** Kenya · **Region/Farm:** Southwestern slopes of Mt. Kenya / Ruarai Washing Station · **Producer:** Ruarai WS smallholders
**Variety:** SL28 & SL34 · **Process:** Washed
**Agtron:** 76.5 (Light) · **Status:** Frozen (15g doses)
**URL:** https://www.seycoffee.com/products/2026-ruarai-aa-separation-kenya
**Notes:** SEY's 2nd year with Ruarai. AA separation. Dense, complex Mt. Kenya profile. Clarity-First likely (traditional Kenyan washed).

## Special Guests Coffee — Release 056 — El Placer — Wush Wush Black Honey — Colombia
**Country:** Colombia · **Region/Farm:** Calarcá, Quindío / Finca El Placer · **Producer:** Sebastian Ramirez
**Variety:** Wush Wush · **Process:** Black Honey (CM / anaerobic, max mucilage, 18°C CO2 ferment, slow dry) · **Elevation:** 1744 m
**Agtron:** 84.1 (Very light) · **Status:** Frozen (15g doses)
**URL:** https://every.coffee/roaster/special-guests/release-056-el-placer-wush-wush-black-honey
**Notes:** Same producer/farm as the Moonwake El Placer Gesha (Brian Quan collab). Sebastian = microbiology-lab processor. Watch for perfume ceiling on heavy Wush Wush processing.

## Special Guests Coffee — Release 052 — CGLE Mandela — Anaerobic Natural (XO) — Colombia
**Country:** Colombia · **Region/Farm:** Trujillo, Valle del Cauca / La Esperanza farm (Café Granja La Esperanza) · **Producer:** Café Granja La Esperanza (Herrera family)
**Variety:** Mandela · **Process:** XO (anaerobic natural) · **Elevation:** 1450–1627 m
**Agtron:** 63.9 (Medium light) · **Status:** Frozen (15g doses)
**URL:** https://specialguestscoffee.com/products/release-052-cgle-mandela-anaerobic-natural
**Notes:** Confirmed CGLE "Mandela XO" (CGLE only makes one Mandela). 88+ competition selection. SG notes: cherry praline, maltloaf, dark chocolate. CGLE cup: caramelized pineapple, ripe grape, tart acidity, liqueur warmth. Darker roast (63.9) — watch ferment-driven bitter tail (temperature-primary lever).

## Untold Coffee Lab — Panama Finca Deborah Geisha Interstellar — Natural
**Country:** Panama · **Region/Farm:** Volcán, Chiriquí / Finca Deborah · **Producer:** Jamison Savage
**Variety:** Geisha (Green Tip) · **Process:** Natural — Multi-Variable Yeast Inoculated (100+ hr) · **Elevation:** 1950 m
**Agtron:** 60.6 (Medium) · **Status:** Frozen (15g doses)
**URL:** https://www.untoldcoffeelab.com/products/panama-finca-deborah-geisha-natural-interstellar
**Notes:** Bought roasted from Untold. Jamison Savage flagship experimental. Notes: molasses, peach, melon, oolong aftertaste. Dramatic hot→cool shift. Darker roast (60.6) — Untold roasts these on the darker side; watch roast character.

## Untold Coffee Lab — Colombia La Palma y El Tucan Sidra — Natural (B-068)
**Country:** Colombia · **Region/Farm:** Zipacón, Cundinamarca / La Palma y El Tucán · **Producer:** Felipe & Elisa Sardi
**Variety:** Sidra (Typica × Red Bourbon) · **Process:** Natural (Bioinnovation-style) · **Elevation:** 1750 m
**Agtron:** 57.8 (Medium) · **Status:** Frozen (15g doses)
**URL:** https://www.untoldcoffeelab.com/products/colombia-la-palma-y-el-tucan-sidra-natural-b-068
**Notes:** Bought roasted from Untold. LP&ET = famed competition farm. Darkest coffee in inventory at 57.8 — Untold roasts dark; expect roast character, treat accordingly.

## Untold Coffee Lab — Brazil Daterra Yellow Aramosa — Natural Anaerobic (BV31)
**Country:** Brazil · **Region/Farm:** Cerrado Mineiro, Patrocínio / Fazenda Daterra · **Producer:** Daterra (Masterpieces selection)
**Variety:** Yellow Aramosa (Arabica × C. racemosa hybrid) · **Process:** Natural Anaerobic · **Elevation:** ~1200 m
**Agtron:** 62.1 (Medium light) · **Status:** Frozen (15g doses)
**URL:** https://www.untoldcoffeelab.com/products/brazil-daterra-yellow-aramosa-natural-anaerobic-bv31
**Notes:** Bought roasted from Untold. Aramosa = unusual low-caffeine interspecific hybrid. Notes: magnolia, green grape tartaric acidity, honey, tea-like body. No archive precedent.

## Monogram Coffee — Takesi Gesha — Washed — Bolivia
**Country:** Bolivia · **Region/Farm:** Yanacachi / Finca Takesi · **Producer:** Mariana Iturralde & Don Carlos Iturralde
**Variety:** Gesha · **Process:** Washed · **Elevation:** 1900–2500 m
**Agtron:** (reading lost — not saved) · **Status:** Frozen (15g doses)
**URL:** https://monogramcoffee.com/en-us/products/takesi-gesha
**Notes:** Agtron photo didn't save — leave blank. Roast date 23 Jan 2026. World's highest coffee farm. Notes: nectarine, floral, black tea. Clarity-First (high-altitude washed Gesha).

## Special Guests Coffee — House Filter Jhonatan Gasca — Colombia Bourbon Aji — Advanced Natural
**Country:** Colombia · **Region/Farm:** Bruselas, Huila / Zarza Bella Vista · **Producer:** Jhonatan Gasca
**Variety:** Bourbon Aji · **Process:** Advanced Natural (enzymatic activation → anaerobic → thermal shock 60°C → dry)
**Agtron:** 62.1 (Medium light) · **Status:** Frozen (15g doses)
**Notes:** ⚠️ No URL (subscription release; bag confirmed). Same producer as Moonwake Zarza Bella Vista Advanced Natural Gesha — Zarza thermal-shock pattern. Bourbon Aji = aji-pepper-shaped Bourbon mutation. SG notes: peach candy, marmalade, bergamot.

## Untold Coffee Lab — Brazil Carmo Pacamara — Anaerobic Natural — Santuário Sul (R-007284)
**Country:** Brazil · **Region/Farm:** Carmo de Minas, Minas Gerais / Santuário Sul · **Producer:** Luiz Paulo Pereira (Carmo Coffees)
**Variety:** Pacamara · **Process:** Anaerobic Natural
**Agtron:** 76.5 (Light) · **Status:** Frozen (15g doses)
**URL:** https://www.untoldcoffeelab.com/products/brazil-carmo-pacamara-anaerobic-natural-santu-rio-sul-r-007284
**Notes:** Bought roasted from Untold. Santuário Sul = Luiz Paulo's 30+ variety experimental farm. Notes: red apple, redcurrant, molasses, nutmeg. Untold roasts darker — watch roast character. (At 76.5 this one is lighter than Untold's others.)

## Moonwake Coffee Roasters — Fernando Bocanegra El Oasis — 60hr Washed Gesha — Colombia
**Country:** Colombia · **Region/Farm:** Ortega, Tolima / Finca El Oasis · **Producer:** Fernando Bocanegra & Pedro Lugo
**Variety:** Gesha · **Process:** 60hr Washed (submerged clean-water fermentation, raised-bed dried) · **Elevation:** 2150 m
**Agtron:** 76.5 (Light) · **Status:** Frozen (15g doses)
**URL:** https://moonwakecoffeeroasters.com/products/fernando-bocanegra-el-oasis-60hr-washed-gesha-colombia
**Notes:** Rest 4–6 wks. Ex-chef producer; Gesha-only farm, wide spacing. Notes: jasmine, white peach, honey, shine muscat. Clarity-First (clean washed Gesha). Tolima is reclaimed post-conflict terroir.

## SEY Coffee — Umoco Busambo Hill — Field Blend — Washed — Burundi
**Country:** Burundi · **Region/Farm:** Lake Kivu area, NW Burundi / Umoco Washing Station · **Producer:** Umoco WS smallholders
**Variety:** Field blend · **Process:** Washed (12hr dry ferment + 24hr submerged, density graded, 16–20 day raised-bed dry to 10.5%)
**Agtron:** 72.4 (Light) · **Status:** Frozen (15g doses)
**URL:** https://www.seycoffee.com/products/2026-umoco-busambo-hill-burundi
**Notes:** SEY's first year with Umoco. Notes: dark fruit leather, black tea, baking spice. Burundi double-ferment washed — clean profile. Clarity-First likely.

## Untold Coffee Lab — Brazil Carmo SL28 — Natural Anaerobic — Santuário Sul (R-007216)
**Country:** Brazil · **Region/Farm:** Carmo de Minas, Minas Gerais / Santuário Sul · **Producer:** Luiz Paulo Pereira (Carmo Coffees)
**Variety:** SL28 · **Process:** Natural Anaerobic
**Agtron:** 59.1 (Medium) · **Status:** Frozen (15g doses)
**URL:** https://www.untoldcoffeelab.com/products/brazil-carmo-sl28-natural-anaerobic-santu-rio-sul-r-007216
**Notes:** Bought roasted from Untold. SL28 in Brazil is unusual (Kenyan variety). Same Santuário Sul experimental farm. Darker roast (59.1) — Untold roasts dark; watch roast character / roast bleed.

## Untold Coffee Lab — Brazil Fazenda Um Pink Bourbon — Dark Room Natural (TUVADKNAT)
**Country:** Brazil · **Region/Farm:** Sul de Minas / Fazenda Um · **Producer:** Stefano Um
**Variety:** Pink Bourbon · **Process:** Dark Room Natural
**Agtron:** 70.1 (Medium light) · **Status:** Frozen (15g doses)
**URL:** https://www.untoldcoffeelab.com/products/brazil-fazenda-um-pink-bourbon-dark-room-natural-tuvadknat
**Notes:** Bought roasted from Untold. Same farm as the Wush Wush Natural (Stefano Um, Sul de Minas). Pink Bourbon in Brazil is unusual. Untold roasts darker — watch roast character.

## Untold Coffee Lab — Brazil Daterra Laurina — Natural (BV19)
**Country:** Brazil · **Region/Farm:** Cerrado Mineiro, Patrocínio / Fazenda Daterra · **Producer:** Daterra (Masterpieces selection)
**Variety:** Laurina (Bourbon Pointu — low caffeine) · **Process:** Natural · **Elevation:** ~1200 m
**Agtron:** 57.8 (Medium) · **Status:** Frozen (15g doses)
**URL:** https://www.untoldcoffeelab.com/products/brazil-daterra-laurina-natural-bv19
**Notes:** Bought roasted from Untold. Laurina = naturally low-caffeine, hard to roast (Untold's roaster notes difficulty). Notes: mandarin, peach, yogurt, dulce de leche. Tied with LP&ET Sidra as darkest in inventory (57.8) — watch roast bleed.

## SEY Coffee — Wilbert Almanza Bella Rosa — SL9* — Washed — Peru
**Country:** Peru · **Region/Farm:** San Fernando region / Bella Rosa · **Producer:** Wilbert Almanza
**Variety:** SL9* (Gesha-like; no Gesha genetics — provisional name) · **Process:** Washed (5-day controlled barrel dry ferment, extensive wash, raised-bed dried)
**Agtron:** 73.2 (Light) · **Status:** Frozen (15g doses)
**URL:** https://www.seycoffee.com/products/2026-wilbert-almanza-bella-rosa-peru
**Notes:** SL9* = "Gesha Improved" colloquial name, genetically distinct. Almanza heads QC/marketing for San Fernando. Extended 5-day barrel ferment for a washed. Clarity-First / Balanced.

## SEY Coffee — Armando Hurtado Los Pinos — SL9* — Washed — Peru
**Country:** Peru · **Region/Farm:** San Fernando region / Los Pinos · **Producer:** Armando Hurtado
**Variety:** SL9* (Gesha-like; no Gesha genetics — provisional name) · **Process:** Washed
**Agtron:** 81.7 (Very light) · **Status:** Frozen (15g doses)
**URL:** https://www.seycoffee.com/products/2026-armando-hurtado-los-pinos-peru
**Notes:** Same San Fernando SL9* program as Wilbert Almanza Bella Rosa — good comparison pair (81.7 vs 73.2, both SL9* washed). Clarity-First likely.

## H&S Coffee Roasters — Colombia Diofanor Ruiz Papayo — Washed
**Country:** Colombia · **Region/Farm:** Buenavista, Quindío / Finca La Divisa · **Producer:** Diofanor Ruiz (via Cofinet)
**Variety:** Papayo (rare orange-cherry mutation from Huila) · **Process:** Washed (30hr underwater ferment, temp-controlled slow dry) · **Elevation:** 1950 m
**Agtron:** 90.4 (Very light) · **Status:** Frozen (15g doses)
**URL:** https://hscoffeeroasters.com/products/colombia-diofanor-ruiz-papayo
**Notes:** H&S (Laramie WY) roasts light/very-light. Tied for lightest in inventory at 90.4. Papayo = Cofinet "silver bullet" variety. Notes: honeysuckle, red apple, panela, passionfruit. Clarity-First.

## Bean & Bean Coffee Roasters — Jamie's Competition Coffee: Panama Janson Gesha Washed 1010
**Country:** Panama · **Region/Farm:** Volcán, Chiriquí / Janson Family Farm (Hacienda los Alpes, est. 1941) · **Producer:** Janson Family
**Variety:** Green Tip Gesha · **Process:** Washed · **Elevation:** 1700 m
**Agtron:** 78.3 (Light) · **Status:** Frozen (15g doses)
**URL:** https://beannbeancoffee.com/products/panama-janson-gesha-washed-1010
**Notes:** Jamie's US Brewers Cup competition coffee. Farm between Tisingal & Barú volcanoes, solar-powered, no pesticides. Notes: strawberry, raspberry, plum, rose, orange blossom, honey, tea-like. Clarity-First (washed competition Gesha).

## Moonwake Coffee Roasters — Chevas Coffee Estate Jose Chevas RA/CR #3 — Natural Gesha — Panama
**Country:** Panama · **Region/Farm:** El Salto, Boquete / Chevas Coffee Estate · **Producer:** José Luis Chevas
**Variety:** Gesha · **Process:** Natural (RA/CR #3) · **Elevation:** 1750 m
**Agtron:** 84.9 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://www.instagram.com/p/DXLGvCYjdN-/
**Notes:** Chevas est. 2016 by José Luis (then 18); partner Adrian Villarreal = 2020 Panama Barista Champion. 9th Geisha Natural, 2024 Best of Panama. ⚠️ IG link — confirm exact lot/notes from bag.

## The Picky Chemist — Ecuador El Dorado — Washed Gesha — Lot 2
**Country:** Ecuador · **Region/Farm:** Loja / Finca El Dorado · **Producer:** Bernard Uhe
**Variety:** Gesha · **Process:** Washed (Double Fermentation)
**Agtron:** 79.2 (Light) · **Status:** Frozen (15g doses)
**URL:** https://en.thepickychemist.com/product-page/ecuador-finca-el-dorado-washed-gesha-lot-2-125g
**Notes:** TPC = Stéphane, Beaufays Belgium, ultralight Stronghold profile (passion-project roaster). Harvest July 2025. Notes: orange blossom, red fruit, umami, tea-like. Delicate/ultra-clean. Clarity-First.

## SHITE (Sniite) — Honduras Evin Joel Moreno Reyes — El Mango — SL28 Washed
**Country:** Honduras · **Region/Farm:** El Cedral, Las Vegas, Santa Bárbara / Finca El Mango · **Producer:** Evin Joel Moreno Reyes
**Variety:** SL28 · **Process:** Washed · **Elevation:** 1640 m
**Agtron:** 76.2 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://sniite.shop/items/69ed7567d3c2c937af3d3019
**Notes:** Roaster SHITE/Sniite (Tokyo, Japan; sniite.shop). 2025 Cup of Excellence Exotic Variety category, 11th place — El Mango has placed SL-28 in COE 3 consecutive years. Filter roast, 100g. Notes: bing cherry, lemon, apple, honey, milk chocolate, juicy, complex acidity, long aftertaste. SL28 in Honduras is unusual.

## Thankfully Coffee — Ecuador Felipe Luzon — Mejorado — Washed
**Country:** Ecuador · **Region/Farm:** Palanda, Zamora-Chinchipe / Finca Los Eucaliptos · **Producer:** Felipe Luzon
**Variety:** Typica Mejorado · **Process:** Washed (60+ hr wet ferment, greenhouse dried 15–20 days) · **Elevation:** 1600 m
**Agtron:** 76.5 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://every.coffee/roaster/thankfully-coffee/ecuador-felipe-luzon-mejorado
**Notes:** 2nd-gen grower, planted first trees at age 8. Southern Amazon Ecuador (Palanda = cocoa region). Notes: stone fruit, green grape, honey. Clarity-First likely.

## H&S Coffee Roasters — Kenya Gichathaini — SL28 Field Blend — Washed
**Country:** Kenya · **Region/Farm:** Mathira West, Nyeri County / Gichathaini Factory (Gikanda FCS) · **Producer:** Gikanda Farmers' Cooperative Society smallholders
**Variety:** SL28 field blend (SL28/SL34/Ruiru 11/Batian) · **Process:** Washed · **Elevation:** 1600–1900 m
**Agtron:** 77.8 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://hscoffeeroasters.com/
**Notes:** ⚠️ No product URL — H&S homepage. Ultralight roast, roasted Apr 25 2026. Notes: green apple, pomegranate, starfruit. H&S (Laramie WY) roasts light/very-light.

## Walnuts Coffee — Kenya Kiamwangi AA — Fully Washed
**Country:** Kenya · **Region/Farm:** Nyeri / Kiamwangi Factory (Iria-ini FCS) · **Producer:** Iria-ini Farmers' Cooperative Society smallholders
**Variety:** SL28, SL34, Ruiru 11 · **Process:** Fully Washed · **Elevation:** 1800 m
**Agtron:** 85.5 (Very light) · **Status:** Frozen (15g doses)
**URL:** https://walnutscoffee.com/
**Notes:** ⚠️ No product URL — Walnuts homepage. Notes: orange marmalade, blackcurrant, tamarind. Classic Nyeri washed.

## XLIII Coffee — Malemolência #1 — Daterra Masterpieces Auction 2025 — Brazil
**Country:** Brazil · **Region/Farm:** Cerrado Mineiro, Patrocínio / Fazenda Daterra · **Producer:** Daterra (Masterpieces auction lot)
**Variety:** Guarani (Aramosa hybrid family) · **Process:** Natural Anaerobic (62hr, native Brazilian yeast) · **Elevation:** ~1200 m
**Agtron:** 72.5 (Light) · **Status:** Frozen (15g doses)
**URL:** https://xliiicoffee.com/en/product/malemolencia-1-masterpiece-auction-2025/
**Notes:** XLIII Coffee (Da Nang, Vietnam). Masterpieces Auction 2025 lot. Notes: pistachios, green grape, melon. Guarani = climate-resilient Aramosa lineage (low caffeine relatives). Giesen W6A, extremely light. Aroma shifts pistachio/green grape/melon (hot) → strawberry/raspberry/melon (warm) → plum/pistachio/dark chocolate (cold); long finish, brandy-soaked cherry. Flavor-locked pack — peak 8–16 wks post-roast while sealed.

## SEY Coffee — Frank Aroste La Esperanza — Gesha — Washed — Peru
**Country:** Peru · **Region/Farm:** Santa Ana, Cusco / La Esperanza · **Producer:** Frank Aroste
**Variety:** Gesha · **Process:** Washed · **Elevation:** 2100 m
**Agtron:** pending · **Status:** Resting (agtron pending)
**URL:** https://www.seycoffee.com/products/2026-frank-aroste-la-esperanza-peru
**Notes:** Bay Area Coffee Club exclusive. Young producer, Gesha at extreme elevation, only 7 yrs planting. Notes: pomelo, jasmine, bergamot, melon. Clarity-First (high-alt washed Gesha).

## Coffee with Dongze — Hachi x Yunnan x Terroir Maximus (Brian Quan) — Precursor Amplification Natural 繁花 FanHua — China
**Country:** China · **Region/Farm:** The Nest (云顶筑巢庄园), Yunnan · **Producer:** Hachi Project x Terroir Maximus
**Variety:** Syrina (赛琳娜) · **Process:** Precursor Amplification Natural (繁花 FanHua) · **Elevation:** 1450–1600 m
**Agtron:** pending · **Status:** Resting (agtron pending)
**URL:** https://coffee-with-dongze.myshopify.com/products/hachi-x-yunnan-x-terroir-maximus-x-brian-quan-%E7%B9%81%E8%8A%B1-x-%E6%B5%81%E5%85%89-x-%E6%98%A0%E9%9B%AA
**Notes:** Brian Quan collab. One of 3 process variants (50g each). Notes: floral, roses, vanilla, pineapple, dried mango, berries, cinnamon, raisin. Hachi = Diego Bermudez x Allan Hartmann project.

## Coffee with Dongze — Hachi x Yunnan x Terroir Maximus (Brian Quan) — Enzyflow Honey 映雪 YinXue — China
**Country:** China · **Region/Farm:** The Nest (云顶筑巢庄园), Yunnan · **Producer:** Hachi Project x Terroir Maximus
**Variety:** Syrina (赛琳娜) · **Process:** Enzyflow Honey (映雪 YinXue) · **Elevation:** 1450–1600 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office; sibling LiuGuang read 86.9) · **Status:** Frozen (15g doses) · **Location:** Office (1 vial as of 2026-09-01)
**URL:** https://coffee-with-dongze.myshopify.com/products/hachi-x-yunnan-x-terroir-maximus-x-brian-quan-%E7%B9%81%E8%8A%B1-x-%E6%B5%81%E5%85%89-x-%E6%98%A0%E9%9B%AA
**Notes:** Brian Quan collab. One of 3 process variants (50g each). Notes: white flowers, citric, aloe, rock sugar, elegant, very clean. Front-loaded controlled enzyme stage before natural-style drying.

## Coffee with Dongze — Hachi x Yunnan x Terroir Maximus (Brian Quan) — Cascade Fermentation 流光 LiuGuang — China
**Country:** China · **Region/Farm:** The Nest (云顶筑巢庄园), Yunnan · **Producer:** Hachi Project x Terroir Maximus
**Variety:** Syrina (赛琳娜) · **Process:** Cascade Fermentation (流光 LiuGuang, multi-stage) · **Elevation:** 1450–1600 m
**Agtron:** 86.9 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://coffee-with-dongze.myshopify.com/products/hachi-x-yunnan-x-terroir-maximus-x-brian-quan-%E7%B9%81%E8%8A%B1-x-%E6%B5%81%E5%85%89-x-%E6%98%A0%E9%9B%AA
**Notes:** Brian Quan collab. One of 3 process variants (50g each). Notes: tropical fruits, papaya, champagne, bergamot, floral, grape, banana, perfume. Watch perfume ceiling on this one. Multi-stage sequential ferment.

## XLIII Coffee — Ziriguidum #2 — Daterra Masterpieces Auction 2025 — Brazil
**Country:** Brazil · **Region/Farm:** Cerrado Mineiro, Patrocínio / Fazenda Daterra · **Producer:** Daterra (Masterpieces auction lot)
**Variety:** Laurina (Bourbon Pointu — low caffeine) · **Process:** Natural · **Elevation:** 900–1200 m
**Agtron:** pending · **Status:** Resting (agtron pending)
**URL:** https://xliiicoffee.com/en/product/ziriguidum-2-masterpieces-auction-2025/
**Notes:** XLIII Coffee (Da Nang, Vietnam). Masterpieces Auction 2025, crop 2025, 250g. Giesen W6A, extremely light. Notes: cherry candy, red berries, raspberry; aroma shifts cherry/cola/ripe grape (hot) → cherry candy/raspberry/strawberry (warm) → pineapple/cinnamon/cacao nibs (cold). Sparkling phosphoric/malic acidity. Same Daterra Masterpieces auction as the XLIII Malemolência #1 Guarani lot. Flavor-locked pack — peak 8–16 wks post-roast while sealed.

## Hydrangea Coffee Roasters — Pink Bourbon — Washed — Finca Inmaculada (Fellow Farms Project)
**Country:** Colombia · **Region/Farm:** Valle del Cauca / Finca Inmaculada · **Producer:** The Holguin Family
**Variety:** Pink Bourbon · **Process:** Washed · **Elevation:** 1500–1700 m
**Agtron:** 83.2 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://hydrangea.coffee/products/pink-bourbon-washed-finca-inmaculada-fellow-farms-project
**Notes:** Fellow Farms Project. Notes: hibiscus, plum, lime. Sold out / archived at roaster.

## Hydrangea Coffee Roasters — Sudan Rume — Natural — Finca Las Margaritas (CGLE)
**Country:** Colombia · **Region/Farm:** Valle del Cauca / Finca Las Margaritas (Café Granja La Esperanza) · **Producer:** Rigoberto & Luis Eduardo Herrera (CGLE)
**Variety:** Sudan Rume · **Process:** Natural · **Elevation:** 1570–1850 m
**Agtron:** 80.4 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://hydrangea.coffee/products/sudan-rume-natural-cafe-granja-la-esperanza
**Notes:** Notes: cherry, bergamot flowers, papaya — bright/perfumed, layered fruit, clean finish. CGLE Las Margaritas (rare/high-end varieties). Region normalized to Valle del Cauca — Hydrangea's bag labels this lot "Cauca," but its CGLE siblings (Natural XO, Hybrid Washed) + the Special Guests CGLE entry confirm Valle del Cauca as canonical. Sold out / archived.

## Hydrangea Coffee Roasters — Gesha — Washed 507NWS — Finca Nuguo
**Country:** Panama · **Region/Farm:** Jurutungo, Chiriquí / Finca Nuguo · **Producer:** José "Pocho" Gallardo
**Variety:** Gesha · **Process:** Washed (507NWS) · **Elevation:** 1800–1950 m
**Agtron:** 72.9 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://hydrangea.coffee/products/gesha-washed-finca-nuguo
**Notes:** 507NWS lot. Fermented pulped 48hr at Nuguo, then dried in a controlled room in David (from Feb 21, 22°C). Notes: bergamot, white peach, jasmine. Sold out / archived.

## Hydrangea Coffee Roasters — Sudan Rume — Natural XO — Finca Las Margaritas (CGLE)
**Country:** Colombia · **Region/Farm:** Valle del Cauca / Finca Las Margaritas (Café Granja La Esperanza) · **Producer:** Rigoberto & Luis Eduardo Herrera (CGLE)
**Variety:** Sudan Rume · **Process:** Natural "XO" (extended natural — flotation + Brix-gated, 70hr GrainPro ferment rotated every 5hr) · **Elevation:** 1570–1850 m
**Agtron:** 67.0 (Medium light color) · **Status:** Frozen (15g doses)
**URL:** https://hydrangea.coffee/products/sudan-rume-natural-xo-las-margaritas-cafe-granja-la-esperanza
**Notes:** First Sudan Rume offered in CGLE's XO style. Notes: violet, strawberry, sangria — wine-like structure. Same farm as the plain Natural and Hybrid Washed CGLE Sudan Rume lots. Sold out / archived.

## Hydrangea Coffee Roasters — Sudan Rume — Hybrid Washed — Finca Las Margaritas (CGLE)
**Country:** Colombia · **Region/Farm:** Valle del Cauca / Finca Las Margaritas (Café Granja La Esperanza) · **Producer:** Rigoberto & Luis Eduardo Herrera (CGLE)
**Variety:** Sudan Rume · **Process:** Hybrid Washed (14hr open-tank → 18hr oxygen-free → depulp → 24hr aerobic → washed; mechanical silo dry 3–5 days at 38°C) · **Elevation:** 1570–1850 m
**Agtron:** 80.9 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://hydrangea.coffee/products/cgle-sudan-rume-hw
**Notes:** Staged-ferment washed — keeps washed cleanliness with added aromatic depth. Notes: bergamot, blue lilac, mango. Same farm as the plain Natural and Natural XO CGLE Sudan Rume lots. Sold out / archived.

## Airworks / September Coffee — Abel Salinas Ecuador Mejorado Washed
**Country:** Ecuador · **Region/Farm:** Saraguro, Loja / Finca Arashi · **Producer:** Abel Salinas
**Variety:** Typica Mejorado · **Process:** Washed (depulped at peak ripeness → 24hr dry ferment → washed → ~15-day dry) · **Elevation:** 1900 m
**Agtron:** 81.7 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://september.coffee/en-us/products/abel-salinas-ecuador-washed-mejorado-2026
**Notes:** 2026 release (harvest late 2025 — September's 3rd consecutive year with Abel). Roaster notes: peach, plum, oolong tea, fresh lemon — light body, clean finish. Abel Salinas = Cup of Excellence winner, first-gen grower; Finca Arashi (Saraguro), 7ha / ~22,000 trees, mostly Typica Mejorado (also Sidra + H1). Mejorado = Bourbon × Ethiopian Landrace cross. Importer: The Coffee Quest ($26.07/kg). Light roast. Clarity-First likely (clean washed Mejorado).

## Airworks / Still — Komothai Kanake (Red Earth)
**Country:** Kenya · **Region/Farm:** Kiambu County / Komothai (Kanake) · **Producer:** —
**Variety:** SL28, SL34, Ruiru 11, Batian · **Process:** Washed
**Agtron:** 71.6 (Light color) · **Status:** Frozen (15g doses)
**Notes:** ⚠️ No product URL / sparse spec (producer + elevation pending) — enrich when available. "Red Earth" lot, N.04, roasted by Still (bag: STILL & AIRWORKS; not on stillcoffeeroasters.com). Roasted 24/05/26. Roaster notes: blackcurrant, grape, berries, hibiscus, black tea, apricot. Clarity-First likely (traditional Kenyan washed SL blend).

## Big Sur Coffee — Ethiopia Washed Faysel Abdosh Single Farm Premium — Guji Shakisso
**Country:** Ethiopia · **Region/Farm:** Welabo, Oddo Shakisso, Guji / Faysel Abdosh Single Farm · **Producer:** Testi Specialty Coffee (Faysel Abdosh)
**Variety:** Ethiopian Heirloom · **Process:** Washed (flotation → depulp → 36hr wet ferment → 21-day slow shade-dry on raised beds under black nets) · **Elevation:** 2100 m
**Agtron:** 78.4 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://bigsurcafe.com/products/25-26-new-season-ethiopia-washed-faysel-abdosh-single-farm-premium-150g
**Notes:** Harvest Dec 11 2025. Notes: white florals, citrus, bergamot, peach. Testi Single Farm Project (launched 2025) — centerpiece of the Private Collection Auction Series; clean/transparent/elegant. Same producer (Faysel Abdosh / Testi) as the Big Sur Triple Fermentation + Sewda + Gara Agena lots — comparison family. Clarity-First (washed heirloom).

## SEY Coffee × Bay Area Coffee Club — Frank Aroste — Washed Gesha — Peru
**Country:** Peru · **Region/Farm:** Santa Ana, Cusco · **Producer:** Frank Aroste
**Variety:** Gesha · **Process:** Washed · **Elevation:** 2100 m
**Agtron:** 77.5 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://www.instagram.com/p/DYGUnk6CTqo/
**Notes:** ⚠️ No web-store page — Bay Area Coffee Club exclusive collab (Instagram only). Very young producer, small extreme-elevation Gesha garden. Harvest Nov 2025. Farm gate $25.26/kg green. Notes: pomelo, jasmine, bergamot, melon. Second Cusco Gesha in inventory (cf. Prodigal Caminos del Inka).

## Loquat Coffee — Lost Origin Maya 317 Yeast Natural Geisha Tri-Up Lot
**Country:** Panama · **Region/Farm:** Boquete, Chiriquí · **Producer:** Fran Zeimetz (processed by Lost Origin × Tri-Up)
**Variety:** Gesha · **Process:** Yeast Inoculation Natural (LOY-011, 8-day sealed tank, 32-day cold-room dry) · **Elevation:** 1550 m
**Agtron:** 74.9 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://www.loquatcoffee.com/product/lost-origin-maya-317-yeast-natural-geisha-tri-up-lot-20g-/KFJV2IYZ2A63G5UJBCCMYPZF
**Notes:** Roaster renamed Kumquat → Loquat Coffee (entry updated 2026-08-21: dosed + frozen, Agtron 74.9). Ordered 2026-07-24, 20g bag, $35. Roasted 2026-07-08 — already ~16 days rest at order; cup promptly on arrival. Named use: PEER CUP REFERENCE for green lot PAN-LOSTORIGIN-MAYA-TRIUP-YEAST-NAT-2026 (1kg, 2 V-sets planned) — taste the intended expression + run the temperature-swing read before V1 design. Same lot family as Martin Wölfl's WBC 2025 win. Notes: quince, grape, orange blossom, mango.

## Loquat Coffee — Honduras Arturo Paz Dark Room Geisha Natural
**Country:** Honduras · **Region/Farm:** Santa Bárbara · **Producer:** Arturo Paz
**Variety:** Gesha · **Process:** Natural (Dark Room Dried) · **Elevation:** 1700 m
**Agtron:** 69.5 (Medium-light color) · **Status:** Frozen (15g doses)
**URL:** https://www.loquatcoffee.com/product/honduras-arturo-paz-dark-room-geisha-natural/3BKTK7FLQUJ2HXMOAL4HGTBM
**Notes:** Roaster renamed Kumquat → Loquat Coffee (entry updated 2026-08-21: dosed + frozen, Agtron 69.5). Ordered 2026-07-24. Roasted 2026-07-24 — fresh off the roaster; needs full rest before reading anything from it. Named use: PEER CUP REFERENCE for green lot HND-ARTUROPAZ-GESHA-DRD-NAT-2026 (1kg, non-Panama portability test). Notes: mango, nectarine, blackberry, lemongrass.

## Apollon's Gold — Kianyangi (Kenya Embu Washed)
**Country:** Kenya · **Region/Farm:** Embu / Kianyangi washing station · **Producer:** Murue Cooperative
**Variety:** SL28, SL34 · **Process:** Washed · **Elevation:** 1800 m
**Agtron:** 69.2 (Medium-light color) · **Status:** Frozen (15g doses)
**URL:** https://shop.apollons-gold.com/products/kibingo-copy
**Notes:** Omni roast (Apollon's Gold, Tokyo). Roaster notes: orange, blackcurrant, rambutan. Recommended ratio 1:17-18; degas min 30 days, peaks ~45 days. Shop slug says "kibingo-copy" but the page is Kianyangi. Clarity-First likely (washed Kenyan SL).

## Apollon's Gold — La Isla (Costa Rica ETH47 Red Honey)
**Country:** Costa Rica · **Region/Farm:** West Valley / La Isla · **Producer:** Cafe Ar Bar (Alietta family)
**Variety:** ETH47 · **Process:** Red honey · **Elevation:** 1390 m
**Agtron:** 75.5 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://shop.apollons-gold.com/products/la-isla-1
**Notes:** Omni roast. Roaster notes: peach, honeysuckle, clementine, melon — "vibrant, mouthwatering" juicy peach + elegant florals. Degas 30-50 days post-roast. ETH47 = Ethiopian-landrace-derived cultivar grown in Costa Rica.

## H&S Coffee Roasters — 2026 Colombia Efren Rodriguez — Washed
**Country:** Colombia · **Region/Farm:** Gigante, Huila / Finca El Paraiso · **Producer:** Efren Rodriguez
**Variety:** Pink Bourbon · **Process:** Washed · **Elevation:** — (not listed)
**Agtron:** 89.8 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://hscoffeeroasters.com/blogs/coffee-archive/2026-colombia-efren-rodriguez
**Notes:** Bag label: "EFREN RODRIGUEZ PINK BOURBON WASHED", roasted 2026-06-25 (Laramie WY), 100g — bag is authoritative over the web page, whose info block wrongly says "Ernedis Rodriguez / Caturra field blend". Very light (89.8 — lightest in inventory class). Roaster notes: red apple, rhubarb, orange blossom; malic acidity, taffy/jammy sweetness, floral finish. Rest 40+ days recommended. Roaster's reference brew: 22.08% EY / 1.33 TDS. Importer: Coffee Quest. Clarity-First likely; expect high-extraction tolerance at this color.

## Big Sur Coffee — 26 New Season Colombia Huila Washed Pink Bourbon Pure Bloom
**Country:** Colombia · **Region/Farm:** San Agustín, Huila · **Producer:** San Agustín Crop Management
**Variety:** Pink Bourbon · **Process:** Washed · **Elevation:** 1740 m
**Agtron:** 83.6 (Very light color) · **Status:** Frozen (15g doses)
**URL:** https://bigsurcafe.com/products/26-new-season-colombia-huila-washed-pink-bourbon-pure-bloom-150g
**Notes:** Harvest Jan 2026, 150g bag, $19. Roaster notes: roselle, honey tangerine, red berries, aged tangerine peel, red bean paste. Second very-light washed Pink Bourbon alongside the H&S Efren Rodriguez — comparison pair (83.6 vs 89.8).

## Loquat Coffee — Esmeralda Pinto 3NC Nano Geisha Natural
**Country:** Panama · **Region/Farm:** Boquete, Chiriquí / Hacienda La Esmeralda (Pinto 3NC Nano lot) · **Producer:** Peterson Family
**Variety:** Gesha · **Process:** Cold Room Dried Natural · **Elevation:** 2200 m
**Agtron:** (not measured — only 20g, insufficient for a reading) · **Status:** Frozen (15g doses)
**URL:** https://beanhoard.com/roaster/loquat-coffee/esmeralda-pinto-3nc-nano-geisha-natural-20g-last-batch
**Notes:** 20g last-batch bag, $39, crop 2025. Roaster notes: hawthorn, saffron, blood orange — layered, transparent. Sibling Esmeralda entries at Hydrangea (El Velo Gesha natural / SL34 natural) for Peterson-family comparison. Treat Agtron as unknown at brew time; sibling Loquat naturals read 74.9 / 76.3.

## Loquat Coffee — Esther Kim 2026 WBrC Competition Coffee
**Country:** Panama · **Region/Farm:** Lost Origin (Digna Nuñez 253) + Los Cenizos (two-lot blend) · **Producer:** Lost Origin / Los Cenizos
**Variety:** Gesha · **Process:** Yeast Inoculation Natural + Honey (blend) · **Elevation:** 1450 m + 1900 m
**Agtron:** 76.3 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://beanhoard.com/roaster/loquat-coffee/esther-kim-2026-wbrc-competition-coffee-20g-last-batch
**Notes:** 20g last-batch bag, $40, crop 2026, roasted 2026-07-09. Esther Kim's WBrC 2026 (Brussels) competition coffee — placed 10th. Roaster notes: pineapple, strawberry, lemonade, orange blossom. WBC corpus check: pull Esther Kim's 2026 routine/recipe before brewing. Same Lost Origin family as the Maya 317 Tri-Up lot.

## Moonwake Coffee Roasters — Deiro Garcia Finca Lord Voldemort — Yeast Inoculated Ombligon — Colombia
**Country:** Colombia · **Region/Farm:** Pitalito, Huila / Finca Lord Voldemort · **Producer:** Deiro García Botina
**Variety:** Ombligon · **Process:** Anaerobic Washed (36h oxidation → sealed with watermelon substrate + Saccharomyces cerevisiae yeast, 48h to pH ~3.5) · **Elevation:** 1800 m
**Agtron:** 77.7 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://moonwakecoffeeroasters.com/products/deiro-garcia-finca-lord-voldemort-yeast-inoculated-ombligon-colombia
**Notes:** Repeat purchase — new bag of a previously-inventoried coffee. Rest 2–3 wks (Moonwake). Notes: crown melon, melona bar, cantaloupe. Deiro = former microbiologist, own yeast/fruit cultures; same farm as the Panela Yeast Washed Caturra Chiroso lot.

## Moonwake Coffee Roasters — La Dinastia Wilder Lazo — Lemongrass Yellow Honey Gesha — Colombia
**Country:** Colombia · **Region/Farm:** Huila / La Dinastía · **Producer:** Wilder Lazo
**Variety:** Geisha · **Process:** Yellow Honey (floated, 36hr in-cherry dry ferment, depulped, dried) · **Elevation:** 1480–1550 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (0 vials as of 2026-10-20 (RP10 T2 consumed all 8))
**URL:** https://moonwakecoffeeroasters.com/products/la-dinastia-wilder-lazo-lemongrass-yellow-honey-gesha-colombia
**Notes:** Rest 2–3 wks (Moonwake). Notes: lemongrass, dried apricot, tangerine, jasmine. Lemongrass character came via equipment cross-contamination, not direct fermentation. Same producer as the Robert Asami 300hr Anaerobic Washed Gesha. Optimized brew locked 2026-09-24 in ONE cup (Balanced Intensity lower edge, SWORKS Restricted-main + Dial 6 finish, EG-1 6.3 / ~95°C, [brew 23b48be7](https://www.latentcoffee.com/brews/23b48be7-064b-4e47-9440-029e105b0cb3)) — RP9 Track 3 fractionation control; remaining vials reserved for the research track. Lived recipe: 45g bloom Dial 0 ~30s -> P1 to 150g Dial 5 -> P2 to 240g Dial 5, Dial 6 at 240g in, to dry bed (no flush). Cup: dried apricot, jasmine, honey, green tea with a lemongrass bite; peaks cool. RP9 T3 verdict (2026-10-01, blind ×2 incl. matched TDS): full cup wins - does NOT reward fraction selection. The bloom carries the lemongrass signature; don't cut it. Apax 1+1 cup-dose is load-bearing for sweetness on this coffee.

## Moonwake Coffee Roasters — Tabaco Pata Juanito Navarro — Washed SL9 — Peru
**Country:** Peru · **Region/Farm:** Inkawasi, Cusco / Tabaco Pata · **Producer:** Juanito Navarro
**Variety:** SL9 · **Process:** Washed · **Elevation:** 2280 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (1 vial as of 2026-10-05 (operator physical count))
**URL:** https://moonwakecoffeeroasters.com/products/tabaco-pata-juanito-navarro-washed-sl9-peru
**Notes:** Rest 4–6 wks (Moonwake). Notes: hawthorn tanghulu, nectarine, cranberry. Volcanic mineral-rich soil, shade-grown at exceptional altitude. Optimized brew locked 2026-09-14 in ONE cup (Latent house style on the SWORKS valve, 0→5→5→6-at-end; record corrected 2026-10-06 from "Graduated Taper", [brew 10c46241](https://www.latentcoffee.com/brews/10c46241-00d0-40fb-8c7e-54fb32e4f97e)) — RP9 Track 2 fractionation control; remaining vials reserved for the research track. 11 vials as of 2026-09-14; physical count at RP9 T2 Step 0 found 15, not 11 (shared-freezer drift, P9-AI-3); track consumed 6 -> ~9 vials as of 2026-09-23. RP9 T2 verdict (2026-09-23, blind ×2): bloom-cut preferred - discard the bloom fraction (~10% of cup mass; swap cup at the ~0:30 bloom drain), keep pours 1+2 in full. Full cup reads pungent/astringent by comparison; bloom-cut reads clear, crisp, elegant. Lived recipe: 45g bloom Dial 0 drain ~0:30 -> P1 to 150g Dial 5 -> P2 to 240g Dial 5, Dial 6 at 240g in, to dry bed (no flush).

## Ordinary Coffee Roasters — Gakenke — Washed Bourbon — Burundi
**Country:** Burundi · **Region/Farm:** Kayanza Province / Gakenke Washing Station (est. 1991) · **Producer:** Gakenke Washing Station (2,667 smallholders)
**Variety:** Bourbon · **Process:** Washed (same-day depulp, 12–24h ferment, raised-bed dried ~20 days) · **Elevation:** 1650–1950 m
**Agtron:** 72.7 (Light color) · **Status:** Frozen (15g doses)
**URL:** https://shop.ordinarycoffeeroasters.com/products/gakenke-burundi-washed-bourbon
**Notes:** Roaster: Ordinary Coffee Roasters, Frankfurt. Notes: gooseberry acidity, nectarine, lavender aromatics, vanilla sweetness; silky tea-like mouthfeel, crystalline finish.

## MAME — La Palma y El Tucán Geisha Natural (Brian Quan Competition Expression)
**Country:** Colombia · **Region/Farm:** Cundinamarca / La Palma y El Tucán · **Producer:** Felipe Sardi
**Variety:** Geisha · **Process:** Natural · **Elevation:** 1400–1800 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (4 vials as of 2026-09-11)
**URL:** — (no product page; MAME Competition Expressions, "Roasted for MAME Partners")
**Notes:** MAME × Brian Quan competition series, co-produced with Picolot. Roasted 14.8.2026 for filter. 60g bag → 4×15g vials. Notes: blueberry, strawberry, white tea. $27.00 paid ($30 less MAMEBEANS discount).

## MAME — Janson Lot 1035 Geisha Anaerobic (Brian Quan Competition Expression)
**Country:** Panama · **Region/Farm:** Los Alpes / Lot 1035 · **Producer:** Kai Janson
**Variety:** Geisha · **Process:** Anaerobic Natural (4 days) · **Elevation:** 1600–1800 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (4 vials as of 2026-09-11)
**URL:** — (no product page; MAME Competition Expressions, "Roasted for MAME Partners")
**Notes:** MAME × Brian Quan competition series, co-produced with Picolot. Roasted 14.8.2026 for filter. 60g bag → 4×15g vials. Notes: raspberry, strawberry, red wine. $40.50 paid ($45 less MAMEBEANS discount).

## MAME — Abu Lot 3345 Geisha Natural (Brian Quan Competition Expression)
**Country:** Panama · **Region/Farm:** Abu Coffee / Lot 3345 · **Producer:** José Luttrell
**Variety:** Geisha · **Process:** Natural · **Elevation:** 1550 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (4 vials as of 2026-09-11)
**URL:** — (no product page; MAME Competition Expressions, "Roasted for MAME Partners")
**Notes:** MAME × Brian Quan competition series, co-produced with Picolot. Roasted 14.8.2026 for filter. 60g bag → 4×15g vials. Notes: blueberry, strawberry, tropical. $40.50 paid ($45 less MAMEBEANS discount).

## MAME — Auromar Lot 3 Geisha Washed (Brian Quan Competition Expression)
**Country:** Panama · **Region/Farm:** Finca la Aurora / Lot 3 · **Producer:** Roberto Brenes
**Variety:** Geisha · **Process:** Washed · **Elevation:** 1570–1770 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (4 vials as of 2026-09-11)
**URL:** — (no product page; MAME Competition Expressions, "Roasted for MAME Partners")
**Notes:** MAME × Brian Quan competition series, co-produced with Picolot. Roasted 14.8.2026 for filter. 60g bag → 4×15g vials. Notes: jasmine, mandarin, silky. $45.00 (no discount shown).

## MAME — Mi Finquita Geisha Natural Wine Globe (Brian Quan Competition Expression)
**Country:** Panama · **Region/Farm:** Los Pozos, Tierras Altas, Chiriquí / Mi Finquita · **Producer:** Ratibor Hartmann
**Variety:** Geisha · **Process:** Natural Wine Globe · **Elevation:** 1650–1900 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (4 vials as of 2026-09-11)
**URL:** — (no product page; MAME Competition Expressions, "Roasted for MAME Partners")
**Notes:** MAME × Brian Quan competition series, co-produced with Picolot. Roasted 14.8.2026 for filter. 60g bag → 4×15g vials. Notes: berries, pineapple, winey. $40.50 paid ($45 less MAMEBEANS discount). Same farm/producer as the Substance Café Mi Finquita Geisha Washed entry.

## Picolot — S201 Overture: Tower — Elida Estate Torre Gesha Natural DRD
**Country:** Panama · **Region/Farm:** Alto Quiel, Boquete, Chiriquí / Elida Estate (Torre parcel) · **Producer:** Lamastus Family Estates
**Variety:** Gesha · **Process:** DRD Natural · **Elevation:** 1785–1835 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (12 vials as of 2026-09-11)
**URL:** https://picolot.shop/products/s201-overture-tower-elida-estate-torre-gesha-natural-drd
**Notes:** Rest 45–60 days recommended. 94-pt lot, 20 kg. Torre parcel = repeat Best of Panama champion; Elida = Panama's highest coffee farm. Notes: yellow mango, jackfruit over honey, rose apple, jasmine, blue florals. Third Elida lot in inventory (Aguacatillo 2100, Lovely Vuelta).

## Picolot — S203 Agricola Geisha 36-hr CF Ox Natural
**Country:** Panama · **Region/Farm:** Boquete hills / Agricola Geisha · **Producer:** Manuel Barsallo (farm of Gonzalo & Yrma Palenzuela)
**Variety:** Geisha · **Process:** Natural (36hr cold oxidation, 29-day dry) · **Elevation:** — (Boquete hills, bajareque mist path)
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (10 vials counted at RP10 T3 Step 0; 5 brews x 20 g used; 50 g remains as of 2026-11-30 (RP10 T3 close; operator to confirm vial state); remainder reserved for the RP10 research track)
**Brew:** [87689687](https://www.latentcoffee.com/brews/87689687-90d8-41cd-8f82-7f802e1075f0) — Latent house style exactly (0 → 5 → 5 → 6 at end), 6.5 / 93°C / 45 s bloom, locked at 2 cups as the RP10 Track 3 control
**URL:** https://picolot.shop/products/s203-agricola-geisha-ox-natural
**Notes:** 2025 Best of Panama award winner (3rd place, second year of production). Harvested at 15 Brix; shade-grown under plantain + avocado. 5 kg green lot. Notes: peach, white grape, kiwi, juicy, cold eucalyptus line.

## Regalia — Fermentation Project: Mechanically Demucilaged
**Country:** Guatemala · **Region/Farm:** Antigua Valley / Finca San Miguel Urias · **Producer:** Hector and Lilian Leal
**Variety:** ~85% Caturra, ~15% H1, <1% Bourbon · **Process:** Mechanically Demucilaged (no fermentation — control) · **Elevation:** 1460–1540 m
**Agtron:** pending · **Status:** Resting
**URL:** https://regaliacoffee.com/products/pre-sale-james-hoffmann-fermentation-project-x-regalia
**Notes:** James Hoffmann × Lucia Solis Fermentation Project (thefermentationproject.com) × Regalia. 100g bag, roasted 2026-09-01; global tasting event 2026-10-03. Control of the 4-process set — same lot as the Wild / Lactobacillus / Yeast entries; profile reflects only genetics + growing practices. Matching green version in green inventory (Sweet Maria's set).

## Regalia — Fermentation Project: Wild Fermentation
**Country:** Guatemala · **Region/Farm:** Antigua Valley / Finca San Miguel Urias · **Producer:** Hector and Lilian Leal
**Variety:** ~85% Caturra, ~15% H1, <1% Bourbon · **Process:** Wild Fermentation (48h submerged, local wild microbes) · **Elevation:** 1460–1540 m
**Agtron:** pending · **Status:** Resting
**URL:** https://regaliacoffee.com/products/pre-sale-james-hoffmann-fermentation-project-x-regalia
**Notes:** James Hoffmann × Lucia Solis Fermentation Project × Regalia. 100g bag, roasted 2026-09-01; global tasting 2026-10-03. Traditional method of the 4-process set — mucilage removed by local microbe population. Same lot as the other 3 entries. Matching green version in green inventory (Sweet Maria's set).

## Regalia — Fermentation Project: Lactobacillus Inoculated
**Country:** Guatemala · **Region/Farm:** Antigua Valley / Finca San Miguel Urias · **Producer:** Hector and Lilian Leal
**Variety:** ~85% Caturra, ~15% H1, <1% Bourbon · **Process:** Lactobacillus Inoculated Fermentation (48h submerged) · **Elevation:** 1460–1540 m
**Agtron:** pending · **Status:** Resting
**URL:** https://regaliacoffee.com/products/pre-sale-james-hoffmann-fermentation-project-x-regalia
**Notes:** James Hoffmann × Lucia Solis Fermentation Project × Regalia. 100g bag, roasted 2026-09-01; global tasting 2026-10-03. Bacteria arm of the 4-process set — enhanced organic-acid production; expect brightness + complexity vs the control. Same lot as the other 3 entries. Matching green version in green inventory (Sweet Maria's set).

## Regalia — Fermentation Project: Yeast Inoculated
**Country:** Guatemala · **Region/Farm:** Antigua Valley / Finca San Miguel Urias · **Producer:** Hector and Lilian Leal
**Variety:** ~85% Caturra, ~15% H1, <1% Bourbon · **Process:** Yeast Inoculated Fermentation (48h submerged, saccharomyces) · **Elevation:** 1460–1540 m
**Agtron:** pending · **Status:** Resting
**URL:** https://regaliacoffee.com/products/pre-sale-james-hoffmann-fermentation-project-x-regalia
**Notes:** James Hoffmann × Lucia Solis Fermentation Project × Regalia. 100g bag, roasted 2026-09-01; global tasting 2026-10-03. Yeast arm of the 4-process set — enhanced flavor-precursor production; expect body + complexity vs the control. Same lot as the other 3 entries. Matching green version in green inventory (Sweet Maria's set).

## Archers — Panama Adaura Coffee Catuai Natural
**Country:** Panama · **Region/Farm:** El Salto, Boquete / Finca Lorayne · **Producer:** Marcus Jovanny Duran (Adaura Coffee)
**Variety:** Catuai · **Process:** Natural · **Elevation:** 1630–1700 m
**Agtron:** 73.3 (light) · **Status:** Frozen (15g doses)
**URL:** https://archerscoffee.com/products/panama-adaura-coffee-catuai-natural
**Notes:** Roaster notes: blueberry, dark plum, mango, red grapes. Farm leader Edwin Rosas; Adaura took Best of Panama 2024 1st (Geisha Washed) + 7th (Geisha Natural). Roaster scales: fermentation 3/5, sweetness 5/5, acidity 2/5, roast 2/5.

## One Half — Malaysia MY Liberica Lot 004 JH Natural (Filter)
**Country:** Malaysia · **Region/Farm:** Kulai, Johor · **Producer:** Jason Liew
**Variety:** Liberica · **Process:** JH Natural · **Elevation:** 26–30 m
**Agtron:** 83.3 (very light) · **Status:** Frozen (15g doses)
**URL:** https://www.onehalfcoffee.com/products/malaysia-my-liberica-lot-004-jh-natural-filter
**Notes:** Roaster notes: root beer, tropical fruit punch, raspberry candy, rambutan, longan, sarsi. Lowland Malaysian Liberica — rare species datapoint. 100g bag.

## CoE Farm Directory — El Limo Honduras 2026 (Exotic #8)
**Country:** Honduras · **Region/Farm:** Santa Barbara / El Limo · **Producer:** Alma Aydee Pineda Alvarado
**Variety:** Geisha · **Process:** Washed · **Elevation:** not listed (~1400–1700 m estimate — Santa Barbara Geisha zone)
**Agtron:** 62.9 (medium light) · **Status:** Frozen (15g doses)
**URL:** https://farmdirectory.cupofexcellence.org/listing/8-el-limo-honduras-2026-honduras-exotic/
**Notes:** CoE 2026 Honduras Exotic rank 8, 87.82. Elevation not in the listing; the estimate is regional, not farm-confirmed. Descriptors: melon, chocolate, mandarin orange, brown sugar, delicate, clean; black tea, bergamot, citrus, caramel, stone fruit.

## CoE Farm Directory — La Bandera Costa Rica 2026 (#5)
**Country:** Costa Rica · **Region/Farm:** Los Santos / Finca La Bandera · **Producer:** Diego Hidalgo Umana
**Variety:** Geisha · **Process:** Washed · **Elevation:** 1900 m
**Agtron:** 64.2 (medium light) · **Status:** Frozen (15g doses)
**URL:** https://farmdirectory.cupofexcellence.org/listing/5-la-bandera-rica-2026-wet/
**Notes:** CoE 2026 Costa Rica rank 5, 88.89. Descriptors: silky creamy body; lemon, mandarin, orange, floral, black tea; sweet juicy acidity.

## CoE Farm Directory — Rosma Guatemala 2026 (Exotic Washed #9)
**Country:** Guatemala · **Region/Farm:** San Pedro Necta, Huehuetenango / Finca Rosma · **Producer:** Angel Alejandro Morales de la Pena
**Variety:** Geisha · **Process:** Washed · **Elevation:** 1494–1829 m
**Agtron:** 61.8 (medium light) · **Status:** Frozen (15g doses)
**URL:** https://farmdirectory.cupofexcellence.org/listing/9-rosma-guatemala-2026-exotic-washed/
**Notes:** CoE 2026 Guatemala Exotic Washed rank 9, 87.71. Ecological wet mill; heritage Bourbon plantings alongside newer cultivars.

## CoE Farm Directory — Finca El Izote Mexico 2026 (#1)
**Country:** Mexico · **Region/Farm:** San Pablo Coapan, Naolinco, Veracruz / Finca El Izote · **Producer:** Kathia de Jesus Loeza Merino
**Variety:** Geisha · **Process:** Honey · **Elevation:** 1350 m
**Agtron:** 52.1 (medium) · **Status:** Frozen (15g doses)
**URL:** https://farmdirectory.cupofexcellence.org/listing/1-finca-el-izote-mexico-2026-dry/
**Notes:** CoE 2026 Mexico 1st place, 91.03. Descriptors: intense jasmine florals, crisp bergamot, succulent peach, vibrant acidity, prolonged honeyed sweetness. Darkest of the CoE set at 52.1.

## CoE Farm Directory — Cooperativa Solidaridad Nicaragua 2026 (#11)
**Country:** Nicaragua · **Region/Farm:** Matagalpa / Cooperativa Solidaridad · **Producer:** Jose Ramon Jarquin
**Variety:** Maracaturra · **Process:** Washed · **Elevation:** 1350 m
**Agtron:** 64.6 (medium light) · **Status:** Frozen (15g doses)
**URL:** https://farmdirectory.cupofexcellence.org/listing/11-cooperativa-solidaridad-nicaragua-2026-wet/
**Notes:** CoE 2026 Nicaragua rank 11, 87.00. Maracaturra CONFIRMED (bag label + ACE nicaragua-2026 winners list both say Maracaturra; the farm-directory page's Maragogype is the outlier). Bag names Jose Ramon Jarquin; ACE winners list names Byron Antonio Sanchez as the farmer for the rank-11 lot — co-op lot, both kept on record. Producer placed 2nd in category in 2025.

## CoE Farm Directory — Finca Mileydi El Salvador 2026 (#7)
**Country:** El Salvador · **Region/Farm:** Metapan, Santa Ana / Finca Mileydi · **Producer:** Norelvia Elias
**Variety:** Bourbon 70% / Typica 30% · **Process:** Semi-Washed · **Elevation:** 1350 m
**Agtron:** 58.5 (medium) · **Status:** Frozen (15g doses)
**URL:** https://farmdirectory.cupofexcellence.org/listing/7-mileydi-el-salvador-2026-wet/
**Notes:** CoE 2026 El Salvador rank 7, 88.35. Operator says Bourbon 70% / Typica 30%; CoE listing page says Pacamara — operator value kept, verify at brew time. Farm has CoE recognition in 2021 + 2023.

## Moonwake — Finca Anaya Sergio Aranda Gomez Cinnamon Sugarcane Tabi
**Country:** Colombia · **Region/Farm:** Acevedo, Huila / Finca Anaya · **Producer:** Sergio Aranda Gomez
**Variety:** Tabi · **Process:** Cinnamon + Sugarcane Inoculated Anaerobic · **Elevation:** 1600 m
**Agtron:** pending (frozen unmeasured — no CM-200 at office) · **Status:** Frozen (15g doses) · **Location:** Office (11+ vials as of 2026-10-07)
**URL:** https://moonwakecoffeeroasters.com/products/finca-anaya-sergio-aranda-gomez-cinnamon-sugarcane-tabi-colombia
**Brew:** [bc003865](https://www.latentcoffee.com/brews/bc003865-eb58-4d88-a356-47cf16276e06) — Latent house style (0 → 5 → 5 → 6 at end), 6.5 / 93°C / 45 s bloom, split pour; the 1:10 concentrate read too coconut-forward and perfumy, the reconstructed full 240 g cup is the keeper. Recorded as-is after one cup; next pass shortens the bloom steep slightly.
**Notes:** Roaster notes: coconut flakes, pineapple cake, strawberry milkshake. Process: 24h oxidation → 48h yeast/cinnamon/sugarcane pre-ferment → 72h anaerobic → thermal shock → 12-day drying. Roaster recommends 2-3 week rest.

## Moonwake — La Laja James Fernández Mosto Thermal Shock Natural Pink Bourbon
**Country:** Colombia · **Region/Farm:** Cauca / La Laja · **Producer:** James Fernández
**Variety:** Pink Bourbon · **Process:** Mosto Thermal Shock Natural · **Elevation:** 1750 m
**Agtron:** pending · **Status:** Resting · **Location:** Office (2 × 227 g bags = 454 g, ~30 doses, not yet dosed as of 2026-11-16)
**URL:** https://moonwakecoffeeroasters.com/products/la-laja-james-fernandez-mosto-thermal-shock-natural-pink-bourbon-colombia
**Notes:** Light roast. Roaster notes: black cherry ice cream, pineapple, ume. Process: vinegar disinfection → 24h aerobic → float + hand sort → 120h with mosto inoculum → wort removed, 60h re-inoculation with fresh mucilage + brown sugar → thermal shock (50°C water 30 min, cold water 15 min) → 6-day solar drying. Roasted 2026-11-10. Roaster recommends 3-4 week rest; operator resting until 2026-12-08 (4 weeks). Two bags bought for the office.
