# PLAN.md — mycosoft-embodiment — 2026-08-31

Roadmap for making this a proper standalone control backend/frontend that MYCA
talks to, rather than a sub-directory inside mycosoft-mas.

---

## Current State

The package contains three async HTTP client modules extracted verbatim from
`MycosoftLabs/mycosoft-mas/mycosoft-embodiment/`:

- `ElephantRoboticsArmClient` — pose control, gripper, health
- `JetsonCameraClient` — frame capture
- `EmbodimentController` — orchestrates the two above

These are **client stubs only**. They assume HTTP services are already running
at hardcoded LAN addresses (`192.168.0.100:8090` for the arm,
`192.168.0.100:8080` for the camera). There are no tests, no CI, no CLI, no
config, no server-side code, and no MYCA integration wiring.

---

## Phase 1 — Standalone Package Hygiene

Make this installable and testable in isolation.

- [ ] Add a `py.typed` marker and type stubs / inline types where missing.
- [ ] Extract hardcoded IPs into configuration (env vars or a config file).
- [ ] Add unit tests with `pytest` + `httpx`-compatible mock transport
      (no real hardware required).
- [ ] Add `ruff` or `flake8` linting config.
- [ ] Add a GitHub Actions CI workflow: lint + test on push/PR.
- [ ] Confirm `pip install -e .` works cleanly on Python 3.11+.

## Phase 2 — Server-Side Arm Control Service

The current clients talk to an HTTP service at `:8090` — but the code for
that service does not live in this repo (it runs on-device). Either:

**Option A:** Keep the server on-device, document the API contract here so
both sides stay in sync.

**Option B:** Build the server in this repo (FastAPI or similar) so a single
`docker compose up` brings up the arm control service that translates HTTP
into the ElephantRobotics SDK wire protocol.

Decision depends on whether the arm's on-device service is already stable or
needs active development.

- [ ] Document the arm service HTTP API contract (OpenAPI spec or at minimum
      a markdown file listing endpoints, request/response shapes, error codes).
- [ ] Document the camera service HTTP API contract.
- [ ] If Option B: implement FastAPI server wrapping the ElephantRobotics
      Python SDK (`pymycobot` or equivalent).

## Phase 3 — MYCA Integration

Wire this package into MYCA's action/tool system so the AI assistant can
invoke arm commands as tool calls.

- [ ] Define MYCA tool definitions (following `mycosoft_mas/tool_actions/`
      patterns) that map to `EmbodimentController` methods.
- [ ] Add an embodiment action set: `move_arm`, `open_gripper`,
      `close_gripper`, `capture_snapshot`, `look_at_sky`.
- [ ] Register these tools in MAS's capability discovery so MYCA can find them
      at runtime.
- [ ] Coordinate with the MAS repo: either import this package as a dependency
      (`pip install mycosoft-embodiment`) or use the HTTP service from Phase 2.

## Phase 4 — Frontend / Dashboard

Add a UI for manual arm control and live camera feed, accessible from the
Mycosoft website or a standalone page.

- [ ] Build a web control panel (React or Next.js component) with:
      - Live camera feed (frame polling or WebSocket stream)
      - Pose sliders / joystick for manual arm positioning
      - Gripper open/close buttons
      - Health status indicator
- [ ] Decide on hosting: embed in the existing website repo as a device page
      under `/devices/embodiment`, or serve from this repo independently.
- [ ] Add WebSocket or SSE streaming for the camera feed to avoid polling.

## Phase 5 — Safety, Logging, Multi-Arm

- [ ] Add safety limits: joint bounds, max speed, workspace envelope checks.
- [ ] Add structured logging for every arm command (audit trail).
- [ ] Support multiple arms / cameras via config (not just one hardcoded IP).
- [ ] Add a Dockerfile for the control service.
- [ ] Add integration tests that run against a simulated arm endpoint.

---

## Next 5 Concrete Steps

1. **Extract config from hardcoded IPs.** Replace `192.168.0.100` defaults
   with env-var-driven config (`EMBODIMENT_ARM_URL`, `EMBODIMENT_CAMERA_URL`).
   This unblocks testing on any network.

2. **Add pytest tests with mocked HTTP.** Use `httpx.MockTransport` or
   `respx` to test `ElephantRoboticsArmClient` and `JetsonCameraClient`
   without hardware. Cover: health, move_to_pose, gripper open/close, frame
   capture, error handling.

3. **Add CI workflow.** A `.github/workflows/ci.yml` that runs lint + tests
   on push to `main` and on PRs.

4. **Document the arm service API contract.** Create
   `docs/arm-service-api.md` listing every endpoint the client calls, expected
   request/response JSON, and error codes. This is the interface contract
   between this repo and whatever runs on-device.

5. **Wire into MAS as a pip-installable dependency.** Update the MAS
   `pyproject.toml` to depend on this package (git URL or local path), and
   update MAS imports from `mycosoft-embodiment.embodiment` to `embodiment`.

---

## Definition of Done — v0

v0 is when another Mycosoft engineer can install, test, and use this package
without reading the MAS monorepo.

- [ ] `pip install -e .` succeeds on a clean Python 3.11+ venv.
- [ ] `pytest` passes with ≥80% line coverage on all client modules.
- [ ] CI is green on `main`.
- [ ] Arm and camera service API contracts are documented.
- [ ] Hardcoded IPs are replaced with configurable URLs.
- [ ] README explains how to run against real hardware and how to run tests
      without hardware.
- [ ] MAS repo has a migration path documented (import from this package
      instead of the inline copy).
