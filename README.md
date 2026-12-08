<div align="center">

# 🖐️ Touchless Virtual Mouse

**Real-time AI-powered hand-gesture mouse, presentation controller, and air-canvas built with Computer Vision & Machine Learning.**

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-0097A7?style=for-the-badge&logo=google&logoColor=white)](https://developers.google.com/mediapipe)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-MLP%20Classifier-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![CustomTkinter](https://img.shields.io/badge/CustomTkinter-Modern%20UI-00D2FF?style=for-the-badge)](https://github.com/TomSchimansky/CustomTkinter)

</div>

---

## ✨ Overview

**Touchless Virtual Mouse** turns any standard webcam into a responsive, hands-free desktop controller. Using **MediaPipe Hands** for 21-point hand landmark extraction and a custom **3-layer Multi-Layer Perceptron (MLP)** paired with geometric finger-state rules, it delivers smooth cursor control, slide navigation, and freehand screen annotation inside a dark-themed **CustomTkinter** desktop interface.

---

## 🚀 Key Features

- **🎯 Three Dedicated Operating Modes**
  - **Cursor Tracking:** Precision index-finger pointer control with pinch-to-click and gesture-based double-click to open files.
  - **Presentation Mode:** Touchless open-palm horizontal swipes (`Left` / `Right`) for slides and PDFs, with seamless cursor fallback.
  - **Air-Canvas & Whiteboard:** Full-screen transparent overlay to draw directly over any window, plus a one-click opaque Whiteboard mode, 5 brush colors, spot erasing, and fist-hold clear.
- **🔒 Accidental-Input Safety Lock:** Boots in `LOCKED` mode by default. Hold a **Peace Sign for 2 seconds** (with an on-screen progress bar) or click the UI toggle to switch between `LOCKED` and `ACTIVE`.
- **🌊 Adaptive EMA Cursor Smoothing:** Exponential Moving Average filtering with a micro-jitter deadzone (`4.0 px`) and velocity-adaptive alpha scaling so small adjustments stay steady while fast movements remain snappy.
- **👤 Primary User Depth Filter:** Automatically tracks the closest/largest hand in frame to ignore background people—toggleable live from the settings panel.
- **⚡ Low-Latency Multi-Threaded Pipeline:** Runs camera capture and inference on a dedicated background thread, using native DPI-aware `user32.SetCursorPos` on Windows (and `pyautogui` on macOS/Linux).
- **🧠 Built-in Data Collection & Retraining:** Includes tools to record your own hand-landmark dataset and retrain the MLP classifier in seconds.

---

## ✋ Gesture Reference

### Global Controls
| Gesture | Trigger | Action |
| :--- | :--- | :--- |
| ✌️ **Peace Sign** | Hold for `2.0 s` | Toggle system between **LOCKED** and **ACTIVE** |

### Cursor Mode
| Gesture | Trigger | Action |
| :--- | :--- | :--- |
| ☝️ **Index Finger** | Move inside active bounding box | Move OS cursor smoothly |
| 🤏 **Thumb + Index Pinch** | Pinch together (`ratio < 0.22`) | **Left Click** (cursor freezes while pinching to prevent drift) |
| 🤘 **Index + Pinky Up** | Raise index & pinky (middle & ring down) | **Double Click / Open File** (`0.6 s` cooldown) |

### Presentation Mode
| Gesture | Trigger | Action |
| :--- | :--- | :--- |
| 🖐️ **Open Palm Swipe Right** | All 4 fingers up, swipe right | **Next Slide / Page** (`Right Arrow`) |
| 🖐️ **Open Palm Swipe Left** | All 4 fingers up, swipe left | **Previous Slide / Page** (`Left Arrow`) |
| ☝️ **Non-Palm Gestures** | Any other hand pose | Automatically falls back to **Cursor Mode** |

### Air-Canvas Mode
| Gesture | Trigger | Action |
| :--- | :--- | :--- |
| ☝️ **Single Index Finger** | Index up only (`pinch_ratio >= 0.32`) | **Draw** with selected brush color (or erase if Eraser tool is toggled) |
| 🤟 **Three Fingers Up** | Index + Middle + Ring up (pinky down) | **Spot Eraser** (erases strokes inside the orange ring) |
| ✊ **Closed Fist** | Hold closed fist for `0.8 s` | **Clear Canvas** (removes all strokes) |
| 🤏 **Thumb + Index Pinch** | Pinch while not drawing/erasing | **Left Click** (interact with floating toolbar buttons) |
| `Esc` Key | Press on keyboard | Minimize Whiteboard / Overlay |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A["Webcam Feed<br/>(OpenCV 640x480)"] --> B["HandTracker<br/>(vision_engine.py)"]
    B --> C["Primary Hand Selection<br/>& 42-D Wrist Normalization"]
    C --> D["MLP Classifier<br/>(gesture_model.pkl)"]
    C --> E["Geometric Finger States<br/>(FingerHelper)"]
    D --> F["StateMachine & Mode Router<br/>(camera_engine.py + logic_core.py)"]
    E --> F
    F --> G["OS Cursor & Keys<br/>(Win32 API / PyAutoGUI)"]
    F --> H["Desktop UI & Air-Canvas Overlay<br/>(ui_layout.py)"]
```

### Module Breakdown

| File | Responsibility |
| :--- | :--- |
| `main.py` | Application entry point; initializes the CustomTkinter window, `CameraEngine` thread, and `VirtualMouseUI`. |
| `camera_engine.py` | Threaded video loop, ROI-to-screen coordinate mapping, mode handlers (`CURSOR`, `PRESENTATION`, `AIR_CANVAS`), FPS/latency telemetry, and OS input dispatch. |
| `vision_engine.py` | MediaPipe Hands wrapper (`HandTracker`), bounding-box-based Primary User Depth Filter, and scale/translation-invariant 42-feature landmark normalization. |
| `logic_core.py` | Core algorithms: `MathHelper`, `FingerHelper`, `EMASmoother` (adaptive deadzone filter), `StateMachine` (2s lock/unlock), and `SwipeDetector`. |
| `ui_layout.py` | Dark-mode CustomTkinter dashboard, gradient background, sidebar controls, live video & metrics panel, settings sliders, and full-screen transparent/whiteboard Air-Canvas overlay. |
| `data_collector.py` | Interactive OpenCV utility to capture 60-sample bursts of normalized landmarks into `gesture_dataset.csv`. |
| `train_mlp.py` | Trains a 3-layer `MLPClassifier(64, 32, 16)` on `gesture_dataset.csv` and serializes it to `gesture_model.pkl`. |
| `gesture_dataset.csv` | Pre-collected dataset (180 labeled samples across `Fist`, `Open_Palm`, and `Peace_Sign`). |
| `gesture_model.pkl` | Pre-trained serialized scikit-learn MLP model ready to run out of the box. |
| `Gesture_Mouse_AI_Proposal.pdf` | Project proposal and design documentation. |

---

## 🛠️ Tech Stack

| Category | Library / Tool |
| :--- | :--- |
| **Computer Vision** | OpenCV (`opencv-python`), MediaPipe (`mediapipe`) |
| **Machine Learning** | scikit-learn (`MLPClassifier`), NumPy, Pandas |
| **Desktop GUI** | CustomTkinter, Tkinter, Pillow (PIL) |
| **OS Automation** | Win32 `user32` / `shcore` (Windows), PyAutoGUI (cross-platform) |

---

## ⚙️ Installation & Usage

### Prerequisites
- **Python 3.9 – 3.11** (recommended for MediaPipe compatibility)
- A working **webcam**

### 1. Clone the Repository
```bash
git clone https://github.com/mhmd-bn-shzd/Virtual-Mouse.git
cd Virtual-Mouse
```

### 2. Create a Virtual Environment (Recommended)
```bash
# Windows (PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install opencv-python mediapipe customtkinter pillow pyautogui numpy pandas scikit-learn
```

### 4. Run the Application
```bash
python main.py
```

> **Tip:** Once the window opens, hold a **Peace Sign** for 2 seconds (or click the red **LOCKED** button on the right panel) to activate gesture control.

---

## 🎛️ Dashboard Controls

- **Left Sidebar:** Switch between **Cursor Tracking**, **Presentation Mode**, and **Air-Canvas**; pick brush colors (`Cyan`, `Red`, `Green`, `Yellow`), toggle **Spot Eraser**, toggle **Whiteboard**, or **Clear Canvas**.
- **Center View:** Live mirrored webcam feed with hand skeleton, active cursor mapping frame, gesture banners, and real-time `Mode | FPS | Latency | Gesture` telemetry.
- **Right Panel:**
  - **Status Toggle:** Manual `LOCKED` / `ACTIVE` button.
  - **Smoothing Slider (`0.10` – `0.88`):** Higher values produce steadier cursor motion.
  - **Cursor Speed Slider (`0.5x` – `1.8x`):** Adjusts the active tracking bounding box size.
  - **Primary User Depth Filter:** Locks tracking onto the closest hand when multiple hands appear.

---

## 🧪 Training Your Own Gesture Model

A pre-trained `gesture_model.pkl` is already included, so you can run `main.py` immediately. If you want to adapt the classifier to your own hand or lighting conditions:

1. **Collect Landmark Data**
   ```bash
   python data_collector.py
   ```
   Press a key to record a **60-frame burst** for each gesture:
   - `F` — `Fist`
   - `P` — `Open_Palm`
   - `V` — `Peace_Sign`
   - `Q` — Quit

2. **Retrain the MLP Classifier**
   ```bash
   python train_mlp.py
   ```
   This splits `gesture_dataset.csv` (80/20 train/test), trains the `(64, 32, 16)` ReLU MLP, prints test accuracy, and overwrites `gesture_model.pkl`.

---

## 📄 Documentation

For additional background on the project's motivation and design, see [`Gesture_Mouse_AI_Proposal.pdf`](./Gesture_Mouse_AI_Proposal.pdf).

---

<div align="center">

Made with ❤️ by [mhmd-bn-shzd](https://github.com/mhmd-bn-shzd)

</div>
