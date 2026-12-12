# AeroPress Championship 2027 Prep - Track 4: The Judging Window

*Research Project #10 (RP10) - AeroPress Championship 2027 Prep · OFFICE LANE, third occupant*
**Status:** SCOPED 2026-12-08 - coffee, thermometer and second-pass decision operator-signed; sitting design Coordinator-drafted. **GATED on the coffee arriving and its `/brew` dial-in.**
**Coordinator:** persistent RP10 Coordinator session (kickoff 2026-10-02)
**Prior tracks:** [T1 rules + corpus](docs/research-projects/wac-prep-t1-rules-and-corpus.md) · [T2 base recipe](docs/research-projects/wac-prep-t2-base-recipe-original.md) · [T3 dilution types](docs/research-projects/wac-prep-t3-dilution-types.md) · [Mexico City addendum](docs/research-projects/wac-prep-mexico-city-addendum-2026-12.md) · reference: [wac-reference.md](docs/skills/wbc-brewing-archivist/cluster/wac-reference.md)

---

## ⚠️ LOAD-BEARING ROLE-DISCIPLINE RULE - READ THIS FIRST

You (the session reading this at execution time) are the **Research Assistant** for this track. Your job is **execution + handoff brief production.** Your job is **NOT substrate integration.**

**DO NOT:**
- Edit `lib/*-registry.ts` files
- Edit `docs/skills/*/cluster/*.md` files
- Edit ADR files
- `git commit` / `git push` SUBSTRATE edits, merge to main, or `gh pr create` (the archive-persist commit of THIS doc is the ONE authorized exception)
- Run `npx tsc --noEmit` against substrate edits (you won't be making any)
- Call `push_brew` - RP10 default is doc-only trial records; opt-in has NOT been given
- Re-open the architecture or the concentrate recipe (both locked)
- Continue past the handoff brief to "finish the job"

**DO:**
- Read this doc in full BEFORE Step 0
- Walk the operator through Step 0 to completion before any scored brew
- One tool call per scored brew/read (tool-call-per-cup pacing)
- Open EVERY sitting with the full recap (see § Sitting-recap rule)
- Capture friction + lessons + audit items inline in this doc (the doc IS the archive)
- Produce a handoff brief per `docs/skills/research-coordinator/cluster/templates/handoff-brief-template.md`
- Commit + push THIS doc to your session branch at termination; report branch + the actual SHA in the brief's `Archive location:` header
- Terminate with the explicit termination declaration block

Full primitive doc: `docs/skills/research-coordinator/cluster/role-discipline.md`

---

## Office-lane charter (inherited - do not re-negotiate)

Per [`office-lane.md`](docs/skills/research-coordinator/cluster/office-lane.md): ≤15 min per cup all-in · serial cadence, ≤~3 cups/office day · single TDS read per sample · blank NUMBER recorded at every sitting open · actual brew date per cup · physical count + weigh at Step 0 · rinse the palate before the first scored cup · set up any blind shuffle BEFORE the first sip.

**Charter exception, operator-approved 2026-12-08: a probe thermometer is on the bench for this track.** One reading immediately before each timed sip. Stir once, probe mid-depth, read, remove the probe. Never leave it standing in the cup.

**Carried rules:** cooled-vial rule (concentrate vial into a cold-water bath at press stop; that one cooled read drives the arithmetic) · weigh every portion · write three numbers per brew before anything else: concentrate g, concentrate TDS, final cup g (T3 lesson N6).

---

## Project framing

Track 3 left the top-up choice open: room-temperature water won at an immediate first sip, hot water won after 3-5 minutes. The operator then timed the real thing at the 2026 World Final. Judges took their **first sip 70 s and 83 s after the cup was finished**, then **3-4 sips each over a further 70-120 s**, and voted by pointing (N = 2 heats). So a competition cup is tasted from about 70 s to 200 s after it is done, more than once.

**What Track 4 asks:** which way of building the 150 g cup tastes best across that whole window, and at what temperatures? The output is a build the operator can repeat, plus the cup temperature it produces at each sip, so the target carries to a different coffee.

**Target event:** the US national (operator, 2026-12-07). Its 2025-26 coffees were light washed lots from US roasters. This is the first RP10 track on a washed coffee.

## The window protocol (the track's instrument)

- **t = 0 is "cup done":** the last water is in and the cup has had its one stir.
- **Thermometer reading at t = 0**, then **sips at t = 75 s, 130 s and 190 s.** One normal sip each. Thermometer reading just before each sip.
- **Outside reference:** the 2026 World Final runner-up's published recipe says "serve at 45-48°C", with 70°C bypass water. Record where each build sits against that; do not steer toward it except through the MIX rule.
- At each sip record: temperature · sweetness · acidity · body · finish/astringency · one line of flavour.
- After sip 3, the **vote line:** "as a judge who had those three sips, how strongly would I vote for this cup?" (1-5) and which sip was best.
- One optional context sip at t = 5:00 with a temperature. Not scored.
- **The cup:** one cup, the same one every time, chosen at Step 0 and described in the record (material, weight, capacity). Not preheated. It sits open on the bench, not in the hand.
- Room temperature recorded at each sitting open.

## Constraints block (2026 rules - see wac-reference.md)

20 g cap · 150 g floor (bypass counts) · coffee + water only · bypass at any temperature · everything inside 5:00 (not enforced here; elapsed recorded) · no preheating cups before the clock. **Second pass through the pressed bed:** no written ruling; the operator decided 2026-12-07 to treat it as usable, on first-hand observation of how the World Final is run. Tag second-pass lines "ruling unwritten", nothing more.

## The fixed concentrate (LOCKED - not varied on scored brews)

**20 g · EG-1 7.0 · 89°C plain PA tap · AeroPress Original inverted · dry paper micro-filter · 110 g in one continuous pour · 2 stirs (N-S, E-W, saturation only) · steep to 1:00 · cap + flip ~10 s · very slow press to first sustained hiss · ~2:00 total.** On the two earlier coffees this gave 74-92 g at 1.8-2.3% TDS.

**New-coffee check (sitting 1 only):** this is a dense washed Ethiopian and has never been through this recipe. If the press takes over 75 s, stalls, or the cooled concentrate reads outside 1.7-2.5%, finish the sitting, record it, and surface to the Coordinator before sitting 2. Do not change the grind on your own.

**Strength:** every cup is built to **150 g final weight**. Sitting 1's cup TDS is recorded as this coffee's floor-legal strength, T\*. For split pairs, both halves go to 75 g.

## Track-4 coffee (PRESUMPTIVE until Step 0 count)

| Field | Value |
|---|---|
| Coffee | **Moonwake - Alo Feficho Village Safo Station, Tamiru Tadesse, Zero Fermentation Washed 74158** (Bensa, Sidama, Ethiopia). Roaster notes: peach, sudachi lime, white tea |
| Stock | 2 × 227 g = 454 g, ordered 2026-12-08, shipped to the office; to be dosed at 20 g |
| Reference brew | **Filled at Step 0** from the operator's `/brew` dial-in (brew ID + recipe + where the cup peaks by temperature). The track does not start without it |
| Budget | 8 brews = 160 g. Roughly 250 g remains afterwards; do not spend it here |

The dial-in is a pour-over with Apax-dosed water; this track is the press on plain tap. Judge cups against each other, not against the reference profile.

## Builds under test

| Code | Build (all to 150 g) |
|---|---|
| **HOT** | concentrate + 89°C water |
| **ROOM** | concentrate + room-temperature water |
| **MIX** | concentrate + hot and room water in the proportion computed after sitting 2 (see decision rule) |
| **+2P** | the winning top-up, with part of the water replaced by second-pass liquid: after the press, refill the chamber with 89°C water on the same bed and filter, press into a separate cup, then add second-pass liquid equal to **40% of the concentrate weight**, then top up to 150 g |

## Hypotheses (pre-state predictions before scoring)

- **H-window:** the three sips do not rank the builds the same way; a build can win sip 1 and lose sip 3. *Sealed prediction on which of HOT / ROOM takes the vote line: Assistant first, then operator.*
- **H-target:** the best-liked sips cluster in one temperature band regardless of build. If so, that band is the target and MIX can be aimed at it.
- **H-2P-window:** the second-pass advantage from Track 3 (blind 3 of 3 at immediate and cool reads) holds inside the judging window on a washed coffee.
- **H-floor-washed:** the floor-legal cup on this coffee is coherent, not thin.

## Sitting plan (8 brews, one brew per slot)

| Sitting | Brew | What | Purpose |
|---|---|---|---|
| **1** | 1, full cup | **HOT.** Window protocol. Record T\*. Time the grind. New-coffee check. | Hot cooling curve + H-floor-washed |
| **2** | 2, full cup | **ROOM.** Window protocol. | Room cooling curve. With sitting 1: first read on H-window and H-target |
| **3** | 3, full cup | **MIX**, proportion from the decision rule. Window protocol. | Tests whether the cup can be aimed at the target band |
| **4** | 4, split, blind | The two best builds from sittings 1-3, 75 g each. Sips at 75 / 130 / 190 s on both; pick at each sip, then one overall vote. Temperatures on both. | The blind verdict |
| **5** | 5, split, blind | Exact replicate of sitting 4. **Protected.** | Reproduction gate |
| **6** | 6, full cup | **+2P** on the sitting-4/5 winner. Window protocol. **Time the second pass** (refill start to end of second press, seconds). | Curve and clock cost of the three-part build |
| **7** | 7, split, blind | Winner vs winner **+2P**, 75 g each, same procedure as sitting 4. Make the second-pass liquid before splitting. | H-2P-window |
| **8** | 8, buffer | Operator's call, reason logged before brewing: replicate sitting 7 · a cooling step on the HOT build (pour between two cups three times) · or the winning build made start to finish against a running clock. | Optional |

**Split-pair honesty:** a 75 g half cools faster than a 150 g cup. The split sittings answer "which build wins"; the full-cup sittings answer "at what temperature". Report the two separately. Where temperature differs between halves the blind is partial; say so.

**Decision rules (rule first, taste second):**
- **MIX proportion (after sitting 2):** take the temperature of the best-rated sip across sittings 1 and 2 as the target for sip 1 (t = 75 s). Using the two measured t = 75 s temperatures, choose the hot share of the top-up by straight-line interpolation between them. Round to the nearest 5 g. If the best sips of the two builds are more than 8°C apart, there is no single target: say H-target is not supported, and aim MIX at the one published reference instead - the 2026 runner-up served at 45-48°C, so target 47°C at t = 0 by the same interpolation on the t = 0 temperatures (take a t = 0 reading on every full cup for this).
- **"Two best builds" (sitting 4):** rank by vote line; break ties by the sip-1 score.
- A blind pair that splits by sip → record all three picks; the overall vote decides the carry-forward.
- A coin-flip → say so; carry forward the simpler build (single water) and tag it unresolved.
- Sitting 5 contradicts sitting 4 → do not average; report both, carry the simpler build, flag for the Coordinator.
- Second pass stalls or yields under 40% of concentrate weight → use what there is, record the shortfall, no third pass.
- Sitting 1 reads thin at all three sips → STOP and surface.

**Bench-free parameter (one):** press duration, reported as a number.

## Step 0 (complete before any scored brew)

1. **Reference brew:** get the dial-in brew ID from the operator, read it with `get_brew`, and fill the coffee table (recipe, profile, where the cup peaks by temperature).
2. **Physical count + weigh** of the 20 g doses. Fewer than 8 → drop sitting 8, then 6+7 together.
3. **VST re-zero + blank NUMBER**, this and every sitting open. Cold-water bath on the bench.
4. **Thermometer check:** probe in ice water, record the reading. Record room temperature.
5. **The cup:** choose it, weigh it, describe it. Same cup throughout; for splits, two identical cups, described.
6. **Equipment:** Original + cap + dry paper micro-filters · EG-1 at 7.0 · kettle at 89°C · room-temperature water vessel filled at sitting open · scale · a timer that can run from "cup done" · a second timer for the grind.
7. **Water:** plain PA tap everywhere. No Apax, including the habit dose.
8. **Transcription-verify** the concentrate recipe with the operator (RP8-N17) and walk the lived second-pass method back with him before sitting 6.
9. **Sealed prediction** on H-window (Assistant first), and pre-stated predictions for the other three.

## Recording sheet (per brew)

`sitting · brew # · date · room °C · dose g · grind time s · press duration · total elapsed to cup done · concentrate g · concentrate TDS (cooled; blank #) · build + every water addition (g, class) · final cup g · cup TDS (after the last sip) · sip 1: °C / sweetness / acidity / body / finish / flavour · sip 2: same · sip 3: same · vote line (1-5) + best sip · t=5:00 °C + note · second-pass seconds and g (if run) · blind: picks per sip, overall vote, reveal · flags`

## Sitting-recap rule

At EVERY sitting open, one message: the concentrate recipe in full, the window protocol in full, where the track stands (brews done, doses left, curves and verdicts so far, sealed predictions), and exactly how this sitting's cup or pair is built, in grams. Never "like last time".

## Inherited lessons that change behaviour here

- **RP10-T2-N1 / N2** - cooled-vial read; retention varies, read every concentrate.
- **RP10-T3-N5** - a cup and its TDS vial are at different temperatures; never infer cup temperature from the vial. The thermometer reads the cup.
- **RP10-T3-N6** - three numbers per brew first.
- **RP8-N15** - temperature is a tell in blind pairs.
- **RP9-N9** - shuffle before the first sip; name the sip number before each pick.
- **RP8-N7** - tag missed or late sips at capture. A sip more than 10 s off its mark is recorded with its real time, not its nominal one.

## Exit conditions

Sittings 1-5 complete (6-8 complete or consciously dropped with reason) · all four hypotheses carry a verdict or "not run" · the sealed prediction is scored · the handoff brief lands.

## Handoff brief - what the Coordinator needs

- The recommended build as a lived procedure in grams, with its cup temperature at 75 / 130 / 190 s in a full 150 g cup.
- The target temperature band, or a plain statement that there isn't one.
- The cooling curves for HOT, ROOM, MIX and +2P side by side.
- Blind results per sip and overall, sittings 4, 5, 7.
- T\* and the floor-cup verdict on a washed coffee; any new-coffee flags on the concentrate.
- Grind time, elapsed to cup done, and the second-pass seconds (Track 7 inputs).
- What the next track should start from.

## What this track does NOT do

No push_brew · no concentrate changes on scored brews · no minerals · no sieve · no chilling ball or ice · no hand grinder · no cup preheating · no substrate edits · no canon or grilling-queue changes.

## Known confounders & limitations

- One coffee, one cup type, one room. The judging vessel at the US event is unknown; the curve is for this cup.
- The window comes from two heats at one event.
- Half cups cool faster than full cups.
- The operator is the only judge; real heats have three and a darker- or lighter-leaning panel can change the answer.
- Plain tap water; Track 5 may move the target.

## Notes / friction / lessons / audit items (Assistant fills inline)

*(empty at scoping)*

---

## SESSION RECORD
