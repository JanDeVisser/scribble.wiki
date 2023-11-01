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
