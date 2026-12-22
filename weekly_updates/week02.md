---
layout: page
title: "Internship Progress Week 2"
permalink: /weekly-updates/week2/
---

This week I updated the local Docker setup, configured the **Monaco 3D circuit** for testing, and resolved GPU rendering fallback on Windows/WSL 2.

## Summary of Work
- Updated to the latest **RoboticsAcademy** and database Docker images.
- Set up the **Monaco 3D circuit** environment using the `RoboticsInfrastructure` models and launchers, and tested it with the Follow Line exercise.
- Diagnosed why JdeRobot showed CPU fallback on Windows/WSL 2.
- Enabled hardware-accelerated OpenGL rendering via Mesa D3D12 so simulation graphics can use the NVIDIA GPU.

## Next Steps
- Continue testing the Monaco 3D circuit and racing lights behavior.
- Work on upcoming improvements and document progress regularly.
