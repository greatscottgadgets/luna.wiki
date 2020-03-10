LUNA is very much a work in progress, with each revision attempting to improve on previous ones. This document lists the changes in each produced revision, and any fixes needed to make a given revision fully functional.

## Revision 0.2

Currently, there are no known issues with `r0.2` of LUNA. This is the most up-to-date hardware.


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
* :-1: The silkscreen incorrectly refers to LUNA as a USB hacking "mutitool".
  * __Fix__: Let your brain automatically correct the typo to "multitool".