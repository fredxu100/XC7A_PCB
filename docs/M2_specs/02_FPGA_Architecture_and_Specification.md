# FPGA Vision Accelerator — FPGA Architecture and Specification
**VPA-FPGA-001 · Revision 0.2 · 2026-12-28 · DESIGN REVIEW DRAFT**

Parent: VPA-SYS-001. Companion: VPA-PCB-001 and VPA-DD-001. Existing neural specification S4 remains source for reference topology. C/E/P/O status definitions are in document 01. Architecture details below are P unless explicitly C/E; no exact FPGA part, HDL/tool, frequency, memory component or IP is yet approved. Delegated architecture selections are marked E.

## 1. Logical partition and responsibilities

```text
Transport adapter (USB PHY/controller or bridge, role TBD)
       |
       v
 RX/CDC FIFO --> packet parser/length-CRC checker --> job manager/control
       |                         |                         |
       |                         |                         +--> model loader/validator
       v                         |                              --> model bank
 Frame store or streaming ingress <------------------------- configuration
       |
       +--> traditional CV engine --> feature reducer -----------+
       |                                                        |
       +--> preprocess / resize --> NN engine --> classifier ----+--> result formatter
                                   |          |                        |
                               weight RAM  activation A/B             v
                                                                  TX/CDC FIFO
```

C: dedicated NN hardware subsystem and conventional CV path. They may share storage and a scheduler; dedicated does not imply separate physical FPGA regions or simultaneous execution. E: small configurable CNN classifier, externally converted pretrained models. Selected v1 scheduling architecture: one active engine job at a time with two raw-frame slots, allowing receive and compute overlap. Strict in-order completion; accept new frames only with slot credit. Separate CV and NN engines may share a scheduler/buffer access; no simultaneous CV and NN frame computation required. External USB device controller MCU (or bridge) handles USB and bounded DMA/FIFO data movement; FPGA RTL FSM handles model execution, result interpretation and scheduling. No additional soft processor in FPGA unless later justified by control complexity (D-019). Exact controller and bus conditional on link benchmark.

| Block | Function | Inputs/outputs | Design obligation and reason |
|---|---|---|---|
| Transport adapter | USB- or board-interface-specific byte stream, status and reset | RX/TX stream, link up/down | Keep transport independent to avoid coupling algorithms to controller selection. |
| Ingress parser | Decode bounded header, validate length/version/CRC and profile | Bytes → validated frame/control transaction | Never present unvalidated payload as accepted job. |
| Job manager | Frame acceptance, scheduler, generation IDs, counters and errors | Validated commands + jobs → engine starts/results | Atomic ownership; one explicit terminal status per accepted frame. |
| Frame/line memory | Raw buffer or line buffers; frame validity | Byte/pixel streams, address/read status | Bounds checks before address arithmetic; memory sizing depends on profile. |
| CV engine | Color conversion, threshold / Sobel, reduction | Raw/raster pixels → count/centroid | Dedicated reusable streaming datapath candidate. |
| Preprocess | Deterministic resize and format conversion | Camera frame → model tensor | Tensor layout/size must match package. |
| NN engine | Descriptor-sequenced convolution/activation/pooling/dense | Tensor + model → signed logits | Reuse one MAC array across layers for multiple topologies. |
| Model loader | Bounds, compatibility, integrity, atomic activation | Package → active generation | Don't execute malformed or partial models. |
| Result formatter | Defined result type and status, frame ID/gen | CV features or NN class → byte stream | No ambiguous stale/malformed results. |

## 2. Proposed hardware transaction contract

Internal generic stream: data[N-1:0], valid, ready, last, byte-enable when N > 8. Token transfers only on rising edge with valid && ready. Producer retains all signal values while stalled; producer may not require ready before asserting valid. Each frame metadata is latched at start; size expected exactly. End-of-frame must agree with declared count; reset drops incomplete transfer. For a distinct clock use async FIFO, not direct multibit synchronization. Ready may deassert at any permitted point; no combinational ready/valid loops.

Candidate per-slot states: FREE → RECEIVE/VALIDATE → READY → EXECUTE → RESULT_PENDING → FREE; ERROR enters explicit report or session invalidation. A separate global session manager controls reset/idle/model update; at most two owned slots and one EXECUTE slot. Host may submit only advertised credits (including outstanding reservations). Transport/parser consumes frame into reserved free slot, computes CRC, and only marks READY after validity. Model loading allowed in IDLE or dedicated quiescent mode. Commit only with no in-flight jobs and after validation; active model remains valid after failed load. Selected two 16 KiB model banks, active and staging; failed load leaves active bank unchanged. Commit generation and bank pointer atomically while quiescent. Queue capacity and timeout bounds shall be fixed once buffering and link are selected.

| ID | Status | Requirement and acceptance |
|---|---|---|
| FPGA-01 | C/P | Implement CV and NN as logically distinct blocks; inspect hierarchy/netlist and execute both golden workloads. |
| FPGA-02 | P | Preserve ready/valid protocol; randomized stall assertions, no dropped/duplicated tokens. |
| FPGA-03 | P | Invalid frame/packet cannot launch compute with invalid data; corrupt header, CRC, dimensions, truncated data and oversized length tests. |
| FPGA-04 | E/P | Run model A and B using same bitstream; compare exact integer outputs and model IDs; no unsupported operators. |
| FPGA-05 | P | Validate generation/ownership and emit exactly one attributable completion/error per accepted job (except session reset). Test switch/reset/timeout and mixed traffic. |
| FPGA-06 | P | Numeric operations shall match versioned golden model, including borders, ties, saturation, signed extremes. |
| FPGA-07 | P | Report all clocks, complete constraints, setup/hold slack >=0 at declared corners and zero unexplained unconstrained endpoints; CDC review with justified exceptions. |
| FPGA-08 | P | No addresses outside allocated buffers or descriptors; prove via assertions and randomized malformed inputs. |
| FPGA-09 | P | Expose counters: accepted frames, successful results, rejects/errors, FIFO high-water, active model ID, compute cycles; compare with host log and rollover behavior. |
| FPGA-10 | P | Build source/constraints/tool version pinned; bitstream hash and synthesis/route report archived for both demo models. |

## 3. Candidate traditional CV numerical specification (D-015)

Operation subset selected under delegated authority (D-015), subject to validation. Raster coordinate origin top-left (x right, y down). Inputs unsigned grayscale8 or negotiated RGB565. Proposed RGB565 expansion: R8=(R5<<3)|(R5>>2), G8=(G6<<2)|(G6>>4), B8=(B5<<3)|(B5>>2). Compute grayscale floor((77R+150G+29B+128)/256), range 0..255; coefficients sum to 256 and approximate conventional luminance weights. Intermediate >=16 unsigned bits (maximum 65408). Threshold mask = 1 for gray >= T, else 0, T in [0,255].

Sobel kernel Gx=[[-1,0,1],[-2,0,2],[-1,0,1]], Gy=[[-1,-2,-1],[0,0,0],[1,2,1]]; signed gradients in [-1020,1020] (>=11 signed bits); candidate magnitude = min(255,|Gx|+|Gy|), with at least 11 unsigned bits for sum. Border outputs explicitly zero (not zero-padded convolution). Edge mask compares magnitude >= threshold only for interior; borders always mask=0 in edge mode, preventing a zero threshold from including borders. Threshold path does not use the Sobel border exclusion. Two line buffers plus window registers suffice for a row-major 3×3 convolution (2W bytes for grayscale8; storage/padding overhead separate).

Feature reduction for binary mask b(x,y): N=Σb; Sx=Σxb; Sy=Σyb; if N>0, centroid (floor(Sx/N),floor(Sy/N)); if N=0 return NO_FEATURE and zero coordinates, not a valid centroid. Bounds: Nmax=WH; Sx_max=H·W(W−1)/2; Sy_max=W·H(H−1)/2. At 320×240, Nmax=76,800 (17 bits); Sx_max=12,249,600 (24 bits), Sy_max=9,177,600 (24 bits). Use >=32-bit unsigned accumulators in this profile; validate higher resolutions if supported. Candidate output kind CV_FEATURE: count u32, centroid x/y u16, valid feature bit; coordinates must lie within frame. No implicit image output.

Verification: all black/white, threshold exactly T, ramp, vertical/horizontal edge, isolated pixel, borders, zero feature, maximum accumulation, backpressure. Golden reference must use identical integer operations, not an unspecified OpenCV default.

## 4. Neural compute contract — bounded candidate ABI

S4 sizing baseline, NOT a trained model or performance result. Proposed fixed input 64×64×3, HWC contiguous layout; sequential graph only; Conv2D 3×3, stride 2, padding 1, optional fused ReLU as defined below; GAP; Dense; argmax. No arbitrary graph, branching, training, detection or segmentation. Approve exact layer limits after reference model selection. Selected initial bounded ABI: exactly the A/B two- or three-convolution layer shapes followed by GAP and Dense, output channels 8/16/32 as in A/B, 4 classes, no dilation/groups, batch=1. Expansion requires ABI revision and resource check.

| Layer | Model A output | Weights (no bias) | MACs |
|---|---|---:|---:|
| Conv1+ReLU | 32×32×8 | 216 | 221184 |
| Conv2+ReLU | 16×16×16 | 1152 | 294912 |
| Conv3+ReLU | 8×8×32 | 4608 | 294912 |
| GAP | 32 | 0 | — |
| Dense | 4 | 128 | 128 |
| Total A | | 6104 | 811136 |
| Total B (remove conv3; GAP16, dense4) | | 1432 | 516160 |

Counts are nominal convolution MACs including padded positions; excluding non-MAC resize, pooling, requantization, memory and scheduling overhead. Model B requires separately trained parameters and converter; different graph structure demonstrates flexibility.

**E arithmetic contract (delegated initial design; accuracy/feasibility gate D-020):** symmetric signed INT8 activations/weights [-127,127] (reject -128 in parameters), zero-point 0, INT32 bias in accumulator units. RGB8 model input normalized as q=floor((p×254+127)/255)−127 (0→−127, 255→127); training converter must match this precise preprocessing. Resize candidate nearest-neighbor: input source (floor(x×W/64),floor(y×H/64)); no letterbox/crop; distortion implications must be accepted for dataset. Padded tensor values zero. MAC accumulator sums q_a*q_w + bias, with no intermediate truncation; for K products enforce |bias|+K×127² ≤ INT32_MAX before model acceptance. Worst K=3×3×16=144 in A; this bound also applies to any expanded model with its actual K. Dense similarly uses its input channel count.

Requantize candidate per-output-channel multiplier m ≥0 signed-31-bit integer and shift s in [0,62]; compute signed 64-bit z=acc*m (safe for stated operand widths), round-to-nearest ties away from zero: sign(z)×floor((|z|+2^(s−1))/2^s) when s>0, else z. Use widened intermediate if needed and saturate to [-127,127]. Fused ReLU clamps negative quantized output to 0. GAP mean for each channel, integer division rounding nearest ties away from zero, accumulator width derived from tensor size and range. Final Dense uses a single common output logit scale (for argmax comparability), candidate signed quantized INT8 logits; ties choose lowest class index; score is raw logit, not calibrated confidence. Converter must reject scale incompatibility or unsupported overflow behavior. Final integer contract and trained-model accuracy must be approved together.

Proposed fully bounded model ABI v1 (P wire layout; freeze jointly with 01 after converter prototype). Maximum package 16,384 bytes; two model banks each 16 KiB. Little-endian no struct padding. 32-byte header: ASCII VPM1 @0, u16 ABI=1 @4, u16 layer_count (4 for B, 5 for A) @6, u32 total_len @8, u32 nonzero model_id @12, u16 input_H=64 @16, u16 W=64 @18, u16 C=3 @20, u16 preprocessing_id=1 @22, u32 body_CRC32 @24 over bytes from offset 32, u32 header_CRC32 @28 over first 28 bytes. Same CRC variant as 01.

Each layer descriptor exactly 32 bytes immediately after header, in execution order: u8 op (1 Conv+ReLU, 2 GAP, 3 Dense) @0; u8 kernel @1; u8 stride @2; u8 pad @3; u16 in_H/W/C @4/6/8; u16 out_H/W/C @10/12/14; u32 weight_offset @16; u32 bias_offset @20; u32 scale_offset @24; u32 reserved=0 @28. Conv kernel=3,stride=2,pad=1. GAP and Dense kernel/stride/pad fields=0; GAP outputs 1×1×C; Dense 1×1×4. For GAP all offsets=0. Other offsets absolute package byte positions ≥32+32×layer_count, 4-byte aligned; lengths inferred from checked tensor shapes: Conv weights O×3×3×I, Dense O×I signed int8 (reject −128); biases O×4 signed int32; scales O×8 entries (u32 multiplier, u8 shift, 3 zero bytes). Weight layout O,H,W,I or O,I. No overlaps between any ranges; all uncovered padding bytes zero. Header/body lengths exactly match transmitted packet; reject trailing bytes outside total_len. Loader validates exact allowed A/B shapes and layer order (different graph proposals require ABI revision), every parameter range, bounds and numeric limits in widened arithmetic; internal ping-pong assignment derived from descriptor order, not supplied addresses. Count exactly one active model bank after commit. No pointers may access physical I/O or memory outside allocated region.

Model IDs supplied by converter from a unique project manifest, not security credentials or evidence of training. Per-model manifest contains class mapping fixed for this demonstration, source model hash, training data split, converter revision, quantization method and logit scale; active model ID and generation plus bitstream hash recorded in test report.

Verification: converter negative tests for unsupported graph, dimensions, bounds, arithmetic and package corruption; run both models on unchanged bitstream; bit-exact intermediate tensors at each layer in simulation, exact final class/quantized logits on board; report float model vs converted accuracy on selected held-out data. Accuracy-loss criterion: proposed ≤2 percentage-point reduction in macro-average recall versus corresponding floating reference; both deployed models proposed ≥90% macro-average recall; owner review after first training. No measured accuracy claimed.

### 4.1 Reference demo and dataset

Four classes: 0 circle, 1 square, 2 triangle, 3 no marker/background. Use high-contrast printed markers and variation in scale, position and rotation with actual camera frames; avoid multiple markers in the defined task. No-marker class includes ordinary bench backgrounds without the three markers. Collect separate recording sessions under indoor lighting with different backgrounds/marker instances as practical; assign entire sessions to train, validation or test before training. No adjacent frames from one session across splits. Proposed held-out test minimum 100 frames per class from at least two held-out sessions, balanced per class; record exact sample IDs and counts, never tune on held-out set. Use model A and B trained independently on same training split, converter uses only training/validation data for quantization calibration. Freeze data, seeds, code, trained hashes, preprocessor, and converter. Report 4×4 confusion matrix, class recall, macro-average recall (mean of four recalls), and float/INT8 score delta for each model, plus hardware bit-exact outputs on the same vectors. This controlled marker demo demonstrates portability and useful visual-state classification without claiming general object recognition, pose robustness or safety-critical accuracy.

## 5. Quantitative sizing and architecture trade-offs

A valid part decision requires resource, memory ports, timing, I/O, power, tool/IP and price evidence, not a logic-cell marketing count.

### 5.1 Compute

For N parallel active MAC lanes, effective utilization u and compute clock f: effective MAC/s = N×f×u. Nominal required A @30 FPS = 24.33408 MMAC/s; @50 FPS = 40.5568 MMAC/s. Candidate illustrative clock 50 MHz, 4 lanes, u=25% gives 50 MMAC/s and MAC-only time ~16.22 ms/frame A. This is an assumption, not Fmax or measured latency. Other stages, activation traffic, stalls, transfers and required margins consume the remainder. At 30 FPS budget 33.33 ms/frame if strictly sequential, at 50 FPS 20 ms/frame. A single lane at 50 MHz with perfect utilization would nominally produce ~61.6 A infer/s; perfection cannot be assumed. Select N and f only after simulation/synthesis and port/throughput analysis. An 8×8 systolic array from older projects is not inherited; small convolutions may not keep it occupied.

CV: 320×240×50=3.84 MPixel/s active. A 1-pixel/clock CV pipeline at 50 MHz has nominal 50 MPixel/s before stalls; throughput margin does not solve a slow MCU link.

### 5.2 Memory sizing, bytes before vendor RAM granularity/ECC/ports

| Allocation example | Capacity lower bound | Rationale |
|---|---:|---|
| One raw 160×120 RGB565 frame | 38,400 | FS sizing profile |
| One raw 320×240 RGB565 frame | 153,600 | HS sizing profile |
| Two raw HS frames | 307,200 | Selected ping-pong overlapping policy; credit-based ownership |
| One model input A RGB tensor | 12,288 | 64×64×3 INT8 |
| Two activation banks (each worst raw/input tensor capacity) | 24,576 | Includes input bank; conservative ping-pong |
| A weights | 6,104 | No biases/scales/metadata |
| A biases | 60×4=240 | 8+16+32+4 channels |
| A multipliers + shifts | 60×(4+1)=300 | Example byte-packed format; actual alignment overhead |
| Sobel line minimum for W=320 | 640 | Two gray rows; extra window/status regs |
| Packet/CDC FIFOs, result and profile metadata | O | Derive from burst, stall, transport interface and clock crossings |

Example single HS raw + activation banks + one A parameter set + Sobel lines = 185,460 bytes before metadata/FIFOs/mapping, two raw buffers = 339,060 bytes; not a final BRAM count. Input can be streamed or resized directly to tensor if validation/failure behavior and access patterns permit; full-frame buffering simplifies integrity and arbitrary raster reads but costs RAM. Selected active/staging 16 KiB model slots replace the one-A-param estimate, and provision two 4 KiB link FIFO sizing candidates. Updated logical allocation: 307,200 raw slots + 24,576 tensors + 32,768 model slots + 640 Sobel rows + 8,192 FIFOs = 373,376 bytes before metadata, alignment, RAM mapping and other logic; A100T ideal block-RAM use ~60.0%, not actual routed utilization. FIFO depth needs measured burst/backpressure analysis; 4 KiB is an initial sizing assumption. On-chip RAM first is selected design direction (E); external DDR only if complete memory mapping, port bandwidth, timing or future model expansion warrants it. No external DDR requirement inherited. Memory bandwidth analysis must count actual activation/weight reuse and per-cycle read/write ports, not capacity alone. Example naive 4-lane INT8 MAC needs 8 B/cycle for two independent operands, 400 MB/s at 50 MHz before reuse; banking/caching can reduce physical traffic.

### 5.3 Device and control selection gates

- Build technology-neutral reference RTL or selected HLS prototype after tool approval; compare candidate FPGA parts with real synthesis of CV, MAC engine, buffers and USB interconnect.
- Candidate decision scorecard: available LUT/FF, DSP primitive compatibility, true dual-port memory/banking, package/bank pin capacity, supported USB-controller interface and optional DDR controller/IP, timing, power, actual distributor/assembly quote, tool licensing, lab familiarity. Require a documented resource reserve after complete routed design; proposed >=20% headroom per scarce resource is a design goal, not an approved requirement.
- RTL FSM scheduler selected for bounded descriptors; separate USB-controller MCU/bridge handles transport, not image computation. Consider internal soft CPU only if measured control complexity warrants it. No FPGA vendor/device/HDL/frequency chosen.
- Clock/reset contract: use only intended clock sources and vendor clocking primitives; derive generated constraints explicitly. Each independent source gets reset synchronization; release only after stable clocks, required rails and relevant memory calibration. Async FIFOs or proper handshake for multibit CDC, synchronizers for single-bit controls, no direct unsynchronized pulses. Hardware reset clears validity, queue ownership, active model and session; logical link/session reset clears job ownership but retains validated model while board remains powered. Data need not be zeroized if inaccessible until reinitialized.

## 6. Verification and exit evidence

| Test | Scope | Pass evidence |
|---|---|---|
| F-V01 | CV math, corners and reducer | exact golden per-vector and directed boundary tests |
| F-V02 | NN layers and model A/B | exact converted tensor/logit vectors, same bitstream hash |
| F-V03 | Transport, backpressure and malformed inputs | assertions and scoreboard; no out-of-bounds/invalid launches |
| F-V04 | Reset/model-switch/concurrency | no stale valid output; IDs match; atomic configuration |
| F-V05 | Synthesis, placement, constraints and CDC | utilization, clock list, timing WNS/WHS, XDC or equivalent, reviewed CDC/DRC |
| F-V06 | Link/engine integrated throughput | timestamps, accepted/completed/error counters, both profiles as approved |
| F-V07 | Resource/power closure | actual consumption and budgets traceable to PCB rail/thermal plan |

Implementation release requires resolved device/tool/IP, exact profile, packet schema, numeric/model ABI, buffers/port arbitration, clocks and verified acceptance targets. Vendor-specific pin/timing files are not implementable until PCB/interface decision closes.

## 7. Preliminary device down-selection (pre-procurement)

| Candidate | Vendor block RAM capacity (bits / bytes, idealized) | Arithmetic resources | Assessment |
|---|---:|---:|---|
| AMD Artix-7 XC7A50T | 2700 Kibit / 345,600 B | 120 DSP48E1 | Updated 373,376 B example exceeds block RAM before overhead. Reject as first candidate under double-buffer design unless streaming/memory redesign. |
| AMD Artix-7 XC7A75T | 3780 Kibit / 483,840 B | 180 DSP48E1 | Plausible if mapped RAM, cost and pinout fit. |
| AMD Artix-7 XC7A100T | 4860 Kibit / 622,080 B | 240 DSP48E1 | Preferred sizing/bring-up candidate: updated 373,376 B estimate uses ~60.0% ideal block RAM, plus existing team experience with Artix-7; no transceiver/PCIe dependency. |
| Lattice ECP5 LFE5U-85 | 3744 Kibit / 479,232 B | 156 18×18 multipliers | Credible alternative for cost, package, availability and toolchain evaluation; not interchangeable with AMD pinouts/IP. |

Vendor source: AMD [DS180, Artix-7 device feature table](https://docs.amd.com/api/khub/documents/2LByHkO~nSZXcei2D55fTg/content), Lattice [ECP5 family data sheet](https://www.latticesemi.com/-/media/LatticeSemi/Documents/DataSheets/ECP5/FPGA-DS-02012-2-1-ECP5-ECP5G-Family-Data-Sheet.ashx?document_id=50461). Capacities not usable aggregate guarantees; physical widths/depths, port constraints and memory packing can increase use. Device recommendation is conditional, not authorization to order a specific part. Select the smallest cost-effective exact ordering code that passes post-route utilization, expected supply/temperature corner, correct I/O banks, licensed build, manufacturing escape and BOM ceiling. Obtain dated quotes before selecting.
