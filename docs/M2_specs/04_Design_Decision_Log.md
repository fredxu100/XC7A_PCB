# FPGA Vision Accelerator — Design Decision Log
**VPA-DD-001 · Revision 0.2 · 2026-12-28 · DESIGN REVIEW DRAFT**

Companions: VPA-SYS-001 (01), VPA-FPGA-001 (02), VPA-PCB-001 (03). This log is the rationale source for the specification set, not a claim of implementation. It consolidates prior DD-001–013, adds subsequent user-approved/delegated decisions and keeps incomplete decisions explicit. Prior files retained; this set is the proposed new review baseline.

**Status:** C = user confirmed; E = delegated engineering choice, feasibility not yet demonstrated; P = candidate pending approval/evidence; O = unresolved; H = historical reference only. Every change shall record date, owner, alternatives, evidence, affected requirement IDs and verification. A decision moves to verified only after passing its evidence gate; verified implementation is separate from approved intent.

## 1. Prior confirmed direction (retained)

| ID | Status | Decision | Alternatives and rationale | Evidence / follow-up |
|---|---|---|---|---|
| DD-001 | C, revised by D-017 | Affordability constraint. Prior <$500 total-project limit superseded by final component BOM rule. | Accessible shared lab equipment vs upgrading every prototype; actual owner changed cost boundary. | Cost ledger per D-017. |
| DD-002 | C | Reusable shared accelerator for student/hobbyist robotics. | Per-robot upgrade would replicate hardware cost. Shared offload supports experimentation. | Successful example and documented reuse. SYS-001/012. |
| DD-003 | C | Both conventional CV and neural inference, not just one fixed operation. | Exclusively NN or conventional CV would limit general-purpose prototyping. | SYS-005, independent demo. |
| DD-004 | C | Image originates at camera-equipped MCU. | Direct sensor attachment would shift the system boundary and reduce compatibility with existing prototypes. | SYS-001; real MCU capture. |
| DD-005 | C, clarified by D-014/018 | USB compatibility objective for hobbyist MCUs. | Connectors alone do not imply USB host ability. Native USB with clear roles preferred; SPI/UART fallback future only. | SYS-002/014, physical host validation. |
| DD-006 | C objective | Offload compute to improve experimentation speed and potentially reduce MCU thermal burden. | Upgrading MCU and software-only optimization are baselines. Temperature/speed benefits are hypotheses, not facts. | SYS-010, PERF-05/06. |
| DD-007 | H | Prior Hailo/PCIe/DDR3/50 FPS design is historical. | Reusing old physical architecture without need would increase risk, cost and board complexity. | PCIe/AI ASIC not required; D-016 updates target. |
| DD-008 | C | FPGA computes and interprets; MCU acts. | Sending raw intermediate images burdens external MCU and link; direct motor control not desired. | SYS-004. |
| DD-009 | O resolved at architecture level by D-019 | Embedded processor considered for control. | Soft-core, hard CPU, external controller, RTL. Control need distinct from compute. | D-019 chosen partition; exact device open. |
| DD-010 | C intent / E implementation target | Runtime model reload without bitstream changes. | Fixed graph/weights offers simple logic but undermines reuse. Bounded layer list supports different sequential topologies. | SYS-006/007; both independent models on same bitstream. |
| DD-011 | C | Dedicated NN hardware subsystem alongside CV. | Pure software processor would not satisfy FPGA hardware acceleration scope. Shared memory is allowed. | FPGA-01/04. |
| DD-012 | E | Small configurable CNN classification before detection/segmentation. | Classification reduces result size and graph complexity while exercising convolution. | 02 model A and B; trained datasets and accuracy pending. |
| DD-013 | C | External pretrained model conversion before upload. | Standard framework parser in FPGA adds significant tool/runtime complexity. | Converter positive/negative tests; bounded package loader. |

Source: existing Vision_Accelerator_Engineering_Specification.md (rev 5), Vision_Accelerator_Design_Decision_Log.md (rev 3), Vision_Accelerator_Open_Questions.md (rev 3), and Vision_Accelerator_Neural_Inference_Specification.md (rev 0). Subsequent C/E entries below reflect answers received during this review.

## 2. Decisions from the current review

| ID / date | Status and owner basis | Decision | Alternatives, justification and limits | Affected requirements / closure |
|---|---|---|---|---|
| D-014 / Dec 28 | E — user delegated topology | One camera MCU is runtime USB host and action consumer; accelerator is self-powered USB device. PC may replace host for provisioning. | A device-to-device connection won't enumerate. Making FPGA a host would require host stack, VBUS source and device-mode firmware on camera MCU. Chosen arrangement enables one MCU bidirectional link and PC commissioning without a runtime PC. MCU may forward result to separate application MCU. No universal compatibility promise. | SYS-001/002/004/014, PCB-02; prove host capability, VBUS, driver and camera concurrency, exact board. |
| D-015 / Dec 28 | E — user delegated simple useful CV | RGB565→grayscale, selectable threshold or Sobel edge mask, count and centroid. | Threshold and centroid directly support high-contrast line/marker/target positioning; Sobel adds reusable sliding-window capability. Compact results fit robotics action boundary. More complex morphology/color tracking/object segmentation would expand scope. Single aggregate centroid limited by illumination and multiple objects. | SYS-005/004, FPGA-06; golden reference and real camera example. |
| D-016 / Dec 28 | C — user confirmed HS target and dual profile; E — exact FS target delegated | 320×240 RGB565 at 30 FPS target, 50 stretch; 160×120 RGB565 at 10 FPS FS target. | Raw HS30 needs 36.864 Mbit/s; HS50 61.44; S3 FS only 12 Mbit/s signaling, so cannot deliver high profile. Lower FS preserves pixel format and color for NN. No compression decoder in v1 because worst-case length, decode complexity and quality need independent proof. | SYS-015, PERF-01, PCB-03; actual host/camera/link workload tests at both profiles. |
| D-017 / Dec 28 | C — user clarified budget | Final component BOM target ≤$500; ceiling ≤$1,000 if needed; board fabrication/assembly separate. | Original total budget ambiguous; user explicitly excluded manufacturing in clarification. Component costs reflect repeatable board electronics. All other project costs separately tracked. | SYS-003, PCB-09; quantity-one quotes, owner justification >target. |
| D-018 / Dec 28 | E — delegated connection design | USB 2.0 HS device with FS fallback, CDC-ACM bulk application stream; ESP32-P4 HS validation candidate, ESP32-S3 FS. Bounded versioned framing and CRC; no PCIe. | CDC host component available on intended ESP platforms, convenient PC serial provisioning. Vendor-specific bulk may be needed if CDC host performance fails. USB UART-only boards aren't automatically compatible. HS and FS share protocol, differ profile. | SYS-002/008/014/015, PCB-02/03; benchmark ≥6.0/0.50 MB/s; finalize descriptors/packet ABI. |
| D-019 / Dec 28 | E — control architecture selection, exact implementation P | FPGA RTL job manager and descriptor FSM; external USB controller MCU/bridge performs USB and DMA/FIFO movement; no soft-core initially. | Dedicated compute avoids image handling on slow control CPU. A small RTL controller is sufficient for restricted graph scheduling. Controller firmware simplifies CDC and PC integration. STM32H743+ULPI+parallel link preferred evaluation path; alternative FIFO if bandwidth/tool/price fail. | FPGA-01/02/05, PCB-03; development board link and DMA benchmark, exact MPN/pin/timing closure. |
| D-020 / Dec 28 | E — user delegated model conversion/precision | PC-side model conversion, symmetric INT8 activations/weights, INT32 accumulation, explicit requantization and bounded model package; upload over same port; validated model retained in volatile memory between links while powered. | INT8 substantially reduces weight/activation bytes vs FP32 (4× raw bytes reduction), integer MAC fits common DSP; fixed arithmetic aids exact verification. On-device training/parser not required. PC can prepare two independently trained models. Runtime upload without FPGA rebuild. Proposed ≤2 pp macro-recall decrease and ≥90% deployed macro recall, review after training. | SYS-006/007/009/014, FPGA-04/06/08; accuracy evaluation, package ABI and both model demonstrations. |
| D-021 / Dec 28 | C — user chose former | Final soldered FPGA custom board; use dev boards to prove logic/link first. | Carrier easier to route but masks FPGA PDN/configuration/package learning; fully custom final goal preserves technical scope. Prototype before investing in fabrication. | SYS-013 PCB-01; architecture gate, schematic/layout, assembled validation. |
| D-022 / Dec 28 | E | Two raw-frame slots, one active compute job, shared scheduler; dedicated CV/NN logic. Initially on-chip RAM. | Overlap ingest/compute to support 30 FPS; one job maintains simple order and ownership; streaming-only option reduces RAM but complicates full validation and preprocessing reads. DDR not needed by estimate but reconsider if actual mapping fails. | FPGA-02/03/05/08, PCB-01/03; 373,376 B updated logical buffer sizing before mapping, synthesis and measured overlap. |
| D-023 / Dec 28 | P | Preferred device candidate Artix-7 XC7A100T; evaluate A75T and ECP5-85 alternative, exact part/package unselected. | A50T almost exhausted by raw RAM estimate alone. A100T ideal block RAM 622,080 B versus 373,376 B updated allocation before mapping, margin and prior team familiarity. A75T/ECP5 may be lower cost and still fit. Vendor capacity not placement guarantee; no exact part price known. | FPGA-07/10, PCB-04/07/09; real mapped utilization/timing/licensing, pinout, availability and quote. |
| D-024 / Dec 28 | E/P | Self-powered board, nonvolatile FPGA configuration, JTAG/debug and separate power domains; candidate 6-layer PCB, 8 if required. | MCU host VBUS is limited; board power independent avoids host overload. JTAG enables recovery. Layer count follows package escape and PDN rather than previous design. | PCB-02/04/05/06/07/11/12; part selection, rail power, actual fab stack and verified return paths. |
| D-025 / Dec 28 | E | Use bit-exact functional references, error injection, end-to-end timing and cost/SI/PI validation. | Compute-only speedup or clean schematic is not proof of system performance. Separate data-path correctness, application accuracy and implementation correctness. | SYS-003/010/012, FPGA-06/07, PCB-10; complete acceptance trace. |
| D-026 / Dec 28 | E — user delegated demo and confirmed bench scope | Four controlled marker classes circle/square/triangle/no marker; split by capture session and use independently trained models; bench-top shared instrument, no fixed enclosure/dimensions. | Demonstrates actionable visual-state result in manageable domain. Held-out independent sessions reduce adjacent-frame leakage. Candidate ≥90% macro recall and ≤2 pp quantization delta; not an assurance for uncontrolled scenes. | SYS-006/010, FPGA-04/06, PCB-08; gather data, evaluate, approve targets. |

## 3. Decisions that cannot responsibly be frozen yet

| Open ID | Missing information / owner action | Why blocking | Resolution artifact / gate |
|---|---|---|---|
| O-01 | Exact ESP32-S3 camera board, camera module and native USB host/VBUS path, plus actual ESP32-P4 kit/camera configuration | USB connector ≠ host; camera pin/PSRAM/SDK concurrency may cap effective FPS. | Board pin/USB/firmware review and measured camera+link benchmark, G1. |
| O-02 | Final FPGA MPN/package/speed/temp grade, development board and CAD/RTL tools/version | Pinout, regulator rails, BGA escape, resource usage and cost all depend on this. | Real synthesized FPGA design + independently verified pinout, power estimator and dated procurement quote, G1/PCB-G1. |
| O-03 | Final USB chip/PHY/interface, exact firmware class implementation, legitimate VID/PID and MCU-FPGA physical timing | Can't freeze electrical schematic or USB protocol descriptor until link test. | CDC loopback and concurrent DMA/RX/TX benchmark, vendor documents and timing budget, G1/G2. |
| O-04 | Capture/label actual held-out dataset and baseline MCU reference; ratify proposed accuracy targets | Classification correctness and practical benefit require representative data, not synthetic MAC count. | Held-out reference set, measured quantization delta, owner-approved metric; before model ABI and G2. |
| O-05 | Ratify proposed p95 limits (HS100 ms, FS250 ms), ≥1.25× speedup on at least one task, and thermal instrumentation/measurement limits | FPS alone does not define real-time latency, speedup or temperature benefit. | Baseline measurements and owner target acceptance; G0/G1. |
| O-06 | Ratify candidate v1 byte-level ABIs in 01/02 after bridge/converter tests; finalize USB descriptors | Without byte-exact contracts different engineers won't integrate. | Versioned interface schema, package generator/parser tests, G2. |
| O-07 | Exact FPGA clock, lanes, buffer banking, resource reserve and concurrent path requirements | Estimates depend on post-route timing and memory ports. | Architecture prototype and timing/resource reports, G1/G2. |
| O-08 | Input supply rating, rail voltages/loads/sequencing, USB VBUS isolation, oscillator/clock/jitter, flash size, decoupling | Electrical values from exact devices and activity; unsafe to copy older board. | Rail worksheet, schematic and approved datasheet versions, PCB-G2. |
| O-09 | Bench instrument confirmed; choose board dimensions, mounting, handling and fab capabilities/stack; validate ambient test plan | Determines geometry, thermal and mechanical risk. | Owner mechanical requirements and vendor DFM/stack quote, PCB-G3. |
| O-10 | Final component price/availability; fabrication and assembly estimate | Budget is explicit but no priced BOM has been created. | Dated quantity-one quote, approval if component target exceeded, PCB-G4. |

**Decision change triggers:** failure of HS30 or FS10 target; required algorithm/model beyond current supported set; measured INT8 quality unacceptable; FPGA RAM/port/timing margin inadequate; expensive/unavailable package or USB controller; thermal/power or manufacturer DFM restriction; change to source/action topology. Each triggers a recorded re-evaluation, not an undocumented waiver.

## 4. Rationale chain and priorities

1. Application goal → reusable offload and actionable result → both CV and NN, external MCU still controls robot.
2. Real physical data path → 30 FPS RGB565 means 4.608 MB/s application input; therefore HS is necessary for this profile, and the same format at smaller/lower-rate FS provides compatibility.
3. Shared prototyping → runtime configurable threshold and model upload, deterministic bounded ABI instead of arbitrary code execution.
4. Dataflow → ping-pong buffering and modest MAC lanes fit small CNN estimates, making on-chip-memory-first credible; FPGA selection remains evidence-driven.
5. Final custom board → validate transport and resource choices before selecting exact package/rails/stack. No PCIe/Hailo/DDR by historical inertia.
6. Cost → $500 component target, $1,000 ceiling; price actual parts and don't hide fab/assembly.

## 5. Review and sign-off

| Review | Acceptance needed | Status |
|---|---|---|
| Requirements / owner | Confirm application and remaining measurable targets, actual host and camera, acknowledge conditional device candidates | Partial — high-level scope, BOM, profile and custom PCB confirmed |
| FPGA architecture | Reference model and transport tests, device/tool choice, valid numeric/packet contracts, resource/timing evidence | Not run |
| PCB schematic/layout | Exact components and constraints, PDN/SI, manufacturer DFM and cost | Not released |
| System acceptance | Actual correct results, sustained profile performance, costs, reproducible evidence | Not run |

No hardware purchase, fabrication release, tested result, guaranteed accuracy or timing closure is implied by this revision.
