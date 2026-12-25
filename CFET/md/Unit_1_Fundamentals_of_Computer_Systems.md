# Computer Fundamentals — Study Notes

## 1. Classification of Computers

Computers are classified by **size**, **data type**, and **purpose**. Core operations run through five functional units: input, memory, arithmetic logic, control, and output.

### 1.1 By Size and Power

| Type | Description |
|------|-------------|
| **Microcomputers** | Personal devices built around a microprocessor (desktops, laptops, tablets, smartphones) |
| **Minicomputers** | Mid-sized systems supporting multiple users and medium-scale tasks simultaneously |
| **Mainframes** | High-capacity systems handling massive data and hundreds/thousands of users for large organizations |
| **Supercomputers** | Ultra-fast machines with parallel processors for scientific simulations, climate modeling, complex math |

### 1.2 By Data Handling (Functionality)

| Type | Description |
|------|-------------|
| **Analog** | Processes continuous physical signals (voltage, temperature, pressure); simulates physical systems |
| **Digital** | Processes discrete binary data (0s and 1s) for general calculations, apps, everyday computing |
| **Hybrid** | Combines analog signal handling with digital processing (medical imaging, industrial controls) |

### 1.3 By Purpose and Role

| Type | Description |
|------|-------------|
| **General-purpose** | Flexible systems running varied software and everyday tasks |
| **Special-purpose** | Dedicated systems for a specific job (ATMs, medical scanners, embedded controllers) |
| **Workstations & Servers** | High-power systems for demanding technical work (workstations) or managing shared network data/services (servers) |

---

## 2. Functional Units of a Computer

| Unit | Function |
|------|----------|
| **Input Unit** | Brings data and instructions into the system (keyboard, mouse, scanner) |
| **Memory Unit** | Stores data/instructions temporarily (RAM/cache) or long-term (SSDs, HDDs) |
| **Arithmetic Logic Unit (ALU)** | Performs math calculations and logical comparisons |
| **Control Unit (CU)** | Directs data flow and decodes instructions so other units work in sync |
| **Output Unit** | Translates processed results into human-readable form (monitors, printers, speakers) |

> **Note:** The ALU and CU together make up the **CPU**.

---

## 3. CPU Organization (Internal Components)

The CPU is the **brain of the computer**, organized around the ALU, Control Unit, and Registers, connected by internal buses (data, address, control).

### 3.1 Key Components

- **Arithmetic Logic Unit (ALU):** Executes mathematical operations (addition, subtraction, multiplication) and logical comparisons (AND, OR, NOT, greater/less than). Uses **status flags** to record conditions (zero, overflow).
- **Control Unit (CU):** Directs the entire system by sending electrical control signals to ALU, registers, and memory. Synchronized by the **system clock**.
- **Registers:** Ultra-fast, small storage locations inside the CPU holding active data and instructions.

### 3.2 Key Registers

| Register | Purpose |
|----------|---------|
| **Program Counter (PC)** | Holds memory address of the next instruction to be fetched |
| **Memory Address Register (MAR)** | Holds the specific memory address currently being read/written |
| **Memory Data Register (MDR) / Memory Buffer Register (MBR)** | Temporarily holds data transferred to/from main memory |
| **Instruction Register (IR)** | Stores the current instruction while being decoded and executed |
| **Accumulator (AC)** | Stores intermediate arithmetic and logic results from the ALU |

### 3.3 Cache Memory

High-speed SRAM built into or near the CPU (**L1, L2, L3**) to store frequently accessed instructions and data, reducing delays from slower main memory (RAM).

---

## 4. How the CPU Works — The Instruction Cycle

The CPU repeats a four-step loop (**Fetch-Decode-Execute cycle**) millions/billions of times per second:

1. **Fetch:** CU reads the memory address in the PC, copies it to the MAR, retrieves the instruction from RAM into the MDR, then places it in the IR. The PC increments to point to the next instruction.
2. **Decode:** CU interprets the binary instruction in the IR, identifying the operation (**opcode**) and data locations (**operands**).
3. **Execute:** CU activates the required hardware (e.g., sending data to the ALU for calculation, or shifting data between registers).
4. **Store (Write-back):** The result is saved back into a CPU register (e.g., Accumulator) or written to main memory (RAM).

---

## 5. Computer Memory

Memory is organized into a **tiered hierarchy** balancing speed, cost, and capacity, structured internally as addressable cells storing data in binary.

### 5.1 Memory Architecture

- **Memory Cells and Word Size:** Cells hold 1 bit (0 or 1); grouped into fixed-size **words** (typically 8, 16, 32, or 64 bits) — the standard unit of data read/written in one operation.
- **Addressing:** Every byte/word has a unique binary address. With an address bus of **n lines**, the CPU can directly access **2ⁿ** distinct memory locations.

### 5.2 Access Methods

| Method | Description |
|--------|-------------|
| **Random Access (RAM)** | Any location accessed directly in the same amount of time |
| **Sequential Access** | Data read in strict linear order (magnetic tapes) |
| **Direct Access** | Blocks/tracks reached directly, then brief sequential search (HDDs) |
| **Associative Access (CAM)** | Data located by comparing content simultaneously across all cells (CPU cache controllers) |

### 5.3 Primary vs. Secondary Memory

- **Primary (Main) Memory:** Directly accessible by CPU over the system bus. Includes volatile RAM (DRAM for main memory, SRAM for cache) and non-volatile ROM (firmware/BIOS).
- **Secondary (Auxiliary) Memory:** Non-volatile, high-capacity storage (SSDs, HDDs) accessed indirectly via I/O controllers.

### 5.4 Memory Representation

**Units of Measurement:**

| Unit | Value |
|------|-------|
| **Bit** | Single binary digit (0 or 1) |
| **Nibble** | 4 bits |
| **Byte** | 8 bits (standard for a single ASCII character) |
| **KB** | 1024 bytes (2¹⁰) |
| **MB** | 1024 KB (2²⁰) |
| **GB** | 1024 MB (2³⁰) |
| **TB** | 1024 GB (2⁴⁰) |

**Byte Ordering (Endianness):**

| Convention | Description |
|------------|-------------|
| **Big-Endian** | Most significant byte (MSB) stored at the lowest memory address |
| **Little-Endian** | Least significant byte (LSB) stored at the lowest memory address (standard in x86/x64) |

**Data Encoding Formats:**
- **Integers:** Sign-Magnitude, 1's Complement, or 2's Complement (standard for signed math)
- **Decimals:** IEEE 754 Floating-Point representation

### 5.5 Memory Hierarchy

Based on the **Principle of Locality** (programs tend to reuse recently accessed data and nearby instructions). Moving down the hierarchy: **capacity increases, cost per bit decreases, access time increases**.

| Level | Memory Type | Typical Capacity | Access Speed | Volatility | Primary Role |
|-------|-------------|------------------|--------------|------------|--------------|
| 1 (Top) | CPU Registers | Bytes – few KB | Sub-nanosecond (<1 ns) | Volatile | Active operands and current instructions |
| 2 | Cache (L1, L2, L3) | KB – tens of MB | ~1–15 ns | Volatile | SRAM buffer bridging CPU–RAM speed gap |
| 3 | Main Memory (RAM) | 4 GB – 128+ GB | ~50–100 ns | Volatile | Running programs and active data |
| 4 | Secondary Storage (SSD/HDD) | 256 GB – Multi-TB | ~10 µs (SSD) – 10 ms (HDD) | Non-volatile | Long-term storage (OS, apps, files) |
| 5 (Bottom) | Tertiary / Archival | Multi-TB – PB | Seconds – minutes | Non-volatile | Cold backups and archives (tapes, optical) |

---

## 6. CPU Registers and Cache Memory

### 6.1 CPU Registers

Built from high-speed **flip-flops** directly inside the processor core; top of the memory hierarchy. Two main groups:

**User-Visible Registers** (accessible by programmers/compilers to minimize memory references):

- **General-Purpose Registers (GPRs):** Versatile registers (R0–Rn or AX, BX, CX, DX) holding temporary data, operands, intermediate values.
- **Accumulator (AC):** Dedicated data register storing operands and intermediate ALU results.
- **Address & Index Registers:** Store memory locations/offsets (e.g., **Stack Pointer (SP)** tracks top of the program stack) to calculate effective addresses quickly.

**Control and Status Registers** (used internally by the CU):

- **Program Counter (PC):** Address of next instruction to fetch.
- **Instruction Register (IR):** Current instruction being decoded/executed.
- **Memory Address Register (MAR):** RAM address the CPU wants to read/write.
- **Memory Data / Buffer Register (MDR/MBR):** Two-way buffer for data between CPU and main memory.
- **Status / Flag Register (SR/CCR):** Single-bit flags (Zero, Carry, Overflow, Sign) set by ALU outcomes to control conditional branching.

### 6.2 Impact of Cache Memory on Performance

CPUs execute in fractions of a nanosecond, while DRAM access takes ~50–100 ns. Cache (fast SRAM in L1/L2/L3 tiers) bridges this gap using the **Principle of Locality** (temporal and spatial reuse).

**Key Performance Benefits:**

- **Eliminates CPU Stall Cycles:** Serving requests from L1 cache (1–4 cycles) keeps the pipeline fed.
- **Reduces System Bus Traffic:** Most reads/writes resolved on-chip, freeing bus bandwidth for I/O and multi-core communication.
- **Boosts Multi-Core Scalability:** Private L1/L2 caches let cores work independently; shared L3 speeds inter-core data sharing.

**Quantifying Cache Impact:**

- **Hit Ratio (H):** Fraction of accesses found in cache (Hits / Total Accesses). Typically >90–95% in L1.
- **Miss Penalty:** Extra clock cycles to fetch a missing block from a lower level or main memory.
- **Average Memory Access Time (AMAT):**

$$\text{AMAT} = \text{Hit Time} + (\text{Miss Rate} \times \text{Miss Penalty})$$

> **Example:** L1 Hit Time = 1 cycle, Miss Rate = 5% (0.05), RAM Miss Penalty = 200 cycles → AMAT = 1 + (0.05 × 200) = **11 cycles** (vs. 200 cycles without cache).

**Architectural Factors Influencing Performance:**

- **Cache Size & Block Size:** Larger caches reduce capacity misses; larger cache lines exploit spatial locality (but overly large sizes increase hit latency).
- **Mapping & Associativity:** Set-associative mapping balances lookup speed against conflict misses vs. direct-mapped or fully associative.
- **Write Policies:** **Write-back** (update RAM only on eviction) yields higher performance than **write-through** (write to cache and RAM simultaneously).

---

## 7. The Motherboard

The **motherboard (mainboard)** is the primary PCB inside a computer that connects, powers, and enables communication between the CPU, memory, storage, and all peripherals.

### 7.1 Core Processing & Memory Slots

- **CPU Socket:** Mounting slot with pins/contacts housing the microprocessor (e.g., LGA for Intel, AM4/AM5 for AMD).
- **RAM Slots (DIMM Slots):** Vertical slots near the CPU holding volatile memory modules (DDR4/DDR5).
- **Chipset (Platform Controller Hub):** Traffic manager between CPU, RAM, storage, and peripheral ports. (Modern boards integrate Northbridge functions into the CPU; chipset handles Southbridge I/O tasks.)

### 7.2 Power & Firmware Components

- **Power Connectors (24-Pin ATX & 8-Pin EPS):** Where the PSU delivers regulated electricity.
- **Voltage Regulator Module (VRM):** Chokes, capacitors, MOSFETs around the CPU socket that step down PSU voltage to clean, steady power.
- **BIOS / UEFI Chip:** Non-volatile flash memory storing firmware for hardware initialization (POST) and booting the OS.
- **CMOS Battery:** Coin-cell battery (CR2032) keeping the real-time clock running and preserving BIOS settings when unplugged.

### 7.3 Storage & Expansion Interfaces

- **PCIe Slots:** High-speed expansion slots for graphics cards (x16), sound cards, Wi-Fi adapters, capture cards.
- **M.2 Slots:** Compact, high-speed connectors for NVMe SSDs and wireless cards.
- **SATA Ports:** L-shaped connectors for 2.5-inch SSDs, HDDs, and optical drives.

### 7.4 External & Internal I/O

- **Rear I/O Panel:** USB, Ethernet (RJ-45), HDMI/DisplayPort, audio jacks.
- **Internal Headers:** Front-panel case buttons (power/reset), front USB, RGB lighting, cooling fans (CPU_FAN, SYS_FAN).

---

## 8. Von Neumann Architecture

The **Von Neumann architecture (Princeton architecture)**, proposed by John von Neumann in 1945, is a foundational design where **program instructions and data share the same single memory unit and bus system**.

### 8.1 Core Concept: Stored-Program Computer

Before this model, early computers (like ENIAC) had to be physically rewired to run a new program. The stored-program concept introduced:

- Both program instructions and working data stored together as binary numbers in the same read-write memory (RAM).
- Because instructions are stored like data, a computer can load new programs from storage, modify instructions in memory, and execute conditional jumps.

### 8.2 Core Hardware Components

Four primary subsystems connected by a **shared system bus** (address, data, control lines):

- **CPU:** CU (fetches/decodes instructions sequentially via the PC) + ALU (math/logic) + internal Registers (Accumulator, MAR, MDR, IR).
- **Main Memory Unit:** Single linear array of addressable locations holding both instructions and data.
- **Input/Output (I/O) System:** Interfaces bringing external data in and sending results out.
- **System Bus:** Shared wires carrying addresses, data, and control signals between CPU, memory, and I/O.

### 8.3 The Von Neumann Bottleneck

Because instructions and data share a single memory space and single data bus, the CPU **cannot fetch an instruction and read/write data at the same time**.

- **Impact:** The high-speed processor waits while data transfers over the narrower, slower memory bus — a throughput limitation.
- **Modern Mitigations:** CPU caches (split L1 instruction/data caches), instruction pipelining, and branch prediction.

### 8.4 Von Neumann vs. Harvard Architecture

| Feature | Von Neumann Architecture | Harvard Architecture |
|---------|--------------------------|----------------------|
| **Memory Storage** | Single shared memory for code and data | Separate physical memories for instructions and data |
| **Bus System** | Single shared bus (sequential access) | Separate instruction and data buses (parallel access) |
| **Hardware Cost & Design** | Simpler design, flexible memory allocation | More complex wiring with fixed memory partitions |
| **Primary Use Cases** | Desktops, laptops, servers, smartphones | Microcontrollers (AVR, PIC) and DSPs |

---

## 9. Programming Languages

Languages range from hardware-native binary (machine language) to human-readable syntax (high-level languages), relying on **translators** — assemblers, compilers, interpreters — to convert code into CPU-executable instructions.

### 9.1 Levels of Programming Languages

- **Machine Language (1st Generation):** Pure binary (0s and 1s) the CPU's CU directly understands without translation. Maximum speed, but extremely error-prone and strictly hardware-dependent.
- **Assembly Language (2nd Generation):** Replaces raw binary opcodes/addresses with short human-readable abbreviations called **mnemonics** (MOV, ADD, SUB, JMP). Direct control over CPU registers/hardware; ideal for device drivers and embedded firmware. Still architecture-specific.
- **High-Level Languages (3rd Generation+):** English-like keywords, mathematical notation, structured logic (Python, C++, Java, JavaScript). Abstracts away hardware details — easy to write, debug, and port.

### 9.2 Language Comparison

| Feature | Machine Language | Assembly Language | High-Level Language |
|---------|------------------|-------------------|---------------------|
| **Syntax** | Pure binary (10110000 01100001) | Mnemonics (MOV AL, 61h) | English-like (x = 5 + 3;) |
| **Translation Needed** | None (native to CPU) | Assembler | Compiler or Interpreter |
| **Execution Speed** | Fastest | Very fast | Slower (abstraction/translation) |
| **Portability** | Hardware-dependent | Hardware-dependent | Portable across platforms |
| **Ease of Coding** | Very difficult | Difficult | Easy to read/write/maintain |

### 9.3 Compiler vs. Interpreter

| Feature | Compiler | Interpreter |
|---------|----------|-------------|
| **Translation Method** | Translates the whole program at once | Translates and executes one line at a time |
| **Intermediate Output** | Generates standalone machine/object code | Does not save standalone machine code |
| **Execution Speed** | Fast runtime execution | Slower runtime execution |
| **Error Reporting** | Lists all syntax errors together after scanning | Stops at the first error encountered |
| **Memory Usage** | Requires extra memory to store object files | Uses less memory during translation |
| **Examples** | C, C++, Rust | Python, JavaScript, Ruby |

> **Hybrid Note:** Languages like **Java** and **C#** combine both approaches — a compiler first translates source into intermediate **bytecode**, which a Virtual Machine then interprets or **Just-In-Time (JIT)** compiles at runtime.

---

## 10. Quick Reference Links

| Topic | Link |
|-------|------|
| Classification of Computers | [GeeksforGeeks](https://www.geeksforgeeks.org/computer-science-fundamentals/classification-of-computers/) |
| Functional Units | [Unstop](https://unstop.com/blog/functional-units-of-computer) |
| CPU Registers | [GeeksforGeeks](https://www.geeksforgeeks.org/computer-organization-architecture/different-classes-of-cpu-registers/) |
| Cache Performance / AMAT | [GeeksforGeeks](https://www.geeksforgeeks.org/computer-organization-architecture/cache-memory-performance/) |
| Memory Hierarchy | [GeeksforGeeks](https://www.geeksforgeeks.org/computer-organization-architecture/memory-hierarchy-design/) |
| Motherboard | [GeeksforGeeks](https://www.geeksforgeeks.org/what-is-a-motherboard/) |
| Von Neumann Architecture | [GeeksforGeeks](https://www.geeksforgeeks.org/computer-organization-architecture/von-neumann-architecture/) |

---

*Notes compiled from the provided source material. Use the questions below for self-testing.*