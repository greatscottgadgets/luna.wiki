This page documents the various test status of each of the major hardware features of each LUNA revision.

Notation | Meaning
---------|--------
✅       | PASS
✔️        | PASS with warnings or minor fixes in [[Hardware Changes]] (ECNs)
✖️        | FAIL, but can pass with plausible mods in [[Hardware Changes]] (ECNs)
❌       | FAIL
⏳       | partially tested; no fails *yet*
|        | untested

## Major Components / Basic Functionality ("smoke tests")

Component                | r0.1 | r0.2 | r0.3 | General Criteria
-------------------------|------|------|------|-----------------
Voltage Rails            | ✔️    | ✔️    | ✔️    | 5V or'ing, 3V3 reg, 2V5 reg, 1V8 reg, 1V1 reg
debug uC                 | ✅   | ✅   |  ✅   | can configure FPGA over USB
FPGA                     | ✅   | ✅   |  ✅   | can be configured and drive I/O
SPI flash                | ✅   | ✅   |      | can be flashed, and can be used by FPGA for MSPI config
Host USB                 | ✅   | ✅   |   ✅   | ULPI PHY can communicate correctly and detect USB events
Sideband USB (uC)        | ✅   | ✅   |   ✅   | uC can communicate over USB and load firmware/gateware
Sideband USB (PHY)       | ✅   | ✅   |   ✅   | FPGA can grab the USB lines and use them for its USB PHY
Target USB               | ✅   | ✅   |   ✅   | ULPI PHY can communicate correctly and detect USB events
RAM                      | ✅   | ✅   |   ✅   | can communicate and issue commands to the DRAM module
I/O                      | ✔️    | ✅   |  ✅    | buttons, leds, user I/O
60 MHz Oscillator        | ✔️    | ✔️    | ✅    | produces stable output for reliable USB operation
Target load switch       | ✔️    | ✔️    |     | can provide power to target port(s) and switch it off
Pass-through load switch | ✔️    | ✔️    | ⏳    | can pass power from J4 to J3 and switch it off
