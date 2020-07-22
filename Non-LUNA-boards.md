The LUNA project only has official/mainline support for the 'reference' boards contained in this repository. However, functionality has been added to allow compatibility with some 'unofficial'/'unsupported' boards.

## Apollo-compatible hardware

Boards that run the Apollo _Debug Controller_ firmware are treated very similarly to mainline LUNA boards. If they choose to use the LUNA vendor and product ID (see [[USB Vendor and Product IDs]]), they should follow the guidelines below:

 * The board's `BOARD_REVISION_MAJOR` should be set to `0xFF (-1 or 255)`, which is reserved for non-LUNA boards.
 * The board's `BOARD_REVISION_MINOR` should be used from the table below.
 * The board's _Product String_ should be set to clearly indicate the type of board.
 

## Unsupported 'external boards'
 
Minor | External Board Manufacturer | External Board Name
------|-----------------------------|-----------------------
0     | Great Scott Gadgets         | Daisho
1     | xil.se                      | Pergola
255   | N/A                         | Any non-LUNA-ish board using the Apollo VID/PID.