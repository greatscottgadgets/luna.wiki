This guide highlights the installation / setup process for the `luna` gateware library. It focuses on getting the Python module (and prerequisites) up and running.

## Prerequisites

* A working FPGA toolchain. We only officially support a toolchain composed of the [Project Trellis](https://github.com/SymbiFlow/prjtrellis) ECP5 tools, the [yosys](https://github.com/YosysHQ/yosys) synthesis suite, and the [NextPNR](https://github.com/YosysHQ/nextpnr) place-and-route tool. All of these tools should be built from `master`.