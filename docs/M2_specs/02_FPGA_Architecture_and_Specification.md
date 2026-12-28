# FPGA Vision Accelerator — FPGA Architecture and Specification

**VPA-FPGA-001 | Revision 0.3 | 2026-12-28**

Defines the high-level FPGA architecture discussed so far. Detailed RTL, timing, memory capacities and interface definitions are not finalized.

## 1. Block architecture

```text
External interface / USB controller
                |
                v
        Input interface
                |
                v
       Input / frame buffer
                |
                v
       Control and scheduling <------ Model loading
            |          |                   |
            v          v                   v
      Traditional CV   Neural inference <- Model memory
            |          |
            +----+-----+
                 v
         Result interpretation
                 |
                 v
         Output interface
                 |
                 v
            External MCU
```

The CV and neural inference paths are dedicated hardware subsystems. The diagram is a logical partition, not a finalized RTL implementation. Preprocessing and memory may be shared between the paths.

## 2. Functional blocks

| Block | Function | Rationale |
|---|---|---|
| Input interface | Receive frame data and configuration from the communication subsystem | Separates communication from compute |
| Input / frame buffer | Hold image data for processing | Decouples incoming data from compute |
| Control and scheduling | Select and coordinate processing operations | Allows the accelerator to support different workloads |
| Traditional CV engine | Execute conventional image-processing operations | Useful for simple robotics tasks without neural models |
| Neural inference engine | Execute supported pretrained CNNs | Dedicated parallel arithmetic for inference |
| Model loader and memory | Receive and store converted model parameters/configuration | Allows supported model changes without rebuilding the bitstream |
| Working memory | Store intermediate data as required | Supports image processing and inference |
| Result interpretation | Produce meaningful features or classification results | Avoids sending unnecessary intermediate data back to the MCU |
| Output interface | Return interpreted results to the MCU | External MCU retains application control |

## 3. Traditional CV subsystem

Discussed starting operations:

- Grayscale conversion
- Thresholding
- Sobel edge detection
- Feature extraction, such as computing the centroid of a thresholded object

These are useful for simple high-contrast object, marker or line positioning. The exact operation set and pipeline configuration remain subject to team review.

## 4. Neural inference subsystem

- Initial workload: small, configurable CNN image classification.
- Pretrained models are converted externally and then uploaded.
- The intent is to support different compatible models on an unchanged FPGA bitstream.
- INT8 weights/activations with INT32 accumulation were discussed as the initial numerical direction, to reduce memory use and simplify FPGA arithmetic. Accuracy must be assessed before finalizing the numerical contract.
- The accelerator returns interpreted classification results; model training occurs externally.

Exact model layers, tensor dimensions, supported operators, model format, scheduling and accuracy limits have not been finalized.

## 5. FPGA and memory

| Item | Current direction |
|---|---|
| FPGA | Artix-7 XC7A100T discussed as a preferred candidate; exact device/package not selected |
| Memory | On-chip RAM first; double buffering was discussed to overlap receiving and processing |
| External RAM | Not a confirmed requirement |
| Control processor | Optional; the need for processor-based control versus RTL control remains subject to review |
| Processing architecture | Separate CV and neural inference blocks |

The FPGA must be selected based on the actual compute, memory and I/O requirements, not simply on the historical board design.

## 6. Open decisions

FPGA part/package, clock frequencies, compute parallelism, buffer sizes, external memory need, control implementation, detailed model format, bus/register definitions and RTL implementation methodology.

No numerical clock, resource, memory or latency limits are assigned until discussed and justified.
