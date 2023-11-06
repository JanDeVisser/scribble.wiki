The reference description of some of the instructions I've had to look up repeatedly


|Instruction|Synopsis|Syntax|Operation|
|:---------:|--------|----------|---------|
| `CSET` | Conditional Set. This instruction is an alias of CSINC. The equivalent instruction is `CSINC Wd, WZR, WZR, invert(cond)`. | `CSET Rd, cond` | Sets the destination register to 1 if the condition is `true`, and otherwise sets it to 0: `Rd = (cond) ? 1 : 0`.
| `MADD` | Multiply-Add. This instruction is used by the alias `MUL`. | `MADD Rd, Rn, Rm, Ra` | Multiplies two register values, adds a third register value, and writes the result to the destination register: `Rd = Ra + Rn * Rm`.