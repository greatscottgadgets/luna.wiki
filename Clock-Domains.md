The LUNA gateware uses several primary clock domains, as well as derived domains:

Domain | example frequencies | components | purpose
---|---|---|---
fast | 240 MHz | RAM | fast clock domain for things that need fast transfers
sync | 120 MHz | * | general clock domain for typical synchronous logic
usb  | 60 MHz, 12 MHz | USB edge logic | clock domain for working with USB at the USB bit or byte rate 
usb_io  | 48 MHz | gateware PHY | clock domain for working with raw USB I/O at 48MHz

## Synchronicity

Many of the LUNA reference designs are intended to work with "in-phase" clocks. This means that clock-domain-crossing hardware such as explicit synchronizers shouldn't be necessary when crossing primary clock domains.

Several 'gotcha's still exist when dealing with domain crossings. In particular, care should be exerted regarding strobe signals, which are not "exactly one clock cycle" long when crossing clock domains. A `PulseSynchronizer` may be helpful.
