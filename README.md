# ⚔️ Contz Fitness — Dark Fantasy Weekly Tracker

A lightweight, beginner-friendly **Dark Fantasy RPG Fitness Dashboard** built with pure HTML, CSS, and Vanilla JavaScript. Track weekly workouts, earn XP, unlock achievements, review workout history, and time your sessions with built-in Web Audio API sound effects — no account or backend required.

### 🌐 Live Demo
👉 **[https://contz104.github.io/Fitness/](https://contz104.github.io/Fitness/)**

---

## ✨ Features

- **Dark Fantasy RPG Design**
  - Black (`#090909`), Gold (`#FFD700` / `#B8860B`), and Mystic Purple (`#8B5CF6`) theme with `Cinzel` display headings and `Inter` body typography.
  - Responsive layout optimized for both desktop and mobile screens.
- **Fitness Profile & Level System**
  - Earn XP from genuinely completed workout sessions and unlocked achievements.
  - Level up through RPG ranks (*Novice Wanderer* → *Mythic Champion*) without penalizing Sunday rest days.
- **Dashboard Statistics**
  - Animated KPI counters and progress bars for completed days this week, weekly percentage, total workout minutes, rest-friendly streak, and total completed sessions.
- **Interactive Data Visualizations (Chart.js)**
  - **Weekly Workout Completion** (Monday–Sunday bar chart)
  - **Weekly Progress** (completion percentage doughnut)
  - **Activity Distribution** (workout category breakdown)
  - **Workout History** (real recorded weekly progression line chart, with clean empty states)
- **Daily Quest System & Achievements**
  - Interactive daily exercise checklist with live daily quest progress bar.
  - Automatic achievement unlocks: **First Workout**, **Three-Day Streak**, **Seven-Day Completion**, and **Weekly Champion**.
- **Workout Timer with Sound Effects**
  - Custom minutes/seconds input, quick presets (`20s`, `30s`, `Rehat 40s`), animated circular countdown ring, and Start / Pause / Resume / Reset controls.
  - Built-in **Web Audio API** notification tones (*Arcane Chime*, *Golden Gong*, *Crisp Bell*), mute/unmute toggle, volume control, visual completion banner, and optional mobile vibration.
- **Persistent Workout History**
  - Saved locally in browser `localStorage` under `contzFitnessTrackerV1` with safe automatic migration from V1 records.
  - Preserves previous weeks so you can review past completion dates and weekly progress anytime.
- **Settings Panel**
  - Toggle notification sound and vibration, choose notification tone and volume, switch theme presets (*Dark Fantasy*, *Obsidian Gold*, *Arcane Slate*), or reset all statistics with confirmation.

---

## 📅 Beginner Weekly Schedule

| Day | Routine | Exercises |
| --- | --- | --- |
| **Isnin** | Full Body Beginner | Wall push-up (8–10x), Chair squat (8–10x), Marching in place (1 min) |
| **Selasa** | Walking Day | Berjalan santai (15–20 min) |
| **Rabu** | Active Recovery | Regangan ringan (5 min), Berjalan santai (5–10 min) |
| **Khamis** | Full Body Beginner | Wall push-up (8–10x), Chair squat (8–10x), Glute bridge (8–10x) |
| **Jumaat** | Walking Day | Berjalan santai (15–20 min) |
| **Sabtu** | Fun Cardio | Berjalan atau menari (10–15 min) |
| **Ahad** | Rest Day | Rehat & pemulihan (berjalan santai jika mahu) |

---

## 🛠️ Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** (single-file application in [`index.html`](index.html))
- **[Chart.js](https://www.chartjs.org/)** via CDN for interactive charts
- **Web Audio API** for synthesized notification sounds
- **Browser `localStorage`** for offline-first persistent data storage
- **GitHub Pages** for static hosting

---

## 🚀 Usage

1. Visit the live app directly at **[https://contz104.github.io/Fitness/](https://contz104.github.io/Fitness/)**.
2. Or clone this repository and open `index.html` in any modern web browser:
   ```bash
   git clone https://github.com/Contz104/Fitness.git
   ```

> **Note on Data Privacy:** All progress, workout history, and settings are stored strictly in your browser's `localStorage` on your device. Clearing browser site data or switching devices will reset local records.
