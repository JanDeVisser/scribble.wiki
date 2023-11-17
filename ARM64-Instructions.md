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
| `SBFM` | Signed Bitfield Move | `SBFM Rd,Rn,#<shr>,#<leftbit>` | Copies any number of low-order bits from a source register into the same number of adjacent bits at any position in the destination register, shifting in copies of the sign bit in the upper bits and zeros in the lower bits 
| `SBFX` | Signed Bitfield Extract | `SBFX Rd,Rn,#lsb,#bits` | Extracts any number of adjacent bits at any position from a register, sign-extends them to the size of the register, and writes the result to the destination register | `SBFM Rd, Rn, #lsb, #(lsb+bits-1)`
| `SXTB` | Signed Extend Byte | `SXTB Rd,Wn` | `Rd = SignExtend(Wn<7:0>)` | `SBFM Rd, Wn, #0, #7`
| `SXTH` | Signed Extend Halfword | `SXTH Rd,Wn` | `Rd = SignExtend(Wn<15:0>)` | `SBFM Rd, Wn, #0, #15`
| `SXTW` | Signed Extend Word | `SXTW Xd,Wn` | `Xd = SignExtend(Wn<31:0>)` | `SBFM Xd, Wn, #0, #31`
| `UBFM` | Unsigned Bitfield Move | `UBFM Rd,Rn,#<shr>,#<leftbit>` | Copies any number of low-order bits from a source register into the same number of adjacent bits at any position in the destination register, with zeros in the upper and lower bits
| `UXTB` | Zero Extend Byte | `UXTB Rd,Wn` | `Rd = ZeroExtend(Wn<7:0>)` | `UBFM Rd, Wn, #0, #7`
| `UXTH` | Zero Extend Halfword | `UXTH Rd,Wn` | `Rd = ZeroExtend(Wn<15:0>)` | `UBFM Rd, Wn, #0, #15`
| `UXTW` | Zero Extend Word | `UXTW Xd,Wn` | `Xd = ZeroExtend(Wn<31:0>)` | `UBFM Xd, Wn, #0, #31`
