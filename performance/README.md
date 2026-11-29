# Performance

**Published 9 November 2026.** Last updated 29 November 2026 (0.1.9, build 7).

## 0.1.9 against 0.1.8, side by side

Both prod apps on the same phone (Android 16, Mali-G57, 60 Hz), signed in, the same walk five times each,
alternating rounds, with a 10 second wait after every app start so Android's own start-up work is not counted.
Each frame is timed from a system trace (Perfetto). Battery 27–29 °C, not charging. Middle of five runs, slowest
frame of all five.

| Screen | 0.1.8 frames late | 0.1.9 frames late | 0.1.8 slowest | 0.1.9 slowest |
|---|---:|---:|---:|---:|
| Home | 1.7% | 2.3% | 171 ms | 132 ms |
| Live workout | 2.8% | 0.3% | 135 ms | 63 ms |
| Workout | 0.1% | 2.4% | 61 ms | 100 ms |
| Profile | 0% | 0.6% | 68 ms | 62 ms |
| Calendar | 0.4% | 1.4% | 160 ms | 377 ms |
| Records | 1.2% | 0.5% | 104 ms | 425 ms |
| Exercise detail | 1.0% | 1.8% | 77 ms | 65 ms |
| Exercise library | 0% | 0.9% | 18 ms | 154 ms |
| History | 1.2% | 1.2% | 33 ms | 117 ms |
| Settings | 0.9% | 0.7% | 167 ms | 431 ms |
| Ranks | 2.0% | 0.8% | 118 ms | 94 ms |
| Start-up (cold, middle of ~45) | 1,480 ms | 1,547 ms | | |

"Frames late" is the share of frames that took longer than 16.7 ms, one frame at 60 Hz.

**What it says.** Every screen keeps under 3% of frames late on both builds, far inside our 22% limit. 0.1.9 is
clearly smoother in a live workout and on Ranks, and has a few more late frames on Workout, Calendar and the
library. The 300–430 ms frames on Calendar, Records and Settings happened once each in 40+ runs; they are being
traced. Start-up is about 70 ms slower, from the Winter look's fonts being ready to load.

**Next.** The new goal is under 1% of frames late on every screen and no frame over 33 ms. Work starts with the
Workout screen, where several text changes land in the same frame.

## 0.1.9: a fairer way to measure

**What changed in how we measure.** Earlier rounds drove the phone with a test tool (Maestro) that reads the
whole screen between every tap and swipe. That reading slows the phone itself, so every build looked 25–55%
janky, old and new alike. This round the test tool only opens each screen; the scrolling is done with plain
touch swipes, and each frame is timed from a system trace (Perfetto). The numbers below are far lower because
they now measure Teras, not the tool. They cannot be compared with the tables further down.

Same phone (Android 16, Mali-G57, 60 Hz), release test builds made from the same code as 0.1.9, battery
27–29 °C, not charging. The goal is every frame within 16.7 ms (one frame at 60 Hz).

| Screen (scrolled up and down 8–12 times) | Frames over 16.7 ms | 95% of frames under | Slowest frame |
|---|---:|---:|---:|
| Home | 0.2% | 10 ms | 17.2 ms |
| Profile | 0.4% | 8 ms | 20.9 ms ¹ |
| Calendar | 0.2% | 7.8 ms | 16.9 ms |
| Records | 0.1% | 6 ms | 17.0 ms |
| Exercise detail | 0% | 6.5 ms | 12.4 ms |
| Exercise library | 0.1% | 8.6 ms | 17.4 ms |
| Start-up (cold, 3 runs) | | | 1,093–1,130 ms |

¹ That frame landed while Android was freeing memory in the background, not while Teras was drawing.

**What 0.1.9 changes for speed and battery**
- The month sheet's day keys keep their place as you swipe months, so they are reused instead of rebuilt
  (its slowest frames dropped from 109 to 77 ms in the old test).
- The workout clock stops redrawing while the phone is locked or Teras is in the background. The time and the
  rest alarm still come from the real clock.
- Screens you are not looking at are frozen, so they do no work behind the one on screen.
- Light mode keeps soft shadows only on small keys, the gold key and the main card. A blurred shadow under
  every History card was tried and dropped: it doubled History's frame cost (1.1% of frames late, 95% under 14.5 ms).

**Not measured yet.** 0.1.8 was not re-measured with the new method, so this round has no before-and-after.
Next round: 0.1.8 and 0.1.9 side by side on the same phone, plus switching tabs, the wave, a live workout and
battery over 10 minutes locked.


## 0.7.0: stress tests

New this round: **stress walks** on six months of training (150 seeded workouts), each pushing one screen
hard. Same phone, release test builds. **b92** is before the fixes below; **b93** has the search fix. Janky is
Android's count (frames over 16 ms); each walk is one run, so treat small changes as noise.

| Walk | What it does | Measure | b92 | b93 | |
|---|---|---|---:|---:|---|
| Search | types "bench press" and "squat" three times, fast | Janky / p99 frame | 28.4% / 105 ms | 26.0% / 69 ms | ✅ worst frame −36 ms |
| Opening screens | library, two exercises, a routine | Janky / p99 frame | 11.3% / 77 ms | 10.0% / 57 ms | ✅ |
| The wave | flings the six-month wave | Janky / p99 frame | 7.4% / 200 ms | 3.5% / 42 ms | ✅ the 200 ms hitch is gone |
| Records | scrolls Profile's records | Janky / p90 frame | 5.2% / 36 ms | 5.0% / 23 ms | ✅ |
| Home feed | Show more to six months, then 160 flings | Janky / p90 frame | 3.4% / 36 ms | not rerun | ✅ smooth with 186 cards |
| Start-up | cold start, 5 runs | Time | 1,247–1,312 ms | 1,076–1,148 ms | ✅ |

**What changed.** Typing in search used to rebuild every row on screen for every letter (about 90 ms each);
the list now follows once typing pauses, and the body and muscle chips above it no longer redraw at all while
typing (in 0.7.0, b94). The Home feed shows 20 workouts at a time and keeps one pool of recycled cards, so
Show more adds cards without rebuilding the ones on screen.

**A lesson in measuring.** The same b93 first measured 33–48% janky on every screen, including ones whose code
had not changed. The phone was at 17% battery and slowing its own GPU (10–12 ms a frame instead of 7). All
figures above were taken at 40% or more.

**Still to do.** The keyboard itself costs up to 116 ms on a fast key press, and opening an exercise still
spends 40–60 ms building the screen during the slide. The big workout (50 sets) is measured next.

How smooth Teras runs, build by build. Each new build is compared with the last public one. The latest release is **0.6.0 (build 82)**; it is compared with **0.5.0 (build 67)** below.

**How it is measured.** On a real phone (Android 16, Mali-G57 GPU, 60 Hz screen), with release builds only. A script taps and scrolls the same way every time, and Android counts every frame it draws. Each figure is the median of 3 runs.

- **Frame time (ms):** how long a frame took to draw. **p50** is the typical frame. **p90** and **p99** are the slow ones: 90% and 99% of frames came in under that time. Lower is better.
- **Missed frames %:** the frames that really reached the screen late. This is the fairest measure of stutter you can see. Lower is better.
- **Janky %:** Android's older count, which includes every frame over 16 ms even when it still arrived on time, so it reads much higher (30–40% on this phone). It swings by several points from one run to the next.
- **Target:** p90 at most 14 ms, p99 at most 16.7 ms (one frame at 60 Hz), and janky at most 2%. No build meets it yet. These numbers show how far each build is from the target.

## 0.6.0 against 0.5.0

Measured on 9 November 2026 on the same phone, at 23–29 °C. **b79** is 0.5.0's code rebuilt; **b81** is 0.6.0's code (the release, build 82, adds only crash reports and usage counts).

New this round is **the walk** (`walk.csv`): one pass through most of the app. It goes Home, Profile, Home, Workout, then the exercise library: tap two muscles, scroll the list down and up, open an exercise and its share card. Back on Home it opens and closes the training wave, then starts an empty workout and discards it with the red key.

It also adds **missed frames**: the frames that really reached the screen late. Android's older "janky" count includes every frame over 16 ms, even those that still arrived on time, so it reads 30–40% on this phone while the missed frames are 2–6%.

| Test | Measure | 0.5.0 code (b79) | 0.6.0 code (b81) | |
|---|---|---:|---:|---|
| The walk | Missed frames | 5.79% | 5.90% | ✅ same, within run-to-run noise |
| The walk | p99 frame | 77 ms | 81 ms | ✅ same range (77–85 ms both) |
| Home scroll | p90 / p99 frame | 36 / 44 ms | 36–42 / 42–44 ms | ✅ |
| Chart switch | Missed frames | 3.2–3.7% | 3.5–4.0% | ✅ |
| Start-up | Cold start | 1,200 ms | 1,182 ms | ✅ 18 ms sooner |
| App size | APK | 76.45 MB | 77.39 MB | ✅ +0.94 MB (the Detailed body figures) |
| Memory | Graphics, Home settled | 39.4 MB | 40.4 MB | ✅ no growth |

**Result:** 0.6.0 is as smooth as 0.5.0 while adding the Body model, Simple look, the sync label and the coffee key, and it starts a little sooner.

**About memory.** The graphics reading lands near 15 MB or near 40 MB depending on the state of Android's GPU cache, not on the build: 0.5.0's code read 39 MB in one run and 15 MB in another. About 11 MB of it is marked purgeable, which Android frees when memory is needed. Compare builds within the same state only.

**What was tried and taken out.** Turning the wallpaper off saved about 0.7 ms a frame (b76). Turning soft shadows off changed nothing in Dark, which has none (b77). Caching Home's muscle map and wave as GPU textures saved nothing (b78). The cost is the phone drawing a busy screen each frame, not any one effect.

**Database.** On three heavy years of training (627 workouts, 15,048 sets), timed on a computer: Profile's records 37 → 14 ms, the library's Recent list 21 → 1 ms, and history and the running-workout check no longer read every workout. Expect a phone to be several times slower, so these were visible pauses before.

## Earlier: 0.5.0 against test build b75 (fair test)

Measured on 9 November 2026, back to back on the same phone at 28–30 °C. To compare like with like, both versions were rebuilt and measured together:

- **b74** is 0.5.0's code.
- **b75** is the latest test code: the body model setting and the coffee key, with the default body, Male · Polygon.

| Test | Measure | 0.5.0 code (b74) | Latest (b75) | Change | Allowed | |
|---|---|---:|---:|---:|---:|---|
| Home scroll | p90 frame | 36 ms | 36 ms | 0 | +1 ms | ✅ |
| Home scroll | p99 frame | 44 ms | 44 ms | 0 | | ✅ |
| Chart switch | p90 frame | 34 ms | 32 ms | −2 ms | | ✅ |
| Chart switch | Janky | 18.55% | 15.15% | −3.4 pts | | ✅ |
| Start-up | Cold start | 1,249 ms | 1,254 ms | +5 ms | +30 ms | ✅ |
| App size | APK | 76.45 MB | 77.38 MB | +0.92 MB | +1 MB | ✅ |
| Memory | Total, Home settled | not measured * | 207.2 MB | see 0.6.0 | +0 MB (Polygon) | ✅ |

**Result:** with the default Polygon body, the new features cost no smoothness. Slow frames are the same or faster on both screens, cold start is 5 ms slower, and the app is 0.92 MB bigger. All of these are within their allowances. Memory is still to be compared (* b74's only reading was taken before Home had settled, and b74 can no longer be installed over b75; 0.5.0's code will be rebuilt under a higher build number and measured).

## Home scroll

Six scrolls down and up past the muscle map.

```mermaid
xychart-beta
  title "Home scroll, fair test: frame time (ms, lower is better)"
  x-axis ["p50", "p90", "p99"]
  y-axis "ms" 0 --> 60
  bar [19, 36, 44]
  bar [20, 36, 44]
```

First bar of each pair: 0.5.0's code (b74). Second: the latest (b75).

| Build | Measured | Janky % | p50 | p90 | p99 | Frames | Note |
|---|---|---:|---:|---:|---:|---:|---|
| b74 (0.5.0 code) | 9 Nov 2026 | (41.38) | 19 | 36 | 44 | 576 | Cool phone. The app left the screen mid-run, so its janky % is left out |
| b75 (latest, Polygon) | 9 Nov 2026 | 38.54 | 20 | 36 | 44 | 936 | Cool phone |
| b67 (0.5.0) | 9 Nov 2026 | 35.94 | 21 | 36 | 44 | 803 | First measurement |
| b70 (Polygon), run 1 | 9 Nov 2026 | 38.51 | 21 | 36 | 48 | 940 | Warm phone |
| b70 (Polygon), run 2 | 9 Nov 2026 | 32.48 | 20 | 36 | 46 | 939 | Warm phone |

Data: [home-scroll.csv](home-scroll.csv)

## Profile chart switch

Thirty taps between Duration, Volume and Reps on the Profile chart. Only the switches are counted.

```mermaid
xychart-beta
  title "Profile chart switch: janky frames (%, lower is better)"
  x-axis ["b60", "b63", "b74 (0.5.0 code)", "b75 (latest)"]
  y-axis "janky %" 0 --> 25
  bar [17.3, 17.85, 18.55, 15.15]
```

```mermaid
xychart-beta
  title "Profile chart switch: slow frames, p90 (ms, lower is better)"
  x-axis ["b60", "b63", "b74 (0.5.0 code)", "b75 (latest)"]
  y-axis "ms" 0 --> 40
  bar [32, 34, 34, 32]
  line [14, 14, 14, 14]
```

The line is the 14 ms target.

| Build | Measured | Janky % | p50 | p90 | p99 | Frames | Note |
|---|---|---:|---:|---:|---:|---:|---|
| b60 | 8 Nov 2026 | 17.3 | 22 | 32 | 38 | 1,006 | |
| b63 | 8 Nov 2026 | 17.85 | 22 | 34 | 38 | 997 | |
| b67 (0.5.0) | 9 Nov 2026 | 10.77 | 20 | 24 | 38 | 986 | A lucky run, see below |
| b70 (Polygon) | 9 Nov 2026 | 19.92 | 21 | 34 | 40 | 999 | Warm phone |
| b74 (0.5.0 code) | 9 Nov 2026 | 18.55 | 19 | 34 | 38 | 985 | Cool phone |
| b75 (latest, Polygon) | 9 Nov 2026 | 15.15 | 20 | 32 | 38 | 988 | Cool phone |

**A correction.** This page first showed 0.5.0 (b67) with 10.77% janky frames and a 24 ms p90 on the chart switch, and said 0.5.0 had cut janky frames by about 40%. That was a lucky run. The same code measured again on a cool phone (b74) gives 18.55% and 34 ms, about the same as b60 and b63. The latest build (b75) is a little better than that: 15.15% and 32 ms.

Data: [profile-switch.csv](profile-switch.csv)

## Start-up, memory and size

| Measure | 0.5.0 code (b74) | Latest (b75) | Change | Allowed change |
|---|---:|---:|---:|---:|
| Cold start | 1,249 ms | 1,254 ms | +5 ms | +30 ms |
| Memory once Home settles (total PSS) | not measured * | 207.2 MB | to come | +8 MB (Detailed), +0 (Polygon) |
| Graphics memory | not measured * | 15.3 MB | to come | |
| APK | 76,453,848 B | 77,377,213 B | +923,365 B | +1 MB |

Measured on 9 November 2026. Cold start is the median of 5 runs:
- b74: 1,269, 1,247, 1,246, 1,256 and 1,249 ms.
- b75: 1,254, 1,274, 1,273, 1,212 and 1,248 ms.

\* b74's only memory reading was taken before Home had settled (graphics read 39.6 MB, against about 15 MB once settled), so it is not used.

**Earlier readings.** These are not used for the comparison.
- b67 (0.5.0): 203.1 MB total, 15.1 MB graphics, 1,266 ms cold start.
- b70 (warm phone): 209.2 MB, 16.0 MB and 1,347 ms. Memory also moves with how much the phone has swapped out: 109 MB for b70 against 45 MB for b67.

Data: [baseline.csv](baseline.csv)

## Polygon or Detailed body

Settings → Body model picks the figure drawn on the muscle maps. Detailed draws a shaded anatomy picture instead of flat shapes, so it was measured on its own. The test used b75, Male, on a cool phone (28.8 → 28.7 °C), on 9 November 2026.

<p align="center">
  <img src="img/body-sheet-detailed.png" width="270" alt="Settings, Body model: Male or Female, Polygon or Detailed, with Male Detailed chosen">
  <img src="img/body-home-detailed.png" width="270" alt="Home with the Detailed body under Muscles this week">
</p>

| Measure | Polygon | Detailed | Change | Allowed | |
|---|---:|---:|---:|---:|---|
| Home scroll p90 / p99 | 36 / 44 ms | 36 / 44 ms | 0 | +1 ms | ✅ |
| Home scroll janky | 38.54% | 42.35% | +3.8 pts | | within the usual run-to-run swing |
| Chart switch p90 | 32 ms | 32 ms | 0 | | ✅ |
| Chart switch janky | 15.15% | 14.69% | −0.5 pts | | ✅ |
| Cold start | 1,254 ms | 1,253 ms | −1 ms | +30 ms | ✅ |
| Memory (total PSS) | 207.2 MB | 207.5 MB | +0.3 MB | +8 MB | ✅ |
| Graphics memory | 15.3 MB | 15.3 MB | 0 | | ✅ |

**Result:** Detailed costs about the same as Polygon. Cold start for Detailed is the median of 1,253, 1,251, 1,229, 1,268 and 1,282 ms.

## Where the slow frames come from

Two test copies of b75, each with one thing taken out, measured in Dark on a cool phone on 9 November 2026. They are test builds only, not releases.

| Build | What was taken out | Home p90 / p99 | Chart switch p90 | Cold start |
|---|---|---:|---:|---:|
| b75 (Polygon) | nothing | 36 / 44 ms | 32 ms | 1,254 ms |
| b76 | the songket wallpaper | 36 / 42 ms | 32 ms | 1,209 ms |
| b77 | the soft shadows | 36 / 44 ms | 34 ms | 1,223 ms |

**Finding:** neither the wallpaper nor the soft shadows explains the slow frames in Dark.
- Dark draws no blurred shadows at all, and the wallpaper costs only about 0.7 ms of graphics time a frame.
- The time goes on two things: preparing the drawing for each frame (about 8 ms) and the graphics chip drawing it (about 10.6 ms).
- So the next fixes cut how much each frame has to draw.

Janky % for these runs is in the CSV files. b76's memory reading is not usable (Home had not settled). b77 read 201.7 MB total and 16.1 MB graphics.

## Since then

- b78 tried keeping Home's muscle map and training wave ready on the graphics chip; it saved nothing and was taken out (see the 0.6.0 section).
- Memory for 0.5.0's code was measured on b79, the same code rebuilt; it is in the 0.6.0 section.
- 0.6.0 (build 82) shipped with Simple look, the Body model, the sync label and the coffee key.

Earlier runs on b56 to b63 used a different walk (it also opened Profile) or ran with Reduce Motion on, so they are left out of these comparisons.
