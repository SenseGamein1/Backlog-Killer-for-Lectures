# ⚔️ Backlog Killer

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)

**Backlog Killer** is a fast, zero-dependency, single-file tracking dashboard built to help students systematically eliminate pending lectures, DPPs, and homework backlogs. Running completely in your browser (offline or hosted), it transforms an overwhelming pile of pending classes into a concrete timeline, daily plan, and clear win condition.

---

## 🎯 Motivation: Why This Exists

Traditional to-do lists fail when it comes to intense exam prep (like JEE, NEET, or semester crunches). When you're behind on 30+ lectures, DPPs, and homework sheets—while *new* live classes are still dropping every week—you don't just need a checklist. You need a **clearance strategy**.

Backlog Killer calculates your real remaining study hours (factoring in lecture duration, playback speed like `1.5x`, DPP/HW effort, and ongoing weekly live batch load) to give you a realistic **Clearance Target Date** and a fast daily execution loop.

---

## ✨ Features

* **📊 Global Diagnostics Matrix & Net Pace Engine**:
  * Tracks total completion `%` and breaks down pending **Lectures (LEC)**, **DPPs**, and **Homework (HW)** with subject-wise progress strips.
  * Supports **Live Batch Mode** (subtracts weekly incoming classes so you see *net* backlog reduction) and **Self-Paced Mode** (pure backlog / target hours), plus customizable lecture length, playback speed (`0.5x–3x`), and custom weekly hour targets.
* **⚡ Quick Subjects Hub**:
  * Side-by-side active subject cards with chapter dropdowns, threat-level color indicators, `-` / `+` steppers, inline modal editing, and one-click **Max Out** + **Auto +N All Subjects** preset.
* **📅 Smart Focus & Today's Live Queue**:
  * Automatically surfaces your **Quick Win** (closest chapter to 100%) and **Biggest Bottleneck** (highest remaining hours).
  * Queue tasks linked directly to chapters (so ticking them updates your chapter progress!) or standalone tasks like mock tests and revision.
* **🔥 Streak Counter, Focus Timer & Historical Logs**:
  * Built-in Pomodoro / Lecture Focus Timer (`25m`, `50m`, `90m`, `2h Lec`), daily cleared counter, consecutive-day streak pill, and filterable note/test/action logs.
* **⚙️ Full Subject & Chapter Management**:
  * Add, rename, recolor, pause, or delete subjects; load starter templates (**JEE PCM**, **JEE 5-Subject**, **NEET**, or **Custom**); search/filter chapters by Pending or High Priority; and review finished chapters in the collapsible Archive.
* **👁️ Read-Only Viewer Mode & `viewer.html`**:
  * Toggle Viewer Mode in one click (or open [`viewer.html`](viewer.html)) to inspect your progress safely or share a read-only JSONBin link across devices.
* **☁️ Cloud Sync & Offline Portability**:
  * Sync between PC and phone via free [JSONBin.io](https://jsonbin.io/) bins (keys stored locally in your browser only), export/import `.json` backup files, or copy UTF-8 safe Base64 state strings.
* **↩️ Full Undo / Redo & Themes**:
  * `Ctrl+Z` / `Ctrl+Y` history stack across edits, plus 5 themes (Midnight Violet, AMOLED Black, Emerald Focus, Warm Sunset, Clean Light).

---

## 🚀 Getting Started

### Option 1: Use Online (Zero Setup)
* **[🌐 Launch Backlog Killer](https://sensegamein1.github.io/Backlog-Killer-for-Lectures/BacklogKiller.html)**
* **[👁️ Open Read-Only Viewer](https://sensegamein1.github.io/Backlog-Killer-for-Lectures/viewer.html)**

Bookmark the page for daily use—your progress auto-saves in your browser's `localStorage`.

### Option 2: Run Offline on Your PC
1. Download **[BacklogKiller.zip](https://github.com/SenseGamein1/Backlog-Killer-for-Lectures/archive/refs/heads/main.zip)** and extract it (or download `BacklogKiller.html` directly).
2. Double-click `BacklogKiller.html` to open it in Chrome, Edge, Safari, or Firefox.

---

## ☁️ Setting Up Cloud Sync (Optional)

To sync progress between your laptop and phone:
1. Create a free account at [JSONBin.io](https://jsonbin.io/).
2. Create a new bin (with `{}` or any valid JSON) and copy its **Bin ID** and your **Master API Key** (or a Read-Only **Access Key** for sharing `viewer.html`).
3. Paste the **Bin ID** and **Key** into the **Cloud Sync Engine** panel inside `BacklogKiller.html`.
4. Click **Push to Cloud** after updating, and **Pull from Cloud** on your other device.
5. *(Optional)* Click **Share Viewer** to copy a `viewer.html?bin=...` link for read-only progress checking.

---

## 🤖 Extend and Modify with AI

Because the entire app lives in a clean single HTML file (`BacklogKiller.html`), you can customize it anytime:
1. Open ChatGPT, Claude, or Gemini and paste `BacklogKiller.html`.
2. Ask for any tweak (e.g., *"Add a Mock Test score chart"* or *"Change default lecture length to 1.5 hours"*).
3. Save the updated HTML file and reload your browser.

---

## 📄 License

Open-source under the [MIT License](LICENSE). Built by **Shreyash Mishra** ([@SenseGamein1](https://github.com/SenseGamein1)).
