# Changelog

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
