# ARM64 Cheat Sheet

## Index Addressing Modes

Example instruction|Description
--- | ---
`ldr x0, [x1,#8]` | Load from `x1` and leave `x1` unchanged
`ldr x0, [x1, #8]!` | Pre-index: Update `x1` first (to `x1 + #8`), then load from the new address 
`ldr x0, [x1], #8` | Post-index: Load from the unmodified address in `x1` first, then update `x1` (to `x1 + #8`)
`stp x0, x1, [sp, #-16]!` | Push `x0` and `x1` to the stack
`ldp x0, x1, [sp], #16` | Pop `x0` and `x1` off the stack

## ABI

Registers | Use in ABI
--- | ---
`x0`-`x7` | Argument registers
`x8` | Indirect result. Initialized by caller.
`x9`-`x15` | Caller saved registers. Can be clobbered.
`x16`-`x17` | `ip0` and `ip1`, intra-procedure-call temporary registers. These can be used by call veneers and similar code, or as temporary registers for intermediate values between subroutine calls. Can be clobbered.
`x18` | Platform register reserved for the use of platform ABIs. This is an additional temporary register on platforms that don't assign a special meaning to it.
`x19`-`x28` | Callee saved registers. Must be restored when clobbered.
`x29` | Frame pointer (`fp`).
`x30` | Link register (`lr`).

#### Procedure skeleton

```asm

.global funcname
funcname:
    stp         fp,lr,[sp,#-16]!
    sub         sp,sp,#<size of local data>
    mov         fp,sp
    
    ...

    mov         sp,fp
    add         sp,sp,<side of local data>
    ldp         fp,lr,[sp],#16
    ret
```

## Condition code suffixes and related flags

In the A64 instruction set, there are a few instructions that are truly conditional. Truly conditional means that when the condition is false, the instruction advances the program counter but has no other effect.
The conditional branch, B.cond is a truly conditional instruction. The condition code is appended to the instruction with a '.' delimiter, for example `b.eq`.

There are other truly conditional branch instructions that execute depending on the value of the Zero condition flag. You cannot append any condition code suffix to them. These instructions are:

* `CBNZ`
* `CBZ`
* `TBNZ`
* `TBZ`

There are a few A64 instructions that are unconditionally executed but use the condition code as a source operand. These instructions always execute but the operation depends on the value of the condition code. These instructions can be categorized as:

* Conditional data processing instructions, for example `CSEL`.
* Conditional comparison instructions, `CCMN` and `CCMP`.

In these instructions, you specify the condition code in the final operand position, for example `CSEL Wd,Wm,Wn,NE`.

Condition code suffixes define the conditions that must be met for the instruction to execute.

The following table shows the condition codes that you can use and the flag settings they depend on:

Suffix|Flags|Meaning
:------:|-----|-------
`EQ` | `z` set | Equal
`NE` | `z` clear | Not equal
`CS` or `HS` | `c` set | Higher or same (unsigned `>=`)
`CC` or `LO` | `c` clear | Lower (unsigned `<`)
`MI` | `n` set | Negative
`PL` | `n` clear | Positive or zero
`VS` | `v` set | Overflow 
`VC` | `v` clear | No overflow
`HI` | `c` set and `z` clear | Higher (unsigned `>`)
`LS` | `c` clear or `z` set | Lower or same (unsigned `<=`)
`GE` | `n` and `v` same | Signed `>=`
`LT` | `n` and `v` different | Signed `<`
`GT` | `z` clear, `n` and `v` same | Signed `>`
`LE` | `z` set, `n` and `v` different | Signed `<=`
`AL` | Any | Always. This suffix is usually omitted
