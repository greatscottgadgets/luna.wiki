LUNA is very much a work in progress, with each revision attempting to improve on previous ones. This document lists the changes in each produced revision, and any fixes needed to make a given revision fully functional.


## Revision 0.3

This is the most recent revision of LUNA. It has not yet been fully tested.

### Issues and Fixes

* :warning: The board can be powered by the Sideband port but not the Host port in some cases. This appears to be due to the FPGA loading the CC pins just enough to pull the Rd resistance out of spec.
  * __Workaround__: Use a Type-A to Type-C cable instead of a Type-C to Type-C cable.
  * __Possible Fix__: Replace Rd resistors (R32, R33, and possibly R34, R35, R36, and R37) with 5.49k±1% resistors.


## Revision 0.2+

Revisions between `r0.2` and `r0.3` change the following:

   * Micro-B USB connectors are replaced with Type-C.
   * User I/O connections are greatly expanded and include two unpopulated Pmod connectors.
   * The recovery mode (RVM) button is removed.
   * The ATSAMD21 debug microcontroller is replaced with ATSAMD11.
   * An additional load switch provides VBUS output on the Target Type-C port.
   * The 1.8 V supply is eliminated with new HyperRAM operating at 3.3 V.
   * The 60 MHz oscillator (Y1) is replaced, fixing the jitter issue.
   * The 3V3 regulator (U3) is replaced, reducing ripple.
   * Pass-through mode leakage is fixed by changing resistors.


## Revision 0.2

Currently, there are no major issues with `r0.2` of LUNA. This is the most up-to-date hardware that has been fully tested.

### Issues and Fixes

* :warning: The 60 MHz oscillator (Y1) appears to have too much jitter for the USB PHYs. This can result in failures of sustained USB transfers.
  * __Fix__: Replace Y1 with SIT1602BC-73-33E-60.000000E.
* :warning: The 3V3 regulator (U3) can produce 200 mV (peak to peak) or more of ripple; while not observed, it's possible this may be enough to affect functional behavior.
  * __Fix__: Remove the bypass capacitor (C52).
* :warning: While powered down in pass-through mode (with power passing from a host connected to J4, through LUNA, to a device connected to J3), load switches U1 and U12 can oscillate, causing a small amount of current leakage. The FPGA LEDs (D2-D7) dimly illuminate.
  * __Fix__: Change resistors R1 and R2 from 10K to 2.2K.


## Revision 0.1+

Revisions between `r0.1` and `r0.2` are compatible with `r0.1` hardware, but fix the following:

   * The regulator pin-out is corrected; no modifications are required for all voltage rails to function.
   * The LED symbols are corrected in the schematic.
   * The word 'multitool' is now spelled correctly.


## Revision 0.1

The first-produced LUNA hardware. 

### Issues and Fixes

* :bangbang: The pinout for the primary 1V1 regulator (U4) was captured incorrectly. Pin 5 (NC) was improperly indicated as the regulator's output, rather than Pin 4 (VOUT). 
  * __Fix__: Pin 5 (NC) does not appear to have an internal bond-wire, and accordingly it should be safe to simply bridge pins 4 and 5 to properly connect VOUT to the 1V1 rail. This can be accomplished readily with a 0402 0R resistor. 
* :warning: The symbols for the FPGA-attached LEDs were captured backwards in the schematic.
  * __Fix__: Place the LEDs according to the silkscreen; they should be placed 180-degrees from the schematic orientation.
* :warning: The 60 MHz oscillator (Y1) appears to have too much jitter for the USB PHYs. This can result in failures of sustained USB transfers.
  * __Fix__: Replace Y1 with SIT1602BC-73-33E-60.000000E.
* :warning: The 3V3 regulator (U3) can produce 200 mV (peak to peak) or more of ripple that may be enough to affect functional behavior.
  * __Fix__: Remove the bypass capacitor (C52).
* :-1: The silkscreen incorrectly refers to LUNA as a USB hacking "mutitool".
  * __Fix__: Let your brain automatically correct the typo to "multitool".
* :warning: While powered down in pass-through mode (with power passing from a host connected to J4, through LUNA, to a device connected to J3), load switches U1 and U12 can oscillate, causing a small amount of current leakage. The FPGA LEDs (D2-D7) dimly illuminate.
  * __Fix__: Change resistors R1 and R2 from 10K to 2.2K.
