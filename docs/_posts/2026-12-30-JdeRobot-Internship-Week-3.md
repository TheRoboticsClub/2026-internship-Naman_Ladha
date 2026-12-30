---
title: "Internship Progress Week 3 (Dec 24 ~ Dec 30)"
date: 2026-12-30 18:00:00 +0530
categories: [Internship 2026, Progress]
tags: [internship, progress, beta-testing, amazon-warehouse, week-3]
published: true
---

This week I conducted a structured beta-testing audit of the **Amazon Warehouse** exercise on **RoboticsAcademy `7.0.0`** (ROS 2 Lyrical, Gazebo Sim `v10.7.0`), covering all 7 worlds, Python and C++ templates, the React WebGUI frontend, Nav2 integration, Gazebo launch files, and official documentation.

## Issue Deduplication & Upstream Cross-Check

During initial testing, we detected a broad set of runtime, frontend, configuration, and documentation issues. Before logging or proposing fixes, I cross-checked every finding against upstream `lyrical-devel` and audited all open issues, recent closed issues, and open pull requests across `JdeRobot/RoboticsAcademy`, `RoboticsApplicationManager`, and `RoboticsInfrastructure`.

To avoid duplicating work already reported or fixed by other contributors, I filtered out:
- **Windows / WSL 2 GPU support over TurboVNC** — tracked in `RoboticsAcademy#4228`.
- **World-switch / teardown hang** — reported in `RoboticsAcademy#4158` (addressed in `lyrical-devel` commit `b2927fe`).
- **Missing laser sensors in `warehouse2.world`** — fixed and closed in `RoboticsAcademy#4253`.
- **MiR100 not moving on the WebGUI map** — fixed and closed in `RoboticsAcademy#4250`.
- **Missing `nav2_bringup` package in the `7.0.0` Docker image** — fixed and closed in `RoboticsAcademy#4251` (added in `Dockerfile.dependencies_lyrical`).

Below are the **3 unreported bugs** verified during this week's audit, complete with live reproduction evidence and upstream-aligned proposed solutions.

---

## Verified Unreported Bugs & Proposed Solutions

### 1. `BUG-09` (Critical) — Physical Worlds Request `"simulator"`, Crashing `LauncherTools`
- **Actual output:** Reproduced **live from the browser UI**: selecting **Mir100 Physical** from the world switcher fetches `world_type="physical"` alongside `tools=['simulator', 'web_gui', 'console', 'rviz']`, transitions to `world_ready`, and then crashes inside `on_prepare_tools` (`manager.py:413` → `launcher_tools.py:71`), trapping RAM in `world_ready`:
  ```text
  KeyError: 'physical'
  ```
- **Expected output:** Physical hardware worlds should never request or launch a simulated world tool.
- **Root cause:** `RoboticsInfrastructure/database/worlds.sql` attaches `simulator = None` to **all four** `type = 'physical'` scenes (`83` MiR100, `86` Dobot Magician, `91` UR5, `112` TurtleBot3 Burger). Because `exercises_tools` enables `simulator` for `amazon_warehouse`, `get_docker_world_data()` keeps it, and `launcher_tools.py` only defines `simulator = {"gz": ..., "o3de": ...}`.
- **Proposed solution (two-layer, avoids partial-fix rejection):**
  1. In `RoboticsInfrastructure/database/worlds.sql`, remove the `simulator` rows from `scenes_supported_tools` for physical scenes (`83`, `86`, `91`, `112`) so the frontend never exposes a simulator tool for real robots.
  2. In `RoboticsApplicationManager/.../launcher_tools.py`, defensively skip `"simulator"` when `self.world_type not in simulator` so misconfigured DB entries cannot crash RAM:
     ```python
     if tool == "simulator":
         if self.world_type not in simulator:
             LogManager.logger.warning(f"Skipping simulator tool for world_type={self.world_type}")
             continue
         module = tools[simulator[self.world_type]["tool"]]
     ```
  *Why both layers:* Fixing only `launcher_tools.py` leaves dead simulator UI entries; fixing only `worlds.sql` leaves RAM vulnerable to future physical scenes.

![BUG-09 Mir100 Physical KeyError Traceback](/assets/img/bugs/bug09_mir100_physical_crash.png)

---

### 2. `BUG-10` (High) — WebGUI Console Spam, `z NaNrad` Rotation on Resize, and Stale Closures (`WebGUI.tsx`)
- **Actual output:**
  - Browser DevTools logged `55–58` repeated `false` entries every `2s` (~`28.5` logs/sec) from `WebGUI.tsx:124`.
  - After pausing and resizing the WebGUI pane, inspecting React props on `#vehic-pos` captured:
    ```text
    BUG-10 CAUGHT ON RESIZE -> React style.rotate: z NaNrad
    ```
  - **Warehouse 2 live visual proof:** Driving straight down the center corridor (`HAL.setV(1.0); HAL.setW(0.0)`), the red robot marker on the 2D WebGUI map moves out of scale and hits/overshoots the wall prematurely while the Gazebo 3D robot is still driving inside the corridor (because `displayRobot` stays bound to stale `Map1` / `415×279` scaling).
  - **Warehouse 2 `WebGUI.showPath()` visual proof:** Calling `WebGUI.showPath([[50, 50], [200, 150], [350, 250]])` on **`Warehouse 2`** (`1075×699`) renders the green path and blue `X` target at the exact same screen position as `Warehouse 1` (`415×279`) — placing both `[50, 50]` and `[350, 250]` completely **outside the Warehouse 2 building walls** due to the stale `Map1Size` closure.
- **Expected output:** Quiet browser console, valid heading rotation preserved across resizes, and callbacks always reading current map state.
- **Root cause:** `displayRobot` constructs a 2-element `convPose = [x, y]` and assigns `lastPose = convPose`, so `resizeObserver` computes `-lastPose[2]` (`-undefined === NaN`). In addition, `base_path`, `base_trail`, and `lastPose` are plain `let` locals (reset on re-render), `new ResizeObserver(...)` is recreated on every ~30 Hz render, `connectApplication` subscribes once (`useEffect(..., [IDE.manager])`) capturing stale `map`/`mapSize` state (affecting `Warehouse 2` scaling), and `displayLiftSquare` contains a leftover `console.log(data.liftState)`.
- **Proposed solution (preserves `WebGUIContainer.tsx` contract):**
  1. Move `base_path`, `base_trail`, `lastPose`, `map`, and `mapSize` into `useRef`s (syncing `mapRef.current` / `mapSizeRef.current` inside `worldCallback`) so callbacks always read fresh values without altering `WebGUIContainer.tsx`.
  2. Store the heading in `lastPoseRef.current = [convPose[0], convPose[1], content[2]]`.
  3. Create `ResizeObserver` once via `useRef` (instead of per render) and remove `console.log(data.liftState)`.
  *Why refs instead of changing `WebGUIContainer.tsx`:* Avoids unintended side effects across 20+ other exercises that share `connectApplication`.

![BUG-10 Live Resize NaN Rotation](/assets/img/bugs/bug10_nan_resize.jpg)

![BUG-10 Warehouse 2 Stale Closure Path Outside Walls](/assets/img/bugs/bug10_warehouse2_stale_path.jpg)

#### Visual Proof Video (`Warehouse 2` Stale Map Scaling)

<div align="center" style="margin: 20px 0;">
  <iframe width="95%" height="480" src="https://www.youtube-nocookie.com/embed/KYigYaDPf_I" title="BUG-10 Visual Proof: Warehouse 2 WebGUI Map Drift" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);"></iframe>
</div>

*Direct YouTube Link: [https://youtu.be/KYigYaDPf_I](https://youtu.be/KYigYaDPf_I)*

---

### 3. `BUG-11` (High) — Stationary Trail Memory Leak (`AmazonWarehouseHelper.js`)
- **Actual output:** With the robot completely stationary in **Warehouse 1** (`HAL.setV(0.0)`, `HAL.setW(0.0)`), the blue SVG trail grew from **`9,160` points (`366,399` bytes)** to **`9,842` points (`393,679` bytes)** in ~`24s` (~`28.5` duplicate points/sec). Confirmed directly in Node: `100` identical `(100, 100)` calls produced `100` points (`1,009` bytes vs. `19` bytes — **53.1x** bloat).
- **Expected output:** A stationary robot keeps `1–2` trail points with constant SVG byte size.
- **Root cause:** Line 38 checks `if (!trail.includes([x, y]))`. In JavaScript, `includes()` compares arrays by object reference, so a freshly allocated `[x, y]` never equals any existing element and every tick appends a duplicate.
- **Proposed solution (O(1) + preserves revisiting aisles):**
  ```js
  export const addToTrail = (x, y, trail) => {
    const last = trail[trail.length - 1];
    if (!last || Math.hypot(x - last[0], y - last[1]) > 0.5) {
      trail.push([x, y]);
    }
  };
  ```
  *Why not `trail.some(...)`:* Scanning the full array is $O(N)$ per tick and prevents the robot from drawing its path when returning down the same aisle later. Comparing against `last` with a `0.5` pixel epsilon is $O(1)$ and ignores Gazebo floating-point jitter.

![BUG-11 and BUG-10 Live DevTools Output](/assets/img/bugs/bug11_trail_leak.jpg)

---

### What Passed Cleanly
- **C++ template (`cpp_template`):** Compiled cleanly with `colcon build` (`exit code 0`, `12.3s`, minor CMake deprecation warnings only).
- **Warehouse 1 & MiR100 simulation:** Odometry, laser scans (`180` pts on Holonomic, `541` pts front/back on MiR100), and `cmd_vel` movement all worked as expected.
- **`MotorsNode` velocity cap check (ruled out):** The `0.3` argument in `HAL.py` is ignored by `MotorsNode.__init__`, so it does not actually clamp angular velocity.

---

## Robot Test-Run Demo Videos

### Warehouse 1 Autonomous Test Run

Full ~1.5-minute closed-loop test run of the holonomic logistic robot in **Warehouse 1**, exercising odometry navigation, obstacle-free corridor traversal, lift/putdown actuation, and WebGUI path/trail rendering.

<div align="center" style="margin: 20px 0;">
  <iframe width="95%" height="480" src="https://www.youtube-nocookie.com/embed/F7h3HqcjSmI" title="Amazon Warehouse 1 — Autonomous Robot Test Run" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);"></iframe>
</div>

*Direct YouTube Link: [https://youtu.be/F7h3HqcjSmI](https://youtu.be/F7h3HqcjSmI)*

### Warehouse 2 Autonomous Test Run

Full ~1.5-minute pure-odometry closed-loop test run in **Warehouse 2** (avoiding `HAL.getLaserData()` due to the `7.0.0` missing sensors plugin fixed upstream in `#4253`), demonstrating corridor traversal, lift/putdown actuation, a 360-degree spin, and clean return-to-origin docking.

<div align="center" style="margin: 20px 0;">
  <iframe width="95%" height="480" src="https://www.youtube-nocookie.com/embed/ZGD7uSS3b6g" title="Amazon Warehouse 2 — Autonomous Robot Test Run" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);"></iframe>
</div>

*Direct YouTube Link: [https://youtu.be/ZGD7uSS3b6g](https://youtu.be/ZGD7uSS3b6g)*

## Next Steps
- Present these 3 bugs and proposed fixes in today's mentor meeting to confirm PR scoping.
- Open focused GitHub issues and submit PR fixes for **`BUG-09`**, **`BUG-10`**, and **`BUG-11`**.
- Aim to find more edge-case bugs in **Amazon Warehouse** and begin auditing **Global Navigation** in Week 4.
