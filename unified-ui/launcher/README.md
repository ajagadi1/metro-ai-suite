<!--
SPDX-FileCopyrightText: (C) 2026 Intel Corporation
SPDX-License-Identifier: Apache-2.0
-->

# Launcher - design package (draft, not yet approved)

A one-screen launcher that lists the apps, starts the one the user picks (only one app runs at a
time), and then sends the user to that app's own unified UI. This folder holds the **wireframes
and the user journey only**. No code has been written; the wireframes must be explicitly approved
first (hard gate in the `unified-ui-ux-builder` skill).

The unified UI design for the apps themselves is in [../README.md](../README.md).

## Goals

- **Very simple UX:** one screen, one click to launch, no forms, no settings.
- **No configuration by the user:** everything is set automatically (see
  [Zero configuration](#zero-configuration)).
- **No waiting at launch:** models, videos and images are prepared in advance.
- **See machine headroom:** live CPU, iGPU and NPU usage from `metrics-manager`.

## Apps in scope

| App | Variants on its card | Notes |
|---|---|---|
| Smart Parking | Standalone / With Scenescape | One-time model license acceptance is an open point |
| Crowd Control | none | **Placeholder card** ("Coming soon", Launch disabled). The app does not exist yet and is built separately |
| Loitering Detection | Standard / With Console UI | |
| Smart Corridor | none | Single node only; multi-node stays a command-line deployment |

Out of scope for now: Smart Intersection, Smart Tolling, Smart Building Digital Twin, Smart Traffic
Intersection Agent.

## Wireframes

- Editable source: [wireframes/launcher-wireframe.drawio](./wireframes/launcher-wireframe.drawio)
  (4 pages; open in draw.io desktop, https://app.diagrams.net, or the VS Code Draw.io extension).
- Images in [wireframes/images/](./wireframes/images) are approximate previews rendered outside
  draw.io; the `.drawio` file is the source of truth.

| # | Page | Image | Purpose |
|---|---|---|---|
| 1 | Launcher home | [image](./wireframes/images/1-home.png) | The one screen: compute strip (CPU / iGPU / NPU) and one card per app. Shows four different card states at once. |
| 2 | Switching apps | [image](./wireframes/images/2-switching-apps.png) | Launching while another app runs: the single confirmation, plain-language progress, and the Running card with **Open app**. |
| 3 | Card states and failure | [image](./wireframes/images/3-card-states.png) | Every card state (Preparing, Ready, Starting, Running, Failed, Coming soon) and the failure message with Retry. |
| 4 | How it fits together | [image](./wireframes/images/4-how-it-fits.png) | `launcher.sh`, host service, the launcher's own metrics-manager, pre-setup, manifest, the app stack and the Switch app link. |

The header of each app's wireframe in [../wireframes/](../wireframes) now shows **App name | Switch
app** instead of the earlier app switcher dropdown (the link is conditional, see below).

## User journey

### First run (once per machine)

1. The user runs `launcher.sh` in a terminal on the edge machine.
2. The script checks that its port is free, starts the launcher's own metrics-manager and the
   launcher service, prints the launcher URL and opens the browser. One-time terminal steps that
   some apps need (for example a license acceptance or `sudo`) are sorted at the app level later.
3. The launcher opens on one screen. In the background it prepares the apps one at a time (models,
   videos, images). Cards show **Preparing 60%**, then turn **Ready**.

### Everyday use

1. The user opens the launcher (the URL printed by `launcher.sh`). The compute strip shows live CPU,
   iGPU and NPU usage; the cards show each app's state.
2. An app that is already running (started earlier, after a reboot or from the command line) is
   detected and shown as **Running**.
3. The user clicks **Launch** on a **Ready** card. If the app has variants (Parking, Loitering), the
   small switch on the card is used; nothing else is asked.
4. The card shows progress in plain words ("Starting services...", "Almost ready").
5. When the app is healthy the card turns **Running** and **Open app** becomes the prominent
   button; the page title changes to "<app> is ready". The app is **not** opened automatically,
   because browsers block a script from opening a tab without a recent click. The user clicks
   **Open app**, which opens the app in a new tab. The first time, a short notice explains the
   self-signed certificate.
6. The user works in the app's unified UI (see the wireframes in [../wireframes/](../wireframes)).

### Switching to another app

1. In the app header the user clicks **Switch app**; the launcher opens.
2. The user clicks **Launch** on another card.
3. One confirmation appears: "Stop <current app> and start <new app>? The current app will be
   stopped and its data deleted." **Continue** stops the old app, then starts the new one.
4. Progress and opening the new app are the same as in everyday use.

### Stopping

- **Stop** on the running card stops the app and returns the card to **Ready**.

### Running an app standalone (no launcher)

- The user can still start an app with the existing scripts. The app works exactly as today and its
  header shows **no Switch app link** (see [Switch app](#switch-app-link-conditional)).

### When something goes wrong

- A failed launch shows one sentence ("Could not start Smart Corridor: not enough free disk
  space.") and **Retry**. The system is left cleanly stopped. **Details** is an optional read-only
  log.
- If the launcher cannot reach Docker, one banner says so and the compute strip shows n/a.

## Card states

| State | What the card shows | Main action |
|---|---|---|
| Preparing | Progress bar and plain-language step | Launch (starts as soon as ready) |
| Ready | Description, optional variant switch | **Launch** |
| Starting | Progress in plain words | Cancel |
| Running | Variant locked; page title says "<app> is ready" when it first becomes ready | **Open app** (prominent), small **Stop** |
| Failed | One-sentence reason | **Retry**, Details |
| Coming soon | Placeholder (Crowd Control) | Launch disabled |

## Zero configuration

The launcher sets everything itself; there are no forms. Defaults live in a versioned launcher
manifest, not in the UI.

| Setting today | Handled by the launcher |
|---|---|
| `HOST_IP` | Auto-detected |
| `SAMPLE_APP`, console UI, Scenescape mode | Derived from the card and its variant switch, written when launching |
| Device (CPU / GPU / NPU) | Auto-detected |
| Proxies | Inherited from the launcher's environment |
| Secrets and certificates | Already generated by each app's own scripts |
| Ports | The launcher uses its own free port; apps keep theirs |

## Switch app link (conditional)

- The launcher starts an app with `LAUNCHER_URL` set in the environment of the `docker compose`
  command (the launcher's host IP, not `localhost`). It is **not** written to the shared `.env`, so
  it cannot leak into later standalone runs.
- The compose file passes it to the UI backend; the app's info endpoint returns it; the header shows
  **Switch app** only when it is set and the launcher answers.
- Standalone runs leave it empty, so no link is shown.

## How it works

- **`launcher.sh`:** checks the launcher port is free, starts the launcher's own metrics-manager and
  the host service, prints the URL and opens the browser.
- **Launcher host service:** a small process that runs as the user on the host (not in a container,
  so no Docker socket is mounted). It performs only a fixed list of actions (prepare, launch, stop,
  status), one at a time, and listens on localhost (token if remote access is enabled). Status comes
  from containers and health URLs, so apps started outside the launcher are detected.
- **Pre-setup:** one app at a time, only while nothing runs. For each app: `install.sh` (downloads
  models and videos, skipped when present; also rewrites the shared `.env` and compose file and runs
  `docker compose down -v`), then `docker compose pull`. At launch `install.sh` runs again for the
  chosen app, which is fast once the downloads are cached.
- **Compute strip:** the launcher's own metrics-manager publishes only `:9090` on localhost and the
  launcher reads CPU, iGPU and NPU from it, with no app running. It was verified on this machine
  (`intel/metrics-manager:2026.3.0-rc1`, non-privileged) that it runs alongside an app's own copy:
  app stacks publish no metrics-manager host ports. Two copies publishing the **same** host port fail
  (`port is already allocated`), so `launcher.sh` checks its port first.
- **Manifest:** one entry per app (name, description, default variant, prepare / start / stop
  commands, health URL, landing URL). Adding an app is adding an entry; Crowd Control is a
  placeholder entry.

## Open points

### Decisions needed from you

1. **Wireframe approval** (launcher and the updated app headers).
2. **Parking model license.** The Parking `install.sh` asks the user to accept the Ultralytics
   YOLOv11s license. Options: one-time accept in the `launcher.sh` terminal (recorded locally) or a
   one-time Accept on the Parking card. Currently undecided.
3. **Stack for the launcher UI.** Proposed: vanilla JS served by a small Python host service (lightest;
   matches the skill's stack C). To be confirmed.
4. **Does Launch also start the app's predefined sample pipelines** (`sample_start.sh`), or only the
   services, leaving pipelines to the app UI?
5. **Remote access.** Localhost only, or also reachable from other machines (token required)?
6. **Wording of the data-deletion warning.** `install.sh` runs `docker compose down -v` when switching.
   Confirm the plain-language text and whether any data should be kept.
7. **Crowd Control entry.** Placeholder now; fill in the manifest when the app exists.

### To verify or complete (follow-ups)

- App-level prompts and `sudo` (for example Corridor's `sudo chown` on secrets) are deferred to the
  app level; the launcher assumes non-interactive scripts.
- Free-disk preflight (not measured), partial downloads (the cache check tests only that a file exists)
  and whether Corridor's `init.sh` skips files already present.
- Offline or air-gapped hosts: feed the preparation step from the apps' offline package generators.
- metrics-manager: values under load (the test machine was idle), rc2 (rc1 was tested) and the
  cost of two copies sampling; power and temperature need `privileged` and are left out.
- The first GPU or NPU model compile at launch is not removed by pre-setup.
- Series names differ from the Grafana dashboards (`cpu_usage_idle`, `gpu_engine_usage_usage`,
  `npu_utilization`, `mem_used_percent`); the launcher needs its own mapping.
- Check each wireframe element against the skill's component library, layout patterns and design
  tokens (not done yet).
