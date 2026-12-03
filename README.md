# ঢাকা আন্ডারওয়ার্ল্ড (Dhaka Underworld) — Phase 2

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
  (~205 measured at spawn in headless SwiftShader).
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

## Phase scope

- Phase 1: city, on-foot + driving, traffic, police/wanted, money/save.
- Phase 2: rickshaw/bus/bike, vehicle HP, mission system + আস্তানা,
  respect, garage/food/clothes shops, extended save.
- Later: gang territory, more missions, day/night, polish → APK.
