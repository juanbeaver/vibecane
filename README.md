# VibeCane

**Haptic navigation cane for visually impaired users** — obstacles and drop-offs are sensed ultrasonically and translated into intuitive vibration patterns on the handle and a wearable bracelet.

*December 2024*

## Overview

Traditional white canes only report what they physically touch. VibeCane extends that reach: an array of ultrasonic sensors scans a **170° cone** in front of the user and monitors for **drop-offs below the cane tip** (curbs, stairs, holes). Detections are mapped to haptic motors so the user feels *where* a hazard is and *how close* it is, without any audio cues that would mask environmental sound.

## How it works

- **Sensing** — Multiple ultrasonic transducers arranged to cover a 170° forward cone, plus a downward-facing sensor watching the ground ahead of the tip for sudden depth changes.
- **Processing** — A Raspberry Pi Pico (RP2040) polls the sensor array, filters echoes, and classifies returns into obstacle zones (left / center / right) and drop-off events.
- **Feedback** — Detections drive vibration motors embedded in the cane handle and a wearable bracelet. Direction is encoded by *which* motor fires; proximity is encoded by pulse intensity and cadence. Drop-offs trigger a distinct, unmistakable pattern.

## Hardware

| Subsystem | Parts |
|---|---|
| MCU | Raspberry Pi Pico (RP2040) |
| Sensing | Ultrasonic ranging array (170° coverage) + downward drop-off sensor |
| Feedback | ERM haptic motors — handle grip + wearable bracelet |
| Power | Battery pack integrated in cane shaft |

## Repository status

Firmware sources, full bill of materials, wiring diagrams, and build photos are being cleaned up and will be added here.

## Repository layout

> Skeleton structure — files marked PLACEHOLDER/TODO are stubs awaiting the real content.

```
firmware/src, firmware/include   RP2040 firmware stubs (sensing, haptics)
hardware/                        wiring / pinout docs (placeholder)
cad/                             handle, mounts, bracelet enclosure (placeholder)
docs/                            design + test notes (placeholder)
photos/                          build photos (empty)
BOM.md                           bill of materials template
```

## Author

Juan Beaver — [jube.dev](https://jube.dev)
