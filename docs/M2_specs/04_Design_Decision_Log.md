# FPGA Vision Accelerator — Design Decision Log

**VPA-DD-001 | Revision 0.3 | 2026-12-28**

Records decisions and architecture directions discussed with the team. Confirmed requirements are distinguished from working directions that still need review. Only new decisions agreed in team discussion should be added.

## 1. Confirmed project decisions

| ID | Decision | Justification |
|---|---|---|
| DD-001 | Build a shared FPGA vision accelerator for hobbyist MCUs. | Avoid requiring every prototype to use a more capable MCU; enable reusable robotics experimentation. |
| DD-002 | Support traditional CV and neural inference. | Both conventional image processing and learned visual recognition are useful to robotics teams. |
| DD-003 | Camera image originates at an MCU. | Preserve integration with existing camera-equipped microcontroller platforms. |
| DD-004 | Accelerator performs computation and interpretation; external MCU executes actions. | Offload vision processing while retaining application-specific control on the MCU. |
| DD-005 | USB is the initial connection direction. | Common hobbyist boards use USB; actual native USB capabilities still require checking. |
| DD-006 | High-speed target: 320 × 240 RGB565 at 30 FPS; 50 FPS stretch. | Provides a concrete vision throughput target; stretch performance is not a first-release requirement. |
| DD-007 | Provide a lower-rate ESP32-S3 compatibility mode and a high-speed MCU mode. | Full-speed USB cannot carry the high-speed raw image target. Preserve compatibility without making FS performance a high-speed requirement. |
| DD-008 | Dedicated neural inference subsystem with externally converted pretrained models; support model replacement without recompiling FPGA bitstream. | Makes the accelerator useful across different experiments without embedding an entire model-conversion framework in hardware. |
| DD-009 | Begin with small CNN classification and a controlled four-class demonstration using held-out data. | Manageable initial neural workload that yields actionable results and permits meaningful evaluation. |
| DD-010 | Final custom soldered-FPGA PCB, with development-board validation first. | Full PCB design is part of the engineering objective; validate before committing to fabrication. |
| DD-011 | Final component BOM target $500, ceiling $1,000 if necessary; manufacturing and assembly separate. | Maintain affordability while keeping the component budget feasible. |
| DD-012 | Shared bench-top instrument; no fixed enclosure or dimensions. | Intended for flexible development and experimentation. |

## 2. Discussed working directions (not finalized hardware specifications)

| ID | Direction | Justification / remaining decision |
|---|---|---|
| DD-013 | Grayscale, thresholding, Sobel and feature extraction for initial CV. | Simple, reusable operations useful for line and marker positioning. Confirm exact CV operation set. |
| DD-014 | USB accelerator device with high-speed and full-speed support; MCU or PC host. | Allows bidirectional image/result communication. Confirm host boards, USB controller and interface. |
| DD-015 | INT8 weights/activations and INT32 accumulation. | Lower memory use and simpler integer hardware; verify model accuracy before freezing. |
| DD-016 | Artix-7 XC7A100T as an FPGA candidate. | Existing design familiarity and plausible resources. Determine actual sizing, package and cost before selection. |
| DD-017 | On-chip memory first, with double buffering considered. | Can reduce board complexity and overlap data intake with processing. Actual memory capacity and external RAM need remain open. |

## 3. Open decisions for future discussion

- Exact CV pipeline, supported neural model family and dataset
- Model accuracy, latency and speedup acceptance criteria
- Exact compatibility-mode image format, resolution and FPS
- Host MCU/camera boards and USB communication implementation
- FPGA part, control architecture, clocks, compute and memory sizing
- PCB components, power architecture, dimensions, stackup and manufacturing constraints

Historical Hailo-8, PCIe and DDR3 architecture is not automatically carried forward. Do not turn unapproved implementation proposals into requirements. Once decisions are agreed, add the rationale here and update the relevant specification documents.
