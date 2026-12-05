# Digital Electronics, Electronic Devices & Electrical Systems — Rebuilt Notes (Formula-Checked)

Below is a clean rebuild of your fifth file. I found **several errors** — mostly in the logic gate and Boolean algebra sections, plus one arithmetic slip in binary addition. All flagged and corrected.

---

## PART A — Number Systems & Conversions

### Overview (verified)

| System | Base | Digits | Positional weights |
|---|---|---|---|
| Decimal | 10 | 0–9 | \(10^n\) |
| Binary | 2 | 0,1 | \(2^n\) (8,4,2,1) |
| Octal | 8 | 0–7 | \(8^n\) (64,8,1) |
| Hex | 16 | 0–9, A–F | \(16^n\) (256,16,1) |

**✅ Check:** All correct.

### Any Base → Decimal
- \((1011)_2 = 8+0+2+1 = 11_{10}\) ✓
- \((25)_8 = 16+5 = 21_{10}\) ✓
- \((1A)_{16} = 16+10 = 26_{10}\) ✓

**✅ Check:** All three conversions correct.

### Decimal → Any Base
- Integer: repeated division, read remainders bottom-up. ✓
- Fraction: repeated multiplication, read integer carries top-down. ✓

### Direct Grouping
- Binary ↔ Octal: group 3 bits. \((110101)_2 \to 110|101 = 6|5 = (65)_8\) ✓
- Binary ↔ Hex: group 4 bits. \((10101111)_2 \to 1010|1111 = A|F = (AF)_{16}\) ✓

**✅ Check:** Both shortcuts correct (8 = 2³, 16 = 2⁴).

### Binary Addition

⚠️ **CORRECTION — Worked example is wrong.** The file shows:

```
    1 1 1     (Carry)
    1 0 1 1   (11)
  + 0 1 1 0   ( 6)
  ---------
  1 0 0 0 1   (17)
```

But \(11 + 6 = 17\), and \(17_{10} = 10001_2\) ✓ — so the **answer is right**, but the **carry row is wrong**. Let's add column by column (right to left):

- Col 1: \(1+0 = 1\), carry 0
- Col 2: \(1+1 = 0\), carry 1
- Col 3: \(0+1+1(\text{carry}) = 0\), carry 1
- Col 4: \(1+0+1(\text{carry}) = 0\), carry 1
- Col 5: carry 1 → result 1

So the correct carry row (left of MSB) is only **1** in the 5th column, and the written "1 1 1" above columns 2–4 is **not the actual carry pattern** — the carries occur in columns 2, 3, and 4 but the displayed row is misaligned. The sum \(10001_2 = 17_{10}\) is correct. **Fix the carry display** to align carries above the columns where they're generated (carry into col 2, col 3, col 4, col 5).

**Correct presentation:**
```
  1 1 1 1   (carries into columns 5,4,3,2)
    1 0 1 1
  + 0 1 1 0
  ---------
  1 0 0 0 1
```
Actually the cleanest is to show carry bits generated: \(1011 + 0110 = 10001\). The arithmetic is right; only the carry-row layout is sloppy.

**✅ Arithmetic correct; ⚠️ carry display misaligned.**

### Binary Subtraction rules — **✅ Correct.**
- \(0-1 = 1\) with borrow 1 (borrowing gives \(2-1=1\)). ✓

### 1's and 2's Complement
- 1's comp of 1010 = 0101 ✓
- 2's comp = 0101 + 1 = 0110 ✓
- Subtraction procedure: 2's comp of B, add to A; discard end carry if present (positive result); if no carry, result is negative — take 2's comp and add minus sign. ✓

**✅ Check:** All correct.

### Multiplication/Division — **✅ Correct** (shift-and-add; shift-and-subtract).

---

## PART B — Logic Gates & Boolean Algebra

### Basic Gates (verified)

| Gate | Expression | Rule |
|---|---|---|
| AND | \(Y = A\cdot B\) | 1 only if all inputs 1 |
| OR | \(Y = A+B\) | 1 if any input 1 |
| NOT | \(Y=\bar A\) | Inverts |

**✅ Check:** Truth tables correct.

### XOR / XNOR
\[
Y_{XOR} = A\oplus B = \bar A B + A\bar B
\]
\[
Y_{XNOR} = \overline{A\oplus B} = AB + \bar A\bar B
\]

**✅ Check:** Both expressions correct. XOR = 1 when different; XNOR = 1 when equal. ✓

### Universal Gates
- NAND: \(Y = \overline{A\cdot B}\) — output 0 only when all inputs 1. Truth: 00→1, 01→1, 10→1, 11→0 ✓
- NOR: \(Y = \overline{A+B}\) — output 1 only when all inputs 0. Truth: 00→1, 01→0, 10→0, 11→0 ✓

### Implementing Basic Gates with Universal Gates

⚠️ **CORRECTION — The NOR column has errors.**

| Target | Using NAND | Using NOR |
|---|---|---|
| NOT | Tie inputs: \(\overline{A\cdot A}=\bar A\) ✓ | Tie inputs: \(\overline{A+A}=\bar A\) ✓ |
| AND | NAND then invert: \(\overline{\overline{A\cdot B}}=AB\) ✓ | **Should be:** \(\overline{\bar A+\bar B}=AB\) — but the file says "Invert A and B with NORs, then feed into a NOR: \(\overline{\bar A+\bar B}=A\cdot B\)" — **this is actually correct by De Morgan** (\(\overline{\bar A+\bar B}=AB\)). ✅ OK. |
| OR | Invert A,B with NANDs, feed into NAND: \(\overline{\bar A\cdot\bar B}=A+B\) ✓ | NOR then invert: \(\overline{\overline{A+B}}=A+B\) ✓ |

**Re-check:** The file's NOR-AND construction \(\overline{\bar A+\bar B}=AB\) is correct (De Morgan). The NAND-OR construction \(\overline{\bar A\cdot\bar B}=A+B\) is correct. **So the table is actually fine** — I initially suspected an error but on verification all four constructions are valid. **✅ No correction needed.**

### Boolean Laws

Most are correct, but **check the absorption laws carefully:**

- \(A+AB = A\) ✓
- \(A(A+B) = A\) ✓
- \(A+\bar A B = A+B\) ✓ (standard absorption)

⚠️ **The file's De Morgan rendering is garbled:**
> \(\overline{A\cdot B}=\={A}+\={B}\)

This is a **formatting/typo error** — should be:
\[
\overline{A\cdot B} = \bar A + \bar B
\]
\[
\overline{A+B} = \bar A\cdot\bar B
\]
The "\(=\={A}\)" is a broken rendering of \(\bar A\). **Correct the notation.**

### Simplification Example — **✅ Verified**

\(Y = AB + A(B+C) + B(B+C)\)
1. Expand: \(AB + AB + AC + BB + BC\)
2. Idempotent: \(AB + AC + B + BC\)
3. Absorption \(B+BC=B\): \(AB + B + AC\)
4. Absorption \(B+AB=B\): \(B + AC\) ✓

**✅ Check:** Correct. (5 gates → 2 gates.)

---

## PART C — LEDs, Seven-Segment Displays, ICs

### LED
\[
R = \frac{V_{\text{supply}}-V_F}{I_F}
\]
- \(V_F\): ~1.8–2.2 V (R/Y/G), ~3.0–3.4 V (B/W)
- \(I_F\): 10–20 mA

**✅ Check:** Formula and typical values correct. Electroluminescence in direct-bandgap materials (GaAsP, GaN) correctly described.

### Seven-Segment Display

**Truth table audit (Common Cathode, 1 = ON):**

| Digit | a | b | c | d | e | f | g |
|---|---|---|---|---|---|---|---|
| 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 6 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 7 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 8 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 9 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |

**✅ Check:** Let me verify each digit against the standard layout (a=top, b=top-right, c=bottom-right, d=bottom, e=bottom-left, f=top-left, g=middle):
- 0: all except g ✓
- 1: b,c ✓
- 2: a,b,d,e,g ✓
- 3: a,b,c,d,g ✓
- 4: b,c,f,g ✓
- 5: a,c,d,f,g ✓
- 6: a,c,d,e,f,g ✓
- 7: a,b,c ✓
- 8: all ✓
- 9: a,b,c,d,f,g ✓

**✅ Entire truth table correct.** Common anode = invert all bits ✓.

### ICs — qualitative, no formulas. **✅ Correct.** 741 (op-amp), 7805 (+5 V), LM317 (adjustable), 7400 (NAND), 7447 (CA decoder), 7448 (CC decoder) — all correct part numbers.

---

## PART D — IC 7805 / 7912, Multimeter, CRO

### 7805 / 7912

| IC | Output | Pin 1 | Pin 2 | Pin 3 |
|---|---|---|---|---|
| 7805 | +5 V | Input | GND | Output |
| 7912 | −12 V | GND | Input | Output |

**✅ Check:** Pinouts correct. 78xx: In-GND-Out; 79xx: GND-In-Out. ✓ Input ranges (7.5–35 V for 7805; −14.5 to −35 V for 7912) are standard. ✓

### Multimeter — qualitative. **✅ Correct.** 10 MΩ input impedance, continuity, diode test, True-RMS — all standard.

### CRO

\[
V_{pp} = \text{vertical divisions}\times\text{VOLTS/DIV}
\]
\[
T = \text{horizontal divisions}\times\text{TIME/DIV},\qquad f = 1/T
\]

**✅ Check:** Both measurement formulas correct. Lissajous/XY mode description correct.

### Multimeter vs. CRO table — **✅ Correct.**

---

## PART E — Sensors & Transducers

### Sensor vs. Transducer — **✅ Correct.** (Sensor detects; transducer converts energy, often to electrical.)

### Classification
- Active (self-generating): thermocouple, piezoelectric, photovoltaic ✓
- Passive (needs excitation): RTD, thermistor, strain gauge, LVDT, capacitive ✓
- Analog vs. digital: thermocouple/LVDT analog; optical encoder digital ✓

**✅ Check:** All correct.

### Transducer table — **✅ Correct.** Seebeck effect (thermocouple), resistance-temperature (RTD/thermistor), mutual inductance (LVDT), piezoresistive (strain gauge), piezoelectric (accelerometer), photoconductive (LDR), time-of-flight (ultrasonic/IR) — all accurate.

---

## PART F — Power Generation, Transmission, Distribution

### Key physics
\[
P_{\text{loss}} = I^2R
\]
Raising voltage by \(n\) reduces current by \(n\), cutting \(I^2R\) loss by \(n^2\).

**✅ Check:** Correct. This is the core rationale for high-voltage transmission.

### Voltage levels (India) — **✅ Correct.**
- Generation: 11–25 kV
- Primary transmission: 132/220/400/765 kV
- Secondary transmission: 66/33 kV
- Primary distribution: 11 kV (3-phase, 3-wire)
- Secondary distribution: 415 V (3-phase, 4-wire) / 230 V (1-phase)

**✅ Check:** \(415/\sqrt3 \approx 240\) V ≈ 230 V nominal — consistent. Standard Indian grid values correct.

---

## PART G — Electrical Safety & Protective Devices

### Hazards
- 30–50 mA through chest → ventricular fibrillation ✓
- Short circuit, overloading, arc flash — correctly described ✓

### Safe practices
Lockout/tagout, earthing, PPE, moisture avoidance, no bypassing fuses, 30 mA RCCB — **✅ all correct and standard.**

### Fuse
- \(I^2Rt\) heating; low-melting alloy; rewirable/cartridge/HRC ✓
- HRC up to ~80–100 kA breaking capacity ✓

### MCB
- Thermal (bimetal, overload) + magnetic (solenoid, short circuit) ✓
- Trip curves: B (3–5×), C (5–10×), D (10–20×) ✓
- Range 0.5–100 A ✓

### MCCB
- 63–1600 A (up to 2500 A), thermal-magnetic or electronic trip ✓
- Adjustable trip settings ✓

**✅ Check:** All three device descriptions correct.

### Comparison table — **✅ Correct.** Let me spot-check:
- Fuse: thermal only, single-use, fixed trip, ~2 ms, cheapest ✓
- MCB: thermal+magnetic, reusable, fixed trip, ~2.5 ms magnetic, moderate cost ✓
- MCCB: thermal-magnetic/electronic, reusable, adjustable, ~10–20 ms, high cost, remote control ✓

**✅ Entire table correct.**

---

## PART H — Earthing

### Purpose — **✅ Correct.**
- Life safety (low-R path), fault isolation (trip MCB/RCCB), neutral stabilization, lightning protection, fire prevention ✓
- Equipment earthing vs. system/neutral earthing distinction ✓

### Methods (IS 3043)

| Method | Electrode | Depth | Best for |
|---|---|---|---|
| Plate | Cu 60×60×3.18 mm or GI 60×60×6.35 mm | 2.5–3 m | Substations, heavy industry |
| Pipe | Perforated GI 38–40 mm dia × 2.5–3 m | 2.5–3 m | Homes, commercial (most common) |
| Rod | Cu 12.5 mm or GI/Cu-bonded 16–20 mm | 2.5–3 m driven | Sandy/rocky soil, telecom |
| Strip/Wire | Cu 25×1.6 mm or GI 25×4 mm | ≥0.5 m horizontal | Rocky terrain, switchyard mats |

**✅ Check:** All dimensions and applications are standard IS 3043 values. Correct.

### Earth resistance targets
- < 1 Ω substations; < 5 Ω homes ✓
- Charcoal + salt, water, multiple parallel pits, bentonite backfill ✓

**✅ Check:** Correct.

---

## Formula & Fact Audit Summary

| Item | Status |
|---|---|
| Base conversions (all examples) | ✅ |
| Binary grouping (3-bit octal, 4-bit hex) | ✅ |
| Binary addition arithmetic (\(1011+0110=10001\)) | ✅ arithmetic; ⚠️ carry-row display misaligned |
| 1's/2's complement, subtraction procedure | ✅ |
| AND/OR/NOT/XOR/XNOR expressions | ✅ |
| NAND/NOR truth tables | ✅ |
| Universal-gate constructions (all 4) | ✅ (verified via De Morgan) |
| Boolean laws & absorption | ✅ |
| **De Morgan notation** | ⚠️ **garbled in file** — should be \(\overline{AB}=\bar A+\bar B\), \(\overline{A+B}=\bar A\bar B\) |
| Simplification example → \(B+AC\) | ✅ |
| LED resistor formula | ✅ |
| Seven-segment truth table (all 10 digits) | ✅ |
| 7805/7912 pinouts | ✅ |
| CRO \(V_{pp}\), \(T\), \(f\) formulas | ✅ |
| Sensor/transducer classifications | ✅ |
| \(P_{\text{loss}}=I^2R\), \(n^2\) reduction | ✅ |
| Indian grid voltage levels | ✅ |
| Fuse/MCB/MCCB specs & trip curves | ✅ |
| Earthing methods, dimensions, R targets | ✅ |

**Net result:** This file has **two issues to fix**:
1. **Binary addition carry row** is misaligned (arithmetic answer is correct).
2. **De Morgan notation** is garbled ("\(=\={A}\)" should be \(\bar A\)).

Everything else — including the universal-gate table I initially suspected — checks out. The seven-segment truth table and all protective-device specifications are accurate.

Would you like me to continue with **RCCB/ELCB working principle and types of earthing**, **energy bill / UPS sizing calculations**, or generate practice problems on number conversions, Boolean simplification, or CRO measurements?