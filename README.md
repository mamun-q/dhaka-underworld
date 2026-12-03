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

## Phase scope

- Phase 1: city, on-foot + driving, traffic, police/wanted, money/save.
- Phase 2: rickshaw/bus/bike, vehicle HP, mission system + আস্তানা,
  respect, garage/food/clothes shops, extended save.
- Phase 3: melee combat, rival gangs + 4 turfs, capture/rent/retake,
  bat shop item, 4 new missions, extended save.
- Phase 4: day/night cycle, generative radio, rain weather,
  pause/settings, coronation ending, balance + juice.
- **The game is feature-complete.** Next step (separate): APK wrap.
