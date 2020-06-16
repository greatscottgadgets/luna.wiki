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

 * The primary VID/PID pair (`16d0:05a5`) should only be used on boards acting as LUNA devices (e.g. running the LUNA software/firmware/gateware/etc). This helps to avoid confusing the host drivers, which use the VID/PID as their hint that there's a LUNA device to talk to.
   * A secondary PID is provided explicitly for your experiments (`16d0:0f3b`). We want you to be able to use LUNA to experiment with USB -- and this VID+PID should provide a good sandbox that won't interfere with your other USB devices.
 * The primary VID/PID may not be the final ones used on production devices. It may be desirable to e.g. request an OpenMoko VID/PID to be more consistent with other GSG products.