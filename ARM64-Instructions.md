The reference description of some of the instructions I've had to look up repeatedly


|Instruction|Synopsis|Syntax|Operation|Alias of|Aliased by|
|:---------:|--------|----------|---------|---|---|
| `CINC` | Conditional Increment | `CINC Rd, Rn, cond` | `Rd = (cond) ? Rn + 1 : Rn` | `CSINC Rd, Rn, Rn, !cond`
| `CINV` | Conditional Increment | `CINV Rd, Rn, cond` | `Rd = (cond) ? ~Rn : Rn` | `CSINV Rd, Rn, Rn, !cond`
| `CNEG` | Conditional Negate | `CNEG Rd, Rn, cond` | `Rd = (cond) : -Rn ? Rn` | `CSNEG Rd, Rn, Rn, !cond`
| `CSEL` | Conditional Select | `CSEL Rd, Rn, Rm, cond` | `Rd = (cond) ? Rn : Rm` |
| `CSET` | Conditional Set | `CSET Rd, cond` | `Rd = (cond) ? 1 : 0` | `CSINC Wd, WZR, WZR, !cond`
| `CSINC` | Conditional Select Increment | `CSINC Rd, Rn, Rm, cond` | `Rd = (cond) ? Rn : (Rm + 1)`||`CINC` `CSET`
| `CSINV` | Conditional Select Invert | `CSINV Rd, Rn, Rm, cond` | `Rd = (cond) ? Rn : ~Rm`||`CINV` `CSETM`
| `CSNEG` | Conditional Select Negation | `CSNEG Rd, Rn, Rm, cond` | `Rd = (cond) ? Rn : -Rm`||`CNEG`
| `MADD` | Multiply-Add | `MADD Rd, Rn, Rm, Ra` | `Rd = Ra + Rn * Rm`||`MUL`
| `MVN` | Bitwise NOT | `MVN Rd, Rn [,shift amount]` | `~shift(Rn, amount)` | `ORN Rd, wzr, Rn [,shift amount]`
| `NEG` | Negate | `NEG Rd, Rn [,shift amount]` | `Rd = 0 - shift(Rn, amount)` | `SUB Rd, wzr, Rn [,shift amount]`