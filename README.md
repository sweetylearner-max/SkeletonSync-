# 🦴 SkeletonSync

![FORM Banner](https://img.shields.io/badge/SkeletonSync-00d4ff?style=for-the-badge&labelColor=04080c)
[![License: MIT](https://img.shields.io/badge/License-MIT-00d4ff.svg?style=flat-square&labelColor=04080c)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11%20(Pyodide)-39ff8a?style=flat-square&logo=python&logoColor=white&labelColor=04080c)](https://pyodide.org)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Pose%200.5-ff6b35?style=flat-square&labelColor=04080c)](https://mediapipe.dev)
[![Three.js](https://img.shields.io/badge/Three.js-r128-00d4ff?style=flat-square&labelColor=04080c)](https://threejs.org)

> A fully browser-based real-time 3D motion capture and posture analysis tool.  
> No backend. No installation. Just open in your browser and move.

---

## 🎯 What is this?

Point your webcam at yourself → the browser renders a **live 3D skeleton** that mirrors your every move — while a Python engine running entirely inside the browser analyzes your joint angles, posture, and motion dynamics in real time.

No Python installation needed. No server. Your webcam data never leaves your machine.

---

## 💡 Why is this Useful?

| Use Case | How it Helps |
|----------|-------------|
| 🏋️ Gym / Workout | Check if your squat, push-up, or deadlift form is correct |
| 🧘 Yoga | Verify pose alignment without an instructor |
| 🪑 Office Posture | Get alerted when you're slouching or leaning incorrectly |
| 🏃 Sports Analysis | Analyze running, jumping, or throwing mechanics |
| 👨‍⚕️ Physiotherapy | Record and replay patient movement for progress tracking |
| 🎓 Portfolio / Research | Rare combo of CV + WebAssembly + Python in browser |

---

## ✨ Features

### 👁️ Live Pose Detection
- Detects **33 full-body landmarks** in real time via MediaPipe BlazePose
- Runs on GPU/CPU inside the browser — no cloud calls
- 2D overlay drawn on camera feed with gradient-coloured skeleton

### 🐍 In-Browser Python Engine (`pose_engine.py`)
- **Python runs in the browser via Pyodide (WebAssembly)** — no install needed
- `ButterworthSmoother` — SciPy 2nd-order low-pass filter for jitter-free motion
- `MotionTracker` — real-time velocity and acceleration via NumPy
- `compute_angles()` — 12 joint angles using true 3D vector geometry
- `analyse_posture()` — rule-based posture checks with severity scores
- `SessionRecorder` — frame-by-frame motion recorder for replay

### 🦴 3D Skeleton (Three.js)
- Live 3D skeleton with cylinder bones and sphere joints
- Orbit (drag), zoom (scroll), pan (right-drag) controls
- Bone colour transitions: cyan → orange based on motion intensity
- Hip-anchored — skeleton stays centred regardless of where you stand

### 📐 Posture Analysis

| Check | Method |
|-------|--------|
| Shoulder drop | Y-axis ratio normalised by shoulder width |
| Spine lean | Shoulder–hip midpoint vector angle |
| Forward head posture | Nose Z-offset relative to shoulder midpoint |
| Hip tilt | Y-axis ratio normalised by hip width |
| Arm asymmetry | Elbow angle delta between left and right |

### 📊 12 Joint Angles Tracked

| Joint | Ideal Range |
|-------|------------|
| L / R Elbow | 65° – 180° |
| L / R Shoulder | 10° – 95° |
| L / R Knee | 155° – 180° |
| L / R Hip | 155° – 180° |
| Spine | 140° – 180° |
| L / R Ankle | 55° – 125° |
| Neck / Head | 50° – 90° |

### 🎬 Motion Replay
- Record any motion sequence in-session
- Replay frame-by-frame at 30 FPS on the 3D skeleton
- Shows frame count, duration, and average FPS

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **MediaPipe BlazePose** | Real-time 33-point body landmark detection |
| **Pyodide (WebAssembly)** | Python 3.11 running inside the browser |
| **NumPy** | 3D vector math for joint angle calculation |
| **SciPy** | Butterworth low-pass filter for smooth motion |
| **Three.js r128** | 3D skeleton rendering with orbit controls |
| **Canvas 2D** | 2D landmark overlay on webcam feed |

---

## 📁 Project Structure

```
FORM/
├── index.html        ← Frontend — MediaPipe, Three.js, Pyodide bootstrap, UI
├── pose_engine.py    ← Python engine — loaded in-browser by Pyodide
└── README.md
```

### Architecture

```
Webcam
  ↓
MediaPipe BlazePose (WASM)
  ↓ 33 landmarks
Pyodide → pose_engine.py
  ├── ButterworthSmoother  (SciPy)
  ├── compute_angles()     (NumPy)
  ├── analyse_posture()
  └── MotionTracker
  ↓ smoothed data + scores
Three.js → 3D Skeleton render
Canvas 2D → 2D overlay
```

---

## 🚀 How to Run

### Option 1 — Local Server

```bash
# Clone the repo
git clone https://github.com/your-username/form-pose-mirror.git
cd form-pose-mirror

# Start local server (Python)
python -m http.server 8080

# Open browser
# http://localhost:8080
```

> ⚠️ Must use a local server — `file://` won't work because Pyodide needs HTTP to load `pose_engine.py`

### Option 2 — VS Code Live Server
Install the **Live Server** extension → right-click `index.html` → **Open with Live Server**

### Option 3 — Deploy on Netlify
Drag & drop the project folder → instant live URL! ✅

---

## 🎮 Controls

| Button | Action |
|--------|--------|
| `SKELETON` | Toggle bone meshes |
| `JOINTS` | Toggle joint spheres |
| `GRID` | Toggle floor grid |
| `SMOOTH` | Toggle Butterworth filter |
| `● REC` | Start / stop recording |
| `▶ REPLAY` | Replay recorded motion |
| `RESET` | Reset 3D camera view |

---

## ⚡ Performance

| Metric | Value |
|--------|-------|
| FPS | 13–16 FPS |
| Python latency | ~20ms per frame |
| First load time | 15–30 seconds (Pyodide download) |
| Cached load time | ~2 seconds |
| Memory usage | ~400 MB |

> First load downloads Pyodide + NumPy + SciPy (~30MB). After that it's cached by the browser.

---

## 🌐 Browser Support

| Browser | Status |
|---------|--------|
| Chrome 90+ | ✅ Fully supported |
| Edge 90+ | ✅ Fully supported |
| Firefox 88+ | ✅ Supported |
| Safari 15+ | ⚠️ May need camera permission reset |
| Mobile | ⚠️ Limited — Pyodide is memory-intensive |

---

## 🙏 Acknowledgements

- [MediaPipe](https://mediapipe.dev) — BlazePose landmark detection
- [Pyodide](https://pyodide.org) — CPython compiled to WebAssembly
- [Three.js](https://threejs.org) — 3D skeleton rendering
- [NumPy](https://numpy.org) — Array math for angle computation
- [SciPy](https://scipy.org) — Butterworth signal filtering

---

<div align="center">

**Developed by Akanksha Bursu**

</div>