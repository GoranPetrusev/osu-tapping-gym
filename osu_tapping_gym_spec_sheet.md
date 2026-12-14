# osu! Tapping Gym — Behaviour Specification

*Draft v2 · 14 December 2026 · Working title “osu! Tapping Gym” (osu!TG)*

This document describes **what the application does**, not how it is built. Language, frameworks, visual layout and styling are deliberately left out; they belong in code and design work, not here. The product vision lives in `osu_tapping_gym_vision.md`; where the two disagree, the vision wins and this document should be fixed.

Tags:

- **[OPEN]** not yet decided; a proposed default is given so work can proceed
- **[VERIFY]** must be checked or measured before it is relied on

## 1. Purpose

osu!TG is a dedicated raw-tapping trainer for osu! players: an alternative to grinding rate-changed finger-control maps, in the same way Kovaak's or Aim Lab train aim for FPS games. The user picks a rhythm, a speed and a length, taps it, and gets precise feedback on timing and consistency. Every session is kept locally so progress over time is visible.

## 2. Scope

- **Platforms:** Windows 10/11 and Linux (both X11 and Wayland sessions), at feature parity. It is a native desktop application.
- **Local only:** no accounts, online leaderboards, network access or telemetry.
- **Out of scope:** macOS, mobile, online features, beatmap import, global (background) input capture.

## 3. Vocabulary

- **Beat division:** how many notes fall in one beat, as in the osu! editor (1/2, 1/3, 1/4, …).
- **BPM:** beats per minute. The note rate is BPM × division; for example 180 BPM at 1/4 is 12 notes per second.
- **Technique:** which finger(s) tap: *Singletap* with one chosen key, or *Alternate* with both keys.
- **Session:** one tapping run from start to results.
- **Hit offset:** the time between a tap and the note it is matched to, in ms; negative means early, positive means late.
- **UR (unstable rate):** 10 × the standard deviation of hit offsets, as in osu!.
- **Accuracy:** a percentage that weighs how close each tap was to its note (§6.3).

## 4. Main areas

1. **Train:** configure and play tapping sessions (§5–§7).
2. **Progress:** session history and charts (§8).
3. **Warmup:** a guided hand and wrist warm-up routine (§9).
4. **Settings:** keys, audio, offset and display options (§10).

## 5. Session setup

The user chooses:

| Option | Values |
| --- | --- |
| Beat division | 1/1, 1/2, 1/3, 1/4, 1/6, 1/8 **[OPEN: is this the right list?]** |
| BPM | 100–400 **[OPEN: whole numbers only, or decimals too?]** |
| Note count | Presets 50, 100, 200, 500, or a custom number **[OPEN: proposed custom range 10–5000]** |
| Technique | Singletap (Key 1), Singletap (Key 2), or Alternate |
| Audio | Metronome, a preset song, or a user-supplied song (§7) |
| Hitsounds | On or off |

- The last-used setup is remembered.
- At very high note rates (proposed: above 25 notes per second) the app warns but does not refuse.
- The user can start the same setup again directly from the results screen.

## 6. Gameplay

### 6.1 Flow

1. **Lead-in:** a short count-in (one bar of metronome clicks, or the song's intro) so the first note is never a surprise.
2. **Playing:** notes arrive at a fixed rhythm from the chosen BPM and division until the chosen note count has been played.
3. **Results:** shown once the last note's timing window has passed (§6.5).

- `Esc` aborts the session. Aborted sessions are not saved.
- If the window loses focus during a session, the session is aborted and the app says why. **[OPEN: abort, or pause with a count-in on resume?]**
- Key auto-repeat is ignored, so holding a key never produces extra taps.

### 6.2 What the player sees

- **Circle and approach circle** in the centre of the screen. Each note is shown as an approach circle that closes onto the hit circle exactly at the note's time, as in osu!.
- **Mouse:** not needed by default. **[OPEN: what does the mouse option do? Proposed: require the cursor to be over the circle for a tap to count, as in osu!.]**
- **Keypress timeline** across the top, in the style of Rewind's timeline: past presses are bars from key-down to key-up, upcoming notes appear ahead of a "now" marker, and each key has its own row.
- **UR bar** below the circle: a hit-error bar centred on 0 ms, with a tick per hit (early to the left, late to the right) and the live UR shown beside it.
- **Fatigue glow:** a red glow at the screen edges when the player is fatiguing (§6.4). Can be turned off.

### 6.3 Judging

- **Matching:** each tap is matched to the earliest note not yet judged, if the tap falls inside that note's widest timing window. A tap outside every window counts as an **extra tap**. A note whose window passes without a tap is a **miss**.
- **Timing windows and accuracy:** **[OPEN]** Proposed: use osu!'s windows with an adjustable OD setting (default OD 8):

  | Judgement | Window (± ms) |
  | --- | --- |
  | 300 | 80 − 6 × OD |
  | 100 | 140 − 8 × OD |
  | 50 | 200 − 10 × OD |

  Accuracy is then (300 × n₃₀₀ + 100 × n₁₀₀ + 50 × n₅₀) / (300 × total notes), as in osu!. These are the standard osu! values, written from memory. **[VERIFY]**
- **Wrong key:** in Singletap, a press of the other key counts as an extra tap. In Alternate, pressing the same key twice in a row is recorded as a **broken alternation** but still judged for timing. **[OPEN: should broken alternation also count against accuracy?]**
- **UR** uses the hit offsets of all matched taps.
- **Audio offset** (§10) is subtracted from every tap before judging.

### 6.4 Fatigue detection **[OPEN]**

Proposed rule: compare the rolling UR over the last 32 hits with the UR over the session's first 32 hits. The glow fades in once the rolling UR is more than 30 % worse, and grows stronger as the gap widens. The same signal is stored with the session so fatigue can be shown on the results screen.

### 6.5 Results screen

Shown after every completed session. It should feel more direct than osu!'s results screen. It contains:

- Accuracy and UR (the headline numbers)
- 300 / 100 / 50 / miss counts, extra taps and broken alternations
- Mean hit offset (whether the player was early or late on average)
- Setup recap: division, BPM, note count, technique, audio
- Per-key breakdown (Alternate): UR and mean offset for each key, and which key is less even
- A hit-offset graph across the session, so fading and speeding up are visible
- Actions: retry the same setup, change the setup, go to Progress

## 7. Audio

- **Metronome:** a click on every beat, plus a stronger click at the start of each bar.
- **Songs:** the user can supply their own audio file. Because a song has its own tempo, the user enters the song's BPM and the time of its first beat, and the session's BPM then comes from the song. **[OPEN: supported formats; proposed MP3, OGG, FLAC and WAV. Is automatic BPM detection wanted?]**
- **Preset songs:** a small built-in set, including a 1/3-flavoured track (for example psytrance) for triplet practice. **[OPEN: licensing, see §12.]**
- **Hitsounds:** optional, on every tap.
- **Volume:** master, music and effects sliders, in the style of osu!lazer.
- **Offset:** a global audio offset in ms, which the user can set by hand or measure with a calibration tap-along in Settings.
- If no audio device is available, the app keeps working silently and shows a notice.

## 8. Progress

### 8.1 History

- Every completed session is saved locally with its setup, results and per-tap data (press time, release time, key, matched note, offset).
- History is listed by date played, newest first. There are no per-setup leaderboards.
- The user can open any past session's results screen, and delete sessions.
- **[OPEN: export and import of history, for backup and moving between machines. Proposed: yes, one file.]**

### 8.2 Charts and stats

- **Main chart:** BPM over time, in the style of the playcount graph on the osu! website. **[OPEN: since sessions use different divisions, should the chart be filtered to one division, or convert everything to notes per second?]**
- **Selectable stats**, each with a precise definition still to agree **[OPEN]**. Proposals:
  - *UR:* median UR per day
  - *Consistency:* how much UR varies between sessions at the same setup
  - *Practice consistency:* days practised in the last 30 days
  - *Best BPM:* the highest BPM with accuracy above a threshold (proposed 90 %), per division
- **Most played, strongest and weakest BPMs:** per division, grouped into 10-BPM buckets. Strongest and weakest are ranked by median UR, among buckets with enough sessions (proposed at least 3).

### 8.3 Per-finger benchmark

Each tapping key is treated as a finger and benchmarked on its own, using Singletap sessions:

- **Timing consistency:** UR at a given BPM and division
- **Raw speed:** the fastest BPM it sustains for a set note count
- **Endurance:** how UR and accuracy hold up over longer note counts

The Progress area shows the two fingers side by side. No "potential streaming BPM" formula is planned.

**[OPEN: is "raw speed" measured from ordinary sessions (the highest BPM passed), or does it need a separate free-tapping speed test with no metronome, where the user taps N notes as fast as possible?]**

## 9. Warmup

- A guided hand, wrist and forearm routine based on the exercises in Tykato Fitness' *Hand Exercises for Gamers* video (Manuel). The exercises are reproduced as original motion graphics; no video, footage or artwork is copied.
- **Exercise list:** someone must watch the video and write down each exercise, its order and its length. **[OPEN: who, and when?]**
- **Screen:** the current exercise's animation, name and short instructions, a large countdown for the current exercise, the next exercise, and overall progress through the routine.
- **Controls:** pause/resume, skip, previous, restart, exit.
- **Lengths are fixed per exercise;** there is no scaling for stronger players.
- An optional tick each second and a short countdown between exercises.
- A short safety note: gentle movement only, stop if anything hurts, and this is not medical advice.
- The timer is based on elapsed time and does not drift, even if the app is briefly throttled.

## 10. Settings

- **Keys:** Key 1 and Key 2 are bound by physical key position (so changing keyboard layout doesn't move them), each with a finger label. When binding, the app asks for a second press to confirm the key really reaches the window; if it doesn't, it warns that the system or desktop may be intercepting it.
- **Audio:** device default, the volume sliders, hitsounds on/off, offset and calibration.
- **Gameplay:** OD (if adopted, §6.3), fatigue glow on/off, mouse option (§6.2).
- **Display:** UI scale.

## 11. Timing and accuracy requirements

Timing is the product; these rules beat every visual concern.

- Key presses and releases are timestamped as close as possible to the moment the system delivers them, **independently of the frame rate**. A slow or dropped frame must never change a tap's recorded time.
- Note times come from one clock that is shared with audio playback, so the metronome or song, the visuals and the judging always agree.
- Long sessions must not drift.
- Only focused-window input is used; no global hooks and no elevated privileges.
- **Hardware limits are acknowledged.** Keyboard polling rate and debounce add their own delay and jitter, which software cannot remove. The app should state this rather than claim more precision than it has.
- **Accuracy target [VERIFY]:** set after a timing spike on real Windows and Linux machines. The first milestone measures the input-to-timestamp error and the audio clock stability on both platforms before the rest is built.

## 12. Open questions

1. **Name.** "osu!" is ppy's trademark. Check osu!'s branding rules before publishing under a name that contains it. **[VERIFY]**
2. **Preset songs.** Tracks like *Freedom Dive* or *Entangle Night* are copyrighted and can't ship with the app without a licence. Options: commissioned or royalty-free tracks, or ship none and let users add their own.
3. Beat-division list, BPM precision and custom note-count range (§5).
4. Focus loss: abort or pause (§6.1).
5. Mouse option behaviour (§6.2).
6. Timing windows, accuracy formula and whether broken alternation is penalised (§6.3).
7. Fatigue rule (§6.4).
8. Song formats and BPM detection (§7).
9. Stat definitions and how BPMs from different divisions are compared on charts (§8.2).
10. Raw-speed measurement (§8.3).
11. Who records the warmup exercise list (§9).
12. Export and import of history (§8.1).
