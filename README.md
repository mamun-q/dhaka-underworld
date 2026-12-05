# ঢাকা আন্ডারওয়ার্ল্ড (Dhaka Underworld) — Phase 4 ✅ Feature-Complete

Offline, single-player, GTA-style open-world gangster game set in a
stylised Dhaka. One self-contained `index.html` + vendored Three.js
(`vendor/three.module.js`). **No network code at all** — no server, no
accounts; progress saves to `localStorage`.

## Play

Open `index.html` (any static server or the future APK wrapper),
hold the phone **landscape**, enter a name, tap **খেলা শুরু**.

- 🚶 Left joystick to walk (floating — it appears where your thumb lands),
  drag right side to look, **দৌড়** hold to run, **লাফ** to jump.
- 🚗 Walk up to a parked vehicle → **🚗 ওঠো**. Driving: joystick steers,
  **গ্যাস / ব্রেক-রিভার্স** pedals on the right. **🚪 নামো** to get out.
  Desktop: WASD/arrows, Shift run, Space jump, E enter/exit.
- ⭐ Wanted system: stealing a car in front of witnesses, hitting
  pedestrians, repeated crashes, or ramming police raises your stars
  (max 5). Police cars (flashing light bars, siren) chase you.
  Break away — no police within 40 m for 6 s — to escape and earn a
  bonus (+ 🤝 সম্মান 2). Get cornered while stopped/on foot for 3 s →
  **বাস্টেড**: 10% fine (min ৳100), respawn at the থানা. Health
  reaching 0 → hospital, ৳200 fee.
- 💵 20 hidden cash bundles (৳200 each) sparkle around the city.
  Start money ৳5,000. Minimap (top right) shows roads, police blips,
  cash blips, থানা (blue), হাসপাতাল (red), the আস্তানা (black flag),
  shops, and a gold blip for the active mission target.

## Vehicles (Phase 2)

Six drivable types, each with its own speed / acceleration / handling
and crash-damage profile, plus per-vehicle HP:

- 🚗 **সেডান** — balanced all-rounder (also your own car).
- 🛺 **সিএনজি** — nippy auto-rickshaw.
- 🛻 **পিকআপ** — heavy, shrugs off crashes.
- 🚲 **রিকশা** — pedal rickshaw with canopy: slow (7.5 m/s), turns on a
  coin, bell instead of engine. Stealing one is only a crime if a
  police car is within 25 m and sees it.
- 🚌 **বাস** — long city bus ("মিরপুর–গুলিস্তান" route board): slow to
  accelerate, very tough (crash damage ×0.4), shoves traffic aside.
  Two parked at the বাস স্ট্যান্ড, two more in traffic.
- 🏍️ **মোটরসাইকেল** — fastest (26 m/s) and nimble, leans into turns,
  but fragile (damage ×1.6).

## Missions (Phase 2)

The gang hideout **আস্তানা** (black building, gold ring, গ্যাং পাড়া)
opens the mission board when you walk/drive into the ring with no
wanted level — police on your tail means no missions ("আগে পালাও").
If the heat dies while you wait in the ring, the board opens by
itself. One mission at a time; abandon any time with **মিশন ছাড়ো**.

8 missions, 5 types — delivery ×2, passenger pickup ×2 (the second
one forces wanted +1 mid-run), collect-5-cash, ram-the-rival (ramming
the marked rival is never a crime; its HP bar floats over it, and at
0 the driver flees on foot), and escape (starts at wanted 3 — lose
the police and reach the আস্তানা). Pay ৳600–1,500 plus 🤝 সম্মান.
The last three missions are respect-gated (সম্মান 10 / 25 / 40) and
show 🔒 in the list. Completed missions replay at half pay.
Busted/wasted or the timer running out cancels the mission, no fine.

The active objective shows in the HUD with distance + countdown, a
gold light-pillar beacon + ground ring at the target, and a gold
minimap blip.

## Respect — সম্মান (Phase 2)

Shown under your money (🤝 n). Earned from missions (+5…+15) and
escapes (+2). Gates the last three missions (10 / 25 / 40).

## Shops (Phase 2)

Drive/walk into the marked frontage and tap the shop button:

- 🔧 **গ্যারেজ** (driving): repair current vehicle to full HP for
  ৳150; respray for ৳300 — new colour **and wanted cleared to 0**
  (any motor vehicle; the rickshaw can't be resprayed).
- 🍛 **খাবারের দোকান** (on foot): ৳50 → health back to full.
- 👕 **পোশাকের দোকান** (on foot): buy shirt colours (৳200–500),
  owned forever, tap to wear; applied to your character's shirt
  through the character builder and saved.

## World

~320×320 m city: পুরান ঢাকা (dense painted lanes), মতিঝিল (office
towers + Bangla billboards), বস্তি এলাকা (tin-roof houses), গুলশান
আবাসিক, শাহবাগ park, and the সদরঘাট river strip with boats. Traffic
(9 vehicles on road loops, now including buses) stops for obstacles;
10 detailed pedestrians walk the pavements, flee from fast cars and
shout Bangla warnings. Police chase you on any vehicle — yes, even
the rickshaw.

## Tech notes

- Three.js r160 vendored; static city geometry is batched/instanced
  (facades, roofs, tanks, tin houses, lamps, trees) for low draw calls
  (~307 at spawn by day, ~326 at night with headlights/pools/stars,
  measured in headless SwiftShader).
- Characters reuse the Dhaka World v4.3 detailed builder (canvas
  faces, hair, two-segment limbs); the player wears sunglasses.
- All sound is WebAudio-synthesised (engine, siren, crashes, chimes,
  rickshaw bell); toggle top-right, off by default.
- Auto quality: pixel ratio steps down if FPS stays under 45.
- Save: `localStorage` key `du-save-v1` — money, position, cash taken,
  respect, completed missions, owned outfits + worn shirt. Every field
  is sanitised on load (finite checks + fallbacks), so a corrupted
  save self-heals instead of producing NaN. Auto-saved every 10 s and
  when the tab hides. "নতুন খেলা" in the start screen / menu wipes it.
- `window.__game` exposes state + test hooks (teleport, setWanted,
  startMission, garage/food/outfit actions, …).

## Phase 3 — গ্যাং এলাকা + লড়াই

- **হাতাহাতি লড়াই (stylised, no blood, no firearms):** on foot, the
  👊 ঘুষি button throws an animated punch (wind-up → swing on the
  character rig). 3 hits KO a rival gang member — he sits dazed
  (😵) for 5 s, then runs off and despawns. Punching a pedestrian is
  a crime: +1 wanted if witnessed (same witness rules as car theft),
  and he falls and flees screaming. Rivals punch back (−6 HP per
  hit, red edge-flash + thud). A clean miss just whooshes.
- **Rival gangs & turfs:** the 4 districts are turfs — পুরান ঢাকা
  (red), মতিঝিল (orange), গুলশান (purple) belong to rival gangs;
  বস্তি এলাকা (green, by the আস্তানা) is yours. Each rival turf has
  4–6 loitering gang members in gang-colour shirts (one carries a
  bat). They ignore you until you hit one or start a capture — then
  they converge on foot and 1–2 hop into a gang car that rams you
  gently. The minimap tints every turf zone; district toasts gain
  "(শত্রু এলাকা)" / "(তোমার এলাকা)".
- **Turf capture:** stand in a rival turf's centre marker with
  wanted = 0 and press "⚔️ এলাকা দখল শুরু" — a ~75 s event: the
  progress bar fills while you stay in the zone, waves of rivals
  (~8 total, max 3 at once) try to stop you, leaving the zone > 8 s
  (or getting busted/wasted) fails it, and at 50% the police take an
  interest (+1 wanted). Winning pays **+৳2,000 and +20 respect**.
- **Rent & retakes:** every 3 minutes of play, each owned turf pays
  **+৳150** rent. Every ~6–9 minutes a captured turf may be attacked
  by 3 rivals — clear them within 90 s to keep it (+5 respect), or it
  reverts to the rival gang (no money lost).
- **🏏 ব্যাট (বাজার, ৳1,000, one-time, saved):** the outfit shop /
  বাজার now sells a cricket bat. The player visibly holds it; punch
  damage ×2 (rivals KO in 2 hits), slightly longer reach, different
  swing sound.
- **4 new missions** (respect gates 50/65/80/100): `turf0` প্রথম
  এলাকা দখল — guided capture of the nearest rival turf (৳1,500);
  `boss1` নেতার গাড়ি থামাও — the rival leader's armoured car
  (HP 220) loops the city with an escort car that hunts you (৳2,000);
  `chain1` তিন ঠিকানায় মাল — 3 delivery points, one 4-minute timer
  (৳1,800); `rescue1` সঙ্গীকে ছাড়াও — pick up a gang mate by car;
  wanted is forced to 4 on pickup, drop him at the আস্তানা (৳2,200).
- **Save:** extended with `turfsOwned[]` and `batOwned`, sanitised
  and finite-checked like everything else; the rent clock restarts
  on load.

## Phase 4 — দিন-রাত, রেডিও, বৃষ্টি, ফাইনাল পলিশ

- **🌗 Day/night cycle:** a full cycle is ~6 minutes (day → golden
  sunset → night → dawn), mapped to a 24 h clock shown in the 🕐 pill
  under the respect pill. Sky, fog and sun/hemi light lerp smoothly;
  at night the painted facades swap to a lit-window variant, street
  lamps glow with fake light pools on the road, one real PointLight
  follows the player, vehicles switch on headlights (emissive lamps +
  ground beams), and stars + a moon fade in. Pause menu has a
  **সবসময় দিন** day-lock toggle (saved).
- **📻 Radio (driving only):** the 📻 button cycles three fully
  generative WebAudio stations + off — **ঢাকা FM** (cheerful
  pentatonic synth loop), **ট্রাফিক খবর** (announcement beeps + a
  joke traffic toast every ~45 s), **বৃষ্টি জ্যাজ** (slow chord
  pads). Nothing pre-recorded, nothing copyrighted; the engine sound
  ducks under the music and the master sound toggle still rules.
- **🌧️ Weather:** every ~4–7 minutes a 60–90 s drizzle rolls in —
  rain streaks around the camera, darker/glossier roads, filtered
  rain noise, the odd distant thunder. Wet roads are slippery:
  braking distance grows ~15% (toast warns you once).
- **⏸ Pause + settings:** resume, sound on/off, quality
  (অটো/উচ্চ/কম — কম forces pixelRatio 1.0 and disables rain
  particles), day-lock, a stats line (মোট আয় · মিশন শেষ · এলাকা)
  and **নতুন খেলা** with a two-step confirm. Settings persist in
  the save (`p4` blob, sanitised like everything else).
- **👑 Ending goal:** finish **all 12 missions** and own **all 4
  turfs** → one-time coronation: banner **"👑 তুমি এখন ঢাকার
  রাজা!"**, **+৳10,000** রাজ-বোনাস, and a gold crown on your name
  tag from then on (saved; never fires twice). Free-roam continues.
- **Balance/juice:** crash screen-shake scaled by impact, a 0.8 s
  slow-mo beat before the busted/wasted overlays, police cars ~12%
  faster at 5★, and +10% timer grace on the two tightest missions
  (del3 95→105 s, chain1 240→264 s). Everything else unchanged.

## Phase 5 — পূর্ণতা প্যাক (the "everything they have" pack)

Ordered after a comparison with a certain Play Store gangster game —
same gameplay structure, original Bangladeshi build, still fully
offline and still cartoon-stylised (sparks and dazed falls, no gore).

- **🪖 সেনানিবাস (military base):** the south-east corner is now a
  fenced base — gate, watchtower, two barracks, a helipad, two army
  trucks and **the tank**. Soldiers stand at posts (decorative).
  Taking a military vehicle = theft, instant **3★**.
- **🛡️ ট্যাংক:** very slow, near-indestructible, crushes traffic
  cars aside (drivers flee). The turret tracks your camera aim; the
  cannon (💥 button / F) fires an arcing shell — dust burst, nearby
  cars bounce, gang members fall dazed. 1.2 s cooldown, synth boom.
  Firing near witnesses = **+2★**.
- **🚁 হেলিকপ্টার:** on the helipad. গ্যাস = rise (auto-hover),
  joystick/steering = fly, ব্রেক = descend. Land on streets **or
  rooftops** (exit on a roof and you climb down the stairs at the
  building's edge; re-enter the same way). Hard building hits and
  hard landings damage it. Police can't bust you mid-air.
- **🔫 অস্ত্রের দোকান (gun shop, বাজার):** পিস্তল ৳২,৫০০ (ammo
  ৳১০০/১০ rounds) and রকেট লঞ্চার ৳৮,০০০ (৳৫০০/৫ rockets). On foot
  you get weapon chips 👊/🔫/🚀 + a fire button with mobile-friendly
  auto-aim (nearest rival/zombie/robot in front of you). Pistol:
  2 hits daze a rival; rocket: heavy vehicle damage. Witnessed
  shots raise wanted (+1 / +2). Rivals still never shoot back.
  Behind the shop: a **shooting range** with 5 target boards.
- **🧟 জম্বি এরিনা (সদরঘাট):** ৳২০০ entry, wave survival against
  shambling green zombies (wave N = 4+2N, max 10 at once). Wave
  bonus ৳১০০×N + a health-pack drop. Knocked out? You're dragged
  out (৳১০০ fee, no wasted screen). Best wave is saved and shown
  on the arena sign.
- **🤖 রোবট বস:** a 3.5 m robot (HP 500) stomps the parade ground —
  shockwave rings (jump to dodge) and crushing contact. Only
  rockets (25) and tank shells (50) hurt it; pistol/melee just
  clang. Defeat: **+৳৫,০০০, +৩০ সম্মান**, a saved trophy, and it
  respawns after 10 minutes.
- **🎯 6 new missions (18 total):** ট্যাংক হাইজ্যাক ৳৩,০০০ ·
  আকাশ পথে ডেলিভারি (rooftop landing) ৳৩,০০০ · এরিনায় টিকে থাকো
  (arena wave 3) ৳২,৫০০ · রোবট ধ্বংস ৳৪,০০০ · লক্ষ্যভেদ (range,
  5 boards/60 s) ৳১,৫০০ · শহর জুড়ে রেস (3 checkpoints) ৳২,০০০.
  Respect gates 110–160. **👑 Coronation now needs all 18
  missions** + all 4 turfs (existing kings keep their crown).
- **🏙️ 3D detail pass:** balconies with railings, rooftop parapets,
  water tanks and AC units on the painted buildings; striped shop
  awnings, hanging signboards, tea stalls; zebra crossings, curbs,
  manholes, dustbins, bus shelters, park benches; utility poles
  with sagging overhead wires; traffic signals cycling at two
  junctions; a construction site with a slowly rotating crane; a
  park fountain; rippling ghat water with rocking boats; +44 trees.
  Vehicles got mirrors, door handles, number plates, hubcaps, CNG
  cage bars, rickshaw dome hoods, bus window pillars + roof rails.
  Pedestrians carry bags/phones/umbrellas; police have caps and
  batons; gang members wear chains/scarves. Everything is merged
  or instanced — a day street scene stays ≈330 draw calls.

## Phase scope

- Phase 1: city, on-foot + driving, traffic, police/wanted, money/save.
- Phase 2: rickshaw/bus/bike, vehicle HP, mission system + আস্তানা,
  respect, garage/food/clothes shops, extended save.
- Phase 3: melee combat, rival gangs + 4 turfs, capture/rent/retake,
  bat shop item, 4 new missions, extended save.
- Phase 4: day/night cycle, generative radio, rain weather,
  pause/settings, coronation ending, balance + juice.
- Phase 5: military base + tank + helicopter, gun shop + stylised
  shooting, zombie arena, robot boss, 6 new missions (18 total),
  full 3D detail pass.
- Phase 6: graphics upgrade (below) — looks only, no gameplay changes.
- **The game is feature-complete.** Next step (separate): APK wrap.

## Phase 6 — গ্রাফিক্স আপগ্রেড (graphics upgrade)

Looks-only pass; gameplay, prices, physics and saves are untouched.

- **Light & shadow:** one PCF-soft directional shadow map (1024 px,
  ~76 m ortho box) follows the player; buildings, vehicles, characters,
  trees and merged city props cast, roads/ground receive. The sun
  tracks the day/night cycle; shadows fade out at night (moonlight
  casts none).
- **Materials & textures:** procedural canvas textures upgraded —
  cracked/patched asphalt with worn lane paint and oil stains, tiled
  pavements with grime at the joints, dirt-patched grass, two-tone
  water; facades gained plaster variation, recessed window reveals
  with sills and rain-dirt streaks, base dirt gradients and roller
  shutters. Vehicle paint gets a fake clearcoat (procedural gradient
  cube reflections on the shared vertex-colour material); tyres have
  sidewall rings; texture anisotropy = device max (capped 4).
- **Sky & atmosphere:** gradient sky dome (shader) with sun disc +
  glow and warm sunset haze, 9 drifting cloud sprites, dust motes in
  the daytime air, fog matched to the horizon tone, and a subtle CSS
  vignette over the 3D view.
- **Animation polish:** frame-rate-independent damped limb easing,
  torso weight-shift sway while walking, suspension bounce + crash
  bump on vehicles, visual front-wheel steering, and amber turn
  indicators that blink while a vehicle is actually turning. Shirt
  patterns (stripes/checks) for NPCs. Palm trees (merged geometry)
  along the eastern avenue and around the park.
- **Perf guards:** auto quality degrades in order when FPS < 24 for
  3 s — shadow map 1024→512, shadows off, then pixel ratio. Manual
  "কম" quality disables shadows and forces pixel ratio 1.0. Day
  street scenes stay ≈320–340 draw calls including the shadow pass.

## Phase 7 — CC0 মডেল + BUG-01 ফিক্স (model integration)

Real licensed 3D models replace the procedural cars and characters.
Everything is embedded as base64 in `assets/models.js` and decoded in
memory at boot — the game still makes **zero network requests** and
works identically on GitHub Pages and inside the APK WebView.

- **Cars (Kenney Car Kit 3.1, CC0):** sedan, sedan-sports (new SPORTS
  car — parked at 2 rich spots + rare traffic, top speed above the
  sedan), taxi, police, SUV, van, delivery truck. The kit's external
  `colormap.png` is embedded as a data URL and served to GLTFLoader
  through a LoadingManager URL modifier. Named wheel nodes spin with
  speed and the front pair steers; police cars keep the game's light
  bar, "পুলিশ" signs and light materials.
- **Characters (Quaternius, CC0 via Poly Pizza):** player = Casual,
  pedestrians / gang / zombies = Adventurer clones (SkeletonUtils)
  with real skeletal clips — Idle, Walk, Run, Punch_Left/Right,
  HitRecieve, Death, Gun_Shoot. Per-instance shirt tints keep gang
  colours exact; ~half the NPCs lose the backpack for variety.
  Mixers update only within 48 m and figures hide beyond 62 m
  (player exempt). Police foot figures stay procedural for uniform
  readability (police cars use the Kenney police model).
- **Motorcycle (AliceCassie, CC0):** model swapped in, recoloured per
  instance; its wheels are merged into the body so they don't spin
  separately (accepted trade-off). The bus stays the game's own
  procedural model (the CC-BY bus was not used — no attribution
  needed). Palms stay the Phase 6 procedural merged batch.
- **Outfit shop:** purchases now tint the Casual model's shirt
  material (`Casual2_Body_1` / "LightBrown") in place — save format
  unchanged, old saves load, tint persists across reload (verified).
  The bat attaches to the right wrist bone on skinned figures.
- **BUG-01 fix (police spawn):** when no avenue crossing is inside
  the 26–65 m band, units now ring-spawn on the nearest road at
  ~30 m instead of falling back to the thana up to ~80 m away, and
  the escape timer holds while any active unit is closing distance.
  Verified: remote spot (10,100) spawns at exactly 30.0 m, chase
  closes to 2.4 m, stationary player is busted; control spot (10,30)
  unchanged (27.3 m spawn, bust works). Bust math untouched.
- **Perf:** day street scene ≈ 287–292 draw calls (down from Phase
  5's 324–364). Auto-quality ladder still owns shadows/pixelRatio.
- **Sizes:** `index.html` 356,771 B; `assets/models.js` 6,430,607 B;
  total payload ≈ 8.2 MB including three.js and the vendored
  GLTFLoader / BufferGeometryUtils / SkeletonUtils addons.
- A CC0 credit line for the model authors sits in the pause menu.
  If model parsing ever fails, the game silently falls back to the
  Phase 6 procedural meshes (`P7.ok = false`).
