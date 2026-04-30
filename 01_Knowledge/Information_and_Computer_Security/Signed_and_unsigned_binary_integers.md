---
tags:
aliases:
created: 2025-12-02 22:08:32
modified: 2025-12-02 22:25:50
visit-later: true
parent:
uid:
---
# Binary Magic
# 0x80, Signed vs Unsigned (8-bit)

## 0x80 in different bases

- `0x80` is **hexadecimal** (base 16).
- Conversion to decimal:

  0x80 = 8 × 16¹ + 0 × 16⁰ = 8 × 16 = 128

- Same value in different bases:
  - Hex: `0x80`
  - Decimal: `128`
  - Binary (8-bit): `1000 0000₂`

Each hex digit = 4 binary bits:

- `0x8`  = `1000₂`
- `0x80` = `1000 0000₂`

---

## Unsigned 8-bit interpretation

For an **unsigned 8-bit integer**, bit weights are:

b7  b6  b5  b4  b3  b2  b1  b0  
128 64  32  16   8   4   2   1  

Value = sum of all `1` bits with these weights.

For `1000 0000₂`:

value = 1·128 + 0·64 + 0·32 + 0·16 + 0·8 + 0·4 + 0·2 + 0·1  
      = 128  

- As **unsigned 8-bit**: `0x80` → `1000 0000₂` → **128**
- Unsigned 8-bit range: **0 … 255**

---

## Signed 8-bit (two’s complement) interpretation

In **two’s complement signed 8-bit**, we change the weight of the **MSB (most significant bit)**:

- MSB (`b7`) weight: **−128**
- Other bits (`b6..b0`): **64, 32, 16, 8, 4, 2, 1**

So the value is:

value = b7·(−128) + b6·64 + b5·32 + b4·16  
      + b3·8 + b2·4 + b1·2 + b0·1  

For `1000 0000₂`:

- b7 = 1, b6..b0 = 0

value = 1·(−128) + 0 + 0 + 0 + 0 + 0 + 0 + 0  
      = −128  

- As **signed 8-bit**: `0x80` → `1000 0000₂` → **−128**
- Signed 8-bit range: **−128 … +127**

---

## Key idea: same bits, different interpretation

The byte in memory is just:

`1000 0000`

How it’s interpreted depends on the **type / rule**:

- As `unsigned char` → weights: `128 64 32 16 8 4 2 1` → **128**
- As `signed char` (two’s complement) → weights: `−128 64 32 16 8 4 2 1` → **−128**

**Nothing in memory changes.**  
Only the **meaning** we assign to the bits changes.

---

## Quick mental model

- **Unsigned**:  
  “All bits are positive magnitude.”

- **Signed two’s complement**:  
  “Leftmost bit is negative (−128), the rest are positive.”

So:

- `0x80`
  - binary: `1000 0000₂`
  - unsigned 8-bit: `128`
  - signed 8-bit (two’s complement): `−128`
