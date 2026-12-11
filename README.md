<p align="center">
  <img src="docs/brand/loom-logo.png" alt="LOOM logo" width="140">
</p>

# LOOM

LOOM keeps AI running on a phone for long stretches without the phone overheating.

We built it on the iQOO 15 and are moving it to the iQOO 16 for the iQOO Builders Cup
(Open Innovation track).

## Why we built it

When an app runs AI on a phone, it usually runs the same model at the same settings the whole
time. After a few minutes the phone gets hot. Android then slows the whole phone down, and it
has no idea which part of the app matters. The app gets slow or stops working properly.

For most apps that is annoying. For a blind person using the phone to walk, it is dangerous.
A guide that lags or goes quiet near a staircase is worse than having no guide.

## The idea

Chip makers now split big chips into smaller pieces called chiplets, each doing one job.
We do the same in software.

LOOM splits an AI app into **virtual chiplets**. Each one does one job and has a few settings
it can run at, from best quality to lowest power. A small controller, the **Weaver**, checks
the phone once a second and changes one chiplet at a time so the app keeps doing its job
without crossing the heat limit.

Not every chiplet is equally important. Chiplets that keep the user safe get priority. The rest
give way first when the phone heats up.

## The chiplets

| Chiplet | What it does | Status |
|---|---|---|
| Camera | Sends frames. Can ask the camera itself to slow down to 15 or 10 frames per second | Working |
| Vision | Finds people, vehicles, animals and obstacles. Can switch between a bigger and smaller model without pausing | Working |
| Voice | Speaks one short warning at a time, nearest thing first, using the phone's offline voice | Working |
| Screen | Dims the screen. A blind user doesn't need it bright, and the screen uses a lot of power | Working |
| Ground | Warns about stairs, steps and curbs ahead | Planned for the prototype round |
| Motion | Uses the phone's motion sensors to tell if the user is walking or standing still | Planned for the prototype round |
| Think | Describes the scene out loud when the user asks, using an on-device model | Planned for the prototype round |

In the code: Camera is `CaptureChiplet` + `PreprocessChiplet`, Vision is `InferenceChiplet`,
Voice is `NarratorChiplet`, Screen is `DisplayChiplet`.

## How the Weaver decides

Every second it looks at:

- how many frames the app processed, and how many it could process
- how hot the phone is now, and Android's forecast for 10 seconds from now
- battery charge and battery current

Then it follows these rules:

- **Too hot for 2 seconds:** lower one thing, in this order: screen brightness, model size,
  camera frame rate, how often it speaks. Voice warnings are the last thing it touches.
- **Too slow for 3 seconds:** switch to the smaller model. It never lowers the frame rate to fix
  speed, because that only makes it slower.
- **Cool and comfortable for 10 seconds:** raise one thing back up, most important first.
- **After any change:** wait 5 seconds. If something it just raised has to be lowered again
  within 30 seconds, it stops raising that chiplet for a while (30 seconds, doubling up to 4 minutes).
- **Battery below 30% and not charging:** lower the goal from 15 to 10 frames per second.

It also never processes more frames than it needs (the goal plus 3), because extra frames only
add heat.

Every change is written down with the reason, so you can see why it did what it did.

When the model changes, the new one is loaded in the background while the old one keeps working,
and the switch happens between two frames. Detection doesn't pause.

## LOOM Sight

LOOM can be used under any AI app. The first app we built on it is LOOM Sight, a walking guide
for blind and low-vision people. We picked it because it is the hardest case: it has to run for
hours, outdoors, without internet, and it can't go silent.

The phone says things like: "Person on your left." "Car ahead, close."

The app has no internet permission. Nothing leaves the phone.

LOOM Sight is meant to help alongside a white cane, not to replace it.

## Results so far (iQOO 15)

Two 15-minute runs, phone unplugged, same room, same scene, no extra load.

| | Same app at full settings | LOOM in control |
|---|---|---|
| Battery draw (median) | 1,048 mA | 586 mA (44% less) |
| Heat, start → end | 0.61 → 0.98, rising the whole time | 0.84 → 0.85, flat |
| Android thermal warning | Reached MODERATE | Never above LIGHT |
| Speed | 18.7 → 12 fps (Android slowed the phone) | Steady 10 fps |
| Detection confidence (average) | 0.55 | 0.53 |

What this does and doesn't show:

- The two runs started at different heat. LOOM's run started already warm, so it went
  straight to its lowest settings and stayed there. We still need a run where both start
  cool. We will do that on the iQOO 16.
- LOOM held 10 fps, below its 15 fps goal, because the phone was too warm for more.
  It chose to stay cool rather than fast.
- The small model takes about 24 ms per frame on the GPU and 81 ms on the CPU, so LOOM
  never moves it to the CPU to save heat.
- Heat numbers are Android's own scale (around 1.0 is where it starts slowing the phone),
  not degrees Celsius.

## Plan for the prototype round (iQOO 16)

1. Move LOOM to the iQOO 16 and measure its heat and battery behaviour again.
2. Add the Ground chiplet (stairs, steps, curbs).
3. Add the Motion chiplet so LOOM works harder when the user is walking and saves power when they stop.
4. Add the Think chiplet for spoken scene descriptions, loaded only when asked.
5. Record a side-by-side test: LOOM against the same app at fixed settings, with heat and speed
   shown live on a laptop.

After that, we want to package LOOM as a library other Android apps can use.

## What isn't done yet

- Ground, Motion and Think don't exist yet. Everything marked "Working" above runs today.
- Our heat and battery numbers come from the iQOO 15. They will change on the iQOO 16.
- If the phone is already very hot, even LOOM's lowest settings can't hold the 0.80 limit forever.
  In that case LOOM runs as cool as it can and says so.
- We haven't tested with blind users yet. We want to before calling it ready.

---

## Running it

You need Android Studio and a phone running Android 11 or newer (LOOM needs Android's heat
forecast, which arrived in Android 11).

1. Open this folder in Android Studio and let Gradle sync.
2. The two detection models are already in `app/src/main/assets/`.
3. Plug in the phone with USB debugging on and press Run. Or, on Windows, run `build_loom.bat`
   to build and install a release APK.

The app starts in Adaptive mode with a goal of 15 frames per second and a heat limit of 0.80.
Long-press the screen to see the engineering view.

## Live dashboard on a laptop

Run `live_dashboard.bat` and open `http://localhost:8765`.

It shows speed, heat, battery, each chiplet's current setting, and every decision the Weaver
makes with its reason. Buttons on the page can add stress load or change the goal on the phone
over USB, so nobody has to touch the phone during a demo.

To test unplugged, run `wifi_connect.bat` once with the cable in, then unplug. The dashboard
switches to Wi-Fi. Only Android's debugging connection uses Wi-Fi; the app itself still has
no internet access.

`live_dashboard.bat --demo` plays back a recorded session. The page marks it as simulated.

## Comparing fixed vs adaptive

1. Put the phone on a stand, same scene, airplane mode, unplugged.
2. Run 15 minutes in **Fixed HIGH** mode. Let the phone cool down. Run 15 minutes in **Adaptive** mode.
3. Run `pull_logs.bat`, then:
   ```
   pip install pandas matplotlib
   python tools/compare_runs.py csv\files\loom_run_fixed_*.csv csv\files\loom_run_adaptive_*.csv
   ```
   Charts are saved to `charts/`.

## Settings per chiplet

| Chiplet | High | Balanced | Low |
|---|---|---|---|
| Vision | Bigger model (EfficientDet-Lite2) on GPU | Smaller model (Lite0) on GPU | Lite0 on CPU, only if the GPU fails |
| Camera | 30 fps | 15 fps | 10 fps |
| Voice | Every 3 s | Every 6 s | Paused (never used for heat) |
| Screen | Normal | 35% | 8% |

## The planning table (`quantum/`)

The Weaver reacts second by second. Separately, we worked out ahead of time which settings make
sense for each goal and heat level over the next 3 minutes. We set this up as an optimisation
problem and solved it with QAOA on a quantum simulator (Qiskit). There are only 54 combinations,
so we also checked every answer by trying all of them, and all 15 answers matched.

The result is `app/src/main/assets/loom_policy.json`. The Weaver uses it as a guide and won't
raise settings past it. Its normal rules still apply. More detail is in [`quantum/README.md`](quantum/README.md).

## Folder guide

| Folder | Contents |
|---|---|
| `app/` | The Android app (Kotlin) |
| `app/.../chiplets/` | One file per chiplet |
| `app/.../weaver/` | The Weaver and the planning table loader |
| `app/.../telemetry/` | Phone readings, per-frame CSV logs, live events |
| `quantum/` | Heat and battery model, planning table |
| `tools/` | Laptop dashboard and analysis scripts |
| `docs/` | Architecture diagram (uses the older chiplet names) and logo |

Per-frame logs are saved on the phone as CSV files. `pull_logs.bat` copies them to the laptop.
`crash_log.bat` saves the phone's crash log if the app crashes.

## Credits

CameraX, MediaPipe Tasks, EfficientDet-Lite models, Jetpack Compose, AndroidX and Kotlin
coroutines (Apache 2.0). Qiskit (Apache 2.0). pandas (BSD), matplotlib (Matplotlib License),
React (MIT).
