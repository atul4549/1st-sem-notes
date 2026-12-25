# Data Representation in Computers — Study Notes

## 1. Number Systems

Computers use **positional number systems** where each digit's value depends on its symbol and position (power of the base/radix).

| Number System | Base (Radix) | Digits / Symbols | Common Computing Use |
|---------------|--------------|------------------|----------------------|
| **Binary** | 2 | 0, 1 | Native hardware logic, voltage states (OFF/ON), machine code |
| **Octal** | 8 | 0–7 | Compact shorthand for 3-bit binary groups (Unix file permissions) |
| **Decimal** | 10 | 0–9 | Everyday human input/output |
| **Hexadecimal** | 16 | 0–9, A–F (A=10 to F=15) | Compact shorthand for 4-bit groups (memory addresses, MAC addresses, RGB codes) |

### 1.1 Quick Conversion Rules

- **Any Base to Decimal:** Multiply each digit by Base^position (starting at position 0 from the right) and sum.
  - Example: 1011₂ = (1×2³) + (0×2²) + (1×2¹) + (1×2⁰) = 8 + 0 + 2 + 1 = **11₁₀**
- **Decimal to Any Base:** Repeatedly divide the integer by the target base and read remainders **bottom to top**.
- **Binary ↔ Hexadecimal Shortcut:** Group binary digits in sets of 4 bits from right to left and map each group to one hex digit (e.g., 1111 0101₂ = **F5₁₆**).

---

## 2. Decimal ↔ Binary Conversion

### 2.1 Decimal to Binary — Integer Part (Repeated Division by 2)

1. Divide the decimal integer by 2.
2. Record the quotient and remainder (0 or 1).
3. Repeat with the new quotient until it reaches 0.
4. Read remainders **bottom to top** (MSB → LSB).

**Example: 25₁₀ → binary**

| Step | Division | Remainder |
|------|----------|-----------|
| 1 | 25 ÷ 2 = 12 | 1 (LSB) |
| 2 | 12 ÷ 2 = 6 | 0 |
| 3 | 6 ÷ 2 = 3 | 0 |
| 4 | 3 ÷ 2 = 1 | 1 |
| 5 | 1 ÷ 2 = 0 | 1 (MSB) |

Reading bottom to top: **25₁₀ = 11001₂**

### 2.2 Decimal to Binary — Fractional Part (Repeated Multiplication by 2)

1. Multiply the fractional part by 2.
2. Record the integer digit (0 or 1) before the decimal point.
3. Keep only the remaining fractional part; repeat until it becomes 0 (or desired precision).
4. Read recorded digits **top to bottom**.

**Example: 0.625₁₀ → binary**

| Step | Multiplication | Record |
|------|----------------|--------|
| 1 | 0.625 × 2 = 1.25 | 1 |
| 2 | 0.25 × 2 = 0.50 | 0 |
| 3 | 0.50 × 2 = 1.00 | 1 |

Reading top to bottom: **0.625₁₀ = 0.101₂**

**Combined: 25.625₁₀ = 11001.101₂**

### 2.3 Binary to Decimal

Multiply each binary digit by 2 raised to its positional power (0 at the binary point, increasing left, decreasing right).

**Example: 1101.11₂ → decimal**

| Binary Digit | 1 | 1 | 0 | 1 | . | 1 | 1 |
|--------------|---|---|---|---|---|---|---|
| Weight | 2³ (8) | 2² (4) | 2¹ (2) | 2⁰ (1) | . | 2⁻¹ (0.5) | 2⁻² (0.25) |
| Value | 8 | 4 | 0 | 1 | . | 0.5 | 0.25 |

Sum: 8 + 4 + 0 + 1 + 0.5 + 0.25 = **13.75₁₀**

**Shortcut (Sum-of-Weights):** For 8-bit integers, write powers of 2 (128, 64, 32, 16, 8, 4, 2, 1) and turn ON (1) the columns that add up to your number.
- 45₁₀ = 32 + 8 + 4 + 1 → **00101101₂**

---

## 3. Binary ↔ Octal ↔ Hexadecimal

Direct bit-grouping shortcuts: **3 bits = 1 octal digit**, **4 bits = 1 hex digit**. Use binary as a bridge between octal and hex.

### 3.1 Quick Reference Table

| Decimal | Binary (4-bit) | Octal (3-bit) | Hexadecimal |
|---------|----------------|---------------|-------------|
| 0 | 0000 | 000 (0) | 0 |
| 1 | 0001 | 001 (1) | 1 |
| 2 | 0010 | 010 (2) | 2 |
| 3 | 0011 | 011 (3) | 3 |
| 4 | 0100 | 100 (4) | 4 |
| 5 | 0101 | 101 (5) | 5 |
| 6 | 0110 | 110 (6) | 6 |
| 7 | 0111 | 111 (7) | 7 |
| 8 | 1000 | — | 8 |
| 9 | 1001 | — | 9 |
| 10 | 1010 | — | A |
| 11 | 1011 | — | B |
| 12 | 1100 | — | C |
| 13 | 1101 | — | D |
| 14 | 1110 | — | E |
| 15 | 1111 | — | F |

### 3.2 Binary ↔ Octal (3-Bit Grouping)

- **Binary → Octal:** Group in 3 bits from the binary point (left for integers, right for fractions). Pad incomplete outer groups with 0s; replace each group with its octal digit.
  - Example: 101110.11₂ → **101 110 . 110** → 5 6 . 6 → **56.6₈**
- **Octal → Binary:** Replace each octal digit with its 3-bit binary equivalent.
  - Example: 72.4₈ → 7=111, 2=010, 4=100 → **111010.100₂** (or 111010.1₂)

### 3.3 Binary ↔ Hexadecimal (4-Bit Grouping)

- **Binary → Hex:** Group in 4 bits from the binary point. Pad incomplete groups with 0s; replace each group with its hex symbol.
  - Example: 110101110.101₂ → **0001 1010 1110 . 1010** → 1 A E . A → **1AE.A₁₆**
- **Hex → Binary:** Replace each hex digit with its 4-bit binary equivalent.
  - Example: 3F.8₁₆ → 3=0011, F=1111, 8=1000 → **00111111.1000₂** (or 111111.1₂)

### 3.4 Octal ↔ Hexadecimal (Two-Step Bridge via Binary)

No direct mapping exists — always use binary as intermediate.

- **Octal → Hex:** Octal → 3-bit binary → regroup into 4-bit → hex.
  - Example: 65₈ → 6=110, 5=101 → 110101₂ → **0011 0101** → 3 5 → **35₁₆**
- **Hex → Octal:** Hex → 4-bit binary → regroup into 3-bit → octal.
  - Example: 2D₁₆ → 2=0010, D=1101 → 00101101₂ → **000 101 101** → 0 5 5 → **55₈**

---

## 4. Integer Representation

### 4.1 Unsigned vs. Signed Integers

- **Unsigned Integers:** Only non-negative values. An n-bit register stores **0 to 2ⁿ − 1**.
- **Signed Integers:** Use the MSB as a sign bit (0 = positive, 1 = negative).

| Scheme | How Negative Is Formed | Zero Representation |
|--------|------------------------|---------------------|
| **Sign-Magnitude** | Sign bit + magnitude bits | Two zeros (+0, −0) |
| **1's Complement** | Invert all bits | Two zeros (+0, −0) |
| **2's Complement** | Invert all bits + add 1 | Single unique zero |

### 4.2 1's Complement

For an n-bit register, MSB is the sign indicator. Negative numbers are the **bitwise NOT** of the positive counterpart.

**Example: −25 in 8-bit 1's complement**
1. +25 = 00011001
2. Invert all bits → **11100110**

**Representable Range:** −(2ⁿ⁻¹ − 1) to +(2ⁿ⁻¹ − 1). For 4 bits: **−7 to +7**.

| Decimal | 1's Comp (4-bit) | Decimal | 1's Comp (4-bit) |
|---------|------------------|---------|------------------|
| +7 | 0111 | −0 | 1111 |
| +6 | 0110 | −1 | 1110 |
| +5 | 0101 | −2 | 1101 |
| +4 | 0100 | −3 | 1100 |
| +3 | 0011 | −4 | 1011 |
| +2 | 0010 | −5 | 1010 |
| +1 | 0001 | −6 | 1001 |
| +0 | 0000 | −7 | 1000 |

**Arithmetic (End-Around Carry):** To compute A − B, add A + (1's complement of B).
- If a carry-out past the MSB is generated, **wrap it around and add to the LSB** → result is positive.
- If no carry, result is negative and already in 1's complement form.

**Example: 6 − 4 in 4-bit**

```
      0 1 1 0   (+6)
    + 1 0 1 1   (−4 in 1's complement)
    ---------
    1 0 0 0 1
          + 1   (end-around carry added to LSB)
    ---------
      0 0 1 0   (+2)
```

**Limitations:** Dual zero representation (+0/−0) complicates equality checks; extra addition cycle for end-around carry → slower than 2's complement.

### 4.3 2's Complement (Industry Standard)

Negative numbers = invert all bits (1's complement) **+ add 1 to the LSB**.

**Method A: Invert and Add 1**

Example: −25 in 8-bit
1. +25 = 00011001
2. Invert → 11100110
3. Add 1 → **11100111**

**Method B: Fast Right-to-Left Scan Shortcut**
1. Starting from the LSB, copy every bit up to and including the **first 1**.
2. Invert every bit to the left of that first 1.
   - +25 = 00011001 → copy rightmost 1, flip everything left → **11100111**

**Representable Range:** −2ⁿ⁻¹ to +(2ⁿ⁻¹ − 1). For 4 bits: **−8 to +7** (one extra negative value because −0 is eliminated).

| Decimal | 2's Comp (4-bit) | Decimal | 2's Comp (4-bit) |
|---------|------------------|---------|------------------|
| +7 | 0111 | −1 | 1111 |
| +6 | 0110 | −2 | 1110 |
| +5 | 0101 | −3 | 1101 |
| +4 | 0100 | −4 | 1100 |
| +3 | 0011 | −5 | 1011 |
| +2 | 0010 | −6 | 1010 |
| +1 | 0001 | −7 | 1001 |
| 0 | 0000 | −8 | 1000 |

**Arithmetic:** To compute A − B, the CPU computes **A + (2's complement of B)** and simply **discards any carry-out** past the MSB — no end-around carry needed.

**Example: 4 − 6 in 4-bit**
- +4 = 0100
- −6 = 1010 (2's complement of 0110)
- 0100 + 1010 = 1110 (no carry-out)
- 1110 is negative; taking its 2's complement gives 0010 = 2 → answer is **−2**

**Overflow Detection:** Occurs only when adding two numbers of the **same sign** produces a result with the **opposite sign** (e.g., +5 + +4 = +9 exceeds 4-bit max +7 and wraps to 1001 = −7).

### 4.4 Comparison of Signed Representations

| Feature | Sign-Magnitude | 1's Complement | 2's Complement |
|---------|----------------|----------------|----------------|
| **Zero Representation** | Two zeros (+0, −0) | Two zeros (+0, −0) | Single unique zero (0000) |
| **n-Bit Range** | −(2ⁿ⁻¹ − 1) to +(2ⁿ⁻¹ − 1) | −(2ⁿ⁻¹ − 1) to +(2ⁿ⁻¹ − 1) | −2ⁿ⁻¹ to +(2ⁿ⁻¹ − 1) |
| **Hardware Subtraction** | Requires separate subtractor | Requires end-around carry step | Uses standard adder directly |

---

## 5. Floating-Point Representation (IEEE 754)

Fractional and very large/small numbers follow the **IEEE 754 Standard** (32-bit Single Precision or 64-bit Double Precision), dividing bits into three fields similar to scientific notation:

| Field | Size (32-bit float) | Purpose |
|-------|---------------------|---------|
| **Sign Bit** | 1 bit | Positive (0) or negative (1) |
| **Exponent** | 8 bits | Stores the power of 2 using a bias |
| **Mantissa / Significand** | 23 bits | Stores significant fractional digits |

---

## 6. Binary Arithmetic

### 6.1 Binary Addition

Four basic rules (right to left, LSB → MSB):

| Operation | Sum | Carry | Decimal Equivalent |
|-----------|-----|-------|---------------------|
| 0 + 0 | 0 | 0 | 0 |
| 0 + 1 | 1 | 0 | 1 |
| 1 + 0 | 1 | 0 | 1 |
| 1 + 1 | 0 | 1 | 2 (10₂) |
| 1 + 1 + 1 (with carry) | 1 | 1 | 3 (11₂) |

**Example: 1011₂ (11) + 1101₂ (13)**

```
  Carry:   1 1 1 1
             1 0 1 1   (11)
           + 1 1 0 1   (13)
           ---------
           1 1 0 0 0   (24)
```

- Bit 0: 1 + 1 = 0, carry 1
- Bit 1: 1 + 0 + 1 (carry) = 0, carry 1
- Bit 2: 0 + 1 + 1 (carry) = 0, carry 1
- Bit 3: 1 + 1 + 1 (carry) = 1, carry 1 (written at front) → **11000₂**

### 6.2 Binary Subtraction (Direct Borrow Method)

When subtracting 1 from 0, borrow 1 from the next higher bit, turning 0 into 10₂ (= 2 decimal).

| Operation | Difference | Borrow | Explanation |
|-----------|------------|--------|-------------|
| 0 − 0 | 0 | 0 | 0 − 0 = 0 |
| 1 − 0 | 1 | 0 | 1 − 0 = 1 |
| 1 − 1 | 0 | 0 | 1 − 1 = 0 |
| 0 − 1 | 1 | 1 | Borrow 1 (2 − 1 = 1) |

**Example: 1010₂ (10) − 0110₂ (6)**

```
  Borrow:    0 10
             1 0 1 0   (10)
           - 0 1 1 0   (6)
           ---------
             0 1 0 0   (4)
```

- Bit 0: 0 − 0 = 0
- Bit 1: 1 − 1 = 0
- Bit 2: 0 − 1 requires borrowing from Bit 3 → Bit 3 becomes 0, Bit 2 becomes 10₂ (2), so 2 − 1 = 1
- Bit 3: 0 − 0 = 0 → **0100₂**

### 6.3 Binary Subtraction via 2's Complement (CPU Method)

CPUs perform **A − B** as **A + (2's complement of B)** because hardware adders are simpler than subtractors.

**Steps:**
1. Pad both numbers to the same bit width (e.g., 4 or 8 bits).
2. Find the 2's complement of the subtrahend (B): invert all bits, add 1.
3. Add this result to the minuend (A).
4. Check the carry-out:
   - **Carry-out = 1:** Discard the extra carry bit; remaining bits give the positive answer.
   - **Carry-out = 0:** Answer is negative and already in 2's complement form (take its 2's complement again to read magnitude).

**Example: 1010₂ (10) − 0110₂ (6) in 4-bit**
1. 2's complement of 0110: invert → 1001, add 1 → 1010
2. Add to 1010:

```
    1 0 1 0   (10)
  + 1 0 1 0   (−6 in 2's complement)
  ---------
  1 0 1 0 0
```

3. Discard carry-out (1): remaining 4 bits = **0100₂ (+4)**

---

## 7. Character Encoding

### 7.1 ASCII (American Standard Code for Information Interchange)

Developed in the 1960s; maps English letters, digits, punctuation, and control commands to fixed numeric codes.

- **Standard ASCII (7-bit):** 0–127 (128 characters)
  - **Control Characters (0–31, 127):** Non-printable commands — NUL (0), LF/Newline (10), CR/Carriage Return (13), ESC (27)
  - **Printable Characters (32–126):** Space (32), digits '0'–'9' (48–57), uppercase 'A'–'Z' (65–90), lowercase 'a'–'z' (97–122)
- **Extended ASCII (8-bit):** 0–255; adds 128 extra symbols (accented European letters, math symbols, box-drawing graphics)

**Memory Storage:** Each ASCII character occupies **1 byte** (8 bits) in consecutive memory addresses. 'A' (65 = 01000001₂) and 'a' (97 = 01100001₂) differ only in the 6th bit (difference of 32) → case conversion is a single bit-flip.

### 7.2 Unicode

Assigns every character in every writing system a unique universal identifier called a **Code Point**, written as **U+XXXX** (hexadecimal):
- 'A' = U+0041, 'अ' (Devanagari A) = U+0905, '😊' = U+1F60A

Unicode defines code points; **Unicode Transformation Formats (UTF)** define how those code points are encoded into bytes:

| Encoding | Length | Details |
|----------|--------|---------|
| **UTF-8** | 1–4 bytes (variable) | Dominant web/OS encoding. 1 byte for ASCII (U+0000–U+007F) → 100% backward-compatible with ASCII. 2 bytes for Latin extensions/Greek/Cyrillic/Arabic. 3 bytes for Indian scripts (Devanagari, Bengali, Tamil) and East Asian scripts. 4 bytes for rare scripts and emojis. |
| **UTF-16** | 2 or 4 bytes (variable) | 2 bytes for most common characters (Basic Multilingual Plane); 4 bytes (surrogate pairs) for supplementary characters like emojis. Used internally by Windows, Java, JavaScript. |
| **UTF-32** | 4 bytes (fixed) | Every code point stored in exactly 4 bytes. Fast for direct character indexing but wastes RAM for English text. |

### 7.3 ASCII vs. Unicode Comparison

| Feature | ASCII (7-bit / Extended 8-bit) | Unicode (UTF-8 / UTF-16 / UTF-32) |
|---------|-------------------------------|-----------------------------------|
| **Character Capacity** | 128 (or 256) characters | Over 1.1 million possible code points (~150,000+ assigned) |
| **Language Support** | English & basic Western European only | Virtually all world scripts, technical symbols, emojis |
| **Memory Size per Character** | Fixed 1 byte | 1–4 bytes (UTF-8), 2 or 4 bytes (UTF-16), or 4 bytes (UTF-32) |
| **ASCII Compatibility** | Native | UTF-8 is strictly identical to 7-bit ASCII for codes 0–127 |

### 7.4 String Storage in Memory

A sequence of characters (a string) is stored across **contiguous byte addresses**.

**Example: "CAT" in ASCII/UTF-8**

| Address | Character | Decimal | Hex | Binary |
|---------|-----------|---------|-----|--------|
| 0x1000 | 'C' | 67 | 0x43 | 01000011₂ |
| 0x1001 | 'A' | 65 | 0x41 | 01000001₂ |
| 0x1002 | 'T' | 84 | 0x54 | 01010100₂ |

**String Termination & Length Tracking:**
- **Null-Terminated Strings (C/C++):** Extra null byte (0x00 / '\0') at address 0x1003 marks the end.
- **Length-Prefixed Strings (Java/Python/Rust):** String object stores its explicit byte/character length in a metadata header alongside the character buffer.

**Endianness & Byte Order Mark (BOM):** Multi-byte encodings like UTF-16/UTF-32 depend on CPU byte order (Little-Endian vs. Big-Endian) and sometimes place a **BOM (U+FEFF)** at the start of a file/stream so software knows how to read the bytes.

---

## 8. Multimedia Representation

Analog media is digitized via **sampling** and **quantization**:
- **Images:** Stored as grids of pixels, each holding RGB color bit values.
- **Audio:** Stored as discrete amplitude samples per second.

---

## 9. Quick Reference Links

| Topic | Link |
|-------|------|
| Number System & Base Conversions | [GeeksforGeeks](https://www.geeksforgeeks.org/number-system-and-base-conversions/) |

---

*Notes compiled from the provided source material. Use the conversion examples and comparison tables for self-testing.*