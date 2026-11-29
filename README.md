# Glass Timer

A **Calm Technology** focus & rest timer built with Vanilla JavaScript, Tailwind CSS v4, and IndexedDB, featuring ambient progress indicators, on-demand chronometric precision, a dual-preset Purple Renaissance Glassmorphism aesthetic, and robust offline-first persistence. No build step required — open [timer.html](timer.html) directly in any modern browser.

![License](https://img.shields.io/badge/license-MIT-blue.svg)

## ✨ Features

### 🎨 Design & Calm Technology UX
- **Ambient Calm Mode (Default) & Precision Mode**: Shift routine time awareness into peripheral vision with four pure-web-standard ambient cues — a slowly drifting `oklch()` glass surface (`@property --ambient-progress`), a compositor-only `5s` respiratory breathing perimeter border (12 breaths/min), an edge-hugging native `<progress>` horizon hairline, and calm semantic phase headlines (`Settling In` → `Deep Flow` → `Closing Stretch` → `Session Complete`). Switch to **Precision** mode anytime for full `00:00:00.00` chronometric digits.
- **Dedicated Rest / Break Mode**: Toggle between **Focus** (`15m`, `25m`, `45m`, `60m`, `Open`, or custom `1–240m`) and **Rest** (`5m`, `10m`, `15m`, `Open`, or custom `1–240m`) sessions. Rest sessions respect your chosen theme while shifting to a gentler cool-sage → soft-lavender ambient arc with calm phases (`Unwinding` → `Deep Rest` → `Returning` → `Rest Complete`), one-click post-session transitions (`Save & Start 5m Rest`), and `Rest Session` logging in history.
- **On-Demand Precision Disclosure**: Expand **Inspect exact time** (`<details>` or press `P`, collapse with `Escape`, or hover/focus to peek) to inspect exact `HH:MM:SS`, remaining/overtime readout, and heartbeat sync status without continuous visual noise.
- **Optional Harmonic Completion Chime**: Opt-in Web Audio API gentle two-note sine chord (`Chime: Off` by default) with zero external audio assets.
- **Purple Renaissance Dual-Theme System**: Switch instantaneously (zero FOUC, cross-tab sync) between **Neon Focus** (dark) and **Lilac Calm** (light) with WCAG AA contrast verified across `0%`, `50%`, and `100%` ambient stops.
- **Accessible & Motion-Safe**: Semantic landmarks, native `<progress>` with dynamic `aria-valuetext`, centralized throttled `aria-live="polite"` milestone announcements, opt-in `@media (prefers-reduced-motion: no-preference)` motion, `@media (prefers-contrast: more)`, and full `@media (forced-colors: active)` support.
- **Session History**: Recorded sessions display frosted cards with a left accent rail (violet for Work, sage-teal for Rest), theme mood badge, target goal, and mode pills.

### ⚙️ Technical Core
- **Adaptive Dual-Cadence Engine (Thermal Calm)**: Runs a drift-corrected **1 Hz** `setTimeout` scheduler in Ambient mode (avoiding 60fps `requestAnimationFrame` DOM mutations) and promotes to 60fps `requestAnimationFrame` only in Precision mode — always backed by wall-clock `Date.now()` deltas.
- **Heartbeat Watchdog & Honest Escalation**: Couples the breathing border to real scheduler and IndexedDB health. Cleanly reconciles background tab suspensions on `visibilitychange`, and breaks calm with a dashed alert border and `role="alert"` recovery banner if a visible stall or storage error occurs.
- **State Persistence**:
  - **Auto-Resume**: Closing or refreshing the tab mid-session restores elapsed time, active session type (`Focus`/`Rest`), target horizon, and exact `--ambient-progress` without re-triggering already-announced completion chimes.
  - **IndexedDB**: Backward-compatible `TimerAppDB` v1 storing session history and running state.
- **Resilient Asset Loading (Tailwind CSS v4)**: Loads pinned `@tailwindcss/browser@4.3.5` asynchronously with `@theme inline` tokens and automatically falls back to the version-matched precompiled `vendor/tailwind.css` if the CDN fails, returns a 200 proxy block page, or times out. Self-hosted fonts (`vendor/fonts.css`) and service worker (`sw.js`) ensure full offline rendering.

## 🚀 Usage

1. **Running the App**:
   - Open [timer.html](timer.html) in any modern web browser (Chrome, Edge, Firefox, Safari).
   - No build step or server required.

2. **Modes & Controls**:
   - **Focus | Rest**: Toggle between Work Sessions and Rest Sessions (shortcut: `R`).
   - **Ambient | Precision**: Toggle between peripheral calm cues and full hundredths-of-a-second HUD (shortcut: `M`).
   - **Target Presets**: Choose a preset horizon (`15m`/`25m`/`45m`/`60m`/`Open` for Focus; `5m`/`10m`/`15m`/`Open` for Rest) or set a custom duration (`1–240` min).
   - **Chime**: Toggle the optional gentle completion chime (`Off` by default).
   - **Theme Presets**: Switch between **Neon Focus** and **Lilac Calm** (synced across tabs).
   - **Timer Controls**: **START / PAUSE** (`Space`), **RESET**, and **SAVE**.
   - **On-Demand Precision**: Click **Inspect exact time** or press `P` to expand exact time, remaining/overtime, and heartbeat status (`Escape` to collapse).

3. **History**:
   - The "Past Sessions" panel logs both **Work Sessions** and **Rest Sessions** in IndexedDB alongside theme, target, and view mode metadata.

## 🔮 Roadmap

To take this project further, the following features are planned or recommended:

- ~~**PWA Support**~~: ✅ Implemented — installable as a native app with full offline support via service worker.
- ~~**Theming**~~: ✅ Implemented — dual Purple Renaissance presets (**Neon Focus** & **Lilac Calm**) with FOUC-free persistence, cross-tab sync, and WCAG AA contrast.
- ~~**Multiple Modes**~~: ✅ Implemented — dedicated **Focus** & **Rest** sessions with preset/custom horizons, **Ambient** & **Precision** perception modes, and open-ended sessions.
- ~~**Sound Effects**~~: ✅ Implemented — optional gentle Web Audio API harmonic completion chime.
- **Data Export**: Functionality to export session history as `CSV` or `JSON` for analysis.
- **Task Association**: Ability to tag specific sessions to named tasks or projects.

## 🛠️ Technology Stack

- **HTML5**: Semantic landmarks and ARIA-annotated interactive controls.
- **Tailwind CSS v4 (Browser CDN + Vendored CLI Build)**: CSS-first `@theme inline` tokens with automated CDN/offline synchronization (`npm run tailwind:build` / `npm run tailwind:check`).
- **Vanilla JavaScript (ES6+)**: Core logic (Classes, Async/Await).
- **IndexedDB**: Browser-native NoSQL database.
- **Web App Manifest + Service Worker**: PWA support for offline use and installability.
- **Self-hosted Fonts**: Inter & JetBrains Mono vendored under `vendor/fonts/` (no external font CDN).

---
*Created as a single-file demonstration of modern web capabilities.*
