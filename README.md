# FeedbackGuard — adaptive feedback suppressor (VST3 / AU / Standalone)

A live-sound feedback suppressor in the style of a Sabine FBX / dbx AFS: it watches the output
spectrum, spots howls as they form, and drops narrow notch filters on them. The audio path has
zero latency. Analysis runs as a side-chain, and audio only goes through the notch filters.

## Get it built by GitHub (nothing to install)

1. Create a free account at github.com, click **New repository**, name it `FeedbackGuard`, and create it.
2. On the new repo page, click **uploading an existing file**. Drag in everything *inside* this folder,
   including the hidden `.github` folder (on a Mac press Cmd+Shift+. in Finder to show it), then click **Commit changes**.
   If drag-and-drop skips `.github`, use GitHub Desktop or `git push` instead.
3. Open the **Actions** tab. The "Build FeedbackGuard" run starts on its own and takes about 10–20 minutes.
4. When it shows a green tick, open the run and download **FeedbackGuard-macOS** or **FeedbackGuard-Windows**
   from the *Artifacts* section at the bottom. (GitHub wraps the download in an extra zip, so unzip twice.)

To get a permanent download page, create a tag such as `v1.0.0` (Releases → Draft a new release → new tag).
The workflow then attaches both zips to that release.

**Installing on a Mac.** Copy `FeedbackGuard.vst3` to `~/Library/Audio/Plug-Ins/VST3/` and
`FeedbackGuard.component` to `~/Library/Audio/Plug-Ins/Components/`. The builds aren't notarised, so remove
the download block once in Terminal:
```bash
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/FeedbackGuard.vst3 ~/Library/Audio/Plug-Ins/Components/FeedbackGuard.component
```
**Installing on Windows.** Copy `FeedbackGuard.vst3` to `C:\Program Files\Common Files\VST3\`. If SmartScreen warns
about the standalone .exe, click *More info → Run anyway*.

Then rescan plugins in your host.

## Build it yourself

You need CMake 3.22+ and a C++17 compiler (Xcode on macOS, Visual Studio 2022 on Windows).
JUCE 8.0.9 is downloaded automatically.

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release          # add -G Xcode on macOS if you like
cmake --build build --config Release --target FeedbackGuard_All
```

Output: `build/FeedbackGuard_artefacts/Release/` → `VST3/FeedbackGuard.vst3`, `AU/FeedbackGuard.component`
(macOS) and `Standalone/`. Copy the .vst3 to `~/Library/Audio/Plug-Ins/VST3` (mac) or
`C:\Program Files\Common Files\VST3` (Windows).

Optional DSP self-test (no JUCE, runs a simulated howling room):
```bash
g++ -O2 -std=c++17 -ISource Tests/SimulatedRoomTest.cpp -o roomtest && ./roomtest
```

## Using it

Insert it **post-EQ on each monitor mix** (and on FOH if needed), one instance per mix.

**Ring-out (soundcheck)**
1. Set Mode to **Ring-Out**. Start with Sensitivity at about 50 and Max Depth at 12–15 dB.
2. Bring the mic/wedge gain up slowly until the system starts to ring. FeedbackGuard places **fixed** (orange) filters.
3. Go 3–6 dB past where you want to run, then back off.
4. Switch to **Live** for the show. The fixed filters stay and are saved with the session or snapshot.

**Live (show)**: new howls get **live** (cyan) filters, which release after *Live Release* seconds
if the howl doesn't return. A howl that returns at the same frequency is caught again within about 40 ms,
at its previous depth, and its filter is held 4–13× longer.

**Hold** freezes the current filters, with no new detections (use it for quiet acoustic moments or a sine-heavy synth patch).
**Clear Live** removes the live filters. **Clear All** removes everything.

| Control | What it does |
|---|---|
| Sensitivity | Higher = catches howls sooner and quieter, but is more likely to notch sustained pure tones |
| Max Depth | Deepest cut any single filter can reach (filters start at 6 dB and step down 3 dB per retrigger) |
| Filter Q | Notch width. 30 ≈ 1/20 octave. Below ~400 Hz the notch is widened automatically to match the analysis resolution |
| Live Release | How long a live filter waits before letting go |
| Max Filters | Size of the filter bank (1–16). Fixed filters are never replaced by live ones |
| Low / High Limit | Frequency range it's allowed to act on |

## How detection works

FFT of about 11 Hz resolution (4096 points at 44.1/48 kHz, 8192 points at 88.2/96 kHz), updated every ~21 ms. A spectral peak is treated as feedback only if it passes all of these:
- **PAPR**: it stands well above the average level of the spectrum
- **PNPR**: it's far louder than the bins next to it (a howl is a single narrow line)
- **PHPR**: it has no harmonics at 2× and 3× (music has them). This check is skipped close to clipping, where a real howl starts producing overtones
- **Persistence and growth**: it lasts about 100–300 ms (depending on sensitivity) and holds steady or grows, whereas a note decays

## Test results (simulated room, loop gain +2.4 dB at the resonance)

| Room resonance | No plugin | With plugin |
|---|---|---|
| 1.25 kHz | −5.7 dBFS (howl) | −31.5 dBFS (talker level) |
| 2.8 kHz | −5.1 | −31.6 |
| 6.3 kHz | −3.8 | −31.5 |
| 11 kHz | −3.8 | −31.5 |
| 2 kHz @ 96k, Ring-Out | −3.8 | −31.9 |
| 20 s of sustained saw chords, no feedback | — | 0 filters placed |

## Honest limitations
- A howl is audible for about 100–300 ms before it is caught. This is a safety net and does not replace good gain structure, EQ or mic/wedge placement. Expect about 3–6 dB of extra gain before feedback, not miracles.
- Very pure sustained tones (sine synths, a whistle, deliberate guitar feedback) can be mistaken for feedback. Lower the Sensitivity, or use Hold.
- Low-frequency feedback below about 150 Hz gets wider notches, because of the analysis resolution.
- **Waves SoundGrid / One-C:** SoundGrid servers only run Waves' own SoundGrid-compatible plugins, so this can't run *on* the One-C. Run it in a native host instead (a laptop with Reaper, Gig Performer or a similar plugin host, fed via your interface or Dante).
- Not yet tested on a real PA. Ring out at low levels first, and wear ear protection while you push for feedback.
