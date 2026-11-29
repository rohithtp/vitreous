# Implementation Plan: Calm Technology & Ambient Progress Indicators for Glass Timer

> **Companion Plans:** Builds on the dual-theme Tailwind CSS v4 architecture in [purple-renaissance-theme-plan.md](./purple-renaissance-theme-plan.md) and maintains CDN/offline parity per [tailwind-upgrade-and-maintenance-strategy.md](./tailwind-upgrade-and-maintenance-strategy.md).

---

## Goal

Evolve [timer.html](../timer.html) from a high-frequency millisecond-ticking stopwatch into a **Calm Technology focus timer** grounded in [*Calm Technology and Ambient Progress Indicators: Designing Glanceable Time Perception*](https://rohithtp.github.io/ThoughtsInWords/articles/design/calm-technology-ambient-progress-indicators.html) — shifting routine time awareness into peripheral vision via four pure-web-standard ambient primitives (slowly shifting `oklch()` glass gradient, compositor-only 5s breathing border, edge-hugging `<progress>` horizon hairline, and semantic phase transitions) paired with **on-demand chronometric precision**, **heartbeat-coupled stall escalation**, **thermal/battery calm**, and full **WCAG 2.2 / WAI-ARIA** parity across both **Neon Focus** and **Lilac Calm** themes.

---

## Key Architectural Notes

- **Dual Perception Modes (`Ambient` vs. `Precision`) — Honoring *"Not Universal"***:
  - Keep **Precision** mode available for hard-deadline or sub-second stopwatch workflows, while introducing **Ambient** mode as the default calm focus experience.
  - Persist the active perception mode (`vitreous-view-mode`), session target (`vitreous-target-minutes`), and gentle completion chime preference (`vitreous-chime`) in `localStorage` (bootstrapped synchronously in `<head>` alongside `vitreous-theme` to prevent FOUC and synced across tabs via `storage` events).
- **Determinate Focus Targets + Open-Ended Flow**:
  - Current [timer.html](../timer.html) is an unbounded count-up stopwatch, so `0% → 100%` ambient progress has no denominator.
  - Add lightweight session target presets (`25m` default, `15m`, `45m`, `60m`, custom minutes, and `Open` for classic unbounded stopwatch sessions):
    - **Targeted sessions (`targetDurationMs > 0`)**: Drive `--ambient-progress` (`0 → 1`) across all four ambient primitives with honest milestone phases and gentle completion (+ quiet overtime tracking so users are never jolted mid-sentence).
    - **Open-ended sessions (`targetDurationMs === 0`)**: Communicate calm liveness via the breathing perimeter border and discrete milestone shifts (`15m`, `30m`, `45m`, `60m`) **without** faking a linear percentage bar.
- **Single Peripheral Channel & Thermal Calm**:
  - Eliminate competing animations inside `#timer-card`: freeze the decorative `.animate-blob` circles into static atmospheric mesh layers (no continuous 7s drift) and replace the fast `1.4s` `.running-dot` pulse with a steady status dot so **at most one** ambient animation (the `5s` breathing perimeter border) runs in the viewport.
  - In **Ambient** mode with precision disclosure closed, throttle the timer loop from 60fps `requestAnimationFrame` DOM mutations (`innerHTML` every ~16.6ms) down to a **1 Hz** wall-clock scheduler, promoting to `requestAnimationFrame` only when Precision mode is active or when the user actively inspects sub-second time.
- **Tailwind CSS v4 Sync Contract**:
  - Any additions or removals in `@theme inline` (such as retiring `--animate-blob` / `@keyframes blob` if unused, or adding semantic tokens) **must** be authored in [src/tailwind.input.css](../src/tailwind.input.css) first, then synced into [timer.html](../timer.html) and [vendor/tailwind.css](../vendor/tailwind.css) via `npm run tailwind:build` and verified with `npm run tailwind:check`.
- **Separate Repository for Editorial Article**:
  - Only the `vitreous` workspace is mounted. Section 5.2 provides the drop-in interactive demo callout to apply separately in the `ThoughtsInWords` repository.

---

## 1. Visual & CSS Architecture (Pure Open Web Standards)

**Target files:** [timer.html](../timer.html) (`<head>` bootstrap & `<style>` block) and [src/tailwind.input.css](../src/tailwind.input.css)

### 1.1 Early FOUC-Free Bootstrap (`<head>`)
Extend the synchronous inline `<script>` in `<head>` (lines 9–25) to restore both theme and view mode before first paint:
1. Read `localStorage.getItem('vitreous-view-mode')` inside the existing `try/catch` (`'ambient'` | `'precision'`, defaulting to `'ambient'`).
2. Set `document.documentElement.dataset.viewMode = viewMode` so CSS immediately renders the right resting chrome (ambient phase stage vs. full HUD readout) with zero layout shift.

### 1.2 Typed Custom Property & Perceptually Uniform Glass Drift (`@property` + `oklch()`)
1. Register the typed custom property at the top of the standard `<style>` block so the browser interpolates progress natively without JS `requestAnimationFrame` color math:
   ```css
   @property --ambient-progress {
       syntax: "<number>";
       inherits: true;
       initial-value: 0;
   }
   ```
2. Add `@supports` interpolation-space tokens so older browsers degrade cleanly without invalidating gradients:
   ```css
   :root {
       --in-oklab: ;
       --in-oklch: ;
   }

   @supports (background: linear-gradient(in oklab, white, black)) {
       :root {
           --in-oklab: in oklab;
           --in-oklch: in oklch;
       }
   }
   ```
3. Map `--ambient-progress` (`0 → 1`) to a **theme-harmonized, bounded low-chroma `oklch()` arc** on `#timer-card`:
   - **Hue progression**: Drift monotonically from the theme's Purple Renaissance violet home at `0%` through cool mist/sage at mid-session toward warm daylight amber at `100%` (mirroring natural afternoon light shifts):
     - **Neon Focus (`[data-theme="neon-focus"]`)**:
       - `--ambient-hue: calc(278 - (var(--ambient-progress) * 203));` (`278deg` Electric Violet → `176deg` Cool Mist Teal → `75deg` Warm Amber).
       - Keep surface lightness low (`L: 0.21–0.26`) and chroma bounded (`C: 0.045–0.065`, strictly `>= 0.03` to avoid Chromium's powerless-hue `0deg` magenta tint bug when mixing near-neutrals) over `#121216` so `#f5f3ff` ink stays ≥ 10:1 and `#a1a1aa` muted text stays ≥ 4.5:1 at every stop (`0%`, `50%`, `100%`).
     - **Lilac Calm (`[data-theme="millennial-lilac"]`)**:
       - `--ambient-hue: calc(294 - (var(--ambient-progress) * 219));` (`294deg` Airy Lavender → `184deg` Soft Mist Sage → `75deg` Warm Apricot Amber).
       - Keep surface lightness high (`L: 0.94–0.97`) and chroma gentle (`C: 0.035–0.055`) over `#f3effa` so `#2e1065` Royal Plum ink stays ≥ 11:1 and `#6b5b7b` muted text stays ≥ 4.5:1 across all stops.
   - Smooth transitions on the custom property (`transition: --ambient-progress 1.2s ease-out;`) keep stepped 1 Hz updates imperceptibly fluid.
   - Provide hex/rgba fallback declarations before `oklch()` declarations for legacy browsers, and always use `in oklab` (never `in oklch`) inside `color-mix()` when blending with transparent or neutral tokens.
   - Keep `backdrop-filter: blur(14px)` strictly static on `#timer-card` (never animate blur radius or apply full-viewport blur).

### 1.3 Compositor-Only Breathing Perimeter Border (`5s` Respiratory Cadence)
Replace the static active glow on `#timer-card::before` with a GPU-composited perimeter ring driven exclusively by `opacity` (zero main-thread `border-width` or animated `box-shadow` repaints):
- Set `isolation: isolate` on `#timer-card` and render `#timer-card::before` with `inset: -2px; border-radius: inherit; border: 2px solid oklch(0.68 0.12 var(--ambient-hue) / 0.8); pointer-events: none;`.
- Define explicit state treatments via `data-ambient-state="idle | active | paused | stalled | complete"`:
  - **`idle`**: `opacity: 0;` (zero ambient chrome at rest).
  - **`active`**: `opacity: 0.75;` steady fallback; inside `@media (prefers-reduced-motion: no-preference)`, run `animation: calm-breath 5s ease-in-out infinite;` oscillating smoothly between `opacity: 0.28` and `opacity: 0.84` (12 breaths/min — right in the 10–15 cycles/min resting respiratory band).
  - **`paused`**: Breathing halts immediately (`animation: none`), holding a quiet steady `opacity: 0.45` border so paused state is unmistakable without motion.
  - **`complete`**: Breathing settles smoothly to a warm luminous resting border (`oklch(0.74 0.12 75 / 0.85)`, `animation: none`) for gentle resolution.
  - **`stalled`**: Deliberately breaks calm — `animation: none; opacity: 1; border-style: dashed; border-color: oklch(0.66 0.19 45);` (high-contrast burnt orange/amber alert perimeter).
- Remove continuous `.animate-blob` drift on the two background mesh circles inside `#timer-card` and remove the `1.4s` `@keyframes pulse-dot` on `.running-dot` so no secondary animation competes with the single breathing perimeter channel.

### 1.4 Edge-Hugging Horizon Hairline (Native `<progress>` Element)
Place a native `<progress id="session-progress" max="100" value="0">` flush along the bottom edge of `#timer-card` (`position: absolute; inset-inline: 0; inset-block-end: 0; inline-size: 100%; block-size: 3px;`):
- **Native Accessibility & Non-Color Redundancy (WCAG 1.4.1)**:
  - Uses native `<progress>` (implicit `role="progressbar"`) with `aria-label="Focus session progress"` and dynamically updated `aria-valuetext` (e.g., `"Deep Flow — 45 percent"`).
  - Never sets `tabindex`, never calls `.focus()`, and never places fallback text inside `<progress>`.
  - Automatically mirrors right-to-left under `:dir(rtl)` and exposes determinate fill natively to screen readers and High Contrast mode.
- **Custom Styling Rules**:
  - Reset UA defaults with `appearance: none; border: 0 solid; overflow: clip; background: transparent;`.
  - Style `progress::-webkit-progress-bar` (`background: transparent`) and style `progress::-webkit-progress-value` and `progress::-moz-progress-bar` in **separate rules** (never grouped in one selector list, which invalidates the entire rule) using `background: var(--horizon-fill)` (`oklch(0.66 0.14 var(--ambient-hue))`) with `transition: inline-size 1.0s ease-out;` on WebKit/Blink.
- **Open-Ended Mode Honesty**:
  - When `targetDurationMs === 0` (`Open` mode), apply `hidden` to `#session-progress` rather than running an indeterminate sliding bar alongside the breathing border — honoring **Single Peripheral Channel** and avoiding distracting parallel indeterminate animations.

### 1.5 Motion Safety & High-Contrast / Forced Colors Parity
1. **Replace Blanket `0.01ms` Reduced-Motion Override**:
   - Remove the current global `*, *::before, *::after { transition-duration: 0.01ms !important; }` rule in [timer.html](../timer.html) (lines 492–496), which can cause jarring snaps.
   - Instead, opt in to continuous and spatial motion inside `@media (prefers-reduced-motion: no-preference)` (the `calm-breath` perimeter animation, button scale hover/active micro-transforms, and toast slide transform), while keeping gentle non-motion `color`, `background-color`, and `border-color` transitions active.
   - Under `prefers-reduced-motion: reduce`, `#timer-card[data-ambient-state="active"]::before` remains visibly lit at steady `opacity: 0.78`, and `--ambient-progress` updates without animated motion.
2. **Reinforced Contrast & Forced Colors**:
   - Add `@media (prefers-contrast: more)` to strengthen glass border opacity, muted text contrast, and horizon hairline height (`4px`).
   - Expand `@media (forced-colors: active)` so:
     - `.glass-card` drops `backdrop-filter` and uses `background: Canvas; color: CanvasText; border: 2px solid CanvasText;`.
     - `#timer-card[data-ambient-state="active"]` uses `border: 2px solid Highlight;`.
     - `#timer-card[data-ambient-state="stalled"]` uses `border: 2px dashed Highlight;`.
     - `#session-progress` renders a clear `Highlight` bar against a `CanvasText`-bordered track.

---

## 2. UI Layout, Modes & Progressive Disclosure

**Target file:** [timer.html](../timer.html) (HTML structure inside `<main>`)

### 2.1 Card Header & Compact Mode Controls
Keep the `#timer-card` header uncluttered while giving one-click control over both **Theme** and **Perception Mode**:
- Retain the `Work Session` / subtitle (`Ambient Focus` vs. `Precision Timer`) + `Neon Focus | Lilac Calm` switcher.
- Add a compact pill row right below the header (single horizontal strip, wraps cleanly on narrow mobile viewports):
  1. **Perception Mode Switcher** (`role="group" aria-label="Timer display mode"`):
     - `Ambient` (`data-view-option="ambient"`, default) | `Precision` (`data-view-option="precision"`), using `aria-pressed="true|false"` and minimum 36px touch targets on coarse pointers.
  2. **Session Target Presets** (`role="group" aria-label="Session target duration"`):
     - Compact pills: `15m`, `25m` (default), `45m`, `60m`, `Open`, plus an inline custom-minutes trigger (small numeric `<input type="number" min="1" max="240">` revealed on demand with explicit `<label>`).
     - Changing target while idle updates immediately; changing target mid-session recalculates `--ambient-progress` smoothly without resetting elapsed time.
  3. **Completion Chime Toggle**:
     - Quiet icon+text toggle button (`Chime: Off` / `Chime: On`, `aria-pressed`, defaulting to `Off` so audio never startles unexpectedly).

### 2.2 Ambient Stage vs. Precision HUD (Glanceable Default, Chronometric on Demand)
Transform the central timer display region so it adapts cleanly to `data-view-mode`:

1. **In `Ambient` Mode (Default Resting View)**:
   - **Primary Glanceable Stage**: Instead of ticking `00:00:00.00` digits, display a calm, low-frequency **Semantic Phase Readout**:
     - Eyebrow state badge (icon + text, never color alone): e.g., `Ready`, `In Flow`, `Paused`, `Complete`, or `Attention Needed`.
     - Calm phase headline (`#ambient-phase-label`):
       - **Targeted sessions**:
         - `0%` (idle): `Ready when you are`
         - `0% – 15%`: `Settling In`
         - `15% – 75%`: `Deep Flow`
         - `75% – 99%`: `Closing Stretch`
         - `100%+`: `Session Complete` (quietly notes overtime only inside precision disclosure)
       - **Open-ended sessions**:
         - `0–15m`: `In Flow`
         - `15–30m`: `Steady Rhythm`
         - `30–45m`: `Deep Focus`
         - `45m+`: `Extended Flow`
     - Subtle secondary caption (`#ambient-phase-hint`): e.g., `"25m focus horizon"` or `"Midway through session"` — never ticking second-by-second.
   - **On-Demand Precision Disclosure (`<details id="precision-disclosure">`)**:
     - Placed neatly directly beneath the phase headline; **no heading elements inside `<summary>`** (preserving button semantics across browsers).
     - `<summary>`: `Inspect exact time` (plus keyboard hint `P`).
     - Expanded panel reveals:
       - Exact `#timer-display-ambient` (`HH:MM:SS`, `tabular-nums`) — updated at 1 Hz while open (never millisecond strobe in Ambient mode).
       - Remaining time (or `+MM:SS overtime` once target is passed) and rough completion percentage (`45% of 25m`).
       - Current heartbeat status (`Synced · Active` or recovery prompt if stalled).
     - Also support **Hover / Keyboard Focus Peek** (`pointerenter`/`focusin` on a subtle peek pill or pressing `P` toggles the disclosure cleanly without moving focus unexpectedly).

2. **In `Precision` Mode**:
   - Displays the existing full-size `#timer-display` (`00:00:00.00`, `font-mono tabular-nums`, `role="timer"`) driven at 60fps for workflows that explicitly require chronometric precision.
   - Keeps the subtle bottom horizon `<progress>` hairline synced when a target is selected, without hiding digits.

### 2.3 Honest Stall & Recovery Banner (Hidden Unless Triggered)
Inside `#timer-card` (above Controls), add a compact recovery bar (`#stall-banner`, `hidden` by default, `role="alert"` when revealed):
- Triggered only when the heartbeat watchdog detects a real timing/persistence failure (see Section 3.2) — never decorative.
- Displays a clear warning icon + concise explanation (e.g., `"Timer heartbeat interrupted — elapsed time reconciled"` or `"Could not save state to local storage"`) paired with an explicit recovery button (`Resume Flow` / `Retry Save`).

### 2.4 Keyboard Shortcuts (Zero-Friction Flow)
Bind non-intrusive keyboard shortcuts (ignored whenever focus is inside `<input>`, `<textarea>`, or `<select>`):
- `Space`: Start / Pause timer (when focus is not on another interactive button/link/summary).
- `P`: Toggle On-Demand Precision disclosure (`<details#precision-disclosure>`).
- `M`: Toggle `Ambient` / `Precision` perception mode.
- `Escape`: Collapse On-Demand Precision disclosure back to peripheral calm.

---

## 3. Engine, State Machine & Telemetry Logic

**Target file:** [timer.html](../timer.html) (`<script>` block: `DBManager`, `TimerEngine`, `App`)

### 3.1 Explicit Ambient State Machine
Track a single source-of-truth state on `App` mirrored to `#timer-card[data-ambient-state]`:
```
idle ──(start)──► active ──(pause)──► paused ──(start)──► active
                    │                                        │
                    ├──(elapsed >= target)──► complete       │
                    ├──(heartbeat/DB error)──► stalled ──────┘ (recover)
                    └──(reset)──► idle
```
- `active` → `complete`:
  - Fires once per session (`completedAnnounced = true`) when `targetDurationMs > 0` and `elapsedMs >= targetDurationMs`.
  - Timer continues counting quietly in the background (overtime) so flow isn't violently halted; clicking `SAVE` records the full actual elapsed duration.
  - Plays optional soft Web Audio API sine harmonic chord (two gentle notes at ~440 Hz / 554.37 Hz with a slow 1.8s exponential decay at low gain `0.06`, zero external audio assets) **only** if `chimeEnabled === true`.
  - Announces `"Focus target reached. Session complete."` once via the polite live region.

### 3.2 Dual-Cadence Timer Loop & Heartbeat Watchdog
Refactor `TimerEngine` to support thermal calm and honest liveness:
1. **Adaptive Cadence (`setCadence('ambient' | 'precision')`)**:
   - **`precision` cadence**: Uses `requestAnimationFrame` (existing drift-free `Date.now()` delta math) for crisp `.00` hundredths display.
   - **`ambient` cadence**: Replaces 60fps `rAF` with a drift-corrected `setTimeout` aligned to the next whole second (~1 Hz, `1000 - (elapsed % 1000)` ms), eliminating ~59 unnecessary DOM updates/sec while keeping wall-clock accuracy exact via `Date.now()`.
   - Automatically switches cadence whenever the user switches between `Ambient` and `Precision` modes (and pauses all loops immediately when `pause()` or `reset()` is called).
2. **Heartbeat Watchdog (Anti-"Zombie Breathing")**:
   - Record `lastHeartbeatAt = Date.now()` on every tick and every successful IndexedDB state checkpoint.
   - On `visibilitychange` (returning from sleep or background tab freeze) or via a lightweight 5-second watchdog check while `isRunning`:
     - **Clean tab/sleep catch-up**: Recompute `elapsedMs = (Date.now() - startTime) + elapsedBeforeStart`, sync `--ambient-progress` immediately, and if a >30s suspension occurred, update the disclosure status to note `"Synced after pause in background"` (or transition directly to `complete` if the target passed while away).
     - **Real stall / persistence failure**: If the scheduler misses >15s while the page is visible (`!document.hidden`) OR `DBManager.saveState()` fails consecutively, transition to `data-ambient-state="stalled"`, halt the breathing border immediately, and reveal `#stall-banner` with a recovery action (`Resume` / `Retry`).
   - Also expose a clean internal hook (`window.__vitreousDebug?.simulateStall()` or similar dev-only helper, not exposed in production UI chrome) so the stalled escalation path can be deterministically verified during QA.

### 3.3 Throttled Semantic Screen-Reader Announcements
Implement a centralized `announcePolite(message)` helper backed by a dedicated visually-hidden `<p id="ambient-announcer" class="visually-hidden" role="status" aria-live="polite" aria-atomic="true">`:
- Fires **only** on discrete semantic transitions:
  - Session start (`"Focus session started. Settling in."`)
  - Phase boundary crossings (`"Entered Deep Flow."`, `"Closing stretch — almost complete."`)
  - Completion (`"Focus target reached. Session complete."`)
  - Pause / Reset (`"Timer paused."`, `"Timer reset."`)
  - Session saved (unified with `#toast`, avoiding duplicate double-announcements).
- **Never** fires on per-second ticks or 1% progress changes.
- Uses `#stall-banner` (`role="alert"`) exclusively for genuine stall/storage failure interrupts.

### 3.4 Backward-Compatible IndexedDB Persistence
Preserve `TimerAppDB` v1 (no breaking schema migration needed):
- **`appState` (`runningState`)**: Extend saved snapshot with:
  - `targetDurationMs` (`number`, default `25 * 60 * 1000` or `0` for Open)
  - `completedAnnounced` (`boolean`)
  - `lastPhase` (`string`)
  - Restoring a persisted session computes the exact `--ambient-progress` immediately without re-firing already-announced phase/completion chimes.
- **`sessions` store (`DBManager.saveSession`)**:
  - Extend saved records with optional metadata: `{ timestamp, duration, label: 'Work Session', theme, mode, targetDurationMs }`.
  - In `App.renderHistory()`, display a subtle compact pill for target/mode when present (e.g., `25m goal` or `Ambient` alongside the existing mood preset badge), while legacy sessions without `mode` or `targetDurationMs` continue rendering cleanly without errors.

---

## 4. Mapping Every Article Checklist Item to Concrete Code

| Article Design Checklist Item | Implementation in `timer.html` |
| :--- | :--- |
| **Duration Fit** | Default 25m focus session (`15m`/`25m`/`45m`/`60m`/`Open`); `Precision` mode preserved for short/hard-deadline timing. |
| **Single Peripheral Channel** | Continuous `.animate-blob` & `1.4s` `.running-dot` retired; only the `5s` `#timer-card::before` perimeter breathes; open-ended mode hides determinate `<progress>`. |
| **Respiratory Cadence** | `@keyframes calm-breath` runs at `5s ease-in-out infinite` (12 cycles/min) with restrained `opacity: 0.28 ↔ 0.84`. |
| **On-Demand Precision** | Native `<details id="precision-disclosure">` + hover/focus peek + `P` shortcut reveals exact `HH:MM:SS`, remaining/overtime, and phase on demand. |
| **Heartbeat-Bound Honesty** | `data-ambient-state` coupled to real JS tick + IndexedDB persistence health; missed visible heartbeat or DB failure stops breathing and triggers `stalled` dashed border + recovery bar. |
| **Color-Blind & High-Contrast Parity** | Spatial `<progress>` horizon hairline + semantic phase text + dashed stalled border back up every `oklch()` hue drift; full `prefers-contrast: more` & `forced-colors: active` overrides. |
| **Motion Safety** | Scoped `@media (prefers-reduced-motion: no-preference)` opt-in (replacing blanket `0.01ms !important`), keeping steady active border & non-motion color transitions under `reduce`. |
| **Compositor Hygiene** | Breathing animates `opacity` only on `::before`; `backdrop-filter` stays static; Ambient mode throttles JS ticks to 1 Hz (no 60fps `innerHTML` loop). |
| **Screen-Reader Calm** | Native `<progress>` with semantic `aria-valuetext` + centralized `aria-live="polite"` firing strictly on phase/completion/lifecycle transitions. |

---

## 5. Editorial Cross-Linking, Tailwind Sync & PWA Maintenance

### 5.1 Footer Attribution in `timer.html`
Update the `<footer>` below Past Sessions to credit both *ThoughtsInWords* design essays concisely:
```html
<footer class="w-full max-w-md mt-6 text-center text-xs text-muted leading-relaxed">
    Inspired by
    <a href="https://rohithtp.github.io/ThoughtsInWords/articles/design/purple-design-aesthetic-trends-2026.html"
       target="_blank" rel="noopener noreferrer"
       class="text-accent-text underline underline-offset-4 hover:text-accent-hover transition-colors">
        The Purple Renaissance
    </a>
    &amp;
    <a href="https://rohithtp.github.io/ThoughtsInWords/articles/design/calm-technology-ambient-progress-indicators.html"
       target="_blank" rel="noopener noreferrer"
       class="text-accent-text underline underline-offset-4 hover:text-accent-hover transition-colors">
        Calm Technology &amp; Ambient Progress Indicators
    </a>.
</footer>
```

### 5.2 Interactive Demo Callout in `ThoughtsInWords` (External Repository)
- **Target file (outside this workspace):** `ThoughtsInWords/articles/design/calm-technology-ambient-progress-indicators.md` (under *Engineering Glanceable Cues with Pure Open Web Standards* or *Conclusion*).
- Drop-in callout snippet to apply separately in that repository:
  ```markdown
  > **Live Example:** Experience slowly shifting `oklch()` glass gradients, a compositor-only 5s breathing border, an edge-hugging `<progress>` horizon hairline, and on-demand precision disclosure in [Glass Timer](https://rohithtp.github.io/vitreous/timer.html).
  ```

### 5.3 Build Sync, Service Worker & Docs
1. Update [src/tailwind.input.css](../src/tailwind.input.css) if any `@theme inline` tokens change (e.g., removing unused `--animate-blob` / `@keyframes blob` or adding ambient tokens), then run:
   - `npm run tailwind:build` (syncs `<style type="text/tailwindcss">` in [timer.html](../timer.html) and rebuilds [vendor/tailwind.css](../vendor/tailwind.css))
   - `npm run tailwind:check` (verifies CDN/vendored parity)
2. Bump `CACHE_NAME` in [sw.js](../sw.js) from `'glass-timer-v6'` to `'glass-timer-v7'` so PWA installations refresh the updated `timer.html` and `vendor/tailwind.css`.
3. Update [README.md](../README.md) to document **Ambient Calm Mode**, target presets, on-demand precision disclosure, optional harmonic chime, keyboard shortcuts, and check off completed Roadmap items.

---

## 6. Verification Checklist

1. **Ambient Primitives & Both Themes (`Neon Focus` & `Lilac Calm`)**:
   - Start a short targeted session (e.g., `1m` custom target) in **Ambient** mode and verify smooth `oklch()` glass drift from `0% → 100%`, steady `5s` breathing border, smooth bottom-edge `<progress>` horizon hairline growth, and discrete semantic phase transitions (`Settling In` → `Deep Flow` → `Closing Stretch` → `Session Complete`).
   - Confirm WCAG AA contrast (≥ 4.5:1 body/muted text, ≥ 3:1 borders/hairline) at `0%`, `50%`, and `100%` in **both** `Neon Focus` and `Lilac Calm`.
2. **Progressive Disclosure & Precision Mode**:
   - Confirm zero ticking digits at rest in Ambient mode; open `<details#precision-disclosure>` via click and `P` key to verify exact `HH:MM:SS`, remaining/overtime readout, and phase details, then close with `Escape`.
   - Switch to **Precision** mode (`M` key or pill) and verify full `00:00:00.00` tabular-nums HUD resumes cleanly and persists across reload with zero FOUC.
   - Select `Open` target and verify the determinate `<progress>` hairline is hidden (no fake linear bar) while the breathing border and open-ended milestones work cleanly.
3. **Thermal Calm & Performance (Chrome DevTools)**:
   - Record a Performance trace in **Ambient** mode while running: confirm main-thread JS fires at ~1 Hz (not 60fps `rAF`), paint flashing shows zero continuous repaints on `#timer-card`, and `calm-breath` runs exclusively on the GPU compositor (`opacity`).
4. **Heartbeat Escalation & Persistence**:
   - Trigger the stall state via the debug verification hook (and test tab-sleep catch-up): verify breathing stops immediately, dashed high-contrast border appears, `role="alert"` recovery banner is announced, and clicking recovery restores calm `active` state.
   - Reload mid-session and verify IndexedDB restores elapsed time, target duration, and `--ambient-progress` accurately without duplicate completion announcements; save a session and confirm legacy + new history rows render cleanly.
5. **Accessibility & Offline Resilience**:
   - Test with `prefers-reduced-motion: reduce` (no continuous breathing animation, steady active border preserved, non-motion color transitions intact).
   - Test with `forced-colors: active` and `prefers-contrast: more` (clear system borders, visible `<progress>` fill, dashed stalled border).
   - Inspect screen-reader / accessibility tree output: confirm `<progress>` exposes `valuetext`, `aria-live="polite"` fires only on semantic milestones (never per second), and full keyboard operability (`Tab`, `Space`, `P`, `M`, `Escape`).
   - Run `npm run tailwind:check` and test offline / blocked-CDN loading to verify `vendor/tailwind.css` parity.
