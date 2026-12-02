# ঢাকা আন্ডারওয়ার্ল্ড (Dhaka Underworld) — Phase 1

Offline, single-player, GTA-style open-world gangster game set in a
stylised Dhaka. One self-contained `index.html` + vendored Three.js
(`vendor/three.module.js`). **No network code at all** — no server, no
accounts; progress saves to `localStorage`.

## Play

Open `index.html` (any static server or the future APK wrapper),
hold the phone **landscape**, enter a name, tap **খেলা শুরু**.

- 🚶 Left joystick to walk (floating — it appears where your thumb lands),
  drag right side to look, **দৌড়** hold to run, **লাফ** to jump.
- 🚗 Walk up to a parked car → **🚗 ওঠো**. Driving: joystick steers,
  **গ্যাস / ব্রেক-রিভার্স** pedals on the right. **🚪 নামো** to get out.
  Desktop: WASD/arrows, Shift run, Space jump, E enter/exit.
- ⭐ Wanted system: stealing a car in front of witnesses, hitting
  pedestrians, repeated crashes, or ramming police raises your stars
  (max 5). Police cars (flashing light bars, siren) chase you.
  Break away — no police within 40 m for 6 s — to escape and earn a
  bonus. Get cornered while stopped/on foot for 3 s → **বাস্টেড**:
  10% fine (min ৳100), respawn at the থানা. Health reaching 0 →
  hospital, ৳200 fee.
- 💵 20 hidden cash bundles (৳200 each) sparkle around the city.
  Start money ৳5,000. Minimap (top right) shows roads, police blips,
  cash blips, থানা (blue) and হাসপাতাল (red).

## World

~320×320 m city: পুরান ঢাকা (dense painted lanes), মতিঝিল (office
towers + Bangla billboards), বস্তি এলাকা (tin-roof houses), গুলশান
আবাসিক, শাহবাগ park, and the সদরঘাট river strip with boats. Traffic
(9 vehicles on road loops) stops for obstacles; 10 detailed
pedestrians walk the pavements, flee from fast cars and shout Bangla
warnings. Vehicles: sedan, green CNG auto-rickshaw, pickup — plus
white-blue police sedans.

## Tech notes

- Three.js r160 vendored; static city geometry is batched/instanced
  (facades, roofs, tanks, tin houses, lamps, trees) for low draw calls.
- Characters reuse the Dhaka World v4.3 detailed builder (canvas
  faces, hair, two-segment limbs); the player wears sunglasses.
- All sound is WebAudio-synthesised (engine, siren, crashes, chimes);
  toggle top-right, off by default.
- Auto quality: pixel ratio steps down if FPS stays under 45.
- Save: `localStorage` key `du-save-v1` (money, position, cash taken),
  auto-saved every 10 s and when the tab hides. "নতুন খেলা" in the
  start screen / menu wipes it.
- `window.__game` exposes state + test hooks (teleport, setWanted, …).

## Phase 1 scope

Foundation only: city, on-foot + driving, traffic, police/wanted,
money/save. Missions, weapons, gang territory, day/night and shops
are later phases.
