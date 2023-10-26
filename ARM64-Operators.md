We use the amazingly useful Compiler Explorer to find out how to implement common operators in ARM64 assembly:

``` C
#include <stdint.h>
#include <stdbool.h>

#define ARITH(S) \
    S(uint64_t)  \
    S(int64_t)   \
    S(uint32_t)  \
    S(int32_t)   \
    S(uint16_t)  \
    S(int16_t)   \
    S(uint8_t)   \
    S(int8_t)    \
    S(bool)

#define SHIFT(S) \
    S(uint64_t)  \
    S(int64_t)   \
    S(uint32_t)  \
    S(int32_t)   \
    S(uint16_t)  \
    S(int16_t)   \
    S(uint8_t)   \
    S(int8_t)    \
    S(bool)

#define ARITH_IMPL(t)     \
    t t##_add(t x, t y)   \
    {                     \
        return x + y;     \
    }                     \
    t t##_sub(t x, t y)   \
    {                     \
        return x - y;     \
    }                     \
    t t##_mul(t x, t y)   \
    {                     \
        return x * y;     \
    }                     \
    t t##_div(t x, t y)   \
    {                     \
        return x / y;     \
    }                     \
    t t##_mod(t x, t y)   \
    {                     \
        return x % y;     \
    }                     \
    t t##_and(t x, t y)   \
    {                     \
        return x & y;     \
    }                     \
    t t##_or(t x, t y)    \
    {                     \
        return x | y;     \
    }                     \
    t t##_xor(t x, t y)   \
    {                     \
        return x ^ y;     \
    }                     \
    bool t##_eq(t x, t y) \
    {                     \
        return x == y;    \
    }                     \
    bool t##_ne(t x, t y) \
    {                     \
        return x != y;    \
    }                     \
    bool t##_lt(t x, t y) \
    {                     \
        return x < y;     \
    }                     \
    bool t##_le(t x, t y) \
    {                     \
        return x <= y;    \
    }                     \
    bool t##_gt(t x, t y) \
    {                     \
        return x > y;     \
    }                     \
    bool t##_ge(t x, t y) \
    {                     \
        return x >= y;    \
    }

#define SHIFT_IMPL(t)         \
    t t##_shl(t x, uint8_t y) \
    {                         \
        return x << y;        \
    }                         \
    t t##_shr(t x, uint8_t y) \
    {                         \
        return x >> y;        \
    }

ARITH(ARITH_IMPL)
SHIFT(SHIFT_IMPL)

bool bool_logical_and(bool x, bool y)
{
    return x && y;
}

bool bool_logical_or(bool x, bool y)
{
    return x || y;
}
```

This results in:

``` asm
uint64_t_add:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        add     x0, x1, x0
        add     sp, sp, 16
        ret
uint64_t_sub:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        sub     x0, x1, x0
        add     sp, sp, 16
        ret
uint64_t_mul:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        mul     x0, x1, x0
        add     sp, sp, 16
        ret
uint64_t_div:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        udiv    x0, x1, x0
        add     sp, sp, 16
        ret
uint64_t_mod:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x0, [sp, 8]
        ldr     x1, [sp]
        udiv    x2, x0, x1
        ldr     x1, [sp]
        mul     x1, x2, x1
        sub     x0, x0, x1
        add     sp, sp, 16
        ret
uint64_t_and:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        and     x0, x1, x0
        add     sp, sp, 16
        ret
uint64_t_or:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        orr     x0, x1, x0
        add     sp, sp, 16
        ret
uint64_t_xor:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        eor     x0, x1, x0
        add     sp, sp, 16
        ret
uint64_t_eq:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        cmp     x1, x0
        cset    w0, eq
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint64_t_ne:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        cmp     x1, x0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint64_t_lt:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        cmp     x1, x0
        cset    w0, cc
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint64_t_le:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        cmp     x1, x0
        cset    w0, ls
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint64_t_gt:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        cmp     x1, x0
        cset    w0, hi
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint64_t_ge:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        cmp     x1, x0
        cset    w0, cs
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int64_t_add:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        add     x0, x1, x0
        add     sp, sp, 16
        ret
int64_t_sub:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        sub     x0, x1, x0
        add     sp, sp, 16
        ret
int64_t_mul:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        mul     x0, x1, x0
        add     sp, sp, 16
        ret
int64_t_div:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        sdiv    x0, x1, x0
        add     sp, sp, 16
        ret
int64_t_mod:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x0, [sp, 8]
        ldr     x1, [sp]
        sdiv    x2, x0, x1
        ldr     x1, [sp]
        mul     x1, x2, x1
        sub     x0, x0, x1
        add     sp, sp, 16
        ret
int64_t_and:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        and     x0, x1, x0
        add     sp, sp, 16
        ret
int64_t_or:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        orr     x0, x1, x0
        add     sp, sp, 16
        ret
int64_t_xor:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        eor     x0, x1, x0
        add     sp, sp, 16
        ret
int64_t_eq:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        cmp     x1, x0
        cset    w0, eq
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int64_t_ne:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        cmp     x1, x0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int64_t_lt:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        cmp     x1, x0
        cset    w0, lt
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int64_t_le:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        cmp     x1, x0
        cset    w0, le
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int64_t_gt:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        cmp     x1, x0
        cset    w0, gt
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int64_t_ge:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        str     x1, [sp]
        ldr     x1, [sp, 8]
        ldr     x0, [sp]
        cmp     x1, x0
        cset    w0, ge
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint32_t_add:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        add     w0, w1, w0
        add     sp, sp, 16
        ret
uint32_t_sub:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        sub     w0, w1, w0
        add     sp, sp, 16
        ret
uint32_t_mul:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        mul     w0, w1, w0
        add     sp, sp, 16
        ret
uint32_t_div:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        udiv    w0, w1, w0
        add     sp, sp, 16
        ret
uint32_t_mod:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w0, [sp, 12]
        ldr     w1, [sp, 8]
        udiv    w2, w0, w1
        ldr     w1, [sp, 8]
        mul     w1, w2, w1
        sub     w0, w0, w1
        add     sp, sp, 16
        ret
uint32_t_and:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        and     w0, w1, w0
        add     sp, sp, 16
        ret
uint32_t_or:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        orr     w0, w1, w0
        add     sp, sp, 16
        ret
uint32_t_xor:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        eor     w0, w1, w0
        add     sp, sp, 16
        ret
uint32_t_eq:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        cmp     w1, w0
        cset    w0, eq
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint32_t_ne:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        cmp     w1, w0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint32_t_lt:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        cmp     w1, w0
        cset    w0, cc
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint32_t_le:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        cmp     w1, w0
        cset    w0, ls
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint32_t_gt:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        cmp     w1, w0
        cset    w0, hi
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint32_t_ge:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        cmp     w1, w0
        cset    w0, cs
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int32_t_add:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        add     w0, w1, w0
        add     sp, sp, 16
        ret
int32_t_sub:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        sub     w0, w1, w0
        add     sp, sp, 16
        ret
int32_t_mul:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        mul     w0, w1, w0
        add     sp, sp, 16
        ret
int32_t_div:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        sdiv    w0, w1, w0
        add     sp, sp, 16
        ret
int32_t_mod:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w0, [sp, 12]
        ldr     w1, [sp, 8]
        sdiv    w2, w0, w1
        ldr     w1, [sp, 8]
        mul     w1, w2, w1
        sub     w0, w0, w1
        add     sp, sp, 16
        ret
int32_t_and:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        and     w0, w1, w0
        add     sp, sp, 16
        ret
int32_t_or:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        orr     w0, w1, w0
        add     sp, sp, 16
        ret
int32_t_xor:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        eor     w0, w1, w0
        add     sp, sp, 16
        ret
int32_t_eq:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        cmp     w1, w0
        cset    w0, eq
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int32_t_ne:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        cmp     w1, w0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int32_t_lt:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        cmp     w1, w0
        cset    w0, lt
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int32_t_le:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        cmp     w1, w0
        cset    w0, le
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int32_t_gt:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        cmp     w1, w0
        cset    w0, gt
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int32_t_ge:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        str     w1, [sp, 8]
        ldr     w1, [sp, 12]
        ldr     w0, [sp, 8]
        cmp     w1, w0
        cset    w0, ge
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint16_t_add:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w0, [sp, 14]
        ldrh    w1, [sp, 12]
        add     w0, w0, w1
        and     w0, w0, 65535
        add     sp, sp, 16
        ret
uint16_t_sub:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        sub     w0, w1, w0
        and     w0, w0, 65535
        add     sp, sp, 16
        ret
uint16_t_mul:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        mul     w0, w1, w0
        and     w0, w0, 65535
        add     sp, sp, 16
        ret
uint16_t_div:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        udiv    w0, w1, w0
        and     w0, w0, 65535
        add     sp, sp, 16
        ret
uint16_t_mod:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w0, [sp, 14]
        ldrh    w1, [sp, 12]
        udiv    w2, w0, w1
        mul     w1, w2, w1
        sub     w0, w0, w1
        and     w0, w0, 65535
        add     sp, sp, 16
        ret
uint16_t_and:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        and     w0, w1, w0
        and     w0, w0, 65535
        add     sp, sp, 16
        ret
uint16_t_or:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        orr     w0, w1, w0
        and     w0, w0, 65535
        add     sp, sp, 16
        ret
uint16_t_xor:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        eor     w0, w1, w0
        and     w0, w0, 65535
        add     sp, sp, 16
        ret
uint16_t_eq:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        cmp     w1, w0
        cset    w0, eq
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint16_t_ne:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        cmp     w1, w0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint16_t_lt:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        cmp     w1, w0
        cset    w0, cc
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint16_t_le:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        cmp     w1, w0
        cset    w0, ls
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint16_t_gt:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        cmp     w1, w0
        cset    w0, hi
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint16_t_ge:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        cmp     w1, w0
        cset    w0, cs
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int16_t_add:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        add     w0, w1, w0
        and     w0, w0, 65535
        sxth    w0, w0
        add     sp, sp, 16
        ret
int16_t_sub:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        sub     w0, w1, w0
        and     w0, w0, 65535
        sxth    w0, w0
        add     sp, sp, 16
        ret
int16_t_mul:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        mul     w0, w1, w0
        and     w0, w0, 65535
        sxth    w0, w0
        add     sp, sp, 16
        ret
int16_t_div:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrsh   w1, [sp, 14]
        ldrsh   w0, [sp, 12]
        sdiv    w0, w1, w0
        sxth    w0, w0
        add     sp, sp, 16
        ret
int16_t_mod:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrsh   w0, [sp, 14]
        ldrsh   w1, [sp, 12]
        sdiv    w2, w0, w1
        mul     w1, w2, w1
        sub     w0, w0, w1
        sxth    w0, w0
        add     sp, sp, 16
        ret
int16_t_and:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        and     w0, w1, w0
        sxth    w0, w0
        add     sp, sp, 16
        ret
int16_t_or:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        orr     w0, w1, w0
        sxth    w0, w0
        add     sp, sp, 16
        ret
int16_t_xor:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrh    w1, [sp, 14]
        ldrh    w0, [sp, 12]
        eor     w0, w1, w0
        sxth    w0, w0
        add     sp, sp, 16
        ret
int16_t_eq:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrsh   w1, [sp, 14]
        ldrsh   w0, [sp, 12]
        cmp     w1, w0
        cset    w0, eq
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int16_t_ne:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrsh   w1, [sp, 14]
        ldrsh   w0, [sp, 12]
        cmp     w1, w0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int16_t_lt:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrsh   w1, [sp, 14]
        ldrsh   w0, [sp, 12]
        cmp     w1, w0
        cset    w0, lt
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int16_t_le:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrsh   w1, [sp, 14]
        ldrsh   w0, [sp, 12]
        cmp     w1, w0
        cset    w0, le
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int16_t_gt:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrsh   w1, [sp, 14]
        ldrsh   w0, [sp, 12]
        cmp     w1, w0
        cset    w0, gt
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int16_t_ge:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strh    w1, [sp, 12]
        ldrsh   w1, [sp, 14]
        ldrsh   w0, [sp, 12]
        cmp     w1, w0
        cset    w0, ge
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_add:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w0, [sp, 15]
        ldrb    w1, [sp, 14]
        add     w0, w0, w1
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_sub:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        sub     w0, w1, w0
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_mul:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        mul     w0, w1, w0
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_div:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        udiv    w0, w1, w0
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_mod:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w0, [sp, 15]
        ldrb    w1, [sp, 14]
        udiv    w2, w0, w1
        mul     w1, w2, w1
        sub     w0, w0, w1
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_and:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        and     w0, w1, w0
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_or:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        orr     w0, w1, w0
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_xor:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        eor     w0, w1, w0
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_eq:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        cmp     w1, w0
        cset    w0, eq
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_ne:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        cmp     w1, w0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_lt:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        cmp     w1, w0
        cset    w0, cc
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_le:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        cmp     w1, w0
        cset    w0, ls
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_gt:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        cmp     w1, w0
        cset    w0, hi
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_ge:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        cmp     w1, w0
        cset    w0, cs
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int8_t_add:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        add     w0, w1, w0
        and     w0, w0, 255
        sxtb    w0, w0
        add     sp, sp, 16
        ret
int8_t_sub:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        sub     w0, w1, w0
        and     w0, w0, 255
        sxtb    w0, w0
        add     sp, sp, 16
        ret
int8_t_mul:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        mul     w0, w1, w0
        and     w0, w0, 255
        sxtb    w0, w0
        add     sp, sp, 16
        ret
int8_t_div:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrsb   w1, [sp, 15]
        ldrsb   w0, [sp, 14]
        sdiv    w0, w1, w0
        sxtb    w0, w0
        add     sp, sp, 16
        ret
int8_t_mod:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrsb   w0, [sp, 15]
        ldrsb   w1, [sp, 14]
        sdiv    w2, w0, w1
        mul     w1, w2, w1
        sub     w0, w0, w1
        sxtb    w0, w0
        add     sp, sp, 16
        ret
int8_t_and:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        and     w0, w1, w0
        sxtb    w0, w0
        add     sp, sp, 16
        ret
int8_t_or:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        orr     w0, w1, w0
        sxtb    w0, w0
        add     sp, sp, 16
        ret
int8_t_xor:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        eor     w0, w1, w0
        sxtb    w0, w0
        add     sp, sp, 16
        ret
int8_t_eq:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrsb   w1, [sp, 15]
        ldrsb   w0, [sp, 14]
        cmp     w1, w0
        cset    w0, eq
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int8_t_ne:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrsb   w1, [sp, 15]
        ldrsb   w0, [sp, 14]
        cmp     w1, w0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int8_t_lt:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrsb   w1, [sp, 15]
        ldrsb   w0, [sp, 14]
        cmp     w1, w0
        cset    w0, lt
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int8_t_le:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrsb   w1, [sp, 15]
        ldrsb   w0, [sp, 14]
        cmp     w1, w0
        cset    w0, le
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int8_t_gt:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrsb   w1, [sp, 15]
        ldrsb   w0, [sp, 14]
        cmp     w1, w0
        cset    w0, gt
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int8_t_ge:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrsb   w1, [sp, 15]
        ldrsb   w0, [sp, 14]
        cmp     w1, w0
        cset    w0, ge
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_add:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        add     w0, w1, w0
        cmp     w0, 0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_sub:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        sub     w0, w1, w0
        cmp     w0, 0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_mul:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        and     w0, w1, w0
        cmp     w0, 0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_div:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        sdiv    w0, w1, w0
        cmp     w0, 0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_mod:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w0, [sp, 15]
        ldrb    w1, [sp, 14]
        sdiv    w2, w0, w1
        mul     w1, w2, w1
        sub     w0, w0, w1
        cmp     w0, 0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_and:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        and     w0, w1, w0
        cmp     w0, 0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_or:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        orr     w0, w1, w0
        and     w0, w0, 255
        cmp     w0, 0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_xor:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        eor     w0, w1, w0
        and     w0, w0, 255
        cmp     w0, 0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_eq:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        cmp     w1, w0
        cset    w0, eq
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_ne:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        cmp     w1, w0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_lt:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        cmp     w1, w0
        cset    w0, cc
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_le:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        cmp     w1, w0
        cset    w0, ls
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_gt:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        cmp     w1, w0
        cset    w0, hi
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_ge:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        cmp     w1, w0
        cset    w0, cs
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint64_t_shl:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        strb    w1, [sp, 7]
        ldrb    w0, [sp, 7]
        ldr     x1, [sp, 8]
        lsl     x0, x1, x0
        add     sp, sp, 16
        ret
uint64_t_shr:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        strb    w1, [sp, 7]
        ldrb    w0, [sp, 7]
        ldr     x1, [sp, 8]
        lsr     x0, x1, x0
        add     sp, sp, 16
        ret
int64_t_shl:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        strb    w1, [sp, 7]
        ldrb    w0, [sp, 7]
        ldr     x1, [sp, 8]
        lsl     x0, x1, x0
        add     sp, sp, 16
        ret
int64_t_shr:
        sub     sp, sp, #16
        str     x0, [sp, 8]
        strb    w1, [sp, 7]
        ldrb    w0, [sp, 7]
        ldr     x1, [sp, 8]
        asr     x0, x1, x0
        add     sp, sp, 16
        ret
uint32_t_shl:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        strb    w1, [sp, 11]
        ldrb    w0, [sp, 11]
        ldr     w1, [sp, 12]
        lsl     w0, w1, w0
        add     sp, sp, 16
        ret
uint32_t_shr:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        strb    w1, [sp, 11]
        ldrb    w0, [sp, 11]
        ldr     w1, [sp, 12]
        lsr     w0, w1, w0
        add     sp, sp, 16
        ret
int32_t_shl:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        strb    w1, [sp, 11]
        ldrb    w0, [sp, 11]
        ldr     w1, [sp, 12]
        lsl     w0, w1, w0
        add     sp, sp, 16
        ret
int32_t_shr:
        sub     sp, sp, #16
        str     w0, [sp, 12]
        strb    w1, [sp, 11]
        ldrb    w0, [sp, 11]
        ldr     w1, [sp, 12]
        asr     w0, w1, w0
        add     sp, sp, 16
        ret
uint16_t_shl:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strb    w1, [sp, 13]
        ldrh    w1, [sp, 14]
        ldrb    w0, [sp, 13]
        lsl     w0, w1, w0
        and     w0, w0, 65535
        add     sp, sp, 16
        ret
uint16_t_shr:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strb    w1, [sp, 13]
        ldrh    w1, [sp, 14]
        ldrb    w0, [sp, 13]
        asr     w0, w1, w0
        and     w0, w0, 65535
        add     sp, sp, 16
        ret
int16_t_shl:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strb    w1, [sp, 13]
        ldrsh   w1, [sp, 14]
        ldrb    w0, [sp, 13]
        lsl     w0, w1, w0
        sxth    w0, w0
        add     sp, sp, 16
        ret
int16_t_shr:
        sub     sp, sp, #16
        strh    w0, [sp, 14]
        strb    w1, [sp, 13]
        ldrsh   w1, [sp, 14]
        ldrb    w0, [sp, 13]
        asr     w0, w1, w0
        sxth    w0, w0
        add     sp, sp, 16
        ret
uint8_t_shl:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        lsl     w0, w1, w0
        and     w0, w0, 255
        add     sp, sp, 16
        ret
uint8_t_shr:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        asr     w0, w1, w0
        and     w0, w0, 255
        add     sp, sp, 16
        ret
int8_t_shl:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrsb   w1, [sp, 15]
        ldrb    w0, [sp, 14]
        lsl     w0, w1, w0
        sxtb    w0, w0
        add     sp, sp, 16
        ret
int8_t_shr:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrsb   w1, [sp, 15]
        ldrb    w0, [sp, 14]
        asr     w0, w1, w0
        sxtb    w0, w0
        add     sp, sp, 16
        ret
bool_shl:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        lsl     w0, w1, w0
        cmp     w0, 0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_shr:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w1, [sp, 15]
        ldrb    w0, [sp, 14]
        asr     w0, w1, w0
        cmp     w0, 0
        cset    w0, ne
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_logical_and:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w0, [sp, 15]
        and     w0, w0, 1
        cmp     w0, 0
        beq     .L296
        ldrb    w0, [sp, 14]
        and     w0, w0, 1
        cmp     w0, 0
        beq     .L296
        mov     w0, 1
        b       .L297
.L296:
        mov     w0, 0
.L297:
        and     w0, w0, 1
        and     w0, w0, 255
        add     sp, sp, 16
        ret
bool_logical_or:
        sub     sp, sp, #16
        strb    w0, [sp, 15]
        strb    w1, [sp, 14]
        ldrb    w0, [sp, 15]
        and     w0, w0, 1
        cmp     w0, 0
        bne     .L300
        ldrb    w0, [sp, 14]
        and     w0, w0, 1
        cmp     w0, 0
        beq     .L301
.L300:
        mov     w0, 1
        b       .L302
.L301:
        mov     w0, 0
.L302:
        and     w0, w0, 1
        and     w0, w0, 255
        add     sp, sp, 16
        ret
```