# BOX

Banking for Opcode eXpansion (BOX) is a computer architecture technique that
allows a bigger instruction set for the processor by using a banking mechanism
for the register file.

## Core Concept

In the instruction, BOX uses one bit from register address field to use it in
the opcode field. This allows the instruction set to be expanded. The register
address field with one bit less will use the same most significant bit (MSB) of
another register address field. This means that this register needs to be banked
in the same bank as the other register.

Using a series of movements and adaptions in the instructions, the assembler can
deal with the banks limitation without the need of adaptation in the source
code.

## Possible Implementation

in a 16-bit instruction set with three register address fields, the instruction
set generally has 4 bits for the opcode field and 4 bits for each register
address field. This means that the instruction set can have 16 opcodes and 16
registers. By using BOX, the instruction set can have 32 opcodes maintaining the
same 16 registers.

In a classical R-type instruction:

| Opcode | RD | RS1 | RS2 |
| --- | --- | --- | --- |
| 4 bits (15-12) | 4 bits (11-8) | 4 bits (7-4) | 4 bits (3-0) |

In a BOX R-type instruction:

| Opcode | RD | RS1 | RS2 |
| --- | --- | --- | --- |
| 5 bits (15-11) | 4 bits (10-7) | 3 bits (6-4) | 4 bits (3-0) |

Description of the fields:

- Opcode: Operation code field
- RD: Destination register address field
- RS1: Source register 1 address field
- RS2: Source register 2 address field

Note that the opcode field has one more bit, while the register source 1 (RS1)
field has one less bit. The MSB of the RS1 field comes from the MSB of the RD
field. This means that the RS1 register needs to be banked in the same bank as
the RD register. The motivation for this is that is common for the destiny
register to be the same as the source register 1 like in increment and decrement
operations.

## Adverse Effects

The main adverse effect of using BOX is that the reduced register address field
(RS1 in this case) needs to be in the same section/bank as the donor register
address field (RD in this case).

## Troubleshooting

A way of troubleshooting the adverse effect is to the assembler adapt the source
code in compiler time. for example: an instruction of addition with `x := y + z`
where `x` have address `0000`, `y` have address `1000` and `z` have address
`0001`. The problem is that `y` and `x` are in different banks (indicated by the
MSB of the address). When the code is compiled, `y` loses its MSB and receives
the MSB of `x`, causing an error of the address. A way to this is to adapt the
source code in compiler time, changing the instruction to `x := z + y`. In
additions, the order of the operands does not matter, so the result will be the
same and the values each register will have will be the same. the order case is
when the order of the operands matters, like in subtractions. In this case, is
possible to put the value of RS1 inside RD (the previous value of RD will be
lost anyway) so the assembler adds an instruction to move the value of RS1 to RD
before the subtraction instruction. This way, the value of RD is the same as
RS1 and the subtraction will be correct.

## Cost-Benefit Ratio

The cost-benefit ratio of using BOX depends on the gain of the expansion of the
instruction set (instead of using pseudo-instructions) and the loss of the extra
instructions in the code.
