# Verilog-HDLBits-Solutions

### Verilog RTL Design Practice (HDLBits)
My solutions to digital logic and RTL design problems from [HDLBits](https://hdlbits.01xz.net/), built as part of my preparation for core hardware and VLSI internships.

---

## 🎯 Design Philosophy
* **Hardware-First Thinking:** Every Verilog module (`wire`, `assign`, gates, buses, and flip-flops) is written as a description of physical digital hardware rather than sequential software.
* **Synthesis-Ready RTL:** Clean port declarations, explicit internal wire routing, and strict adherence to synthesizable Verilog constructs.
* **Verified Designs:** Every solution is validated against HDLBits' exhaustive testbenches and timing diagrams before being committed.

---

## 📊 Progress Tracker
- [x] **Getting Started** (2 / 2 uploaded)
- [x] **Verilog Language — Basics** (8 / 8 uploaded)
- [ ] **Verilog Language — Vectors** *(In Progress)*
- [ ] **Verilog Language — Modules: Hierarchy**
- [ ] **Verilog Language — Procedures & More Verilog Features**
- [ ] **Combinational Logic** *(Gates, Multiplexers, Arithmetic Circuits)*
- [ ] **Sequential Logic** *(Latches, Flip-Flops, Counters, FSMs)*

---

## 📂 Uploaded Solutions

### 1. Getting Started
| # | Problem Name | File | Hardware Description |
| :-: | :--- | :--- | :--- |
| 01 | **Getting Started** | [`01_getting_started.v`](./01_getting_started.v) | Constant logic HIGH (`1'b1`) tie-off (`VDD`) |
| 02 | **Output Zero** | [`02_output_zero.v`](./02_output_zero.v) | Constant logic LOW (`1'b0`) tie-off (`GND`) |

### 2. Verilog Language — Basics
| # | Problem Name | File | Hardware Description |
| :-: | :--- | :--- | :--- |
| 03 | **Simple Wire** | [`03_simple_wire.v`](./03_simple_wire.v) | Direct continuous wire routing (`assign out = in`) |
| 04 | **Four Wires** | [`04_four_wires.v`](./04_four_wires.v) | Parallel point-to-point interconnect routing |
| 05 | **Inverter** | [`05_not_gate.v`](./05_not_gate.v) | Bitwise NOT gate (`~in`) |
| 06 | **AND Gate** | [`06_and_gate.v`](./06_and_gate.v) | 2-input bitwise AND gate (`a & b`) |
| 07 | **NOR Gate** | [`07_nor_gate.v`](./07_nor_gate.v) | 2-input bitwise NOR gate (`~(a | b)`) |
| 08 | **XNOR Gate** | [`08_xnor_gate.v`](./08_xnor_gate.v) | 2-input bitwise XNOR equivalence gate (`~(a ^ b)`) |
| 09 | **Declaring Wires** | [`09_declaring_wires.v`](./09_declaring_wires.v) | Multi-stage AND-OR-NOT netlist using internal `wire` declarations |
| 10 | **7458 Chip** | [`10_7458_chip.v`](./10_7458_chip.v) | Behavioral/structural model of the 74LS58 Dual AND-OR IC |

---

## 🛠️ Tools & Skills
- **Language:** Verilog HDL (IEEE 1364)
- **Concepts:** Combinational & Sequential Logic, RTL Coding, Timing Diagram Verification
- **Simulator:** HDLBits Online Verification Environment
