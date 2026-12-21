# Development Roadmap
Rule: ONE individual task per move, verify, report, wait at approval gates (marked GATE).

## Phase 1: Visual foundation + single-player prototype (Day 1, target: ready for students tomorrow morning)
- F1.1 Visual direction: **1.1.1** isometric scene + first asset batch (DONE, awaiting review) -> **GATE A: approve style**
- F1.2 City scene in game page: 1.2.1 add `#/pixelarchitects` page + card in Games | 1.2.2 interactive canvas/SVG world with grid | 1.2.3 pan | 1.2.4 zoom
- F1.3 Placement: 1.3.1 inventory panel (locked/available) | 1.3.2 click-to-place | 1.3.3 select + move | 1.3.4 rotate/remove | 1.3.5 placement validation (overlap, ground)
- F1.4 HTML challenge loop: 1.4.1 question UI (bottom box, same pattern as Car Blitz) | 1.4.2 3 HTML questions | 1.4.3 correct answer unlocks object (build animation) | 1.4.4 wrong answer -> tutor explainer
- F1.5 CSS styling: 1.5.1 CSS question | 1.5.2 style picker UI (choose which building) | 1.5.3 apply colours/roof/materials live
- F1.6 JS interaction: 1.6.1 JS question | 1.6.2 interaction token | 1.6.3 apply to fountain/streetlight | 1.6.4 animate
- F1.7 Timer: 1.7.1 5:00 countdown + final-30s warning | 1.7.2 freeze at end | 1.7.3 basic score screen
- **GATE B: playable prototype review**
## Phase 2: Training Mode (guided 5-minute intro, explanations, progress indicator)
## Phase 3: Knowledge configuration (language/topic picker, challenge pool, lock at start)
## Phase 4: Bot opponent (4 difficulties, bot building strategy, bot score)
## Phase 5: Evaluation + results (5 score categories, side-by-side cities, why-the-winner-won, contributions)
## Phase 6: Team rooms + multiplayer (room codes, lobby, shared city sync, disconnects). Start with BroadcastChannel (same-device demo like Car Blitz); real server later.
## Phase 7: Polish + expansion (more assets after approval, animations, sizes, performance, mobile)
### 7A. Ambient life, basic (after Phase 1 gate B)
- 7A.1 Ambient walkers on sidewalks: 5 approved designs, random placement, toggle/limit for performance (visual look already in sample 1.1.2)
- 7A.2 Traffic lights at the junction; cars stop for red, go on green
- 7A.3 Cars queue and take turns at junctions (simple lane/gap logic so they never overlap)
### 7B. Ambient life, interactive (after Phase 5, only if capacity allows; JS-reward tie-in)
- 7B.1 People walk to a house door, door opens, person goes inside, later comes out (door-open animation is a JS-challenge reward)
- 7B.2 Cars drive to a building's parking bay, park, car door opens, person gets out and walks inside
- 7B.3 Time-of-day: building window lights switch on at night, streetlights turn on, sky/water change (water already darkens in sample)
- 7B.4 Scoring hook: lively, working scenes can add to Visual appeal / Creativity evidence
### 7D. Added from owner feedback (round 2)
- Editable clothing colours per person (DONE in sample, reuse in game) | population scaled to land size | collision: walkers/cars never over cars, trees, fountains, houses (sample: lanes + depth sorting DONE; real game: occupancy grid in 1.3.5)
- Entertainment plaza: shops, Ferris wheel, families with kids (sample DONE; more attractions later) | pixel style option (sample DONE, pick size)
- Rock underside + mist, distant mountain/forest islands (sample DONE; more environments in 7C)
- Round 3 sample demo: person enters a house door, car parks (7B.1 and 7B.2 pulled forward as a small demo)
### 7E. Round 3 feedback: planned order
- DONE in sample r3: crisp rendering (pixel filter removed), rock bed + snow, mist column, fish, unique far islands, imperfect trees/mountains, 3 house / 2 apartment / 2 office designs with limited natural palettes, 3 fountains, ice cream + clothing shops, rounder cars, grid overlay, double-click full screen + zoom/pan
- ROUND 4: car dealership (designer cars, test-drive stops, car show) | playground | detail increases when zoomed in (LOD)
- ROUND 5: grow island to 20x20, football stadium (crowd + players, fixed 20 s loop)
- NEEDS OWNER DECISION: two-finger orbit like a 3D planet. True rotation is not possible with flat 2D art. Options: 4 fixed 90-degree views (redraw art per view) or a 3D viewer later.
### 7F. City Rulebook (owner idea, round 4)
- Phase 5 (scoring) + Phase 4 (bots): when a team builds, an automatic organizer writes a short rule book for its city: zones (homes, shops, parks, entertainment), where houses/fountains/roads go, spacing, road connections, and a city level (Starter, Growing, Modern, Top-level with modern cars). It explains the score and tells the bot how to build.
- DONE in sample r5: dealership with 3 designer cars + test-drive loop (20 s) + visitors. Next: zoom detail, then 20x20 + stadium.
- Car look: neither boxy nor round; simple natural low-poly. Dealership (designer cars, test drives, car show) after the car is approved.
### 7G. DECISION CHANGE (owner, round 6): 3D landscape + orbit camera
- Owner wants a real camera (rotate, zoom, full screen) and 3D-quality landscape, mist, clouds, sea. Buildings, people, cars can stay simpler 3D. This replaces the earlier "no Three.js / flat 2D" direction for the landscape; the 2D sample file is frozen as PixelArchitects_Sample.html.
- Floating/Inland toggle, 200x200 world, lanterns every 10 units, night: lantern glow, car headlights, lit windows (first version in PixelArchitects_3D.html, round 6).
- TODO: better rock detail and waterfalls, diorama box view (reference photo 1), real junction traffic, people in 3D, buildings as nicer 3D models, mobile performance pass (lower pixel ratio / fewer shadows), team city editing on the 3D map, 20 s football loop with players.
### 7H. Round 7 (3D): done = 20x area, oval / three-lobe / fountain-lake shapes, flat-shaded rock with snow + mist ring, proper roads with lane marks that end at plaza/ferris/stadium, random-direction cars that turn around, 5 building models with any height, parks/gardens, blimps, jumping fish, shark fins, water-spout.
- Still TODO: waterfall island, cars on north-south streets with traffic lights, people, football players 20 s loop, more detailed rock/sea, performance tuning on phones.
### 7I. ERA PACKS (owner, round 8): Modern + Medieval both kept
- One switch (Era) swaps the look; layout, landscape, rulebook, night and camera are shared. Modern stays untouched.
- Medieval v1 (done): castle keep with 4 towers, round stone towers with cone roofs, stone halls and timber cottages with steep roofs, dirt roads, torches, horse-and-cart traffic (slow), windmill, arena kept.
- TODO medieval: walls and gates, market stalls, sailing ships and harbour, farms/fields, villagers, knights, banners, church, stone bridges, candle-lit windows. Later: more eras (e.g. futuristic) on the same system.
### 7J. Round 9 owner feedback: districts, kingdom, arena (done) and schedule
- DONE R9: districts by sector (modern: shops, fun, homes, gardens, sports fields, offices; medieval: market stalls, civic with fountains and big statues, homes, gardens, training yard), farmland and sparse homes outside, fewer houses, castle with bailey walls + keep + flat crenellated towers, kingdom wall with 4 gates, gate towers and guards, Roman-style arena (arches, sand floor).
- R10: first five people in 3D (4 adults incl. the dark-skinned character with a gentle face + 1 kid), editable clothes, walk on sidewalks/paths, guards patrol; families.
- R11: waterfall island + more landscape variety; traffic lights and cars on north-south roads; harbour + sailing ships (medieval), ferries.
- R12: shop and entertainment detail per era (ice cream, clothing, dealership + car show in modern; blacksmith, tavern, church in medieval); fighters/footballers 20 s loop in the arena/stadium.
- R13+: gameplay on the 3D map (placement, HTML/CSS/JS challenges, unlocks, 5-minute timer), then training mode, bots, scoring, rooms.
### 7K. Round 10 (owner: layout and graphics not liked)
- DONE: organic layout (winding warped roads, houses rotated to follow them, jitter, empty gaps, street trees), outside the kingdom now has villages, forests, farms, ponds; chimneys, doors, windows, bushes, rocks, 2-tier trees, tone mapping.
- OPEN: owner has not yet seen a screenshot-check from me; I cannot render 3D here. Ask owner for a screenshot of what looks worst.
- BIG QUALITY STEP (needs owner): replace boxes with real 3D models (GLB), e.g. free CC0 packs (Kenney, Quaternius) for houses, castle, trees, characters. Owner downloads packs, I integrate. This is the only realistic way to a 10-20x detail jump.
### 7C. Environment variants
- Floating-island shapes per environment (stepped Minecraft-style island is the approved-pending default)

## Acceptance criteria (every task)
Works in a real browser with no console errors, visually checked, reported to the owner, checklist updated.
### 7L. Round 11 (owner: layout still unnatural, outside = farms only, graphics too low)
- DONE R11: road warp doubled (13 -> 26), house yaw jitter tripled, houses scattered inside each lot (size, offset, rotation vary), outside the kingdom now mostly villages + forest, farms rare.
- Graphics detail: a real 10-20x jump is NOT possible with code-made boxes. Needs GLB models (see 7K). Until packs arrive: R12 adds small detail only (porches, fences, window frames, gardens), no promise of 20x.
- PLAN (fixed, I finish these before credits end): R12 owner feedback on R11 layout + cheap detail | R13 GLB integration if packs provided, else waterfall + north-south traffic | R14 people in 3D | R15 gameplay on 3D map (placement + HTML question + unlock) | R16 timer + score. Each round = one move; you say "continue".
### 7M. Round 12 (owner: overlaps, houses on roads, ruler look; wants river + waterfall + closer sea)
- DONE R12: placement by priority with collision (river, plaza/big buildings, towers, shops/parks/farms, houses last); houses front the streets with irregular spacing and face the road; nothing on roads/water/other buildings; trees and lanterns filtered too; road bend reduced to 16 (26 stretched blocks until they overlapped); pads lowered under the roads.
- DONE R12: river from a spring pond across the kingdom (medieval: passes the wall at a water gate); floating mode: waterfall off the rim into the sea, sea raised from -1800 to -720 (waterfall 2.5x shorter); inland: river ends in a pond.
- NEXT (R13): owner feedback on R12. Open ideas: bridges with railings, boats, grass banks. Still need GLB packs for the big detail jump.
### 7N. Round 13 + owner feedback logged (not in plan before)
- DONE R13: cars now also drive on north-south streets (same lane/turn-around logic as east-west). Known: cars from crossing streets can overlap at junctions until traffic lights exist (7A.2).
- LOGGED, do in R14 "river polish": waterfall 2x bigger and strongly blue (not white), river much wider and bluer (visible from far), buildings/roads must not sit on water: bridges where roads cross, houses/trees keep clear of the wider banks, river may hug one side instead of the middle.
- Then: R15 traffic lights at junctions | R16 people in 3D | R17 gameplay on 3D map | R18 timer + score. (GLB packs still needed for the big detail jump.)
### 7O. Round 14a: city organization (owner sent 12 reference photos, modern + medieval)
Lessons from the photos that my layout was missing (organization only, not buildings):
1. Road hierarchy: a few main avenues, short narrow lanes branching off, dead ends allowed. NOT a road on every grid line.
2. Landmarks have an approach: avenue + paved forecourt, and a ring/curved drive around a tower. Nothing sits alone in a field.
3. Every building has a visible way in: walkway from the door to the street or lane.
4. Dense core, loose edge: buildings cluster in groups with gardens and hedges, gaps get greener towards the edge.
5. Water has a role: bridges (also built-in bridge houses), harbour/quay, waterfall beside a village.
6. Medieval cities are tiered: castle on the highest ground, houses stepping down, wall below, water at the foot.
7. Symmetric front gardens (hedge, path, steps) for modern houses; mixed roof heights and dormers for medieval.
- DONE R14a: roads cut to avenues every 3rd line + occasional short lanes; avenues from the plaza to every big place + forecourts; houses/shops/towers must be near a road (else not built); door-to-street footpath for every house.
- OPEN from lessons: 2 (tower ring drive), 4 (hedges/gardens), 6 (tiered castle hill), 5 (bridges, harbour) -> R14b/R14c.
### 7P. REALISTIC GRAPHICS TRACK (owner: "not just 3D, realistic 3D")
Honest limit: code-made boxes cannot reach the photos. Needs real models + PBR materials + lighting. Phases:
- G0 owner sends ONE high-detail house as .glb (single file, textures embedded, under ~15 MB, licence noted). I measure the detail bar from it.
- G1 loader + one house in the 3D scene, correct scale/lighting; verify on a real device.
- G2 lighting pass: shadows, sky environment lighting, tone mapping, soft ambient occlusion, bloom at night.
- G3 house kit: variants of that house (colour, roof, size) used across the city.
- G4 modern towers: patterned glass facade (like photo 2) and green terraces (photo 1).
- G5 medieval kit: timber-frame walls, tiled roofs, stone bases, chimneys, dormers.
- G6 landmarks: castle on hill, arena, palace/bridge.
- G7 performance: LOD, instancing, mobile limits.
Order vs the game: world touch-ups (R14), river polish, then G0-G2, then gameplay.
### 7Q. Round 14b: river polish
- DONE R14b: river about 2.5x wider and strongly blue (glows a little so it shows from far), wide sandy banks, bigger spring/end pond; waterfall 34 wide (was 15), deep blue with light streaks instead of white, bigger blue mist at the base; houses, trees, lanterns, footpaths and wall pieces keep clear of the water; roads crossing the river get a stone bridge deck with railings.
- Known: bridges are flat decks (no arches); cars drive over them; river is not animated; river still crosses the kingdom off-centre.
- NEXT: R14c remaining organization lessons (tower ring drive, hedges/gardens, tiered castle hill, harbour), then G0 once the owner sends the .glb house.
### 7R. Round 14c-1
- DONE: two front hedges beside every house's walkway (photo 3 style), two green shades.
- LEFT in 14c: tower ring drive + green around towers, tiered castle hill, harbour/quay. One per move.
### 7S. Round 14c-2
- DONE: modern towers get a lawn and a paved ring drive around the base (photo 1 style). Medieval unchanged.
- LEFT in 14c: tiered castle hill, harbour/quay. Trees around towers skipped on purpose (reserved space removes them); revisit with the graphics track.
### 7T. Round 14c-3
- DONE: small harbour at the spring pond: wooden pier with posts, two boats (medieval: sailboats with sail; modern: motor boats). Static, no animation yet.
- LEFT: tiered castle hill (needs terrain-height change under the castle; risky without a real GPU test, so do it with the owner's screenshot). Owner reports "still problems": ask for a screenshot of the worst spot.
### 7U. Round 14d (owner: river too small for boats; widen part, beach one side, fishing other side)
- DONE: lagoon (about 58 wide) on the river, sited away from the big places; roads, lanterns and cars cut out of its area; beach half-disc on one bank with umbrellas and towels; fishing pier on the other bank with 3 fishermen with rods and a boat. Houses/trees keep clear (reserved circle).
- LATER (needs people system, phase R16): swimmers and beach visitors, bobbing boats, fish jumping.
- Known: if no spot far enough from the big places is found, the lagoon is skipped. Roads that end at the lagoon are dead ends.
### 7V. Round 15: traffic lights (roadmap 7A.2 pulled forward)
- DONE: a signal pole at every junction (top lamp = east-west, lower lamp = north-south), 16 s cycle: east-west green 7 s, short all-red, north-south green 7 s, all-red. Cars stop about 4-9 units before a junction on red and go on green, so crossing streets take turns.
- Known: cars in the same lane can still bunch up or overlap (queue logic is 7A.3); the lamps do not glow at night; avenue roads to the big places have no signals or cars yet.
### 7W. Round 16 (R10 people, pulled into the 3D plan)
- DONE: up to 150 walkers on sidewalks: 4 adults (incl. the dark-skinned character with soft eyes) and 1 kid; kids walk beside an adult; walking leg swing; modern vs medieval clothes; colours live in A.PD (clothes editor UI later).
- Known: simple block bodies (no arms), walkers ignore each other and cross junctions without looking at lights, no families going into houses yet (7B.1), guards patrol still TODO.
- NEXT: R17 gameplay on the 3D map, or graphics track G0 when the .glb house arrives.
### 7X. Owner feedback (round 16): people must look humanoid -> ADDED TO PLAN (was not an explicit item)
- NEW phase G3b "Humanoid people": proper human shape (neck, torso, shoulders, arms, hands, legs, feet, faces), walking cycle with arm swing, clothes layers and editable colours, varied heights/builds, kids and elders. Best route: rigged GLB characters from a free pack (owner can download), otherwise a better procedural body. Do it right after G1 (loader) because it uses the same loader. Until then the block people stay as a placeholder.
### 7Y. Round 17: game loop v0 on the 3D map (roadmap 1.4/1.3 on the 3D world)
- DONE: question box at the bottom (3 HTML questions, 4 choices each); wrong answer shows a short tutor explanation and you can try again; right answer unlocks a house; tap/click an empty spot to build it with a grow animation; invalid spots (road, water, other building, off the island) are refused with a message. Info card moved to the top.
- Known: built houses disappear if you switch Era/Shape/Mode (world rebuilds); no select/move/rotate/remove yet (1.3.3-1.3.4); no CSS/JS questions yet (1.5/1.6); no timer/score yet (1.7).
- NEXT: R18 timer + score, then CSS question + style picker, JS question + fountain interaction.
