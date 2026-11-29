# CamPilot v1.0.0 — User Guide

**CamPilot** turns any Xbox / XInput gamepad into a smooth SpaceMouse-style 3D Viewport navigator and a live cinema camera gimbal with keyframe recording for **Blender 4.2 – 5.x** on Windows (zero external dependencies via `ctypes` + `xinput1_4.dll`).

## Installation

1. Open **Blender 4.2 – 5.x**.
2. Go to **Edit → Preferences → Get Extensions** (or **Add-ons**).
3. Click the top-right dropdown (`▾`) and choose **Install from Disk…**.
4. Select `campilot-1.0.0-windows_x64.zip`.
5. Open the 3D Viewport sidebar (`N`) and select the **CamPilot** tab.

## Quick Start

1. Connect an Xbox / XInput controller (USB or Bluetooth).
2. Open **View3D → Sidebar (`N`) → CamPilot**.
3. Click **Start CamPilot** (polls at 60 Hz without blocking Blender's UI).
4. Choose **Viewport SpaceMouse** or **Camera Gimbal & Record** mode.

## Controller Mapping

| Input | Viewport SpaceMouse | Camera Gimbal & Record | Object Pilot & Record |
|---|---|---|---|
| **Left Stick** | Dolly / Truck (or Orbit) | Dolly / Truck (or Orbit) | Move object (View-Relative or Local Flight) |
| **Right Stick** | Pan / Tilt look-around | Pan / Tilt camera gimbal | Rotate object (Yaw / Pitch) |
| **LT / RT** | Crane down / up | Crane down / up (World Z) | Move object down / up (World Z) |
| **LB / RB** | Zoom or Roll | Focal length (`8–300 mm`) or Roll | Bank / Roll object (when in Roll mode) |
| **L3 (Left Stick)** | Toggle **LB/RB** (Zoom / Roll) | Toggle **LB/RB** (Zoom / Roll) | Toggle **LB/RB** (Zoom / Roll) |
| **R3 (Right Stick)** | Toggle **Ease In / Out** | Toggle **Ease In / Out** | Toggle **Ease In / Out** |
| **D-Pad Up / Down** | Speed `+25%` / `-25%` | **Shake Strength** `+5%` / `-5%` *(auto-enables Handheld)* | Speed `+25%` / `-25%` |
| **D-Pad Left / Right** | Gimbal Damping `-5%` / `+5%` | **Shake Speed** `-0.1 Hz` / `+0.1 Hz` | **Max Bank** `-5°` / `+5°` *(or Damping)* |
| **Y Button** | Toggle **Orbit-Lock** | Toggle **Orbit-Lock** | — |
| **A Button** | Switch to Camera & Record | **Start / Stop** live recording | **Start / Stop** live object recording |
| **B Button** | **Toggle View** (Cam / Persp) | **Toggle View** (Cam / Persp) | **Toggle View** (Cam / Persp) |
| **X Button** | **Level Horizon** | **Level Horizon** (0° roll) | **Level Object** (zero pitch/roll) |
| **Back / View** | — | **Reset to Start Pose** & clear take | **Reset to Start Pose** & clear take |

## Cinema Gimbal & Post-Record F-Curves

- **Cinema Feel Presets:** 8 one-click tuning presets (*Cinema Crane*, *Handheld Doc*, *FPV Drone*, *Turntable*, *ArchViz Walk*, *Macro / Product*, *Action Chase*, *Zero-G Space*) inside **Gimbal & Speed**.
- **Gimbal Damping (`0.00 – 0.95`):** Frame-rate independent exponential inertia for smooth, weighted cinema crane motion.
- **Handheld Breathing:** Optional organic micro-sway & vertical breathing during live camera takes (adjustable strength & Hz).
- **Object Pilot Control Styles:**
  - **View-Relative:** Move props, lights, and Empties relative to your screen.
  - **Drone / Hover:** Full 6-DOF local flight with Auto-Bank on turns.
  - **Flight Sim (Airplane):** True fixed-wing controls—**Left Stick X** banks & auto-rudders into a coordinated turn, **Left Stick Y** pitches nose up/down, **RT/LT** controls throttle & airbrake (zero sideways sliding).
  - **Vehicle / Car:** **RT/LT** = Gas / Brake & Reverse, **Left Stick X** = Ground steering.
- **Camera Follow Mode:** In Object Pilot mode, enable **Camera Follow** (**Chase Cam** behind the vehicle/plane with smooth spring lag, or **Tripod Track** pan/tilt) and optionally **Record Follow Camera** alongside your object in a single take.
- **Auto-Smooth & Simplify:** When stopping a live take (`A` button), CamPilot automatically runs an endpoint-preserving Gaussian smooth pass and Ramer-Douglas-Peucker simplification pass on the recorded frame range—producing clean, editable Bezier F-Curves (fully compatible with Blender 4.2–4.5 Actions and Blender 5.x Slotted Actions).
- You can also re-run **Smooth & Simplify F-Curves** or **Apply Ease In / Out to F-Curves** anytime from the **Live Recording & F-Curves** subpanel.
