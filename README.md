<p align="center">
  <img src="assets/banner.jpg" alt="CamPilot — Gamepad Camera Gimbal & SpaceMouse Controller for Blender" width="680" />
</p>

<h1 align="center">CamPilot &amp; CamPilot Pro</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Status-v1.0.0%20Final%20Testing-f59e0b?style=flat-square" alt="Status: v1.0.0 Final Testing" />
  <img src="https://img.shields.io/badge/Blender-4.2%20%E2%80%93%205.x-EA7600?style=flat-square&logo=blender&logoColor=white" alt="Blender 4.2 - 5.x" />
  <img src="https://img.shields.io/badge/Platform-Windows%20(XInput)-0078D6?style=flat-square" alt="Windows XInput" />
  <img src="https://img.shields.io/badge/License-GPL--3.0--or--later-blue?style=flat-square" alt="License" />
</p>

Turn any Xbox / XInput gamepad into a **60 Hz Cinema Camera Gimbal, 6-DOF Viewport SpaceMouse, and Object Pilot** inside **Blender 4.2 – 5.x** — with **zero external dependencies** (native `ctypes` + Windows `xinput1_4.dll`).

> **Coming Soon (v1.0.0 in Final Windows Testing):**  
> Star or Watch this repository to get notified as soon as **CamPilot Standard (Free)** and **CamPilot Pro ($5)** launch!

---

## Key Highlights
- **60 Hz Non-Blocking Modal Control:** Smooth real-time gamepad control with radial deadzones, sensitivity curves, and 1st/2nd-order S-curve gimbal damping.
- **Viewport SpaceMouse:** Navigate Blender's 3D Viewport effortlessly with dual sticks and triggers — no expensive hardware required.
- **Camera Gimbal & Live Keyframe Recording:** Record buttery-smooth `Location`, `Rotation`, and `Lens` F-Curves live, complete with automatic Gaussian smoothing, RDP keyframe simplification, and Bezier Ease-In/Out handles (full **Blender 4.2–4.5 & 5.x Slotted Actions** support).
- **Orbit-Lock & Persistent Start Pose Reset:** Lock orbit around any hero subject and snap back to your saved start pose in one click.
- **Live Viewport HUD:** Compact lower-center `gpu`/`blf` HUD showing active mode, controller port, blinking `● REC`, speed, damping, focal length, and camera follow status.

---

## CamPilot Standard vs. CamPilot Pro

| Capability | CamPilot Standard (Free) | CamPilot Pro ($5) |
| :--- | :---: | :---: |
| **Viewport SpaceMouse** (6-DOF 3D Viewport Navigation) | Yes | Yes |
| **Camera Gimbal & Live Keyframe Recording** (`Location`, `Rotation`, `Lens`) | Yes | Yes |
| **Auto-Smooth, RDP Simplify & Bezier Ease In/Out** (Blender 4.2–5.x Slotted Actions) | Yes | Yes |
| **Orbit-Lock, Persistent Start Pose Reset & Live Viewport HUD** | Yes | Yes |
| **Object Pilot & Record Mode** *(View-Relative, Drone + Auto-Bank, True 360° Flight Sim, Vehicle/Car)* | — | **Yes** |
| **Camera Follow Mode** *(Chase Cam & Tripod Track + Live Follow Recording + LB/RB Zoom + Turbulence Shake)* | — | **Yes** |
| **Ground / Road Snap & Wall Collision** *(4-wheel vehicle road & slope alignment, hierarchy bounding-box bumper collision, Camera Eye-Height terrain walking & wall sliding)* | — | **Yes** |
| **Organic Handheld Breathing / Camera Shake** | — | **Yes** |
| **8 Cinema Feel Presets** *(Cinema Crane, Handheld Doc, FPV Drone, Turntable, ArchViz Walk, Macro / Product, Action Chase, Zero-G Space)* | — | **Yes** |

---

## Documentation & Roadmap
- 📖 **[Read the CamPilot v1.0.0 User Guide](USER_GUIDE.md)**
- **v1.0.0 (Current — Final Testing):** Windows (`xinput1_4.dll`) release of CamPilot Standard (Free) & CamPilot Pro ($5).
- **v1.1.0 (Planned):** Native zero-dependency PlayStation DualSense / DualShock 4 HID support on Windows, plus cross-platform gamepad backends for Linux (`/dev/input/js0`) and macOS (`GameController.framework` / `IOKit`).

---

## Requirements & Controller Support
- **Blender** 4.2.0 or newer (verified on Blender 4.2 LTS – 5.3.0)
- **Windows** (64-bit)
- **Native Plug-and-Play Controllers:** Any Xbox / XInput-compatible controller (Xbox Series X|S, Xbox One, Xbox 360, 8BitDo, Logitech F310/F710, Flydigi, etc.)
- **PlayStation Controllers (PS5 DualSense / PS4 DualShock 4):** Fully supported on Windows via **[DS4Windows](https://ds4-windows.com/)** (free) or **DualSenseX** (emulating XInput; Cross = `A`, Circle = `B`, Square = `X`, Triangle = `Y`, L2/R2 = `LT/RT`). Native direct PlayStation HID support is planned for v1.1.0.

## Feedback, Feature Requests & Discussions
- **Bug Reports & Feature Requests:** Open a structured report in **[Issues](https://github.com/krisppy/CamPilot/issues/new/choose)**.
- **Questions, Controller Tips & Ideas:** Join the community in **[Discussions](https://github.com/krisppy/CamPilot/discussions)**.
