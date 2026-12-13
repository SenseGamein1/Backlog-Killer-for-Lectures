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
* **🎯 Exam Countdown & `jee-date-shift.txt`**:
  * Live `Days / Hours / Mins / Secs` countdown banner driven by the plain-text [`jee-date-shift.txt`](jee-date-shift.txt) config file (`DATE`, `TIME`, `SESSION`, `SHIFT`, `TITLE`).
* **📊 Compact Course Progress & Net Clearance Pace Engine**:
  * High-contrast glowing linear progress bar with 25% milestone ticks, remaining **Lectures (`LEC`)**, **DPPs (`DPP`)**, and **Homework (`HW`)** chips, plus **Compact Circular Subject Rings** positioned directly below Overall Progress on phone view.
  * **Live Batch Mode**: Subtracts ongoing weekly live classes (`incoming hrs/wk`) from your study pace so you see your *true net backlog reduction* and exact **Clearance Target Date** (plus exact `+hrs/wk` needed if falling behind).
  * **Self-Paced Mode**: Ideal after syllabus completion or during revision sprints.
* **⚡ Quick Subjects Hub**:
  * Side-by-side active subject cards with chapter selector dropdowns, Smart Focus (**Quick Win** & **Biggest Bottleneck**), `-` / `+` steppers, **Edit** modal, **Max Out**, and **Auto +N Classes** preset.
* **⏱️ Built-in Focus Timer, Streaks & Logs**:
  * `25m` / `50m` / `90m` / `2h` focus timer, daily cleared count, consecutive-day streak pill, and filterable notes (`Note`, `Mock Test`, `Milestone`).
* **⚙️ Full Subject & Chapter Customization**:
  * Add, rename, recolor, pause, or delete subjects; load starter templates (**JEE PCM**, **NEET**); search & filter chapters (*Pending*, *🔥 High Priority*, *All*); and store chapter notes.
* **↩️ History, Themes & Portable Backups**:
  * Full **Undo / Redo** (`Ctrl+Z` / `Ctrl+Y`), lightweight satin Dark & Light themes (zero mobile blur lag), `.json` file export/import, and UTF-8 safe Base64 backup strings.

### 2. Parent / Mentor Viewer (`viewer.html`)
* **Strict Read-Only View**: Zero edit controls or editor redirects—safe for parents and mentors to inspect anytime.
* **Exam Journey Timeline & Interactive Scenarios**: Live countdown + `Today → Clearance → Exam Day` timeline bar, subject workload mix bar, `+1h/day` / `+2h/day` pace previews, and 7-day momentum sparkbars.
* **Tap-to-Filter Subject Rings & Phone-First Order**: Compact circular subject rings sit directly under Overall Course Progress on phones so parents get the full picture in seconds without scrolling fatigue.
* **Bottom Cloud Panel**: One-tap **Share Summary** button, with **Connect a Cloud Bin** placed neatly at the lowermost section.

---

## ☁️ Cloud Sync Setup (Optional — PC ↔ Phone & Parent Viewer)

1. Create a free account on **[JSONBin.io](https://jsonbin.io/)**.
2. Create a new bin (with `{}`) and copy its **Bin ID** and your **Master API Key** *(optionally create a **Read-Only Access Key** for sharing `viewer.html`)*.
3. Open `BacklogKiller.html`, paste your **Bin ID** and **Master API Key** under **Cloud Sync Engine**, and click **Push to Cloud** (keys are saved only in your browser's `localStorage`).
4. To share live progress with parents or open on your phone:
   * Open `viewer.html` and connect via the bottom **Connect a Cloud Bin** section, **OR**
   * Click **Share Viewer** in the editor to copy a direct link (`viewer.html?bin=YOUR_BIN_ID`).

---

## 🌐 Hosting Your Own Personal Site on Netlify (No Re-Entering Keys)

If you want a private URL for parents (`https://your-site.netlify.app/`) that loads live data automatically without sharing `?bin=` parameters or re-typing keys on every device:

1. Create a folder (e.g. `NetlifyUpload/`) and copy in `viewer.html` **(rename it to `index.html`)**, `BacklogKiller.html` **(rename it to `editor.html`)**, and [`jee-date-shift.txt`](jee-date-shift.txt).
2. Edit `jee-date-shift.txt` with your target exam `DATE`, `TIME`, `SESSION`, `SHIFT`, and `TITLE` whenever your exam schedule updates.
3. Add a `_headers` file so search engines do not index your personal study tracker:
   ```text
   /*
     X-Robots-Tag: noindex
   ```
4. *(Optional — Private Deploys Only)* If you are hosting directly via **[Netlify Drop](https://app.netlify.com/drop)** (not a public GitHub repo!), you can bookmark your **Share Viewer** link (`https://your-site.netlify.app/?bin=YOUR_BIN_ID&key=YOUR_READ_ONLY_KEY`) **or** ask AI / edit your private local copy to pre-fill your own JSONBin `BIN_ID`, `READ_ONLY_KEY` (in `index.html`), and `MASTER_KEY` (in `editor.html`) so both pages auto-sync seamlessly across devices.
5. Drag and drop your folder onto Netlify Drop:
   * **`/` (`index.html`)** → Read-only live dashboard for parents/mentors (no editor links).
   * **`/editor.html`** → Your private editor URL to log lectures, DPPs, and notes.

> **Security note:** Never push `MASTER_KEY` or personal API keys to a public GitHub repository. Either connect keys via the UI (`localStorage`) or deploy private builds locally using Netlify Drop.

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
