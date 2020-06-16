The following USB Vendor ID (VID)/ Product ID (PID) pairs are currently allocated for LUNA projects:

Vendor ID | Product ID | Purpose                   | Source
----------|------------|---------------------------|----------
  1D50    |    615C    | "Apollo" Debug Controller | OpenMoko project
  1D50    |    615B    | Primary VID/PID           | OpenMoko project
  16D0    |    05A5    | LUNA-Compatible Hardware  | Kate (@ktemkin)'s "pid-sublet" allocations
  16D0    |    0F3B    | General experiments       | Kate (@ktemkin)'s "pid-sublet" allocations


The following legacy Vendor ID / Product IDs are used on older firmware + gateware.

Vendor ID | Product ID | Purpose             | Source
----------|------------|---------------------|----------
  16D0    |    05A5    | Primary VID/PID     | Kate (@ktemkin)'s "pid-sublet" allocations
  16D0    |    0F3B    | General experiments | Kate (@ktemkin)'s "pid-sublet" allocations


Some notes:

 * The primary VID/PID pair (`1d50:615b`) should only be used on boards acting as LUNA devices (e.g. using LUNA hardware and running the LUNA software/firmware/gateware/etc). This helps to avoid confusing the host drivers, which use the VID/PID as their hint that there's a LUNA device to talk to.
   * A secondary PID (`16d0:05a5`) is provided for LUNA-compatible boards that want to interoperate with the LUNA host-side stack (i.e. boards running the the LUNA software/firmware/gateware/etc). This is also used by legacy LUNA firmware on official boards.
   * A secondary PID is provided explicitly for your experiments (`16d0:0f3b`). We want you to be able to use LUNA to experiment with USB -- and this VID+PID should provide a good sandbox that won't interfere with your other USB devices.