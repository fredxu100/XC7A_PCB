# FPGA Vision Accelerator — PCB Architecture and Specification
**VPA-PCB-001 · Revision 0.2 · 2026-12-28 · DESIGN REVIEW DRAFT — NOT FOR FABRICATION**

Parent: VPA-SYS-001; FPGA logic: VPA-FPGA-001; decisions: VPA-DD-001. Status C/E/P/O as defined in 01.

## 1. Physical scope and architecture

C: final custom PCB with soldered FPGA and supporting circuitry, not a module carrier. Development-board proof of concept first. C: populated component BOM target ≤ USD500; ceiling ≤ USD1,000 with documented necessity; bare PCB fabrication and assembly tracked separately. E: accelerator is a USB 2.0 HS-capable, FS-compatible, locally powered USB device, not a USB host. Source MCU is host and receives its own results. PC can be connected temporarily for provisioning, then MCU reconnects; board stays powered and model persists across session change in volatile FPGA memory. No requirement for PCIe, Hailo, external DDR or direct camera connector. Those would increase cost, I/O and verification without evidence they are required.

```text
                VBUS sense (no power backfeed)
External MCU / PC host -- USB 2.0 -- ESD -- USB HS PHY/controller
                                              |
                                 bounded bidirectional data link
                                              |
           reference clock ----> [SOLDERED FPGA] <---- configuration NOR
                                  |    |     |
                                CV    NN   on-chip RAM
                                  |
                              JTAG/test pads

External regulated DC input --> protection --> sequenced PGOOD rails
                                    |              |         |
                                 control MCU     FPGA     USB PHY/I/O
```

## 2. Functional PCB partition and requirement table

| ID | Status | PCB requirement | Release/acceptance evidence | Justification |
|---|---|---|---|---|
| PCB-01 | C | PCB mounts selected FPGA and all required support components; boot and process both paths without dev board. | Assembly inspection, boot and workload test. | Design and validate full electrical system. |
| PCB-02 | E | USB device interoperates at HS and FS, independently powered, no unauthorized VBUS sourcing or backfeed. | Enumeration and speed on PC/P4/S3, unplug/hotplug tests, VBUS current/voltage measured. | Raw 30 FPS requires HS; FS compatibility essential; host power availability limited. |
| PCB-03 | E/P | Separate USB peripheral/controller and FPGA with bounded data interface; compute in FPGA. | Measured link-only application payload ≥6.0 MB/s HS and ≥0.50 MB/s FS with simultaneous result path; HS stretch ≥9.6 MB/s. | Protect FPGA resources and software integration effort. |
| PCB-04 | P | Every FPGA/control/PHY/flash rail within exact part recommended operating range throughout sequencing and worst approved load, including ripple/droop. | Rail budget, regulator margins, pre/post layout PDN review, oscilloscope captures. | Correct functional and electrical operation. |
| PCB-05 | P | Nonvolatile configuration and independent JTAG recovery; debug interface for controller (if used). | Cold boot without programmer; erase/reprogram from normal recovery path; verify no invalid startup output. | Recover blank/failed units and reproducible bring-up. |
| PCB-06 | P | Timing-critical nets referenced to continuous ground; controlled USB impedance and vendor timing budgets met. | Fabricator impedance stack/coupon where available, layout signoff, timing and enumeration tests. | Reduce return discontinuities and signal degradation. |
| PCB-07 | P | Every pin mapped to legal package/bank/voltage; no unapproved NC, reserved or conflicting alternate functions. | Cross-check schematic, PCB netlist, FPGA constraints, datasheet and pin-planning report. | Prevent electrical mismatch and invalid pin assignments. |
| PCB-08 | P | All component junction temperatures below recommended operating limits at approved ambient/load with documented margin. | Power estimate + measured steady state temperatures; calibrated sensor or measurement method. | Reliable operation; no unverified thermal rating. |
| PCB-09 | C | Final component BOM target ≤ USD500; hard ceiling ≤ USD1,000. | Dated one-board quantity quotes and approved cost exception if > target. | Maintain affordability while permitting feasible design. |
| PCB-10 | P | Fabrication/assembly files pass vendor DFM and board ERC/DRC without unreviewed errors; design constraints revision locked. | ERC/DRC, fabrication and assembly package, reviewer sign-off. | Avoid preventable board respins. |
| PCB-11 | P | Test access to all rail outputs, ground, reset, boot status and debug ports; test points for relevant interconnect and clocks where loading is acceptable. | Testpoint map, accessible assembled-board inspection. | Enables failure isolation, not just plug-in testing. |
| PCB-12 | P | No peripherals or connectors drive unpowered FPGA/control pins beyond datasheet permitted injection/leakage. | Power-state matrix and off-state measurement/analysis. | Prevent latch-up, parasitic power, damage and false boot. |

## 3. Preliminary major-component selection

### 3.1 FPGA

Preferred engineering candidate AMD Artix-7 XC7A100T (see 02, section 7). 622,080 theoretical block-RAM bytes vs 373,376 estimated buffered NN/CV and link allocation, plus margin for banking and non-data logic. XC7A75T or ECP5-85 class alternatives may reduce cost. Exact part/package/speed/temperature grade not selected; require RTL/port-map/memory proof, sourcing and assembly quotes. Do not import the older 676-pin package. A smaller, manufacturable package with sufficient legal user I/O and clock pins is preferable if routing and power meet requirements.

### 3.2 USB and control subsystem

Selected architecture: dedicated USB device controller supporting HS and FS, ideally with CDC-ACM device firmware, and FPGA-side data-movement interface. Preferred first evaluation: STM32H743-class MCU + compatible external USB HS ULPI PHY + memory-mapped parallel FIFO link to FPGA. Reason: programmable standards-based USB class, familiar control firmware, PC/MCU host libraries, explicit flow control, and DMA-capable data movement. STM32H743 OTG_HS1 requires an external ULPI PHY for HS per ST AN4936/DS12110; a bare FS port is insufficient. Candidate is not a final bill of materials. Compare dedicated USB FIFO bridge with programmable firmware if it simpler/faster/cheaper; fixed vendor protocol may add host-driver effort.

Candidate FPGA-side link: 16-bit bidirectional MCU memory-mapped bus (e.g. FMC asynchronous window where supported), address selects RX/TX/status/control registers, byte strobes, read/write, chip-select, READY/WAIT or explicit FIFO credits, optional ready IRQ and reset. Restrict controller firmware to forwarding framed byte streams, DMA/buffering, enumeration and transport status; no vision computation. Burst/turnaround/width and wait timing depend on chosen MCU, FPGA timing and buffer design. A 16-bit bus delivering one accepted beat per 100 ns offers 20 MB/s ideal; actual DMA/cache/wait/turnaround overhead measured, not assumed. Link-layer budget ≥6 MB/s net HS; propose ≥12 MB/s internal application-payload benchmark before board commitment, so USB stack and bus are not tightly coupled bottlenecks. If MCU FMC/DMA implementation cannot meet rate while handling USB, evaluate dedicated FIFO or synchronous 8/16-bit interface; do not fabricate before passing prototype.

USB port: USB-C receptacle operating as USB2 device/UFP is selected candidate; CC pull-down configuration for device role, both connector orientations supported, VBUS detect and ESD protection, no PD/alternate-mode requirement. If host has Type-A port use compliant A-to-C cable. Exact CC resistors, VBUS sensing, protection component, USB VID/PID, connector shield termination and descriptor power attributes depend on USB/Type-C specification and selected controller. A PC and camera MCU never drive the same port concurrently. Board power input independent of host; VBUS is not the main board supply.

### 3.3 Configuration, clocks, memory and debug

- FPGA SRAM configuration requires nonvolatile bitstream storage; use vendor-supported serial/QSPI NOR if selected FPGA supports it. For Artix-7, UG470 lists SPI x1/x2/x4; do not assume octal SPI configuration. Compute minimum flash bits from exact generated bitstream + chosen update policy; mandatory independent JTAG access. Controller firmware storage sized separately.
- System reference oscillator connected to dedicated FPGA clock-capable pin; derive compute frequency with PLL/MMCM if necessary. Exact oscillator frequency, voltage, jitter, startup and timing budget from selected part, constraints and USB bridge interface; 50 MHz is an FPGA sizing assumption only.
- Base design uses on-chip FPGA RAM. Add external memory only with evidence capacity/ports/timing insufficient; if introduced, separately approve memory part/topology, bank VCCO/VREF, termination, controller IP, timing/skew and cost. No generic DDR length-matching requirement.
- FPGA JTAG connector with VREF/ground and vendor pin assignments, configuration reset/status test points, power-good LEDs/status, controller SWD or equivalent, UART debug only if helpful. Exposed debug interface must not be required for normal operation.

## 4. Power architecture and quantitative closure

P initial board power source: external regulated low-voltage DC, candidate 5 V input if final regulator/current/cable/drop estimates permit; no fixed adapter rating yet. Local conversion stages supply FPGA core, auxiliary, bank-specific I/O, USB controller/PHY, oscillator and flash; optional memory rails only if fitted. Rail voltage/ramp/order/tolerance are determined by exact selected part datasheets, not a legacy board design.

| Rail class | Load source | Voltage and current | Validation |
|---|---|---|---|
| VIN | Connector, protection path | O: supply/range/current incl peak | input protection, connector rating, cable droop |
| VCORE | FPGA internal logic/DSP/RAM per device requirements | O: exact voltage and startup/active peak | vendor power estimate with switching activity; scope and current |
| VAUX | FPGA auxiliary/config circuits | O | datasheet sequence and rail load |
| VIO banks | USB bridge, flash, GPIO, clocks | O per bank; voltage standards matched | legal I/O plan and worst switching |
| MCU/PHY | controller/PHY datasheet | O; may need multiple rails | USB link activity + dynamic load |
| Oscillator/flash | selected parts | O | startup, idle and active |
| Memory optional | external memory only if justified | O / N/A | vendor controller and power guide |

For each rail record: min/nom/max device voltage; min/max input; idle, estimated average and peak I; regulator current rating at worst temperature, efficiency and derating; output ripple/droop allowance; startup/inrush; sequencing and power-good; caps with effective C under DC bias/temp and tolerance; maximum absolute ratings are not acceptable normal operating targets. Proposed design reserve: regulator usable output current ≥1.25× estimated worst steady load (not a substitute for transient analysis); peak and inrush separately verified. Input power approximation P_in = sum(V_i I_i/η_i) for direct independent rails; for cascaded rails account each conversion loss once. Size input supply, protection and connector for measured peak plus margins. Example PDN target |Z(f)| ≤ ΔV_allow / ΔI_step for relevant bandwidth after reserving DC tolerance/ripple; use extracted board/regulator/package models when available. No numeric rail budgets can be validated without selected FPGA and workload activity.

Protection: input reverse-polarity/backfeed prevention as connector demands, current limiting/fusing sized to input/copper/connector, cap/inrush review, ESD on accessible interfaces, safe ground reference. Verify plugged host and board power off, board powered/host off, reset and brownout cases. Do not connect USB VBUS to local rail in a way that sources the host. Use current-limited supply during first power-on.

## 5. PCB layout, SI and PI constraints

### 5.1 Stackup and manufacturability

Candidate 6-layer starting topology (not released): L1 signal/components, L2 solid GND, L3 internal signal, L4 power, L5 solid GND, L6 signal/components. Require fabricator's actual symmetric manufacturable dielectric/copper cross-section, controlled-impedance geometries and BGA breakout feasibility. Each critical layer must reference continuous ground or demonstrate a close, effective return path; do not cross plane splits/voids. Adjust stack to 8 layers if FPGA package escape/PDN/routing density warrants; there is no mandatory legacy eight-layer stackup. Use minimum trace/space/drill/pad rules only from selected manufacturer and approved assembly rules. Prefer package pitch and via strategy compatible with affordable assembly; do not assume blind/buried vias or via-in-pad until quote.

| Net group | Constraint method | Required evidence |
|---|---|---|
| USB D+/D− | Nominal 90 Ω differential target as USB2 design basis, exact tolerance per USB spec/fab; paired routing with continuous GND, minimal stubs, symmetric transitions, low-capacitance protection per PHY guidance | controlled-impedance stack and trace solver; review return path/ESD, link testing |
| ULPI if used | Vendor timing/skew/loading based on actual 60 MHz PHY interface and edges; reference ground, short route; exact timing limits from PHY/MCU documents | source/setup/hold budget plus geometry review |
| FPGA parallel link | timing based on selected clock/edge, setup/hold, propagation and FPGA input/output constraints; matched only where timing requires; termination from SI model | timing worksheet, route review, bring-up stress |
| Reference/config clocks | constrain source/load, overshoot and return; keep away from noisy switch nodes; termination from vendor or model | clock design review, probe measurement where appropriate |
| Power/GND | planes/pours and via arrays dimensioned for DC current, voltage drop and transient impedance; place decoupling per device pin group, minimize loop inductance | estimated/actual load, PDN check and ripple measurement |

Do not substitute arbitrary mil length matching for actual timing budget. For a synchronous source-to-sink path derive max and min flight delays from clock period, transmitter tCO, receiver setup/hold, clock skew/jitter and reserve; includes package effects as relevant. Define timing constraints matching board topology. USB2 HS differential routing follows controller and PHY manufacturer layout guidance and fabricator rules; generic USB nominal impedance is not an eye diagram compliance claim.

### 5.2 Thermal and mechanical

Confirmed bench-top/shared prototyping instrument; no fixed dimensions or enclosure. Select board outline, keepouts, mounting holes, connector access and handling protection before layout freeze; proposed verification ambient 20–25 °C, establish device operating limits separately. Use heat paths through copper, thermal vias and vendor-approved heatsink if power estimates justify. Estimate junction temperature with applicable vendor thermal model, not universal θJA extrapolation. Measure board input power and case/ambient temperature in worst approved sustained workload; assess junction via calibrated die sensor or appropriate characterized method. No unverified temperature maximum or ambient range approved. Document thermally limiting part and safe test duration. Define portable mounting/protection for laboratory use; no field/environmental certification implied.

## 6. Cost and procurement controls

For quantity one populate a BOM table: refdes(s), qty, manufacturer full MPN, value/tolerance/package, distributor/quote date, per-unit USD, extended cost, alternates, stock, lead time, lifecycle and critical assembly concern. Sum components only; separate tables for bare board, assembly, programming/fixtures, development equipment, shipping/taxes, rework. Unpriced mandatory components are unknown, not zero. Require an explicit justification and owner acknowledgement before exceeding USD500; never knowingly exceed USD1,000 component ceiling. No historical quotes assumed.

## 7. Design freeze / bring-up checklist

| Gate | Required evidence (all before applicable release) |
|---|---|
| PCB-G1 architecture | selected exact FPGA/controller/PHY, host boards, proved USB/DMA bandwidth, reference workloads fit, expected rail power and tool availability |
| PCB-G2 schematic | complete pin map incl power/NC, voltage bank checks, configuration straps and flash capacity, reset/PGOOD, reference clocks, connector pinout/ESD, power-state truth table, annotated BOM with dated cost |
| PCB-G3 layout | manufacturer stackup/DRC, BGA escape reviewed, continuous return, USB impedance, timing worksheets, PDN/decoupling, mechanical/thermal clearance, assembly footprint/polarity |
| PCB-G4 manufacturing | ERC/DRC clean or reviewed waivers; Gerber/ODB++, drill, stack notes, BOM, pick/place, assembly drawings, schematic PDF, constraints and source version match; quote and budget closed |
| PCB-G5 bring-up | visual/continuity/resistance check unpowered; current-limited VIN and individual rail/sequence checks; JTAG ID and configuration; clock and reset; controller enumeration HS/FS; FPGA bus loopback; frame protocol; CV/NN models; sustained performance and thermal logging |
| PCB-G6 acceptance | actual BOM ledger, board serial/rev, test logs including hotplug/reset, rail margins, correct functions and performance targets, documented deviations |

Bring-up failure handling: stop after rail/current fault; identify block and log evidence. Do not attempt workload or connect MCU until power and reset are correct. Retain schematic, layout and firmware versions with all captures.

## 8. Reference hierarchy and outstanding information

- AMD [DS180 family overview](https://docs.amd.com/api/khub/documents/2LByHkO~nSZXcei2D55fTg/content), [UG483 PCB Design Guide](https://www.amd.com/content/dam/xilinx/support/documents/user_guides/ug483_7Series_PCB.pdf), [UG470 Configuration Guide](https://docs.amd.com/api/khub/documents/FOs3lXmlcWxBhTIFxVKyGA/content). Apply only if AMD 7-series part chosen.
- ST [AN4936 STM32H743/H753 USB comparison](https://www.st.com/resource/en/application_note/an4936-migration-of-microcontroller-applications-from-stm32f7-series-to-stm32h743753-line-stmicroelectronics.pdf), [DS12110 MCU data sheet](https://www.st.com/resource/en/datasheet/stm32h742xg.pdf). Candidate controller documentation, not final part definition.
- System sources S5–S9 for ESP host capability.
- Before PCB-G2: obtain current exact device datasheets, pinout/package files, power estimate, USB2 and current USB Type-C electrical specs, selected PHY layout guidance, clock/flash/regulator datasheets and reference circuits. Before PCB-G3: obtain actual fabricator stack/rules and assembly quote. These are explicit missing artifacts; no final rail voltages, component MPNs, trace geometries, dimensions or thermal limits have been fabricated as facts.
