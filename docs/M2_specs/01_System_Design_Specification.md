# FPGA Vision Accelerator — System Design Specification
**VPA-SYS-001 · Revision 0.2 · 2026-12-28 · DESIGN REVIEW DRAFT (not released for implementation)**

| Document | Authority |
|---|---|
| 01 System Design Specification (this document) | System scope, external behavior, performance and acceptance |
| 02 FPGA Architecture and Specification | Internal datapaths, numerical behavior, resource/timing estimates |
| 03 PCB Architecture and Specification | Electrical, physical, power, manufacturing and bring-up constraints |
| 04 Design Decision Log | Decision provenance, alternatives, rationale, owners and closure gates |

## 1. Purpose and authority

ES@P's shared vision accelerator is intended to enable hobbyist-grade camera MCU platforms to offload expensive image processing without requiring each robot or prototype to upgrade its MCU. It is a reusable prototyping instrument, not a safety-certified real-time controller. The accelerator computes and interprets vision inputs; the external MCU owns application actions. Traditional computer vision (CV) and pretrained neural inference are first-class workload categories. The final accelerator component BOM has a USD 500 target; if engineering feasibility requires more, the approved ceiling is USD 1,000. PCB fabrication and assembly are tracked separately. The final board shall carry the soldered FPGA and support electronics; validate RTL and interfaces on development hardware first.

**Status notation:** C = confirmed project intent/constraint from existing documents; E = delegated engineering direction previously selected but feasibility unproven; P = proposed engineering contract or target, requires approval; O = open blocker. A proposed value is not a mandatory acceptance threshold until approved. All results remain unmeasured. A SHALL in an approved requirement is binding; a SHALL in a P row is conditional on adopting that proposal. No unresolved value may silently become a fabrication or purchase constraint. Changes require a logged decision and impact review of all four documents.

### Existing sources (project files, current as of this revision)

- [S1] Vision_Accelerator_Engineering_Specification.md, Library revision 5 / prior VPA-SPEC-001.
- [S2] Vision_Accelerator_Design_Decision_Log.md, Library revision 3 (DD-001–013).
- [S3] Vision_Accelerator_Open_Questions.md, Library revision 3 (Q-001–020).
- [S4] Vision_Accelerator_Neural_Inference_Specification.md, Library revision 0 (VPA-NN-SPEC-001).
- [S5] Espressif, [USB Peripheral introduction and SoC capability table](https://docs.espressif.com/projects/esp-iot-solution/en/latest/usb/usb_overview/usb_overview.html).
- [S6] Espressif, [USB-OTG transfer rate](https://docs.espressif.com/projects/esp-iot-solution/en/latest/usb/usb_overview/usb_otg.html).
- [S7] Espressif, [ESP32-S3 USB device stack and shared PHY](https://docs.espressif.com/projects/esp-usb/en/latest/esp32s3/usb_device.html).

Historical Hailo-8/PCIe/Artix-7 decisions are not inherited. The earlier 320×240/50 FPS target is historical evidence only. The present accelerator executes neural inference in FPGA hardware, not in a Hailo device.

## 2. System boundary and use cases

```text
Camera --> camera/source MCU --> image + metadata --> [FPGA accelerator]
                                                      | CV processing
                                                      | NN inference
                                                      | interpretation
Action MCU <----------------- interpreted result ------+
  | application-specific behavior

Provisioning tool --> model converter --> validated model package --> accelerator
```

The v1 topology uses the same camera-equipped MCU to send images and consume results (delegated selection D-014); the MCU is the USB host and accelerator is the self-powered USB device. This supports a PC as an alternate provisioning host on the same port without requiring a PC during inference. A separate action MCU can be connected by the source MCU; a second FPGA-side USB host link is not a v1 requirement. Direct camera wiring to FPGA, training on FPGA, arbitrary network execution, and actuation by the accelerator are outside the first-release scope. The accelerator has no implied real-time control or functional-safety certification.

**Use cases:** (1) traditional CV returning an actionable feature, such as a centroid/count; (2) classification of a known visual state using a supported model; (3) load another supported pretrained model without changing the FPGA bitstream; (4) reject invalid input and return a useful status rather than a spurious action result.

## 3. Requirements and acceptance matrix

| ID | Status | Requirement | Acceptance / test | Rationale |
|---|---|---|---|---|
| SYS-001 | C | Support vision offload from selected hobbyist-grade MCU camera platforms, with no direct-camera dependency. | T-01: demonstrate one approved physical MCU/camera sending captured frames. Primary families: ESP32-P4 HS and ESP32-S3 FS; exact S3 camera board remains O. | Reuse existing robotics hardware (S1, S2). |
| SYS-002 | C | Provide USB communication compatibility for approved platform(s); no claim of universal USB MCU support. | T-02: verify host/device roles, enumeration, bidirectional transfers and sustained workload on identified board. | User's connectivity objective; connector alone does not establish interoperability. |
| SYS-003 | C | Final populated accelerator component BOM target ≤ USD500, ceiling ≤ USD1,000 with documented justification for exceeding target; fabrication/assembly separate. | T-03: priced BOM at quantity one, all populated component designators included; cost review before procurement. | User-approved flexible budget (D-017). |
| SYS-004 | C | Perform both vision computation and interpretation on accelerator; external MCU receives result and executes actions. | T-04: expected result for known input; MCU demonstrates response without reconstructing intermediate features. | Keeps application policy outside hardware. |
| SYS-005 | C | Include traditional CV path and a dedicated NN subsystem. | T-05: demonstrate each on same accelerator; separate hardware resource report. | General-purpose vision intent, S2 DD-003/011. |
| SYS-006 | E | Initial NN use case is small configurable sequential CNN classification. | T-06: execute two distinct supported topologies on one immutable bitstream; record hash and both model IDs. | Prior delegated selection, S4; compact outputs and tractable compute. |
| SYS-007 | C/E | Pretrained models converted off accelerator; runtime model replacement without FPGA reprogramming is a selected v1 objective. | T-06/T-07: converter rejects unsupported models; accepted packages execute after load; malformed package never activated. | Avoid embedded framework parser while supporting shared use. |
| SYS-008 | P | Every accepted frame shall terminate with exactly one result or explicitly attributable error, in order, with session/frame ID. No silently lost accepted frames during normal operation. | T-08: mixed traffic, backpressure, bad lengths/CRC, interrupted input, duplicate IDs, unplug/reset. After reset old session is invalid, not guaranteed a result. | Prevents misleading decisions and stale frame association. |
| SYS-009 | P | Configuration/model switches occur only at a frame boundary; active frames use one immutable configuration/model generation. | T-09: request switch during busy; verify old frame tagged old generation and next accepted frame tagged new generation. | Deterministic outputs. |
| SYS-010 | P | Compare accelerator to MCU-only reference with identical image/task/accuracy and disclosed measurement boundaries. | T-10: report throughput, latency p50/p95/max, correct-result rate, MCU temperature/power if instrumentation permits. | End-to-end improvement is not guaranteed by faster FPGA compute alone. |
| SYS-011 | P | Reset/disconnect shall clear in-flight jobs and require explicit new session before accepting work; results shall never be represented as valid on error. | T-08: unplug, reconnect, brownout or asserted reset in each state; verify no stale success messages. | Safe recovery and predictable integration. |
| SYS-012 | P | Support a documented reference software model, converter, host example, reproducible RTL/constraints, and test vectors. | T-11: clean scripted build and independently run one example with committed versions. | Shared instrument must be usable by another team member. |
| SYS-013 | C | Final deliverable custom soldered-FPGA PCB; use development hardware for feasibility before fabrication. | T-15: approved schematic/layout, assembled board, boot and both workload paths validated. | User confirmed scope; full board-level design learning and reduced premature fabrication risk. |
| SYS-014 | E | Accelerator is a self-powered USB device (HS capable with FS fallback) using a single bidirectional host link; one camera MCU is runtime host, PC can provision instead. | T-02/T-07: both profiles, PC provisioning followed by MCU reconnection with validated model retained while powered. | One link supports returned results and eliminates device-to-device USB role mismatch. |
| SYS-015 | C/E | Support HS profile 320×240 RGB565 at target 30 FPS, 50 FPS stretch; FS compatibility profile 160×120 RGB565 at target 10 FPS (delegated). | T-12: camera-to-result sustained tests, separately measure link and compute; no claim of met performance until test. | User-approved HS target, lower FS mode preserves model color. |

## 4. Workload contracts and performance envelope

### 4.1 Selected target profiles and sizing examples (unverified)

Assume tightly packed raw pixels; no protocol overhead included. F = frames/s, W,H in pixels, b = bits/pixel. Active input payload B = W×H×b×F bits/s. One frame memory M = W×H×b/8 bytes. Decimal Mbit/s; KiB = 1024 bytes. Link must satisfy measured application payload rate >= B/8 plus result/command overhead when expressed in bytes/s.

| Scenario | W×H / format | FPS | Bytes/frame | Input Mbit/s | Interpretation |
|---|---|---:|---:|---:|---|
| FS (E) | 160×120 RGB565 | 10 | 38,400 | 3.072 | Initial compatibility target; actual link must prove it. |
| FS-ALT | 320×240 grayscale8 | 10 | 76,800 | 6.144 | Larger raw input; still requires measurement. |
| HS (C target) | 320×240 RGB565 | 30 | 153,600 | 36.864 | Requires link faster than native FS USB. |
| HS stretch (C target) | 320×240 RGB565 | 50 | 153,600 | 61.440 | User-approved stretch, not required for v1 acceptance. |
| NN sizing input | 64×64 RGB888 tensor | 30 | 12,288 | 2.94912 | Internal resized tensor example; not necessarily transport format. |

ESP32-S3 has full-speed USB (12 Mbit/s signaling, less effective application throughput) [S5–S7]. Even 320×240 grayscale at 30 FPS needs 18.432 Mbit/s. An ESP32-S3 native USB implementation therefore cannot meet either 320×240 raw RGB565 target above. A high-speed controller, lower resolution/FPS/bit depth, or bounded compressed transport plus decoder are alternatives. JPEG is not a free substitute: encode/decode time, maximum compressed size, quality and parser complexity must be budgeted. ESP32-P4 is a candidate with HS support in the SoC; actual camera board, role, connector, PHY and software still need review.

**Selected topology and targets:** USB 2.0 High-Speed-capable device with Full-Speed fallback. The source MCU is USB host, using CDC-ACM bulk data as the initial class choice rather than custom host drivers. Espressif provides a CDC-ACM host component [S9]; actual application throughput remains unproven. ESP32-P4-Function-EV-Board v1.5.2 is the high-speed host validation candidate because its documentation identifies an HS Type-A host port and separate MIPI CSI camera connector [S8]. Use an ESP32-S3 camera-capable board exposing native OTG host and VBUS source for FS; exact board and simultaneous camera pin availability still need validation. A USB-UART programming connector alone is insufficient, and original ESP32/Arduino boards without native host cannot be claimed USB-compatible. Future alternative low-rate SPI/UART adapters are not v1 requirements.

Link-only acceptance targets (engineering selections): HS ≥6.0 MB/s sustained application payload in frame direction and concurrent result/command traffic at 30 FPS; stretch HS ≥9.6 MB/s; FS ≥0.50 MB/s. These give approximately 30%, 25%, and 30% headroom respectively over 4.608, 7.680, and 0.384 MB/s input payload. They are margin targets, not USB nominal line rates. Measure with actual board/camera/firmware; if no path achieves target, return to decision log before reprioritizing profile.

- [S8] Espressif, [ESP32-P4 Function EV Board user guide v1.5.2](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32p4/esp32-p4-function-ev-board/user_guide.html).
- [S9] Espressif, [CDC-ACM host class driver](https://components.espressif.com/components/espressif/usb_host_cdc_acm).

### 4.2 Traditional CV candidate and model contract

E-CV: grayscale conversion, configurable fixed threshold, 3×3 Sobel edge magnitude, and binary-mask count/centroid. Select threshold or edge mask at runtime. Simple threshold + centroid provides an actionable target position for a robot observing a high-contrast object, marker, or line; edge mode demonstrates reusable neighborhood processing and can help identify a high-contrast structure under constrained scenes. The result is one aggregate centroid, NOT multi-object detection, robust tracking or a guarantee of operation under varying illumination. Each function exercises a different reusable datapath primitive without requiring a large model or sending an image back. FPGA integer contract in document 02.

E-NN: S4 reference model A (3 convolutions, ReLU, global average pooling, dense classification) and B (2 convolutions) with a supported runtime descriptor list. Proposed input 64×64 RGB, four classes; proposed integer arithmetic. Selected engineering candidate: symmetric INT8 weights/activations with INT32 accumulation and external PC conversion, restricted sequential CNN ABI. Delegated demo selection: classify four controlled visual states (circle, square, triangle, no marker/background); compact output class can drive a toy robot state machine. Use a fixed held-out capture-session split, not random adjacent-frame splitting. Proposed engineering acceptance: ≥90% macro-average recall on held-out set for each deployed model and ≤2 percentage-point decrease relative to same floating reference; feasibility and threshold to be reviewed after reference training. See 02 for exact data plan. No claim of general object recognition or safety-critical classification. No implied arbitrary ONNX operator support.

### 4.3 Metric definitions and target closure

| Metric ID | Definition | Target/status | Test |
|---|---|---|---|
| PERF-01 | Sustained successful results/s over continuous workload after warm-up | C/E: HS ≥30 FPS, FS ≥10 FPS; HS 50 FPS stretch. Measure 60 s after warm-up, no silent drops | T-12 |
| PERF-02 | Capture-to-result latency = result received at MCU − capture start; additional transfer-only and compute-only metrics separately | P: p95 ≤100 ms HS, ≤250 ms FS; report measured max separately; no hard real-time deadline claimed. Capture and result timestamps from same MCU clock or synchronized instrumentation | T-12 |
| PERF-03 | Accelerator input-to-result latency = final valid frame byte accepted to result available | O; log p50/p95/max and workload | T-12 |
| PERF-04 | Output correctness on bit-exact deterministic CV and quantized NN reference | P: exact match across committed integer golden vectors, deployed model ≥90% macro recall, ≤2 percentage-point reduction from matching float model on held-out set; review after training | T-06/T-13 |
| PERF-05 | Speedup = MCU-only median end-to-end latency / offload median end-to-end latency, identical workload | P: demonstrate ≥1.25× on at least one agreed workload; report all workload results including slowdowns. Validate workload/baseline before adopting target. | T-10 |
| PERF-06 | Host average power/temperature and board input power | P: characterize at controlled indoor bench ambient (proposed 20–25 °C test range); no guaranteed thermal reduction; measure same ambient, capture rate and setup | T-10/T-14 |
| PERF-07 | Total cost | C: component BOM target ≤$500; ceiling ≤$1,000 with justification; fabrication/assembly separate | T-03 |

For throughput the offered load shall be at least the approved FPS; count accepted, completed, rejected and dropped frames separately. Report warm-up duration, test length, clock settings, model/bitstream hashes, firmware and host board. Do not infer latency ≤ frame period from FPS: buffering and pipelining decouple them.

## 5. External functional interface (proposed logical contract)

This is independent of the eventual USB class, bridge, power role or MCU transport. One request ID corresponds to a frame or control transaction. CDC-ACM via USB bulk OUT/IN endpoints is selected at architecture level; exact descriptors, endpoints, VID/PID and bridge implementation are implementation-gate items. Reliable USB bulk transport plus application framing/CRC; USB packet boundaries are not frame boundaries.

| Message | Required semantics |
|---|---|
| HELLO / CAPABILITIES | Establish fresh session and return protocol version, supported frame profiles, supported operations, ABI and max package/frame lengths. |
| SET_CONFIG | Set an allowed pipeline/parameters; reply with success and configuration generation or explicit reject; commit only between frames. |
| FRAME | Send session ID, frame ID, generation, width/height/format and exact payload; accept only when capacity exists. |
| RESULT | Return matching IDs/generation, processing status, result kind and typed fields; no valid feature on failure. |
| MODEL_LOAD | Upload bounded package; verify size, integrity, ABI, tensor/operation validity before activation. |
| STATUS / ERROR | Distinguish busy, unsupported, invalid length, checksum, invalid model, stale session, internal fault/timeout. |
| RESET_SESSION | Abort partial transfers, invalidate prior IDs and establish clean state; retain the validated active model while board remains powered. Hardware reset/power loss may invalidate model. |

Selected draft common serialization (candidate for design review, byte order little-endian, no packed host-C struct assumptions): 32-byte header: 4-byte magic, u16 major, u16 message type, u32 session, u32 request ID, u32 payload length, u32 flags (zero reserved), u32 payload CRC32, u32 header CRC32 over first 28 bytes. CRC-32/ISO-HDLC (reflected poly 0xEDB88320, init/final XOR 0xFFFFFFFF); CRC detects accidental corruption, not authentication. Transport is a byte stream; arbitrary segmentation/coalescing allowed. Reject invalid header before allocating payload; after failure reset session or drain only a validated bounded length. A concrete candidate enum/payload contract is specified below. Ratify it and bridge-specific USB descriptors before independent implementation (D-018). Header-format proposal is not a claim of USB compliance.

Frame payload candidate: metadata prefix followed by contiguous raster pixels, top left first, row-major, no padding. Candidate grayscale unsigned 0–255 (optional debug/extension, not a v1 link profile); RGB565 little-endian 16-bit R[15:11], G[10:5], B[4:0]. Host negotiates only approved profiles. CV and NN result schemas in doc 02. Malformed/truncated frames never produce a success result. On valid error, report request ID where trustworthy; resynchronization must not execute data from an invalid frame.

### 5.1 Proposed wire schema v1 (P; freeze after bridge bench test)

- Magic ASCII VPA1; major=1. Message types: 1 HELLO (session=0, empty payload), 2 CAPABILITIES, 3 SET_CONFIG, 4 FRAME, 5 RESULT, 6 MODEL_LOAD, 7 ACK, 8 STATUS request, 9 STATUS response, 10 ERROR, 11 RESET_SESSION. Unknown message/flag/version rejected. CRC check vector ASCII 123456789 → 0xCBF43926; empty payload CRC=0. One complete model package in MODEL_LOAD, rather than a multi-command chunk protocol; transport segmentation is transparent. All u16/u32 fields little-endian.
- HELLO response returns a nonzero session token; request IDs strictly monotonically increasing from 1 in a session (no wrap; establish new session), unique within session, echoed in results/acks/errors. Reject duplicate/out-of-order IDs without re-executing. HELLO uses request ID=0 and is exempt from session ID monotonicity; CAPABILITIES responds with new session token and request ID=0. A session token is a correlation ID, not an authorization credential.
- FRAME payload prefix exactly 12 bytes: u16 width @0, u16 height @2, u16 format=1 RGB565 @4, u16 reserved=0 @6, u32 config_generation @8; packed pixel data follows. Max payload=153,612 bytes, exact profile length required. FS payload=38,412 bytes.
- SET_CONFIG payload exactly 8 bytes: u16 profile (1 FS, 2 HS), u16 pipeline (1 THRESHOLD, 2 SOBEL, 3 CNN), u8 threshold, three reserved zero bytes. Threshold unused in CNN (host sends 0). Reject HS profile unless HS link; acknowledge committed configuration generation and free credits. New config allowed only when no in-flight frames.
- RESULT payload exactly 28 bytes: u32 config_generation @0, u32 model_generation @4 (0 for CV), u16 result_kind @8 (1 CV, 2 CNN), u16 status @10 (0 OK, 1 NO_FEATURE), 16-byte union @12. CV union: u32 count, u16 x, u16 y, 8 reserved zero bytes. CNN union: u16 class_id (0 circle, 1 square, 2 triangle, 3 no marker), four signed INT8 logits @2..5, remaining 10 bytes zero. No feature: count and coords zero. Error responses use ERROR, not valid result fields.
- MODEL_LOAD payload ≤16,384 bytes, entire package per 02 §4. Reject updates while jobs pending; model generation increments on successful commit only. Failed replacement leaves preceding validated model intact. Reconnect does not reset model; power cycle does.
- CAPABILITIES payload exactly 24 bytes: u32 supported_profile_mask (bit0 FS, bit1 HS), u32 pipeline_mask (bits0 threshold,1 Sobel,2 CNN), u32 frame_payload_max, u32 model_payload_max, u16 model_ABI_major, u16 USB_speed (1 FS,2 HS), u32 free_slots. On FS link profile mask excludes HS. Max frame payload is maximum allowed for the current link.
- ACK / STATUS response payload exactly 16 bytes: u32 config_generation, u32 active_model_generation (0=none), u32 free_slots (0..2, snapshot), u32 active_model_id (0=none). ACK for config/load only. Status request empty; poll when no credits. On HELLO initial config unset: require successful SET_CONFIG before FRAME. For CNN require valid loaded model.
- ERROR payload exactly 8 bytes: u16 code (1 BAD_HEADER, 2 BAD_CRC, 3 BAD_LENGTH, 4 UNSUPPORTED, 5 BUSY, 6 BAD_MODEL, 7 STALE_SESSION_OR_ID, 8 INVALID_STATE, 9 TIMEOUT, 10 INTERNAL), u16 reserved=0, u32 detail (0 if unavailable). Only echo trustworthy IDs. If header cannot be parsed safely or partial transfer exceeds 2 s inactivity, abort stream and require fresh HELLO after reconnection/reset; do not search arbitrary payload for magic. Max control payload length by message type enforced before allocation. No automatic retries after accepting a frame; host may explicitly submit new unique ID. Host result watchdog starts when final frame byte has been submitted to transport; FPGA watchdog starts when validated slot enters READY. Preliminary 2 s for each, subject to measured timing; not the normal performance target.
- Credit policy: at most two outstanding frame requests per session; each RESULT or attributable ERROR returns one host-known reservation; initial two slots advertised after SET_CONFIG ACK. Host must reserve credit locally for each transmitted frame. No extra unsolicited result; invalid frames return explicit errors if header/ID trustworthy. USB/session reset invalidates outstanding credits/IDs. Config/load changes require no outstanding requests. STATUS free slots diagnostic, not permission to overcommit a stale snapshot. On completion, return result and release owned slot atomically.

This profile is a complete candidate for host/FPGA integration, not an approved USB class descriptor or code implementation. Verify all fields and limits in F-V03/F-V04, and document any changes with a protocol version decision.

## 6. Budget, delivery and design gates

Confirmed component BOM accounting: target ≤ $500; ceiling ≤ $1,000 with cost-over-target justification. Price all populated components for one final board including FPGA, memory, bridge, regulators, protection, connectors, passives, clocks and configuration devices at quantity one. List PCB fabrication, assembly, fixtures, development boards, shipping/taxes and rework separately for transparency; these are not included in the component cost constraint unless owner later changes scope. Avoid counting a component twice; do not treat vendor retail or past prices as actual quotes. No assumed part prices entered.

| Gate | Must be closed before proceeding | Evidence |
|---|---|---|
| G0 requirements review | Remaining interface, dataset, timing, device/tool and electrical constraints resolved for relevant scope | Signed profile, actual host model, topology, target workload, budget scope, PCB scope |
| G1 architecture feasibility | USB payload benchmark, CNN/CV reference, resource/bandwidth budget, arithmetic accuracy, candidate device/tool/IP cost and availability | Measured link report, synthesis prototype, BOM quote |
| G2 FPGA implementation | Freeze protocol/ABI, clocks, memory capacities and limits; verified simulation | Golden vectors, assertions, module/integration tests |
| G3 PCB fabrication | Device/pinout, PDN, stackup, electrical limits, SI, DFM, BOM and cost approved | PCB sign-off checklist from 03; no unresolved critical values |
| G4 integration | Verified boot, link, memory and both workload paths | Bring-up results, regression logs |
| G5 acceptance | All approved SYS/PERF requirements pass or formally waived; actual cost below limit | Traceability matrix, measured data, reproducible source and decision history |

No approval, implementation, measured speedup, or compliance claim is conferred by these drafts.
