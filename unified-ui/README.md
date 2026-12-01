<!--
SPDX-FileCopyrightText: (C) 2026 Intel Corporation
SPDX-License-Identifier: Apache-2.0
-->

# Unified Metro AI Suite UI - design package (draft, not yet approved)

One consistent UI to replace the per-app Grafana / Flask / Gradio / FastAPI front ends of the
Metro AI Suite samples. This folder holds the **wireframes and design notes only**. No UI code
has been scaffolded yet; the wireframes must be explicitly approved first (hard gate in the
`unified-ui-ux-builder` skill).

## Goals

- Same look and feel across all apps (shared shell, design tokens, components).
- Fewer command-line steps: start/stop, configure and monitor from the UI.
- Real-time CPU / iGPU / NPU consumption in the UI, fed by `metrics-manager`.

## Apps covered

| App | Variants | Today's UI |
|---|---|---|
| Smart Parking | with / without Scenescape | Grafana (+ Node-RED, Scenescape UI) |
| Loitering Detection | console UI / non-console | Grafana, optional Flask console |
| Smart Intersection | Scenescape, optional Trusted Compute | Grafana |
| Smart Corridor | Scenescape, multi-machine parent/child | Grafana |
| Smart Tolling | Scenescape | Grafana |
| Smart Building Digital Twin | Scenescape | FastAPI SSE dashboard (no Grafana) |
| Smart Traffic Intersection Agent | optional TC / RI overrides | Gradio |

## Wireframes

- Editable source: [wireframes/unified-metro-ui-wireframe.drawio](./wireframes/unified-metro-ui-wireframe.drawio)
  (7 pages; open in draw.io desktop, https://app.diagrams.net, or the VS Code Draw.io extension).
- Images in [wireframes/images/](./wireframes/images) are approximate previews rendered outside
  draw.io; the `.drawio` file is the source of truth. Update the `.drawio` first, then the images.

| # | Page | Image | Purpose |
|---|---|---|---|
| 1 | Shell + Overview | [image](./wireframes/images/1-shell-overview.png) | Shared shell: header (app switcher, mode pill, health pills, theme toggle), sidebar (same items for every app, app-specific Analytics), stat cards, live stream grid, event feed, CPU/iGPU/NPU strip, pipelines table. Also shows the Docs & Help modal (QR code) and the shared filter bar (time range, refresh, per-app filters). |
| 2 | System Performance | [image](./wireframes/images/2-system-performance.png) | Replaces the identical Grafana "System Performance" dashboard: CPU / iGPU / NPU gauges, usage, temperature, frequency, power and memory charts, pipeline-to-device attribution. |
| 3 | Pipelines | [image](./wireframes/images/3-pipelines.png) | Replaces CLI/curl steps: per-pipeline source, model and device (CPU/GPU/NPU), start/stop, zone drawing, resource impact, stack health, read-only log viewer. |
| 4 | App-specific analytics | [image](./wireframes/images/4-app-analytics.png) | Native replacements of each app's Grafana panels (parking zones, loitering table, intersection lanes and VRU map, corridor events, tolling stats, digital twin alerts). |
| 5 | Architecture | [image](./wireframes/images/5-architecture.png) | Browser -> nginx -> UI backend -> Prometheus / metrics-manager / pipeline server / MQTT / InfluxDB / Scenescape; per-app manifest. |
| 6 | Traffic Intersection Agent | [image](./wireframes/images/6-traffic-intersection-agent.png) | "AI Insights" page replacing the Gradio UI: camera gallery, per-direction density, weather, VLM summary, alerts. |
| 7 | Corridor nodes | [image](./wireframes/images/7-corridor-nodes.png) | Parent/child node status, per-node metrics, scene-linking status (linking itself stays in Scenescape UI). |

## Key design decisions

- **One shared UI, config-driven per app** via a per-app manifest (navigation, panels,
  capability flags: scenescape, console, node-red, influx, mqtt, vlm, trusted-compute,
  multi-node). Navigation items for tools an app lacks are hidden.
- **Stack:** React + Redux Toolkit + Tailwind v4 + Radix/shadcn (stack A of the skill), chosen for
  charts, tables, tabs and routing. To be confirmed.
- **Grafana:** the new UI replaces it for users. Panels that are costly to port (for example the
  intersection geomap) are embedded temporarily; Grafana is removed once everything is ported.
- **Stream grid is data-driven.** Stream counts differ per app (3 to 12 pipelines); the grid
  adapts and shows CPU/GPU/NPU variants as a device badge on one stream, not as extra tiles.
- **External tools** (Scenescape, Node-RED, InfluxDB, Prometheus) are links, shown only when the
  app has them. They are not rebuilt.
- **Trusted Compute needs no separate UI.** The Smart Intersection Trusted Compute deployment
  exposes the same UIs behind the same nginx paths. It only changes how services run (Kata
  container with resource limits for the pipeline server, plus a DNS relay), so the unified UI
  is the same; only its connectivity needs validating there.
- **Agent UI migration (Gradio to unified UI) is approved.**

## Glossary of wireframe terms

- **Shared shell:** the frame around every page (header bar and left sidebar). Identical in all
  apps; only the page content changes.
- **Stat card:** a small box showing one headline number with a label (for example "Active
  pipelines 3/4").
- **Health pills:** small coloured badges in the header showing whether each backend service
  (DLSPS, MQTT, Prometheus, ...) is up.
- **Theme toggle:** button switching between light and dark mode (required by the skill).
- **Event feed:** a live-updating list of events (time, source, event, status) without page
  refresh.

## Data sources and backend

- Existing services stay unchanged: DL Streamer Pipeline Server REST (`/api/`), WebRTC/WHEP,
  Prometheus, nginx routes.
- Live metrics: `metrics-manager` (`:9090` capabilities, `/metrics/stream` SSE) for CPU/iGPU/NPU
  and hardware identity; Prometheus for history.
- A small shared backend (generalised from `metro-vision-ai-app-recipe/console-addon`) adds what
  is missing: MQTT-to-SSE bridge (Mosquitto has no WebSocket listener), InfluxDB proxy with
  server-side token, zone drawing, health, logs, stack control, digital twin metrics adapter.
- In every Scenescape flow nginx serves Scenescape at `/`, so the unified UI mounts at a
  sub-path (for example `/suite/`).

## Scope

- In the UI: dashboards, live streams, pipelines, device choice, sources, zones, system
  performance (per node), health, read-only logs, docs QR.
- Phase 2 candidate: benchmark / stream-density runner.
- Stays CLI / one-time: `install.sh`, offline package generation, Trusted Compute deployment,
  corridor multi-node `.env` setup, Geti model export.

## Open items

- Wireframe approval (including checking each element against the skill's component library,
  layout patterns and design tokens).
- Corridor dashboard defines variables for collision, stall, near-miss and congestion events but
  displays only reappearance and wrong-way; confirm whether to include them.
- Corridor child nodes must expose metrics for the per-node view (not verified).
- Digital twin has no metrics-manager or Prometheus; needs an adapter or compose change.
- Intersection geomap has no component in the skill's library; embed temporarily or approve a
  deviation.
- Stack control from a container (docker socket) is security-sensitive and needs sign-off.
- Node-RED flows were not reviewed for user-visible features.
- Trusted Compute: validate on a real deployment that the UI backend can reach services through
  the DNS relay, that live CPU/iGPU/NPU metrics work with the isolated pipeline server, and that
  the backend itself can run there. The agent's own Trusted Compute overlays were not reviewed.
