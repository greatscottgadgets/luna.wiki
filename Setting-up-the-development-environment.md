This guide highlights the installation / setup process for the `luna` gateware library. It focuses on getting the Python module (and prerequisites) up and running.

## Prerequisites

* A working FPGA toolchain. We only officially support a toolchain composed of the [Project Trellis](https://github.com/SymbiFlow/prjtrellis) ECP5 tools, the [yosys](https://github.com/YosysHQ/yosys) synthesis suite, and the [NextPNR](https://github.com/YosysHQ/nextpnr) place-and-route tool. All of these tools must be built from `master`.
* A working installation of [nMigen](https://github.com/nmigen/nmigen). Note that only the official toolchain from @nmigen is supported; the @m-labs derivative is not.