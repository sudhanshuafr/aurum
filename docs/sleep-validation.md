# How Aurum's sleep checks were tested

The band decides when you were asleep. Aurum double-checks that decision with your heart rate, steps, skin temperature and stress, so lying awake in bed (reading, a film) isn't counted as sleep.

## The heart-rate sleep/wake model

A small model, tested against lab sleep studies: 31 people wore a wrist heart-rate sensor through a night of polysomnography, the clinical gold standard for sleep (Walch et al., *Sleep* 2019; data on PhysioNet, ODC-By licence).

That gave 26,773 thirty-second stretches, each scored by sleep technicians; 9% of them were awake. Each person was scored by a model trained on the other 30, so nobody was judged by a model that had already seen their data.

| Approach | Sleep correctly called sleep | Awake correctly called awake |
|---|---|---|
| Calling everything sleep | 100% | 0% |
| Aurum's earlier heart-rate rule | 97% | 3% |
| **Aurum model (heart rate + steps)** | **93%** | **39%** |
| Apple Watch research model, with motion sensor (Walch 2019) | 93% | 60% |

The table covers single 30-second stretches. Over 20-minute stretches, the model tells lying awake in bed from sleeping with an AUC of 0.80. Together with the old rule, it now catches 43% of 20-minute stretches spent lying awake (up from 2%) and keeps 93% of real sleep.

**Limits, plainly:** lying still and awake in the dark is the hardest case for every wrist device. Independent studies find wearables catch only 29–52% of time awake. So the model is one vote among several signals, never the only judge, and you can always remove a nap with ✕.

## Recovery

- **HRV** is compared with your own normal in log units. It is read together with its 7-night average (Plews et al. 2012, 2013), so one odd night can't swing the score.
- **Scores move steadily, not wildly.** At the tightest baseline the app allows (the worst case for swings), automated tests check how far Recovery moves:

  | Change | Recovery moves |
  |---|---|
  | HRV 5% lower | 3 points |
  | HRV 10% lower | 6 points |
  | Resting heart rate +1 bpm | 3 points |
  | Sleep score 5 points lower | 2 points |
  | All three at once | 8 points |
  | A genuinely bad night (HRV −30%, resting HR +5, short sleep) | 40 points |

- **Sleep consistency** is based on the Sleep Regularity Index (Phillips et al. 2017): the chance you're in the same state, asleep or awake, at the same clock time on consecutive days. In UK Biobank, regularity predicted mortality more strongly than sleep length did (Windred et al. 2024). Most adults score 70–90 on the raw index, so Aurum stretches it: raw 100 shows as 100, 75 as 50, and 50 or below as 0. Without this, nearly everyone would sit near the top.

## Automatic workout detection

Checked against PAMAP2 (9 people wearing heart-rate and motion sensors through labelled activities). Heart rate as a share of
each person's range separates activities clearly: sitting and housework sit around 5–19 %, walking 35 %, cycling 45 %,
running 80 %, rope skipping and football 78–95 %. Aurum calls something a walk only with steady stepping and either a
purposeful pace (100+ steps a minute) or heart rate at least 20 % of your range, so housework counts as steps, not a
walk. Like Garmin and Fitbit, an activity needs about 10 minutes, a walk can include stops of up to 5 minutes, and when
the type is unclear it is called "Activity" (as WHOOP does) rather than guessed.
