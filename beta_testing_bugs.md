# JdeRobot Beta Testing Bug Log

- **Tester:** Naman Ladha
- **Last Updated:** December 30, 2026
- **Policy:** Bugs confirmed fully fixed on main GitHub (`lyrical-devel`) **or** already reported/tracked in GitHub issues/PRs are removed from this active list.
  - *Removed as fixed upstream:* `BUG-03` (`/dev/dri` removed in `dev_lyrical_nvidia_windows.yaml`); `BUG-04` (WSL 2 `/dev/dxg` GPU detection merged in `RoboticsApplicationManager` & `RoboticsInfrastructure` on Dec 24, 2026).
  - *Removed as already reported/tracked on GitHub (Dec 30, 2026 audit of all 34 open issues + recent closed issues + open PRs):* `BUG-01` (`JdeRobot/RoboticsAcademy#4158`, comment by `@nvglvr` Dec 23 — `@javizqh` confirmed fixed in `lyrical-devel` commit `b2927fe`); `BUG-02` (upstream `lyrical-devel` commit `b93f25d` VNC lock cleanup & `RAM#318`); `BUG-05` (`JdeRobot/RoboticsAcademy#4228`, comment by `@Partha-Shankar` Dec 22 — `@javizqh` noted Windows GPU support is slated for the next release); `BUG-06` (fork-specific to `@Dev-sh21`'s branch for `RoboticsInfrastructure#864` / Issue `#863`, absent in upstream).
- **Environment:**
  - OS: Windows 11 (Docker Desktop `29.10.1`, WSL 2 kernel `6.6.87.2-microsoft-standard-WSL2`)
  - GPU: NVIDIA GeForce RTX 4060 Laptop GPU (Driver `621.47`, CUDA UMD `13.5`)
  - Images Tested: `jderobot/robotics-academy:latest` (`7.0.0`, digest `sha256:6653c0d8...`, ROS 2 Lyrical, Gazebo Sim `v10.7.0`, Django `6.1.4`, Mesa `26.2.4`) and `jderobot/robotics-database:latest` (`sha256:3c284a26...`)

---

## Summary Table

| ID | Severity | Component | Summary | Status / Workaround |
| --- | --- | --- | --- | --- |
| BUG-07 | Low | `RoboticsAcademy` frontend static assets | HTTP `404` on `/static/digital_image_processing/teaser.png` when loading `/academy/` | Cosmetic only |
| BUG-08 | Medium | `RoboticsAcademy` (`academy/views.py` `save_file`) | `POST /academy/save_file/` returns `404` instead of creating missing `/RoboticsAcademy/filesystem/<project>/academy.py` when an exercise tab stays open across a container recreate | Exit & re-enter exercise (or `mkdir` + `touch`) |
| BUG-09 | Critical | `RoboticsApplicationManager` (`launcher_tools.py`) + `worlds.sql` | **Amazon Warehouse:** `Mir100 Physical` includes `"simulator"` in `tools` despite `type: "physical"`, crashing `LauncherTools.run()` with `KeyError: 'physical'` | Remove `simulator` from scene `83` in `worlds.sql` / handle `physical` in `launcher_tools.py` |
| BUG-10 | High | `RoboticsAcademy` (`amazon_warehouse/frontend/WebGUI.tsx`) | **Amazon Warehouse:** `lastPose[2]` is `undefined` → `rotate: z NaNrad` on resize, stale `let` locals/closures, and `console.log(data.liftState)` spam every tick | Unfixed in `7.0.0` and `lyrical-devel` |
| BUG-11 | High | `RoboticsAcademy` (`AmazonWarehouseHelper.js`) | **Amazon Warehouse:** `addToTrail()` checks `!trail.includes([x, y])` (always `false`), leaking duplicate points into the SVG `<path>` forever even when stationary | Unfixed in `7.0.0` and `lyrical-devel` |
| BUG-12 | High | `RoboticsInfrastructure` (`nav2_config.yaml`, `warehouse1_nav2.launch.py`) | **Amazon Warehouse:** `nav2_config.yaml` uses removed Foxy/Galactic `recoveries_server` / `nav2_recoveries/*` plugins and `warehouse1_nav2.launch.py` passes both `map` and `slam: "True"` | Unfixed on `lyrical-devel` *(missing `nav2_bringup` in `7.0.0` already closed in `#4251`)* |
| BUG-13 | Medium | `RoboticsAcademy` (`amazon_warehouse/python_template/WebGUI.py`) | **Amazon Warehouse:** `quat_to_yaw()` returns `0.0` whenever `rotate_za0 == 0` or `rotate_za1 == 0` (exact ±90° and ±180° headings snap to 0°) | Unfixed in `7.0.0` and `lyrical-devel` |
| BUG-14 | Medium | `RoboticsInfrastructure` (`warehouse1/2/1_nav2.launch.py`) | **Amazon Warehouse:** Redundant `world_entity_cmd` (`ros_gz_sim create -file <world>`) logs `[error] [UserCommands.cc:963] Expected exactly one top-level <model>, <light> or <actor> on SDF.` | Unfixed in `7.0.0` and `lyrical-devel` |
| BUG-15 | Medium | `RoboticsAcademy` (`amazon_warehouse/python_template/HAL.py`, `HAL_mir100.py`) | **Amazon Warehouse:** `getLaserData()`, `getFrontLaserData()`, and `getBackLaserData()` busy-wait at 100% CPU with no `time.sleep()` or `rclpy.ok()` guard | Unfixed in `7.0.0` and `lyrical-devel` |
| BUG-16 | Low | `RoboticsAcademy` official docs (`gh-pages`) | **Amazon Warehouse:** Official docs list wrong laser topic (`/logistic_robot/scan`) and mesh filename (`ackermann_robot_lifting_shelf.dae`) | Unfixed on `gh-pages` *(Gazebo `WorldStats` fallback verified working live)* |

---

## Detailed Bug Reports

### BUG-07: Missing teaser image (`404`) on `/academy/` home page
- **Severity:** Low
- **Component:** `RoboticsAcademy` frontend static assets
- **Actual Behavior:**
  - Loading `http://127.0.0.1:7164/academy/` logs:
    `GET /static/digital_image_processing/teaser.png HTTP/1.1 404`
- **Expected Behavior:** All exercise teaser images load with HTTP `200` (or fall back to a default placeholder).
- **Why It Is Not Working (Detailed Root Cause):**
  - The database/exercise list references the `digital_image_processing` exercise, but its static teaser image `/static/digital_image_processing/teaser.png` is missing from the served static assets directory in the `7.0.0` image.
- **Solution:**
  - **Immediate Workaround:** Safe to ignore (cosmetic only; does not affect exercise execution).
  - **Permanent / Upstream Fix:** Add the missing `teaser.png` under `exercises/digital_image_processing/` (and collect static files in the image build), or remove/update the stale exercise entry in the database seed script.
- **Verification:** **Verified.** `curl -s -o /dev/null -w "HTTP %{http_code}\n" http://127.0.0.1:7164/static/digital_image_processing/teaser.png` returned **`HTTP 404`**.

---

### BUG-08: `save_file()` returns `404` if exercise folder is missing after container recreate
- **Severity:** Medium
- **Component:** `RoboticsAcademy/academy/views.py` (`save_file` / `enter_exercise`)
- **Steps to Reproduce:**
  1. Keep an exercise studio tab (e.g., **Follow Line**) open in the browser.
  2. Recreate the `robotics-academy` container.
  3. Reconnect inside the same tab without returning to `/academy/` and re-entering the exercise, then click **Save** / **Play**.
- **Actual Behavior:**
  - `POST /academy/save_file/` returns HTTP `404` (`API error: /RoboticsAcademy/filesystem/follow_line/academy.py does not exist`), and clicking **Play** throws `Exception: User code not found`.
- **Expected Behavior:** `save_file()` ensures the exercise directory and file exist (creating them if missing) instead of failing with `404`.
- **Why It Is Not Working (Detailed Root Cause):**
  - `/RoboticsAcademy/filesystem/<project>/academy.py` is only created inside `enter_exercise()` (`GET /academy/enter_exercise/?project_id=...`).
  - When a container is recreated while a studio tab remains open in the browser, the frontend reconnects straight to the WebSocket without re-calling `enter_exercise()`.
  - `save_file()` calls `fal.write(file_path, content)` directly on the non-existent path without calling `fal.mkdir(path)` / `fal.create(file_path, "")` first, causing a `404`.
- **Solution:**
  - **Immediate Workaround (Local):** Go back to `/academy/` and re-enter the exercise (or run `mkdir -p /RoboticsAcademy/filesystem/<project> && touch /RoboticsAcademy/filesystem/<project>/academy.py` inside the container).
  - **Permanent / Upstream Fix:** Update `save_file()` in `academy/views.py` to create the exercise directory and file on demand (`if fal.exists(path) < 0: fal.mkdir(path)` and create the file if missing) before calling `fal.write()`.
- **Verification:** **Verified.** Inspected `/RoboticsAcademy/academy/file_access.py` (`write()` raises `ResourceNotExists` when `self.exists(path) < 0`) and observed live `POST /academy/save_file/ HTTP/1.1 404` + `Exception: User code not found` when `/RoboticsAcademy/filesystem/follow_line/academy.py` was absent after container recreate. Creating the folder/file immediately resolved the error.

---

### BUG-09: `Mir100 Physical` crashes `LauncherTools` with `KeyError: 'physical'`
- **Severity:** Critical
- **Component:** `RoboticsApplicationManager/robotics_application_manager/manager/launcher/launcher_tools.py`, `RoboticsInfrastructure/database/worlds.sql`, `RoboticsAcademy/database/exercises/db.sql`
- **Steps to Reproduce:**
  1. Open **Amazon Warehouse** and select the **Mir100 Physical** world (`type: "physical"`).
  2. Connect / launch tools via RAM (`LauncherTools.run()`).
- **Actual Behavior:**
  - `GET /academy/get_docker_world_data/?project=amazon_warehouse&world=Mir100%20Physical` returns `"tools": ["web_gui", "console", "rviz", "simulator"]` with `"tools_config": {}`.
  - When RAM runs `LauncherTools(world_type="physical", tools=[..., "simulator"], tools_config={}).run(None)`, line 71 throws:
    `KeyError: 'physical'`
- **Expected Behavior:** Physical worlds do not request a simulator tool (or `LauncherTools` skips `"simulator"` when `world_type == "physical"`).
- **Why It Is Not Working (Detailed Root Cause):**
  - `exercises_tools` in `RoboticsAcademy/database/exercises/db.sql` enables `simulator` for exercise `10` (`amazon_warehouse`).
  - `scenes_supported_tools` in `RoboticsInfrastructure/database/worlds.sql` also attaches `simulator` (`config = None`) to scene `83` (`Mir100 Physical`, `type = 'physical'`).
  - `get_docker_world_data()` computes the intersection of exercise tools and scene supported tools, so `"simulator"` stays enabled.
  - `launcher_tools.py` defines `simulator = {"gz": {"tool": "gzsim"}, "o3de": {"tool": "o3de"}}` with no `"physical"` entry, causing an unhandled `KeyError` at `tools[simulator[self.world_type]["tool"]]`.
- **Solution:**
  - **Upstream Fix:** Remove the `simulator` row for scene `83` (`Mir100 Physical`) from `RoboticsInfrastructure/database/worlds.sql`, and defensively skip `tool == "simulator"` in `LauncherTools.run()` when `self.world_type not in simulator` (e.g., `"physical"`).
- **Verification:** **Verified (live browser UI + API → `LauncherTools`).** Selecting **Mir100 Physical** in the browser triggered `GET /academy/get_docker_world_data/?world=Mir100%20Physical&project=amazon_warehouse` (`world_type="physical"`, `tools=['simulator', 'web_gui', 'console', 'rviz']`, `tools_config={}`) → `State changed to world_ready` → `Starting prepare_tools` → `manager.py:413` (`on_prepare_tools`) → `launcher_tools.py:71` `KeyError: 'physical'`, trapping RAM in `world_ready` (also reproduced standalone via `LauncherTools.run(None)`; screenshot: [bug09_mir100_physical_crash.png](docs/assets/img/bugs/bug09_mir100_physical_crash.png)).
- **Upstream Status (`lyrical-devel`, verified Dec 29, 2026):** **Open.** `db.sql`, `worlds.sql` (scene `83`, L620), and `launcher_tools.py` (L55–58, L71) still contain this exact mismatch.

---

### BUG-10: `WebGUI.tsx` causes `NaN` rotation on resize, stale closures, and console spam
- **Severity:** High
- **Component:** `RoboticsAcademy/exercises/amazon_warehouse/frontend/WebGUI.tsx`
- **Steps to Reproduce:**
  1. Open **Amazon Warehouse** in the browser and launch a simulation.
  2. Resize the WebGUI pane after receiving robot pose updates.
  3. Open browser DevTools Console.
- **Actual Behavior:**
  - On resize, the robot CSS rotation is set to `rotate: z NaNrad` (losing heading orientation).
  - Plain local variables `base_path`, `base_trail`, and `lastPose` reset on component re-renders and `connectApplication` registers callbacks once (`useEffect(..., [IDE.manager])`), capturing stale `map` and `mapSize` state values.
  - `console.log(data.liftState)` logs on every single WebGUI update tick.
- **Expected Behavior:** `lastPose` stores `[x, y, yaw]` in a `useRef`, `base_path`/`base_trail` persist in refs, resize preserves valid heading, callbacks use up-to-date `map`/`mapSize` refs, and debug `console.log` is removed.
- **Why It Is Not Working (Detailed Root Cause):**
  - `displayRobot` constructs a 2-element array `convPose = [x, y]` and sets `lastPose = convPose` (omitting `content[2]`).
  - `resizeObserver` then reads `const ang = -lastPose[2];`, which evaluates to `-undefined === NaN`.
  - `base_path`, `base_trail`, and `lastPose` are declared with `let` inside the function component rather than `useRef`.
  - `displayLiftSquare` contains a leftover `console.log(data.liftState);` on line 124.
- **Solution:**
  - Store `lastPose`, `base_path`, `base_trail`, `map`, and `mapSize` in React refs; store `[convPose[0], convPose[1], content[2]]` in `lastPoseRef.current`; remove `console.log(data.liftState)`.
- **Verification:** **Verified (code + production bundle + live browser DevTools).** Confirmed in `/RoboticsAcademy/exercises/amazon_warehouse/frontend/WebGUI.tsx` and the built bundle `exercises_amazon_warehouse_frontend_WebGUI_tsx.f34fcf08.js`. Live browser DevTools Console confirmed:
  - *Console spam:* `55–58` repeated `false` logs every `2s` (~`28.5` logs/sec) from `WebGUI.tsx:124` (screenshot: [bug11_trail_leak.jpg](docs/assets/img/bugs/bug11_trail_leak.jpg)).
  - *Resize `NaN` rotation:* After pausing and resizing the WebGUI pane, inspecting React props on `#vehic-pos` captured `BUG-10 CAUGHT ON RESIZE -> React style.rotate: z NaNrad` (screenshot: [bug10_nan_resize.jpg](docs/assets/img/bugs/bug10_nan_resize.jpg)).
  - *Visual proof (`Warehouse 2` stale map scaling):* Recorded driving straight (`HAL.setV(1.0); HAL.setW(0.0)`), where the 2D WebGUI robot marker hits/overshoots the wall prematurely relative to Gazebo 3D: [https://youtu.be/KYigYaDPf_I](https://youtu.be/KYigYaDPf_I).
  - *Visual proof (`Warehouse 2` `showPath()` outside walls):* Running `WebGUI.showPath([[50, 50], [200, 150], [350, 250]])` on `Warehouse 2` (`1075×699`) rendered both `[50, 50]` and the blue `X` `[350, 250]` completely outside the Warehouse 2 building walls at the same screen position as `Warehouse 1` (screenshot: [bug10_warehouse2_stale_path.jpg](docs/assets/img/bugs/bug10_warehouse2_stale_path.jpg)).
- **Upstream Status (`lyrical-devel`, verified Dec 29, 2026):** **Open.** Upstream `WebGUI.tsx` still has `let base_path`, `let base_trail`, `let lastPose`, `const ang = -lastPose[2];`, `if (map == Map2)`, and `console.log(data.liftState)`.

---

### BUG-11: `addToTrail()` memory leak grows SVG `<path>` unboundedly
- **Severity:** High
- **Component:** `RoboticsAcademy/exercises/amazon_warehouse/frontend/helpers/AmazonWarehouseHelper.js`
- **Steps to Reproduce:**
  1. Run **Amazon Warehouse** with the WebGUI open (even while the robot stands completely still).
  2. Observe `addToTrail()` calls at each WebGUI update tick.
- **Actual Behavior:**
  - Duplicate `[x, y]` coordinates are appended to `trail` on every single tick, inflating the SVG `<path d="...">` string indefinitely and degrading browser rendering performance during long runs.
- **Expected Behavior:** Only new coordinates (different from the previous point or beyond a small distance threshold) are appended to `trail`.
- **Why It Is Not Working (Detailed Root Cause):**
  - Line 38 checks `if (!trail.includes([x, y]))`. In JavaScript, `Array.prototype.includes()` compares arrays by object reference, so a freshly constructed `[x, y]` literal is never strictly equal (`===`) to any element already in `trail`. The condition is therefore always `true`.
- **Solution:**
  - Compare numeric values against the last point (e.g., `const last = trail[trail.length - 1]; if (!last || Math.hypot(x - last[0], y - last[1]) > 0.5) trail.push([x, y]);`).
- **Verification:** **Verified (real `AmazonWarehouseHelper.js` module via `node` + live browser DevTools).**
  - *Node test:* Importing `addToTrail` and `updateTrail` directly from `/RoboticsAcademy/exercises/amazon_warehouse/frontend/helpers/AmazonWarehouseHelper.js` and feeding identical `(100, 100)` coordinates:
    - `1` call → `trail.length: 1`, SVG `d` length: `19` bytes (`M 100,100 L 100,100`)
    - `100` calls → `trail.length: 100`, SVG `d` length: `1009` bytes (**53.1x** growth with zero movement)
  - *Live browser DevTools (Warehouse 1, robot stationary):* Trail grew from **`9,160` points (`366,399` bytes)** to **`9,842` points (`393,679` bytes)** in ~`24s` (~`28.5` duplicate points/sec; screenshot: [bug11_trail_leak.jpg](docs/assets/img/bugs/bug11_trail_leak.jpg)).
- **Upstream Status (`lyrical-devel`, verified Dec 29, 2026):** **Open.** Line 38 of `AmazonWarehouseHelper.js` is unchanged on `lyrical-devel`.

---

### BUG-12: `Warehouse 1 Nav2 Holo` uses obsolete Foxy/Galactic `nav2_config.yaml` and conflicting `slam: "True"`
- **Severity:** High
- **Component:** `RoboticsInfrastructure/CustomRobots/logistic_holonomic_robot/models/logistic_holonomic_robot/params/nav2_config.yaml`, `RoboticsInfrastructure/Launchers/warehouse1_nav2.launch.py`
- **Steps to Reproduce:**
  1. Launch **Warehouse 1 Nav2 Holo** (`/opt/jderobot/Launchers/warehouse1_nav2.launch.py`) with Nav2 installed.
- **Actual Behavior:**
  - `nav2_config.yaml` still targets ROS 2 Foxy/Galactic (`recoveries_server` and `nav2_recoveries/{Spin,BackUp,Wait}`, removed in Humble+/Lyrical in favor of `behavior_server` and `nav2_behaviors/*`), and `warehouse1_nav2.launch.py` passes both `"map": ".../map.yaml"` and `"slam": "True"` to `localization_launch.py`.
  - *(Note: The separate missing `nav2_bringup` dependency in the published `7.0.0` Docker image was already reported and closed in `JdeRobot/RoboticsAcademy#4251` on Dec 24, 2026; `Dockerfile.dependencies_lyrical` now installs it for the next image build.)*
- **Expected Behavior:** Nav2 launches cleanly on ROS 2 Lyrical with valid `behavior_server` / `nav2_behaviors` configuration and consistent localization vs. SLAM arguments.
- **Why It Is Not Working (Detailed Root Cause):**
  - `nav2_config.yaml` lines 318–329 were never migrated from ROS 2 Foxy/Galactic to Jazzy/Lyrical.
  - `warehouse1_nav2.launch.py` lines 74–77 pass both a static map path and `"slam": "True"` into `localization_launch.py`.
- **Solution:**
  - Migrate `nav2_config.yaml` from `recoveries_server` / `nav2_recoveries/*` to `behavior_server` / `nav2_behaviors/*` and verify all BT plugin names for Lyrical.
  - Set `"slam": "False"` (or remove it) when providing a static `map.yaml` to `localization_launch.py`.
- **Verification:** **Verified.** Inspected `nav2_config.yaml` lines 318–329 and `warehouse1_nav2.launch.py` line 77 both in `monaco-3d-container` and directly on `lyrical-devel`. Confirmed in `7.0.0` that `nav2_bringup` is absent (already tracked/closed in `#4251`). *(Screenshot: [bug12_nav2_config.jpg](docs/assets/img/bugs/bug12_nav2_config.jpg).)*
- **Upstream Status (`lyrical-devel`, verified Dec 30, 2026):** **Open & unreported.** Neither `nav2_config.yaml` (L318–329) nor `warehouse1_nav2.launch.py` (L77) is tracked in any open issue or PR across `RoboticsAcademy`, `RoboticsApplicationManager`, or `RoboticsInfrastructure`.

---

### BUG-13: `WebGUI.py` `quat_to_yaw()` snaps exact ±90° and ±180° headings to `0.0`
- **Severity:** Medium
- **Component:** `RoboticsAcademy/exercises/amazon_warehouse/python_template/WebGUI.py`
- **Steps to Reproduce:**
  1. Call `quat_to_yaw(qw, qx, qy, qz)` with exact cardinal headings (`±90°` where `rotate_za1 == 0`, or `±180°` where `rotate_za0 == 0`).
- **Actual Behavior:**
  - Returns `0.0` instead of `±π/2` or `π`.
- **Expected Behavior:** Returns `math.atan2(rotate_za0, rotate_za1)` directly (matching `hal_interfaces.general.odometry.quat2Yaw`).
- **Why It Is Not Working (Detailed Root Cause):**
  - Lines 37–39 guard `atan2` with `if rotate_za0 != 0.0 and rotate_za1 != 0.0:` using `and` instead of returning `math.atan2(rotate_za0, rotate_za1)` unconditionally. Whenever either component is `0.0`, the function falls through to `return 0.0`.
- **Solution:**
  - Replace lines 37–39 with `return math.atan2(rotate_za0, rotate_za1)`.
- **Verification:** **Verified (end-to-end ROS 2 `GUIBridgeNode` + `nav_msgs/Odometry`).** Published real `nav_msgs/msg/Odometry` messages on `/logistic_robot/odom` (`ROS_DOMAIN_ID=42`, `1` subscriber matched) to `GUIBridgeNode` from `WebGUI.py`:
  - `0 deg` → `pose.yaw = +0.000000 rad` (expected `+0.000000 rad`) — OK
  - `45 deg` → `pose.yaw = +0.785398 rad` (expected `+0.785398 rad`) — OK
  - `90 deg` (`za1=0`) → `pose.yaw = +0.000000 rad` (expected `+1.570796 rad`) — **BUG**
  - `-90 deg` (`za1=0`) → `pose.yaw = +0.000000 rad` (expected `-1.570796 rad`) — **BUG**
  - `180 deg` → `pose.yaw = +0.000000 rad` (expected `+3.141593 rad`) — **BUG**
  - *(Screenshot: [bug13_quat_to_yaw.png](docs/assets/img/bugs/bug13_quat_to_yaw.png).)*
- **Upstream Status (`lyrical-devel`, verified Dec 29, 2026):** **Open.** Lines 37–38 are unchanged on `lyrical-devel`.

---

### BUG-14: Redundant `world_entity_cmd` triggers SDF error in Gazebo Warehouse launchers
- **Severity:** Medium
- **Component:** `RoboticsInfrastructure/Launchers/{warehouse1.launch.py, warehouse2.launch.py, warehouse1_nav2.launch.py}`
- **Steps to Reproduce:**
  1. Launch `warehouse1.launch.py`, `warehouse2.launch.py`, or `warehouse1_nav2.launch.py`.
- **Actual Behavior:**
  - Gazebo logs an error on every launch:
    `[gazebo-1] [error] [UserCommands.cc:963] Expected exactly one top-level <model>, <light> or <actor> on SDF.`
- **Expected Behavior:** The world file is loaded once by `gz sim -s -v4 <world_path>` with no redundant `create` call.
- **Why It Is Not Working (Detailed Root Cause):**
  - All three launchers start `gz_sim.launch.py` with `world_path`, AND also add a `world_entity_cmd` node (`ros_gz_sim create -name world -file world_path`). Because `world_path` is a full `<world>` SDF document rather than a single `<model>`, Gazebo's `UserCommands` rejects it.
- **Solution:**
  - Remove `world_entity_cmd` and `ld.add_action(world_entity_cmd)` from all three launch files.
- **Verification:** **Verified.** Observed `[error] [UserCommands.cc:963]` live in `Warehouse 1`, `Warehouse 2`, `Warehouse 1 Ackermann`, and `Warehouse 1 Mir100` (screenshot: [bug14_redundant_world_entity.png](docs/assets/img/bugs/bug14_redundant_world_entity.png)).
- **Upstream Status (`lyrical-devel`, verified Dec 29, 2026):** **Open.** Present in all three launch files on `lyrical-devel`.

---

### BUG-15: `HAL.py` and `HAL_mir100.py` busy-wait forever at 100% CPU in laser getters
- **Severity:** Medium
- **Component:** `RoboticsAcademy/exercises/amazon_warehouse/python_template/{HAL.py, HAL_mir100.py}`
- **Steps to Reproduce:**
  1. Call `HAL.getLaserData()` (or `HAL_mir100.getFrontLaserData()` / `getBackLaserData()`) before a laser message has arrived or when the laser topic is not publishing.
- **Actual Behavior:**
  - Spins a tight `while len(laser_data.values) == 0:` loop at 100% CPU indefinitely with no sleep, no timeout, and no `rclpy.ok()` check.
- **Expected Behavior:** Wait loop yields CPU (e.g., `time.sleep(0.01)`) and exits cleanly if `not rclpy.ok()` (matching `HAL.cpp`, which sleeps `5ms` and checks `rclcpp::ok()`).
- **Why It Is Not Working (Detailed Root Cause):**
  - Neither `HAL.py:74-78` nor `HAL_mir100.py:62-73` sleeps or checks shutdown state inside the polling loop.
- **Solution:**
  - Update the loop to `while len(laser_data.values) == 0 and rclpy.ok(): time.sleep(0.01); laser_data = laser_node.getLaserData()`.
- **Verification:** **Verified (live CPU measurement on real `HAL.py` & `HAL_mir100.py`).** Using `hal_interfaces` extracted from `/RoboticsAcademy/_site/react_frontend/src/common.zip` on isolated `ROS_DOMAIN_ID=42` (no laser publisher) with a `2.5s` watchdog:
  - `HAL.getLaserData()` → `HUNG after 2.50s wall | user CPU burned=2.50s (100.0% of 1 core)`
  - `HAL_mir100.getFrontLaserData()` → `HUNG after 2.51s wall | user CPU burned=2.50s (99.6% of 1 core)`
  - `HAL_mir100.getBackLaserData()` → `HUNG after 2.51s wall | user CPU burned=2.51s (100.1% of 1 core)`
  - *(Side finding: `HAL_mir100.py` instantiates two `LaserNode` objects with the same node name `'laser_node'`, triggering duplicate rosout publisher warnings.)*
  - *(Screenshot: [bug15_laser_busywait.png](docs/assets/img/bugs/bug15_laser_busywait.png).)*
- **Upstream Status (`lyrical-devel`, verified Dec 30, 2026):** **Open & unreported.** Unchanged on `lyrical-devel`. *(Note: `JdeRobot/RoboticsAcademy#4253`, closed Dec 28, fixed the missing laser plugin in `warehouse2.world`, whereas the `HAL.py` / `HAL_mir100.py` 100% CPU busy-wait loop itself remains unreported and unfixed.)*

---

### BUG-16: Official Documentation Mesh & Laser Topic Mismatches (`gh-pages`)
- **Severity:** Low
- **Component:** `RoboticsAcademy` official docs (`gh-pages` branch: `_pages/exercises/MobileRobots/amazon_warehouse.md`)
- **Actual Behavior:**
  - Official docs (`https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/amazon_warehouse`) state:
    - Laser topic: `/logistic_robot/scan` (actual topic in `HAL.py` & launch files: `/logistic_robot/laser/scan`).
    - Ackermann shelf mesh: `/resources/exercises/amazon_warehouse/meshes/robot/ackermann_robot_lifting_shelf.dae` (actual file on disk: `/resources/exercises/amazon_warehouse/meshes/robot/ackermann_robot_with_shelf.dae`).
- **Expected Behavior:** Documentation matches actual ROS 2 topics and asset filenames.
- **Why It Is Not Working (Detailed Root Cause):**
  - Documentation was not updated after renaming the laser topic and Ackermann mesh asset.
  - *(Debunked runtime sub-claim removed Dec 30, 2026: `amazon_robot_harmonic.config:122` specifies `/world/world_demo/stats`, but live testing in Gazebo `v10.7.0` confirmed the `WorldStats` overlay falls back gracefully and updates normally: `RTF 90.21%`, `Sim time 00:00:30.100`, `Real time 00:00:35.277`, `Iterations 15050`.)*
- **Solution:**
  - Update `_pages/exercises/MobileRobots/amazon_warehouse.md` on the `JdeRobot/RoboticsAcademy` **`gh-pages`** branch to `/logistic_robot/laser/scan` and `ackermann_robot_with_shelf.dae`.
- **Verification:** **Verified (live browser + CLI).** Live docs page checked via HTTP matched both stale strings; container filesystem confirmed `ackermann_robot_with_shelf.dae`. Live Robotics Academy terminal confirmed `Docs mesh exists: False` and `Real mesh exists: True` (screenshot: [bug16_docs_mesh_mismatch.jpg](docs/assets/img/bugs/bug16_docs_mesh_mismatch.jpg)).
- **Upstream Status (`gh-pages`, verified Dec 30, 2026):** **Open.** Both stale strings remain in the published documentation.
