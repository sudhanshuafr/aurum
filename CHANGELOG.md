# Changelog

## 0.9.6j (beta), December 2026

- Under-the-hood stability & reliability fixes (no visual or workflow changes): fixed BLE live HR disable/start race, stale reconnect/sync guards, Find my band double-tap race, backup restore flush synchronization, water cross-date race, Health Connect insert retry/bounds guards, live workout foreground service keepalive, smart alarm snooze cancellation, `GattClient` null safety, and AI food auto-search rotation guard

## 0.9.6i (beta), December 2026

- Live workout fix: tapping the notification to reopen Aurum no longer ends an active workout
- Database safety: handles downgrades from newer test databases cleanly without crashing or losing data
- Band battery fix: drops BLE connection priority to low power when idle (raising only during sync), unsubscribes live HR and history notifications when not needed, and throttles background syncs
- Shared date bar & calendar picker across Home, Recovery, Strain, Sleep, Vitals, Fuel and Cycle
- Fuel: added daily water intake tracker (interactive glass grid, editable goal/cup size, and Health Connect hydration sync) plus direct "Ask AI" search from Add food and 1-tap Save to My foods
- Devices & notification: displays Helio Strap charging status with animation and firmware version

## 0.9.6g (beta), December 2026

- Performance & battery: one-time 14-day backfill with Health Connect prefetch, batched sleep/nap queries, linear fitness-fatigue calculation, and stopped idle 10s band flush loop when disconnected
- Reliability: fixed BLE heart-rate strap error reconnect loops, date-switch refresh race, Health Connect 24h heart-rate continuity across midnight, and Wear HR Stream permission re-prompt
- Languages & UI: fixed `%s`-only translation templates, locale-aware date formatting, Zepp sign-in localization, and 48dp touch targets in bottom navigation and Cycle

## 0.9.6f (beta), December 2026

- Midnight rollover: Home, widgets, Journal and Cycle now roll over automatically to the new day at midnight while background sync stays running (history browsing stays on the day you picked)
- Band vibration & Find my band: fixed silent BLE disconnects and channel stalls that stopped Find my band, goal-reached buzzes and live signal strength until reconnecting; added a 3-minute link watchdog and clearer status while connecting
- Health Connect sync (strap): now also writes respiratory rate, distance, active & total calories, skin temperature, VO2max and mapped workout types (tap "Allow new data types" in You → Devices)
- Stability & responsiveness: moved smart-alarm and screen database reads off the main thread, guarded backup restore against background writes, fixed refresh lockups, and hardened Wear OS and BLE heart-rate services

## 0.9.6d (beta), December 2026

- Languages: English, Español, Français, Deutsch, Русский, Українська, हिन्दी, 中文, 日本語 (You → Appearance → Language, or follows your phone)
- Saved meals add back as their separate foods, so you can adjust each one
- Smart alarm fixes: the smart window now opens before the alarm, asks for the alarm permission on Android 12+, snooze can't crash, live clock
- Fixes: barcode scanning on Samsung and Pixel, sturdier Health Connect sync and food lookup, updates must match their checksum

## 0.9.6c (beta), December 2026

- Calories-burned goal now counts active calories only (movement and workouts), the same number as Today's energy
- Calorie goal: set your own daily number (e.g. 2,000 kcal) besides the weight-change plans

## 0.9.6b (beta), December 2026

- Exercise progress: pick an exercise from a searchable dropdown
- Rest timer tells you when rest is over: sound (headphones too), phone vibration or a band buzz, your choice
- The background notification and band link come back by themselves when you open Aurum or restart your phone

## 0.9.6 (beta), December 2026

- Smart alarm (Sleep page): wakes you in light sleep up to 30 min before your alarm, using your band's heart rate; a backup alarm on the band rings at the exact time
- Scan food barcodes (Add food → Scan barcode): looks up packaged foods on Open Food Facts and remembers them for offline scans
- Set a daily calories-burned goal in Fuel; your band buzzes when you reach it

## 0.9.5 (beta), December 2026

- Find my band (You → Devices): your Helio Strap vibrates and a live signal meter shows how close you are; stops after 60 s or when you tap Stop
- Restart band (You → Devices), shown when your band offers it; it reconnects by itself
- Your strap buzzes when you reach a goal, even with the app closed: steps, Move ring, strain target or active calories (choose in You → Devices)

## 0.9.4 (beta), December 2026

- Band reconnects by itself when you come back in range (no more stuck on "Connecting"), and right away when you open the app
- Bio age widget now shows the same number as the app
- Focus views change Home cards too, and show which one is on

## 0.9.3 (beta), December 2026

- Workout routines: build your own split (Push / Pull / Legs or any custom one) from the library or your own exercises, then start it and log set by set
- PR badges as you lift (heaviest weight, best estimated 1RM, best set volume)
- Exercise progress charts in Trends and Strain: see your progressive overload
- Import lifts from Strong, Hevy or Lyfta (CSV, You → Your data)
- Sleep: time in bed before falling asleep now shows as awake; Total sleep and Actual sleep both shown; set your own bedtime if the band missed it
- Focus views (You → Appearance): one tap for Fuel, Lift, Recovery or Full data; tabs and Home cards both change
- Optional: sync your Helio Strap's data to Health Connect (You → Devices)

## 0.9.2 (beta), December 2026

- Back up to a file and restore it (You → Your data): history, logs and settings move with you to a new phone
- Bug reports include the last week's scores and any recent crash, so problems get fixed faster (no name or account)
- Update check is more reliable on networks that block some GitHub servers, and never says "up to date" when it couldn't check

## 0.9.1 (beta), December 2026

- Sleep start: the band moves a night's start later as it syncs; Aurum now keeps the earliest time it reported, which matches when people actually fell asleep

## 0.9.0 (beta), December 2026

- Meal impact (Fuel page): how much each meal raises your heart rate and for how long, and, once there are enough nights, how late meals, big dinners or alcohol change your overnight heart rate, HRV and deep sleep
- Levels, streaks and badges now count from the day you installed Aurum; imported Health Connect history still feeds your scores

## 0.8.9 (beta), December 2026

- Period days in one tap: flow (light, medium, heavy) and how you feel, from the Cycle page or + Log. The first day after a break is saved as the period start
- Live workout asks what you're doing first, so calories fit the workout (strength work counts less per heartbeat than cardio)

## 0.8.8 (beta), December 2026

- Live workout dashboard: big live heart rate in zone colours, timer, calories, strain, average and peak, time in zones; the screen stays on, and you save it as a workout when done (Strain → Live workout)

## 0.8.7 (beta), December 2026

- Helio Strap: set alarms on the band (Devices → band, while connected). It vibrates on your wrist, with optional smart wake
- Fixed: walks were counted twice, as effort and as stress, which could drain body battery to 0 on an active day
- Body battery drains more slowly when it's low, so a hard day ends low but not stuck at 0
- Pottering about no longer counts as exercise: strain and active calories only count real walking (60+ steps a minute) or workouts
- Better automatic workout detection, checked against lab activity data (PAMAP2): a walk with a short stop stays one walk, housework isn't a walk, and unclear sessions are called "Activity" instead of a guess
- Fixed: detail sheets shook up and down when pulled past the top
- Fixed: repeated sleep stages from the band could make time asleep longer than time in bed
- Recovery and sleep scores are unchanged by this update

## 0.8.6 (beta), December 2026

- Distance for walks and runs the band detects on its own: about how far and your pace, estimated from your steps and height (the band has no GPS, so no route)
- Today's distance on the Steps card
- Activities Aurum found on its own carry a small "Auto" badge
- Only real walks and runs are listed as activities: steps around the house still count toward your steps, but aren't called a walk
- A new, simpler app icon

## 0.8.5 (beta), December 2026

- Updates: Aurum tells you when a new version is out, shows what changed, and downloads and installs it for you (checked against its published SHA-256; Android asks you to confirm)
- Sleep start uses the band's own "fell asleep" time when its stage list starts later
- Devices → band: see the band's sleep times for each night, as it reported them
- Fixed: calories and strain no longer count heart rate from before midnight (about 100–150 kcal too much for early sleepers)
- Fixed: older days now update when missed band history syncs later
- Fixed: missing days no longer mix into body battery, learned sleep need or insights
- Body battery uses the women's training-load formula for women
- Bio age and fitness compare your sleeping resting heart rate fairly (converted to the awake value the studies used)
- Cycle phase stops after a long gap in logged periods instead of staying luteal
- Food search finds accented names (crème, bœuf) from a plain keyboard
- High heart-rate alert only fires when the rate stays high
- Health Connect history import retries a month instead of skipping it when the phone is busy
- Many smaller stability and security fixes from a full code review

## 0.8.4 (beta), December 2026

- Better sleep detection: a heart-rate sleep/wake model, tested against lab sleep studies (31 people, polysomnography). Waking up in the middle of the night counts as one night with time awake, not a night plus a nap. Lying awake in bed is no longer counted as sleep
- Naps you were awake for (a film in bed) are left out, and you can remove one with ✕
- Body battery now follows Recovery: a poor recovery night can't refill it to 100
- Steadier, fairer Recovery: HRV is read together with its 7-night average (Plews et al.), so one odd night can't swing it. Your own baseline counts from day one, so people with naturally high HRV no longer get inflated scores in their first weeks
- Sleep consistency is now based on the Sleep Regularity Index (Phillips et al. 2017)

## 0.8.3 (beta), December 2026

- 15,000+ foods from around the world: the USDA and French CIQUAL food tables plus hand-checked European and American classics
- Describe your meal: type or say "2 rotis, dal and a banana" and Aurum finds the foods and amounts, offline
- Log food by voice
- Optional "use your own AI" (Claude, OpenAI, Gemini, or one on your own computer) to estimate a meal from a photo or a description
- Headline chip on the Strain, Fuel and Cycle pages

## 0.8.2 (beta), December 2026

- Food tracking: search 270+ foods from around the world, pick servings or grams, and log by breakfast, lunch, snacks and dinner
- Calories worked out from protein, carbs and fat, or typed in; fibre, sugar, sodium, vitamins and minerals too
- My foods: save foods and whole meals you eat often and log them again with one tap
- Calorie goal: lose, keep or gain weight, with calories left for today
- Meals from Zepp, Samsung Health and other food apps come in through Health Connect
- Periods, VO2max, skin temperature and bone mass from Health Connect
- Gym log: recent exercises, what you did last time, sets filled in for you and a rest timer
- Quicker activity logging, and log your weight by hand
- "Check for updates" works again

## 0.8.1 (beta), December 2026

- Fixed the Zepp sign-in screen: the email and password boxes are no longer cut off, and stay in view while you type
- Hid "Login with Challenge", which needs a code most people can't get; Google sign-in still works

## 0.8.0 (beta), December 2026

First public beta.

- Recovery, sleep score and personal sleep need, strain, body battery and stress, all compared with your own normal
- Fair scoring: ordinary night-to-night ups and downs don't pull your scores down; only real changes do
- Active and resting calories shown separately
- Naps count toward sleep and body battery
- Automatic workout detection (walk, run, cycling, strength, intervals)
- Biological age with a smoothed pace of ageing
- Journal, habit insights and before/after experiments
- Simple or detailed app, plus cat, puppy and egg-pet companions
- Works with the Amazfit Helio Strap (direct Bluetooth), Galaxy Watch, Health Connect devices and Bluetooth heart-rate straps
- In-app update check and feedback by email
