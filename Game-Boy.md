This page contains information about Game Boy. This contains only data, that is useful for writing a Game Boy Emulator.

# Processor #
 * Called LR35902
 * Similar with Intel 8080
 * Constains all of the instructions of an 8080 except there are no exchange instructions.
 * In many ways more similar to the Zilog Z80
 * Following instructions is included in LR35902 but not in Z80:

| A    | B             | Comment                            |
| ---- | ------------- | ---------------------------------- | 
| ADD  | SP, nn        | ; nn = signed byte                           |
| LDI  | (HL), A       | ; Write A to (HL) and increment HL           | 
| LDD  | (HL), A       | ; Write A to (HL) and decrement HL           |
| LDI  | A, (HL)       | ; Write (HL) to A and increment HL           |
| LDD  | A, (HL)       | ; Write (HL) to A and decrement HL           |
| LD   | A, ($FF00+nn) | |
| LD   | A, ($FF00+C)  | |
| LD   | ($FF00+nn), A | |
| LD   | ($FF00+C), A  | |
| LD   | (nnnn), SP    | |
| LD   | HL, SP+nn     | ; nn = signed byte                           |
| STOP |               | ; Stop processor & screen until button press |
| SWAP | r             | ; Swap high & low nibbles of r               |