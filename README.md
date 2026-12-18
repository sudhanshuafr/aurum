<p align="center"><img src="docs/img/app-icon.png" width="112" alt="Aurum app icon"></p>

<h1 align="center">Aurum</h1>
<p align="center"><b>Your fitness band collects a lot of numbers. Aurum tells you what they mean.</b></p>

<p align="center">
<img alt="Version" src="https://img.shields.io/badge/version-0.9.6i%20beta-F5B942">
<img alt="Android" src="https://img.shields.io/badge/Android-9%2B-3DDC84?logo=android&logoColor=white">
<img alt="Free" src="https://img.shields.io/badge/price-free-2FBF71">
<img alt="No subscription" src="https://img.shields.io/badge/subscription-none-2FBF71">
<img alt="Private" src="https://img.shields.io/badge/your%20data-stays%20on%20your%20phone-6C63FF">
<img alt="Stars" src="https://img.shields.io/github/stars/sudhanshuafr/aurum?style=social">
</p>

<p align="center">
<a href="https://github.com/sudhanshuafr/aurum/raw/main/downloads/Aurum-0.9.6i.apk"><b>⬇ Download for Android (free, 9 MB)</b></a> ·
<a href="#what-you-get">What you get</a> ·
<a href="#questions">Questions</a>
</p>

<p align="center"><img src="docs/img/preview.gif" width="260" alt="Aurum in 15 seconds"></p>

---

## The problem

Fitness bands and watches track your heart, sleep and steps all day and night. But most apps just show you charts full of numbers like *HRV 62 ms* or *resting heart rate 54*. What are you supposed to do with that?

## What Aurum does

Aurum reads the data your band already collects and turns it into simple, everyday answers:

- 🌅 **Am I ready for today?** A morning score that tells you whether to push hard or take it easy.
- 😴 **How well did I sleep?** And how much sleep *you* actually need.
- 🏃 **How hard did I work?** Your workouts are spotted automatically.
- 🔋 **How much energy do I have left?** A battery for your body that fills up when you sleep and drains through the day.
- 🍽️ **What am I eating?** Log meals in seconds from 15,000+ foods, or bring them in from Zepp and other food apps, and see how many calories you have left.
- 🎂 **How old is my body, really?** An estimate of your body's age based on your fitness and habits.

It's **free**, needs **no account**, shows **no ads**, and **keeps all your data on your phone**.

> ⭐ **If you find Aurum useful, please star this page.** It's made by one person, and stars help others discover it.

---

## Does it work with my device?

| You have… | Works? |
|---|---|
| **Amazfit Helio Strap** | ✅ Connects directly. Sign in once and it sets itself up. |
| **Samsung Galaxy Watch** | ✅ Through the Samsung Health app. Nothing to install on the watch. |
| **Fitbit, Pixel Watch, Oura ring** and other devices that sync with Google's Health Connect | ✅ Includes your past data too. |
| **Chest or arm heart-rate strap** (Polar, Wahoo, Coospo…) | ✅ Connects directly for workouts. |
| **No wearable, just a phone** | ✅ Steps and any sleep your phone tracks. |
| **Food apps** (Zepp, Samsung Health, MyFitnessPal…) | ✅ Meals you log there show up in Aurum through Health Connect. |

You need an **Android phone** (Android 9 or newer). iPhone isn't supported yet.

---

## What you get

*All screenshots use made-up example data.*

### 🌅 A morning answer, not a wall of numbers

Open the app and the first screen tells you:

- **Recovery:** how ready your body is today (higher is better)
- **Strain:** how hard you've pushed yourself, and how much to aim for today
- **Sleep:** how good last night's sleep was

A friendly coach sums it up in one sentence, like *"Steady and ready. A focused session will move you forward."*

The picture at the top even changes with the time of day and with how you're doing: sunny when you're well rested, rainy when you need a break.

<p align="center"><img src="docs/img/home.jpg" width="260" alt="Home screen"></p>

### 💚 Recovery: should you push or rest?

Every morning, Aurum checks your heart and your sleep and gives you a score from 1 to 99%.

- **Green (high):** a great day to train hard.
- **Yellow (middle):** a normal day, so go steady.
- **Red (low):** your body is asking for rest.

The important part: Aurum compares you **with yourself**, not with other people. Everyone's "normal" is different, so the score only moves when something has really changed for *you*. It also tells you *why*: a late night, a hard workout or a drink the evening before.

<p align="center"><img src="docs/img/recovery.jpg" width="260" alt="Recovery screen"></p>

### 😴 Sleep you can understand

- A **sleep score** for last night
- **How much sleep you need**, learned from your own good nights rather than a one-size-fits-all 8 hours
- A **timeline of your night**: light sleep, deep sleep, dream (REM) sleep and time awake
- **Naps count too**, and they recharge your energy. Not really asleep? Tap ✕ to remove one
- **Lying awake in bed isn't counted as sleep.** Aurum checks the band's sleep against your heart rate, steps, skin temperature and stress, using a sleep/wake model tested against lab sleep studies ([how it was tested](docs/sleep-validation.md))
- A suggested **bedtime for tonight**

<p align="center"><img src="docs/img/sleep.jpg" width="260" alt="Sleep screen"></p>

### 🏃 Workouts and steps, tracked for you

- Aurum **notices your workouts automatically**: walking, running, cycling, weights or interval training. No buttons to press.
- **Live workout dashboard**: big live heart rate in zone colours, timer, calories and strain on your phone screen during a workout.
- **Alarms on your Helio Strap**: set them in the app; the band vibrates on your wrist, with optional smart wake.
- **Walks and runs get a distance and pace**, even when you never started a workout, estimated from your steps and height. The band has no GPS, so there's no map route.
- Log anything yourself in a few taps. The **gym log** remembers what you lifted last time, fills in your next set and runs a rest timer between sets.
- A **daily step goal** that adjusts to you, or set your own.
- Calories split into **"active"** (from moving) and **"resting"** (what your body uses anyway), so you don't wake up to "300 calories burned" and wonder why.

<p align="center"><img src="docs/img/strain.jpg" width="260" alt="Workouts screen"></p>

### 🍽️ Food and calorie tracking

**Meal impact:** see what each meal does to your heart rate, and over time how late or heavy dinners and alcohol change your nights. Only Aurum ties your food log to your overnight heart rate and sleep.


- **Just say or type what you ate**: "2 rotis, a katori of dal and a banana". Aurum finds the foods and amounts on your phone, offline, and you check them before they're logged. Works by voice too 🎤.
- **Search 15,000+ foods** from around the world: hand-checked Indian, European, American, Italian, Mexican, Chinese, Japanese, Thai and Middle Eastern dishes, plus the full USDA and French CIQUAL food tables. Works offline.
- Log by **breakfast, lunch, snacks and dinner**, in servings or grams.
- **Recent foods and My foods**: save foods, home recipes or a whole usual breakfast, then log them again with one tap.
- Calories are **worked out from protein, carbs and fat**, or you can type them in. Add fibre, sugar, sodium, vitamins and minerals if you like.
- Pick a **goal** (lose, keep or gain weight) and see **calories left** for today, based on what *your* body actually burns.
- Already log food in Zepp or another app? Those meals come in automatically.
- **Optional: use your own AI.** Connect Claude, OpenAI, Gemini, or an AI running on your own computer (Ollama, LM Studio) to estimate a meal from a **photo** or a description. Your meal goes only to the AI you chose, only when you tap the button; your key stays encrypted on your phone.

<p align="center"><img src="docs/img/food.jpg" width="260" alt="Food tracking screen"> &nbsp; <img src="docs/img/gym.jpg" width="260" alt="Gym log"></p>

### 🔋 A battery for your body

Like your phone, your body charges and drains. Aurum shows a **body battery from 0 to 100**: it fills up while you sleep, drops with exercise and stress, and predicts how much you'll have left by evening.

### ❤️ Your health signs at a glance

See your resting heart rate, breathing, blood oxygen and more, each with **your normal range** shaded in. Tap any of them to see the last day, week or month.

If several signs change together for a few nights, which can happen when you're getting run-down, Aurum gives you a gentle heads-up.

<p align="center"><img src="docs/img/vitals.jpg" width="260" alt="Health signs screen"></p>

### 🎂 How old is your body?

Aurum estimates your **body's age** from things like your fitness, heart, sleep, activity and a few lifestyle questions. Then it shows **which habits are making you younger or older**, and whether you're ageing faster or slower than the calendar.

It changes slowly, week by week, so one good or bad day doesn't throw it off.

<p align="center"><img src="docs/img/bio-age.jpg" width="260" alt="Body age screen"></p>

### 📓 Find out what really works for you

- **Quick daily check-in:** how you feel and anything going on (travel, deadlines, feeling unwell).
- **Habits:** mark things like coffee, alcohol or meditation, and Aurum shows which ones actually affect *your* next morning.
- **Experiments:** trying something new, like magnesium before bed? Aurum compares your days before and after and tells you if it really made a difference.

<p align="center"><img src="docs/img/journal.jpg" width="260" alt="Journal screen"></p>

### 🐱 A little companion

<p align="center"><img src="docs/img/companions.jpg" width="340" alt="Companions"></p>

Pick a **cat, puppy or egg pet** that reacts to how you're doing: bouncy when you're full of energy, sleepy when you need rest. Give it a name and a colour.

### ✨ Make it yours

- Choose **Simple** (just the essentials) or **Detailed** (every chart) when you first open the app. You can switch any time.
- Move or hide any card.
- Light and dark mode.
- **Home-screen widgets** so you can check your day without opening the app.

<p align="center"><img src="docs/img/welcome.jpg" width="260" alt="Welcome screen"></p>

<p align="center"><img src="docs/img/widgets.jpg" width="720" alt="Home-screen widgets"></p>

---

## Aurum vs paid trackers

| | **Aurum** | Paid trackers |
|---|---|---|
| Cost | **Free** | Monthly subscription |
| Device | **The one you own** | You buy theirs |
| Recovery, sleep, strain | ✅ | ✅ |
| Body age | ✅ | Sometimes extra |
| Food and calorie tracking | ✅ | Usually a separate app |
| Account needed | **No** | Yes |
| Your data | **On your phone** | Their servers |

---

## How to install

1. On your Android phone, tap **[Download Aurum](https://github.com/sudhanshuafr/aurum/raw/main/downloads/Aurum-0.9.6i.apk)**.
2. Open the downloaded file. If your phone asks, allow it to install apps from your browser (this app isn't on the Play Store yet).
3. Follow the short welcome steps: pick a style, add a few details about you, and choose what you wear.
4. Wear your band as usual. Your scores become more personal over the first week or two.

**Updating:** from 0.8.5, the app tells you when a new version is out, shows what changed, and downloads and installs it for you (Android asks you to confirm). Your data stays. On older versions, download the new one from this page and install it over the old one.

<details>
<summary>For the careful: file check (SHA-256)</summary>

`fd08ca0d14f49bc4a204bd5a6de0e43cb4784f3ec4d7c0026df43bdf72f38fad`

</details>

---

## Questions

**Is it really free?**
Yes. No subscription, no ads, no account.

**Is my health data safe?**
Everything stays on your phone. Nothing is uploaded. You can export your data as a spreadsheet any time.

**Why are my scores "learning" at first?**
Aurum needs about a week or two to learn what's normal for you. After that, the scores are all about you.

**I have an Amazfit Helio Strap. Do I still need the Zepp app?**
Only once, to sign in and connect. Close the Zepp app before connecting so it doesn't hold on to the strap.

**I sign in to Zepp with Google. Does that work?**
Usually, yes. If Google says "this browser or app may not be secure", sign in with your Zepp email and password instead, or connect the strap manually in *You → Devices*.

**Is it a medical app?**
No. Aurum is a wellness app to help you understand your body. It doesn't diagnose anything. See a doctor about any health concern.

**Will there be an iPhone version?**
Not yet, but it's being explored.

---

## Help make Aurum better

- ⭐ **Star this page** to follow new versions.
- 🐞 **Found a problem?** Use *Feedback & bugs* in the app (in *You → Appearance*), or [report it here](../../issues/new/choose).
- 💡 **Have an idea?** [Suggest a feature](../../issues/new/choose).
- 📣 **Know someone with a fitness band?** Send them this page.

See what's changed in the [changelog](CHANGELOG.md).

---

<sub>**Disclaimer:** Aurum is a wellness app, not a medical device, and does not diagnose, treat or prevent any condition. Aurum is an independent project and is not affiliated with or endorsed by Amazfit, Zepp Health, Samsung, Google, Fitbit, Oura, Polar, Wahoo or any other brand mentioned; names are used only to say which devices it works with. This is beta software: use at your own risk. Food data: USDA FoodData Central (public domain) and ANSES-CIQUAL 2017 French food composition table (Licence Ouverte / Etalab). Launch video music: Sascha Ende, ende.app (CC BY 4.0).</sub>
