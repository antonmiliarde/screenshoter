# 📸 Skrinshoter

**A production-grade Windows screenshot & screen-recording utility** with global hotkeys, region selection, inline annotation editor, and a freemium license backend.
<img width="1414" height="1448" alt="image" src="https://github.com/user-attachments/assets/9bef8ca0-5f55-4ef0-8be3-67231c8798df" />



Skrinshoter solves a practical desktop workflow problem: capture exactly what you need (region, window, monitor, or full desktop), copy it to the clipboard instantly, optionally annotate it, and record screen video with synchronized audio — all from the system tray, without leaving the app you are working in.

> **Platform:** Windows 10/11 only. The codebase relies on Win32 APIs (`RegisterHotKey`, low-level mouse hooks, `SetWindowDisplayAffinity`, WMI-based HWID).

---

## ✨ Key Features

### Screenshot capture

| Feature | Description |
|--------|-------------|
| **Region overlay** | Full-screen translucent overlay with crosshair selection, live dimensions, and `Esc` to cancel |
| **4 capture modes** | Region, active window, active monitor, full virtual desktop (multi-monitor aware) |
| **Global hotkeys** | Independent bindings per mode (defaults: `F9` / `F7` / `F8` / `F6`) via WinAPI `RegisterHotKey` |
| **LMB + RMB chord** | Optional mouse-gesture capture with configurable delay (`mouseChordDelayMs`, 50–500 ms) and RMB suppression |
| **Clipboard-first flow** | Captures go to the clipboard by default; disk save is optional |
| **Lossless PNG / JPEG** | PNG with `compress_level=0`; JPEG export supported |
| **Cursor compositing** | Optional cursor overlay and highlight ring on still captures (Win32 + Pillow/NumPy pipeline) |
| **Ctrl → editor** | Hold `Ctrl` during capture to open the annotation editor instead of clipboard-only flow |
| **Capture feedback** | Optional shutter sound (`winsound` / Qt Multimedia) |

### Annotation editor

| Tool | Notes |
|------|-------|
| Hand (pan) | Navigate large captures |
| Arrow, line, rectangle | Vector shapes with color & stroke width |
| Brush & highlighter | Freehand strokes |
| Text & numbered markers | Labels and callouts |
| Eraser & object eraser | Pixel and stroke-level undo |
| Region blur | PIL `ImageFilter`–based privacy blur |
| Undo stack | Non-destructive edit history |
| Fullscreen session | `EditorSession` for immersive editing after region capture |

### Screen recording

| Feature | Description |
|--------|-------------|
| **Region or full-screen** | `VideoRegionOverlay` for area selection |
| **H.264 via FFmpeg** | Live rawvideo → H.264 pipe (`imageio-ffmpeg` bundled binary) |
| **Adaptive FPS** | Quality slider maps to FPS, scale, and CRF; caps FPS by resolution |
| **Microphone + loopback** | `sounddevice` + `PyAudioWPatch` for mic and system audio |
| **Timer & shutdown** | Optional auto-stop timer; optional PC shutdown after save |
| **Progress UI** | `ProgressOverlay` during finalize/mux |

### System integration

- **System tray** background service with settings, capture, and video actions  
- **Single-instance app** via `QLocalServer` (second launch focuses existing window)  
- **Windows autostart** (`HKCU\...\Run`)  
- **i18n** — English, Russian, German (`app/locale/*.json`)  
- **Configurable save paths** for screenshots and video  

### Free vs PRO (freemium)

| Tier | Access |
|------|--------|
| **Free (Basic)** | Full capture workflow, editor UI, clipboard flow |
| **PRO** | **Export/save from the editor** (`license_gate.can_export_from_editor`) — requires login + `pro` / `premium` tariff on IT Solutions Hub |
| **Admin build** | `SKRINSHOTER_FREE_ADMIN=1` / `Screenshoter_free_version_admin` — all features unlocked locally, no Hub login |

Authentication uses **HWID binding** (SHA-256 of WMI hardware IDs), JWT token storage, 8-hour heartbeat, and 72-hour offline grace.

---

## 🛠 Tech Stack & Architecture

### Core application

| Layer | Technology |
|-------|------------|
| **UI framework** | [PyQt6](https://www.riverbankcomputing.com/software/pyqt/) — widgets, system tray, overlays, signals/slots |
| **Screen capture** | [mss](https://github.com/BoboTiG/python-mss) — fast cross-monitor framebuffer grab |
| **Image I/O** | [Pillow](https://python-pillow.org/) — decode/encode, clipboard, blur filter |
| **Video / CV pipeline** | [OpenCV](https://opencv.org/) (`cv2`) + [NumPy](https://numpy.org/) — BGR frame buffers, resize, cursor overlay on video frames |
| **Encoding** | [imageio-ffmpeg](https://github.com/imageio/imageio-ffmpeg) — ships FFmpeg for H.264 live encode and audio mux |
| **Audio** | [sounddevice](https://python-sounddevice.readthedocs.io/) + [PyAudioWPatch](https://github.com/s0d3s/PyAudioWPatch) — WASAPI loopback on Windows |
| **Global input** | `keyboard` library + custom **WinAPI** hotkey host (`RegisterHotKey` / `WM_HOTKEY`) |
| **Native hooks** | `ctypes` — `WH_MOUSE_LL` low-level mouse hook for LMB+RMB chord detection and RMB suppression |
| **Packaging** | PyInstaller (`skrinshoter.spec`) + Inno Setup installers |
| **HTTP / licensing** | `requests` → IT Solutions Hub REST API |

### Architecture overview

```
┌─────────────────────────────────────────────────────────────┐
│  QApplication + ScreenshotApp (main.py)                     │
│  ├── QSystemTrayIcon + SettingsWindow                       │
│  ├── CaptureHotkeyManager / HotkeyManager (win_hotkeys.py)  │
│  ├── MouseChordManager (mouse_manager.py)                   │
│  ├── SelectionOverlay / VideoRegionOverlay                  │
│  ├── EditorWindow / EditorSession                           │
│  ├── VideoRecorder (background thread + FFmpeg subprocess)  │
│  └── LicenseHubClient (requests + local token cache)        │
└─────────────────────────────────────────────────────────────┘
         │                              │
         ▼                              ▼
   mss + Pillow + OpenCV          Hub API (JWT, HWID)
   NumPy frame pipeline           %LOCALAPPDATA%\Skrinshoter\
```

### ML / AI note (factual)

This project is **not** built around trained ML models or LLM APIs. The closest technical overlap with ML engineering is the **computer-vision media stack**: NumPy array operations, OpenCV frame processing, real-time cursor compositing, adaptive bitrate/FPS heuristics, and FFmpeg encoding — i.e. classical CV / multimedia pipelines rather than neural inference.

If you are evaluating this repo for ML roles, the relevant strengths are **low-latency media processing**, **native OS integration**, and **production SaaS licensing** — not model training or deployment.

---

## ⚙️ How It Works (Under the Hood)

### 1. Capture orchestration (`main.py`)

1. User triggers capture via hotkey, tray menu, or LMB+RMB chord.  
2. `_start_capture_for_mode()` schedules the correct handler after a short debounce (120 ms).  
3. **Region mode** → `SelectionOverlay` (frameless, top-most, `WA_TranslucentBackground`).  
4. **Instant modes** → `grab_active_window()` / `grab_active_screen()` / `grab_full_desktop()` via `mss`.  
5. `store_capture()` (`capture_flow.py`) either copies to clipboard, saves to disk, or writes a temp file for the editor.

### 2. Global hotkeys (`win_hotkeys.py`, `hotkey_manager.py`)

- A hidden 1×1 Qt widget owns the Win32 window handle.  
- `RegisterHotKey` binds `MOD_NOREPEAT` + virtual-key codes.  
- `WM_HOTKEY` is handled in the Qt event loop; callbacks are marshalled to the main thread via `QTimer.singleShot(0, ...)`.  
- Falls back to the `keyboard` library if WinAPI registration fails.

### 3. Mouse chord (`mouse_manager.py`)

- Dedicated thread runs a `WH_MOUSE_LL` hook proc.  
- Chord = LMB and RMB down within `mouseChordDelayMs`.  
- After detection: emit Qt signal, arm RMB suppression until both buttons release, optionally `WM_CANCELMODE` to dismiss context menus.  
- Polling backup via `GetAsyncKeyState` if the hook thread fails to install.

### 4. Screen capture (`capture.py`)

- Virtual desktop bounds computed from `QGuiApplication.screens()` for multi-monitor setups.  
- Active window rect via `GetForegroundWindow` + `GetWindowRect` (skips minimized windows).  
- Cursor overlay: Win32 cursor snapshot + Pillow drawing for highlight ring (`capture_feedback.py`).

### 5. Video recording (`video_recorder.py`)

1. `mss` grabs frames from the selected `QRect` on a worker thread.  
2. Frames converted to contiguous NumPy BGR arrays; optional cursor effects applied per frame.  
3. `_LiveFfmpegWriter` pipes rawvideo to FFmpeg (`-c:v libx264`, CRF/preset from quality slider).  
4. `AudioRecorder` captures mic and/or loopback in parallel.  
5. Finalize thread muxes audio + video to MP4; emits progress via Qt signals.

### 6. License & feature gating (`license_hub.py`, `license_gate.py`)

- HWID = `SHA-256(board_serial | processor_id | uuid)` from WMI (`Win32_ComputerSystemProduct`, etc.).  
- Login → JWT stored in `%LOCALAPPDATA%\Skrinshoter\access_token.txt`.  
- Periodic `verify_hwid` + `license_status`; offline allowed up to 72 h from last successful check.  
- `editor_export_block_message()` gates save/export unless `is_pro()`.

### 7. Single-instance & background mode

- `QLocalServer` name: `ScreenshotApp_LocalServer_v1` (or `ScreenshotApp_FreeAdmin_v1`).  
- `run_app.py --background` starts tray-only without showing settings.  
- Overlays use `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)` so UI chrome is invisible to capture/recording.

---

## 🚀 Installation & Local Setup (Developers)

### Prerequisites

- **Windows 10/11** (x64)  
- **Git**  
- Optional: **Inno Setup 6** (only if you build installers)

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/skrinshoter.git
cd skrinshoter
```

> Source code lives in the `Технические данные/` directory (literally “technical data” in Russian). All commands below assume that folder.

### 2. Enter the project directory

```powershell
cd "Технические данные"
```

### 3. Python environment

**Option A — bundled portable runtime (recommended, matches production builds)**

The repo may include `runtime/python/`. If missing, run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\setup_portable_python.ps1
```

**Option B — your own virtual environment**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 4. Install dependencies

```powershell
.\runtime\python\python.exe -m pip install -r requirements.txt
```

### 5. Run from source

```powershell
# Foreground (opens settings on first run)
.\runtime\python\pythonw.exe run_app.py

# Background tray service
.\runtime\python\pythonw.exe run_app.py --background
```

Or double-click `запустить приложение.vbs` in the repo root (hidden PowerShell → `launch.ps1`).

### 6. Configuration & logs

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\Skrinshoter\config.json` | User settings |
| `%LOCALAPPDATA%\Skrinshoter\launch.log` | Runtime / debug log |

### 7. Build a standalone executable (optional)

```powershell
# User installer (Hub login + PRO gating)
powershell -NoProfile -ExecutionPolicy Bypass -File .\build_setup.ps1 -Variant User

# Admin installer (no login, all features)
powershell -NoProfile -ExecutionPolicy Bypass -File .\build_setup.ps1 -Variant Admin
```

Outputs (repo root):

- `Skrinshoter_Setup.exe`  
- `Screenshoter_free_version_admin_Setup.exe`

---

## 📦 How to Run the Pre-compiled Binary

For end users who do not need the source:

1. Open the **[Releases](https://github.com/<your-username>/skrinshoter/releases)** page on GitHub.  
2. Download **`Skrinshoter_Setup.exe`** (standard) or **`Screenshoter_free_version_admin_Setup.exe`** (offline admin build).  
3. Run the installer and follow the wizard (Inno Setup).  
4. Launch **Skrinshoter** from the Start Menu or system tray.  
5. On first run: choose a save folder, assign hotkeys, and click **Start service** so global hotkeys become active.

No separate Python installation is required — the installer ships a PyInstaller bundle with embedded runtime and FFmpeg.

---

## 📁 Repository Layout

```
skrinshoter/
├── README.md
├── запустить приложение.vbs      # Silent dev launcher
├── собрать setup.bat             # Build user installer
├── Логотипы/                     # Brand assets (icons)
└── Технические данные/           # Application source
    ├── run_app.py                # Entry point
    ├── main.py                   # ScreenshotApp orchestrator
    ├── app/                      # Feature modules
    │   ├── capture.py
    │   ├── video_recorder.py
    │   ├── editor.py
    │   ├── license_hub.py
    │   └── ...
    ├── requirements.txt
    ├── skrinshoter.spec          # PyInstaller spec
    └── installer/                # Inno Setup scripts
```

---

## 📄 License

**Freemium application software.**

- **Capture, hotkeys, tray service, and editor UI** are usable without payment.  
- **Saving/exporting annotated images from the editor** requires a **PRO** subscription via [IT Solutions Hub](https://itsoulutions.ru/vorozheikinithub).  
- The **admin build** (`Screenshoter_free_version_admin`) bypasses Hub authentication for local/testing use (`FreeLicenseHubClient`).

Source code in this repository is published for portfolio and evaluation purposes. **No `LICENSE` file is bundled yet** — if you intend to open-source the codebase on GitHub, add an explicit license (e.g. MIT for source, with a note that the Hub API and PRO tier remain a commercial service).

Third-party dependencies retain their own licenses (PyQt6 GPL/commercial, OpenCV, FFmpeg, etc.).

---

## 👤 Author

Built as a full-stack desktop product: native Windows integration, real-time media pipelines, and SaaS license enforcement in a single shipped utility.

**Contact / links:** add your GitHub profile, LinkedIn, and portfolio URL here before publishing.
