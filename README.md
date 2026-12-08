# Simon Says on FPGA with RISC-V Processor

A 100% hardware (VHDL) implementation of the **Simon Says** game for the **PYNQ-Z1 (Zynq XC7Z020)** board, integrating a **single-cycle RISC-V processor** as a score counter and a **16×2 LCD controller (HD44780)** in 4-bit mode.

---

## Project Structure

```
simon_says/
├── README.md
├── src/
│   ├── simon_says_top.vhd      # Top-level module (synchronizers, latches, interconnection)
│   ├── divisor_reloj.vhd       # Clock divider: 125 MHz -> 1 Hz
│   ├── fsm_simon.vhd           # Game finite state machine (8 states, 16 levels)
│   ├── lcd_controller.vhd      # HD44780 16×2 controller in 4-bit mode with BCD conversion
│   └── riscv/
│       ├── riscv_single_abc.vhd # Single-cycle RISC-V processor (score accumulator)
│       ├── pc.vhd               # Program Counter
│       ├── rom.vhd              # Instruction memory (add x4, x4, x31)
│       ├── control_unit.vhd     # R-type control unit
│       ├── ram.vhd              # Register File with reset
│       └── alu.vhd              # 32-bit ALU (addition and multiplication)
├── constraints/
│   └── simon_zynq.xdc          # Pin mapping and timing constraints (PYNQ-Z1)
└── docs/
    └── presentacion.html       # Interactive project presentation
```

---

## Architecture

1. **Clock Divider (`divisor_reloj`)**: Divides the PYNQ-Z1 125 MHz clock down to exactly 1 Hz (`LIMITE = 62,499,999`).
2. **Game FSM (`fsm_simon`)**: Controls the random sequence of up to 16 colors across 8 states (`IDLE`, `ADD_COLOR`, `SHOW_SEQ`, `BLANK`, `WAIT_INPUT`, `CHECK_INPUT`, `SUCCESS`, `FAIL`).
3. **RISC-V Processor (`riscv_single_abc`)**: Continuously executes `add x4, x4, x31` (`0x01F20233`). An I/O multiplexer injects the single-cycle `puntos_in` pulse into `x31` whenever the player matches a color, accumulating the score in `x4`.
4. **LCD Controller (`lcd_controller`)**: Initializes the HD44780 display in 4-bit mode, converts the 8-bit score into 3 BCD/ASCII digits, and continuously refreshes the screen (`Simon Says / Pts: XXX` or `GAME OVER / Score: XXX`).

---

## Pin Mapping (PYNQ-Z1)

| Signal | Pin(s) | Location |
|--------|--------|----------|
| `CLK_125` | `H16` | Onboard 125 MHz oscillator |
| `BTN[0..3]` | `D19, D20, L20, L19` | Onboard buttons (colors) |
| `LEDR[0..3]` | `R14, P14, N16, M14` | Onboard LEDs |
| `RST_EXT` | `W14` | Pmod JB pin 1 |
| `ENT_EXT` | `Y14` | Pmod JB pin 2 |
| `LED_EXT[0..3]` | `T11, T10, V16, W16` | Pmod JB pins 3, 4, 7, 8 |
| `LCD_RS`, `LCD_E` | `Y18, Y19` | Pmod JA pins 1, 2 |
| `LCD_DB[0..3]` | `Y16, Y17, U18, U19` | Pmod JA pins 3, 4, 7, 8 (D4–D7) |

---

## Synthesis (Vivado)

1. Create an RTL project in Vivado targeting the **PYNQ-Z1** board (`xc7z020clg400-1`).
2. Add all `.vhd` files from `src/` and `src/riscv/`.
3. Set `simon_says_top` as the top-level module.
4. Add `constraints/simon_zynq.xdc` as the constraints file.
5. Run *Synthesis*, *Implementation*, and *Generate Bitstream*.

---

## Course

Embedded Systems — Universidad de las Américas Puebla (UDLAP).
