This guide highlights the installation / setup process for the `luna` gateware library. It focuses on getting the Python module (and prerequisites) up and running.

## Prerequisites

* Python 3.7, or later.
* A working FPGA toolchain. We only officially support a toolchain composed of the [Project Trellis](https://github.com/SymbiFlow/prjtrellis) ECP5 tools, the [yosys](https://github.com/YosysHQ/yosys) synthesis suite, and the [NextPNR](https://github.com/YosysHQ/nextpnr) place-and-route tool. All of these tools must be built from `master`.
* A working installation of [nMigen](https://github.com/nmigen/nmigen). Note that only the official toolchain from [@nmigen](https://github.com/nmigen) is supported; the [@m-labs](https://github.com/m-labs) derivative is not.

# Installation

Currently, the `luna` library is considered a "work-in-progress"; and thus it's assumed you'll want to use a local copy of `luna` for development.

The easiest way to set this up is to install the distribution in-place. From the root of the repo:

```sh
# Pull down our requirements.
pip3 install -r requirements.txt --user

# Install an "in-place" development copy.
python3 setup.py develop --user
```