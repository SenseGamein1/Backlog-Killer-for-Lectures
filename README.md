<div align="center">

# ⚔️ Backlog Killer

**A zero-dependency, single-file study tracker & backlog clearance planner for JEE, NEET, Boards, and self-paced learners.**

[![Live App](https://img.shields.io/badge/Launch-Student%20Editor-6d28d9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://sensegamein1.github.io/Backlog-Killer-for-Lectures/BacklogKiller.html)
[![Live Viewer](https://img.shields.io/badge/Launch-Parent%20%2F%20Mentor%20Viewer-0284c7?style=for-the-badge&logo=statuspage&logoColor=white)](https://sensegamein1.github.io/Backlog-Killer-for-Lectures/viewer.html)
[![Download ZIP](https://img.shields.io/badge/Download-Full%20ZIP-16a34a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SenseGamein1/Backlog-Killer-for-Lectures/archive/refs/heads/main.zip)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=for-the-badge)](LICENSE)

</div>

---

## 🎯 Why Backlog Killer?

Traditional to-do lists break down when you are behind on **30+ lectures, DPPs, and homework sheets** while *new live classes* are still dropping every week.

Instead of a static checklist, **Backlog Killer** calculates your real remaining study hours (factoring in lecture duration, playback speed like `1.5x`, DPP/HW effort, and ongoing weekly live classes) and gives you a realistic **Expected Clearance Date**, daily focus plan, and a separate **Read-Only Viewer** so parents or accountability partners can track your progress without touching your data.

---

## 📸 Screenshots

### Student Editor (`BacklogKiller.html`)
![Student Editor Dashboard](screenshots/editor-desktop.png)

### Parent / Mentor Read-Only Viewer (`viewer.html`) — Desktop
![Parent & Mentor Viewer Desktop](screenshots/viewer-desktop.png)

### Parent / Mentor Viewer — Android Chrome (Dark & Light Themes)
| Dark Mode (Android 360px) | Light Mode (Android 360px) |
| :---: | :---: |
| ![Viewer Mobile Dark](screenshots/viewer-mobile-dark.png) | ![Viewer Mobile Light](screenshots/viewer-mobile-light.png) |

---

## 📥 Download & Quick Start

Choose whichever way works best for you — **no installation, Python, Node.js, or servers required**:

| Option | Best For | Link |
| :--- | :--- | :--- |
| **🌐 Use Online (Editor)** | Daily tracking in Chrome/Edge/Safari | [**Open BacklogKiller.html**](https://sensegamein1.github.io/Backlog-Killer-for-Lectures/BacklogKiller.html) |
| **👁️ Use Online (Viewer)** | Parents / mentors / phone status check | [**Open viewer.html**](https://sensegamein1.github.io/Backlog-Killer-for-Lectures/viewer.html) |
| **📦 Download Full Repo (.zip)** | Offline PC use with all files included | [**Download main.zip**](https://github.com/SenseGamein1/Backlog-Killer-for-Lectures/archive/refs/heads/main.zip) |
| **📄 Direct Single-File Download** | Save just the self-contained HTML app | [**Download BacklogKiller.html**](https://raw.githubusercontent.com/SenseGamein1/Backlog-Killer-for-Lectures/main/BacklogKiller.html) *(Right-click → Save link as)* |

### Running Offline on PC or Android
1. Download **[main.zip](https://github.com/SenseGamein1/Backlog-Killer-for-Lectures/archive/refs/heads/main.zip)** and extract it (or save `BacklogKiller.html` directly).
2. Double-click **`BacklogKiller.html`** to open it in Chrome, Edge, Firefox, or Safari.
3. Your progress auto-saves permanently in your browser's `localStorage`.

---

## ✨ Features

### 1. Student Editor (`BacklogKiller.html`)
* **📊 Global Diagnostics & Net Clearance Pace Engine**:
  * Live completion `%`, subject-by-subject progress bars, and remaining **Lectures (`LEC`)**, **DPPs (`DPP`)**, and **Homework (`HW`)**.
  * **Live Batch Mode**: Subtracts ongoing weekly live classes (`incoming hrs/wk`) from your study pace so you see your *true net backlog reduction* and exact **Clearance Target Date** (plus exact `+hrs/wk` needed if falling behind).
  * **Self-Paced Mode**: Ideal after syllabus completion or during revision sprints.
  * Configurable lecture length, playback speed (`0.5x–3.0x`), DPP/HW durations, and custom weekly study hour targets.
* **⚡ Quick Subjects Hub**:
  * Side-by-side active subject cards with chapter selector dropdowns, threat-level borders, `-` / `+` steppers, **Edit** modal, **Max Out**, and **Auto +N All Subjects** preset.
* **📅 Smart Focus & Today's Live Queue**:
  * Automatically highlights your **Quick Win** (chapter closest to 100%) and **Biggest Bottleneck** (highest pending hours).
  * Queue tasks linked directly to chapters (ticking them updates chapter progress automatically) or standalone tasks like Mock Tests and Revision.
* **⏱️ Built-in Focus Timer, Streaks & Logs**:
  * `25m` / `50m` / `90m` / `2h Lec` focus timer with completion chime, daily cleared count, consecutive-day streak pill, and tagged logs (`Note`, `Mock Test`, `Milestone`, `Focus`).
* **⚙️ Full Subject & Chapter Customization**:
  * Add, rename, recolor, pause, or delete subjects; load starter templates (**JEE PCM**, **JEE 5-Subject**, **NEET**, **Custom**); search & filter chapters (*Pending*, *High Priority*, *All*); and store chapter notes.
* **↩️ History, Themes & Portable Backups**:
  * Full **Undo / Redo** (`Ctrl+Z` / `Ctrl+Y`), 5 themes (*Midnight Violet*, *AMOLED Black*, *Emerald Focus*, *Warm Sunset*, *Clean Light*), `.json` file export/import, and UTF-8 safe Base64 backup strings.

### 2. Parent / Mentor Viewer (`viewer.html`)
* **Strict Read-Only View**: Zero edit controls or editor redirects—safe for parents and mentors to inspect anytime.
* **Interactive Forecast Scenarios**: Preview how `+1 hr/day` or `+2 hrs/day` changes the estimated completion date without altering saved settings.
* **Android Chrome Optimized**: Crisp Dark & Light themes, `16px` inputs (no auto-zoom), `40px+` touch targets, and zero horizontal scrolling.
* **Shareable Summary & Bottom Cloud Panel**: One-tap WhatsApp-ready **Share Summary** button, with the **Connect a Cloud Bin** panel neatly placed at the very bottom.

---

## ☁️ Cloud Sync Setup (Optional — PC ↔ Phone & Parent Viewer)

1. Create a free account on **[JSONBin.io](https://jsonbin.io/)**.
2. Create a new bin (with `{}`) and copy its **Bin ID** and your **Master API Key** *(optionally create a **Read-Only Access Key** for sharing `viewer.html`)*.
3. Open `BacklogKiller.html`, paste your **Bin ID** and **Master API Key** under **Cloud Sync Engine**, and click **Push to Cloud** (keys are saved only in your browser's `localStorage`).
4. To share live progress with parents or open on your phone:
   * Open `viewer.html` and connect via the bottom **Connect a Cloud Bin** section, **OR**
   * Click **Share Viewer** in the editor to copy a direct link (`viewer.html?bin=YOUR_BIN_ID`).

---

## ⌨️ Keyboard Shortcuts (Editor)

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Z` / `Cmd + Z` | Undo last change |
| `Ctrl + Y` / `Ctrl + Shift + Z` | Redo change |
| `Esc` | Close active modal |

---

## 🤖 Extend & Customize with AI

Because the app is completely self-contained inside `BacklogKiller.html` (and `viewer.html`), you can customize anything easily:
1. Open ChatGPT, Claude, or Gemini and paste `BacklogKiller.html`.
2. Ask for your change (e.g., *"Add a Mock Test score tracker table"* or *"Change default lecture length to 1.5 hours"*).
3. Save the updated HTML file and refresh your browser.

---

## 📄 License & Credits

Open-source under the [MIT License](LICENSE).  
Built by **Shreyash Mishra** ([@SenseGamein1](https://github.com/SenseGamein1)).
