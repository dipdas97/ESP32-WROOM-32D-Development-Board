# ESP32-WROOM-32D Development Board

A development and peripheral breakout PCB designed in KiCad around the **ESP32-WROOM-32D** (`U4`) module, featuring an onboard 12V-to-3.3V buck power supply, Micro-USB to UART bridge, display interfaces, and standard bus headers.

## Circuit & Subsystem Overview
- **MCU & USB-UART Bridge:** **ESP32-WROOM-32D** (`U4`) paired with a **CH340C** (`U2`) USB-to-UART converter (`J4` Micro-USB 2.0) and auto-reset/boot lines (`ESP_EN/RST`, `ESP_GPIO_0`)
- **Power Supply:** `+12V` input (`J3`) regulated down to `3V3` via an **LM2596S-3.3** (`U1`) buck converter with bulk/decoupling capacitors, plus a `V_3.8V` output header (`J7`) and power LED indicators
- **Displays & Expansion Buses:**
  - `16x2 LCD` interface (`J12`) and single-digit `7-Segment LED` display (`U3`) with current-limiting resistors (`R6`–`R12`)
  - `VSPI` header (`J5`), `I2C` header (`J6`) with `4.7K` pull-ups (`R13`, `R14`), `UART` header (`J1`), and GPIO headers (`J8`, `J16`, `J17`) with UART/status LEDs (`D4`, `D5`)

## Repository Files
- `*.kicad_pro`, `*.kicad_sch`, `*.kicad_pcb` — KiCad project, schematic, and PCB layout files
- `*.gbr` — Gerber fabrication files (`F_Cu`, `B_Cu`, `F_Mask`, `B_Mask`, `F_Silkscreen`, `B_Silkscreen`, `Edge_Cuts`)
- `*.drl` & `*.gbrjob` — Drill and Gerber job files

## Status
- Schematic and PCB files organized for GitHub (excluding `*.lck`, `*.kicad_prl`, and `*_Paste.gbr`).
