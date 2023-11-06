The reference description of some of the instructions I've had to look up repeatedly


|Instruction|Synopsis|Syntax|Operation|Alias of|Aliased by|
|:---------:|--------|----------|---------|---|---|
| `CNEG` | Conditional Negate | `CNEG Rd, Rn, cond` | `Rd = (cond) : -Rn ? Rn` | `CSNEG Rd, Rn, Rn, !cond`
| `CSET` | Conditional Set | `CSET Rd, cond` | `Rd = (cond) ? 1 : 0` | `CSINC Wd, WZR, WZR, invert(cond)`
| `CSINC` | Conditional Select Increment | `CSINC Rd, Rn, Rm, cond` | `Rd = (cond) ? Rn : (Rm + 1)`||`CINC` `CSET`
| `MADD` | Multiply-Add | `MADD Rd, Rn, Rm, Ra` | `Rd = Ra + Rn * Rm`||`MUL`