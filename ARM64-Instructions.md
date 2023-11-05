The reference description of some of the instructions I've had to look up repeatedly


|Instruction|Synopsis|Parameters|Operation|
|:---------:|--------|----------|---------|
| `MADD` | Multiply-Add. This instruction is used by the alias `MUL`. | `MADD Rd, Rn, Rm, Ra` | Multiply-Add multiplies two register values, adds a third register value, and writes the result to the destination register: `Rd = Ra + Rn * Rm`, where `R` is either `w` or `x`.