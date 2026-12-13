<p align="center"><img src="docs/img/icon.jpg" width="420" alt="Aurum app icon"></p>

<h1 align="center">Aurum</h1>
<p align="center"><b>Recovery, sleep and strain coaching for the fitness band you already own. Free, private, no subscription.</b></p>

<p align="center">
<img alt="Version" src="https://img.shields.io/badge/version-0.8.0%20beta-F5B942">
<img alt="Platform" src="https://img.shields.io/badge/platform-Android%209%2B-3DDC84?logo=android&logoColor=white">
<img alt="Price" src="https://img.shields.io/badge/price-free-2FBF71">
<img alt="Subscription" src="https://img.shields.io/badge/subscription-none-2FBF71">
<img alt="Privacy" src="https://img.shields.io/badge/data-stays%20on%20your%20phone-6C63FF">
<img alt="Stars" src="https://img.shields.io/github/stars/sudhanshuafr/aurum?style=social">
</p>

<p align="center">
<a href="https://github.com/sudhanshuafr/aurum/raw/main/downloads/Aurum-0.8.0.apk"><b>⬇ Download the APK (6 MB)</b></a> ·
<a href="#features">Features</a> ·
<a href="#faq">FAQ</a> ·
<a href="CHANGELOG.md">Changelog</a> ·
<a href="docs/aurum-launch.mp4">Launch video</a>
</p>

<p align="center"><img src="docs/img/preview.gif" width="300" alt="Aurum in 15 seconds"></p>

<p align="center"><b>⭐ If Aurum helps you, star the repo.</b> It's a one-person project, and stars help other people find it.</p>

---

## Contents
- [Why Aurum](#why-aurum)
- [Works with](#works-with)
- [Features](#features)
  - [Home: one answer every morning](#home-one-answer-every-morning)
  - [Recovery](#recovery)
  - [Sleep](#sleep)
  - [Strain, workouts and steps](#strain-workouts-and-steps)
  - [Body battery and stress](#body-battery-and-stress)
  - [Calories: active vs resting](#calories-active-vs-resting)
  - [Vitals and health monitor](#vitals-and-health-monitor)
  - [Biological age and pace of ageing](#biological-age-and-pace-of-ageing)
  - [Peak: physical and mental form](#peak-physical-and-mental-form)
  - [Journal, habits and experiments](#journal-habits-and-experiments)
  - [Trends](#trends)
  - [Your companion](#your-companion)
  - [Simple or detailed](#simple-or-detailed)
  - [Widgets](#widgets)
- [Aurum vs subscription trackers](#aurum-vs-subscription-trackers)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Privacy](#privacy)
- [Install](#install)
- [Feedback](#feedback)
- [Disclaimer](#disclaimer)

*All screenshots use demo data.*

---

## Why Aurum

Your band already measures heart rate, HRV, sleep stages, steps, breathing and skin temperature, but it shows them as a pile of numbers. Aurum reads all of it and gives you the meaning:

- **One clear answer each morning** instead of twenty charts.
- **Compared with *your* normal**, not a population average. An athlete with an HRV of 120 and someone with an HRV of 22 both see a mid-range score on an ordinary day; only real changes move it.
- **Plain words.** "Weekend shift: +1h 10m" instead of "social jetlag 1.2 h".
- **No subscription** for features you'd normally pay monthly for.

## Works with

| Device | How it connects |
|---|---|
| **Amazfit Helio Strap** | Directly over Bluetooth: heart rate, beat-to-beat HRV, sleep stages, SpO₂, skin temperature, breathing, stress, steps. Sign in with Zepp once and it pairs itself, or pair manually with the strap's key. |
| **Galaxy Watch** | Through Samsung Health → Health Connect. Nothing to install on the watch. An optional watch app adds live heart rate during workouts. |
| **Fitbit, Pixel Watch, Oura and other wearables** | Through Health Connect, including your full history. |
| **Bluetooth heart-rate straps** (Polar, Wahoo, Coospo, Garmin HRM…) | Directly over Bluetooth for precise workout heart rate. |
| **Just your phone** | Steps and any sleep your phone records, via Health Connect. |

Aurum combines everything you connect, and shows how closely two devices agree when they measure at the same time.

---

## Features

### Home: one answer every morning

<img src="docs/img/home.jpg" width="300" align="right" alt="Home screen">

- **Living sky:** the header changes with the time of day (dawn, day, dusk, night with stars) and with how you are: clear skies when you're charged, drizzle when you need rest.
- **Three rings:** Recovery, Strain (with today's target) and Sleep.
- **Your coach** in one sentence: what kind of day it is and what to aim for.
- **Today at a glance:** steps against your goal, active calories, time asleep against your need, resting heart rate and HRV.
- **Body battery** with what sleep recharged and what the day used.
- **Morning check-in** (5 seconds), daily goals and streaks, your week at a glance.
- Every card can be **moved, hidden or brought back** under *Edit home*.

<br clear="right">

### Recovery

<img src="docs/img/recovery.jpg" width="300" align="right" alt="Recovery screen">

How ready your body is today, from 1 to 99 %:

- Built from your **overnight HRV, resting heart rate and sleep**, each compared with your own recent normal.
- **Warning signs** such as a real rise in skin temperature or breathing rate, or low overnight oxygen, pull it down, but only beyond your normal night-to-night variation.
- **What drove it:** which signal helped or held it back today, and *behind the change*: likely causes like alcohol, a hard session or a late night.
- A **strain target** for the day that matches your recovery.
- **Nervous-system balance** and **resilience** over the last weeks.

<br clear="right">

### Sleep

<img src="docs/img/sleep.jpg" width="300" align="right" alt="Sleep screen">

- **Sleep score** where time asleep matters most: a 4.5-hour night can't score well however deep it was.
- **Your personal sleep need**, learned from the nights after which you recovered well, plus extra after hard days or a run of short nights.
- **Night timeline** with awake, REM, light and deep sleep, and stages against typical ranges.
- **Naps** count toward your sleep and recharge your body battery.
- **Tonight's plan:** when to switch off to get what you need.
- **Sleep details** in plain words: asleep in bed, deep + dream sleep, how much your heart slowed, weekend shift, sleep owed.

<br clear="right">

### Strain, workouts and steps

<img src="docs/img/strain.jpg" width="300" align="right" alt="Strain screen">

- **Strain (0–21)** from how hard your heart worked all day, with a daily target from your recovery.
- **Workouts are found automatically** from heart rate, step cadence and movement: walk, brisk walk/hike, run, cycling, strength training, interval training. Tap ✕ if one is wrong.
- Log any **activity or sport**, or **strength sets** with a muscle map.
- **Steps** with an adaptive daily goal, or set your own with − / + from the Steps card.
- **Fitness & freshness**, training load against your usual, heart-rate zones and **cardio fitness (VO₂max)** with a fitness age.

<br clear="right">

### Body battery and stress

- **Body battery (0–100)** charges while you sleep and nap, and drains with effort and stress, continuously from last night's bedtime. It predicts where you'll be by evening.
- **Stress** through the day from heart rate and HRV while you're still. Raised heart rate after a workout counts as recovery, not stress.

### Calories: active vs resting

- **Active** calories are the headline: movement and workouts, from heart rate and steps. You never wake up to "300 burned".
- **Resting** calories (your body's running cost, from height, weight, age and sex) are shown separately.
- **Fuel:** log meals for your balance and a protein target; with a few weeks of food and weight logs Aurum works out your real daily burn.

### Vitals and health monitor

<img src="docs/img/vitals.jpg" width="300" align="right" alt="Vitals screen">

- Resting HRV, resting heart rate, breathing rate, blood oxygen, skin temperature and VO₂max, each with **your normal range** shaded.
- Tap any metric for the **last 24 hours, 7 days or 30 days**, what it means for you and what to do next. Heart rate shows the whole last day.
- The **health monitor** speaks up only when several signals move together for a while, the pattern of getting run-down, not on one odd night.

<br clear="right">

### Biological age and pace of ageing

<img src="docs/img/bio-age.jpg" width="300" align="right" alt="Biological age screen">

- **Biological age** from fitness, resting heart rate, HRV, steps, sleep and regularity, body composition and a short lifestyle survey. Add a blood test for a sharper estimate.
- **Smoothed week to week**, so one good or bad day barely moves it.
- **Pace of ageing:** how many years your body ages per calendar year, and which areas (heart & fitness, activity, sleep, body, lifestyle) push it up or down.
- What each habit adds to or takes off your age compared with people your age.

<br clear="right">

### Peak: physical and mental form

<img src="docs/img/peak.jpg" width="300" align="right" alt="Peak screen">

- **Peak Body** and **Peak Mind** (0–100): how close you are to your best, physically and mentally.
- Day, week, month and year views for **long-term trends**.
- Changes only show as improving or declining when they're real and consistent.

<br clear="right">

### Journal, habits and experiments

<img src="docs/img/journal.jpg" width="300" align="right" alt="Journal screen">

- **Morning check-in:** mood, energy and anything weighing on you (travel, deadlines, illness…). It nudges your scores a little and adjusts your strain target.
- **Habits:** tag your days (alcohol, late meal, meditation, magnesium…). Aurum shows which habits really change *your* next-morning recovery.
- **Experiments:** test one change, like 5 g creatine or no caffeine after noon. Aurum compares your chosen number before vs with it, allowing for training, sleep, weekends and alcohol, and tells you: better, worse, or no real difference. Tick "done today" so only real days count.

<br clear="right">

### Trends

<img src="docs/img/trends.jpg" width="300" align="right" alt="Trends screen">

Your history over 7 days, 30 days, 90 days or a year: every metric, the last 30 days against the 30 before, a balance chart for the week, a recovery calendar, and how your habits link to your scores. In Simple mode it's one tap away at the end of Home rather than a tab, so the daily view stays calm.

<br clear="right">

### Your companion

<p align="center"><img src="docs/img/companions.jpg" width="460" alt="Companions"></p>

A cat, a puppy or an egg pet that lives your mood: bouncy when you're charged, calm on a steady day, napping when you need rest, jittery when you're stressed. Pick one, choose its colour and give it a name.

### Simple or detailed

<img src="docs/img/welcome.jpg" width="300" align="right" alt="Welcome screen">

On first launch Aurum asks how it should feel, a few details about you, what you wear, and which companion you'd like.

- **Simple:** the essentials on each page, in plain words.
- **Detailed:** every chart and number.

Switch any time in *You → Appearance*. Every page's cards can be reordered (long-press and drag) or hidden, and the section tabs can be arranged too. Light and dark themes, frosted glass, haptics.

<br clear="right">

### Widgets

<p align="center"><img src="docs/img/widgets.jpg" width="760" alt="Home-screen widgets"></p>

Home-screen widgets for your rings, sleep, your week and trained muscles, in light and dark.

---

## Aurum vs subscription trackers

| | Aurum | Typical recovery-tracking subscription |
|---|---|---|
| Price | **Free** | Monthly subscription |
| Hardware | **The band or watch you already own** | Their own band |
| Recovery, sleep, strain, body battery | ✅ | ✅ |
| Scores against **your own** normal | ✅ | Varies |
| Biological age and pace of ageing | ✅ | Often extra |
| Habit and experiment insights | ✅ | Varies |
| Account required | **No** | Yes |
| Where your data lives | **Only on your phone** | Their cloud |

## FAQ

**Is it really free?** Yes. No subscription, no ads, no account.

**Which phones work?** Android 9 or newer. iPhone isn't supported yet.

**Do I need the Zepp app?** Only once, if you use the Helio Strap's Zepp sign-in to pair. After that Aurum talks to the strap directly. Force-stop Zepp before pairing so it doesn't hold the strap.

**My account uses Google/Apple sign-in and Zepp asks for a "challenge".** That page is Zepp's own website. Use your Zepp email and password if your account has one, or pair manually with the strap's key under *You → Devices*.

**Is my health data uploaded anywhere?** No. Everything is computed and stored on your phone. You can export it as a spreadsheet.

**How accurate is it?** Aurum uses published methods for HRV, heart rate, sleep and training load, compares you with your own baseline, and is tested against many simulated people. It's a wellness tool, not a medical device.

**Why is my first week "calibrating"?** Aurum learns your normal over the first 1–2 weeks. Scores get more personal as data builds up.

**How do I update?** The app checks this repo for new versions once a day. Install the new APK over the old one; your data stays.

## Roadmap

- [ ] Official GitHub Releases with automatic update downloads
- [ ] More languages
- [ ] More bands that work directly over Bluetooth
- [ ] iPhone version (exploring)
- [ ] Google Play release

Have an idea? [Open a feature request](../../issues/new/choose). Upvote others with 👍.

## Privacy

- **Everything stays on your phone.** No account, no cloud, no ads, no tracking.
- The open-source edition uses the internet only to sign in to Zepp once (to get your strap's key) and to check GitHub for app updates.
- Export all your data as a spreadsheet any time (*You → Profile*).

## Install

1. Download **[Aurum-0.8.0.apk](https://github.com/sudhanshuafr/aurum/raw/main/downloads/Aurum-0.8.0.apk)** on your Android phone (Android 9 or newer).
2. Open it. If asked, allow your browser or file manager to install apps.
3. Follow the welcome screens: pick your style, enter a few details, choose what you wear.
4. Updates install over the old version and keep your data.

SHA-256: `ba29fae44ef65ce54eb33b6ad67faf2eb04618be765f4e69784761fdd9657ced`

## Feedback

**⭐ Star the repo** to follow new versions, and share it with a friend who has a fitness band.

Found a bug or have an idea? Use **You → Appearance → Feedback & bugs** in the app (it opens an email with your phone model and app version filled in), or [open an issue](../../issues/new/choose).

## Disclaimer

Aurum is a **wellness app, not a medical device**. It does not diagnose, treat, cure or prevent any condition; talk to a doctor about any health concern. Aurum is an independent project and is **not affiliated with or endorsed by** Amazfit, Zepp Health, Samsung, Google, Fitbit, Oura, Polar, Wahoo, Garmin or any other brand mentioned; names are used only to say which devices it works with. Beta software: use at your own risk.

<sub>Launch video music: Sascha Ende, ende.app (CC BY 4.0). Bluetooth protocol code adapted from OpenStrap (MIT OR Apache-2.0).</sub>
