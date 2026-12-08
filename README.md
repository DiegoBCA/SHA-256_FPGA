# SHA-256 on FPGA with UART Integrity Verification

A Verilog implementation of a hardware SHA-256 accelerator deployed across two **DE10-Lite (Intel MAX 10)** boards communicating over **UART** to verify data integrity in real time.

---

## 📋 Overview

This project implements the **SHA-256** cryptographic hash algorithm directly in programmable logic (FPGA), without an external processor. The system is split across two FPGAs:

| FPGA | Role | Top Module |
|------|------|------------|
| **Transmitter (TX)** | Computes the SHA-256 hash of the switch input data and transmits it over UART | `fpga_tx_top.v` |
| **Receiver (RX)** | Receives the data + hash, recomputes SHA-256, and verifies integrity | `fpga_rx_top.v` |

The full workflow verifies that an 8-bit data byte was not altered during serial transmission, lighting a **green LED** on a successful match or a **red LED** on a mismatch.

---

## 🗂️ Project Structure

```
sha256/
├── README.md
├── src/
│   ├── sha256_core.v     # SHA-256 core (finite state machine, 67 cycles)
│   ├── uart_tx.v         # 8N1 UART transmitter
│   ├── uart_rx.v         # 8N1 UART receiver
│   ├── fpga_tx_top.v     # Transmitter FPGA top-level
│   └── fpga_rx_top.v     # Receiver FPGA top-level
├── docs/
│   └── diagramas_latex.tex
└── backup/
    └── sha256.zip
```

---

## ⚙️ Architecture

### SHA-256 Core (`sha256_core.v`)

Implements the **FIPS 180-4** standard for 32-bit messages with the following features:

- **Automatic padding**: Generates the 512-bit message block per the SHA-256 specification (32-bit data + `1` bit + zero padding + 64-bit length).
- **16-word sliding window**: Optimizes register usage by avoiding storage of all 64 message schedule words.
- **67 computation cycles**: 1 `LOAD` cycle + 64 compression rounds + 1 `DONE` cycle.
- **4-state FSM**: `IDLE → LOAD → RUN → DONE`.

```
Inputs:   clk, rst, start, data_in[31:0]
Outputs:  hash_out[255:0], done
```

**Implemented SHA-256 functions:**

| Function | Description |
|----------|-------------|
| `SIG0` | Σ₀(a) = ROTR²(a) ⊕ ROTR¹³(a) ⊕ ROTR²²(a) |
| `SIG1` | Σ₁(e) = ROTR⁶(e) ⊕ ROTR¹¹(e) ⊕ ROTR²⁵(e) |
| `Ch`   | Choice: (e & f) ⊕ (~e & g) |
| `Maj`  | Majority: (a & b) ⊕ (a & c) ⊕ (b & c) |

---

### UART Transmitter (`uart_tx.v`)

Configurable **8N1** transmitter:

- **Parameters**: `CLK_FREQ` (default 50 MHz) and `BAUD_RATE` (default 115,200 bps).
- Transmits bits **LSB first**.
- `busy` signal remains asserted throughout transmission.
- State machine: `IDLE → START → DATA → STOP`.

---

### UART Receiver (`uart_rx.v`)

Configurable **8N1** receiver with a 2-stage synchronizer to prevent metastability:

- Falling-edge detection for the start bit.
- Bit sampling at the **center of the bit** (`HALF_TICKS`).
- Single-cycle `valid` pulse when a valid byte is received.
- Discards frames with an invalid stop bit.

---

### Transmitter FPGA Top (`fpga_tx_top.v`)

Operation flow on button press:

```
Button pressed
    └─► Starts SHA-256 with switch input (SW[7:0])
            └─► SHA done: packs 33-byte frame [data | hash[255:0]]
                    └─► Transmits byte by byte over UART (115,200 bps)
                            └─► LED_BUSY stays ON for 0.5 s → IDLE
```

**Button detection**: 3-stage synchronizer + falling-edge detector for clean triggering.

**Transmission frame (33 bytes):**
```
[byte 0]      : Original data (SW[7:0])
[bytes 1..32] : SHA-256 hash (256 bits, big-endian)
```

---

### Receiver FPGA Top (`fpga_rx_top.v`)

Operation flow upon receiving a complete frame:

```
Receives 33 bytes over UART
    └─► Extracts data[7:0] and received_hash[255:0]
            └─► Recomputes SHA-256(data)
                    └─► Compares recomputed hash vs. received hash
                            ├─► Match    → LED_OK = 1 ✅
                            └─► Mismatch → LED_OK = 0 ❌
```

**40 ms timeout**: Automatically resets the receive buffer if transmission is interrupted to prevent lockups.

**7-segment display (HEX0/HEX1)**: Displays the received byte counter (`rx_count`) in hexadecimal for diagnostics.

---

## 🔌 Hardware Connections

| Signal | TX FPGA | RX FPGA |
|--------|---------|---------|
| UART TX → RX | `GPIO_OUT[0]` | `GPIO_IN[0]` |
| Common GND | GND | GND |
| Clock | 50 MHz (MAX10_CLK1_50) | 50 MHz (MAX10_CLK1_50) |
| Reset | KEY[0] (active low) | KEY[0] (active low) |
| Input data | SW[7:0] | — |
| Send button | KEY[1] (active low) | — |
| Busy LED | LEDR[0] | — |
| OK LED | — | LEDR[0] (green) |
| Error LED | — | LEDR[1] (red) |
| Diagnostic 7-seg | — | HEX0, HEX1 |

---

## 🚀 Synthesis & Implementation

### Requirements

- **Software**: Intel Quartus Prime (Lite Edition or higher)
- **Board**: DE10-Lite (Intel MAX 10 FPGA — 10M50DAF484C7G)
- **Programmer**: USB-Blaster

### Steps

1. Open Quartus Prime and create a new project.
2. Add all `.v` files from `src/` to the project.
3. Select device `10M50DAF484C7G`.
4. Assign pins according to the hardware connections table and the DE10-Lite Pin Planner.
5. Compile (`Processing → Start Compilation`).
6. Program each FPGA with its corresponding `.sof` file.

---

## 📊 Estimated Hardware Resources

| Resource | Estimate |
|----------|----------|
| LEs (Logic Elements) | ~800–1,200 |
| Registers | ~400–600 |
| Maximum frequency | > 50 MHz |
| SHA-256 latency | 67 cycles (~1.34 µs @ 50 MHz) |
| UART baud rate | 115,200 bps |
| Transmission time | ~2.9 ms (33 bytes × 86.8 µs/byte) |

---

## 🧪 Verification

You can verify the generated hash using Python:

```python
import hashlib
import struct

data = 0x42  # Switch value, e.g., SW = 0b01000010

# SHA-256 of a 32-bit unsigned integer (big-endian, matching hardware padding)
data_bytes = struct.pack('>I', data)  # 4 big-endian bytes
digest = hashlib.sha256(data_bytes).hexdigest()
print(f"SHA-256(0x{data:08X}) = {digest}")
```

---

## 👥 Authors

Academic project developed for the **Embedded Systems** course — Universidad de las Américas Puebla (UDLAP).

---

## 📄 License

This project is intended for academic use. Please contact the authors before reusing the code.
