Verilog RTL Design Practice (HDLBits)

My solutions to digital logic and RTL design problems from HDLBits, built as part of my preparation for core hardware and VLSI internships.

🎯 Design Philosophy

• Hardware-First Thinking: Every Verilog module (wire, assign, gates, buses, and flip-flops) is written as a description of physical digital hardware rather than sequential software.
• Synthesis-Ready RTL: Clean port declarations, explicit internal wire routing, and strict adherence to synthesizable Verilog constructs.
• Verified Designs: Every solution is validated against HDLBits' exhaustive testbenches and timing diagrams before being committed.

📊 Progress Tracker

• [x] Getting Started (2 / 2 uploaded)
• [x] Verilog Language — Basics (8 / 8 uploaded)
• [x] Verilog Language — Vectors (9 / 9 uploaded)
• [ ] Verilog Language — Modules: Hierarchy (In Progress)
• [ ] Verilog Language — Procedures & More Verilog Features
• [ ] Combinational Logic (Gates, Multiplexers, Arithmetic Circuits)
• [ ] Sequential Logic (Latches, Flip-Flops, Counters, FSMs)

📂 Uploaded Solutions


1. Getting Started


#	Problem Name	File	Hardware Description
01
	Getting Started	01_getting_started.v	Constant logic HIGH (1'b1) tie-off (VDD)
02
	Output Zero	02_output_zero.v	Constant logic LOW (1'b0) tie-off (GND)

1. Getting StartedExport to Sheets

2. Verilog Language — Basics


#	Problem Name	File	Hardware Description
03
	Simple Wire	03_simple_wire.v	Direct continuous wire routing (assign out = in)
04
	Four Wires	04_four_wires.v	Parallel point-to-point interconnect routing
05
	Inverter	05_not_gate.v	Bitwise NOT gate (~in)
06
	AND Gate	06_and_gate.v	2-input bitwise AND gate (a & b)
07
	NOR Gate	07_nor_gate.v	2-input bitwise NOR gate (~(a | b))
08
	XNOR Gate	08_xnor_gate.v	2-input bitwise XNOR equivalence gate (~(a ^ b))
09
	Declaring Wires	09_declaring_wires.v	Multi-stage AND-OR-NOT netlist using internal wire declarations
10
	7458 Chip	10_7458_chip.v	Behavioral/structural model of the 74LS58 Dual AND-OR IC

2. Verilog Language — BasicsExport to Sheets

3. Verilog Language — Vectors


#	Problem Name	File	Hardware Description
11
	Vectors	11_vectors.v	Multi-bit bus declaration ([2:0]) and individual bit slicing
12
	Vectors in More Detail	12_vector1.v	16-bit half-word splitting into upper and lower byte buses ([15:8], [7:0])
13
	Vector Part Select	13_vector2.v	32-bit byte-order reversal (endianness swap) using part-selects and concatenation
14
	Bitwise Operators	14_vectorgates.v	Bitwise OR (|) vs. logical OR (||) and multi-bit bus inversion
15
	Four-Input Gates	15_gates4.v	Unary reduction operators (&, |, ^) for wide multi-input logic gates
16
	Vector Concatenation Operator	16_vector3.v	Bus packing and splitting using the {} concatenation operator
17
	Vector Reversal 1	17_vectorr.v	Bit-order reversal of an 8-bit bus
18
	Replication Operator	18_vector4.v	Sign-extension of an 8-bit signed value to 32 bits ({{24{in[7]}}, in})
19
	More Replication	19_vector5.v	Pairwise 25-bit XNOR equality comparator array using replication and concatenation

3. Verilog Language — VectorsExport to Sheets

🛠️ Tools & Skills

• Language: Verilog HDL (IEEE 1364)
• Concepts: Combinational & Sequential Logic, Bus Routing, Bit Slicing/Replication, RTL Coding, Timing Diagram Verification
• Simulator: HDLBits Online Verification Environment
