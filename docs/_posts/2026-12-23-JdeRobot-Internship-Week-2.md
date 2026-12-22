---
title: "Internship Progress Week 2 (Dec 16 ~ Dec 23)"
date: 2026-12-23 10:00:00 +0530
categories: [Internship 2026, Progress]
tags: [internship, progress, week-2, monaco-3d, gpu, d3d12, wsl2]
published: true
---

This week I upgraded the local JdeRobot Docker images, set up the **Monaco 3D Circuit** testing stack, diagnosed why GPU rendering was falling back to CPU on Windows/WSL 2, and enabled hardware-accelerated OpenGL via Mesa D3D12.

---

## Main Goals for the Week
- Pull the latest `jderobot/robotics-academy` and `jderobot/robotics-database` images.
- Set up the `monaco-3d` Docker Compose stack from `Dev-sh21/RoboticsInfrastructure` (`issue-863-monaco-3d-circuit`).
- Diagnose why JdeRobot reported `GPU: OFF` / CPU-only fallback inside Docker on Windows/WSL 2.
- Enable hardware OpenGL rendering on the NVIDIA RTX 4060 via Mesa D3D12.

---

## 1. Docker Image Upgrade
I pulled the latest updated images:
- `jderobot/robotics-academy:latest` (`6653c0d8789c`, ROS 2 Lyrical, Django `6.1.4`)
- `jderobot/robotics-database:latest` (`3c284a264512`)

---

## 2. Monaco 3D Circuit Setup
I sparse-cloned the `issue-863-monaco-3d-circuit` branch from `Dev-sh21/RoboticsInfrastructure` into `monaco-3d/` using `--no-cone` and `core.protectNTFS=false` (to bypass an unrelated Windows-invalid path with a trailing space: `Industrial/ur3_gripper_moveit_config `). The following assets were checked out and bind-mounted read-only into `monaco-3d-container`:
- `CustomRobots/f1/models/monaco` (13 files)
- `CustomRobots/f1/models/monaco_racing_lights` (5 files)
- `Scenes/monaco_line.world`
- `Launchers/monaco_circuit.launch.py`
- `Launchers/racing_lights_controller.py`
- `Launchers/visualization/monaco_circuit.config`

After stopping the previous Developer Mode stack to avoid `world_db` and port conflicts, I started `monaco-3d` and verified all 6 bind mounts, Django `6.1.4` returning HTTP `200` on `http://127.0.0.1:7164/academy/`, and launched the **Follow Line** exercise.

---

## 3. Diagnosing GPU Fallback on Windows / WSL 2
Although `nvidia-smi` worked inside `monaco-3d-container` (`NVIDIA GeForce RTX 4060 Laptop GPU`, CUDA UMD `13.5`), JdeRobot logs reported:
- `WARNING: 'Microsoft' vendor found, but no GPU in /dev/dri directory. Falling back to CPU-only mode`
- `/dev/dri does not exist. No direct GPU access.`

Investigation showed two root causes:
1. **WSL 2 Device Model vs JdeRobot Check:** The WSL 2 kernel (`6.6.87.2-microsoft-standard-WSL2`) exposes GPU acceleration through `/dev/dxg` rather than Linux `/dev/dri/card*`. JdeRobot's `/set_dri_name.sh`, `check_gpu_acceleration()`, and `LauncherGzsim` strictly check `/dev/dri/card*` (for VirtualGL `vglrun`), so the UI reports `GPU: OFF` on WSL 2.
2. **Default Mesa Renderer:** Without explicit D3D12 environment variables, OpenGL inside the container defaulted to CPU software rendering (`llvmpipe (LLVM 22.1.2, 256 bits)`).

---

## 4. Enabling Hardware OpenGL via Mesa D3D12
Because `d3d12_dri.so` and `/usr/lib/wsl/lib/libd3d12*.so` are available inside the container, I added these environment variables to `monaco-3d/docker-compose.yaml` and recreated the container:

```yaml
- GALLIUM_DRIVER=d3d12
- MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA
```

Testing the default EGL/OpenGL context inside `monaco-3d-container` (without command-line overrides) confirmed the renderer switched from `llvmpipe` to:
- **`GL_VENDOR`:** `Microsoft Corporation`
- **`GL_RENDERER`:** `D3D12 (NVIDIA GeForce RTX 4060 Laptop GPU)`
- **`GL_VERSION`:** `4.6 (Compatibility Profile) Mesa 26.2.4-1ubuntu1~26.04.1`

*(Note: JdeRobot's startup log and UI badge still show `OFF` because of the hard-coded `/dev/dri` check, while OpenGL/EGL rendering now uses the RTX 4060 via D3D12.)*

---

## Next Steps
- Continue testing the Monaco 3D circuit assets, racing lights controller, and Gazebo visualization with D3D12 enabled.
- Document further findings and prepare upcoming PRs/updates for RoboticsAcademy and RoboticsInfrastructure.
