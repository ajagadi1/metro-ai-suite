<!--
SPDX-FileCopyrightText: (C) 2026 Intel Corporation
SPDX-License-Identifier: Apache-2.0
-->

# Unified Metro AI Suite UI - design package (draft, not yet approved)

One consistent UI to replace the per-app Grafana / Flask / Gradio / FastAPI front ends of the
Metro AI Suite samples. This folder holds the **wireframes and design notes only**. No UI code
has been scaffolded yet; the wireframes must be explicitly approved first (hard gate in the
`unified-ui-ux-builder` skill).

**Launcher:** a separate one-screen launcher starts one app at a time and sends the user to that
app's UI. Its wireframes and user journey are in [launcher/README.md](./launcher/README.md).
Current focus apps: Smart Parking, Crowd Control (new, placeholder), Loitering Detection and Smart
Corridor; the other apps below are kept in the design for later.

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
| 1 | Shell + Overview | [image](./wireframes/images/1-shell-overview.png) | Shared shell: header (app name, a **Switch app** link to the launcher shown only when the app was started from it, mode pill, health pills, theme toggle), sidebar (same items for every app, app-specific Analytics; Events & Alerts hidden for apps without events), four stat cards (the fourth is Alerts with top-3 event-type chips, or a KPI for apps without alerts), live stream grid, live event feed with event-type chips, CPU/iGPU/NPU strip, pipelines table. Also shows the Docs & Help modal (QR code) and the shared filter bar (time range, refresh, per-app filters). |
| 2 | System Performance | [image](./wireframes/images/2-system-performance.png) | Replaces the identical Grafana "System Performance" dashboard: CPU / iGPU / NPU gauges, usage, temperature, frequency, power and memory charts, pipeline-to-device attribution. For Smart Corridor it also has a node selector (parent and child machines) and a per-node status strip. |
| 3 | Pipelines | [image](./wireframes/images/3-pipelines.png) | Replaces CLI/curl steps: per-pipeline source, model and device (CPU/GPU/NPU), start/stop, zone drawing, resource impact, stack health, read-only log viewer. |
| 4 | App-specific analytics | [image](./wireframes/images/4-app-analytics.png) | Per-app aggregates, live state, maps and trends (parking zones and occupancy, loiter table, intersection lanes, live jaywalking counts and VRU map, corridor lane charts, tolling stats and charts, digital twin scene state). Event lists are not here: each app shows a "latest events" strip linking to Events & Alerts (Digital Twin: a prominent latest-alerts panel). |
| 5 | Architecture | [image](./wireframes/images/5-architecture.png) | Browser -> nginx -> UI backend -> Prometheus / metrics-manager / pipeline server / MQTT / InfluxDB / Scenescape; per-app manifest. |
| 6 | Traffic Intersection Agent | [image](./wireframes/images/6-traffic-intersection-agent.png) | "AI Insights" page replacing the Gradio UI: camera gallery, per-direction density, weather, VLM summary, alerts. |
| 7 | Events & Alerts | [image](./wireframes/images/7-events-alerts.png) | Full event view: time/source/severity filters, event-type chips with live counts, stacked trend chart, event table, detail drawer with snapshot. |

## Key design decisions

- **One shared UI, config-driven per app** via a per-app manifest (navigation, panels,
  capability flags: scenescape, console, node-red, influx, mqtt, vlm, trusted-compute,
  multi-node). Navigation items for tools an app lacks are hidden.
- **Stack:** React + Redux Toolkit + Tailwind v4 + Radix/shadcn (stack A of the skill), chosen for
  charts, tables, tabs and routing. To be confirmed (open point 2).
- **Grafana:** the new UI replaces it for users. Panels that are costly to port (for example the
  intersection geomap) are embedded temporarily; Grafana is removed once everything is ported.
- **Stream grid is data-driven.** Stream counts differ per app (3 to 12 pipelines); the grid
  adapts and shows CPU/GPU/NPU variants as a device badge on one stream, not as extra tiles.
- **External tools** (Scenescape, Node-RED, InfluxDB, Prometheus) are links, shown only when the
  app has them. They are not rebuilt.
- **Events and the Alerts stat card.** Apps have different event types, so the Overview Alerts
  card shows only the total for the last hour plus chips for the top 3 types (the third chip
  becomes "+N more" when there are more). Clicking it opens Events & Alerts, which has
  event-type filter chips with live counts. Each app's manifest lists its event types: label,
  optional severity, and whether it counts toward the Alerts total. The slot keeps the same
  position and component in every app, so the Overview layout stays identical; apps without
  alerts show a KPI there instead.
- **Events & Alerts vs Analytics.** Rule: lists of discrete events live on Events & Alerts
  (same layout in every app); Analytics keeps aggregates, live state, maps and trends, plus a
  "latest events" strip linking to the full log. Exceptions: the Loitering live loiter table
  stays in Analytics (it is a state snapshot, not a log), and Digital Twin shows a prominent
  "latest narrator alerts" panel in Analytics that links to the full log.

  | App | Events & Alerts page | Alerts card slot |
  |---|---|---|
  | Smart Corridor | Yes: wrong way, reappearance | Alerts |
  | Smart Tolling | Yes: speed violations, heavy vehicles, vehicle events | Alerts |
  | Digital Twin | Yes: narrator alerts (badge switch, fall, luggage ...) | Alerts |
  | Traffic Intersection Agent | Yes: VLM alerts with severity | Alerts |
  | Smart Intersection | Phase 2: jaywalking events derived by the backend. The data holds only region counts (`region_obj_count_2`), no event rows | Live "jaywalking now" count until then |
  | Loitering | Phase 2: loiter started/ended derived by the backend. Today's data is a live snapshot only | KPI (for example active loiterers) until then |
  | Smart Parking | None: page hidden from the sidebar | KPI |

  Crosswalk occupancy is normal pedestrian behaviour, so it is not treated as an alert by
  itself; only the no-pedestrian zone ("jaywalking") is.
- **Trusted Compute needs no separate UI.** The Smart Intersection Trusted Compute deployment
  exposes the same UIs behind the same nginx paths. It only changes how services run (Kata
  container with resource limits for the pipeline server, plus a DNS relay), so the unified UI
  is the same; only its connectivity needs validating there.
- **Smart Corridor multi-machine:** no separate Nodes page in phase 1. A node selector and a
  per-node status strip live on System Performance, shown for Corridor only. Showing whether
  each child scene is linked in the parent's Scenescape is an optional phase 2 item (the
  linking itself stays in Scenescape UI).
- **Agent UI migration (Gradio to unified UI) is approved.**

## Glossary of wireframe terms

- **Shared shell:** the frame around every page (header bar and left sidebar). Identical in all
  apps; only the page content changes.
- **Stat card:** a small box showing one headline number with a label (for example "Active
  pipelines 3/4").
- **Health pills:** small coloured badges in the header showing whether each backend service
  (DLSPS, MQTT, Prometheus, ...) is up.
- **Theme toggle:** button switching between light and dark mode (required by the skill).
- **Switch app:** header link that opens the launcher. Shown only when the launcher started the app
  (it passes `LAUNCHER_URL`); hidden when the app runs standalone.
- **Event feed:** a live-updating list of events (time, source, event type, status) without page
  refresh.
- **Event-type chips:** small filter buttons, one per event type of the current app, each with a
  live count (for example "Wrong way 3").
- **Analytics vs Events & Alerts:** Analytics shows aggregates and live state; Events & Alerts
  is the log of individual events.

## Data sources and backend

- Existing services stay unchanged: DL Streamer Pipeline Server REST (`/api/`), WebRTC/WHEP,
  Prometheus, nginx routes.
- Live metrics: `metrics-manager` (`:9090` capabilities, `/metrics/stream` SSE) for CPU/iGPU/NPU
  and hardware identity; Prometheus for history.
- A small shared backend (generalised from `metro-vision-ai-app-recipe/console-addon`) adds what
  is missing: MQTT-to-SSE bridge (Mosquitto has no WebSocket listener), InfluxDB proxy with
  server-side token, zone drawing, health, logs, digital twin metrics adapter. Starting and
  stopping a whole app is the launcher's job (see [launcher/README.md](./launcher/README.md)), so
  the app UI backend needs no Docker socket.
- In every Scenescape flow nginx serves Scenescape at `/`, so the unified UI mounts at a
  sub-path (for example `/suite/`).

## Scope

- In the UI: dashboards, live streams, pipelines, device choice, sources, zones, system
  performance (per node), health, read-only logs, docs QR.
- Phase 2 candidate: benchmark / stream-density runner.
- Stays CLI / one-time: `install.sh`, offline package generation, Trusted Compute deployment,
  corridor multi-node `.env` setup, Geti model export.

## Open points

### Decisions needed from you

1. **Wireframe approval.** Approve the 7 pages, or list changes. The skill requires explicit
   approval before any UI code is scaffolded.
2. **UI stack.** Confirm stack A (React + Redux Toolkit + Tailwind v4 + Radix/shadcn), which was
   recommended, or choose B (plain CSS) or C (vanilla JS).
3. **Derived events (phase 1 or phase 2).** Smart Intersection (jaywalking) and Loitering (loiter
   started/ended) have no event rows today, so the backend would have to derive them. Keep them
   in phase 2, or include them in phase 1?
4. **Smart Parking's fourth stat card.** Pick a KPI that does not repeat the third card
   ("Occupied spots"), for example average parking time, if the data supports it.
5. **Alerts window.** Is "last 1h" right, or should sparse-event apps use "today"?
6. **Corridor event types.** The dashboard defines variables for collision, stall, near-miss and
   congestion but displays only reappearance and wrong-way. Include the other four?
7. **Intersection geomap.** It has no component in the skill's library. Embed the Grafana panel
   temporarily, or approve a deviation to add a map component?
8. **Stack control from the UI.** Resolved by the launcher: whole-app start/stop is done by the
   launcher's host service (runs as the user, fixed allow-list of actions, no Docker socket in a
   container). The app UI only controls pipelines through the pipeline server's REST API and shows
   read-only status and logs. Confirm this split.
9. **Location of this package.** It is in `metro-ai-suite/unified-ui/`. Keep it, or move it
   (the skill suggests `<ui-dir>/../wireframes/` once the UI location is chosen)?

### To verify or complete (my follow-ups)

- Check each wireframe element against the skill's component library, layout patterns and design
  tokens, and list elements with no matching component.
- Draw the stream-grid rules (adaptive grid, paging above about 8 streams, device badge for
  CPU/GPU/NPU variants) in the wireframe. They are only described in this README today.
- Check whether Scenescape's own event output can supply intersection and loitering events.
- Corridor child nodes must expose metrics for the node selector and per-node strip (not
  verified); decide later whether a separate Nodes page is worth adding.
- Digital twin has no metrics-manager or Prometheus; needs an adapter or compose change.
- Review Node-RED flows for user-visible features and alert logic (not reviewed).
- Trusted Compute: validate on a real deployment that the UI backend can reach services through
  the DNS relay, that live CPU/iGPU/NPU metrics work with the isolated pipeline server, and that
  the backend itself can run there. The agent's own Trusted Compute overlays were not reviewed.
