This guide is intended to help you bring up a LUNA board you've built yourself. If you've received your board from Great Scott Gadgets, it should already be set up, and you shouldn't need to follow these steps.

## Prerequisites

* A LUNA board with a populated _Debug Controller_ microprocessor. This is the SAMD microprocessor located in the Debug section at the bottom of the board.
* A programmer capable of uploading firmware via SWD. Examples include the [Black Magic Probe](https://github.com/blacksphere/blackmagic); the [Segger J-Link](https://www.segger.com/products/debug-probes/j-link/), and many [OpenOCD compatible boards](http://openocd.org/doc/html/Debug-Adapter-Hardware.html).
* A toolchain capable of building binaries for Cortex-M0 processors, such as the [GNU Arm Embedded](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm) toolchain. If you're using Linux or macOS, you'll likely want to fetch this using a package manager; a suitable toolchain may be called something like `arm-none-eabi-gcc`.
* A DFU programming utility, such as [dfu-util](http://dfu-util.sourceforge.net/) or [pyfwup](https://github.com/usb-tools/pyfwup).

## Bring-up Process

The high-level process for bringing up your board is as follows:

1. Compile and upload the _Saturn-V_ bootloader, which allows Debug Controller to program itself.
2. Compile and upload the _Apollo_ Debug Controller firmware, which allows FPGA configuration & flashing; and provides debug interfaces for working with the FPGA.
3. Install the LUNA tools, and run through the self-test procedures to validate that your board is working.

## Saturn-V
