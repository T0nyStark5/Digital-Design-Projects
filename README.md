# Digital Design Projects

A collection of my Digital Design and Hardware Design practice projects using **LTSpice**, **Verilog HDL**, and **iVerilog**.

This repository contains:
- LTSpice-based logic circuit designs
- Verilog HDL assignments
- Testbenches and simulation outputs
- Practice implementations for Digital Electronics concepts

---

# Repository Structure

```text
Projects/
│
├── LT Spice/
│   │
│   ├── Designs and TestBenches/
│   │   ├── 4_bit_prime_checker.asc
│   │   ├── 4_bit_prime_checker.asy
│   │   ├── testbench_4_bit_prime_checker.asc
│   │   ├── testbench_4_bit_prime_checker.asy
│   │   └── 4_BIT_PRIME_CHECKER.pdf
│
├── Verilog/
│   ├── Problems_On_Verilog.pdf
│   └── Solutions.pdf
```

---

# LTSpice Project

## 4-Bit Prime Checker

A combinational logic circuit designed using LTSpice that checks whether a given 4-bit binary input represents a prime number.

### Features
- Designed using digital logic gates
- Includes testbench simulation
- Truth-table verified
- LTSpice schematic and symbol files included
- PDF documentation available

### Files
| File | Description |
|------|-------------|
| `4_bit_prime_checker.asc` | Main LTSpice schematic |
| `4_bit_prime_checker.asy` | Symbol file |
| `testbench_4_bit_prime_checker.asc` | Testbench schematic |
| `testbench_4_bit_prime_checker.asy` | Testbench symbol |
| `4_BIT_PRIME_CHECKER.pdf` | Project documentation |

---

# Verilog Assignments

This section contains Verilog HDL practice assignments implemented and simulated using **iVerilog**.

## Topics Covered

- Full Adder
- Magnitude Comparator
- Logic Function Implementation
- Adjacent One Checker
- Finite State Machine (FSM)

The repository includes:
- Assignment questions
- Verilog module implementations
- Testbenches
- Simulation outputs

---

# Tools Used

- LTSpice
- Verilog HDL
- iVerilog
- GTKWave

---

# Running Verilog Simulations

## Compile

```bash
iverilog -o output module.v testbench.v
```

## Run

```bash
vvp output
```

## Open Waveform

```bash
gtkwave dump.vcd
```

---

# Purpose of This Repository

This repository is maintained to:
- Practice Digital Design concepts
- Learn Verilog HDL
- Explore hardware simulation workflows
- Build a structured VLSI/Digital Design portfolio
- Document academic and personal hardware projects



# Author

## Shudharshan A
## Pravin Kumar V
## Vinay P Ramesh
## Santhosh Kiran 

Electronics and Communication Engineering (ECE)

Areas of Interest:
- Digital Design
- Verilog HDL
- VLSI Design
- FPGA Development
- Backend Physical Design
- Hardware Simulation
