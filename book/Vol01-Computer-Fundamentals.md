# 📘 Volume 1 — Computer Fundamentals

> The foundation volume. Every Assistant Programmer exam draws heavily here — number systems, logic gates, and CPU/memory questions appear in **almost every MCQ paper**. Master this cold.

## Table of Contents
1. [What is a Computer?](#1-what-is-a-computer)
2. [History of Computers](#2-history-of-computers)
3. [Generations of Computers](#3-generations-of-computers)
4. [Types & Classification of Computers](#4-types--classification-of-computers)
5. [Hardware](#5-hardware)
6. [Software](#6-software)
7. [Number Systems](#7-number-systems)
8. [Number System Conversions](#8-number-system-conversions)
9. [Binary Arithmetic & Complements](#9-binary-arithmetic--complements)
10. [Codes (BCD, ASCII, Unicode, Gray)](#10-codes-bcd-ascii-unicode-gray)
11. [Boolean Algebra](#11-boolean-algebra)
12. [Logic Gates](#12-logic-gates)
13. [The CPU](#13-the-cpu)
14. [Registers](#14-registers)
15. [Memory: RAM, ROM, Cache](#15-memory-ram-rom-cache)
16. [The Memory Hierarchy](#16-the-memory-hierarchy)
17. [Motherboard, BIOS & UEFI](#17-motherboard-bios--uefi)
18. [Storage: HDD & SSD](#18-storage-hdd--ssd)
19. [Input & Output Devices](#19-input--output-devices)
20. [Ports & Bus](#20-ports--bus)
21. [Interrupts & DMA](#21-interrupts--dma)
22. [Chapter Question Bank](#-chapter-question-bank)
23. [Cheat Sheet](#-cheat-sheet)
24. [Revision Notes](#-revision-notes)

---

## 1. What is a Computer?

**Definition:** A computer is an electronic device that accepts **data** (input), processes it according to a set of **instructions (a program)**, produces **information** (output), and can **store** data for later use.

**Data vs Information:**
| Data | Information |
|------|-------------|
| Raw, unprocessed facts | Processed, meaningful data |
| "23, 45, 12" | "Average marks = 26.7" |
| Input | Output |

**The IPO Cycle (Input-Process-Output):**
```
   ┌────────┐     ┌────────────┐     ┌─────────┐
   │ INPUT  │ ──▶ │  PROCESS   │ ──▶ │ OUTPUT  │
   │(data)  │     │  (CPU)     │     │(info)   │
   └────────┘     └─────┬──────┘     └─────────┘
                        │  ▲
                        ▼  │
                    ┌────────────┐
                    │  STORAGE   │
                    │ (memory)   │
                    └────────────┘
```

**Basic characteristics (memory trick: "SASD-AV"):**
- **S**peed — operations in nanoseconds; measured in MIPS/FLOPS.
- **A**ccuracy — errors are due to bad data/programs (GIGO), not the machine.
- **S**torage — huge capacity, retrievable instantly.
- **D**iligence — no fatigue, no boredom; consistent over millions of tasks.
- **A**utomation — runs programs without human intervention.
- **V**ersatility — same machine does many different tasks.

**Limitations:** No intelligence of its own (no common sense), no decision-making beyond its program, **GIGO** (Garbage In, Garbage Out), no emotions/IQ.

> **Interview tip:** "A computer is fast and accurate but not intelligent — it only follows instructions." This one line answers many viva openers.

**Real-life example:** An ATM takes your card + PIN (input), verifies and updates balance (process), dispenses cash + prints slip (output), and records the transaction (storage).

---

## 2. History of Computers

| Device | Inventor | Significance |
|--------|----------|--------------|
| **Abacus** (~2400 BC) | China/Babylon | First manual calculating tool |
| **Napier's Bones** (1617) | John Napier | Multiplication via rods; introduced logarithms |
| **Slide Rule** (1622) | William Oughtred | Analog calculation |
| **Pascaline** (1642) | Blaise Pascal | First mechanical adding machine |
| **Stepped Reckoner** (1673) | Gottfried Leibniz | Could add, subtract, multiply, divide; binary pioneer |
| **Jacquard Loom** (1801) | Joseph Jacquard | Punched cards to control patterns (stored program idea) |
| **Difference Engine / Analytical Engine** (1822/1837) | **Charles Babbage** | **"Father of the Computer"** — first design of a general-purpose computer |
| **First Programmer** | **Ada Lovelace** | Wrote first algorithm for Analytical Engine |
| **Tabulating Machine** (1890) | Herman Hollerith | Punch cards for US census; founded company → **IBM** |
| **Turing Machine** (1936) | **Alan Turing** | Theoretical model of computation; "Father of CS & AI" |
| **ABC** (1937–42) | Atanasoff & Berry | First electronic digital computer |
| **Z3** (1941) | Konrad Zuse | First programmable computer |
| **Mark I** (1944) | Howard Aiken | Electromechanical computer |
| **ENIAC** (1945) | Eckert & Mauchly | First general-purpose electronic computer (18,000 vacuum tubes) |
| **EDVAC / IAS** | **John von Neumann** | **Stored-program concept** |
| **UNIVAC I** (1951) | Eckert & Mauchly | First commercial computer |

**Von Neumann Architecture (the model of nearly all modern computers):**
```
        ┌─────────────────────────────────────┐
        │              CPU                     │
        │   ┌──────────┐    ┌──────────────┐   │
        │   │  ALU     │    │Control Unit  │   │
        │   │(compute) │    │(fetch/decode)│   │
        │   └────┬─────┘    └──────┬───────┘   │
        │        │  Registers      │           │
        └────────┼─────────────────┼───────────┘
                 │   System Bus    │
        ┌────────┴─────────────────┴───────────┐
        │         MEMORY (stores both           │
        │       PROGRAM + DATA together)        │
        └───────────────────────────────────────┘
                 │                 │
            ┌────┴───┐        ┌────┴────┐
            │ INPUT  │        │ OUTPUT  │
            └────────┘        └─────────┘
```
> **Key exam point:** Von Neumann's big idea = **program and data stored in the same memory**. Its weakness = the **Von Neumann bottleneck** (single bus between CPU and memory limits speed). **Harvard architecture** uses separate memory/buses for instructions and data.

---

## 3. Generations of Computers

| Gen | Period | Technology | Language | Example | Traits |
|-----|--------|-----------|----------|---------|--------|
| **1st** | 1940–1956 | **Vacuum tubes** | Machine language | ENIAC, UNIVAC | Huge, hot, unreliable |
| **2nd** | 1956–1963 | **Transistors** | Assembly, COBOL, FORTRAN | IBM 1401 | Smaller, faster, less power |
| **3rd** | 1964–1971 | **Integrated Circuits (IC)** | High-level (C, Pascal) | IBM 360 | Keyboard/monitor, OS |
| **4th** | 1971–present | **Microprocessors (VLSI)** | C, C++, Java | IBM PC, Apple | PCs, GUI, networks |
| **5th** | Present–future | **AI / ULSI / Quantum** | Prolog, LISP, Python (AI) | AI systems | Parallel processing, NLP |

**Memory trick:** **V**acuum → **T**ransistor → **I**C → **M**icroprocessor → **A**I  = **"Very Tiny ICs Made AI"**.

---

## 4. Types & Classification of Computers

**By data handling:**
- **Analog** — measures continuous physical quantities (speedometer, thermometer). 
- **Digital** — works on discrete binary data (all modern PCs).
- **Hybrid** — combines both (ECG machine, hospital monitors).

**By size / purpose (largest → smallest):**
```
Supercomputer > Mainframe > Minicomputer > Microcomputer
```
| Type | Use | Example |
|------|-----|---------|
| **Supercomputer** | Weather, simulation, research | Fugaku, PARAM |
| **Mainframe** | Banks, census, airlines (many users) | IBM Z |
| **Minicomputer** | Mid-size orgs, process control | PDP-11 |
| **Microcomputer** | Personal use (desktop, laptop, tablet, phone) | Any PC |

> **Viva point:** A supercomputer is measured by **FLOPS** (floating-point operations per second); a mainframe by number of **concurrent users/transactions**.

---

## 5. Hardware

**Hardware** = the physical, tangible parts of a computer. Four functional units:

```
┌──────────────────────────────────────────────┐
│                    CPU                         │
│   ┌────────────┐         ┌─────────────────┐   │
│   │    CU      │         │      ALU        │   │
│   │ (Control   │◀───────▶│ (Arithmetic &   │   │
│   │  Unit)     │         │  Logic Unit)    │   │
│   └────────────┘         └─────────────────┘   │
└──────────────────────────────────────────────┘
        ▲                          ▲
        │                          │
   ┌────┴────┐                 ┌───┴─────┐
   │ INPUT   │                 │ OUTPUT  │
   │ UNIT    │                 │ UNIT    │
   └─────────┘                 └─────────┘
        ▲                          
        │        ┌──────────────┐  
        └───────▶│ MEMORY UNIT  │  
                 └──────────────┘  
```
1. **Input unit** — keyboard, mouse, scanner.
2. **CPU** = **CU** (directs operations) + **ALU** (does math/logic) + **registers**.
3. **Memory unit** — primary (RAM/ROM) + secondary (disk).
4. **Output unit** — monitor, printer, speaker.

**Categories:** System unit, peripherals (input/output), storage devices, communication devices.

---

## 6. Software

**Software** = a set of instructions (programs) that tell hardware what to do. Intangible.

```
                    SOFTWARE
          ┌────────────┴────────────┐
    SYSTEM SOFTWARE          APPLICATION SOFTWARE
    ┌─────┼──────┐            ┌──────┴──────┐
    OS  Utilities Language   General      Custom
             Translators    (MS Word,   (Bank ERP,
                             browser)     hospital sys)
```

**1. System Software** — runs and manages the computer:
- **Operating System** — Windows, Linux, macOS, Android.
- **Utility programs** — antivirus, disk cleanup, compression.
- **Language translators:**
  | Translator | Converts | Notes |
  |-----------|----------|-------|
  | **Compiler** | Whole HLL program → machine code at once | Faster execution, shows all errors together (C, C++) |
  | **Interpreter** | Line by line | Slower, stops at first error (Python, older BASIC) |
  | **Assembler** | Assembly → machine code | 1:1 mapping |

**2. Application Software** — for end-user tasks:
- **General-purpose** — Word, Excel, browsers.
- **Custom/bespoke** — a bank's specific software.

**3. Firmware** — software permanently stored in ROM (e.g., BIOS). Bridges hardware & software.

**Other terms:**
- **Freeware** (free), **Shareware** (trial), **Open Source** (source available, e.g. Linux), **Proprietary** (paid/closed, e.g. Windows).

> **Common mistake:** Students say "compiler is faster than interpreter." Precisely: *compiled programs execute faster*; compilation itself takes time up front.

---

## 7. Number Systems

A **number system** defines how numbers are represented using a set of symbols and a **base (radix)**.

| System | Base | Digits | Prefix used |
|--------|------|--------|-------------|
| **Binary** | 2 | 0,1 | 0b |
| **Octal** | 8 | 0–7 | 0o / 0 |
| **Decimal** | 10 | 0–9 | (none) |
| **Hexadecimal** | 16 | 0–9, A–F | 0x |

**Hex letters:** A=10, B=11, C=12, D=13, E=14, F=15.

**Positional value:** Each digit's value = digit × base^position (position counts from 0 on the right).

**Example (decimal 1234):** `1×10³ + 2×10² + 3×10¹ + 4×10⁰`.

**Powers of 2 (memorize!):**
```
2⁰=1  2¹=2  2²=4  2³=8  2⁴=16  2⁵=32  2⁶=64  2⁷=128
2⁸=256  2⁹=512  2¹⁰=1024  2¹⁶=65536  2³²=4294967296
```

**Units of storage:**
```
1 Bit  = 0 or 1
1 Nibble = 4 bits
1 Byte = 8 bits
1 KB = 1024 B      1 MB = 1024 KB
1 GB = 1024 MB     1 TB = 1024 GB
1 PB = 1024 TB     (then EB, ZB, YB)
```
> **Trap:** In storage marketing, 1 KB is often 1000 bytes (SI); in computing it's 1024 (binary, technically **KiB**). Exams usually want **1024**.

---

## 8. Number System Conversions

### Decimal → Binary (divide by 2, read remainders bottom-up)
Convert **decimal 45**:
```
45 ÷ 2 = 22 r 1  ▲
22 ÷ 2 = 11 r 0  │ read
11 ÷ 2 =  5 r 1  │ upward
 5 ÷ 2 =  2 r 1  │
 2 ÷ 2 =  1 r 0  │
 1 ÷ 2 =  0 r 1  │
Answer: 101101
```
**Check:** 32+8+4+1 = 45 ✓

### Binary → Decimal (multiply by powers of 2)
`101101 = 1×32 + 0×16 + 1×8 + 1×4 + 0×2 + 1×1 = 45`

### Decimal → Octal (divide by 8) / → Hex (divide by 16)
Same divide method. **Decimal 250 → Hex:**
```
250 ÷ 16 = 15 r 10 (A)
 15 ÷ 16 =  0 r 15 (F)
Answer: FA
```

### Binary ↔ Octal (group in 3s)
`110101₂` → group from right `110 | 101` → `6 5` → **65₈**

### Binary ↔ Hex (group in 4s)
`11010110₂` → `1101 | 0110` → `D 6` → **D6₁₆**

**Quick reference table:**
| Dec | Bin | Oct | Hex |
|----|-----|-----|-----|
| 0 | 0000 | 0 | 0 |
| 1 | 0001 | 1 | 1 |
| 2 | 0010 | 2 | 2 |
| 3 | 0011 | 3 | 3 |
| 4 | 0100 | 4 | 4 |
| 5 | 0101 | 5 | 5 |
| 6 | 0110 | 6 | 6 |
| 7 | 0111 | 7 | 7 |
| 8 | 1000 | 10 | 8 |
| 9 | 1001 | 11 | 9 |
| 10 | 1010 | 12 | A |
| 11 | 1011 | 13 | B |
| 12 | 1100 | 14 | C |
| 13 | 1101 | 15 | D |
| 14 | 1110 | 16 | E |
| 15 | 1111 | 17 | F |

### Fractional conversion (decimal fraction → binary: multiply by 2)
Convert **0.625**:
```
0.625 × 2 = 1.25 → 1
0.25  × 2 = 0.5  → 0
0.5   × 2 = 1.0  → 1
Answer: 0.101
```

---

## 9. Binary Arithmetic & Complements

### Binary Addition rules
```
0+0=0   0+1=1   1+0=1   1+1=10 (0 carry 1)   1+1+1=11 (1 carry 1)
```
Example: `1011 + 0110`
```
  1011
+ 0110
------
 10001
```

### Binary Subtraction (borrow, or use complement method)

### 1's Complement — flip every bit
`1010 → 0101`

### 2's Complement — 1's complement + 1 (used to store negative numbers)
`1010 → (1's) 0101 → +1 → 0110`

**Subtraction using 2's complement (A − B):**
1. Take 2's complement of B.
2. Add to A.
3. If there's a carry out, discard it → result positive.
4. If no carry → result negative, take 2's complement of result and add minus sign.

**Signed number representation:** MSB = sign bit (0 = positive, 1 = negative).
- **Range of n-bit 2's complement:** `−2ⁿ⁻¹ to +2ⁿ⁻¹−1`. (8-bit: −128 to +127.)

> **Why 2's complement?** It has **only one representation of zero** and lets the same adder circuit do both addition and subtraction. This is *the* favorite hardware exam question.

**Binary Multiplication** (like decimal, shift-and-add) and **Division** (repeated subtraction/shift) also appear — practice `101 × 11 = 1111`.

---

## 10. Codes (BCD, ASCII, Unicode, Gray)

| Code | Purpose | Detail |
|------|---------|--------|
| **BCD** (Binary Coded Decimal) | Each decimal digit → 4 bits | 25 → 0010 0101 |
| **ASCII** | Character encoding | 7-bit (128 chars); 'A'=65, 'a'=97, '0'=48, space=32 |
| **Extended ASCII** | 8-bit (256 chars) | Adds symbols |
| **Unicode** | Universal (all languages incl. Bangla) | UTF-8/16/32; 'A'=U+0041 |
| **EBCDIC** | 8-bit, IBM mainframes | Legacy |
| **Gray Code** | Reflected binary; only 1 bit changes between consecutive values | Used in encoders, error reduction |

**Must-memorize ASCII values:** A=65, Z=90, a=97, z=122, 0=48, 9=57.
- `'a' − 'A' = 32` (the case difference). `'5' − '0' = 5` (char→digit trick).

**Gray code example:** 0→000, 1→001, 2→011, 3→010, 4→110... (adjacent differ by 1 bit).

---

## 11. Boolean Algebra

Algebra of two values: **0 (false)** and **1 (true)**. Foundation of digital circuits. Invented by **George Boole**.

**Three basic operations:** AND (·), OR (+), NOT (').

**Laws & Identities:**
| Law | AND form | OR form |
|-----|----------|---------|
| Identity | A·1 = A | A+0 = A |
| Null | A·0 = 0 | A+1 = 1 |
| Idempotent | A·A = A | A+A = A |
| Complement | A·A' = 0 | A+A' = 1 |
| Double negation | (A')' = A | |
| Commutative | A·B = B·A | A+B = B+A |
| Associative | A(BC)=(AB)C | A+(B+C)=(A+B)+C |
| Distributive | A(B+C)=AB+AC | A+BC=(A+B)(A+C) |
| Absorption | A(A+B)=A | A+AB=A |

**De Morgan's Theorems (VERY important):**
```
(A · B)' = A' + B'      "break the bar, change the sign"
(A + B)' = A' · B'
```

**Example simplification:** `A + A'B = A + B` (using absorption/distributive).

**SOP & POS:**
- **Sum of Products (SOP):** OR of ANDed terms → `AB + A'C`.
- **Product of Sums (POS):** AND of ORed terms → `(A+B)(A'+C)`.

**Karnaugh Map (K-map)** — visual tool to minimize Boolean expressions by grouping 1s in powers of 2 (1,2,4,8...). Reduces gate count.

---

## 12. Logic Gates

Physical implementation of Boolean operations.

| Gate | Symbol | Expr | Truth (A,B→Y) | Rule |
|------|--------|------|---------------|------|
| **AND** | ⩓ | Y=A·B | 00→0,01→0,10→0,11→1 | 1 only if all 1 |
| **OR** | ⩔ | Y=A+B | 00→0,01→1,10→1,11→1 | 1 if any 1 |
| **NOT** | ▷○ | Y=A' | 0→1, 1→0 | Inverter |
| **NAND** | AND+○ | Y=(A·B)' | 00→1,01→1,10→1,11→0 | Universal |
| **NOR** | OR+○ | Y=(A+B)' | 00→1,01→0,10→0,11→0 | Universal |
| **XOR** | ⊕ | Y=A⊕B | 00→0,01→1,10→1,11→0 | 1 if inputs differ |
| **XNOR** | ⊙ | Y=(A⊕B)' | 00→1,01→0,10→0,11→1 | 1 if inputs same |

**Universal gates:** **NAND** and **NOR** — any circuit can be built from these alone. *(Favorite MCQ.)*

**AND gate diagram:**
```
A ──┐
    │ AND ├── Y = A·B
B ──┘
```

**XOR** = "difference detector" → used in **half-adder** (Sum = A⊕B, Carry = A·B).

**Half Adder:**
```
Sum   = A ⊕ B
Carry = A · B
```
**Full Adder** (adds 3 bits A, B, Cin):
```
Sum  = A ⊕ B ⊕ Cin
Cout = AB + Cin(A ⊕ B)
```

**Combinational circuits:** adders, subtractors, **multiplexer** (many→one), **demultiplexer** (one→many), **encoder**, **decoder**, **comparator**.
**Sequential circuits:** have memory — **flip-flops** (SR, D, JK, T), **registers**, **counters**. Driven by a **clock**.

> **Viva favorite:** "Difference between combinational and sequential circuit?" → Combinational: output depends only on current inputs. Sequential: output depends on current inputs **and past state (memory)**.

---

## 13. The CPU

The **Central Processing Unit** = the "brain." Executes instructions.

**Three parts:**
```
┌──────────────────────────────────────┐
│                CPU                     │
│  ┌─────────────┐   ┌────────────────┐  │
│  │ Control Unit│   │      ALU       │  │
│  │  (CU)       │   │ Arithmetic:    │  │
│  │ fetch,      │   │  +,−,×,÷        │  │
│  │ decode,     │   │ Logic:         │  │
│  │ control     │   │  AND,OR,NOT,cmp │  │
│  └─────────────┘   └────────────────┘  │
│           ┌──────────────┐             │
│           │  Registers   │             │
│           └──────────────┘             │
└──────────────────────────────────────┘
```
1. **Control Unit (CU):** directs all operations — fetches instructions, decodes them, controls data flow. Does *not* do computation.
2. **ALU:** performs arithmetic (+ − × ÷) and logic (AND, OR, comparisons).
3. **Registers:** tiny, fastest storage inside the CPU.

**The Instruction Cycle (Machine Cycle) — "FDE(S)":**
```
FETCH  → get instruction from memory (using PC)
DECODE → CU interprets the instruction
EXECUTE→ ALU/CU performs the operation
STORE  → write result back to register/memory
        (then repeat)
```

**Key performance terms:**
- **Clock speed** — cycles per second, measured in **GHz** (1 GHz = 10⁹ cycles/sec).
- **Core** — an independent processing unit; **multi-core** = parallel execution.
- **Word size** — bits processed at once (32-bit, 64-bit).
- **Cache** — CPU's on-chip fast memory (L1/L2/L3).
- **Pipelining** — overlapping fetch/decode/execute of multiple instructions to boost throughput.
- **CISC vs RISC:**
  | CISC | RISC |
  |------|------|
  | Complex, many instructions | Reduced, simple instructions |
  | Variable length | Fixed length |
  | e.g. Intel x86 | e.g. ARM, MIPS |
  | Fewer instructions/program | More instructions but faster each |

---

## 14. Registers

Fastest, smallest memory — inside the CPU. Hold data the CPU is using *right now*.

| Register | Full name | Function |
|----------|-----------|----------|
| **PC** | Program Counter | Address of the **next** instruction |
| **IR** | Instruction Register | Holds the **current** instruction being executed |
| **MAR** | Memory Address Register | Address of memory location to read/write |
| **MBR/MDR** | Memory Buffer/Data Register | Data being transferred to/from memory |
| **AC / ACC** | Accumulator | Holds intermediate arithmetic/logic results |
| **SP** | Stack Pointer | Points to top of stack |
| **General purpose** | AX, BX, CX, DX (x86) | Temporary storage |
| **Flags/PSW** | Status register | Condition flags (zero, carry, sign, overflow) |

> **Exam favorite:** "Which register holds the address of the next instruction?" → **Program Counter (PC)**. "Which holds the current instruction?" → **IR**.

---

## 15. Memory: RAM, ROM, Cache

### RAM (Random Access Memory)
- **Volatile** (loses data on power off), read/write, **primary/main memory**.
- Holds programs & data **currently in use**.

| Type | Full | Traits | Use |
|------|------|--------|-----|
| **SRAM** | Static RAM | Fast, expensive, uses flip-flops, no refresh | **Cache** |
| **DRAM** | Dynamic RAM | Slower, cheaper, uses capacitors, needs refresh | **Main memory** |

Variants: SDRAM, DDR1/2/3/4/5 (Double Data Rate).

### ROM (Read Only Memory)
- **Non-volatile**, read-only (mostly), stores firmware/BIOS.

| Type | Full | Trait |
|------|------|-------|
| **PROM** | Programmable ROM | Write once |
| **EPROM** | Erasable PROM | Erase with UV light |
| **EEPROM** | Electrically Erasable PROM | Erase electrically |
| **Flash** | (EEPROM-based) | Fast rewrite; SSDs, USB drives |

### Cache
- Very fast SRAM between CPU and RAM. Stores frequently used data.
- **Levels:** L1 (smallest, fastest, per-core) → L2 → L3 (largest, shared).
- **Locality of reference** (why cache works): programs tend to access nearby (spatial) and recently used (temporal) data.

| Feature | RAM | ROM |
|---------|-----|-----|
| Volatility | Volatile | Non-volatile |
| Read/Write | Both | Read (mostly) |
| Purpose | Working memory | Boot/firmware |
| Speed | Fast | Slower |

> **Common mistake:** "RAM is permanent storage." **No** — RAM is volatile; permanent storage = HDD/SSD/ROM.

---

## 16. The Memory Hierarchy

```
        ▲ faster, costlier, smaller
        │   ┌────────────┐
        │   │ Registers  │  (< 1 KB, ~1 ns)
        │   ├────────────┤
        │   │  Cache L1/2/3 │ (KB–MB, few ns)
        │   ├────────────┤
        │   │  Main Memory (RAM) │ (GBs, ~100 ns)
        │   ├────────────┤
        │   │  SSD / Flash │ (µs)
        │   ├────────────┤
        │   │  HDD (Magnetic) │ (ms)
        │   ├────────────┤
        │   │  Tape / Optical (backup) │
        │   └────────────┘
        ▼ slower, cheaper, larger
```
- **Primary memory:** RAM, ROM, cache, registers (directly accessed by CPU).
- **Secondary memory:** HDD, SSD, USB, CD/DVD (needs I/O; non-volatile, large).
- **Virtual memory:** using disk space as an extension of RAM (see Vol 7).

---

## 17. Motherboard, BIOS & UEFI

**Motherboard** — the main PCB connecting all components.
Key parts: **CPU socket, RAM slots (DIMM), chipset (Northbridge/Southbridge), expansion slots (PCIe), SATA/M.2 connectors, BIOS/UEFI chip, CMOS battery, power connectors, I/O ports.**

- **Chipset:** manages data flow. *Northbridge* (fast: CPU-RAM-GPU, now often on-CPU), *Southbridge* (slower I/O: USB, SATA).
- **CMOS battery:** keeps BIOS settings & real-time clock alive when powered off.

**BIOS (Basic Input/Output System):**
- Firmware in ROM; runs at power-on.
- Performs **POST** (Power-On Self-Test), initializes hardware, loads the **bootloader** from disk.

**UEFI (Unified Extensible Firmware Interface)** — modern replacement for BIOS:
| BIOS | UEFI |
|------|------|
| 16-bit, MBR (≤2 TB disks) | 32/64-bit, GPT (huge disks) |
| Text interface | Graphical, mouse support |
| Slower boot | Faster boot, Secure Boot |

**Boot process:** Power on → **POST** → BIOS/UEFI → **Bootloader** (GRUB/Windows Boot Mgr) → **OS kernel** loads → login.

---

## 18. Storage: HDD & SSD

| Feature | **HDD** (Hard Disk Drive) | **SSD** (Solid State Drive) |
|---------|--------------------------|----------------------------|
| Technology | Magnetic spinning platters + read/write head | Flash memory (NAND), no moving parts |
| Speed | Slower (ms) | Much faster (µs) |
| Durability | Fragile (moving parts) | Shock-resistant |
| Noise/Heat | Yes | Silent, cool |
| Cost/GB | Cheap | More expensive |
| Lifespan | Mechanical wear | Limited write cycles |

**HDD terms:** *platter, track, sector, cylinder, spindle, read/write head, RPM (5400/7200), seek time, rotational latency.*
- **Sector** = smallest addressable unit (traditionally 512 bytes / now 4 KB).
- **Cylinder** = same track across all platters.
- **Access time = seek time + rotational latency + transfer time.**

**Optical storage:** CD (700 MB), DVD (4.7 GB), Blu-ray (25+ GB) — uses laser.
**Flash/portable:** USB pen drive, SD card, SSD.

**RAID (Redundant Array of Independent Disks):**
- RAID 0 (striping, speed, no redundancy), RAID 1 (mirroring), RAID 5 (striping + parity), RAID 10 (mirror + stripe).

---

## 19. Input & Output Devices

**Input devices** (data INTO computer):
Keyboard, mouse, trackpad, scanner, **OMR** (mark reader), **OCR** (character recognition), **MICR** (bank cheque numbers), barcode/QR reader, joystick, light pen, touchscreen, microphone, webcam, biometric (fingerprint), digital camera, graphics tablet.

**Output devices** (info OUT):
Monitor (CRT, LCD, LED, OLED), printer, plotter, speaker, projector, headphone.

**Printers:**
| Type | Method | Category |
|------|--------|----------|
| **Dot Matrix** | Pins strike ribbon | Impact |
| **Inkjet** | Sprays ink droplets | Non-impact |
| **Laser** | Toner + laser + drum | Non-impact (fast, quality) |
| **Thermal** | Heat on special paper | Non-impact (receipts) |

- **Impact** printers touch the paper (noisy, carbon copies); **non-impact** don't.

**Monitor terms:** resolution (pixels), **pixel**, refresh rate (Hz), aspect ratio, DPI/PPI.

**Both input & output (I/O) devices:** touchscreen, modem, NIC, headset, hard disk.

---

## 20. Ports & Bus

**Ports** — connection points on the computer:
| Port | Use |
|------|-----|
| **USB** (2.0/3.0/-C) | Universal — keyboards, drives, phones |
| **HDMI / DisplayPort** | Video + audio |
| **VGA / DVI** | Legacy video |
| **Ethernet (RJ-45)** | Wired network |
| **Audio jack (3.5mm)** | Sound |
| **PS/2** | Old keyboard/mouse |
| **SATA / M.2** | Internal storage |
| **Thunderbolt** | High-speed data + display |

**Bus** — a set of wires that carries data between components. Three types:
```
┌──────────────────────────────────┐
│   ADDRESS BUS  → (one-way)        │  carries memory addresses (CPU→memory)
│   DATA BUS     ↔ (two-way)        │  carries actual data
│   CONTROL BUS  ↔                  │  carries control signals (read/write, IRQ)
└──────────────────────────────────┘
```
- **Address bus width** determines max addressable memory: `2^(bus width)`. (32-bit address bus → 2³² = 4 GB.)
- **System bus** = address + data + control together.
- **Bandwidth** = data transfer rate of the bus.

> **Exam classic:** "A computer with a 20-bit address bus can address how much memory?" → `2²⁰ = 1 MB`.

---

## 21. Interrupts & DMA

### Interrupts
An **interrupt** is a signal that temporarily halts the CPU to handle an urgent event, then resumes.
```
CPU running program
      │
      ▼  ── Interrupt signal (e.g., key pressed) ──▶
Save current state (PC, registers) to stack
      │
      ▼
Jump to ISR (Interrupt Service Routine) via Interrupt Vector Table
      │
      ▼
Handle event → restore state → resume program
```
**Types:**
- **Hardware interrupt** — from devices (keyboard, timer, disk).
- **Software interrupt** — from a program (system call, `INT` instruction).
- **Maskable** (can be ignored/disabled) vs **Non-maskable (NMI)** (cannot — e.g. critical errors).
- **Internal (trap/exception)** — divide-by-zero, page fault vs **External** — I/O devices.

**Interrupt vs Polling:** In **polling** the CPU repeatedly checks devices (wastes cycles); with **interrupts** the device notifies the CPU only when needed (efficient).

### DMA (Direct Memory Access)
- A **DMA controller** transfers data directly between an I/O device and memory **without** involving the CPU for each byte.
- CPU only sets up the transfer, then is free to do other work; DMA interrupts it when done.
- **Benefit:** frees the CPU for large data transfers (disk ↔ memory).
```
Without DMA:  Device → CPU → Memory   (CPU busy every byte)
With DMA:     Device → DMA → Memory   (CPU free; notified at end)
```
> **Viva:** "Why DMA?" → To offload bulk I/O from the CPU, improving performance for high-speed devices like disks and network cards.

---

# 📝 Chapter Question Bank

## ✅ 50 Multiple Choice Questions (with answers & explanations)

**1.** Who is called the "Father of the Computer"?
A) Alan Turing B) Charles Babbage C) John von Neumann D) Blaise Pascal
**Ans: B.** Babbage designed the Analytical Engine (general-purpose). *Turing = father of CS/AI; von Neumann = stored-program; Pascal = adding machine.*

**2.** ENIAC used which technology?
A) Transistors B) ICs C) Vacuum tubes D) Microprocessors
**Ans: C.** ENIAC (1st gen) used ~18,000 vacuum tubes.

**3.** The binary equivalent of decimal 25 is:
A) 11001 B) 10101 C) 11011 D) 10011
**Ans: A.** 16+8+1 = 25 → 11001.

**4.** 2's complement is used mainly to represent:
A) Positive numbers B) Negative numbers C) Fractions D) Characters
**Ans: B.** It simplifies signed arithmetic with a single zero representation.

**5.** Which gate is called a universal gate?
A) AND B) OR C) NAND D) XOR
**Ans: C.** NAND (and NOR) can build any other gate.

**6.** (A+B)' equals (De Morgan):
A) A'+B' B) A'·B' C) A·B D) A+B
**Ans: B.** (A+B)' = A'·B'.

**7.** Which register holds the address of the next instruction?
A) IR B) MAR C) PC D) AC
**Ans: C.** Program Counter.

**8.** Which memory is volatile?
A) ROM B) RAM C) EPROM D) Flash
**Ans: B.** RAM loses contents on power off.

**9.** Cache memory is usually made of:
A) DRAM B) SRAM C) Flash D) EEPROM
**Ans: B.** SRAM is fast and needs no refresh.

**10.** 1 nibble = how many bits?
A) 2 B) 4 C) 8 D) 16
**Ans: B.** 4 bits.

**11.** Hexadecimal FF equals decimal:
A) 250 B) 255 C) 256 D) 128
**Ans: B.** 15×16 + 15 = 255.

**12.** The ASCII value of 'A' is:
A) 61 B) 65 C) 97 D) 90
**Ans: B.** 65 (uppercase A).

**13.** Which is NOT system software?
A) Compiler B) Operating System C) MS Word D) Device driver
**Ans: C.** MS Word is application software.

**14.** A compiler converts:
A) Line by line B) Whole program at once C) Assembly to machine D) Nothing
**Ans: B.** Whole HLL program → machine code together.

**15.** Which architecture stores program and data in the same memory?
A) Harvard B) Von Neumann C) RISC D) CISC
**Ans: B.**

**16.** The smallest addressable unit on a disk is a:
A) Track B) Cylinder C) Sector D) Platter
**Ans: C.** Sector.

**17.** Binary 1010 in decimal is:
A) 8 B) 10 C) 12 D) 20
**Ans: B.** 8+2 = 10.

**18.** Which is a non-impact printer?
A) Dot matrix B) Laser C) Line printer D) Drum printer
**Ans: B.** Laser.

**19.** Number of characters in standard (7-bit) ASCII:
A) 64 B) 128 C) 256 D) 512
**Ans: B.** 2⁷ = 128.

**20.** DMA is used to:
A) Increase clock speed B) Transfer data without CPU C) Add memory D) Cool the CPU
**Ans: B.**

**21.** MICR is used mainly in:
A) Libraries B) Banks (cheques) C) Exams D) Hospitals
**Ans: B.**

**22.** Which bus is unidirectional?
A) Data bus B) Address bus C) Control bus D) System bus
**Ans: B.** Address bus (CPU → memory).

**23.** A 32-bit address bus can address:
A) 2 GB B) 4 GB C) 1 GB D) 8 GB
**Ans: B.** 2³² = 4 GB.

**24.** Which performs POST?
A) OS B) BIOS C) RAM D) Compiler
**Ans: B.**

**25.** 1 GB = ?
A) 1024 KB B) 1024 MB C) 1000 MB D) 1024 GB
**Ans: B.**

**26.** XOR output is 1 when:
A) Both inputs 1 B) Both inputs 0 C) Inputs differ D) Inputs same
**Ans: C.**

**27.** Which is fastest memory?
A) Cache B) RAM C) Register D) HDD
**Ans: C.** Registers.

**28.** Octal number system base is:
A) 2 B) 8 C) 10 D) 16
**Ans: B.**

**29.** Which converts assembly to machine code?
A) Compiler B) Interpreter C) Assembler D) Linker
**Ans: C.**

**30.** SSDs are faster than HDDs because they:
A) Spin faster B) Have no moving parts C) Use magnetism D) Are bigger
**Ans: B.**

**31.** First-generation computer language:
A) C B) COBOL C) Machine language D) Java
**Ans: C.**

**32.** The chip that keeps BIOS settings when power is off relies on:
A) RAM B) CMOS battery C) Cache D) SSD
**Ans: B.**

**33.** Half adder gives Sum = ? 
A) A·B B) A+B C) A⊕B D) (A⊕B)'
**Ans: C.** Sum = A XOR B.

**34.** Which is a maskable interrupt property?
A) Cannot be ignored B) Can be disabled C) Always from software D) Never occurs
**Ans: B.**

**35.** Binary of hexadecimal A is:
A) 1000 B) 1010 C) 1100 D) 1001
**Ans: B.** A = 10 = 1010.

**36.** Which memory needs periodic refresh?
A) SRAM B) DRAM C) ROM D) Register
**Ans: B.** DRAM (capacitor-based).

**37.** Unicode is used because ASCII cannot:
A) Store numbers B) Represent all world languages C) Work with CPU D) Store 0/1
**Ans: B.**

**38.** Control Unit's job is to:
A) Perform arithmetic B) Direct/coordinate operations C) Store data permanently D) Print output
**Ans: B.**

**39.** Which is a secondary storage device?
A) RAM B) Register C) Hard disk D) Cache
**Ans: C.**

**40.** Third-generation computers used:
A) Vacuum tubes B) Transistors C) Integrated Circuits D) Microprocessors
**Ans: C.**

**41.** Decimal 0.5 in binary is:
A) 0.1 B) 0.01 C) 0.11 D) 0.001
**Ans: A.** 0.5 × 2 = 1.0 → 0.1.

**42.** Which device is both input and output?
A) Scanner B) Printer C) Touchscreen D) Keyboard
**Ans: C.**

**43.** The range of an 8-bit signed (2's complement) number is:
A) 0 to 255 B) −128 to 127 C) −127 to 128 D) −255 to 255
**Ans: B.**

**44.** In pipelining, the CPU:
A) Runs slower B) Overlaps instruction stages C) Uses one core D) Stops interrupts
**Ans: B.**

**45.** Which is NOT a valid octal digit?
A) 5 B) 7 C) 8 D) 0
**Ans: C.** Octal digits are 0–7.

**46.** RISC processors have:
A) Complex instructions B) Simple, fixed-length instructions C) Variable-length instructions D) No registers
**Ans: B.**

**47.** Firmware is stored in:
A) RAM B) ROM C) HDD D) Cache
**Ans: B.**

**48.** Which layer of memory hierarchy is largest & slowest?
A) Register B) Cache C) RAM D) Magnetic tape/HDD
**Ans: D.**

**49.** The result of 1 + 1 in binary is:
A) 1 B) 10 C) 11 D) 2
**Ans: B.** 10 (0 carry 1).

**50.** UEFI improves over BIOS by supporting:
A) Only text B) MBR only C) GPT & Secure Boot D) Slower boot
**Ans: C.**

---

## ✍️ 20 Short Questions

1. Define computer and state its main characteristics.
2. Differentiate data and information with an example.
3. What is the Von Neumann architecture? State its bottleneck.
4. List the five generations of computers with their core technology.
5. Differentiate compiler and interpreter.
6. What are universal gates and why are they called so?
7. State and prove (using truth table) De Morgan's theorems.
8. Convert (i) 45₁₀ to binary (ii) 250₁₀ to hex (iii) 11010110₂ to hex.
9. Explain 1's and 2's complement with an example.
10. Differentiate RAM and ROM.
11. Differentiate SRAM and DRAM.
12. What is cache memory? Explain locality of reference.
13. Name and describe the main CPU registers (PC, IR, MAR, MBR, AC).
14. Explain the instruction (machine) cycle.
15. Differentiate HDD and SSD.
16. What are the three types of system bus? What does address bus width determine?
17. What is an interrupt? Differentiate maskable and non-maskable.
18. Explain DMA and why it is useful.
19. Differentiate impact and non-impact printers with examples.
20. What is the difference between BIOS and UEFI?

## 🧾 10 Long Questions

1. Describe the Von Neumann architecture with a labelled diagram and explain each unit and the instruction cycle.
2. Explain all number system conversions (dec↔bin↔oct↔hex) with worked examples including fractions.
3. State all Boolean algebra laws and De Morgan's theorems; simplify a given expression and design a half & full adder.
4. Draw and explain all seven logic gates with truth tables; explain universal gates and build AND/OR/NOT from NAND.
5. Explain the complete memory hierarchy from registers to tape, with speed/cost/size trade-offs and volatility.
6. Compare RAM, ROM (with all sub-types), and cache; explain the role of each in a running system.
7. Describe the CPU in detail — CU, ALU, registers, clock, cores, pipelining, and RISC vs CISC.
8. Explain the complete boot process from power-on to login (POST, BIOS/UEFI, bootloader, kernel).
9. Discuss all input and output devices, classifying them, with special-purpose devices (OMR, OCR, MICR).
10. Explain interrupts (types, ISR, vector table, polling vs interrupt) and DMA with diagrams.

## 🎤 20 Viva Questions (with model one-line answers)

1. **Difference between hardware and software?** Hardware = physical parts; software = programs/instructions.
2. **Is a computer intelligent?** No — it only follows programmed instructions (GIGO).
3. **Why binary in computers?** Electronic components have two stable states (on/off) → reliable, cheap.
4. **Why 2's complement?** Single representation of zero; same circuit adds & subtracts.
5. **Universal gate?** NAND and NOR — any circuit can be built from them.
6. **Volatile vs non-volatile memory?** Volatile loses data on power off (RAM); non-volatile keeps it (ROM/SSD).
7. **Difference SRAM vs DRAM?** SRAM = flip-flops, fast, no refresh (cache); DRAM = capacitors, needs refresh (main memory).
8. **What does the PC register hold?** Address of the next instruction.
9. **What is the IR?** Holds the currently executing instruction.
10. **Primary vs secondary memory?** Primary = directly accessed by CPU (RAM); secondary = storage via I/O (disk).
11. **Difference compiler/interpreter?** Compiler translates whole program; interpreter line by line.
12. **What is firmware?** Software stored permanently in ROM (e.g., BIOS).
13. **What is cache?** Small fast SRAM holding frequently used data between CPU and RAM.
14. **What is pipelining?** Overlapping instruction stages to increase throughput.
15. **RISC vs CISC?** RISC = few simple fixed instructions; CISC = many complex instructions.
16. **What is an interrupt?** A signal that pauses the CPU to handle an urgent event.
17. **Polling vs interrupt?** Polling = CPU checks repeatedly (wasteful); interrupt = device notifies CPU (efficient).
18. **What is DMA?** Direct data transfer between I/O and memory without CPU per-byte involvement.
19. **What does address bus width decide?** Max addressable memory = 2^width.
20. **HDD vs SSD?** HDD = magnetic, moving parts, cheaper; SSD = flash, no moving parts, faster.

## 💻 Coding / Numerical Exercises

1. **Convert** these by hand and verify: 178₁₀→binary; 3FA₁₆→decimal; 754₈→binary; 11011.101₂→decimal.
2. **Add** in binary: 10110 + 1101. **Subtract** using 2's complement: 1010 − 0110.
3. Write a **C program** to convert a decimal number to binary (using an array & division).
4. Write a **C program** to count set bits (1s) in an integer (population count).
5. Write pseudocode to convert a binary string to its decimal value.
6. Given an 8-bit signed number 10011010, find its decimal value (2's complement).
7. Design the truth table and simplified Boolean expression for a 2-bit comparator (A=B).
8. Draw the logic circuit for `F = A'B + AB'` and identify the gate it equals (XOR).

*(Sample C — decimal to binary):*
```c
#include <stdio.h>
int main() {
    int n, bin[32], i = 0;
    scanf("%d", &n);
    if (n == 0) printf("0");
    while (n > 0) { bin[i++] = n % 2; n /= 2; }
    for (int j = i - 1; j >= 0; j--) printf("%d", bin[j]);
    return 0;
}
```

## 🧩 Interview Questions (conceptual)
- Explain the fetch-decode-execute cycle step by step.
- Why is a supercomputer measured in FLOPS but a mainframe in transactions?
- What happens, hardware-wise, from pressing the power button to seeing the desktop?
- Why can't RAM alone be used for permanent storage?
- Explain how a single ALU/adder circuit performs subtraction.

---

# 📄 Cheat Sheet

```
GENERATIONS:  Vacuum→Transistor→IC→Microprocessor→AI  ("Very Tiny ICs Made AI")
VON NEUMANN:  program + data in SAME memory; bottleneck = single CPU-memory bus
NUMBER BASES: Bin=2  Oct=8  Dec=10  Hex=16
POWERS OF 2:  1,2,4,8,16,32,64,128,256,512,1024...  2¹⁰=1024  2¹⁶=65536
UNITS:        Bit<Nibble(4)<Byte(8)<KB<MB<GB<TB<PB  (×1024)
CONVERSIONS:  Dec→Bin: ÷2 read up.  Bin→Oct: group 3.  Bin→Hex: group 4.
2'S COMP:     flip bits + 1;  8-bit range −128..127
ASCII:        A=65 a=97 0=48;  'a'-'A'=32
DE MORGAN:    (AB)'=A'+B'   (A+B)'=A'·B'
UNIVERSAL:    NAND, NOR
HALF ADDER:   Sum=A⊕B  Carry=A·B
FULL ADDER:   Sum=A⊕B⊕Cin  Cout=AB+Cin(A⊕B)
CPU:          CU + ALU + Registers; cycle = Fetch-Decode-Execute-Store
REGISTERS:    PC=next instr  IR=current instr  MAR=addr  MBR=data  AC=results
RAM:          volatile; SRAM=cache, DRAM=main(refresh)
ROM:          non-volatile; PROM/EPROM/EEPROM/Flash
HIERARCHY:    Register>Cache>RAM>SSD>HDD>Tape (fast→slow, small→large)
BUS:          Address(1-way), Data(2-way), Control;  mem=2^(addr bits)
BOOT:         Power→POST→BIOS/UEFI→Bootloader→Kernel→Login
INTERRUPT:    device signals CPU (vs polling); maskable vs NMI
DMA:          I/O↔memory without CPU per byte
PRINTERS:     Impact=dot matrix; Non-impact=inkjet, laser, thermal
```

# 🔁 Revision Notes (last-minute)

- Babbage = father; Ada Lovelace = 1st programmer; Turing = CS/AI; von Neumann = stored program.
- 5 generations by technology; memorize the trick sentence.
- Practice ALL conversions until automatic — this is guaranteed marks.
- 2's complement: single zero + one adder does both operations = **why** it's used.
- NAND & NOR are universal — build any gate.
- De Morgan's laws — write both forms instantly.
- PC (next) vs IR (current) — the most confused register pair.
- RAM volatile / ROM non-volatile; SRAM=cache / DRAM=main.
- Memory hierarchy order and its trade-offs.
- Address bus width → 2^n addressable memory (32-bit = 4 GB).
- Interrupt beats polling; DMA frees the CPU.
- BIOS→POST→bootloader→kernel is the boot sequence.

---
*End of Volume 1. Next: Volume 2 — Programming Fundamentals in C (full depth).*
