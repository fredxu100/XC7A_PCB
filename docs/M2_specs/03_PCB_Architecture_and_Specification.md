# FPGA Vision Accelerator — PCB Architecture and Specification

**VPA-PCB-001 | Revision 0.3 | 2026-12-28**

High-level electrical architecture for the custom accelerator PCB. This document does not freeze individual components, electrical values or layout constraints.

## 1. Physical scope

The final design is a custom PCB with the FPGA itself soldered onto the board, not a carrier for a preassembled FPGA module. A development board will be used to validate the accelerator architecture first.

The component BOM target is $500, with a $1,000 ceiling if necessary. Bare PCB fabrication and assembly are tracked separately.

## 2. PCB block architecture

```text
External MCU or PC
       |
     USB
       |
USB controller / interface
       |
       v
     FPGA <------ Configuration flash
       ^                  (boot)
       |
 Reference clock

External power input
       |
 Power regulation
       +----> FPGA supply rails
       +----> USB / supporting circuitry

Programming and debug ----> FPGA / controller
```

This is the discussed functional partition. Exact USB, power, clocking and memory components have not been selected.

## 3. Major subsystems

| Subsystem | Purpose | Justification |
|---|---|---|
| FPGA | Implements CV, neural inference and result interpretation | Main accelerator |
| USB interface | Transfers images, configuration and computed results | Compatibility objective for hobbyist MCUs |
| Power input and regulation | Provide required supply rails to FPGA and supporting components | Necessary for reliable operation |
| Configuration flash | Store the FPGA configuration for power-up | Allows normal boot without reloading the bitstream manually |
| Clocking | Supply a reference clock to FPGA and other applicable circuitry | Supports synchronous digital operation |
| Programming and debug | FPGA programming, recovery and board bring-up | Enables development and electrical debugging |
| Working memory | Store frames, model data and intermediate values | On-chip RAM is the discussed first direction; external memory not yet required |

## 4. Communication

The working architecture is a USB high-speed-capable accelerator device with full-speed compatibility. The MCU or PC acts as the host. The same communication path can return results to the MCU.

A USB controller/bridge is the discussed way to separate USB communication from FPGA compute. The exact controller, connection to the FPGA, USB class, connector, and host board are open.

## 5. PCB design considerations

The board will need to address FPGA power distribution, configuration, pin and I/O-bank compatibility, clocking, USB signal integrity, decoupling, thermal management and programming/debug access. These requirements depend on the actual selected components.

No specific PCB layer count, rail voltage/current, trace-length constraint, impedance tolerance, package, regulator, or thermal limit is finalized.

## 6. Open decisions

- Exact FPGA device and package
- USB controller/bridge and host compatibility
- Whether any external memory or additional control processor is needed
- Power source, supply rails, regulators and clocks
- PCB size, stackup, routing and manufacturing requirements

The previous Hailo-8/PCIe board is historical context, not a component or interface requirement for this new accelerator.
