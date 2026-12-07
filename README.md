# DTSIM

**Digital Transcription Software Intelligence Module** — part of [Site Security OPS](https://site-security-ops.sitesecurityops.workers.dev/)

Site Security OPS gets a new digital face: DTSIM v5.0, a concept body with a rebuilt interface and an investigation pipeline behind it, built for real AMS and VMS systems.

DTSIM is a forensic software overlay for sites that already run separate video and access-control systems. It connects to the Video Management System (VMS) and Access Management System (AMS) a site already operates, merges camera footage with access events, and builds a single chronological forensic picture. Operators build a sealed **Investigation Pack** with SHA-256 fingerprints. It is designed to run on local compute with a zero-footprint, volatile-memory execution model (a design goal, see Status).

> **Honest labels.** Everything shown below runs on **simulated data** and is labelled that way on screen. The hardware (the DIT) is a **concept**, not a product. Connectors have been tested only against pretend servers written from the vendors' public documents; no real site has been connected yet. DTSIM makes no chain-of-custody claim.

[▶ Watch the v5.0 walkthrough (1 min 48 s)](https://www.linkedin.com/posts/uxinopsintel_securityoperations-physicalsecurity-accesscontrol-activity-7535479292080828416-NUSS)

---

## Stage 2 · DTSIM v5.0 (current)

### The concept body: the DIT (hardware, not built)

[▶ Open the interactive 3D simulation of the DIT](https://jv7t9.github.io/DTSIM/dit-simulation.html) (opens in your browser; drag to turn it, scan the thumbprint to unlock the dial)

| | |
|---|---|
| ![Title](assets/v5/01-title.png) | ![Biometric lock](assets/v5/02-biometric-lock.png) |
| **0:05** DTSIM v5.0 | **0:07** Biometric lock: thumbprint matched |
| ![Scanner](assets/v5/03-scanner-unlock.png) | ![Twist open](assets/v5/04-xray-twist-open.png) |
| **0:11** Scanner unlock | **0:16** X-ray view: twist-open USB-C head |
| ![Closed shell](assets/v5/05-shell-closed.png) | |
| **0:27** Closed shell: the DIT (Digital Investigation Tool) | |

**The DIT (Digital Investigation Tool).** The body concept for DTSIM v5.0 is a 1 TB flash drive: a 50 × 20 × 10 mm dark metallic teal USB-C drive with a rear twist dial, a three-stage telescoping shaft, a sliding roof panel with a hinged lid, a bottom thumbprint reader with an internal locking pin, and an internal micro-LiPo cell with 5 V pogo contacts. It exists as a 3D simulation (with an X-ray view) only. **It has not been built or tested.** Size and capacity are design targets, not specifications.

| Stage | What the concept does |
|---|---|
| **1 · Closed and locked (0°)** | Dial at 0° with the locking pin engaged. The USB-C connector is retracted inside the housing and the lid is closed. |
| **2 · Mid-rotation (90°)** | After a thumbprint scan the dial turns, the sled moves forward and the roof panel and lid open. The second telescoping stage extends. |
| **3 · Fully deployed (180°)** | All three shaft stages are extended. Only the metal USB-C head projects outside the shell; the PCB and collar stay inside. Returning to 0° re-engages the lock. |

Design ideas in the concept:
- **Thumbprint before movement:** a scan swipe on the bottom reader retracts the locking pin before the dial can turn.
- **Compact reach:** three stepped shaft stages give a short closed body and full extension to the sled.
- **Controlled USB-C exposure:** sled travel stops so only the plug head leaves the shell.
- **Power for the lock:** a micro-LiPo cell and 5 V pogo contacts run the scanner and pin while the plug is stowed.

### The investigation workflow (working, simulated data)

| | |
|---|---|
| ![Activation](assets/v5/06-activation.png) | ![Workspace](assets/v5/07-workspace.png) |
| **0:40** Sign in with your OP-ID (activation on first use) | **0:46** Home, Events, Cameras, Forensics, Logs, Options and the Intel Prompter |
| ![Camera grid](assets/v5/08-camera-grid.png) | ![Extract clip](assets/v5/09-extract-clip.png) |
| **0:53** Camera grid, synchronised playback | **1:08** Extract a clip and snapshots, add to the case timeline |
| ![Investigation Pack](assets/v5/10-investigation-pack.png) | ![Snapshot](assets/v5/11-snapshot-fingerprint.png) |
| **1:25** A three-part pack: report, clip and three snapshots | **1:38** Inspect each file against its SHA-256 fingerprint |

### What works today

- One pack = one camera + one time window: 1 clip, 3 snapshots, a report and a manifest, frozen and fingerprinted.
- Time check on every pack: **TIME VERIFIED** or **TIME NOT VERIFIED**, stated plainly.
- Intel Prompter: a plain rules reader (not AI). Asks for a camera, place and time; answers "did D21 open last night?" from stored events.
- Manager and OPS-Specialist roles; an operator's work is private to their login.
- Connectors for **Gallagher** (doors) and **Dahua** (cameras) written to the vendors' public documentation. Milestone XProtect is in progress; Inner Range Integriti is waiting for documentation.
- Import of events by hand or on a timer, with devices placed from the company's own site plan.

### Not yet

Real-site trials, live alarm feeds, footage queries on Milestone, the Windows installer, and the DIT hardware (concept only).

---

## Core Capabilities

* Plain-language event questions through the Intel Prompter (a rules-based reader, not AI)
* Correlation of access logs and camera feeds into one timeline
* Forensic timeline generation and Investigation Packs
* Forensic Detail Mode and Privacy-First Log Masking (blueprint design)
* Zero-residual, volatile-memory execution model (design goal; v5.0 keeps its own database and packs in its folder)
* Hardware-bound deployment (the DIT concept), or online connection by subscription
* Privacy-aligned design, with the NZ Privacy Act (IPP3A) as the target baseline

## Status

DTSIM is in the prototype phase. The v5.0 build runs the full investigation workflow on simulated data, including the Intel Prompter, Camera Module, Case Forensic Timeline and Investigation Packs. Live integration with real VMS and AMS systems is in progress: connectors are written and tested against pretend servers, and none has yet been trialled on a real site.

Compliance and security properties described in the blueprint are design targets. They are not certifications, and independent testing and audit are still to come.

## Roadmap

* VMS/AMS ingestion bridge (live integration): Gallagher and Dahua written, Milestone XProtect in progress, Inner Range Integriti waiting for documentation
* Expanded forensic automation
* Hardware-bound deployment package (the DIT)
* Multi-module intelligence orchestration
* DTSIM Pulse — a reporting lens that shows a site's busiest and quietest timeframes and where department activity collides, unlocked with a DTSIM purchase

---

## Stage 1 · The Technical Blueprint

Open [`index.html`](index.html). The original design document: what DTSIM should be, before any build. It is kept as written, with a note at the top marking it as an earlier stage.

**What changed since the blueprint**

| The blueprint says | v5.0 today |
|---|---|
| Local vision-language models, AI inference in memory | No AI. The Intel Prompter is a plain rules reader, and nothing looks inside footage. |
| External NVMe SSD, 40 Gbps tether and a rugged aluminium enclosure | The body concept is the DIT, a flash drive. 3D simulation only, not built. |
| Hardware interrupt that locks or wipes partitions on extraction | Not built. |
| Zero footprint on the host `C:\` drive | v5.0 runs from its own folder and keeps its database and packs there. The Windows shell and installer are not built. |
| Investigation Pack "to email or print" | Print only (a ZIP saved to the device). Email was removed on purpose. |
| Six modules, including Diagnostics | Home, Events, Cameras, Forensics, Prompter, Logs and Options. |
| Live data over RTSP and SQL/API drivers | Connectors use each vendor's REST API, tested only against pretend servers so far. |

<!-- Stage 2 earlier build (v4.0): add a paragraph and screenshots here if it is to be shown, and renumber the stages. -->

---

## What this repository contains

* `index.html` — the DTSIM Technical Blueprint
   * Architectural overview
   * Operator workflow and module breakdown
   * Forensic workflow design
   * Compliance and security considerations
   * Place within Site Security OPS (OPS-Access)
* `dit-simulation.html` — interactive 3D simulation of the DIT concept (not built)
* `assets/v5/` — stills from the DTSIM v5.0 walkthrough video

The v5.0 source code is private. Nothing here contains customer data, site layouts, credentials or real footage.

## Purpose of this repository

This showcase serves as:

* a technical reference
* a portfolio artifact
* a copyright placeholder
* a foundation for future development
* an investor-facing architectural overview

## Licence

See [`LICENSE`](LICENSE).
