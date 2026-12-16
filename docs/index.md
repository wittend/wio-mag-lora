# wio-mag-lora

!!! warning "Status: dormant (2026-11-27)"
    This repo holds the earlier exploration of the **Seeed Wio-S3
    integrated module** form factor for the mag-lora field node. The
    active project moved to the XIAO ESP32-S3 + Wio-SX1262 kit as
    [xiao-mag-lora](https://github.com/wittend/xiao-mag-lora); the
    production-form-factor ideas here are scheduled as phase 2 of the
    umbrella PCB plan. Kept as a documentation archive.

## Contents

| Page | What it covers |
|---|---|
| [Software requirements](software_requirements.md) | The firmware/host software requirements as written for this form factor (radio config, 26 B frame, GNSS clock discipline) |
| `requirements/` (repo root) | Original client requirements (source of truth for intent; not revised) |
| `assets/` (repo root) | Datasheets and reference material for the Wio-S3 module |
| `kicad/` (repo root) | Early KiCad scaffolding (not carried forward) |

## Relationship to the other repos

- **xiao-mag-lora** — superseded this repo for the PoC; shares the frame
  spec and requirements lineage.
- **host-mag-usb** — the host receiver side (phase 3).
- Umbrella **mag-lora** — cross-cutting requirements and the PCB plan.
