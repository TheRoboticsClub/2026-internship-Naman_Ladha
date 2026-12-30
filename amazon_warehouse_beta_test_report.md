# Amazon Warehouse Beta Testing Report

- **Tester:** Naman Ladha
- **Date:** December 29, 2026
- **Environment:**
  - Image: `jderobot/robotics-academy:latest` (`7.0.0`, digest `sha256:6653c0d8...`, ROS 2 Lyrical, Gazebo Sim `v10.7.0`)
  - Database: `jderobot/robotics-database:latest` (`sha256:3c284a26...`)
  - Upstream reference branches checked: `lyrical-devel` (`RoboticsAcademy`, `RoboticsInfrastructure`, `RoboticsApplicationManager`)
- **Test Isolation:** Live Gazebo/ROS 2 tests were run headless with isolated `ROS_DOMAIN_ID=42` and dedicated `GZ_PARTITION` values so the active session remained untouched. All temporary logs/build folders were cleaned up afterward.

---

## World & Component Test Matrix

| Target | Launch / Spawn | Odom | Laser Scan | Movement (`cmd_vel`) | Other Checks | Status |
| --- | --- | --- | --- | --- | --- | --- |
| **Warehouse 1** (Holonomic Logistic) | Loaded (logs `UserCommands.cc:963`) | Pass (`x=-0.0009` → `1.0425`, `152` msgs) | Pass (`180` pts, `min=2.481`, `0` NaN, `43` inf) | Pass (`yaw=1.4705`) | `static_transform_publisher` crashed in `7.0.0` (fixed upstream); `lift` topic present | Pass w/ warnings (`BUG-14`, `BUG-16`) |
| **Warehouse 2** (Holonomic Logistic) | Loaded (logs `UserCommands.cc:963`) | Pass (`x=-0.0008` → `0.9316`, `290` msgs) | **FAIL in `7.0.0` (`0` msgs)** | Pass | `warehouse2.world` missing `gz-sim-sensors-system` in `7.0.0` (fixed upstream); `static_transform_publisher` crashed in `7.0.0` (fixed upstream) | Image-only fail; open `BUG-14` |
| **Warehouse 1 Ackermann** | Loaded (logs `UserCommands.cc:963`) | Pass (`x=0.0000` → `1.0958`, `126` msgs) | **Absent in `7.0.0`** | Pass | `<robot name="logistic ackermann robot">` caused no error; laser added upstream | Image-only fail; open `BUG-14` |
| **Warehouse 2 Ackermann** | Not separately booted (shares `warehouse2.launch.py` + `logistic_ackermann_robot.launch.py`) | — | Absent in `7.0.0` (both causes) | — | Inherits both `warehouse2.world` missing sensors plugin and Ackermann missing laser in `7.0.0` | Fixed upstream; open `BUG-14` |
| **Warehouse 1 Mir100** | Loaded (logs `UserCommands.cc:963`) | Pass (`/mir100/odom`, `128` msgs) | Pass (front `541` pts, back `541` pts) | Pass (`x=0.0` → `1.0111`) | IMU `5` msgs; default `HAL.py` targets `/logistic_robot/*` (must use `HAL_mir100.py`); `WebGUI.py` ignores `/mir100/odom` in `7.0.0` (fixed upstream) | Pass w/ warnings (`BUG-14`, `BUG-15`) |
| **Mir100 Physical** | **CRASH (`KeyError: 'physical'`)** | N/A | N/A | N/A | `tools` includes `"simulator"` despite `type: "physical"` | **FAIL — Critical (`BUG-09`)** |
| **Warehouse 1 Nav2 Holo** | **CRASH (`nav2_bringup` missing)** | N/A | N/A | N/A | `0` nav2 packages installed in `7.0.0`; upstream `nav2_config.yaml` still uses Foxy/Galactic `recoveries_server` + `slam: "True"` | **FAIL — High (`BUG-12`)** |
| **RViz Launcher** (`rviz/warehouse1.launch.py`) | Parses xacro, starts `rviz2` | N/A | N/A | N/A | Exited headless with `qt.qpa.xcb: could not connect to display :0` (expected without X display); `warehouse1.rviz` uses `nav2_rviz_plugins` which is absent in `7.0.0` | Blocked in `7.0.0` by missing Nav2 |
| **C++ Template** (`cpp_template`) | `colcon build` exit code `0` (`12.3s`) | — | — | — | Compiled cleanly with `HAL::get_pose3d()`, `get_laser_data()`, `set_v/w()`, `lift()`, `putdown()`, `WebGUI::show_path()`; minor CMake deprecation/`CMP0167` warnings only | **PASS** |
| **Frontend WebGUI** (`WebGUI.tsx` + `Helper.js`) | Inspected source & built JS bundle | — | — | — | `lastPose[2]` → `NaN` rotation on resize, stale `let` locals/closures, `console.log(data.liftState)`, `addToTrail()` leak (`5` identical calls → length `5`) | **FAIL — High (`BUG-10`, `BUG-11`)** |
| **Python WebGUI** (`WebGUI.py`) | Unit-tested `quat_to_yaw()` | — | — | — | Exact `±90°` (`za1=0`) and `±180°` return `0.0` | **FAIL — Medium (`BUG-13`)** |
| **Python HAL** (`HAL.py` / `HAL_mir100.py`) | Inspected source & upstream | — | — | — | Busy-wait `while len(laser_data.values) == 0:` loop with no sleep/`rclpy.ok()` check | **FAIL — Medium (`BUG-15`)** |
| **Official Docs (`gh-pages`)** | Live docs HTTP check + container filesystem | — | — | — | Docs list wrong topic `/logistic_robot/scan` & mesh `ackermann_robot_lifting_shelf.dae` | **FAIL — Low (`BUG-16`)** |
| **Gazebo `WorldStats` Overlay** | Live browser test (`Warehouse 1`) | — | — | — | `amazon_robot_harmonic.config:122` specifies `/world/world_demo/stats`, but Gazebo `v10.7.0` falls back gracefully (`RTF 90.21%`, `Sim time 00:00:30.100`, `Iterations 15050`) | **PASS** (non-issue) |

---

## 1. Open Bugs (Verified in `7.0.0`, Open on `lyrical-devel`, and Unreported on GitHub)

All 8 bugs below were checked on **Dec 30, 2026** against all 34 open issues, recent closed issues, and open PRs in `JdeRobot/RoboticsAcademy`, `RoboticsApplicationManager`, and `RoboticsInfrastructure`. None have an existing GitHub issue or PR. They are documented in [beta_testing_bugs.md](beta_testing_bugs.md):

- **BUG-09 (Critical):** `Mir100 Physical` crashes `LauncherTools` with `KeyError: 'physical'`
- **BUG-10 (High):** `WebGUI.tsx` `lastPose[2]` is `undefined` → `NaN` rotation on resize, stale `let` locals/closures, and `console.log(data.liftState)` spam
- **BUG-11 (High):** `AmazonWarehouseHelper.js` `addToTrail()` memory leak (`!trail.includes([x, y])` is always `true`)
- **BUG-12 (High):** `Warehouse 1 Nav2 Holo` uses obsolete Foxy/Galactic `nav2_config.yaml` (`recoveries_server` / `nav2_recoveries/*`) and conflicting `slam: "True"` with static `map.yaml` *(missing `nav2_bringup` in `7.0.0` was already closed in `JdeRobot/RoboticsAcademy#4251`)*
- **BUG-13 (Medium):** `WebGUI.py` `quat_to_yaw()` snaps exact `±90°` and `±180°` headings to `0.0`
- **BUG-14 (Medium):** Redundant `world_entity_cmd` in `warehouse1.launch.py`, `warehouse2.launch.py`, and `warehouse1_nav2.launch.py` logs `[error] [UserCommands.cc:963]`
- **BUG-15 (Medium):** `HAL.py` and `HAL_mir100.py` busy-wait indefinitely at 100% CPU in laser getter loops *(separate from `warehouse2.world` missing laser plugin closed in `#4253`)*
- **BUG-16 (Low):** Official docs (`gh-pages`) list wrong laser topic (`/logistic_robot/scan`) and Ackermann mesh filename (`ackermann_robot_lifting_shelf.dae`)

---

## 2. Image-Only Bugs (Present in `7.0.0`, Already Fixed on `lyrical-devel`)

Per the bug-log pruning policy, the following issues were verified in the published `7.0.0` image (Dec 15, 2026) but are **NOT** added to `beta_testing_bugs.md` because they are already fixed on upstream `lyrical-devel`:

1. **`warehouse2.world` missing `gz-sim-sensors-system` plugin:** Causes `SCAN: 0` in `Warehouse 2` and `Warehouse 2 Ackermann` in `7.0.0`. Upstream `RoboticsInfrastructure/lyrical-devel` now includes `gz-sim-sensors-system` (lines 14–16). *(Closed in `JdeRobot/RoboticsAcademy#4253`, Dec 28, 2026.)*
2. **`logistic_holonomic_robot.launch.py` `static_transform_publisher` positional args crash:** Fails with `error parsing command line arguments: Frame id must not be empty` (exit code `1`) in `7.0.0`. Upstream `RoboticsInfrastructure/lyrical-devel` now uses `--frame-id map --child-frame-id odom`.
3. **`Warehouse 1/2 Ackermann` missing laser sensor & bridge:** `/logistic_robot/laser/scan` is absent in `7.0.0`. Upstream `RoboticsInfrastructure/lyrical-devel` adds both the `gpu_lidar` macro and bridge entry.
4. **`WebGUI.py` hardcoded to `/logistic_robot/odom`:** MiR100 pose never updates in `7.0.0`. Upstream `RoboticsAcademy/lyrical-devel` now subscribes to both `["logistic_robot", "mir100"]`. *(Closed in `JdeRobot/RoboticsAcademy#4250`, Dec 24, 2026.)*
5. **`Warehouse 1` / `Warehouse 2` listing `rviz` without `tools_config.rviz`:** Upstream `RoboticsInfrastructure/database/worlds.sql` (`lyrical-devel`) removed `rviz` from scenes `58` and `59`.
6. **`nav2_bringup` missing from `7.0.0` image:** Added to `RoboticsAcademy/scripts/RADI/Dockerfile.dependencies_lyrical` (lines 216–217) on `lyrical-devel` (awaiting next Docker Hub image rebuild). *(Closed in `JdeRobot/RoboticsAcademy#4251`, Dec 24, 2026.)*

---

## 3. Verified Non-Issues & Additional Observations

- **`amazon_robot_harmonic.config` `/world/world_demo/stats` (ruled out as runtime bug):** Although line 122 specifies `/world/world_demo/stats` while the world is named `default`, live browser testing in Gazebo `v10.7.0` confirmed the `WorldStats` plugin gracefully falls back and renders live metrics (`RTF 90.21%`, `Sim time 00:00:30.100`, `Real time 00:00:35.277`, `Iterations 15050`).
- **`MotorsNode` `0.3` argument in `HAL.py` (ruled out):** `HAL.py:34` calls `MotorsNode("/logistic_robot/cmd_vel", 4, 0.3)`, which looks like a `0.3 rad/s` cap, but `MotorsNode.__init__` in `common/hal_interfaces/.../motors.py` ignores `maxV` and `maxW`. No actual velocity clamping occurs.
- **Spaces in Ackermann URDF robot name (no runtime error):** `<robot name="logistic ackermann robot">` spawned and drove cleanly without xacro/RSP/Gazebo errors in `7.0.0`.
- **C++ template builds cleanly:** `colcon build` succeeded (`exit code 0`, `12.3s`) with only CMake deprecation and `CMP0167` warnings.
- **Hardcoded `Warehouse 1` coordinates in `map.py` / `Map.cpp`:** Both still hardcode `(6.8 - x) * 20.22 * 0.545` and `(10.31 - y) * 20.17 * 0.72` on `lyrical-devel`, while `WebGUI.tsx` applies `resize_factor = 0.62, offset_x = 59, offset_y = 36` for `Map2` (`1075x699`). Needs a visual browser pass with `Warehouse 2` once the next image ships to quantify any alignment offset.
- **Minor Gazebo deprecation warnings:** `//sensor/gz_frame_id is deprecated. Please use //sensor/frame_id instead.` appears for both Holonomic and MiR100 laser sensors, plus Collada `COLOR` triangle input warnings.
