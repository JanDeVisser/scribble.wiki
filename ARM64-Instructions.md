The reference description of some of the instructions I've had to look up repeatedly


|Instruction|Synopsis|Syntax|Operation|
|:---------:|--------|----------|---------|
| `CSET` | Conditional Set. This instruction is an alias of CSINC. The equivalent instruction is `CSINC Wd, WZR, WZR, invert(cond)`. | `CSET Rd, cond` | `Rd = (cond) ? 1 : 0`
| `CSINC` | Conditional Select Increment. This instruction is used by the aliases `CINC` and `CSET`. | `CSINC Rd, Rn, Rm, cond` | `Rd = (cond) ? Rn : (Rm + 1)`
| `MADD` | Multiply-Add. This instruction is used by the alias `MUL`. | `MADD Rd, Rn, Rm, Ra` | `Rd = Ra + Rn * Rm`