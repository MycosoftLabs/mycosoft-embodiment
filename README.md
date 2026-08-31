# mycosoft-embodiment

MYCA's physical embodiment layer — control software for the ElephantRobotics
robot arm and Jetson-based camera that MYCA (Mycosoft's AI assistant) uses to
interact with the physical world.

## What This Is

This is a Python package providing async HTTP clients that let MYCA command:

- **ElephantRobotics arm** — 6-DOF pose control (x/y/z + roll/pitch/yaw),
  gripper open/close, health checks
- **Jetson camera** — frame capture from the camera mounted on or near the arm

The `EmbodimentController` class combines both into a single interface so MYCA
can coordinate arm movements with visual feedback (e.g., move to a pose, then
capture a snapshot).

## Architecture

```
MYCA (MAS orchestrator)
  │
  ▼
EmbodimentController          ← this repo
  ├── ElephantRoboticsArmClient  → HTTP → arm control service  (192.168.0.100:8090)
  └── JetsonCameraClient         → HTTP → camera service        (192.168.0.100:8080)
```

The clients are thin HTTP wrappers over `httpx`. They talk to on-device HTTP
services running on the lab network (default: `192.168.0.100`). The actual
firmware/drivers on the arm and Jetson are managed separately — this repo owns
only the client-side control layer.

## Origin

This code was extracted from `MycosoftLabs/mycosoft-mas` where it lived at
`mycosoft-mas/mycosoft-embodiment/`. The original copy remains in the MAS repo;
this standalone repo exists so the embodiment package can evolve, version, and
test independently.

## Package Layout

```
pyproject.toml                      Python project metadata (setuptools, Python ≥3.11, httpx)
embodiment/
  __init__.py                       Exports EmbodimentController, EmbodimentSnapshot
  controller.py                     Orchestrates arm + camera into unified actions
  arm/
    __init__.py                     Exports ArmPose, ElephantRoboticsArmClient
    elephant_robotics_arm.py        Async HTTP client for the arm control service
  camera/
    __init__.py                     Exports JetsonCameraClient
    jetson_camera.py                Async HTTP client for the Jetson camera service
```

## Quick Start

```bash
pip install -e .
```

```python
import asyncio
from embodiment import EmbodimentController

async def main():
    ctrl = EmbodimentController(
        arm_base_url="http://192.168.0.100:8090",
        camera_base_url="http://192.168.0.100:8080",
    )
    try:
        status = await ctrl.arm.health()
        print("Arm status:", status)

        await ctrl.look_at_sky_pose()

        snap = await ctrl.capture_snapshot()
        print("Snapshot at", snap.timestamp, "— frame bytes:", len(snap.frame_bytes or b""))
    finally:
        await ctrl.close()

asyncio.run(main())
```

Requires the arm and camera HTTP services to be running on the lab network.

## Sibling Repos

| Repository | Role |
|---|---|
| [mycosoft-mas](https://github.com/MycosoftLabs/mycosoft-mas) | MAS orchestrator — MYCA lives here; original home of this code |
| [mycobrain](https://github.com/MycosoftLabs/mycobrain) | Core hardware motherboard (C++) |
| [MycaControl](https://github.com/MycosoftLabs/MycaControl) | Baseline locomotion controller for droids |
| [website](https://github.com/MycosoftLabs/website) | Mycosoft.com — MYCA UI, device dashboards |

## Export Control

This repository may contain technical data subject to U.S. export-control laws
(EAR / ITAR). See [NOTICE](NOTICE) and [SECURITY.md](SECURITY.md).

## Contact

- **Licensing:** legal@mycosoft.org
- **Security:** security@mycosoft.org
