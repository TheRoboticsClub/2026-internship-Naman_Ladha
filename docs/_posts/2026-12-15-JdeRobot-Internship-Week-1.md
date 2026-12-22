---
title: "Internship Progress Week 1 (Dec 2 ~ Dec 15)"
date: 2026-12-15 10:00:00 +0530
categories: [Internship 2026, Progress]
tags: [internship, progress, week-1, docker, wsl2, robotics-academy]
published: true
---

This week marked the start of my JdeRobot 2026 Internship. The main focus was setting up the **RoboticsAcademy** Developer Mode environment locally on Windows 11 with Docker Desktop (WSL 2 backend), building the React frontend bundle, and verifying the complete backend and database stack.

---

## Main Goals for the Week
- Pull the official JdeRobot Docker images (`robotics-database` and `robotics-academy`).
- Clone `RoboticsAcademy` (with recursive submodules) and `RoboticsApplicationManager` (`src/`) with Linux-compatible LF line endings.
- Package `common.zip` and build the `react_frontend` bundle.
- Adapt the Docker Compose configuration for Windows Docker Desktop and verify the running developer environment.

---

## 1. Docker Images Setup
I pulled the official container images required for running RoboticsAcademy locally:
- `jderobot/robotics-database:latest`
- `jderobot/robotics-academy:latest`

---

## 2. Repository Clone (Windows + LF Line Endings)
Because the local workspace is bind-mounted into Linux containers, I cloned both repositories with `core.autocrlf=false` and `core.eol=lf` to avoid CRLF script errors inside the container:
- `JdeRobot/RoboticsAcademy` (`humble-devel` branch, including the `RoboticsInfrastructure` submodule)
- `JdeRobot/RoboticsApplicationManager` (`humble-devel` branch, cloned into `RoboticsAcademy/src`)

I also switched Git HTTP transport to `HTTP/1.1` after an initial connection reset during the large download, which allowed both repositories and submodules to clone cleanly.

---

## 3. Common Interfaces Bundle and React Frontend Build
- Created `react_frontend/src/common.zip` containing `console_interfaces`, `gui_interfaces`, and `hal_interfaces` (22 entries total).
- Installed Yarn (`1.22.22`) alongside Node `v24.18.0`.
- Ran `yarn install` and `yarn build` inside `react_frontend/`, confirming that Webpack `5.108.4` compiled cleanly into `react_frontend/static/react_frontend`.

---

## 4. Windows Docker Compose Setup & Verification
I copied `compose_cfg/dev_humble_nvidia_windows.yaml` to `docker-compose.yaml` and removed the Linux-only `/dev/dri` device entry since Docker Desktop on Windows does not expose `/dev/dri`. After starting the stack, I verified:
- `world_db` container: `Up (healthy)` on port `5432`
- `developer-container`: `Up` on ports `7163`, `7164`, and `6080-6090`
- Django `4.1.7` serving `http://127.0.0.1:7164/academy/` with HTTP `200`
- RAM WebSocket server listening on port `7163`
- `nvidia-smi` inside the container detecting `NVIDIA GeForce RTX 4060 Laptop GPU`

---

## Next Steps
- Update to the newer `jderobot/robotics-academy:latest` image.
- Set up and test the Monaco 3D circuit branch from `RoboticsInfrastructure`.
- Investigate why JdeRobot reports CPU-only fallback on Windows/WSL 2 despite `nvidia-smi` working inside Docker.
