# Electromagnetic Induction and Inductance

Electromagnetic induction governs how changing magnetic fields generate voltage in conductors—described by Faraday's and Lenz's laws—while self-inductance and mutual inductance measure how a coil opposes current changes within itself or induces voltage in a nearby coil.

## 1. Basic Laws of Electromagnetism

### A. Faraday's Laws of Electromagnetic Induction

- **First Law:** Whenever the magnetic flux (\(\Phi\)) linking a conductor or coil changes, an electromotive force (EMF) is induced in it. The induced EMF lasts only as long as the change in flux continues.
- **Second Law:** The magnitude of the induced EMF is directly proportional to the rate of change of magnetic flux linkages (\(N\Phi\)):

\[
e = -N\frac{d\Phi}{dt}
\]

  - \(e\): Induced EMF in Volts (V)
  - \(N\): Number of turns in the coil
  - \(\frac{d\Phi}{dt}\): Rate of change of magnetic flux in Webers per second (Wb/s)

### B. Lenz's Law

- **Statement:** The direction of the induced EMF (and resulting induced current) is always such that it opposes the very cause (change in magnetic flux) producing it.
- **Significance:** Represented by the minus sign (\(-\)) in Faraday's equation, Lenz's law is a direct consequence of the Law of Conservation of Energy.

### C. Fleming's Rules (Direction of Force and Induced Current)

- **Fleming's Right-Hand Rule (Generators):** Stretch the thumb, forefinger, and middle finger of the right hand mutually perpendicular to each other:
  - **Thumb:** Direction of Motion of conductor
  - **Forefinger:** Direction of magnetic Field (North → South)
  - **Middle Finger:** Direction of Induced Current

- **Fleming's Left-Hand Rule (Motors):** Using the left hand with the same finger alignment, **Forefinger = Field**, **Middle Finger = Current**, and **Thumb = Direction of mechanical Force (Motion)**.

## 2. Self-Inductance (L)

- **Definition:** Self-inductance is the property of a single coil by which it opposes any change in the current flowing through itself by inducing a counter-EMF (self-induced EMF).
- **How it works:** When current \(i\) in a coil changes, its own magnetic flux \(\Phi\) changes, inducing an EMF in the same coil:

\[
e_{L} = -L\frac{di}{dt}
\]

- **Formulas for Self-Inductance (L):**
  - **Flux-linkage definition:** \(L = \frac{N\Phi}{I}\)
  - **Physical/core dimensions:**

\[
L = \frac{N^2}{\mathcal{R}} = \frac{\mu_0 \mu_r N^2 A}{l}
\]

  - \(\mu_{0}\): Permeability of free space (\(4\pi \times 10^{-7}\text{ H/m}\))
  - \(\mu_{r}\): Relative permeability of the core material
  - \(A\): Cross-sectional area of the core (\(\text{m}^{2}\))
  - \(l\): Mean length of the magnetic path (m)
  - \(\mathcal{R}\): Reluctance of the magnetic circuit (\(\frac{l}{\mu_{0}\mu_{r}A}\))

- **Unit:** Henry (H) — A coil has a self-inductance of 1 Henry if a current changing at 1 A/s induces an EMF of 1 Volt.

## 3. Mutual Inductance (M)

- **Definition:** Mutual inductance is the property whereby a changing current in one coil (primary coil) induces an EMF in a neighboring, magnetically coupled coil (secondary coil).
- **How it works:** A changing current \(i_{1}\) in Coil 1 creates a changing magnetic flux \(\Phi_{12}\) that links Coil 2, inducing a mutually induced EMF (\(e_{2}\)):

\[
e_{2} = -M\frac{di_{1}}{dt} \qquad \text{and similarly,} \qquad e_{1} = -M\frac{di_{2}}{dt}
\]

- **Formulas for Mutual Inductance (M):**
  - **Flux-linkage definition:** \(M = \frac{N_2 \Phi_{12}}{I_1} = \frac{N_1 \Phi_{21}}{I_2}\)
  - **Core dimensions (shared magnetic path):**

\[
M = \frac{\mu_0 \mu_r N_1 N_2 A}{l}
\]

- **Unit:** Henry (H)

### Coefficient of Coupling (k)

Not all magnetic flux produced by Coil 1 always reaches Coil 2 (some leaks into the air). The coefficient of coupling (k) measures the fraction of total flux that links both coils (\(0 \le k \le 1\)):

\[
k = \frac{\Phi_{12}}{\Phi_{1}} \implies M = k\sqrt{L_{1}L_{2}}
\]

- **k = 1 (Tightly coupled):** Ideal transformer core where 100% of flux links both coils.
- **k < 0.5 (Loosely coupled):** Air-core coils separated by distance.

## Summary Comparison: Self vs. Mutual Inductance

| Feature | Self-Inductance (L) | Mutual Inductance (M) |
|---|---|---|
| Number of Coils | Single coil | Two magnetically coupled coils |
| Induced EMF Formula | \(e = -L \frac{di}{dt}\) | \(e_2 = -M \frac{di_1}{dt}\) |
| Physical Formula | \(L = \frac{\mu_0 \mu_r N^2 A}{l}\) | \(M = \frac{\mu_0 \mu_r N_1 N_2 A}{l} = k\sqrt{L_1 L_2}\) |
| Unit | Henry (H) | Henry (H) |
| Primary Application | Chokes, inductors, filters | Transformers, wireless charging, induction coils |

---

Would you like to solve numerical problems on self/mutual inductance and series-aiding/opposing coupled coils, or move on to Magnetic Circuits (MMF, Reluctance, and B–H Curve) next?

# DC Machines: Construction, Principle, and Classification

DC machines convert mechanical energy into DC electrical energy (DC generators) or DC electrical energy into mechanical energy (DC motors), operating on electromagnetic induction and magnetic force principles with identical physical construction.

## 1. Construction of a DC Machine

A DC machine consists of two main structural parts: the stationary **stator** and the rotating **rotor (armature)**.

- **Yoke (Magnetic Frame):** The outer protective cast-iron or cast-steel frame that provides mechanical support and acts as a low-reluctance return path for magnetic flux.
- **Pole Cores and Pole Shoes:** Attached to the inside of the yoke. Pole cores carry the field winding, while flared pole shoes spread the magnetic flux uniformly into the air gap and hold the field coils in place.
- **Field Winding (Exciting Coils):** Copper coils wound around the pole cores. When supplied with DC, they act as electromagnets to produce the main working magnetic flux.
- **Armature Core:** A cylindrical drum mounted on the shaft, built from thin, insulated silicon steel laminations (to reduce hysteresis and eddy current losses) with outer slots to house the armature conductors.
- **Armature Winding:** Insulated copper coils placed inside the armature slots where EMF is induced (in a generator) or torque is developed (in a motor).
  - **Lap Winding:** Parallel paths \(A = P\) (used for high-current, low-voltage machines).
  - **Wave Winding:** Parallel paths \(A = 2\) (used for high-voltage, low-current machines).
- **Commutator:** A cylindrical assembly of wedge-shaped hard-drawn copper segments insulated by mica, mounted on the shaft. It acts as a mechanical rectifier—converting alternating EMF induced in the armature into unidirectional DC at the terminals (in generators) and reversing current direction in coils to maintain unidirectional torque (in motors).
- **Brushes and Bearings:** Carbon or graphite brushes press against the rotating commutator to collect or supply current to the external circuit, while ball/roller bearings support the shaft smoothly.

## 2. Principle of Operation

Both DC generators and DC motors share the exact same construction and are reversible.

### A. DC Generator Principle (Faraday's Law)

- When a prime mover (turbine or engine) rotates the armature conductors inside the stationary magnetic field, the conductors cut magnetic flux lines and an alternating EMF is dynamically induced in them (\(e = B l v\)).
- The commutator reverses the connections to the external load every half-rotation, delivering a unidirectional DC output voltage at the brushes.
- **EMF Equation:**

\[
E_{g} = \frac{\Phi ZN}{60} \cdot \frac{P}{A}
\]

(\(\Phi\) = flux/pole in Wb, \(Z\) = total armature conductors, \(N\) = speed in RPM, \(P\) = poles, \(A\) = parallel paths)

### B. DC Motor Principle (Lorentz Force)

- When a DC voltage is applied to the brushes, current flows through the armature conductors lying inside the magnetic field.
- Each current-carrying conductor experiences a mechanical force (\(F = B I l\), direction given by Fleming's Left-Hand Rule), creating a continuous turning moment (torque) that rotates the shaft.
- As the armature spins, it cuts magnetic flux and generates a **Back EMF** (\(E_{b}\)) that opposes the applied supply voltage \(V\):

\[
V = E_{b} + I_{a}R_{a}
\]

- **Torque Equation:**

\[
T_{a} = 0.159\,\Phi ZI_{a}\left(\frac{P}{A}\right)\text{ N}\cdot\text{m}
\]

## 3. Classification of DC Machines

DC machines are classified according to how their field winding is excited (powered):

1. **Separately Excited DC Machine:**
   - The field winding is powered by an independent external DC source separate from the armature circuit.

2. **Self-Excited DC Machine:**
   - The machine supplies its own field excitation from its armature (using residual magnetism in generators to start voltage buildup). Divided into three types:
   - **DC Shunt Machine:** Field winding (many turns of thin wire, high resistance) is connected in parallel (shunt) with the armature. Flux remains nearly constant.
   - **DC Series Machine:** Field winding (few turns of thick wire, very low resistance) is connected in series with the armature. Flux is directly proportional to load/armature current (\(\Phi \propto I_a\)).
   - **DC Compound Machine:** Contains both a shunt field winding and a series field winding on each pole.
     - **Cumulative Compound:** Series flux aids shunt flux.
     - **Differential Compound:** Series flux opposes shunt flux.
     - (Further subdivided into Long Shunt and Short Shunt based on how the shunt field is connected.)

## 4. Applications of DC Machines

| Machine Type | Key Characteristics | Common Applications |
|---|---|---|
| DC Shunt Motor | Nearly constant speed from no-load to full-load; medium starting torque. | Lathes, centrifugal pumps, fans, blowers, conveyors, machine tools. |
| DC Series Motor | Very high starting torque (\(T \propto I_a^2\)); speed drops sharply with load (never run at no-load!). | Electric traction (trains, trams), cranes, hoists, elevators, heavy winches. |
| DC Compound Motor | High starting torque (from series field) + safe no-load speed limit (from shunt field). | Rolling mills, printing presses, shears, punches, heavy reciprocating pumps. |
| DC Shunt Generator | Fairly constant terminal voltage with load. | Battery charging, excitation for AC alternators, general lighting/DC power. |
| DC Series Generator | Output voltage rises directly with load current. | Voltage boosters in DC distribution feeders. |
| DC Compound Generator | Compensates for armature voltage drop to keep load voltage nearly flat. | Long-distance DC transmission, arc welding sets (differential compound). |

---

Would you like to cover speed control and starting methods (3-point starter) of DC motors, or move on to Single-Phase Transformers (construction, EMF equation, and losses) next?