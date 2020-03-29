The LUNA gateware uses three primary clock domains, as well as derived domains:

Domain | frequency | components | purpose
---|---|---|---
fast | 240 MHz | RAM | fast clock domain for things that need fast transfers
sync | 120 MHz | * | general clock domain for typical synchronous logic
usb  | 60 MHz | PHYs | clock domain for working with USB PHYs at the UTMI/ULPI native 60MHz 

## Synchronicity

All three of LUNA's primary clock domains are designed to be in-phase. This means that clock-domain-crossing hardware such as explicit synchronizers shouldn't be necessary when crossing primary clock domains.

Several 'gotcha's still exist when dealing with domain crossings. In particular, care should be exerted regarding strobe signals, which are not "exactly one clock cycle" long when crossing clock domains. A `PulseSynchronizer` may be helpful.
