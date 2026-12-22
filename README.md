# 3-Bit Synchronous Up/Down Counter using Verilog HDL

## 📌 Project Overview

This project implements a **3-Bit Synchronous Up/Down Counter** using Verilog HDL.

A synchronous up/down counter is a sequential logic circuit that counts in both upward and downward directions. All flip-flops are triggered by the same clock signal, ensuring that the counter changes its state simultaneously on every active clock edge.

The counter is designed using **T Flip-Flop logic** and verified through testbench simulation using **Xilinx Vivado 2025.2**.

## 🎯 Project Objectives

- Design a 3-bit synchronous up/down counter using Verilog HDL.
- Understand the working principle of synchronous counters.
- Implement up-counting and down-counting operations.
- Understand T Flip-Flop toggle logic.
- Implement a synchronous reset.
- Verify the design using a Verilog testbench.
- Analyze simulation waveforms in Vivado.

## ⚙️ Features

- 3-bit counter with 8 possible states.
- Synchronous up-counting operation.
- Synchronous down-counting operation.
- Active-high synchronous reset.
- Common clock for all flip-flops.
- Designed using T Flip-Flop logic.
- Testbench-based functional verification.

## 🔌 Input and Output Description

| Signal | Direction | Width | Description                   |
| ------ | --------- | ----- | ----------------------------- |
| `clk`  | Input     | 1-bit | Clock signal                  |
| `rst`  | Input     | 1-bit | Active-high synchronous reset |
| `m`    | Input     | 1-bit | Counting direction control    |
| `Q`    | Output    | 3-bit | Counter output                |

### Counting Direction

| `m` | Operation     |
| --- | ------------- |
| 0   | Up Counting   |
| 1   | Down Counting |

## 📊 Counting Sequence

### Up Counting (`m = 0`)

| Clock Pulse | Output (Q) |
| ----------- | ---------- |
| Initial     | 000        |
| 1           | 001        |
| 2           | 010        |
| 3           | 011        |
| 4           | 100        |
| 5           | 101        |
| 6           | 110        |
| 7           | 111        |
| 8           | 000        |

### Down Counting (`m = 1`)

| Clock Pulse | Output (Q) |
| ----------- | ---------- |
| Initial     | 000        |
| 1           | 111        |
| 2           | 110        |
| 3           | 101        |
| 4           | 100        |
| 5           | 011        |
| 6           | 010        |
| 7           | 001        |
| 8           | 000        |

**Note:** The counter has 8 states because it is a 3-bit counter. It automatically wraps around after reaching its maximum or minimum value.

## 🧠 Working Principle

The counter uses three T Flip-Flops to store its 3-bit output.

A T Flip-Flop changes its output when its toggle input is HIGH and maintains its previous state when the toggle input is LOW.

The toggle inputs are:

- `T0 = 1`
- `T1 = Q[0] XOR m`
- `T2 = (~m & Q[1] & Q[0]) | (m & ~Q[1] & ~Q[0])`

The counter changes its state on every positive edge of the clock signal.

When `rst = 1`, the counter output is synchronously reset to `000`.

## 💻 RTL Design

The design is implemented using Verilog HDL with:

- `always @(posedge clk)` for sequential logic.
- `if-else` conditions for reset and counting control.
- XOR operations for T Flip-Flop toggle logic.
- Continuous assignments using `assign` statements.

## 🧪 Testbench and Verification

A Verilog testbench is used to verify the counter's functionality.

The testbench checks:

- Synchronous reset operation.
- Up-counting sequence.
- Down-counting sequence.
- Clock-based state transitions.
- Correct counter output.

## 📈 Simulation Results

The design was simulated using **Xilinx Vivado 2025.2**.

The simulation waveform demonstrates the synchronous reset, up-counting, and down-counting operations.

### Simulation Waveform

\<p align="center">   \<a href="[https://github.com/subhashsingh-ece/syncronous_3_bit-up-down-counter/blob/935a054512bcc46f678e79ed7f7660013be981a5/Screenshot%202026-12-22%20095710.png](https://github.com/subhashsingh-ece/syncronous_3_bit-up-down-counter/blob/935a054512bcc46f678e79ed7f7660013be981a5/Screenshot%202026-12-22%20095710.png)">     \<img src="[https://raw.githubusercontent.com/subhashsingh-ece/syncronous_3_bit-up-down-counter/935a054512bcc46f678e79ed7f7660013be981a5/Screenshot%202026-12-22%20095710.png](https://raw.githubusercontent.com/subhashsingh-ece/syncronous_3_bit-up-down-counter/935a054512bcc46f678e79ed7f7660013be981a5/Screenshot%202026-12-22%20095710.png)" alt="3-Bit Synchronous Up Down Counter Simulation Waveform" width="800">   \</a> \</p>

[**View Simulation Screenshot on GitHub**](https://github.com/subhashsingh-ece/syncronous_3_bit-up-down-counter/commit/935a054512bcc46f678e79ed7f7660013be981a5#diff-6d9432c1c47d9aa6a8621e7c4047c144945e624f8626170173b15796c4440f13)

## 🛠️ Tools and Technologies Used

- **HDL:** Verilog HDL
- **Design Methodology:** RTL / Behavioral Design with T Flip-Flop logic
- **Simulation Tool:** Xilinx Vivado 2025.2
- **Verification:** Verilog Testbench
- **Concepts:** Digital Electronics, Sequential Logic, Counters, Flip-Flops

## 📚 Key Learning Outcomes

Through this project, I strengthened my understanding of:

- Sequential circuit design.
- Synchronous counters.
- Up and down counting operations.
- T Flip-Flop working principles.
- Clock and reset operations.
- Verilog RTL coding.
- Testbench development.
- Simulation waveform analysis.

## 🚀 Future Improvements

- Design a 4-bit synchronous up/down counter.
- Implement an asynchronous reset version.
- Explore different counter architectures.
- Implement the design on an FPGA board.

## 👨‍💻 Author

**B.Tech Electronics and Communication Engineering Student**

Areas of Interest:

- VLSI Design
- RTL Design
- Verilog HDL
- Digital Electronics
- ASIC Design
- FPGA Design

---

⭐ If you find this project useful, feel free to star the repository!
