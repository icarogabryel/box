# BOX

![Static Badge](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)

BOX (Banking for Opcode eXtension) is a hardware–software co-designed technique
that trades register addressability for ISA expansion. It splits the register
file into two banks and frees one bit of register addressing to the opcode. On
the hardware side, the processor derives the final register address from the
reduced address fields. On the software side, the program's instructions are
adapted to match, through a simple post-assembly pass.

The freed bit is the most significant bit of one of the instruction's register
addresses. BOX does not dictate which one (the destination or any source
register address) nor how many addresses an instruction has. The adaptation is
simple and local: it is done one instruction at a time, without knowledge of the
surrounding code, so it does not necessarily require modifying the assembler.

The trade-off is that some programs need extra instructions to move or manage
data, which can increase code size. In exchange, the larger opcode space allows
hardware-implemented pseudo-instructions and more specific instructions, which
can reduce the instruction count elsewhere.

## License

This work is licensed under a
[Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).

Created by [Ícaro Gabryel](https://github.com/icarogabryel).
