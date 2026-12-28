# FPGA Vision Accelerator — System Design Specification

**VPA-SYS-001 | Revision 0.3 | 2026-12-28**

This document records the project scope and requirements discussed so far. It is not a detailed implementation specification. Unresolved decisions require team discussion before they become requirements.

## 1. Problem statement

Hobbyist-grade microcontrollers used in student robotics, including ESP32 and Arduino-family boards, have limited computational resources for computer vision. The aim is to build a reusable FPGA-based accelerator so these platforms can offload vision computation without replacing the MCU in each prototype.

The accelerator is a shared bench-top prototyping device, not necessarily a permanent part of every robot.

## 2. System architecture

```text
Camera
  |
Camera-equipped MCU
  |  Image data
  v
FPGA vision accelerator
  |  Vision processing and result interpretation
  v
External MCU
  |  Application-specific action
```

The same MCU can send images and receive results. The accelerator performs the vision computation and interpretation; the application MCU determines and executes actions.

## 3. Discussed requirements

| Requirement | Specification |
|---|---|
| Intended users | Hobbyists, robotics teams and university clubs, including ES@P |
| Input | Images from a camera-equipped MCU |
| Output | Interpreted vision results for the external MCU |
| Workloads | Traditional computer vision and neural inference |
| Model support | Load different supported pretrained models without changing the FPGA bitstream |
| Model preparation | Convert pretrained models externally before uploading |
| Connectivity | Easy integration with common hobbyist MCUs; USB is the working interface direction |
| Hardware | Custom PCB with the FPGA soldered directly to the board; development-board validation first |
| Environment | Shared bench-top instrument; no fixed enclosure or board dimensions |
| Cost | Final component BOM target of $500; up to $1,000 if necessary. PCB fabrication and assembly tracked separately. |

## 4. Performance targets

| Profile | Target | Status |
|---|---|---|
| High-speed | 320 × 240 RGB565 at 30 FPS | Confirmed target |
| High-speed stretch | 320 × 240 RGB565 at 50 FPS | Confirmed stretch goal |
| Compatibility | ESP32-S3 at a lower data rate | Confirmed direction; exact profile not finalized |

RGB565 uses 16 bits per pixel. The high-speed targets require 36.864 Mbit/s and 61.44 Mbit/s of raw image payload respectively, before communication overhead. The ESP32-S3's native full-speed USB is 12 Mbit/s nominal, so a separate high-speed MCU profile is necessary.

Source: [Espressif USB-OTG transfer rates](https://docs.espressif.com/projects/esp-iot-solution/en/latest/usb/usb_overview/usb_otg.html).

## 5. Initial workloads

- **Traditional CV:** Simple image processing with an interpreted result useful for robotics. Grayscale conversion, thresholding, edge detection and feature extraction (e.g., centroid) are the discussed starting direction.
- **Neural inference:** Small configurable CNN image classification. The first demonstration is a controlled four-class visual-state/object classification task using held-out data. The ability to load different supported models is central to the project.

## 6. Success criteria

- Receive camera images from the selected MCU platforms and return correct interpreted results.
- Demonstrate both traditional CV and neural inference.
- Demonstrate multiple supported pretrained models using the same FPGA bitstream.
- Measure performance against MCU-only processing and evaluate the high-speed and compatibility targets.
- Demonstrate the final custom PCB within the agreed component budget.

## 7. Open decisions

Exact MCU/camera boards, compatibility-mode resolution and FPS, USB implementation, detailed CV/model limits, dataset, latency and accuracy requirements, and speedup acceptance thresholds are not finalized. Discuss these before adding specific requirements.

See documents 02 and 03 for the hardware architecture and 04 for the decision rationale.
