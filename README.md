[gym-plan-tracker madrahym.html](https://github.com/user-attachments/files/35657493/gym-plan-tracker.madrahym.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GYM Plan Tracker 🗿</title>
  <style>
:root {
  --bg: #0d1017;
  --surface: #151a24;
  --surface-2: #1c2331;
  --surface-hover: #222b3c;
  --border: rgba(255, 255, 255, 0.08);
  --border-strong: rgba(255, 255, 255, 0.16);
  --text: #f3f5f9;
  --text-muted: #9aa4b8;
  --accent: #ff6b4a;
  --accent-soft: rgba(255, 107, 74, 0.16);
  --accent-2: #38bdf8;
  --success: #22c55e;
  --success-soft: rgba(34, 197, 94, 0.16);
  --radius: 16px;
  --radius-sm: 10px;
  --shadow: 0 12px 32px rgba(0, 0, 0, 0.35);
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Inter", "Segoe UI", Roboto, sans-serif;
  background: radial-gradient(circle at top right, #1b2234 0%, var(--bg) 55%);
  color: var(--text);
  min-height: 100vh;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

.app-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: 24px 18px 88px;
}

/* Header */
.top-header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 22px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 14px;
}

.brand-badge {
  width: 48px;
  height: 48px;
  border-radius: 14px;
  background: linear-gradient(135deg, var(--accent), #ff944d);
  display: grid;
  place-items: center;
  font-size: 24px;
  box-shadow: 0 8px 20px rgba(255, 107, 74, 0.3);
}

.brand h1 {
  font-size: 1.45rem;
  font-weight: 800;
  letter-spacing: -0.02em;
}

.brand p {
  font-size: 0.88rem;
  color: var(--text-muted);
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.btn {
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text);
  padding: 9px 14px;
  border-radius: var(--radius-sm);
  font-size: 0.86rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s ease, border-color 0.15s ease, transform 0.1s ease;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.btn:hover {
  background: var(--surface-2);
  border-color: var(--border-strong);
}

.btn:active {
  transform: scale(0.98);
}

.btn-accent {
  background: var(--accent);
  border-color: transparent;
  color: #fff;
}

.btn-accent:hover {
  background: #ff5733;
}

.btn-ghost {
  background: transparent;
}

/* Day Navigation */
.day-tabs {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin-bottom: 18px;
}

.day-tab {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 14px 16px;
  text-align: left;
  cursor: pointer;
  color: var(--text);
  transition: all 0.18s ease;
  position: relative;
  overflow: hidden;
}

.day-tab:hover {
  background: var(--surface-2);
  border-color: var(--border-strong);
}

.day-tab.active {
  background: linear-gradient(180deg, rgba(255, 107, 74, 0.14), rgba(21, 26, 36, 0.95));
  border-color: rgba(255, 107, 74, 0.6);
  box-shadow: 0 8px 24px rgba(255, 107, 74, 0.12);
}

.day-tab-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 4px;
}

.day-label {
  font-size: 0.78rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--accent);
  font-weight: 700;
}

.day-count {
  font-size: 0.78rem;
  color: var(--text-muted);
  font-weight: 600;
}

.day-title {
  font-size: 1.02rem;
  font-weight: 700;
}

.day-progress-bar {
  margin-top: 10px;
  height: 5px;
  background: rgba(255, 255, 255, 0.08);
  border-radius: 999px;
  overflow: hidden;
}

.day-progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--accent), var(--success));
  border-radius: 999px;
  transition: width 0.25s ease;
}

/* Filter & Timer Bar */
.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 20px;
  padding: 12px 14px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
}

.filter-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.pill {
  border: 1px solid var(--border);
  background: var(--surface-2);
  color: var(--text-muted);
  padding: 6px 12px;
  border-radius: 999px;
  font-size: 0.82rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.15s ease;
}

.pill:hover {
  color: var(--text);
  border-color: var(--border-strong);
}

.pill.active {
  background: var(--accent-soft);
  color: var(--accent);
  border-color: rgba(255, 107, 74, 0.45);
}

.timer-box {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.timer-display {
  font-variant-numeric: tabular-nums;
  font-size: 1rem;
  font-weight: 800;
  min-width: 58px;
  text-align: center;
  padding: 6px 10px;
  border-radius: 8px;
  background: var(--bg);
  border: 1px solid var(--border);
  color: var(--accent-2);
}

.timer-display.done {
  color: var(--success);
  border-color: rgba(34, 197, 94, 0.5);
}

/* Exercise Grid */
.muscle-section {
  margin-bottom: 28px;
}

.muscle-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid var(--border);
}

.muscle-heading h2 {
  font-size: 1.05rem;
  font-weight: 700;
  display: flex;
  align-items: center;
  gap: 8px;
}

.muscle-badge {
  font-size: 0.74rem;
  padding: 3px 9px;
  border-radius: 999px;
  background: var(--surface-2);
  color: var(--text-muted);
  font-weight: 600;
}

.exercise-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 16px;
}

.exercise-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transition: border-color 0.18s ease, transform 0.18s ease;
}

.exercise-card:hover {
  border-color: var(--border-strong);
}

.exercise-card.completed {
  border-color: rgba(34, 197, 94, 0.45);
  background: linear-gradient(180deg, rgba(34, 197, 94, 0.06), var(--surface));
}

.exercise-media {
  position: relative;
  background: #10141d;
  aspect-ratio: 16 / 10;
  overflow: hidden;
  cursor: pointer;
  border-bottom: 1px solid var(--border);
}

.exercise-media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.25s ease;
}

.exercise-media:hover img {
  transform: scale(1.03);
}

.media-tag {
  position: absolute;
  top: 10px;
  left: 10px;
  background: rgba(13, 16, 23, 0.82);
  backdrop-filter: blur(6px);
  border: 1px solid var(--border);
  color: var(--text);
  font-size: 0.72rem;
  font-weight: 700;
  padding: 4px 9px;
  border-radius: 999px;
}

.zoom-hint {
  position: absolute;
  bottom: 10px;
  right: 10px;
  background: rgba(13, 16, 23, 0.82);
  border: 1px solid var(--border);
  color: var(--text-muted);
  font-size: 0.72rem;
  font-weight: 600;
  padding: 4px 8px;
  border-radius: 8px;
}

.exercise-body {
  padding: 15px 16px 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  flex: 1;
}

.exercise-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
}

.exercise-name {
  font-size: 1.02rem;
  font-weight: 700;
  line-height: 1.3;
}

.exercise-target {
  font-size: 0.84rem;
  color: var(--accent);
  font-weight: 600;
  margin-top: 3px;
}

.done-toggle {
  flex-shrink: 0;
  width: 30px;
  height: 30px;
  border-radius: 9px;
  border: 1.5px solid var(--border-strong);
  background: var(--surface-2);
  color: transparent;
  display: grid;
  place-items: center;
  cursor: pointer;
  font-size: 15px;
  transition: all 0.15s ease;
}

.done-toggle.checked {
  background: var(--success);
  border-color: var(--success);
  color: #07130b;
  font-weight: 900;
}

.cues-box {
  font-size: 0.83rem;
  color: var(--text-muted);
  background: rgba(255, 255, 255, 0.025);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  padding: 9px 11px;
}

.cues-box strong {
  color: var(--text);
}

/* Set Rows */
.sets-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-top: auto;
}

.set-row {
  display: grid;
  grid-template-columns: 54px 1fr 1fr 34px;
  gap: 7px;
  align-items: center;
}

.set-num {
  font-size: 0.78rem;
  font-weight: 700;
  color: var(--text-muted);
}

.set-input {
  width: 100%;
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 8px;
  color: var(--text);
  padding: 6px 8px;
  font-size: 0.82rem;
  outline: none;
}

.set-input:focus {
  border-color: var(--accent);
}

.set-check {
  width: 32px;
  height: 30px;
  border-radius: 8px;
  border: 1px solid var(--border-strong);
  background: var(--surface-2);
  color: transparent;
  cursor: pointer;
  font-weight: 800;
  transition: all 0.15s ease;
}

.set-check.checked {
  background: var(--success-soft);
  border-color: var(--success);
  color: var(--success);
}

.card-footer-actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  padding-top: 4px;
}

.link-btn {
  background: none;
  border: none;
  color: var(--accent-2);
  font-size: 0.82rem;
  font-weight: 600;
  cursor: pointer;
  padding: 2px 0;
}

.link-btn:hover {
  text-decoration: underline;
}

/* Modal */
.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(6, 8, 13, 0.8);
  backdrop-filter: blur(6px);
  display: none;
  align-items: center;
  justify-content: center;
  padding: 18px;
  z-index: 100;
}

.modal-backdrop.open {
  display: flex;
}

.modal-card {
  width: 100%;
  max-width: 720px;
  max-height: 92vh;
  overflow-y: auto;
  background: var(--surface);
  border: 1px solid var(--border-strong);
  border-radius: 20px;
  box-shadow: var(--shadow);
}

.modal-media {
  background: #0e121b;
  border-bottom: 1px solid var(--border);
  max-height: 380px;
  overflow: hidden;
  display: grid;
  place-items: center;
}

.modal-media img {
  width: 100%;
  height: auto;
  max-height: 380px;
  object-fit: contain;
}

.modal-content {
  padding: 20px 22px 24px;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
  margin-bottom: 14px;
}

.modal-header h3 {
  font-size: 1.25rem;
  font-weight: 800;
}

.modal-sub {
  color: var(--accent);
  font-weight: 600;
  font-size: 0.9rem;
  margin-top: 2px;
}

.modal-steps {
  display: grid;
  gap: 10px;
  margin-top: 12px;
}

.modal-step {
  background: var(--surface-2);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 11px 13px;
  font-size: 0.9rem;
}

.modal-step strong {
  display: block;
  margin-bottom: 3px;
  color: var(--accent-2);
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.powered-badge {
  position: fixed;
  right: 16px;
  bottom: 16px;
  z-index: 40;
  pointer-events: none;
  padding: 7px 12px;
  border-radius: 999px;
  background: rgba(21, 26, 36, 0.85);
  backdrop-filter: blur(8px);
  border: 1px solid var(--border-strong);
  color: var(--text-muted);
  font-size: 0.76rem;
  font-weight: 600;
  letter-spacing: 0.02em;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.35);
}

.powered-badge span {
  color: var(--accent);
  font-weight: 700;
}

@media (max-width: 740px) {
  .day-tabs {
    grid-template-columns: 1fr;
  }
  .exercise-grid {
    grid-template-columns: 1fr;
  }
  .powered-badge {
    right: 12px;
    bottom: 12px;
    font-size: 0.72rem;
  }
}
  </style>
</head>
<body>
  <div class="app-shell">
    <header class="top-header">
      <div class="brand">
        <div class="brand-badge">🗿</div>
        <div>
          <h1>GYM Plan Tracker</h1>
          <p>3-Day Split · Visual Form Guide &amp; Set Logger</p>
        </div>
      </div>

      <div class="header-actions">
        <button class="btn" id="clearChecksBtn" title="Uncheck sets for a new session while keeping your logged weights">
          ↻ New Session (Keep Weights)
        </button>
        <button class="btn btn-ghost" id="resetDayBtn" title="Clear all checks and weights for the current day">
          Reset Day
        </button>
      </div>
    </header>

    <section class="day-tabs" id="dayTabs" aria-label="Workout Days"></section>

    <section class="toolbar">
      <div class="filter-pills" id="filterPills"></div>

      <div class="timer-box" aria-label="Rest Timer">
        <span style="font-size: 0.8rem; color: var(--text-muted); font-weight: 600;">Rest Timer</span>
        <div class="timer-display" id="timerDisplay">00:00</div>
        <button class="btn" data-timer="60">60s</button>
        <button class="btn" data-timer="90">90s</button>
        <button class="btn" data-timer="120">120s</button>
        <button class="btn btn-ghost" id="timerStopBtn">Stop</button>
      </div>
    </section>

    <main id="workoutContainer"></main>
  </div>

  <!-- Exercise Detail Modal -->
  <div class="modal-backdrop" id="exerciseModal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal-card">
      <div class="modal-media">
        <img id="modalImg" src="" alt="" />
      </div>
      <div class="modal-content">
        <div class="modal-header">
          <div>
            <h3 id="modalTitle"></h3>
            <div class="modal-sub" id="modalMeta"></div>
          </div>
          <button class="btn" id="modalCloseBtn">✕ Close</button>
        </div>
        <div id="modalMuscles" style="font-size: 0.88rem; color: var(--text-muted);"></div>
        <div class="modal-steps" id="modalSteps"></div>
      </div>
    </div>
  </div>

  <div class="powered-badge">Powered by <span>Malix Rahym</span></div>

  <script>
window.GYM_PLAN = [
  {
    id: "day1",
    dayLabel: "Day 1",
    title: "Chest & Triceps",
    emoji: "💪",
    groups: [
      {
        name: "Chest",
        exercises: [
          {
            id: "smith-incline-press",
            name: "Smith Machine Bench Press (30–45°)",
            sets: 4,
            reps: "8–10 reps",
            restSec: 120,
            muscles: "Upper Chest, Front Delts, Triceps",
            quickCue: "Set bench to 30–45°, tuck elbows ~45°, lower bar to upper chest just below collarbone.",
            steps: [
              { label: "Setup", text: "Angle the bench at 30–45° inside the Smith machine so the bar travels directly over your upper chest." },
              { label: "Lower", text: "Pin your shoulder blades back and down, then lower the bar under control (2–3 sec) until it lightly touches your upper chest." },
              { label: "Press", text: "Drive feet into the floor and press smoothly up without slamming the bar into lockout." }
            ]
          },
          {
            id: "seated-machine-flies",
            name: "Seated Machine Flies",
            sets: 3,
            reps: "12 reps",
            restSec: 75,
            muscles: "Mid Chest (Pectoralis Major)",
            quickCue: "Keep chest proud, slight bend in elbows, sweep arms together as if hugging a barrel.",
            steps: [
              { label: "Setup", text: "Adjust seat height so handles align with mid-chest. Keep shoulder blades pinned against the pad." },
              { label: "Squeeze", text: "Bring handles together in a wide arc using your chest—avoid shrugging your shoulders." },
              { label: "Stretch", text: "Control the return until you feel a deep stretch across the chest without letting shoulders roll forward." }
            ]
          },
          {
            id: "hammer-chest-press",
            name: "Hammer Chest Bench Press",
            sets: 3,
            reps: "12 reps",
            restSec: 90,
            muscles: "Mid/Lower Chest, Triceps",
            quickCue: "Handles at mid-chest height, keep elbows slightly below shoulders, press smoothly.",
            steps: [
              { label: "Setup", text: "Adjust seat so the handles sit at lower-to-mid chest height. Plant feet firmly." },
              { label: "Drive", text: "Push through the heel of your palms while keeping your back and shoulders pressed into the seat." },
              { label: "Return", text: "Lower slowly back to a full chest stretch before starting the next rep." }
            ]
          }
        ]
      },
      {
        name: "Triceps",
        exercises: [
          {
            id: "overhead-rope-tricep",
            name: "Overhead Rope Tricep Extension",
            sets: 3,
            reps: "12 reps",
            restSec: 75,
            muscles: "Triceps (Long Head)",
            quickCue: "Keep elbows pointed forward and locked in place; stretch deep behind your head.",
            steps: [
              { label: "Setup", text: "Face away from a low/mid cable pulley in a staggered stance, leaning slightly forward with elbows overhead." },
              { label: "Stretch", text: "Let the rope pull your forearms back behind your head while keeping upper arms still." },
              { label: "Extend", text: "Extend elbows cleanly forward/up and slightly flare the rope ends apart at lockout." }
            ]
          },
          {
            id: "tricep-rope-pushdown",
            name: "Tricep Rope Pushdowns",
            sets: 3,
            reps: "12 reps",
            restSec: 60,
            muscles: "Triceps (Lateral & Medial Heads)",
            quickCue: "Pin elbows at your ribs, push down and pull the rope apart at the bottom.",
            steps: [
              { label: "Setup", text: "Stand tall with a slight forward hinge, holding the rope at chest height with elbows tucked to your sides." },
              { label: "Push", text: "Lock upper arms in place and press the rope downward, splitting the ends outward past your thighs." },
              { label: "Control", text: "Return until forearms are just above parallel without letting elbows drift forward." }
            ]
          }
        ]
      }
    ]
  },
  {
    id: "day2",
    dayLabel: "Day 2",
    title: "Back & Biceps",
    emoji: "💪",
    groups: [
      {
        name: "Back",
        exercises: [
          {
            id: "barbell-bent-over-row",
            name: "Barbell Bent Over Rows",
            sets: 4,
            reps: "10 reps",
            restSec: 120,
            muscles: "Lats, Rhomboids, Mid Traps, Rear Delts",
            quickCue: "Hinge at ~45°, keep spine neutral, pull bar toward lower ribs/navel with elbows back.",
            steps: [
              { label: "Setup", text: "Grip just outside shoulder width, unlock knees, and hinge hips back until torso is ~45° with a flat back." },
              { label: "Row", text: "Drive elbows back toward your hips to pull the bar into your lower stomach/ribs." },
              { label: "Lower", text: "Lower the bar under control to full arm extension without rounding your lower back." }
            ]
          },
          {
            id: "lat-pulldown",
            name: "Lat Pulldowns",
            sets: 3,
            reps: "12 reps",
            restSec: 90,
            muscles: "Lats, Teres Major, Biceps",
            quickCue: "Slight lean back, pull elbows down toward your pockets until bar reaches upper chest.",
            steps: [
              { label: "Setup", text: "Lock knees under the pad, grip slightly wider than shoulders, and let lats stretch at the top." },
              { label: "Pull", text: "Depress shoulders first, then drive elbows straight down until the bar touches upper chest." },
              { label: "Return", text: "Reach smoothly back overhead for a full lat stretch on every rep." }
            ]
          },
          {
            id: "narrow-seated-row",
            name: "Narrow Grip Seated Rows",
            sets: 3,
            reps: "12 reps",
            restSec: 90,
            muscles: "Mid Back, Lats, Rhomboids",
            quickCue: "Stay tall without swinging; pull the V-handle into your lower sternum and squeeze.",
            steps: [
              { label: "Setup", text: "Brace feet on the platform with knees slightly bent and torso upright." },
              { label: "Row", text: "Pull the narrow V-handle toward your lower chest/upper abs while squeezing shoulder blades together." },
              { label: "Stretch", text: "Let your shoulders protract forward gently at full extension without rounding your lower back." }
            ]
          },
          {
            id: "standing-cable-pullover",
            name: "Standing Cable Pullover",
            sets: 3,
            reps: "12 reps",
            restSec: 75,
            muscles: "Lats, Serratus, Rear Delts",
            quickCue: "Keep arms nearly straight (soft elbow bend) and sweep the bar down in an arc to your thighs.",
            steps: [
              { label: "Setup", text: "Attach a straight bar or rope to a high pulley, step back, and hinge slightly at the hips." },
              { label: "Sweep", text: "Lock elbow angle and pull downward using your lats until hands reach your thighs." },
              { label: "Stretch", text: "Raise arms slowly overhead until you feel a strong lat stretch." }
            ]
          },
          {
            id: "dumbbell-shrugs",
            name: "Dumbbell Shrugs",
            sets: 3,
            reps: "12 reps",
            restSec: 60,
            muscles: "Upper Traps",
            quickCue: "Elevate shoulders straight up toward your ears (don't roll them) and pause 1 sec at the top.",
            steps: [
              { label: "Setup", text: "Stand tall holding heavy dumbbells at your sides with arms relaxed and slightly angled in." },
              { label: "Shrug", text: "Pull shoulders straight up toward your ears and hold the peak squeeze for 1 full second." },
              { label: "Lower", text: "Lower slowly all the way down to stretch the upper traps." }
            ]
          }
        ]
      },
      {
        name: "Biceps",
        exercises: [
          {
            id: "preacher-curls",
            name: "Preacher Curls (EZ Bar or Machine)",
            sets: 3,
            reps: "10 reps",
            restSec: 75,
            muscles: "Biceps (Short Head), Brachialis",
            quickCue: "Keep backs of upper arms glued to the pad; control the bottom stretch without bouncing.",
            steps: [
              { label: "Setup", text: "Tuck armpits comfortably over the top of the preacher pad with elbows aligned to the machine pivot." },
              { label: "Curl", text: "Curl smoothly up without lifting your elbows off the pad or leaning back." },
              { label: "Lower", text: "Lower for 2–3 seconds to near full extension to load the stretched bicep safely." }
            ]
          },
          {
            id: "hammer-curls",
            name: "Hammer Curls",
            sets: 3,
            reps: "12 reps (each arm)",
            restSec: 60,
            muscles: "Brachialis, Brachioradialis (Forearms), Biceps",
            quickCue: "Neutral palms-facing-in grip; keep elbows pinned at your sides with zero body swing.",
            steps: [
              { label: "Setup", text: "Hold dumbbells at your sides with thumbs pointing forward (neutral grip)." },
              { label: "Curl", text: "Curl one arm (or both) up toward shoulder height while keeping upper arms stationary." },
              { label: "Control", text: "Lower slowly back to full extension before switching or starting the next rep." }
            ]
          }
        ]
      }
    ]
  },
  {
    id: "day3",
    dayLabel: "Day 3",
    title: "Legs, Shoulders, Abs & Forearms",
    emoji: "🦵",
    groups: [
      {
        name: "Legs",
        exercises: [
          {
            id: "leg-press",
            name: "Leg Press",
            sets: 3,
            reps: "12 reps",
            restSec: 120,
            muscles: "Quads, Glutes, Adductors",
            quickCue: "Keep lower back glued to the pad; lower deep until knees track toward chest without hips lifting.",
            steps: [
              { label: "Setup", text: "Place feet shoulder-width apart near the middle of the sled, toes slightly turned out." },
              { label: "Lower", text: "Bend knees until thighs are close to torso—stop just before your lower back rounds off the seat." },
              { label: "Drive", text: "Push evenly through mid-foot and heel without hyperextending knees at the top." }
            ]
          },
          {
            id: "leg-extension",
            name: "Leg Extension",
            sets: 3,
            reps: "12 reps",
            restSec: 75,
            muscles: "Quadriceps",
            quickCue: "Align knees with the machine pivot, pause 1 sec at full extension, lower slowly.",
            steps: [
              { label: "Setup", text: "Adjust backrest so knees align with the pivot axis and pad rests just above your ankles." },
              { label: "Extend", text: "Kick up smoothly to full knee extension and squeeze quads hard for 1 second." },
              { label: "Lower", text: "Control the weight down for 2 seconds without letting plates slam." }
            ]
          },
          {
            id: "leg-curl",
            name: "Leg Curl",
            sets: 3,
            reps: "12 reps",
            restSec: 75,
            muscles: "Hamstrings",
            quickCue: "Keep hips pressed into the seat/pad; pull heels all the way toward glutes.",
            steps: [
              { label: "Setup", text: "Align knees with the machine hinge and secure the lap/ankle pads snugly." },
              { label: "Curl", text: "Drive heels back/down as far as range allows without lifting your hips." },
              { label: "Stretch", text: "Return slowly until hamstrings are fully lengthened." }
            ]
          },
          {
            id: "seated-calf-raise",
            name: "Seated Calf Raises",
            sets: 3,
            reps: "12 reps",
            restSec: 60,
            muscles: "Calves (Soleus)",
            quickCue: "Pause 2 seconds at the bottom stretch (no bouncing!) and drive up onto big toes.",
            steps: [
              { label: "Setup", text: "Place balls of your feet on the block with the pad resting securely above your knees." },
              { label: "Stretch", text: "Lower heels all the way down and hold the stretch for 1–2 seconds to kill momentum." },
              { label: "Raise", text: "Press up high onto the balls of your feet and squeeze at the top." }
            ]
          }
        ]
      },
      {
        name: "Shoulders",
        exercises: [
          {
            id: "front-db-raise",
            name: "Front Dumbbell Raises",
            sets: 3,
            reps: "12 reps",
            restSec: 60,
            muscles: "Anterior (Front) Delts",
            quickCue: "Raise dumbbells to eye/shoulder height with soft elbows; avoid swinging your torso.",
            steps: [
              { label: "Setup", text: "Stand tall with dumbbells in front of thighs, palms facing you or slightly inward." },
              { label: "Raise", text: "Lift smoothly up to shoulder/eye height with minimal elbow bend and core braced." },
              { label: "Lower", text: "Lower slowly under control back to thigh level." }
            ]
          },
          {
            id: "lateral-raise",
            name: "Lateral Raises",
            sets: 3,
            reps: "12 reps",
            restSec: 60,
            muscles: "Lateral (Side) Delts",
            quickCue: "Lead with elbows/pinkies slightly up, sweep arms out to ~30° forward of your torso.",
            steps: [
              { label: "Setup", text: "Stand with a slight forward lean, dumbbells just outside your hips." },
              { label: "Sweep", text: "Push dumbbells outward (not just up) to shoulder level—imagine pouring water slightly." },
              { label: "Lower", text: "Resist gravity on the way down for 2 seconds; avoid shrugging traps." }
            ]
          }
        ]
      },
      {
        name: "Abs",
        exercises: [
          {
            id: "bicycle-crunches",
            name: "Bicycle Crunches",
            sets: 3,
            reps: "20 reps (10 each side)",
            restSec: 45,
            muscles: "Rectus Abdominis, Obliques",
            quickCue: "Rotate your ribcage toward the opposite knee—don't pull on your neck.",
            steps: [
              { label: "Setup", text: "Lie on your back with lower spine pressed to the floor, fingertips lightly behind ears." },
              { label: "Twist", text: "Bring opposite shoulder blade off the floor toward the bent knee while extending the other leg low." },
              { label: "Pace", text: "Move deliberately—1 full second per side beats rushing." }
            ]
          },
          {
            id: "russian-twists",
            name: "Russian Twists",
            sets: 3,
            reps: "20 reps (10 each side)",
            restSec: 45,
            muscles: "Obliques, Transverse Abdominis",
            quickCue: "Lean back ~45° with a tall spine and rotate your torso side-to-side, not just your arms.",
            steps: [
              { label: "Setup", text: "Sit with knees bent, heels on floor (or lifted for extra challenge), torso leaned back." },
              { label: "Rotate", text: "Twist shoulders smoothly left and right so your chest turns with your hands/weight." },
              { label: "Breathe", text: "Keep abs braced and exhale gently on each twist." }
            ]
          },
          {
            id: "plank",
            name: "Plank",
            sets: 3,
            reps: "30–60 sec hold",
            restSec: 45,
            isTimed: true,
            defaultHoldSec: 45,
            muscles: "Deep Core, Abs, Shoulders",
            quickCue: "Squeeze glutes and brace abs hard; keep a straight line from ears to ankles.",
            steps: [
              { label: "Setup", text: "Elbows directly under shoulders, forearms parallel, feet hip-width apart." },
              { label: "Brace", text: "Tuck pelvis slightly (posterior tilt), squeeze glutes, and push floor away through forearms." },
              { label: "Hold", text: "Don't let hips sag or pike up—stop the set if your lower back feels strained." }
            ]
          }
        ]
      },
      {
        name: "Forearms",
        exercises: [
          {
            id: "wrist-curls",
            name: "Wrist Curls",
            sets: 6,
            reps: "10 reps",
            restSec: 45,
            muscles: "Forearm Flexors",
            quickCue: "Rest forearms flat on bench/thighs with wrists hanging off the edge; curl using wrists only.",
            steps: [
              { label: "Setup", text: "Kneel or sit so forearms rest flat on a bench/thighs, palms up, wrists free past the edge." },
              { label: "Stretch", text: "Let the bar or dumbbells roll slightly toward your fingertips at the bottom." },
              { label: "Curl", text: "Curl fingers back in and flex wrists straight up, pausing briefly at the top." }
            ]
          }
        ]
      }
    ]
  }
];
(function () {
  const C = {
    bg: "#0e131d",
    panel: "#131a27",
    border: "rgba(255,255,255,0.08)",
    equip: "#36435a",
    equipDark: "#242e40",
    equipLight: "#556684",
    body: "#cbd5e1",
    bodyShade: "#94a3b8",
    joint: "#e2e8f0",
    muscle: "#ff6b4a",
    arrow: "#38bdf8",
    text: "#94a3b8"
  };

  function line(x1, y1, x2, y2, w, color, cap = "round", dash = "") {
    const d = dash ? ` stroke-dasharray="${dash}"` : "";
    return `<line x1="${x1}" y1="${y1}" x2="${x2}" y2="${y2}" stroke="${color}" stroke-width="${w}" stroke-linecap="${cap}"${d}/>`;
  }

  function circle(cx, cy, r, fill, stroke = "none", sw = 0) {
    return `<circle cx="${cx}" cy="${cy}" r="${r}" fill="${fill}" stroke="${stroke}" stroke-width="${sw}"/>`;
  }

  function rect(x, y, w, h, rx, fill, stroke = "none") {
    return `<rect x="${x}" y="${y}" width="${w}" height="${h}" rx="${rx}" fill="${fill}" stroke="${stroke}"/>`;
  }

  function arrowArc(d) {
    return `<path d="${d}" fill="none" stroke="${C.arrow}" stroke-width="2.6" stroke-linecap="round" stroke-dasharray="4 3" marker-end="url(#arrowhead)"/>`;
  }

  function arrowLine(x1, y1, x2, y2) {
    return `<line x1="${x1}" y1="${y1}" x2="${x2}" y2="${y2}" stroke="${C.arrow}" stroke-width="2.6" stroke-linecap="round" stroke-dasharray="4 3" marker-end="url(#arrowhead)"/>`;
  }

  function glow(cx, cy, rx, ry, rot = 0) {
    return `<ellipse cx="${cx}" cy="${cy}" rx="${rx}" ry="${ry}" transform="rotate(${rot} ${cx} ${cy})" fill="${C.muscle}" opacity="0.88"/>`;
  }

  function dumbbell(x, y, angle = 0) {
    return `<g transform="translate(${x},${y}) rotate(${angle})">
      ${line(-9, 0, 9, 0, 3, C.equipLight)}
      ${rect(-12, -6, 5, 12, 2, C.equipLight)}
      ${rect(7, -6, 5, 12, 2, C.equipLight)}
    </g>`;
  }

  function plate(x, y, r = 11) {
    return `${circle(x, y, r, C.equipDark, C.equipLight, 2.5)}${circle(x, y, 3, C.equipLight)}`;
  }

  function floor(y = 258) {
    return line(18, y, 222, y, 2, "rgba(255,255,255,0.12)");
  }

  function limb(x1, y1, x2, y2, w = 9, col = C.body) {
    return line(x1, y1, x2, y2, w, col);
  }

  function head(cx, cy, r = 11) {
    return circle(cx, cy, r, C.body);
  }

  function panel(title, content, ox) {
    return `<g transform="translate(${ox}, 12)">
      <rect x="0" y="0" width="240" height="301" rx="12" fill="${C.panel}" stroke="${C.border}"/>
      <rect x="10" y="10" width="84" height="20" rx="6" fill="rgba(255,255,255,0.06)"/>
      <text x="52" y="24" text-anchor="middle" font-family="-apple-system,sans-serif" font-size="10" font-weight="700" letter-spacing="0.8" fill="${C.text}">${title}</text>
      ${content}
    </g>`;
  }

  function wrapSvg(leftContent, rightContent, leftLabel = "1. START", rightLabel = "2. FINISH") {
    const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 325" width="520" height="325">
      <defs>
        <marker id="arrowhead" markerWidth="7" markerHeight="7" refX="5" refY="3.5" orient="auto">
          <polygon points="0 0.5, 6.5 3.5, 0 6.5" fill="${C.arrow}"/>
        </marker>
      </defs>
      <rect width="520" height="325" fill="${C.bg}"/>
      ${panel(leftLabel, leftContent, 12)}
      ${panel(rightLabel, rightContent, 268)}
    </svg>`;
    return "data:image/svg+xml;charset=utf-8," + encodeURIComponent(svg);
  }

  const SCENES = {
    "smith-incline-press": () => {
      const base = (barY, elbX, elbY, isStart) => `
        ${floor()}
        ${rect(134, 48, 7, 210, 2, C.equipDark)}
        ${rect(128, 48, 19, 6, 2, C.equip)}
        ${line(78, 216, 114, 216, 10, C.equip)}
        ${line(108, 214, 158, 146, 11, C.equip)}
        ${line(84, 218, 76, 258, 5, C.equipDark)}
        ${line(132, 186, 132, 258, 5, C.equipDark)}
        ${limb(100, 206, 66, 214, 11, C.bodyShade)}
        ${limb(66, 214, 62, 255, 9, C.bodyShade)}
        ${limb(102, 204, 145, 150, 14, C.body)}
        ${head(164, 134, 11)}
        ${glow(134, 152, 9, 5, -50)}
        ${limb(143, 152, elbX, elbY, 8)}
        ${limb(elbX, elbY, 137, barY, 7)}
        ${glow(140, (152 + elbY) / 2, 6, 4, 20)}
        ${plate(137, barY, 12)}
        ${isStart ? arrowLine(162, 144, 162, 88) : ""}
      `;
      return wrapSvg(base(146, 130, 186, true), base(86, 139, 118, false));
    },

    "seated-machine-flies": () => {
      const base = (open) => `
        ${floor()}
        ${rect(112, 86, 16, 172, 3, C.equipDark)}
        ${rect(46, 78, 148, 8, 3, C.equip)}
        ${rect(94, 128, 52, 64, 8, C.equip)}
        ${rect(96, 198, 48, 10, 4, C.equip)}
        ${limb(104, 206, 92, 256, 10, C.bodyShade)}
        ${limb(136, 206, 148, 256, 10, C.bodyShade)}
        ${limb(120, 194, 120, 134, 22, C.body)}
        ${head(120, 108, 11)}
        ${glow(110, 144, 8, 7, 15)}
        ${glow(130, 144, 8, 7, -15)}
        ${open ? `
          ${line(52, 84, 48, 132, 4, C.equipLight)}
          ${line(188, 84, 192, 132, 4, C.equipLight)}
          ${limb(98, 136, 62, 152, 8)}
          ${limb(62, 152, 48, 126, 7)}
          ${limb(142, 136, 178, 152, 8)}
          ${limb(178, 152, 192, 126, 7)}
          ${arrowArc("M 54 114 Q 82 104 106 124")}
          ${arrowArc("M 186 114 Q 158 104 134 124")}
        ` : `
          ${line(98, 84, 108, 146, 4, C.equipLight)}
          ${line(142, 84, 132, 146, 4, C.equipLight)}
          ${limb(98, 136, 86, 162, 8)}
          ${limb(86, 162, 110, 144, 7)}
          ${limb(142, 136, 154, 162, 8)}
          ${limb(154, 162, 130, 144, 7)}
        `}
      `;
      return wrapSvg(base(true), base(false));
    },

    "hammer-chest-press": () => {
      const base = (handX, elbX, isStart) => `
        ${floor()}
        ${rect(66, 86, 12, 172, 3, C.equipDark)}
        ${line(88, 118, 88, 206, 11, C.equip)}
        ${line(86, 206, 136, 206, 10, C.equip)}
        ${line(74, 98, handX - 4, 146, 6, C.equipLight)}
        ${limb(104, 198, 146, 204, 11, C.bodyShade)}
        ${limb(146, 204, 152, 256, 9, C.bodyShade)}
        ${limb(100, 196, 102, 134, 14, C.body)}
        ${head(106, 108, 11)}
        ${glow(112, 142, 8, 7, -10)}
        ${limb(104, 136, elbX, 156, 8)}
        ${limb(elbX, 156, handX, 144, 7)}
        ${glow((104 + elbX) / 2, 146, 6, 4, 20)}
        ${isStart ? arrowLine(134, 132, 184, 132) : ""}
      `;
      return wrapSvg(base(126, 82, true), base(176, 142, false));
    },

    "overhead-rope-tricep": () => {
      const base = (handX, handY, isStart) => `
        ${floor()}
        ${rect(26, 48, 12, 210, 2, C.equipDark)}
        ${circle(38, 186, 5, C.equipLight)}
        ${line(38, 186, handX, handY, 2, C.equipLight)}
        ${limb(118, 174, 144, 214, 11, C.bodyShade)}
        ${limb(144, 214, 148, 256, 9, C.bodyShade)}
        ${limb(114, 174, 96, 218, 10, C.bodyShade)}
        ${limb(96, 218, 82, 256, 8, C.bodyShade)}
        ${limb(118, 172, 138, 118, 14, C.body)}
        ${head(154, 98, 11)}
        ${limb(138, 116, 154, 80, 8)}
        ${glow(149, 98, 7, 4, -65)}
        ${limb(154, 80, handX, handY, 7)}
        ${line(handX, handY, handX - 8, handY + 12, 4, C.equip)}
        ${isStart ? arrowArc("M 122 86 Q 158 46 196 66") : ""}
      `;
      return wrapSvg(base(122, 98, true), base(194, 66, false));
    },

    "tricep-rope-pushdown": () => {
      const base = (handX, handY, isStart) => `
        ${floor()}
        ${rect(38, 42, 12, 216, 2, C.equipDark)}
        ${line(38, 44, 72, 44, 6, C.equip)}
        ${circle(68, 48, 5, C.equipLight)}
        ${line(68, 48, handX, handY, 2, C.equipLight)}
        ${limb(152, 174, 148, 216, 11, C.bodyShade)}
        ${limb(148, 216, 148, 256, 9, C.bodyShade)}
        ${limb(152, 172, 144, 114, 14, C.body)}
        ${head(140, 88, 11)}
        ${limb(144, 114, 142, 150, 8)}
        ${glow(148, 132, 7, 4, 85)}
        ${limb(142, 150, handX, handY, 7)}
        ${line(handX, handY, handX - 8, handY + 10, 4, C.equip)}
        ${line(handX, handY, handX + 6, handY + 10, 4, C.equip)}
        ${isStart ? arrowArc("M 98 134 Q 90 168 112 194") : ""}
      `;
      return wrapSvg(base(106, 124, true), base(118, 194, false));
    },

    "barbell-bent-over-row": () => {
      const base = (barX, barY, elbX, elbY, isStart) => `
        ${floor()}
        ${limb(96, 170, 108, 214, 11, C.bodyShade)}
        ${limb(108, 214, 104, 256, 9, C.bodyShade)}
        ${limb(96, 168, 148, 132, 15, C.body)}
        ${head(170, 118, 11)}
        ${glow(124, 142, 14, 7, -34)}
        ${limb(146, 134, elbX, elbY, 8)}
        ${limb(elbX, elbY, barX, barY, 7)}
        ${plate(barX, barY, 12)}
        ${isStart ? arrowLine(168, 206, 146, 158) : ""}
      `;
      return wrapSvg(base(148, 208, 148, 172, true), base(124, 158, 118, 122, false));
    },

    "lat-pulldown": () => {
      const base = (elbY, handY, handX, isStart) => `
        ${floor()}
        ${rect(114, 38, 12, 220, 2, C.equipDark)}
        ${line(120, 40, 120, handY, 2, C.equipLight)}
        ${rect(94, 210, 52, 10, 4, C.equip)}
        ${rect(86, 192, 68, 8, 4, C.equipLight)}
        ${limb(102, 210, 96, 256, 10, C.bodyShade)}
        ${limb(138, 210, 144, 256, 10, C.bodyShade)}
        ${limb(120, 206, 120, 134, 22, C.body)}
        ${head(120, 112, 11)}
        ${glow(106, 154, 5, 13, 12)}
        ${glow(134, 154, 5, 13, -12)}
        ${line(handX - 10, handY, 240 - handX + 10, handY, 4, C.equipLight)}
        ${limb(100, 134, 80, elbY, 8)}
        ${limb(80, elbY, handX, handY, 7)}
        ${limb(140, 134, 160, elbY, 8)}
        ${limb(160, elbY, 240 - handX, handY, 7)}
        ${isStart ? arrowLine(60, 82, 60, 132) + arrowLine(180, 82, 180, 132) : ""}
      `;
      return wrapSvg(base(96, 66, 68, true), base(168, 132, 82, false));
    },

    "narrow-seated-row": () => {
      const base = (handX, elbX, isStart) => `
        ${floor()}
        ${rect(28, 60, 12, 198, 2, C.equipDark)}
        ${rect(96, 212, 86, 10, 4, C.equip)}
        ${line(74, 214, 62, 246, 6, C.equipLight)}
        ${circle(40, 154, 5, C.equipLight)}
        ${line(40, 154, handX, 156, 2, C.equipLight)}
        ${limb(146, 206, 108, 208, 11, C.bodyShade)}
        ${limb(108, 208, 72, 226, 9, C.bodyShade)}
        ${limb(146, 204, 150, 136, 14, C.body)}
        ${head(152, 110, 11)}
        ${glow(154, 156, 7, 13, 0)}
        ${limb(150, 138, elbX, 152, 8)}
        ${limb(elbX, 152, handX, 156, 7)}
        ${isStart ? arrowLine(84, 136, 138, 136) : ""}
      `;
      return wrapSvg(base(82, 116, true), base(138, 184, false));
    },

    "standing-cable-pullover": () => {
      const base = (handX, handY, elbX, elbY, isStart) => `
        ${floor()}
        ${rect(32, 42, 12, 216, 2, C.equipDark)}
        ${circle(44, 48, 5, C.equipLight)}
        ${line(44, 48, handX, handY, 2, C.equipLight)}
        ${limb(158, 170, 152, 214, 11, C.bodyShade)}
        ${limb(152, 214, 154, 256, 9, C.bodyShade)}
        ${limb(158, 170, 138, 118, 14, C.body)}
        ${head(134, 92, 11)}
        ${glow(144, 146, 6, 13, -18)}
        ${limb(138, 118, elbX, elbY, 8)}
        ${limb(elbX, elbY, handX, handY, 7)}
        ${line(handX - 5, handY - 5, handX + 5, handY + 5, 4, C.equipLight)}
        ${isStart ? arrowArc("M 74 98 Q 76 154 114 188") : ""}
      `;
      return wrapSvg(base(74, 80, 106, 98, true), base(128, 194, 134, 156, false));
    },

    "dumbbell-shrugs": () => {
      const base = (shY, isStart) => `
        ${floor()}
        ${limb(106, 172, 102, 256, 10, C.bodyShade)}
        ${limb(134, 172, 138, 256, 10, C.bodyShade)}
        ${limb(120, 172, 120, shY + 6, 22, C.body)}
        ${head(120, 74, 11)}
        ${glow(106, shY - 2, 9, 5, -24)}
        ${glow(134, shY - 2, 9, 5, 24)}
        ${limb(94, shY, 86, shY + 78, 8)}
        ${limb(146, shY, 154, shY + 78, 8)}
        ${dumbbell(86, shY + 80, 90)}
        ${dumbbell(154, shY + 80, 90)}
        ${isStart ? arrowLine(76, 118, 76, 86) + arrowLine(164, 118, 164, 86) : ""}
      `;
      return wrapSvg(base(108, true), base(90, false));
    },

    "preacher-curls": () => {
      const base = (handX, handY, isStart) => `
        ${floor()}
        ${rect(66, 206, 40, 10, 4, C.equip)}
        ${line(84, 214, 84, 258, 6, C.equipDark)}
        ${line(118, 180, 154, 130, 12, C.equip)}
        ${line(136, 158, 136, 258, 6, C.equipDark)}
        ${limb(84, 200, 118, 214, 11, C.bodyShade)}
        ${limb(118, 214, 120, 256, 9, C.bodyShade)}
        ${limb(84, 200, 122, 134, 14, C.body)}
        ${head(132, 108, 11)}
        ${limb(122, 134, 152, 172, 8)}
        ${glow(136, 150, 7, 4, 52)}
        ${limb(152, 172, handX, handY, 7)}
        ${plate(handX, handY, 9)}
        ${isStart ? arrowArc("M 192 184 Q 192 142 158 122") : ""}
      `;
      return wrapSvg(base(184, 198, true), base(140, 126, false));
    },

    "hammer-curls": () => {
      const base = (curled) => `
        ${floor()}
        ${limb(106, 172, 102, 256, 10, C.bodyShade)}
        ${limb(134, 172, 138, 256, 10, C.bodyShade)}
        ${limb(120, 172, 120, 104, 22, C.body)}
        ${head(120, 74, 11)}
        ${curled ? `
          ${glow(89, 124, 5, 8)}
          ${glow(151, 124, 5, 8)}
          ${limb(93, 104, 88, 144, 8)}
          ${limb(88, 144, 88, 108, 7)}
          ${limb(147, 104, 152, 144, 8)}
          ${limb(152, 144, 152, 108, 7)}
          ${dumbbell(88, 106, 90)}
          ${dumbbell(152, 106, 90)}
        ` : `
          ${limb(93, 104, 84, 182, 8)}
          ${limb(147, 104, 156, 182, 8)}
          ${dumbbell(84, 184, 90)}
          ${dumbbell(156, 184, 90)}
          ${arrowArc("M 66 176 Q 58 142 74 114")}
          ${arrowArc("M 174 176 Q 182 142 166 114")}
        `}
      `;
      return wrapSvg(base(false), base(true));
    },

    "leg-press": () => {
      const base = (kneeX, kneeY, footX, footY, isStart) => `
        ${floor()}
        ${line(58, 162, 100, 222, 11, C.equip)}
        ${line(98, 218, 198, 102, 6, C.equipDark)}
        ${line(footX - 6, footY - 22, footX + 14, footY + 14, 10, C.equipLight)}
        ${plate(footX + 12, footY - 8, 11)}
        ${limb(96, 212, 70, 172, 14, C.body)}
        ${head(62, 148, 11)}
        ${limb(72, 176, 104, 196, 7)}
        ${glow((96 + kneeX) / 2, (212 + kneeY) / 2 - 4, 13, 6, -32)}
        ${limb(96, 212, kneeX, kneeY, 12)}
        ${limb(kneeX, kneeY, footX, footY, 10)}
        ${isStart ? arrowLine(160, 156, 194, 118) : ""}
      `;
      return wrapSvg(base(116, 162, 146, 140, true), base(146, 164, 184, 114, false));
    },

    "leg-extension": () => {
      const base = (ankX, ankY, isStart) => `
        ${floor()}
        ${rect(68, 192, 74, 11, 4, C.equip)}
        ${rect(70, 126, 11, 68, 4, C.equip)}
        ${line(86, 202, 86, 258, 6, C.equipDark)}
        ${line(124, 202, 124, 258, 6, C.equipDark)}
        ${line(138, 192, ankX, ankY, 5, C.equipLight)}
        ${circle(ankX + 4, ankY, 6, C.equip)}
        ${limb(94, 186, 90, 126, 14, C.body)}
        ${head(92, 100, 11)}
        ${limb(92, 134, 110, 188, 7)}
        ${glow(118, 180, 12, 5, 0)}
        ${limb(94, 186, 138, 188, 11)}
        ${limb(138, 188, ankX, ankY, 9)}
        ${isStart ? arrowArc("M 158 242 Q 186 226 194 196") : ""}
      `;
      return wrapSvg(base(140, 242, true), base(194, 188, false));
    },

    "leg-curl": () => {
      const base = (ankX, ankY, isStart) => `
        ${floor()}
        ${rect(54, 186, 126, 10, 4, C.equip)}
        ${line(72, 196, 72, 258, 6, C.equipDark)}
        ${line(160, 196, 160, 258, 6, C.equipDark)}
        ${line(176, 186, ankX, ankY, 5, C.equipLight)}
        ${circle(ankX, ankY - 5, 6, C.equip)}
        ${limb(84, 176, 134, 178, 14, C.body)}
        ${head(62, 164, 10)}
        ${limb(86, 176, 62, 204, 7)}
        ${glow(155, 172, 12, 5, 4)}
        ${limb(134, 178, 176, 182, 11)}
        ${limb(176, 182, ankX, ankY, 9)}
        ${isStart ? arrowArc("M 218 174 Q 208 138 164 130") : ""}
      `;
      return wrapSvg(base(220, 184, true), base(154, 136, false));
    },

    "seated-calf-raise": () => {
      const base = (heelY, kneeY, isStart) => `
        ${floor()}
        ${rect(68, 190, 46, 10, 4, C.equip)}
        ${line(86, 200, 86, 258, 6, C.equipDark)}
        ${rect(152, 244, 22, 14, 3, C.equip)}
        ${rect(130, kneeY - 12, 24, 8, 3, C.equipLight)}
        ${limb(90, 186, 90, 126, 14, C.body)}
        ${head(92, 100, 11)}
        ${limb(90, 184, 142, kneeY, 11)}
        ${limb(142, kneeY, 156, heelY, 9)}
        ${glow(146, (kneeY + heelY) / 2, 5, 11, -14)}
        ${line(146, heelY, 166, 242, 7, C.body)}
        ${isStart ? arrowLine(178, 226, 178, 192) : ""}
      `;
      return wrapSvg(base(256, 192, true), base(228, 174, false));
    },

    "front-db-raise": () => {
      const base = (raised) => `
        ${floor()}
        ${limb(106, 170, 106, 256, 11, C.bodyShade)}
        ${limb(106, 170, 104, 110, 14, C.body)}
        ${head(106, 84, 11)}
        ${glow(110, 112, 7, 6)}
        ${raised ? `
          ${limb(108, 112, 144, 112, 8)}
          ${limb(144, 112, 180, 112, 7)}
          ${dumbbell(182, 112, 0)}
        ` : `
          ${limb(108, 112, 114, 148, 8)}
          ${limb(114, 148, 120, 184, 7)}
          ${dumbbell(120, 186, 0)}
          ${arrowArc("M 134 182 Q 170 156 176 122")}
        `}
      `;
      return wrapSvg(base(false), base(true));
    },

    "lateral-raise": () => {
      const base = (raised) => `
        ${floor()}
        ${limb(106, 172, 102, 256, 10, C.bodyShade)}
        ${limb(134, 172, 138, 256, 10, C.bodyShade)}
        ${limb(120, 172, 120, 104, 22, C.body)}
        ${head(120, 74, 11)}
        ${glow(93, 104, 7, 5)}
        ${glow(147, 104, 7, 5)}
        ${raised ? `
          ${limb(94, 104, 58, 106, 8)}
          ${limb(58, 106, 30, 104, 7)}
          ${limb(146, 104, 182, 106, 8)}
          ${limb(182, 106, 210, 104, 7)}
          ${dumbbell(28, 104, 90)}
          ${dumbbell(212, 104, 90)}
        ` : `
          ${limb(94, 104, 80, 182, 8)}
          ${limb(146, 104, 160, 182, 8)}
          ${dumbbell(78, 184, 90)}
          ${dumbbell(162, 184, 90)}
          ${arrowArc("M 64 176 Q 36 144 34 114")}
          ${arrowArc("M 176 176 Q 204 144 206 114")}
        `}
      `;
      return wrapSvg(base(false), base(true));
    },

    "bicycle-crunches": () => {
      const base = (swap) => `
        ${floor()}
        ${rect(24, 252, 192, 6, 3, C.equip)}
        ${limb(116, 242, 78, 214, 13, C.body)}
        ${head(62, 200, 10)}
        ${glow(98, 226, 11, 6, 36)}
        ${swap ? `
          ${limb(116, 242, 152, 214, 10, C.bodyShade)}
          ${limb(152, 214, 194, 210, 8, C.bodyShade)}
          ${limb(116, 242, 106, 202, 10)}
          ${limb(106, 202, 128, 224, 8)}
          ${limb(78, 214, 96, 198, 7)}
        ` : `
          ${limb(116, 242, 108, 204, 10)}
          ${limb(108, 204, 132, 224, 8)}
          ${limb(116, 242, 154, 226, 10, C.bodyShade)}
          ${limb(154, 226, 196, 232, 8, C.bodyShade)}
          ${limb(78, 214, 94, 200, 7)}
          ${arrowArc("M 114 186 Q 138 176 154 196")}
        `}
      `;
      return wrapSvg(base(false), base(true), "1. LEFT TWIST", "2. RIGHT TWIST");
    },

    "russian-twists": () => {
      const base = (dir) => `
        ${floor()}
        ${rect(38, 252, 164, 6, 3, C.equip)}
        ${limb(114, 240, 100, 204, 10, C.bodyShade)}
        ${limb(100, 204, 106, 242, 8, C.bodyShade)}
        ${limb(126, 240, 140, 204, 10, C.bodyShade)}
        ${limb(140, 204, 134, 242, 8, C.bodyShade)}
        ${limb(120, 236, 120, 174, 20, C.body)}
        ${head(120, 150, 11)}
        ${glow(110, 208, 6, 11)}
        ${glow(130, 208, 6, 11)}
        ${dir < 0 ? `
          ${limb(108, 178, 86, 198, 7)}
          ${limb(132, 178, 96, 202, 7)}
          ${plate(82, 200, 9)}
          ${arrowArc("M 84 180 Q 120 164 156 180")}
        ` : `
          ${limb(108, 178, 144, 202, 7)}
          ${limb(132, 178, 154, 198, 7)}
          ${plate(158, 200, 9)}
        `}
      `;
      return wrapSvg(base(-1), base(1), "1. TWIST LEFT", "2. TWIST RIGHT");
    },

    "plank": () => {
      const base = (isHold) => `
        ${floor()}
        ${rect(24, 252, 192, 6, 3, C.equip)}
        ${line(52, 174, 202, 224, 1.8, isHold ? C.arrow : "rgba(255,255,255,0.2)", "round", "5 4")}
        ${limb(72, 192, 132, 210, 13, C.body)}
        ${limb(132, 210, 198, 242, 10, C.bodyShade)}
        ${head(52, 184, 10)}
        ${limb(72, 194, 72, 246, 8)}
        ${limb(72, 246, 102, 248, 7)}
        ${glow(116, 208, 16, 6, 16)}
        ${isHold ? `
          ${glow(144, 214, 9, 5, 16)}
          <rect x="64" y="128" width="112" height="24" rx="8" fill="rgba(56,189,248,0.14)" stroke="rgba(56,189,248,0.4)"/>
          <text x="120" y="144" text-anchor="middle" font-family="-apple-system,sans-serif" font-size="11" font-weight="700" fill="${C.arrow}">HOLD 30–60 SEC</text>
        ` : `
          ${arrowLine(132, 232, 132, 214)}
        `}
      `;
      return wrapSvg(base(false), base(true), "1. ALIGN SPINE", "2. BRACE CORE");
    },

    "wrist-curls": () => {
      const base = (handY, isStart) => `
        ${floor()}
        ${rect(104, 206, 84, 12, 4, C.equip)}
        ${line(124, 218, 124, 258, 6, C.equipDark)}
        ${line(174, 218, 174, 258, 6, C.equipDark)}
        ${limb(64, 246, 94, 212, 11, C.bodyShade)}
        ${limb(94, 212, 80, 254, 9, C.bodyShade)}
        ${limb(64, 242, 82, 162, 13, C.body)}
        ${head(88, 138, 11)}
        ${limb(82, 162, 110, 198, 8)}
        ${limb(110, 198, 170, 198, 8)}
        ${glow(144, 202, 14, 4)}
        ${limb(170, 198, 184, handY, 6)}
        ${dumbbell(184, handY, 0)}
        ${isStart ? arrowArc("M 196 218 Q 208 196 196 174") : ""}
      `;
      return wrapSvg(base(214, true), base(176, false));
    }
  };

  window.getExerciseIllustration = function (id) {
    const fn = SCENES[id];
    if (fn) return fn();
    return wrapSvg("", "");
  };
})();
(function () {
  const STORAGE_KEY = "gym_plan_tracker_v1";

  const state = loadState();
  let timerInterval = null;
  let timerSecondsLeft = 0;

  const dayTabsEl = document.getElementById("dayTabs");
  const filterPillsEl = document.getElementById("filterPills");
  const workoutContainerEl = document.getElementById("workoutContainer");
  const timerDisplayEl = document.getElementById("timerDisplay");
  const modalEl = document.getElementById("exerciseModal");
  const modalImgEl = document.getElementById("modalImg");
  const modalTitleEl = document.getElementById("modalTitle");
  const modalMetaEl = document.getElementById("modalMeta");
  const modalMusclesEl = document.getElementById("modalMuscles");
  const modalStepsEl = document.getElementById("modalSteps");

  function loadState() {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) {
        const parsed = JSON.parse(raw);
        return {
          activeDayId: parsed.activeDayId || "day1",
          activeGroup: parsed.activeGroup || "All",
          logs: parsed.logs || {}
        };
      }
    } catch (_) {
      // Fallback to fresh state if storage is unavailable
    }
    return { activeDayId: "day1", activeGroup: "All", logs: {} };
  }

  function saveState() {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    } catch (_) {
      // Ignore quota errors
    }
  }

  function getExerciseLog(ex) {
    if (!state.logs[ex.id]) {
      state.logs[ex.id] = Array.from({ length: ex.sets }, () => ({
        weight: "",
        reps: "",
        done: false
      }));
    }
    while (state.logs[ex.id].length < ex.sets) {
      state.logs[ex.id].push({ weight: "", reps: "", done: false });
    }
    return state.logs[ex.id];
  }

  function isExerciseDone(ex) {
    const log = getExerciseLog(ex);
    return log.length > 0 && log.every((s) => s.done);
  }

  function getDayProgress(day) {
    let total = 0;
    let done = 0;
    day.groups.forEach((g) => {
      g.exercises.forEach((ex) => {
        total += 1;
        if (isExerciseDone(ex)) done += 1;
      });
    });
    return { done, total, pct: total ? Math.round((done / total) * 100) : 0 };
  }

  function formatTime(sec) {
    const m = Math.floor(sec / 60);
    const s = sec % 60;
    return `${String(m).padStart(2, "0")}:${String(s).padStart(2, "0")}`;
  }

  function playBeep() {
    try {
      const ctx = new (window.AudioContext || window.webkitAudioContext)();
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = "sine";
      osc.frequency.setValueAtTime(880, ctx.currentTime);
      gain.gain.setValueAtTime(0.15, ctx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.35);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start();
      osc.stop(ctx.currentTime + 0.35);
    } catch (_) {
      // Audio blocked or unsupported
    }
  }

  function startTimer(seconds) {
    clearInterval(timerInterval);
    timerSecondsLeft = seconds;
    timerDisplayEl.classList.remove("done");
    timerDisplayEl.textContent = formatTime(timerSecondsLeft);

    timerInterval = setInterval(() => {
      timerSecondsLeft -= 1;
      if (timerSecondsLeft <= 0) {
        clearInterval(timerInterval);
        timerSecondsLeft = 0;
        timerDisplayEl.textContent = "DONE";
        timerDisplayEl.classList.add("done");
        playBeep();
        return;
      }
      timerDisplayEl.textContent = formatTime(timerSecondsLeft);
    }, 1000);
  }

  function stopTimer() {
    clearInterval(timerInterval);
    timerSecondsLeft = 0;
    timerDisplayEl.classList.remove("done");
    timerDisplayEl.textContent = "00:00";
  }

  function renderDayTabs() {
    dayTabsEl.innerHTML = window.GYM_PLAN.map((day) => {
      const prog = getDayProgress(day);
      const isActive = day.id === state.activeDayId;
      return `
        <button class="day-tab ${isActive ? "active" : ""}" data-day-id="${day.id}">
          <div class="day-tab-top">
            <span class="day-label">${day.dayLabel} ${day.emoji}</span>
            <span class="day-count">${prog.done}/${prog.total} done</span>
          </div>
          <div class="day-title">${day.title}</div>
          <div class="day-progress-bar">
            <div class="day-progress-fill" style="width: ${prog.pct}%"></div>
          </div>
        </button>
      `;
    }).join("");
  }

  function renderFilterPills(activeDay) {
    const groups = ["All", ...activeDay.groups.map((g) => g.name)];
    if (!groups.includes(state.activeGroup)) {
      state.activeGroup = "All";
    }
    filterPillsEl.innerHTML = groups
      .map(
        (group) => `
        <button class="pill ${state.activeGroup === group ? "active" : ""}" data-group="${group}">
          ${group}
        </button>
      `
      )
      .join("");
  }

  function renderWorkout(activeDay) {
    const visibleGroups =
      state.activeGroup === "All"
        ? activeDay.groups
        : activeDay.groups.filter((g) => g.name === state.activeGroup);

    workoutContainerEl.innerHTML = visibleGroups
      .map((group) => {
        const cardsHtml = group.exercises
          .map((ex) => {
            const log = getExerciseLog(ex);
            const completed = isExerciseDone(ex);
            const svgUri = window.getExerciseIllustration(ex.id);
            const firstColPlaceholder = ex.isTimed ? "bw / kg" : "kg / lbs";
            const secondColPlaceholder = ex.isTimed ? "sec" : "reps";

            const setRows = log
              .map(
                (setItem, idx) => `
                <div class="set-row">
                  <span class="set-num">Set ${idx + 1}</span>
                  <input
                    class="set-input"
                    type="text"
                    inputmode="decimal"
                    placeholder="${firstColPlaceholder}"
                    value="${escapeAttr(setItem.weight)}"
                    data-ex-id="${ex.id}"
                    data-set-idx="${idx}"
                    data-field="weight"
                    aria-label="${ex.name} Set ${idx + 1} weight"
                  />
                  <input
                    class="set-input"
                    type="text"
                    inputmode="numeric"
                    placeholder="${secondColPlaceholder}"
                    value="${escapeAttr(setItem.reps)}"
                    data-ex-id="${ex.id}"
                    data-set-idx="${idx}"
                    data-field="reps"
                    aria-label="${ex.name} Set ${idx + 1} ${secondColPlaceholder}"
                  />
                  <button
                    class="set-check ${setItem.done ? "checked" : ""}"
                    data-action="toggle-set"
                    data-ex-id="${ex.id}"
                    data-set-idx="${idx}"
                    title="Mark set ${idx + 1} complete"
                  >✓</button>
                </div>
              `
              )
              .join("");

            const extraTimerBtn = ex.isTimed
              ? `<button class="link-btn" data-action="start-timer" data-sec="${ex.defaultHoldSec}">▶ ${ex.defaultHoldSec}s Hold Timer</button>`
              : `<button class="link-btn" data-action="start-timer" data-sec="${ex.restSec}">⏱ Rest ${ex.restSec}s</button>`;

            return `
              <article class="exercise-card ${completed ? "completed" : ""}" data-card-id="${ex.id}">
                <div class="exercise-media" data-action="open-modal" data-ex-id="${ex.id}">
                  <img src="${svgUri}" alt="${escapeAttr(ex.name)} demonstration" loading="lazy" />
                  <span class="media-tag">${group.name}</span>
                  <span class="zoom-hint">Form Guide ↗</span>
                </div>
                <div class="exercise-body">
                  <div class="exercise-top">
                    <div>
                      <h3 class="exercise-name">${ex.name}</h3>
                      <div class="exercise-target">${ex.sets} sets × ${ex.reps}</div>
                    </div>
                    <button
                      class="done-toggle ${completed ? "checked" : ""}"
                      data-action="toggle-exercise"
                      data-ex-id="${ex.id}"
                      title="Toggle all sets complete"
                    >✓</button>
                  </div>

                  <div class="cues-box">
                    <strong>Form Cue:</strong> ${ex.quickCue}
                  </div>

                  <div class="sets-list">
                    ${setRows}
                  </div>

                  <div class="card-footer-actions">
                    ${extraTimerBtn}
                    <button class="link-btn" data-action="open-modal" data-ex-id="${ex.id}">View Steps →</button>
                  </div>
                </div>
              </article>
            `;
          })
          .join("");

        return `
          <section class="muscle-section">
            <div class="muscle-heading">
              <h2>${group.name}</h2>
              <span class="muscle-badge">${group.exercises.length} exercise${group.exercises.length > 1 ? "s" : ""}</span>
            </div>
            <div class="exercise-grid">
              ${cardsHtml}
            </div>
          </section>
        `;
      })
      .join("");
  }

  function findExercise(exId) {
    for (const day of window.GYM_PLAN) {
      for (const group of day.groups) {
        const found = group.exercises.find((e) => e.id === exId);
        if (found) return found;
      }
    }
    return null;
  }

  function openModal(exId) {
    const ex = findExercise(exId);
    if (!ex) return;
    modalImgEl.src = window.getExerciseIllustration(ex.id);
    modalImgEl.alt = `${ex.name} demonstration`;
    modalTitleEl.textContent = ex.name;
    modalMetaEl.textContent = `${ex.sets} sets × ${ex.reps} · Recommended rest: ${ex.restSec}s`;
    modalMusclesEl.innerHTML = `<strong style="color: var(--text);">Target Muscles:</strong> ${ex.muscles}`;
    modalStepsEl.innerHTML = ex.steps
      .map(
        (step) => `
        <div class="modal-step">
          <strong>${step.label}</strong>
          <span>${step.text}</span>
        </div>
      `
      )
      .join("");
    modalEl.classList.add("open");
  }

  function closeModal() {
    modalEl.classList.remove("open");
  }

  function escapeAttr(str) {
    return String(str || "")
      .replace(/&/g, "&amp;")
      .replace(/"/g, "&quot;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;");
  }

  function renderAll() {
    const activeDay =
      window.GYM_PLAN.find((d) => d.id === state.activeDayId) || window.GYM_PLAN[0];
    renderDayTabs();
    renderFilterPills(activeDay);
    renderWorkout(activeDay);
  }

  // Event Listeners
  dayTabsEl.addEventListener("click", (e) => {
    const btn = e.target.closest("[data-day-id]");
    if (!btn) return;
    state.activeDayId = btn.dataset.dayId;
    state.activeGroup = "All";
    saveState();
    renderAll();
  });

  filterPillsEl.addEventListener("click", (e) => {
    const btn = e.target.closest("[data-group]");
    if (!btn) return;
    state.activeGroup = btn.dataset.group;
    saveState();
    const activeDay = window.GYM_PLAN.find((d) => d.id === state.activeDayId);
    renderFilterPills(activeDay);
    renderWorkout(activeDay);
  });

  workoutContainerEl.addEventListener("input", (e) => {
    const input = e.target.closest(".set-input");
    if (!input) return;
    const ex = findExercise(input.dataset.exId);
    if (!ex) return;
    const log = getExerciseLog(ex);
    const idx = Number(input.dataset.setIdx);
    log[idx][input.dataset.field] = input.value;
    saveState();
  });

  workoutContainerEl.addEventListener("click", (e) => {
    const target = e.target.closest("[data-action]");
    if (!target) return;

    const action = target.dataset.action;
    if (action === "open-modal") {
      openModal(target.dataset.exId);
      return;
    }

    if (action === "start-timer") {
      startTimer(Number(target.dataset.sec));
      return;
    }

    const ex = findExercise(target.dataset.exId);
    if (!ex) return;
    const log = getExerciseLog(ex);

    if (action === "toggle-set") {
      const idx = Number(target.dataset.setIdx);
      log[idx].done = !log[idx].done;
      if (log[idx].done && !ex.isTimed) {
        startTimer(ex.restSec);
      }
      saveState();
      renderAll();
    } else if (action === "toggle-exercise") {
      const nextDone = !isExerciseDone(ex);
      log.forEach((s) => {
        s.done = nextDone;
      });
      saveState();
      renderAll();
    }
  });

  document.querySelectorAll("[data-timer]").forEach((btn) => {
    btn.addEventListener("click", () => startTimer(Number(btn.dataset.timer)));
  });

  document.getElementById("timerStopBtn").addEventListener("click", stopTimer);

  document.getElementById("clearChecksBtn").addEventListener("click", () => {
    const activeDay = window.GYM_PLAN.find((d) => d.id === state.activeDayId);
    activeDay.groups.forEach((g) => {
      g.exercises.forEach((ex) => {
        const log = getExerciseLog(ex);
        log.forEach((s) => {
          s.done = false;
        });
      });
    });
    saveState();
    renderAll();
  });

  document.getElementById("resetDayBtn").addEventListener("click", () => {
    const activeDay = window.GYM_PLAN.find((d) => d.id === state.activeDayId);
    activeDay.groups.forEach((g) => {
      g.exercises.forEach((ex) => {
        delete state.logs[ex.id];
      });
    });
    saveState();
    renderAll();
  });

  document.getElementById("modalCloseBtn").addEventListener("click", closeModal);
  modalEl.addEventListener("click", (e) => {
    if (e.target === modalEl) closeModal();
  });
  document.addEventListener("keydown", (e) => {
    if (e.key === "Escape") closeModal();
  });

  renderAll();
})();
  </script>
</body>
</html>
