# Passive Circuit Elements: Resistance, Inductance, and Capacitance

Resistance, inductance, and capacitance are all passive circuit elements because they can only absorb, store, or dissipate electrical energy rather than generate or amplify it.

## 1. Active vs. Passive Elements

In electrical engineering, circuit elements are classified based on how they handle energy:

- **Active Elements:** Components capable of supplying electrical energy (power gain) to a circuit continuously or controlling the flow of power.
  - **Examples:** Voltage sources (batteries, generators), current sources, transistors (BJT, MOSFET), and operational amplifiers (Op-Amps).
- **Passive Elements:** Components that cannot generate power on their own; they either dissipate energy as heat or temporarily store it in electric or magnetic fields and return it later.
  - **Examples:** Resistors, inductors, capacitors, and transformers.

## 2. Resistance, Inductance, and Capacitance (The Three Basic Passive Elements)

### A. Resistance (R) — Energy Dissipating Element

- **Definition:** The property of a material that opposes the flow of electric current.
- **Unit:** Ohm (Ω)
- **Energy Behavior:** Purely dissipative. It converts electrical energy directly into heat (P = I²R) and cannot store or return energy to the circuit.
- **Voltage-Current Relationship (Ohm's Law):**

\[
v(t) = i(t) \cdot R
\]

  - Voltage and current are always in phase (0° phase difference) in an AC circuit.

### B. Inductance (L) — Magnetic Energy Storing Element

- **Definition:** The property of a conductor (usually a coil) that opposes any change in electric current flowing through it by inducing an electromotive force (EMF).
- **Unit:** Henry (H)
- **Energy Behavior:** Conservative (storage). It stores electrical energy in a magnetic field when current increases and releases that exact energy back into the circuit when current decreases (\(E_L = \frac{1}{2} L I^2\)). An ideal inductor dissipates zero average power.
- **Voltage-Current Relationship:**

\[
v(t) = L\frac{di(t)}{dt}
\]

  - Acts like a short circuit to steady DC (\(\frac{di}{dt} = 0\)).
  - In an AC circuit, current lags voltage by 90°.

### C. Capacitance (C) — Electric Energy Storing Element

- **Definition:** The ability of a two-conductor system separated by a dielectric to store electric charge and oppose any change in voltage across it.
- **Unit:** Farad (F)
- **Energy Behavior:** Conservative (storage). It stores electrical energy in an electrostatic (electric) field between its plates when voltage rises and releases it back when voltage drops (\(E_C = \frac{1}{2} C V^2\)). An ideal capacitor dissipates zero average power.
- **Voltage-Current Relationship:**

\[
i(t) = C\frac{dv(t)}{dt}
\]

  - Acts like an open circuit to steady DC (\(\frac{dv}{dt} = 0\)).
  - In an AC circuit, current leads voltage by 90°.

## Summary Comparison Table

| Property | Resistor (R) | Inductor (L) | Capacitor (C) |
|---|---|---|---|
| Element Type | Passive | Passive | Passive |
| Unit | Ohm (Ω) | Henry (H) | Farad (F) |
| Energy Action | Dissipates energy as heat | Stores energy in a magnetic field | Stores energy in an electric field |
| Power / Energy Formula | P = I²R | \(E = \frac{1}{2} L I^2\) | \(E = \frac{1}{2} C V^2\) |
| V-I Relation | v = IR | \(v = L \frac{di}{dt}\) | \(i = C \frac{dv}{dt}\) |
| Opposes | Flow of current | Sudden change in current | Sudden change in voltage |
| Steady DC Behavior | Normal resistance | Short circuit | Open circuit |
| AC Phase Relationship | V and I in phase (0°) | I lags V by 90° | I leads V by 90° |

---

Are you following a specific syllabus (such as Basic Electrical Engineering — Unit 1)? If you'd like to continue through 1.2 (Voltage & Current Sources) or Ohm's Law & Kirchhoff's Laws, share the next topic!

# Classification of Electrical Circuit Elements

Electrical circuit elements are classified by current direction into bilateral and unilateral elements, and by their voltage-current relationship into linear and nonlinear elements.

## 1. Bilateral vs. Unilateral Elements

This classification depends on whether the impedance or behavior of the component stays the same when the direction of current is reversed.

### Bilateral Elements

- **Definition:** Elements that offer the same impedance (resistance/reactance) to current flowing in either direction. Reversing the polarity of the applied voltage does not change the magnitude of the current.
- **V-I Graph:** Symmetrical in opposite quadrants (1st and 3rd quadrants).
- **Examples:** Resistors (R), inductors (L), capacitors (C), and transmission lines.

### Unilateral Elements

- **Definition:** Elements whose properties change when the direction of current or voltage polarity is reversed. They typically allow current to flow easily in only one direction.
- **V-I Graph:** Asymmetrical in opposite quadrants.
- **Examples:** P-N junction diodes, Zener diodes, BJTs, FETs, and SCRs (thyristors).

### Quick Comparison: Bilateral vs. Unilateral

| Feature | Bilateral Element | Unilateral Element |
|---|---|---|
| Effect of Reversing Current | Behavior and impedance remain unchanged. | Behavior and impedance change drastically. |
| V-I Characteristic Symmetry | Symmetrical in 1st & 3rd quadrants. | Asymmetrical across quadrants. |
| Examples | Resistor, Inductor, Capacitor | Diode, Transistor, SCR |

## 2. Linear vs. Nonlinear Elements

This classification depends on whether the element obeys Ohm's Law and the Principle of Superposition (homogeneity and additivity).

### Linear Elements

- **Definition:** Elements in which the voltage and current are directly proportional to each other at all times. Their parameter values (R, L, or C) remain constant regardless of the applied voltage or current.
- **Key Property:** They obey the Superposition Theorem, and their V-I characteristic is a straight line passing through the origin.
- **Examples:** Ideal resistors, air-core inductors, and standard linear capacitors.

### Nonlinear Elements

- **Definition:** Elements in which the voltage and current are not directly proportional. Their resistance or reactance changes with variations in applied voltage, current, or temperature.
- **Key Property:** They do not obey the Superposition Theorem, and their V-I characteristic is a curve (or a line not passing through the origin).
- **Examples:** Semiconductor diodes, transistors, iron-core inductors (due to magnetic saturation), thermistors, and varistors.

### Quick Comparison: Linear vs. Nonlinear

| Feature | Linear Element | Nonlinear Element |
|---|---|---|
| V-I Relationship | Directly proportional (\(V \propto I\)) | Not directly proportional |
| V-I Graph Shape | Straight line passing through origin | Curved or piecewise-linear graph |
| Element Value (R, L, C) | Remains constant | Varies with voltage, current, or temperature |
| Superposition Theorem | Applicable | Not applicable |
| Examples | Constant Resistor, Air-core Inductor | Diode, BJT, Iron-core Inductor |

## Summary Note

- Most basic passive components (R, L, C) are **linear and bilateral**.
- Most semiconductor devices (diodes, transistors) are **nonlinear and unilateral**.

---

Ready for 1.3 (Voltage and Current Sources — Ideal vs. Practical, Dependent vs. Independent) or Source Transformation? Share the next syllabus topic to keep going!

# Ohm's Law and Kirchhoff's Laws

Ohm's Law defines the relationship between voltage, current, and resistance in a conductor, while Kirchhoff's Current Law (KCL) and Kirchhoff's Voltage Law (KVL) govern the conservation of charge and energy across any electrical network.

## 1. Ohm's Law

- **Statement:** At a constant temperature and unchanged physical conditions, the electric current (\(I\)) flowing through a conductor is directly proportional to the potential difference (\(V\)) applied across its ends.
- **Formula:**

\[
V = I \cdot R \quad \implies \quad I = \frac{V}{R} \quad \text{and} \quad R = \frac{V}{I}
\]

  - \(V\): Voltage in Volts (V)
  - \(I\): Current in Amperes (A)
  - \(R\): Resistance in Ohms (Ω)

- **Limitations of Ohm's Law:**
  - Does not apply to nonlinear/unilateral elements (such as diodes, transistors, and thyristors).
  - Does not hold if temperature or physical dimensions change significantly (e.g., incandescent lamp filaments).

## 2. Kirchhoff's Current Law (KCL) — Conservation of Charge

- **Statement:** The algebraic sum of currents entering a node (junction) is equal to zero at any instant—meaning the total current entering a node equals the total current leaving it.
- **Mathematical Form:**

\[
\sum I_{\text{in}} = \sum I_{\text{out}} \quad \text{or} \quad \sum I = 0
\]

- **Sign Convention:**
  - Currents entering the node are taken as positive (+).
  - Currents leaving the node are taken as negative (-).

- **Example:** If \(I_{1}\) and \(I_{2}\) enter a junction while \(I_{3}\) and \(I_{4}\) leave it:

\[
I_{1} + I_{2} - I_{3} - I_{4} = 0 \implies I_{1} + I_{2} = I_{3} + I_{4}
\]

- **Application:** Forms the basis of Nodal Analysis.

## 3. Kirchhoff's Voltage Law (KVL) — Conservation of Energy

- **Statement:** The algebraic sum of all voltages (EMFs and voltage drops) around any closed loop or mesh in a circuit is equal to zero.
- **Mathematical Form:**

\[
\sum V = 0 \quad \text{or} \quad \sum \text{EMF} = \sum IR \text{ drops}
\]

- **Sign Convention (tracing a loop in a chosen direction):**
  - **Voltage Source:** Moving from \(-\) to \(+\) is a rise (+V); moving from \(+\) to \(-\) is a drop (-V).
  - **Resistor:** Moving with the current direction is a voltage drop (-IR); moving against the current direction is a voltage rise (+IR).

- **Application:** Forms the basis of Mesh (Loop) Analysis.

## Quick Comparison: KCL vs. KVL

| Feature | Kirchhoff's Current Law (KCL) | Kirchhoff's Voltage Law (KVL) |
|---|---|---|
| Applies To | A node or junction | A closed loop or mesh |
| Fundamental Principle | Conservation of electric charge | Conservation of energy |
| Equation | \(\sum I = 0\) | \(\sum V = 0\) |
| Circuit Analysis Method | Nodal Analysis | Mesh Analysis |

---

Would you like to solve numerical problems using KCL and KVL, or continue to the next syllabus topic such as Voltage/Current Division Rules, Nodal & Mesh Analysis, or Network Theorems?


# Series/Parallel Circuits, Sources, and Source Transformation

Series and parallel connections define how components share voltage and current, while voltage/current sources and source transformation let you model power supplies and simplify complex electrical networks.

## 1. Series and Parallel Circuits

### A. Series Circuit

Components are connected end-to-end, forming a single continuous path for current.

- **Current:** Same through every component (\(I_{\text{total}} = I_1 = I_2 = I_3\)).
- **Voltage:** Divides across components (\(V_{\text{total}} = V_1 + V_2 + V_3\)).
- **Equivalent Resistance:** \(R_{\text{eq}} = R_1 + R_2 + R_3\)
- **Voltage Division Rule (for two resistors):**

\[
V_{1} = V_{\text{total}} \cdot \frac{R_{1}}{R_{1}+R_{2}}, \quad V_{2} = V_{\text{total}} \cdot \frac{R_{2}}{R_{1}+R_{2}}
\]

### B. Parallel Circuit

Components are connected across the same two nodes, creating multiple paths for current.

- **Voltage:** Same across every branch (\(V_{\text{total}} = V_1 = V_2 = V_3\)).
- **Current:** Divides among branches (\(I_{\text{total}} = I_1 + I_2 + I_3\)).
- **Equivalent Resistance:** \(\frac{1}{R_{\text{eq}}} = \frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3}\) (For two resistors: \(R_{\text{eq}} = \frac{R_1 R_2}{R_1 + R_2}\))
- **Current Division Rule (for two resistors):**

\[
I_{1} = I_{\text{total}} \cdot \frac{R_{2}}{R_{1}+R_{2}}, \quad I_{2} = I_{\text{total}} \cdot \frac{R_{1}}{R_{1}+R_{2}}
\]

## 2. Voltage and Current Sources

Sources supply electrical energy to a circuit and are categorized as ideal or practical (as well as independent or dependent).

### A. Voltage Sources

- **Ideal Voltage Source:** Maintains a constant terminal voltage (\(V_{S}\)) regardless of the current drawn by the load. Its internal series resistance is zero (\(R_{\text{int}} = 0\)).
- **Practical Voltage Source:** Modeled as an ideal voltage source (\(V_{S}\)) in series with an internal resistance (\(R_{S}\)). Terminal voltage drops slightly as load current increases:

\[
V_{L} = V_{S} - I_{L}R_{S}
\]

### B. Current Sources

- **Ideal Current Source:** Delivers a constant current (\(I_{S}\)) regardless of the voltage across its terminals. Its internal parallel resistance is infinite (\(R_{\text{int}} = \infty\)).
- **Practical Current Source:** Modeled as an ideal current source (\(I_{S}\)) in parallel with an internal resistance (\(R_{P}\)). Load current decreases slightly as terminal voltage rises:

\[
I_{L} = I_{S} - \frac{V_{L}}{R_{P}}
\]

### Comparison: Ideal vs. Practical Sources

| Source Type | Ideal Model | Practical Model | Internal Resistance |
|---|---|---|---|
| Voltage Source | Constant \(V_{S}\) for any load | \(V_{S}\) in series with \(R_{S}\) | 0 Ω (Ideal) / Very low (Practical) |
| Current Source | Constant \(I_{S}\) for any load | \(I_{S}\) in parallel with \(R_{P}\) | ∞ Ω (Ideal) / Very high (Practical) |

> **Note:** Sources are also classified as **Independent**—output value is fixed—or **Dependent/Controlled**—output depends on a voltage or current elsewhere in the circuit, such as VCVS, CCVS, VCCS, and CCCS.

## 3. Source Transformation

Source transformation is the technique of replacing a practical voltage source with an equivalent practical current source (or vice versa) so that both deliver the exact same voltage and current to any external load connected across terminals A–B.

### Conversion Formulas

1. **Voltage Source to Current Source:**
   - Given a voltage source \(V_{S}\) in series with resistor R:
   - Convert to a current source \(I_{S}\) in parallel with the same resistor R, where:

\[
I_{S} = \frac{V_{S}}{R}
\]

   - **Direction rule:** The current source arrow points toward the positive (+) terminal of the original voltage source.

2. **Current Source to Voltage Source:**
   - Given a current source \(I_{S}\) in parallel with resistor R:
   - Convert to a voltage source \(V_{S}\) in series with the same resistor R, where:

\[
V_{S} = I_{S} \cdot R
\]

   - **Polarity rule:** The positive (+) terminal of the voltage source is placed on the side where the current arrow points.

### Key Conditions & Rules

- Only **practical sources** (with finite, non-zero series/parallel resistance) can be transformed. Ideal voltage sources (R = 0) and ideal current sources (R = ∞) cannot be converted directly.
- The resistance value **R stays identical**—only its connection changes from series to parallel (or vice versa).
- Source transformation also works for **dependent sources**, provided the controlling variable is outside the transformed branch.

---

Would you like to solve step-by-step source transformation examples, or move on to Nodal & Mesh Analysis or Star-Delta (Y–Δ) Transformation next?


# Mesh and Nodal Analysis

Mesh analysis uses Kirchhoff's Voltage Law (KVL) to solve for unknown loop currents in planar circuits, while nodal analysis uses Kirchhoff's Current Law (KCL) to solve for unknown node voltages in any circuit.

## 1. Mesh Analysis (Loop Current Method)

Mesh analysis applies KVL around independent closed loops (meshes—loops that do not contain any other loops inside them) to find circulating mesh currents. Note that mesh analysis works only for **planar circuits** (circuits that can be drawn on a flat surface without crossing wires).

### Step-by-Step Procedure

1. **Identify Meshes:** Count the independent meshes (m) and assign a circulating mesh current (\(I_1, I_2, \dots, I_m\)) to each—conventionally all in the clockwise direction.
2. **Convert Sources (if needed):** If practical current sources exist, convert them into equivalent voltage sources using source transformation (or use a **supermesh** if an ideal current source lies between two meshes).
3. **Write KVL Equations:** Apply KVL (\(\sum V = 0\)) around each mesh:
   - For a resistor shared between Mesh 1 and Mesh 2, the net current is \((I_1 - I_2)\).
   - Standard matrix form: \([R][I] = [V]\)
4. **Solve Simultaneous Equations:** Use substitution, elimination, or Cramer's rule to find the mesh currents, then compute any branch current or element voltage.

### Quick Example (2-Mesh Circuit)

Suppose Mesh 1 has a 10 V source and R₁ = 2 Ω, Mesh 2 has R₂ = 3 Ω, and a shared resistor R₃ = 4 Ω sits between them:

- Mesh 1 KVL: \(10 - 2I_1 - 4(I_1 - I_2) = 0 \implies 6I_1 - 4I_2 = 10\)
- Mesh 2 KVL: \(-4(I_2 - I_1) - 3I_2 = 0 \implies -4I_1 + 7I_2 = 0\)
- Solving gives \(I_1 = 2.69\text{ A}\) and \(I_2 = 1.54\text{ A}\). Current through R₃ is \(I_1 - I_2 = 1.15\text{ A}\).

## 2. Nodal Analysis (Node Voltage Method)

Nodal analysis applies KCL at principal nodes (junctions where three or more branches meet) to find unknown node voltages relative to a chosen reference node. It works for **both planar and non-planar circuits**.

### Step-by-Step Procedure

1. **Select a Reference Node (Ground):** Pick the node with the most connected branches as the reference node (0 V).
2. **Label Non-Reference Nodes:** Assign unknown node voltages (\(V_1, V_2, \dots, V_{n-1}\)) to all remaining principal nodes. (If a voltage source connects two non-reference nodes, form a **supernode**).
3. **Write KCL Equations:** At each non-reference node, apply KCL (\(\sum I_{\text{leaving}} = \sum I_{\text{entering}}\)) using Ohm's Law (\(I = \frac{V_{\text{high}} - V_{\text{low}}}{R}\)):
   - Standard matrix form: \([G][V] = [I]\), where G is conductance (\(G = 1/R\)).
4. **Solve Simultaneous Equations:** Solve for node voltages \(V_1, V_2, \dots\), and then find branch currents using \(I = \frac{\Delta V}{R}\).

### Quick Example (2-Node Circuit)

Suppose a 5 A current source enters Node 1, R₁ = 2 Ω connects Node 1 to ground, R₂ = 4 Ω connects Node 1 to Node 2, and R₃ = 5 Ω connects Node 2 to ground:

- Node 1 KCL: \(\frac{V_1 - 0}{2} + \frac{V_1 - V_2}{4} = 5 \implies 0.75V_1 - 0.25V_2 = 5\)
- Node 2 KCL: \(\frac{V_2 - V_1}{4} + \frac{V_2 - 0}{5} = 0 \implies -0.25V_1 + 0.45V_2 = 0\)
- Solving gives \(V_1 = 8.18\text{ V}\) and \(V_2 = 4.55\text{ V}\).

## Comparison: Mesh Analysis vs. Nodal Analysis

| Feature | Mesh Analysis | Nodal Analysis |
|---|---|---|
| Governing Law | Kirchhoff's Voltage Law (KVL) | Kirchhoff's Current Law (KCL) |
| Unknown Variables | Mesh (loop) currents (\(I_1, I_2, \dots\)) | Node voltages (\(V_1, V_2, \dots\)) |
| Circuit Topology | Planar circuits only | Both planar and non-planar circuits |
| Number of Equations | \(B - N + 1\) (where B = branches, N = nodes) | \(N - 1\) (where N = principal nodes) |
| Preferred When | Circuit has many series elements and voltage sources | Circuit has many parallel branches and current sources |
| Special Cases | Supermesh (when an ideal current source is shared between two meshes) | Supernode (when an ideal voltage source connects two non-reference nodes) |

---

Would you like worked examples of Supermesh and Supernode problems, or are you moving on to Network Theorems (Superposition, Thevenin's, Norton's, and Maximum Power Transfer)?

# Voltage/Current Divider Rules and Star–Delta (Y–Δ) Transformation

Voltage and current divider rules let you calculate drops and branch currents in simple series or parallel circuits without writing full KVL/KCL equations, while Star–Delta (Y–Δ) transformation converts three-terminal networks that are neither purely series nor purely parallel into solvable forms.

## 1. Voltage Divider Rule (VDR)

Applies to **series circuits**, where the same current flows through all resistors and the total applied voltage divides proportionally to each resistor's value.

- **Formula (for n resistors in series across \(V_{\text{total}}\)):**

\[
V_{x} = V_{\text{total}} \cdot \frac{R_{x}}{R_{\text{eq}}}, \quad \text{where } R_{\text{eq}} = R_{1} + R_{2} + \dots + R_{n}
\]

- **Two-Resistor Special Case:**

\[
V_{1} = V_{\text{total}} \cdot \frac{R_{1}}{R_{1}+R_{2}}, \qquad V_{2} = V_{\text{total}} \cdot \frac{R_{2}}{R_{1}+R_{2}}
\]

- **Key Takeaway:** The larger resistor drops the larger share of the voltage.

## 2. Current Divider Rule (CDR)

Applies to **parallel circuits**, where the same voltage appears across all branches and total entering current splits inversely proportional to each branch's resistance.

- **General Formula (using conductance G = 1/R):**

\[
I_{x} = I_{\text{total}} \cdot \frac{G_{x}}{G_{\text{eq}}} = I_{\text{total}} \cdot \frac{R_{\text{eq}}}{R_{x}}
\]

- **Two-Resistor Special Case (note the opposite resistor in the numerator):**

\[
I_{1} = I_{\text{total}} \cdot \frac{R_{2}}{R_{1}+R_{2}}, \qquad I_{2} = I_{\text{total}} \cdot \frac{R_{1}}{R_{1}+R_{2}}
\]

- **Key Takeaway:** The smaller resistance path carries the larger share of the current.

## 3. Star–Delta (Y–Δ) Transformation

When three resistors are connected in a bridge or three-terminal arrangement that cannot be reduced using standard series/parallel combinations, you can convert between a **Star (Y or T)** network and an equivalent **Delta (Δ or π)** network.

Assume terminals are labeled 1, 2, and 3:

- **Star (Y) resistors:** \(R_1, R_2, R_3\) connected from terminals 1, 2, 3 to a common center star point.
- **Delta (Δ) resistors:** \(R_{12}\) (between 1 & 2), \(R_{23}\) (between 2 & 3), and \(R_{31}\) (between 3 & 1).

### A. Delta to Star (Δ → Y) Conversion

- **Rule:** Each star resistor equals the product of the two adjacent delta resistors connected to that terminal, divided by the sum of all three delta resistors.

\[
R_{1} = \frac{R_{12} \cdot R_{31}}{R_{12}+R_{23}+R_{31}}
\]

\[
R_{2} = \frac{R_{12} \cdot R_{23}}{R_{12}+R_{23}+R_{31}}
\]

\[
R_{3} = \frac{R_{23} \cdot R_{31}}{R_{12}+R_{23}+R_{31}}
\]

### B. Star to Delta (Y → Δ) Conversion

- **Rule:** Each delta resistor equals the sum of all two-by-two products of the star resistors, divided by the opposite star resistor.

\[
R_{12} = \frac{R_{1}R_{2}+R_{2}R_{3}+R_{3}R_{1}}{R_{3}} = R_{1}+R_{2}+\frac{R_{1}R_{2}}{R_{3}}
\]

\[
R_{23} = \frac{R_{1}R_{2}+R_{2}R_{3}+R_{3}R_{1}}{R_{1}} = R_{2}+R_{3}+\frac{R_{2}R_{3}}{R_{1}}
\]

\[
R_{31} = \frac{R_{1}R_{2}+R_{2}R_{3}+R_{3}R_{1}}{R_{2}} = R_{3}+R_{1}+\frac{R_{3}R_{1}}{R_{2}}
\]

### Balanced Network Shortcut (All Resistors Equal)

If all three resistors in the network have the same value:

\[
R_{Y} = \frac{R_{\Delta}}{3} \qquad \text{and} \qquad R_{\Delta} = 3R_{Y}
\]

## Quick Summary Table

| Technique | Circuit Connection | Governing Formula |
|---|---|---|
| Voltage Divider | Series | \(V_x = V_{\text{total}} \left(\frac{R_x}{R_{\text{total}}}\right)\) |
| Current Divider | Parallel (2 branches) | \(I_1 = I_{\text{total}} \left(\frac{R_2}{R_1 + R_2}\right)\) |
| Delta → Star | 3-terminal Δ to Y | \(R_Y = \frac{\text{Product of adjacent } \Delta\text{ resistors}}{\text{Sum of all } \Delta\text{ resistors}}\) |
| Star → Delta | 3-terminal Y to Δ | \(R_\Delta = \frac{\text{Sum of pairwise products of } Y\text{ resistors}}{\text{Opposite } Y\text{ resistor}}\) |

---

Would you like a step-by-step Wheatstone bridge reduction problem using Star-Delta transformation, or move on to Superposition, Thevenin's, Norton's, and Maximum Power Transfer Theorems?