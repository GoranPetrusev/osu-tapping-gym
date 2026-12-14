# STREAM — Product & Engineering Specification

*Draft v1.1 · 4 December 2026 · Consolidates the Platform & Architecture Requirements and §16 Hand Warmup, with revisions.*

## 0. How to read this document

Tags used throughout:

- **\[REQ\]** hard requirement
- **\[DEC\]** a decision made in this draft; overrule freely
- **\[ASM\]** an assumption about something the source documents never defined; please confirm
- **\[VERIFY\]** must be checked against current documentation or measured on real hardware before it is relied on
- **\[RISK\]** a known hazard, with a stated mitigation

### 0.1 What changed from the source documents

1. **The product is now defined.** The sources specified platform behaviour but never said what STREAM measures, stores or shows. Sections 1, 4, 6 and 7 fix that.
2. **Sharp fractional scaling is reframed as best effort.** On Linux, Tauri 2 renders through GTK3 and WebKitGTK, which cannot scale fractionally the way a native Wayland toolkit can. The spec designs around that (§8.4).
3. **Timing uses `event.timeStamp`**, not `performance.now()` sampled inside the handler. Accuracy targets come from a measured spike, and a Timing Lab ships in the app (§4.3, §11).
4. **One master clock.** Metronome and warmup reconcile the audio clock and the monotonic clock continuously instead of trusting either alone (§5.3).
5. **Live visuals are drawn on canvas, not Recharts.** Recharts is reserved for the Log (§2.10, §7).
6. **Data has a schema, migrations, and export/import** (§6).
7. **Packaging has one canonical path per platform** (§9).
8. **Warmup: the reference video could not be reviewed.** Only its title and description were retrievable. The routine therefore ships as data with a verification gate (§10).
9. **A concrete visual identity, Iron & Chalk,** replaces “dark slate, minimal” (§2).

### 0.2 Assumptions to confirm

| ID | Assumption |
| --- | --- |
| A1 | The tapping modes are rhythms: **1/2 (SINGLETAP), 1/4 (STREAM) and 1/3 (SINGLETAP)**, with Warmup as the fourth mode. Each tapping mode offers three set types: Burst, Drill and Endurance (§1.4). |
| A2 | Input is keyboard only in v1: two bound keys (Key 1, Key 2), each mapped to a named finger. |
| A3 | BPM uses the mode’s subdivision: 2 taps per beat in 1/2, 4 in 1/4, 3 in 1/3 (§4.8). |
| A4 | Dark theme only in v1. |
| A5 | No network access, accounts, telemetry or auto-update in v1. |
| A6 | Windows 10/11 is supported at feature parity. macOS is out of scope. |
| A7 | The bundle identifier is a placeholder (§8.1). |
| A8 | Singletap modes train one finger per set; STREAM alternates both. Default finger labels are LEFT INDEX and RIGHT INDEX and are editable. |

### 0.3 Revision 2 (4 December 2026)

1. **Modes are rhythms.** SINGLETAP 1/2, STREAM 1/4 and SINGLETAP 1/3 replace the earlier Burst, Drill and Endurance modes, which become **set types** inside every mode (§1.4).
2. **Fingers are first-class.** Every tap belongs to a finger. The app keeps separate stats per finger and says which one is slower (§4.9, §7.6). “Stats” here are measurements, not points.
3. **Pattern Lab (new).** Custom key patterns such as `asa asa asa` (triplets) and `as as as as` (doubles), played against a click track (§3.10, §4.10).
4. **Rhythm View (new).** A note highway, a press-and-release key timeline, a live keystroke feed and a hit-error bar with live UR, in the spirit of the osu! hit-error bar and Rewind’s replay timeline as you described them (§2.13, §3.9). \[VERIFY against Rewind’s actual views\]
5. **Press and release are recorded,** not just presses (§4.7).

## 1. Product definition

### 1.1 Purpose

STREAM is a training instrument for tap-based rhythm skill: single-tap and alternate-tap streaming, as used in osu!. It measures taps precisely, reports them honestly, and keeps a log of every set so the user can see what training actually did.

### 1.2 Principles

1. **Instrument first.** Measurement accuracy outranks every visual or audio flourish.
2. **The grind is the feature.** Minimal friction between sets: keyboard-only flow, auto re-arm, no confirmation dialogs mid-block.
3. **Honest numbers.** Breaks, chatter and fade are shown, never smoothed away.
4. **No gamification \[REQ\].** No XP, levels, streaks, achievements, badges, daily goals, reminders, confetti or leaderboards. The reward is the quality of the feedback and the log.
5. **Local-first.** Nothing leaves the machine.
6. **Good citizen on tiling Wayland.** Respect the user’s compositor and configuration.

### 1.3 Non-goals (v1)

Mouse or tablet tapping, global input capture, sync, accounts, beatmap import, mobile, macOS, in-app updates.

### 1.4 Modes and set types \[ASM\]

A **mode** is a rhythm. All tapping modes share one engine, one set of set types and one report; they differ in subdivision (taps per beat), finger rules and default BPM ranges. Navigation order is 1/2, 1/4, 1/3, then Warmup.

| Mode | Label | Taps per beat (s) | Fingers | Example |
| --- | --- | --- | --- | --- |
| 1/2 | SINGLETAP 1/2 | 2 | One finger per set (Key 1 or Key 2) | 240 BPM = 8 taps per second |
| 1/4 | STREAM 1/4 | 4 | Two fingers alternating | 180 BPM = 12 taps per second |
| 1/3 | SINGLETAP 1/3 | 3 | One finger per set (Key 1 or Key 2) | 200 BPM = 10 taps per second |
| Warmup | WARMUP | none | none | About 5 minutes, guided |

**Set types** (every tapping mode offers all three):

| Set type | Purpose | Guide | Typical length | Headline result |
| --- | --- | --- | --- | --- |
| Burst | Maximum speed | None (metronome optional) | 5–60 s | BPM average and peak, UR (eq.) |
| Drill | Tap on the grid at a target BPM | Click track and Note Highway | 15–120 s | Bias, UR, share within window |
| Endurance | Hold a target speed as long as possible | Optional | 1–10 min | Time in band, fade |

**Finger rule.** SINGLETAP sets are attributed to the one finger used; the user picks KEY 1, KEY 2 or AUTO (the first valid key) before arming. If the other key appears in more than 2 % of taps, the set is flagged MIXED and left out of per-finger trends. STREAM sets are attributed to both fingers, which alternate strictly. A Block can rotate fingers across sets (§4.9).

### 1.5 Vocabulary

- **Mode:** a rhythm to train: 1/2, 1/4 or 1/3 (or Warmup).
- **Set type:** Burst, Drill or Endurance within a mode.
- **Set:** one timed tapping attempt.
- **Block:** a planned sequence of sets with rests, for example 5 × 30 s with 45 s rest. It may rotate fingers.
- **Session:** all sets from one sitting; closed after 60 minutes idle or on app exit \[DEC\].
- **Rig:** a named equipment profile (keyboard, switches, keys, notes) attached to sets so results can be compared across setups. It also holds the finger labels for Key 1 and Key 2.
- **Finger:** a bound key with an editable label (default LEFT INDEX and RIGHT INDEX). Stats are kept per finger.
- **Pattern:** a custom key sequence played on a click track in Pattern Lab, such as `asa asa asa`.
- **Hit offset:** a tap’s timing error against its expected note, in ms; negative is early, positive is late.

## 2. Visual identity: Iron & Chalk

### 2.1 Concept

Claude-site calm (generous space, quiet type, no ornament) pushed toward a gym floor: slate steel, chalk white, one hot signal colour, heavy condensed numerals, hard edges. Everything looks stamped, measured or loaded. The app should feel like a piece of equipment, not a dashboard.

### 2.2 Rules \[REQ\]

1. **One accent.** Ember marks only what is live: the active key, the running timer, the newest tape bar, the current plate.
2. **No gradients, glows, blur, drop shadows or translucency.** Depth comes from 1px lines and flat surface steps.
3. **Corners are 0–2px.**
4. **Numbers are the heroes:** oversized, condensed, tabular.
5. **Labels are small, uppercase and tracked.**
6. **Motion is short and hard-stopped.** Nothing bounces or floats.

### 2.3 Colour tokens (dark)

| Token | Value | Use |
| --- | --- | --- |
| `--bg` | `#0B0E12` | App background (“slab”) |
| `--surface-1` | `#11151B` | Panels |
| `--surface-2` | `#161B22` | Inputs, raised rows |
| `--surface-3` | `#1D232C` | Hover, selected |
| `--line` | `#262D37` | 1px borders |
| `--line-strong` | `#36404D` | Active panel border |
| `--chalk` | `#E9EDF1` | Primary text |
| `--chalk-dim` | `#A3AEBA` | Secondary text |
| `--chalk-faint` | `#77838F` | Tertiary labels (about 5:1 on `--bg`) |
| `--ember` | `#FF5A1F` | The accent |
| `--ember-hot` | `#FF7A45` | Hover and pressed on accent |
| `--ember-wash` | `#2B1912` | Solid fill behind ember text or active rows |
| `--ok` | `#7BD88F` | Valid and in-band status only |
| `--warn` | `#F2C14E` | Flagged or suspect status only |
| `--danger` | `#F0565B` | Void and error status only |

Define as CSS variables in Tailwind v4 `@theme`. Run an automated contrast check (text at least 4.5:1, large text and UI edges at least 3:1) in CI. \[VERIFY\]

### 2.4 Typography

- **Display and numerals:** Big Shoulders Display, weights 700–900, uppercase.
- **UI text:** Geist Sans.
- **Data:** Geist Mono with tabular figures (`font-variant-numeric: tabular-nums`).
- Self-hosted WOFF2 subsets, `font-display: swap`, full system fallback stacks, no network fonts. \[VERIFY licences and subsetting\]
- Fluid scale with `clamp()` in `rem`. Hero numeral: `clamp(5rem, 18vmin, 14rem)`.
- **UI scale 75–150 %** is applied through the root font size, so the entire rem-based interface scales together. This doubles as the Linux fractional-scaling workaround (§8.4).

### 2.5 Lines and marks

- 1px borders (`--line`); the active panel uses `--line-strong`.
- **Registration marks:** 8px L-shaped corner ticks on primary panels, drawn with pseudo-elements, no images.
- Hairline dashed dividers; table rows separated by 1px lines.
- Focus: 2px ember outline with 2px offset, never removed.

### 2.6 Layout and scaling \[REQ\]

- `rem`, `em`, `%`, `vmin` and `clamp()` only; no pixel dimensions in the interface layer. Window sizes in Tauri config are the only exception.
- Flexbox and Grid. Panels use container queries; page-level breakpoints at 40, 64 and 90 rem.
- Left rail of 4.5 rem with icon and label; collapses to a top strip below 40 rem.
- No minimum resolution is required. Below 36 rem of width, secondary panels stack under the stage.
- Charts and canvases resize through `ResizeObserver`.
- Canvases re-allocate their backing store on size changes and on `devicePixelRatio` changes (monitor moves, scale changes). Backing size equals CSS size × `devicePixelRatio`, rounded. **This is the one place DPR is used.** DOM and SVG never multiply by it.

### 2.7 Motion

| Event | Duration | Property |
| --- | --- | --- |
| Key-strike flash | 60 ms | opacity |
| State change | 120 ms | opacity, transform |
| Screen change | 200 ms | opacity, transform |

Easing is `cubic-bezier(0.2, 0, 0, 1)`. Only `transform` and `opacity` animate. With reduced motion (OS setting or in-app override), all non-essential motion is removed: state changes cut instantly, bracket pulses stop, tape replay becomes scrub-only.

### 2.8 Sound identity

All sounds are synthesised once at startup with `OfflineAudioContext` and cached as `AudioBuffer`s. No audio asset files.

| Sound | Recipe | Used for |
| --- | --- | --- |
| Click | 1.2 kHz sine blip, 12 ms, plus a 2 ms noise transient, high-passed at 400 Hz | Metronome |
| Tick | 900 Hz sine, 8 ms, about 14 dB below Click | Warmup seconds |
| Count | Three pips (700, 700, 1000 Hz), 40 ms each | 3-2-1 countdowns |
| Thud | 55 Hz sine, 140 ms exponential decay, plus a 10 ms noise burst | Set stamp |

Defaults \[DEC\]: master volume 40 %, Thud on at low level, ticks on at 25 %. Each has an independent toggle.

### 2.9 Voice

Terse, imperative, gym-floor: ARM, WORK, REST, LOG. Examples: `SET 3/5 · REST 0:45`, `KEY NOT RECEIVED · CHECK WINDOW FOCUS`, `SET VOID · FOCUS LOST`. No exclamation marks, emoji or praise. The numbers carry the reward.

### 2.10 Signature elements

- **The Tape.** A horizontal bar tape of the most recent taps. Bar height is the interval’s deviation from the rolling median (or from the target period in Drill and Endurance), drawn up or down from a centre line. In-band bars are chalk; out-of-band bars are ember; the newest bar is always ember. Rendered on a DPR-aware canvas from a ring buffer of the last 2,000 taps, redrawn in `requestAnimationFrame`, with zero per-tap allocation. After the set, the full tape is shown scrubbable with quartile dividers, and can replay at 1×, 2× or 4×.
- **Strike Zone.** The central framed area showing the bound key caps. Each tap flashes the matching cap’s outline and fill for 60 ms. In Drill, a row of beat pips tracks the metronome grid.
- **The Stamp.** At set end the results lock in as a hard two-step opacity cut with a one-pixel settle, accompanied by the Thud. The BPM figure is set in Display type.
- **Plate Rail.** A row of rectangular cells, one per set or exercise: complete = filled chalk outline, current = ember outline, upcoming = empty, rest = hatched with a 1px diagonal pattern. Used in the Block runner and the Warmup.

### 2.11 Components

shadcn/ui primitives re-themed entirely from tokens: square Buttons with uppercase labels (ember for primary only), Tabs, Sheet (drawer), Slider, Switch, Select, Tooltip, Toggle. Override shadcn’s default radius and shadows to zero. Lucide icons at 1.5 stroke, sized in `rem`.

### 2.12 Accessibility \[REQ\]

- Contrast as in §2.3; interactive targets at least 2.5 rem.
- Every function is keyboard operable; visible focus.
- Live regions announce state changes and timer milestones at 10-second granularity, never per tick.
- Meaning is never carried by colour alone (bars also differ in position; statuses carry text).
- Charts expose a text summary for screen readers.

### 2.13 Rhythm View elements

Used by Drill and Endurance sets, Pattern Lab and every report. All are drawn on DPR-aware canvases from preallocated buffers, redrawn in `requestAnimationFrame`, with no per-tap allocation.

- **Note Highway.** Two horizontal lanes, Key 1 above Key 2. Notes scroll right to left toward a strike line placed at 25 % of the width, so upcoming notes are visible. Notes are flat rectangles of fixed width in `rem`; Key 1 notes are filled chalk and Key 2 notes are outlined, so lanes differ by shape as well as position. The next note is outlined in ember. Matched notes lock at the line with a tick; missed notes turn hatched. Look-ahead is 2 s by default (1–4 s); at high BPM the speed auto-adjusts so adjacent notes stay at least 1.2 rem apart.
- **Approach View (alternative).** Two circles, one per key, each with a ring that shrinks onto it at the exact note time, in the manner of osu!. It reads the same note schedule as the highway and is chosen in Settings.
- **Key Timeline.** A single strip with a fixed centre cursor marking now. Presses already made travel left of the cursor as bright bars from key-down to key-up, so hold length is visible. Expected presses still to come sit right of the cursor, drawn dim with thin ticks at each note’s press and release time. Each key has its own row and colour. Both keys down at once is outlined in ember. In the Strip layout (the default for Drill, Endurance and Pattern Lab \[DEC\]) this timeline stands in for the Note Highway; the Split layout keeps the highway above it with the strike lines aligned. It shows 4 s either side of the cursor. Modelled on a cropped Rewind screenshot. \[VERIFY what each colour in that crop means\]
- **Keystroke Feed.** Monospace rows, newest on top, 12 rows: key, interval since the previous tap, offset against the expected note, and hold time once released. For example `KEY 1  ↓  83.1 ms  +3.2  hold 41`.
- **Hit Error Bar.** A horizontal bar centred on 0 ms, early to the left and late to the right. Each matched tap adds a thin tick at its offset. Key 1 ticks rise above the centre line and Key 2 ticks fall below it. The newest tick is ember; older ticks step down through chalk, chalk-dim and chalk-faint by age (no transparency). The last 100 ticks are kept. A marker shows the rolling mean offset (bias). Guide bands in ms are optional. The scale adapts to the spread, never narrower than ±40 ms.
- **Live UR.** Two numbers beside the bar, ROLL (last 64 matched taps) and SET (whole set so far), plus a flat 30 s trace of ROLL under the bar. Definitions are in §4.11.

## 3. Screens and flows

### 3.1 Shell

Left rail: 1/2 SINGLETAP, 1/4 STREAM, 1/3 SINGLETAP, WARMUP, then PATTERNS, LOG and SETTINGS at the bottom \[DEC\]. Shortcuts: `1`–`4` switch modes, `P` opens Pattern Lab, `L` opens the Log, `Ctrl+,` opens Settings, `?` shows the shortcut sheet. Shortcuts are disabled while a set is ARMED or RUNNING, except `Esc`.

### 3.2 Train screen (tapping modes)

- **Header:** mode label (for example SINGLETAP 1/2), set-type tabs BURST · DRILL · ENDURANCE, and the Rig selector.
- **Left column (config):** duration, target BPM (Drill, Endurance), metronome on/off, hit-window guide, sets × rest for a Block, key bindings, and in SINGLETAP modes the finger choice KEY 1 · KEY 2 · AUTO.
- **Centre:** Burst shows the Strike Zone, the Tape, the Key Timeline and the Keystroke Feed. Drill and Endurance show the Rhythm View (§3.9).
- **Right column:** the last five sets in this mode and set type, each tagged with its finger.
- **Primary action:** ARM (`Space` or `Enter`).

### 3.3 Set lifecycle

| State | Screen behaviour |
| --- | --- |
| IDLE | Config visible. `Space` arms. |
| ARMED | Config dims to `--chalk-faint`. Bracket marks around the Strike Zone breathe (static under reduced motion). Burst and Endurance wait for the first tap; Drill plays a four-click count-in. `Esc` disarms. Loss of focus disarms with a notice. |
| RUNNING | Config hidden. Hero BPM refreshes at 10 Hz or less so it stays readable. Timer rail and Tape live. No pause. `Esc` aborts the set (VOID). |
| FINISHED | Input is ignored for 400 ms so stray taps cannot spill into the next action. Results stamp in. |
| REPORT | §3.5. The set is saved automatically. `Space` starts the next set, `R` repeats the same config, `Del` discards. |
| VOID | Set is discarded, with a toast stating the reason (focus lost, aborted, timing fault). |

### 3.4 Block runner

Configure N sets, work duration, rest duration (default 5 × 30 s with 45 s rest). Between sets: a large rest countdown, the Plate Rail, and the previous set’s headline numbers with the signed difference to the set before it (for example `+2 BPM`). Three seconds before rest ends, the Count sound plays and the next set arms automatically; the user’s first tap starts it. `Space` ends rest early; `Esc` twice abandons the block.

### 3.5 Set report

- **Hero:** average BPM.
- **Row:** PEAK, UR, CV, FADE, TAPS, TIME. Guided sets add BIAS, MISS and EXTRA.
- **The Tape,** full and scrubbable, with quartile dividers. Guided sets also replay the Key Timeline and the Hit Error Bar for the whole set.
- **Quartile strip:** BPM per quarter of the set.
- **Finger cards (§4.9):** one per finger with TAPS, BPM, LATE, σ, UR and HOLD, plus a one-line verdict such as `KEY 2 SLOWER · +3.1 ms` or `BALANCED`.
- **Flags:** BREAKS n, CHATTER n, MIXED, each with a one-line explanation.
- **Muted comparisons:** previous set, best for this rig, mode and set type, 7-day median. Plain numbers only; no celebratory states.

### 3.6 Key binding

Press-to-bind for Key 1 and optional Key 2. Binding uses `event.code` (physical key, layout independent). The label comes from `navigator.keyboard.getLayoutMap()` where available, otherwise from the `event.key` captured at bind time. A confirm step asks the user to press the key again, which proves the key reaches the window. If it does not, the app says the key may be intercepted by the compositor or desktop (Hyprland binds, GNOME and KDE shortcuts) and suggests a different key. `Esc` and modifier-only keys are not bindable. If Space is bound as a tap key, ARM moves to `Enter` automatically.

### 3.7 Settings groups

Input · Audio (volume, latency calibration, buffer size) · Display (UI scale, reduced-motion override, window decorations) · Data (location, export, import, delete) · Warmup · Diagnostics (Timing Lab) · About (versions and licences).

### 3.8 Empty and error states

Empty Log: a single line, `NO SETS LOGGED`, and an ARM shortcut. Audio unavailable: persistent but non-blocking banner and the app continues silently. Storage failure: read-only mode with an export prompt (§6.4). All errors are plain text with a stated next step.

### 3.9 Rhythm View screen

Drill and Endurance sets, and Pattern Lab, use this layout. Burst keeps the Tape layout of §3.2 but adds the Key Timeline, the Keystroke Feed and a Hit Error Bar measured against a rolling grid fit (§4.11).

- **Wide (64 rem and up):** top row, hero BPM at left and ROLL UR, SET UR and bias at right. Below it the Note Highway across the full width, then the Key Timeline on the same time axis with the strike lines aligned. Bottom row: the Hit Error Bar in the centre and the Keystroke Feed on the right.
- **Narrow:** the same elements stacked; the feed shrinks to 6 rows and the timeline to a thinner strip.
- **ARMED:** the first two seconds of notes wait to the right of the strike line. A four-click count-in plays, and the first note reaches the strike line on the first beat after it.
- **RUNNING:** config is hidden. Numbers refresh at 10 Hz or less; canvases redraw every frame.
- **Reduced motion:** the highway still scrolls, because it is the content, but ARMED pulses and tick fades are removed. Approach View is available as a calmer alternative. \[DEC\]

### 3.10 Pattern Lab

Pattern Lab trains custom key patterns on a click track. It is a rail item of its own, with the same lifecycle (§3.3), Rhythm View (§3.9) and report (§3.5) as the tapping modes.

**Notation.** `a` is Key 1, `s` is Key 2 and `.` is a rest. **Spaces separate beat groups.** Each group lasts exactly one beat and its notes divide that beat evenly.

| Pattern | Reads as |
| --- | --- |
| `asa asa asa` | Triplets: three notes per beat (1/3), Key 1 on the first and last note of every group, so Key 1 repeats across each group boundary |
| `as as as as` | Doubles: two notes per beat (1/2), alternating keys |
| `asas` | Four notes per beat (1/4) |
| `asa as` | Mixed: a triplet beat, then a doubles beat |
| `a.s` | A triplet with a rest in the middle |

The letters are positions, not literal keys: `a` always means Key 1 and `s` Key 2, whatever physical keys are bound.

**Editor.** A monospace text field with live parsing and inline errors, plus a step-grid editor (rows are Key 1 and Key 2, columns are steps, group dividers are draggable). Both edit the same notation. Limits in v1 \[DEC\]: 2 lanes, up to 16 groups, up to 8 steps per group.

**Parameters.** BPM (beats per minute), loop count or duration, count-in, metronome (beat, every note, or off), optional Note Ticks, hit-window guide bands, highway speed, and view (Highway or Approach).

**Library.** Built-in presets for the patterns above. Users save named patterns with a default BPM, and can duplicate and delete them. Patterns travel in the export file (§6.5).

**Report.** Everything in §3.5 plus a **step profile**: mean offset and σ for each step position in the pattern, drawn as a strip under the notation so the weakest note is obvious, and the same split by finger.

### 3.11 Finger surfaces

Fingers appear in four places: the finger choice on the Train screen (§3.2), the finger cards in the report (§3.5), the Rig’s finger labels (§1.5) and the finger views in the Log (§7.6). When the data show a gap between fingers, STREAM says so in plain text, for example `KEY 2 IS SLOWER AT 1/4 · LATE BY 3.1 ms · LAST 10 SETS`, and offers a **Finger rotation** Block that weights sets toward that finger (default 2:1) \[DEC\]. No goals, streaks or reminders are attached to it.

## 4. Test engine

### 4.1 Architecture \[REQ\]

The engine is plain TypeScript with no framework dependency, living in `engine/`. React reads it through a snapshot subscription (`useSyncExternalStore`) refreshed in `requestAnimationFrame`. **No React state update happens per tap.** The engine takes an injectable `Clock` and `AudioPort`, so every behaviour in §11 can be tested against a fake clock.

Modules: `input` (capture), `recorder` (timestamp store), `setMachine` (lifecycle), `metrics` (pure functions), `metronome` (grid and scheduling, §5).

### 4.2 Input capture \[REQ\]

- One `keydown`/`keyup` listener pair on `window`, capture phase, registered once at app start (idempotent, safe under React StrictMode double-invocation). It is gated by a flag, not added and removed per set.
- Accept an event only when the state is ARMED or RUNNING, `document.hasFocus()` is true, and the `event.code` is bound.
- Ignore `event.repeat`, `event.isComposing`, and any `keydown` for a code already in the `down` set. The `down` set is a second line of defence in case an engine reports `repeat` inconsistently. `keyup` clears the entry.
- Call `preventDefault()` on bound keys while armed or running, so WebView shortcuts cannot interfere.
- `blur` or `visibilitychange` to hidden: RUNNING becomes VOID, ARMED disarms. A banner states what happened.
- No global hooks, no background capture, no elevated privileges. Compositor and OS shortcuts consume keys before the app sees them; this is a documented limitation, detected by the Key Check in §3.6.

### 4.3 Timing \[REQ\]

- **Timestamp source:** `event.timeStamp`, the time the platform created the event. Sampling `performance.now()` inside the handler measures when the handler ran, which includes main-thread delay, so it is only the fallback.
- **Origin check at startup:** compare the first events’ `timeStamp` with `performance.now()`. If they disagree by more than one second (an epoch-based or zero timestamp), fall back to `performance.now()` read at the top of the handler and record `timingSource = handler` in Diagnostics.
- Never use `Date.now()` for intervals. Never mix timestamp origins. Wall-clock time is stored only as a display label on saved sets.
- **Dispatch latency** (`performance.now() - event.timeStamp`) is aggregated into a histogram for the Timing Lab, not stored per tap.
- **Resolution is deliberately coarsened by engines.** MDN documents roughly 100 µs normally and 5 µs in cross-origin-isolated contexts. WebKitGTK (Linux) and WebView2 (Windows) are different engines, so resolution and jitter differ by platform. Intervals are stored to 0.1 ms and displayed to 1 ms.
- **Isolation experiment \[VERIFY\]:** Tauri 2.1 and later can send `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp` from `app.security.headers`, which should make `crossOriginIsolated` true. Keep it only if the Timing Lab shows an improvement on both engines and nothing breaks (all assets must be same-origin; the Vite dev server needs the same headers).
- **No debounce.** Legitimate fast presses are never discarded.
- **Handler budget:** guard, timestamp read, two array writes, counter increments. Target under 0.05 ms CPU.
- **Accuracy targets (provisional, ratified after Spike S1, §12):** median absolute error at most 0.5 ms and p99 at most 2 ms against a synthetic injector at 5–25 taps per second, on both platforms.

### 4.4 Recording and finalisation

- Preallocated `Float64Array` of timestamps and `Uint8Array` of key indices. Capacity is `ceil(maxDuration × 30 TPS × 1.5)`, doubled if exceeded.
- `t0` is the first tap. Burst and Endurance end at `t0 + D`. Drill ends after the configured window following the count-in.
- A tap with `t <= t0 + D` counts; later taps are ignored.
- The set is finalised by whichever comes first: a tap past the deadline, or a Worker timer. **The result is computed only from recorded timestamps,** so timer lateness never changes the outcome.

### 4.5 Validity and flags

| Condition | Treatment |
| --- | --- |
| Focus lost, abort, time-source fault, fewer than 8 taps | VOID: discarded with a reason |
| Interval under 10 ms (provisional) | CHATTER: counted, flagged, never removed |
| Interval over `max(4 × median, 300 ms)` | BREAK: splits the set into segments |
| 1 % or more chatter | Set marked SUSPECT |

Headline statistics use the longest unbroken segment \[DEC\]. TAPS and TIME always cover the whole set.

### 4.6 Metric definitions

Let Δᵢ = tᵢ₊₁ − tᵢ (ms) within the segment, N the tap count and *s* the taps per beat for the mode (2, 4 or 3; §4.8).

| Metric | Definition |
| --- | --- |
| TPS | (N − 1) / (t\_N − t\_1) × 1000 |
| BPM | TPS × 60 / *s*. At 1/4, 12 TPS = 180 BPM. |
| Instant BPM | 60000 / (*s* × Δᵢ) |
| PEAK | Maximum windowed mean BPM over a 1.0 s sliding window, 100 ms step |
| Interval σ, CV | Standard deviation of Δ and σ / mean(Δ) |
| UR (eq.) | Fit tᵢ = a + b·i by least squares; rᵢ are the residuals; UR = 10 × sample stdev of r. Labelled “UR (eq.)” because it follows the osu! convention of 10 × σ of timing error but has no beatmap to measure against. |
| FADE | (BPM₄ − BPM₁) / BPM₁ × 100, with quartiles taken by time |
| Time in band | Share of segment time where the 1 s windowed BPM is within ± tolerance of target (default ±3 %) |
| Per-key split | Mean and σ of intervals ending at each key; alternation ratio = share of consecutive taps that switch keys |
| Drill offset oᵢ | tᵢ minus the nearest grid time (mapped through §5.3) minus the calibration offset |
| BIAS, JITTER, % in window | mean(o), σ(o), share of |

**Drill caveat:** BIAS depends on audio calibration (§5.4); JITTER does not. Uncalibrated sets show JITTER and hide BIAS.

**Finger stats.** The per-key split row above is superseded by §4.9, which defines LATE, σ and UR for each finger.

### 4.7 Press and release capture \[REQ\]

- The capture listener in §4.2 also records `keyup` for bound keys, using `event.timeStamp` with the same fallback rules (§4.3). Releases are stored in a parallel `Float64Array`, indexed by the tap they close; a release with no open press is ignored.
- **HOLD** = release − press (ms). **OVERLAP** = time during which both keys are down; the number of overlaps and the total overlap time are stored per set.
- If the window loses focus with a key down, the set is VOID (§4.5), so a stuck key cannot corrupt a result.
- A release less than 5 ms after the press of the same key is flagged CHATTER (provisional): counted, never removed.
- Holds and overlaps feed the Key Timeline and the finger cards. They are never used to reject taps.

### 4.8 Mode parameters

BPM means beats per minute with *s* taps per beat, where *s* comes from the mode: 2 for 1/2, 4 for 1/4, 3 for 1/3. In Pattern Lab, BPM is beats per minute and the note rate is BPM × the notes in each group.

| Mode | s | Default target | Range \[DEC, provisional\] | Taps per second at default |
| --- | --- | --- | --- | --- |
| 1/2 | 2 | 200 BPM | 80–400 | 6.7 |
| 1/4 | 4 | 160 BPM | 60–300 | 10.7 |
| 1/3 | 3 | 160 BPM | 60–360 | 8.0 |

Defaults for Drill: hit-window guide ±30 ms, in-band tolerance ±3 %.

### 4.9 Finger attribution and stats \[REQ\]

A finger is a bound key with a label (default LEFT INDEX for Key 1 and RIGHT INDEX for Key 2), stored on the Rig. **“Stats” are measurements only; STREAM keeps no points or levels.**

- **SINGLETAP sets** belong to the finger chosen before arming (KEY 1, KEY 2, or AUTO = the first valid key). More than 2 % of taps on the other key flags the set MIXED and excludes it from per-finger trends.
- **STREAM sets** belong to both fingers. For each finger *f*, using the grid residuals *r* from §4.6 (taps in the longest segment):
  - LATE(f) = mean of *r* over the taps of *f* (ms; positive means that finger lands late)
  - σ(f) = sample standard deviation of *r* over the taps of *f*
  - UR(f) = 10 × σ(f)
  - HOLD(f) = mean hold time (§4.7)
  - ASYMMETRY = LATE(slower) − LATE(faster)
- **Verdict.** The finger with the larger LATE is SLOWER only if ASYMMETRY exceeds max(1 ms, 2 × SE), where SE = √(σ₁²/n₁ + σ₂²/n₂). Otherwise the verdict is BALANCED.
- **Across sets (all modes).** For each finger and config (mode, set type, target-BPM bucket), take the median BPM and UR of its last 10 sets. A **finger gap** is shown when both fingers have at least 3 sets and their median BPM differs by more than 3 %.
- **Finger rotation Block.** Alternates sets between fingers, or weights them (default 2:1) toward the weaker finger. It is a convenience with no goals attached.

### 4.10 Pattern language and schedule \[REQ\]

```
pattern := group (SPACE group)*
group   := step+            (1 to 8 steps)
step    := 'a' | 's' | '.'  (Key 1, Key 2, rest)
```

Parsing is case-insensitive and collapses repeated spaces. A pattern needs at least one note, at most 16 groups and at most 8 steps per group. A warning appears when the note rate would exceed 20 per second.

**Schedule.** The beat period is P = 60000 / BPM ms. Group *g* starts at *g* × P. In a group of *n* steps, step *j* falls at start + *j* × P / *n*. The pattern loops, and its loop length equals its group count in beats. Each note is a record `{ time, lane, group, step, loop }`, generated on a rolling horizon and never materialised for a whole set.

**Labels.** If every group has the same *n*, the pattern is labelled 1/*n* (for example `asa asa` is 1/3); otherwise it is labelled MIXED.

Lanes beyond two (for example `d` and `f`) fit the same grammar and are out of scope for v1.

### 4.11 Matching, hit offsets and live UR \[REQ\]

- **Expected time.** Each scheduled note stores its audio time and its mapped performance time (§5.3). The input offset from calibration (§5.4) is subtracted from tap times in guided sets.
- **Matching.** Taps are processed in order. A tap in lane *L* matches the nearest unmatched note in lane *L* within W = min(0.5 × local note spacing, 150 ms) \[DEC\]. Otherwise it is **WRONG KEY** if a note in the other lane lies within W, else **EXTRA**. A note whose window passes unmatched is a **MISS**. These are counters, not points.
- **Hit offset** o = tap time − expected time − input offset, in ms. Negative is early, positive is late.
- **Live UR.** ROLL = 10 × sample σ of the last 64 matched offsets. SET = 10 × sample σ of all matched offsets so far. Both refresh at 10 Hz or less. This follows the osu! convention of 10 × σ of timing error; in guided sets it is measured against real notes, so it is closer to osu!’s UR than the free-set UR (eq.) in §4.6.
- **Burst sets have no notes.** Their offsets are residuals from a rolling least-squares grid fitted to the last 32 taps \[DEC\], and are labelled UR (eq.).
- **Bias** is the rolling mean offset and **jitter** is σ. As in §4.6, bias depends on calibration and jitter does not.
- **Step profile** (Pattern Lab): mean and σ of offsets grouped by step position and by finger.

## 5. Metronome and audio

### 5.1 Engine

One `AudioEngine` singleton. The `AudioContext` is created on the first user gesture with `latencyHint: 'interactive'` and no forced sample rate. Click, Tick, Count and Thud buffers are pre-rendered (§2.8). A master `GainNode` changes with `setTargetAtTime` to avoid zipper noise; click and tick each have their own gain.

### 5.2 Scheduler \[REQ\]

- A dedicated **Web Worker** posts a message every 25 ms, so scheduling is immune to main-thread work such as chart rendering.
- On each message, schedule every event due before `ctx.currentTime + 0.1 s` using `AudioBufferSourceNode.start(when)`.
- Scheduled nodes live in a `Set`, remove themselves on `ended`, and can be cancelled with `stop()`.
- `setInterval` and `setTimeout` never trigger a sound directly.
- **Visuals follow the audio schedule.** Each scheduled event pushes `(mappedPerfTime, index)` onto a queue that `requestAnimationFrame` consumes for beat pips; the display never decides when a click sounds.

### 5.3 Clock reconciliation \[REQ\]

The master clock for logic and UI is `performance.now()`; audio runs on `ctx.currentTime`. They are different clocks and drift apart slightly, so they are reconciled continuously:

1. On every scheduler pass, take an anchor pair *(p₀, a₀)*. Prefer `ctx.getOutputTimestamp()` where available; otherwise read `performance.now()` and `ctx.currentTime` back to back and keep the pair with the smallest read gap from the last few passes.
2. Convert a target performance time *T* to audio time as *A = a₀ + (T − p₀) / 1000*.
3. Re-anchor on every pass so relative drift never accumulates.
4. Where available, `ctx.outputLatency` shifts scheduled sounds so they line up with the display. \[VERIFY availability in WebKitGTK and WebView2\]

Every scheduled click stores both its audio time and its mapped performance time, which is how Drill offsets (§4.6) are computed against tap timestamps.

### 5.4 Latency calibration

A Settings tool plays four rounds of 16 clicks at 100 BPM; the user taps along. The median offset becomes `audioOffsetMs`. It is global and resettable. Bluetooth or device changes shift it, so Drill shows a recalibration hint when `devicechange` fires or when the offset is more than 30 days old. \[VERIFY `devicechange` availability without media permissions\]

### 5.5 Lifecycle and compatibility \[REQ\]

- Listen to `statechange`. If the context is `suspended` or `interrupted`, show a non-blocking banner and resume on the next gesture.
- Pausing the warmup cancels scheduled nodes but keeps the context running, so resume has no start-up latency.
- Buffer setting: Low latency, Normal, Safe, mapped to `interactive`, `balanced`, `playback`. Changing it recreates the context.
- Use the default output only. No ALSA configuration and no exclusive access. PipeWire and PulseAudio need nothing special; Windows uses the shared system mixer.
- If audio is unavailable, every feature continues silently with a banner.

### 5.6 Note and pattern scheduling

- The click track and note events use the scheduler in §5.2: a click on every beat (accented on the first beat of each loop) and an optional **Note Tick** on every expected note, with two soft pitches (700 Hz for Key 1, 900 Hz for Key 2, 6 ms sine). Note Ticks are off by default. \[DEC\]
- Every scheduled sound records its audio time and mapped performance time, and pushes `(perfTime, lane, noteIndex)` onto the queue that the Note Highway and Approach View consume. Visuals therefore follow the audio schedule and cannot drift from it.
- Notes are generated on a rolling horizon of about 4 s, so a 10-minute Endurance set never holds its whole schedule in memory.
- Pause is not available in guided tap sets; abort and cleanup cancel every pending node (§5.5).

## 6. Data and persistence

### 6.1 Stores

IndexedDB database `stream`, accessed through `idb`.

| Store | Contents |
| --- | --- |
| `sets` | id (ULID), sessionId, rigId, modeId (`half`, `quarter`, `third`, `pattern`), setType (`burst`, `drill`, `endurance`), fingers (key indices used), patternId and notation snapshot (Pattern Lab only), startedAt (wall clock, display only), params, metrics, finger metrics, flags, schema |
| `taps` | setId, `t` (Float32 ms from first press), `u` (Float32 release, NaN if unknown), `k` (Uint8 key index), and for guided sets `n` (Int32 matched note index, −1 if none) and `o` (Float32 offset, NaN if none) |
| `sessions` | id, startedAt, endedAt, note |
| `rigs` | id, name, keyboard, switches, keys, note, fingers (key index and label) |
| `patterns` | id, name, notation, defaultBpm, createdAt, updatedAt |
| `warmups` | id, startedAt, durationMs, completed, total |
| `meta` | schemaVersion, installId, settings document |

Indexes: `sets` by `startedAt`, by `modeId+setType+startedAt`, by `rigId` and by `sessionId`; `patterns` by `name`.

### 6.2 Tap encoding

Times are stored as Float32 milliseconds relative to the first press, for presses (`t`) and releases (`u`), plus a key byte and, in guided sets, the matched note index and offset. Float32 spacing at 10 minutes is about 0.06 ms, which is finer than the timer resolution (§4.3). Cost is roughly 17 bytes per tap, so a 10-minute Endurance set at 12 taps per second is about 120 KB.

### 6.3 Migrations

Versioned `onupgradeneeded` steps, additive only, covered by fixture databases for every released version. A database newer than the app opens read-only with an explanatory message.

### 6.4 Failure handling and persistence \[REQ\]

- Every write is wrapped in try/catch. A failed save keeps the set in memory and offers an immediate export.
- If the database cannot open, the app runs read-only and prompts an export.
- Request `navigator.storage.persist()` on first run. \[VERIFY behaviour per engine\]
- Settings shows the data directory (from Tauri’s app data path).
- **The bundle identifier is pinned before first release.** Changing it later orphans the WebView profile, and with it every saved set.

### 6.5 Export and import

- `.stream.json` (versioned): sets, sessions, rigs, warmups, settings, with tap buffers base64-encoded.
- CSV: `sets.csv`, plus `taps.csv` for a selected set.
- Native save and open dialogs through the Tauri dialog plugin. File access is limited to the path the user chooses. \[VERIFY that dialog selection grants the needed fs scope without a broader static scope\]
- Import is validated with `zod`, merges by id (idempotent), and never overwrites newer records.

### 6.6 Settings

One settings document in `meta`, hydrated into a Zustand store. `localStorage` is not used for anything that matters.

## 7. Log

### 7.1 Principles

The Log is a plain, factual overview of past sessions. It never shows streaks, goals, nudges, scores or celebrations. The only reference marks are muted BEST lines on charts.

### 7.2 Views

- **Timeline:** sessions grouped by day. Each row shows time, rig, mode, set count, volume (total taps), time under load, best BPM and median UR. If a warmup finished within 30 minutes before the session, a small text marker `WARMUP` appears; it is informational only.
- **Session detail:** a sets table; selecting a set opens its Tape replay; two sets can be overlaid, aligned at their first tap.
- **Trends:** Recharts (SVG): BPM per set with a rolling median over the last 7 sessions, UR, weekly volume bars (taps and minutes), and FADE against duration.
- **Filters:** mode, duration bucket, subdivision, rig, date range. Trends default to one selected configuration, because comparing 10 s and 60 s sets on one axis misleads.

### 7.3 Performance

Indexed queries, virtualised lists for 500 or more sets, and tap buffers loaded lazily only for opened sets.

### 7.4 Actions

Delete a set or session (confirmation), export selection, edit a session note, rename a rig.

### 7.5 Chart rules

Recharts 3.x with `ResponsiveContainer`, animations disabled (`isAnimationActive={false}`), colours from tokens, Geist Mono axis labels, one text summary per chart for screen readers. Recharts is SVG, so devicePixelRatio is never touched.

### 7.6 Finger and pattern views

- **Finger balance:** per mode, set type and target-BPM bucket, two columns (one per finger) with median BPM, UR and LATE over each finger’s last 10 sets, rolling-median trend lines, and the verdict line from §4.9 (`SLOWER` or `BALANCED`).
- **Finger filter** on every Log view: KEY 1, KEY 2 or both.
- **Pattern trends:** per saved pattern, UR and mean offset over time, and the step profiles of any two sets side by side, so the weakest step can be watched over weeks.
- The rules of §7.1 apply: no goals, streaks or nudges.

## 8. Platform architecture

### 8.1 Stack \[REQ\]

| Layer | Choice |
| --- | --- |
| Shell | Tauri 2.x (2.1 or later, for header configuration), Rust stable |
| UI | React (current stable major), TypeScript strict, Vite, Tailwind CSS v4, shadcn/ui, Lucide React |
| State | Zustand for UI and settings; engine outside React |
| Charts | Recharts 3.x (Log only) |
| Data | `idb`, `zod`, ULIDs |
| Warmup extras | `@dnd-kit` for reordering |
| Tests | Vitest, `fake-indexeddb`, WebDriver through `tauri-driver` |

Pin exact versions in lockfiles and upgrade deliberately. Tailwind v4 targets modern engines (Safari 16.4 / Chrome 111 level); confirm that the WebKitGTK version required or bundled meets that floor. \[VERIFY\]

**Bundle identifier:** placeholder `com.stream.trainer`. Choose one you control, do not end it in `.app`, and never change it after the first release.

**Rust responsibilities (v1):** window setup (decorations by environment), dialog-backed export commands, app-data path, version info. No business logic in Rust. The IPC surface is at most six commands, typed from a shared schema. `src/` (frontend) and `src-tauri/` (shell) stay separate.

### 8.2 Permissions and security \[REQ\]

- Capabilities allow only core defaults and dialog open/save. No shell, HTTP, opener, updater, global-shortcut or clipboard plugins.
- CSP: `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self'; connect-src ipc: http://ipc.localhost`. Drop `'unsafe-inline'` if the build allows.
- No remote content, no telemetry, no root or administrator privileges.
- Changes to the capabilities file require code-owner review.

### 8.3 Window and compositor behaviour \[REQ\]

- Initial size 1100×720 logical, minimum 640×440 logical, resizable, fullscreen supported. No forced position.
- **Decorations \[DEC\]:** detect tiling compositors (`HYPRLAND_INSTANCE_SIGNATURE`, or `XDG_CURRENT_DESKTOP` of Hyprland, sway, niri, river) and default to no GTK client-side title bar there; native decorations elsewhere. A Settings override applies on next launch.
- **Stable app identity:** verify that `hyprctl clients` reports a consistent class so users can write window rules; document an example rule. \[VERIFY\]
- Wayland by default when `WAYLAND_DISPLAY` is set; no XWayland dependency; document `GDK_BACKEND=x11` as a fallback.
- No tray icon and no background process beyond the WebView’s own.
- The layout must hold at any size at or above the minimum, in tiled and floating states.

### 8.4 Display scaling \[RISK\]

On Linux, Tauri 2 builds on GTK3 and `webkit2gtk-4.1`. GTK3 handles integer scales natively; at fractional compositor scales (125, 150, 175 %) such clients may render at an integer scale and be downscaled, or look soft. Reports of this exist for WebKitGTK-based apps. Strategy:

1. Interface layers are `rem`-based CSS and SVG, which resample well.
2. Canvases re-allocate by `devicePixelRatio` (§2.6).
3. The in-app UI scale (75–150 %) is a user-level fix. Evaluate Tauri’s webview zoom as an additional control. \[VERIFY\]
4. Document `GDK_SCALE=2` combined with the in-app UI scale as the known workaround for soft text.
5. **Acceptance wording changes:** layout is correct at every scale; text sharpness at fractional scales is best effort with a documented workaround.
6. Re-check whether Tauri/wry offers a GTK4 / WebKitGTK 6 path before Milestone M0 and revisit this section if so. \[VERIFY\]

On Windows, WebView2 handles per-monitor DPI; verify behaviour when a window moves between monitors of different scale.

**GPU rendering \[RISK\]:** Tauri’s Linux documentation describes blank windows or flicker on some graphics setups, most often NVIDIA, with an environment-variable workaround, and advises against shipping it unconditionally. STREAM does not set it by default. A second desktop entry, “STREAM (safe rendering)”, sets it for users who need it. \[DEC\]

### 8.5 Keyboard under Wayland

Focused-window events only (§4.2). Reserved compositor shortcuts are a documented limitation. Do not attempt to bypass Wayland restrictions.

### 8.6 Windows

WebView2 runtime; per-user NSIS installer (§9). Key handling uses `event.code`, identical to Linux. Windows accessibility features such as Sticky Keys can intercept repeated Shift presses; Key Check warns when Shift is bound. Audio uses the shared mixer. Windows 10 may lack the WebView2 runtime, which the installer handles (§9).

### 8.7 Code layout

```
src/
  engine/        input, recorder, setMachine, metrics, metronome,
                 pattern, matcher, fingers
  audio/         audioEngine, scheduler.worker, sounds
  data/          db, migrations, export
  features/      train, pattern-lab, log, warmup, settings, diagnostics
  ui/            tokens, primitives, tape, strike-zone, plate-rail,
                 rhythm-view (highway, approach, key-timeline,
                 keystroke-feed, hit-error-bar)
  types/
src-tauri/
  capabilities/  minimal permission files
  src/           window setup, dialog commands
```

## 9. Packaging, distribution and CI

### 9.1 Arch Linux prerequisites

Tauri 2’s Linux port uses `webkit2gtk-4.1` (the libsoup3 variant). Starting point, to be checked against the current official Tauri prerequisites page before publishing instructions \[VERIFY\]:

```
sudo pacman -Syu
sudo pacman -S --needed webkit2gtk-4.1 base-devel curl wget file openssl \
  appmenu-gtk-module libappindicator-gtk3 librsvg xdotool
```

Then Rust through `rustup` and a current Node LTS with `pnpm`. STREAM has no tray icon, so `libappindicator-gtk3` may be droppable. Dev-only input injection (§11.2) needs `wtype` or `ydotool`.

### 9.2 Development

`pnpm install`, then `pnpm tauri dev`. GTK selects Wayland when `WAYLAND_DISPLAY` is set. Fallback: `GDK_BACKEND=x11 pnpm tauri dev`.

### 9.3 Linux release formats \[DEC\]

| Format | Role | Notes |
| --- | --- | --- |
| **PKGBUILD** | Canonical on Arch and CachyOS | Build with `tauri build --no-bundle`; the binary links the system `webkit2gtk-4.1`. Install binary, `.desktop` files, hicolor icons and optional AppStream metainfo. Publish `stream-trainer` (source) and `stream-trainer-bin` (release tarball) to the AUR. |
| **AppImage** | Portable, best effort | Bundles WebKitGTK, so it can mismatch a rolling distro’s graphics stack. Test on CachyOS every release; label it portable and best effort. |
| `.deb`, `.rpm` | Other distributions | Produced by the Tauri bundler. |

### 9.4 Windows

NSIS installer in per-user mode (no administrator rights) with the WebView2 bootstrapper, plus an offline-installer variant for machines without internet. Unsigned builds trigger SmartScreen warnings; document this. Code signing is optional later. \[DEC\]

### 9.5 Desktop integration

A `.desktop` entry with a stable `StartupWMClass`, hicolor icons at standard sizes, and the secondary “STREAM (safe rendering)” entry (§8.4).

### 9.6 CI \[REQ\]

GitHub Actions matrix: an `archlinux` container (`makepkg` smoke build), Ubuntu 24.04 (AppImage and `.deb`), and `windows-latest` (NSIS). Gates on every PR: `tsc --noEmit`, ESLint, Vitest, `cargo clippy -D warnings`, `cargo test`, the contrast check (§2.3), a frontend bundle budget of 500 KB gzipped \[DEC\], the copy lint (§10.8), and a capabilities diff against an approved list.

### 9.7 Documentation deliverables

README install sections per platform; a Known Issues page (NVIDIA rendering, fractional scaling, reserved shortcuts, AppImage); an example Hyprland window rule; Windows limitations.

## 10. Hand Warmup (fourth training mode)

### 10.1 Reference video status \[REQ\]

The reference is *Hand Exercises for Gamers* by Tykato Fitness (published 6 July 2017). An attempt to retrieve it returned only the title and description: a follow-along routine of about five minutes by a physician. **The exercise list, order and technique could not be verified.** Therefore:

1. The routine is data (`routine.default.json`). The list in §10.9 is a **provisional placeholder** and is not a claim about the video’s content.
2. Every exercise carries `verified: false` and `source: 'provisional'` until reviewed.
3. **Release gate:** CI fails a release build if any exercise in the default routine has `verified: false` or no `refTimestamp` (start and end in the video).
4. **Verification task:** a person watches the video, replaces, reorders and renames exercises to match what is demonstrated, records timestamps, and flips `verified`. This must finish before M6 exits (§12).
5. The video’s graphics and animations are not copied. All illustrations are original (§10.10).

### 10.2 Intent

A quiet, focused preparation ritual that feels like the same instrument as the rest of STREAM: Iron & Chalk styling, the Plate Rail as the timeline, a big numeral, and nothing that reads as a fitness app. Dynamic movement is preferred over static stretching; any hold is short and gentle.

### 10.3 Warmup screen

- **Hero countdown** in Display type, whole seconds with a `SEC` label, tabular figures. It is the primary visual focus.
- **Illustration panel** (framed, with registration marks) beside **name, side cue and up to three instruction steps**. On narrow widths the illustration stacks above the text and the countdown stays dominant.
- **Current-exercise bar:** a thin rail scaled with `transform: scaleX()`.
- **Plate Rail:** one segment per exercise, widths proportional to duration, with overall time remaining.
- **Next-up strip:** `NEXT · NAME · 30 SEC` with a static mini illustration.
- **Control bar:** PAUSE/RESUME (`Space`), SKIP (`→`), BACK (`←`, restarts the previous exercise), RESTART (`R`), LIST (`Tab`, opens the selector), EXIT (`Esc`).
- **Footer, always visible:** “Gentle only. Stop if you feel pain, numbness or tingling.”

### 10.4 Modes and selector

The selector is a side sheet opened with `Tab` or LIST; the user never leaves the warmup screen.

|  | Full Routine | Custom Routine |
| --- | --- | --- |
| Order | Locked to the verified sequence | User-defined |
| Selection | All exercises | Per-exercise checkboxes (at least one) |
| Duration | Fixed per exercise | 10–120 s in 5 s steps per exercise |
| Reordering | No | Drag handle, or `Alt+↑/↓` on a focused row |
| Total | Shown | Recomputed live: sum of durations plus (n − 1) × transition |

Each row shows name, a small line-art preview, duration and a selection indicator. Up to five named custom presets and the last custom routine are persisted. While a routine runs: edits to **future** exercises apply live; the current exercise’s duration is locked; deselecting the current exercise skips it. Skipping never interrupts the rest of the routine.

### 10.5 Timer and state handling \[REQ\]

**States:** READY, then per exercise RUNNING or PAUSED, TRANSITION (3-2-1, optional), and finally COMPLETE. An opening 3-2-1 precedes the first exercise when transitions are enabled.

**Master clock:** `performance.now()` behind an injectable `Clock`. Each running segment stores `startedAt` and `accumulatedMs`:

```
elapsed   = accumulatedMs + (running ? now - startedAt : 0)
remaining = duration - elapsed
display   = max(0, ceil(remaining / 1000))
```

Pausing folds `now - startedAt` into `accumulatedMs`. Nothing is decremented once per second; the clock is the only source of truth, so there is no drift.

- **Display:** the text node changes only when the integer changes (once per second). Bars use `requestAnimationFrame` and `transform`.
- **Advancement:** the state machine ticks from two sources, `requestAnimationFrame` when visible and a Worker timer every 50 ms, so transitions still fire if rendering is throttled. The tick is idempotent and reads only the clock.
- **Stall rule:** if two consecutive ticks are more than 1 s apart (sleep, debugger, stalled process), the routine auto-pauses with reason STALL instead of skipping ahead.
- **Focus:** `pauseOnBlur` defaults to **off** for the warmup, because tiling compositors with focus-follows-mouse change focus constantly and the routine does not depend on keyboard input. When on, blur pauses with the banner `PAUSED · WINDOW LOST FOCUS` and resumption is always manual, never automatic.
- **Pause:** cancels scheduled ticks immediately, freezes illustration animation, shows PAUSED.
- **Resume:** re-anchors the clocks (§5.3) and re-aligns tick phase to the remaining fraction of the current second.
- **Restart:** returns to READY immediately. **Exit:** `dispose()` cancels the `requestAnimationFrame` loop, Worker timer, scheduled audio nodes and listeners.

### 10.6 Per-second ticks \[REQ\]

- Optional, with an on/off toggle and a volume separate from the metronome. Default on at 25 %.
- One tick per elapsed second: tick *k* sounds at exercise time *k* seconds, for *k* = 1 … duration, exactly when the displayed number changes. The final tick (display 0) uses the lower End variant of the Tick sound.
- Scheduled by the shared scheduler (§5.2) with a rolling 250 ms horizon, using the clock mapping in §5.3. Each tick has an idempotency key `(exerciseIndex, k)`, which prevents duplicates and overlaps.
- Pause, skip and exit cancel pending nodes at once. After a skip, ticks restart from the new exercise’s zero.
- During a transition, ticks are suppressed and the Count pips (3, 2, 1) play instead.
- If audio fails, the timer is unaffected.
- Visual and audible boundaries agree within one display frame; verified in §11.

### 10.7 Transition screen

Shown after every exercise unless disabled in Settings. It shows `NEXT`, the upcoming exercise name in Display type, its static illustration, a hard-cut 3-2-1, and the Plate Rail. `Space` starts the exercise immediately. Length is 3 s \[DEC\], with 0 meaning off.

### 10.8 Exercise data, instructions and safety \[REQ\]

Exercise record (validated with `zod` at load):

| Field | Notes |
| --- | --- |
| `id`, `name`, `sequence` | Stable id; sequence position in the default routine |
| `description` | At most 140 characters |
| `steps` | At most 3, each at most 18 words |
| `durationSec` | Default duration |
| `targetHand` | `both`, `left` or `right` |
| `sides` | `simultaneous`, `alternate` (cue flips every cycle) or `sequential` (duration split, LEFT then RIGHT) |
| `cycleSec` | Animation period |
| `illustration` | Rig view, `poseA`, `poseB`, highlighted joints, arrows |
| `intensity` | Always `gentle` |
| `verified`, `source`, `refTimestamp` | Verification gate (§10.1) |

**Safety rules:**

- Gentle ranges only; instructions never say to push, force or go as far as possible. Static holds are capped at 15 s.
- Any exercise can be skipped at any time.
- The reminder in §10.3 is shown on the start screen and in the footer.
- No claim that the routine prevents or treats repetitive strain injuries. A short line states that this is a general warm-up, not medical advice, and that persistent symptoms deserve a clinician.
- **Copy lint (CI):** a unit test scans every warmup string for terms such as prevent, treat, cure, heal, rehab, therapy, injury-proof, and for forcing language such as push harder, deeper, as far as possible, no pain no gain.

### 10.9 Provisional routine (placeholder, unverified)

These entries exist only so the feature can be built and tested. They are not taken from the reference video and will be replaced under §10.1.

| # | Exercise | Seconds | Sides |
| --- | --- | --- | --- |
| 1 | Wrist circles | 30 | simultaneous |
| 2 | Open and close (gentle fist) | 30 | simultaneous |
| 3 | Finger spreads | 30 | simultaneous |
| 4 | Tendon glides | 40 | simultaneous |
| 5 | Wrist rocks (flex and extend, dynamic) | 30 | simultaneous |
| 6 | Thumb-to-fingertip touches | 40 | alternate |
| 7 | Finger rolls | 30 | simultaneous |
| 8 | Gentle prayer hold | 15 | simultaneous |
| 9 | Shake out and relax | 25 | simultaneous |

Total 270 s plus 8 transitions of 3 s is 294 s, about five minutes.

### 10.10 Illustrations \[REQ\]

- **Original SVG line art.** One kinematic hand rig drawn from scratch. No tracing, no video frames, no third-party artwork.
- **Rig:** palm outline plus five finger chains (three phalanges per finger, two plus a metacarpal for the thumb), each a nested `<g>` rotating about its proximal joint; a wrist and forearm group handles wrist movement. Views: dorsal, palmar, side.
- **Exercises are data:** `poseA` and `poseB` are joint-angle maps in degrees; `highlight` lists joints drawn in ember; `arrows` give direction cues; `cycleSec` sets the period.
- **Stroke:** 1.5 CSS px with `vector-effect: non-scaling-stroke`, round caps and joins. Rig in `--chalk-dim`, moving segments and arrows in `--ember`. No gradients, no fills other than the panel background.
- **Animation:** CSS keyframes rotating joint groups, `ease-in-out`, cycles of 3–6 s, `animation-play-state` bound to the routine’s paused flag. Confirm `transform-box` and origin behaviour in WebKitGTK and WebView2. \[VERIFY\]
- **Reduced motion** (OS setting or in-app override): no animation. Show `poseA` and `poseB` as two stills joined by an arrow, with a text cue such as “Open → Close”. Transitions cut.
- **Responsive and sharp:** `viewBox` with `width: 100%` and `height: auto`, capped by container units. It is vector, so it stays sharp at any scale.
- **Previews** in the selector use the same component, static at `poseB`. Each illustration is `role=img` with an `aria-label` from the description.

### 10.11 Completion screen

Minimal: `WARMUP COMPLETE`; TIME `04:54`; EXERCISES `8 / 9` with skipped names in faint text; REPEAT (`Enter`) and TRAIN (`T`, returns to the last-used mode). The completion is saved to `warmups` (§6.1). No streaks, achievements, counters of consecutive days or celebration effects. A quiet Thud plays if enabled.

### 10.12 Warmup settings

Ticks on/off and volume · transition countdown on/off · pause on blur · reduced-motion override · show side cues.

### 10.13 Implementation

```
src/features/warmup/
  components/  WarmupDashboard, ExerciseSelector, ExerciseDisplay,
               ExerciseTimer, RoutineProgress (Plate Rail),
               ExerciseIllustration (+ HandRig), ExerciseTransition,
               WarmupCompletion
  services/    routine.ts   load, validate, compose plan, totals (pure)
               timer.ts     reducer(state, event, now) + thin driver
               audio.ts     TickScheduler(plan, clock, audioPort)
  data/        routine.default.json, exercises.json, poses.ts
  types.ts
```

Exercise definitions never live in UI components. An invalid record is dropped with an error and fails CI. `routine.ts` and the reducer in `timer.ts` are pure, so the interface can change without touching the timer, and the routine can change without touching either.

## 11. Verification

### 11.1 Timing Lab (Settings, Diagnostics)

Shows: engine and OS; `crossOriginIsolated`; timer resolution estimate (smallest non-zero delta over 10,000 `performance.now()` reads); the `event.timeStamp` origin check; a live dispatch-latency histogram while the user taps; frame-time jitter; audio `baseLatency`, `outputLatency` (if available), `sampleRate` and `state`; a click-schedule test. Exports a diagnostics JSON for bug reports.

### 11.2 Synthetic input harness (dev only)

Inject key events at known intervals and compare recorded intervals with ground truth: `wtype` or `ydotool` (uinput) on Linux, `SendInput` on Windows. This tool is for development only. The shipped app never injects, hooks or monitors input.

### 11.3 Audio loopback

Record the system monitor source (a PipeWire monitor on Linux, a loopback device on Windows) while the metronome runs for 60 s, and analyse click-to-click spacing.

### 11.4 Display matrix

- **Tier 1 (must pass):** 1920×1080 at 100 % on native Wayland; 2560×1440 at 150 %; 3840×2160 at 200 %; 1280×720 at 100 %; resize down to the minimum; tiled and floating; Windows 11 at 100 % and 150 %.
- **Tier 2:** 125 % and 175 %; moving a window between monitors of different scale; KDE Plasma and GNOME sessions; Windows 10.
- **Method:** Hyprland virtual or headless outputs can emulate monitors and scales for automated runs \[VERIFY\]. Screenshot baselines are diffed in CI where possible; `tauri-driver` handles smoke tests on Linux and Windows.
- **Pass:** no clipping or overflow at any size at or above the minimum; canvases re-render correctly on DPR change; Recharts resizes with the window.

### 11.5 Acceptance criteria

| Requirement | Criterion | Method |
| --- | --- | --- |
| Input timing | Median error ≤ 0.5 ms, p99 ≤ 2 ms (provisional until S1) | Synthetic harness, both platforms |
| Metronome | Click-to-click σ ≤ 0.5 ms over 60 s | Loopback recording |
| Warmup timer | End of 5-min routine within ±20 ms of wall time; no missing or duplicate ticks across pause, resume and skip | Fake-clock unit tests, `OfflineAudioContext` render, loopback |
| Cleanup | After exit, no live `requestAnimationFrame` loop, Worker timer or audio nodes | Unit and leak tests |
| Focus loss | Tap sets void; warmup pauses only if enabled; never auto-resumes | Automated focus events |
| Reduced motion | No animation anywhere under the setting; stills shown | Component tests |
| Data | Export, wipe, import reproduces identical sets | Round-trip test |
| Permissions | Capabilities match the approved list; no root | CI diff, manual run |
| Performance | Handler ≤ 0.05 ms mean; no frame gap over 50 ms during RUNNING in Tier 1 | Instrumented run |
| Copy | Warmup strings pass the lint | CI |
| Scope | No streaks, goals, badges, XP or reminders anywhere | Review checklist |

### 11.6 Acceptance criteria for fingers, patterns and the Rhythm View

| Requirement | Criterion | Method |
| --- | --- | --- |
| Pattern parser | Notation round-trips to a schedule and back; invalid input is rejected with a message; `asa asa asa`, `as as as as`, `a.s` and mixed patterns are covered | Unit tests |
| Note schedule | Note times match g × P + j × P / n within 0.1 ms on the performance timeline and within one sample in an `OfflineAudioContext` render | Unit tests, offline render |
| Matching | Synthetic taps with known offsets recover them within 0.1 ms; WRONG KEY, EXTRA and MISS counts match ground truth | Unit tests |
| Hit Error Bar and live UR | ROLL equals 10 × sample σ of the last 64 offsets to rounding; the bar holds exactly the last 100 ticks; redraw takes at most 8 ms at p95 | Unit tests, instrumented run |
| Press and release | Hold recorded for at least 99.9 % of taps in a 60 s synthetic run; no stuck keys after blur | Synthetic harness |
| Finger stats | A synthetic stream with Key 2 late by 3 ms yields SLOWER for Key 2; a symmetric stream yields BALANCED | Unit tests |
| Key Timeline | Bars match recorded press and release times within one frame; overlaps are outlined correctly | Visual tests |
| Rhythm View performance | No frame over 25 ms at p99 at 12 taps per second in a Tier 1 configuration | Instrumented run |

## 12. Delivery plan and risks

### 12.1 Milestones

| Milestone | Scope | Gate |
| --- | --- | --- |
| **M0 / Spike S1** | Minimal Tauri app with Timing Lab, tap recorder and metronome, run on real Hyprland/CachyOS and Windows 11 | Ratify accuracy targets; decide on isolation headers; confirm the scaling strategy; **if the targets are unreachable, reconsider the shell before building further** |
| M1 | Shell, design system, settings, key binding | Tokens and contrast check pass |
| M2 | Burst mode, report, persistence | Round-trip export passes |
| M3 | Log and trends | 500-set performance test |
| M4 | Drill, calibration | Loopback targets met |
| M5 | Endurance, Blocks | Soak test (10 min) |
| M6 | Warmup | **Routine verified against the video; release gate green** |
| M7 | Packaging, CI, docs | PKGBUILD and NSIS smoke builds |
| M8 | Hardening, Tier 1 and 2 matrix | All acceptance rows pass |

### 12.2 Risks

| ID | Risk | Mitigation |
| --- | --- | --- |
| R1 | WebKitGTK timing or audio is not good enough | S1 gate; Timing Lab; reconsider the shell |
| R2 | Soft text at fractional scales on Linux | §8.4 strategy and documented workaround |
| R3 | GPU rendering issues (blank window, flicker) | Optional safe-rendering entry; Known Issues |
| R4 | AppImage fragility | PKGBUILD is canonical; AppImage is best effort |
| R5 | Reference video not yet verified | Data-driven routine; release gate |
| R6 | Compositor shortcuts swallow bound keys | Key Check and guidance |
| R7 | Loss of history | Export, pinned identifier, read-only fallback |

### 12.3 Milestone amendments (revision 2)

| Milestone | Change |
| --- | --- |
| M2 | Burst set type in all three modes; report with finger cards |
| M4 | Drill set type with the full Rhythm View (highway, key timeline, keystroke feed, hit-error bar, live UR) and calibration |
| **M4b (new)** | Pattern Lab: notation parser, editor, library, step profile |
| M5 | Endurance set type and Blocks, including finger rotation |

## Appendix A. Mapping from the source documents

| Source | Now in |
| --- | --- |
| §1–4 Platform, framework, Arch packaging, Windows | §8, §9 |
| §5–7 Scaling, Hyprland, High-DPI | §2.6, §8.3, §8.4 |
| §8 Keyboard under Wayland | §4.2, §8.5 |
| §9 Timing | §4.3, §5.2, §5.3 |
| §10 Audio compatibility | §5.5 |
| §16.1–16.9 Hand Warmup | §2, §10 |

## Appendix B. Open questions

1. Confirm assumptions A1–A8 (§0.2), especially the three set types (Burst, Drill, Endurance).
2. Which bundle identifier and AUR package name do you want?
3. Should mouse or tablet-button tapping be in scope later?
4. Is a light theme ever wanted, or is Iron & Chalk dark-only for good?
5. Who performs the video verification in §10.1, and by which milestone?

### Added in revision 2

1. Should 1/2 and 1/3 ever use two alternating fingers, or is one finger per set always right?
2. Are LEFT INDEX and RIGHT INDEX the right default finger labels, and will you want more than two lanes later?
3. Should the Hit Error Bar’s guide bands use osu! OD-based windows (as faint guides only, with no judgements) or user-set milliseconds?
4. Is Pattern Lab right as its own rail item, or should it live as a tab inside each mode?
5. A crop of Rewind’s key timeline has arrived (centre cursor, bright past presses, dim upcoming ones). What do its orange, cream, grey and green bars each mean, and can you share the hit-error bar and UR views too?
