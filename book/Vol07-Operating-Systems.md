# 📘 Volume 7 — Operating Systems

> Scheduling numericals, deadlock, and page replacement are the most-asked OS topics. Learn to *compute* waiting/turnaround times and page faults by hand — those are written-exam marks.

## Table of Contents
1. [What is an OS?](#1-what-is-an-os)
2. [Types of Operating Systems](#2-types-of-operating-systems)
3. [Processes & PCB](#3-processes--pcb)
4. [Process States](#4-process-states)
5. [Threads](#5-threads)
6. [CPU Scheduling](#6-cpu-scheduling)
7. [Process Synchronization](#7-process-synchronization)
8. [Semaphore & Mutex](#8-semaphore--mutex)
9. [Deadlock](#9-deadlock)
10. [Memory Management](#10-memory-management)
11. [Paging & Segmentation](#11-paging--segmentation)
12. [Virtual Memory & Page Replacement](#12-virtual-memory--page-replacement)
13. [Disk Scheduling](#13-disk-scheduling)
14. [File Systems](#14-file-systems)
15. [Kernel, Shell & System Calls](#15-kernel-shell--system-calls)
16. [Linux vs Windows](#16-linux-vs-windows)
17. [Chapter Question Bank](#-chapter-question-bank)
18. [Cheat Sheet](#-cheat-sheet)
19. [Revision Notes](#-revision-notes)

---

## 1. What is an OS?

An **Operating System** is system software that manages hardware and software resources and provides services to programs. It is an **intermediary between user and hardware**.

**Functions (memory trick "PM-FIDS"):** **P**rocess management, **M**emory management, **F**ile management, **I**/O device management, **D**evice/driver management, **S**ecurity & protection. Plus: scheduling, resource allocation, error handling, user interface.

**Goals:** convenience (for users), efficiency (of hardware), abstraction (hide complexity).
**Examples:** Windows, Linux, macOS, Android, iOS, Unix.

---

## 2. Types of Operating Systems

| Type | Description | Example |
|------|-------------|---------|
| **Batch** | Jobs grouped & processed without interaction | Old mainframes |
| **Multiprogramming** | Multiple jobs in memory; CPU switches when one waits | — |
| **Multitasking / Time-sharing** | Rapid switching gives each user a time slice | Unix, Windows |
| **Multiprocessing** | Multiple CPUs/cores run processes in parallel | Modern servers |
| **Real-Time (RTOS)** | Guarantees response within deadlines | Medical, avionics |
| **Distributed** | Manages a network of machines as one system | — |
| **Embedded** | Runs on dedicated devices | Router, smartwatch |
| **Network OS** | Manages network resources & servers | — |

- **Hard RTOS** — missing a deadline is catastrophic. **Soft RTOS** — deadlines matter but occasional misses are tolerable.

---

## 3. Processes & PCB

- **Program** — passive set of instructions on disk.
- **Process** — a program **in execution** (active, has resources: PC, registers, memory, stack).

**PCB (Process Control Block)** — data structure holding all info about a process:
- Process ID (PID), process state, **program counter**, CPU registers, scheduling info (priority), memory management info, I/O status, accounting info.

> **Exam:** Program (passive, on disk) vs Process (active, in memory). The OS stores each process's context in its **PCB**.

**Context switch:** saving one process's state (into its PCB) and loading another's — enables multitasking, but has overhead.

---

## 4. Process States

```
      ┌──────┐  admit   ┌──────┐  dispatch  ┌─────────┐
      │ NEW  │─────────▶│READY │───────────▶│ RUNNING │
      └──────┘          └──────┘◀───────────└────┬────┘
                           ▲   timeout/preempt    │
                           │                       │ exit
                  I/O done  │        I/O wait      ▼
                        ┌───┴────┐            ┌──────────┐
                        │WAITING │◀───────────│TERMINATED│
                        │(BLOCKED)│           └──────────┘
                        └────────┘
```
- **New** → created. **Ready** → waiting for CPU. **Running** → executing. **Waiting/Blocked** → waiting for I/O. **Terminated** → finished.

---

## 5. Threads

A **thread** is the smallest unit of execution within a process ("lightweight process"). Threads of a process **share** code, data, and files but have their **own** stack, registers, and PC.

**Process vs Thread:**
| Process | Thread |
|---------|--------|
| Independent, own memory | Shares process memory |
| Heavy (more overhead) | Lightweight |
| Slow context switch | Fast context switch |
| Communication via IPC | Direct (shared memory) |

**Benefits:** responsiveness, resource sharing, parallelism (multi-core), economy.
**Types:** user-level threads (fast, kernel-unaware) vs kernel-level threads (OS-managed). Multithreading models: many-to-one, one-to-one, many-to-many.

---

## 6. CPU Scheduling

The scheduler decides which ready process gets the CPU next.

**Key terms:**
- **Arrival Time (AT):** when the process enters ready queue.
- **Burst Time (BT):** CPU time required.
- **Completion Time (CT):** when it finishes.
- **Turnaround Time (TAT) = CT − AT.**
- **Waiting Time (WT) = TAT − BT.**
- **Response Time:** first CPU access − AT.
- **Throughput:** processes completed per unit time.

**Preemptive** (CPU can be taken away) vs **Non-preemptive** (runs to completion/block).

| Algorithm | Type | Idea | Notes |
|-----------|------|------|-------|
| **FCFS** | Non-preemptive | First Come First Served | Simple; **convoy effect** |
| **SJF** | Non-preemptive | Shortest Job First | Optimal avg WT; needs BT prediction; starvation |
| **SRTF** | Preemptive | Shortest Remaining Time First | Preemptive SJF |
| **Priority** | Both | Highest priority first | Starvation → fix with **aging** |
| **Round Robin (RR)** | Preemptive | Fixed **time quantum**, cyclic | Fair; good response time |
| **Multilevel Queue** | — | Multiple queues by type | — |
| **Multilevel Feedback Queue** | — | Processes move between queues | Adaptive |

**Worked example (FCFS):** P1(BT 4), P2(BT 3), P3(BT 1), all arrive at 0.
```
Gantt: | P1 | P2 | P3 |
        0    4    7    8
CT: P1=4, P2=7, P3=8
TAT = CT−AT: 4, 7, 8   → avg = 6.33
WT = TAT−BT: 0, 4, 7   → avg = 3.67
```
> **Exam:** SJF gives **minimum average waiting time** but may cause **starvation**; RR depends on the **time quantum** (small → more context switches, large → behaves like FCFS). Aging prevents starvation in priority scheduling.

---

## 7. Process Synchronization

When multiple processes access shared data concurrently, we need synchronization to avoid a **race condition** (outcome depends on timing).

**Critical Section (CS)** — code accessing shared resources. A good solution ensures:
1. **Mutual Exclusion** — only one process in CS at a time.
2. **Progress** — if no one is in CS, a waiting process can enter.
3. **Bounded Waiting** — a process won't wait forever.

**Classic solutions:** Peterson's algorithm (software), disabling interrupts, **semaphores**, **mutexes**, monitors.
**Classic problems:** Producer-Consumer (bounded buffer), Readers-Writers, Dining Philosophers.

---

## 8. Semaphore & Mutex

**Semaphore** — an integer variable used for synchronization, accessed via two atomic operations:
- **wait/P (down):** decrement; if <0, block.
- **signal/V (up):** increment; wake a waiting process.

Types: **Binary semaphore** (0/1, like a lock) and **Counting semaphore** (any non-negative value, for N resources).

**Mutex (Mutual Exclusion lock)** — a locking mechanism; only the thread that **locked** it can unlock it (ownership).

| Mutex | Semaphore |
|-------|-----------|
| Locking mechanism (ownership) | Signaling mechanism |
| Binary (locked/unlocked) | Binary or counting |
| Only owner unlocks | Any process can signal |
| One resource | Multiple resources |

> **Exam:** Mutex = ownership + one resource; Semaphore = signaling + can count multiple resources.

---

## 9. Deadlock

A **deadlock** is a state where a set of processes are each **waiting for a resource held by another** — none can proceed.

**Four necessary conditions (ALL must hold — memory trick "MHNC"):**
1. **Mutual Exclusion** — resource held in non-shareable mode.
2. **Hold and Wait** — process holds one resource, waits for another.
3. **No Preemption** — resources can't be forcibly taken.
4. **Circular Wait** — a cycle of processes each waiting for the next.

**Handling strategies:**
| Strategy | How |
|----------|-----|
| **Prevention** | Deny one of the 4 conditions |
| **Avoidance** | **Banker's Algorithm** — grant only if system stays in a **safe state** |
| **Detection & Recovery** | Allow, detect via wait-for graph, then kill/rollback |
| **Ignore (Ostrich)** | Pretend it won't happen (used by many OSes) |

> **Exam gold:** All four conditions are **necessary** for deadlock. Banker's algorithm is for **avoidance** (checks safe state before allocation). Breaking circular wait (ordering resources) is a common **prevention** technique.

---

## 10. Memory Management

The OS manages allocation of main memory to processes.

**Contiguous allocation:**
- **Fixed partitioning** — memory split into fixed blocks (internal fragmentation).
- **Variable partitioning** — blocks sized to need (external fragmentation).

**Placement strategies:** **First Fit** (first big-enough hole), **Best Fit** (smallest adequate hole), **Worst Fit** (largest hole).

**Fragmentation:**
- **Internal** — allocated block larger than needed (wasted space inside).
- **External** — enough total free memory but not contiguous. Fixed by **compaction** or paging.

---

## 11. Paging & Segmentation

**Paging** — divides physical memory into fixed-size **frames** and logical memory into equal-size **pages**. A **page table** maps pages → frames. Eliminates external fragmentation (may have small internal fragmentation).
```
Logical address = Page number + Offset
Page table maps page → frame; physical address = frame×size + offset
```
- **TLB (Translation Lookaside Buffer)** — a cache of recent page-table entries to speed up address translation.

**Segmentation** — divides memory into variable-size **segments** matching logical divisions (code, stack, data). Uses a **segment table** (base + limit).

| Paging | Segmentation |
|--------|--------------|
| Fixed-size pages | Variable-size segments |
| No external fragmentation | External fragmentation |
| Internal fragmentation possible | No internal fragmentation |
| Invisible to programmer | Visible (logical units) |

---

## 12. Virtual Memory & Page Replacement

**Virtual memory** — lets processes use more memory than physically available by keeping only needed pages in RAM and the rest on disk (swap). Enabled by **demand paging** (load pages only when referenced).

- **Page fault** — referencing a page not in RAM → OS loads it from disk.
- **Thrashing** — excessive paging; CPU spends more time swapping than executing (too many processes / not enough frames).

**Page replacement algorithms** (choose a victim page when RAM is full):
| Algorithm | Idea |
|-----------|------|
| **FIFO** | Replace the oldest loaded page; suffers **Belady's anomaly** |
| **LRU** | Replace the least recently used page (good, needs tracking) |
| **Optimal (OPT/MIN)** | Replace the page not used for the longest future time (theoretical best) |
| **LFU / MFU / Clock** | Frequency-based / second-chance |

**Worked example (FIFO, 3 frames, string 1 2 3 4 1 2 5):**
```
Ref:  1  2  3  4  1  2  5
      F  F  F  F  F  F  F   → count page faults; oldest replaced first
```
> **Exam:** **Belady's anomaly** = more frames can cause MORE page faults (only in **FIFO**). **Optimal** gives the fewest faults but needs future knowledge. **LRU** approximates optimal.

---

## 13. Disk Scheduling

Order disk I/O requests to minimize **seek time** (head movement).

| Algorithm | Idea |
|-----------|------|
| **FCFS** | Serve in arrival order (fair, not efficient) |
| **SSTF** | Shortest Seek Time First (nearest request) — starvation possible |
| **SCAN (Elevator)** | Head sweeps to one end, then reverses |
| **C-SCAN** | Sweeps one direction, jumps back to start (uniform wait) |
| **LOOK / C-LOOK** | Like SCAN/C-SCAN but only to the last request, not disk end |

**Computed metric:** total head movement (sum of |current − next| across the request sequence).

---

## 14. File Systems

Organize and store files on disk.

- **File** — named collection of related data. **Attributes:** name, type, size, permissions, timestamps.
- **File operations:** create, open, read, write, close, delete, seek.
- **Directory structures:** single-level, two-level, tree, acyclic-graph.
- **File allocation methods:**
  | Method | Idea |
  |--------|------|
  | **Contiguous** | Consecutive blocks (fast, fragmentation) |
  | **Linked** | Blocks linked by pointers (no random access) |
  | **Indexed** | Index block holds all block pointers (random access) |
- **Common file systems:** FAT32, NTFS (Windows); ext4, XFS, Btrfs (Linux); APFS (macOS).
- **inode** (Linux/Unix) — stores file metadata + block pointers (not the name).

---

## 15. Kernel, Shell & System Calls

- **Kernel** — the core of the OS; manages CPU, memory, devices, and system calls. Runs in **kernel mode** (privileged). Types:
  | Kernel | Traits |
  |--------|--------|
  | **Monolithic** | All services in kernel space (fast) — Linux |
  | **Microkernel** | Minimal kernel; services in user space (modular, reliable) — MINIX |
  | **Hybrid** | Mix — Windows, macOS |
- **Shell** — interface (CLI/GUI) between user and kernel (Bash, PowerShell).
- **System call** — the way a user program requests a service from the kernel (mode switch user→kernel). Categories: **process control** (fork, exec, exit, wait), **file** (open, read, write, close), **device**, **information** (getpid), **communication** (pipe, socket).

**User mode vs Kernel mode:** user mode is restricted; privileged operations require switching to kernel mode via a system call (trap).

> **Exam:** A **system call** is the interface to the kernel. `fork()` creates a new process (child copy); `exec()` replaces the process image.

---

## 16. Linux vs Windows

| Feature | Linux | Windows |
|---------|-------|---------|
| Source | Open source | Proprietary |
| Kernel | Monolithic | Hybrid |
| File system | ext4, XFS | NTFS |
| CLI | Bash (powerful) | CMD/PowerShell |
| Cost | Free | Paid |
| Security | Very secure, permissions | Improving |
| Use | Servers, dev, embedded | Desktops, gaming |

*(Detailed Linux commands are in Volume 12.)*

---

# 📝 Chapter Question Bank

## ✅ 50 Multiple Choice Questions

**1.** An OS is an interface between:
A) User and application B) User and hardware C) CPU and RAM D) Disk and CPU
**Ans: B.**

**2.** A program in execution is a:
A) Thread B) Process C) File D) Kernel
**Ans: B.**

**3.** Which stores process information?
A) TLB B) PCB C) Page table D) inode
**Ans: B.**

**4.** Turnaround time =
A) CT − AT B) BT − WT C) AT − CT D) CT + BT
**Ans: A.**

**5.** Waiting time =
A) CT − AT B) TAT − BT C) BT − AT D) CT − BT
**Ans: B.**

**6.** Which gives minimum average waiting time?
A) FCFS B) SJF C) RR D) Priority
**Ans: B.**

**7.** Round Robin uses:
A) Priority B) Time quantum C) Burst prediction D) Aging
**Ans: B.**

**8.** Convoy effect occurs in:
A) SJF B) FCFS C) RR D) SRTF
**Ans: B.**

**9.** Aging solves:
A) Deadlock B) Starvation C) Thrashing D) Fragmentation
**Ans: B.**

**10.** A lightweight process is a:
A) Kernel B) Thread C) Semaphore D) Page
**Ans: B.**

**11.** Threads of a process share:
A) Stack B) Registers C) Code & data D) PC
**Ans: C.**

**12.** Which is NOT a process state?
A) Ready B) Running C) Compiled D) Waiting
**Ans: C.**

**13.** A race condition arises from:
A) Deadlock B) Unsynchronized shared access C) Paging D) Scheduling
**Ans: B.**

**14.** Mutual exclusion means:
A) Many in CS B) One process in CS at a time C) No CS D) Infinite wait
**Ans: B.**

**15.** A binary semaphore has values:
A) 0–255 B) 0 or 1 C) any D) −1 to 1
**Ans: B.**

**16.** Only the owner can unlock a:
A) Semaphore B) Mutex C) Monitor D) Page
**Ans: B.**

**17.** How many conditions are necessary for deadlock?
A) 2 B) 3 C) 4 D) 5
**Ans: C.**

**18.** Which is NOT a deadlock condition?
A) Mutual exclusion B) Hold and wait C) Preemption D) Circular wait
**Ans: C.** (No preemption is the condition.)

**19.** Banker's algorithm is used for deadlock:
A) Prevention B) Avoidance C) Detection D) Recovery
**Ans: B.**

**20.** Which handling ignores deadlock?
A) Banker's B) Ostrich C) Detection D) Prevention
**Ans: B.**

**21.** Paging divides memory into:
A) Segments B) Fixed-size frames/pages C) Variable blocks D) Files
**Ans: B.**

**22.** TLB is a cache for:
A) Data B) Page-table entries C) Files D) Registers
**Ans: B.**

**23.** External fragmentation is solved by:
A) Larger pages B) Compaction/paging C) FCFS D) Aging
**Ans: B.**

**24.** Segmentation causes:
A) Internal frag B) External fragmentation C) Thrashing D) Starvation
**Ans: B.**

**25.** Referencing a page not in RAM causes a:
A) Deadlock B) Page fault C) Trap only D) Context switch
**Ans: B.**

**26.** Excessive paging is called:
A) Fragmentation B) Thrashing C) Starvation D) Aging
**Ans: B.**

**27.** Belady's anomaly occurs in:
A) LRU B) Optimal C) FIFO D) LFU
**Ans: C.**

**28.** Which page replacement is theoretically best?
A) FIFO B) LRU C) Optimal D) Clock
**Ans: C.**

**29.** LRU replaces the:
A) Oldest loaded B) Least recently used C) Most used D) Random page
**Ans: B.**

**30.** Which disk scheduling moves like an elevator?
A) FCFS B) SSTF C) SCAN D) C-LOOK
**Ans: C.**

**31.** SSTF may cause:
A) Deadlock B) Starvation C) Thrashing D) Fragmentation
**Ans: B.**

**32.** inode stores:
A) File name B) File metadata + block pointers C) Directory only D) Password
**Ans: B.**

**33.** Which file allocation gives fast random access?
A) Linked B) Contiguous C) Indexed D) FAT
**Ans: C.** (Indexed; contiguous also allows it but fragments.)

**34.** The core of an OS is the:
A) Shell B) Kernel C) Compiler D) Driver
**Ans: B.**

**35.** Linux uses which kernel type?
A) Microkernel B) Monolithic C) Exokernel D) Nano
**Ans: B.**

**36.** A system call switches from:
A) Kernel to user B) User to kernel mode C) Disk to CPU D) RAM to ROM
**Ans: B.**

**37.** `fork()` creates a:
A) Thread B) Child process C) File D) Semaphore
**Ans: B.**

**38.** `exec()` does what?
A) Ends process B) Replaces process image C) Creates thread D) Locks resource
**Ans: B.**

**39.** The shell is:
A) The kernel B) User-kernel interface C) A driver D) A scheduler
**Ans: B.**

**40.** Which is preemptive?
A) FCFS B) SJF C) Round Robin D) None
**Ans: C.**

**41.** Best Fit chooses the:
A) First hole B) Largest hole C) Smallest adequate hole D) Random hole
**Ans: C.**

**42.** Real-time OS guarantees:
A) Max throughput B) Response within deadlines C) No deadlock D) No paging
**Ans: B.**

**43.** Context switch saves state to:
A) TLB B) PCB C) Page table D) inode
**Ans: B.**

**44.** Counting semaphore is used for:
A) One resource B) Multiple resources C) Locking only D) Deadlock
**Ans: B.**

**45.** Which prevents starvation in priority scheduling?
A) Aging B) Compaction C) Paging D) TLB
**Ans: A.**

**46.** Demand paging loads a page:
A) At start B) When referenced C) Never D) On exit
**Ans: B.**

**47.** C-SCAN improves SCAN by:
A) Skipping requests B) Uniform wait (jump to start) C) Random order D) FCFS
**Ans: B.**

**48.** Producer-consumer is a ___ problem.
A) Scheduling B) Synchronization C) Paging D) Disk
**Ans: B.**

**49.** Microkernel keeps services in:
A) Kernel space B) User space C) Cache D) Disk
**Ans: B.**

**50.** Throughput measures:
A) CPU speed B) Processes completed per unit time C) Memory D) Seek time
**Ans: B.**

---

## ✍️ 20 Short Questions
1. Define OS and list its functions.
2. Types of operating systems (with examples).
3. Program vs process; what is a PCB?
4. Draw and explain the process state diagram.
5. Process vs thread.
6. Define AT, BT, CT, TAT, WT, response time.
7. Compare FCFS, SJF, RR, Priority scheduling.
8. What is a race condition and the critical-section problem?
9. Semaphore vs mutex.
10. State the four deadlock conditions.
11. Explain deadlock handling strategies (with Banker's algorithm).
12. Internal vs external fragmentation; placement strategies.
13. Paging vs segmentation.
14. What is virtual memory and demand paging?
15. Explain page faults and thrashing.
16. Compare FIFO, LRU, Optimal; what is Belady's anomaly?
17. Compare disk scheduling algorithms.
18. File allocation methods.
19. Kernel types; user vs kernel mode.
20. What is a system call? Give examples.

## 🧾 10 Long Questions
1. Explain process management: states, PCB, context switching.
2. Explain and solve all CPU scheduling algorithms with Gantt charts and average WT/TAT.
3. Explain synchronization: critical section, semaphores, mutex, classic problems.
4. Explain deadlock fully: conditions, prevention, avoidance (Banker's), detection.
5. Explain memory management: partitioning, fragmentation, placement strategies.
6. Explain paging and segmentation with address translation and TLB.
7. Explain virtual memory, demand paging, page replacement (with worked page faults).
8. Explain and compute all disk scheduling algorithms with head movement.
9. Explain file systems: attributes, directory structures, allocation methods, inode.
10. Explain kernel types, shell, system calls, and user vs kernel mode.

## 🎤 20 Viva Questions (answers)
1. **OS role?** Interface between user and hardware; resource manager.
2. **Program vs process?** Passive code vs active execution.
3. **PCB?** Structure holding a process's state/info.
4. **Process vs thread?** Threads share memory; lighter.
5. **TAT & WT formulas?** TAT=CT−AT; WT=TAT−BT.
6. **Min avg WT algorithm?** SJF.
7. **RR depends on?** Time quantum.
8. **Race condition?** Outcome depends on execution timing of shared access.
9. **Mutex vs semaphore?** Ownership/one resource vs signaling/counting.
10. **Deadlock conditions?** Mutual excl., hold & wait, no preemption, circular wait.
11. **Banker's algorithm?** Deadlock avoidance via safe state.
12. **Internal vs external fragmentation?** Waste inside block vs scattered free memory.
13. **Paging vs segmentation?** Fixed pages vs variable logical segments.
14. **Virtual memory?** Use disk to extend RAM via demand paging.
15. **Page fault?** Referenced page not in RAM.
16. **Thrashing?** Excessive paging, low CPU utilization.
17. **Belady's anomaly?** More frames → more faults (FIFO).
18. **Best page replacement?** Optimal (theoretical); LRU practical.
19. **System call?** User program's request to the kernel.
20. **fork() vs exec()?** Create child process vs replace process image.

## 💻 Numerical/Coding Exercises
1. Given processes with AT/BT, compute WT & TAT for FCFS, SJF, SRTF, RR (draw Gantt charts).
2. Priority scheduling with and without aging.
3. Compute page faults for FIFO, LRU, Optimal on a reference string (3 & 4 frames) — show Belady's anomaly.
4. Compute total head movement for FCFS, SSTF, SCAN, C-SCAN given a request queue.
5. Banker's algorithm — determine if a state is safe; find a safe sequence.
6. Producer-consumer using semaphores (pseudocode).
7. Simulate `fork()` behavior — predict how many processes/prints result.
8. Best/First/Worst fit allocation for given holes & requests.

## 🧩 Interview Questions
- Why does SJF minimize average waiting time but risk starvation?
- Explain how a page fault is serviced end to end.
- How would you detect and recover from a deadlock in production?
- Why is a context switch expensive?
- Difference between multiprogramming, multitasking, and multiprocessing?

---

# 📄 Cheat Sheet
```
OS FUNCTIONS: process, memory, file, I/O, device, security
PROGRAM(passive) vs PROCESS(active); info in PCB; context switch saves to PCB
STATES: New→Ready→Running→(Waiting)→Terminated
THREAD: shares code/data/files; own stack/registers/PC; lightweight
SCHED TERMS: TAT=CT−AT  WT=TAT−BT
SCHEDULING: FCFS(convoy) SJF(min WT,starve) SRTF(preempt) Priority(aging) RR(quantum)
SYNC: critical section needs mutual-excl+progress+bounded-wait; race condition
SEMAPHORE(signal, binary/counting) vs MUTEX(lock, ownership, 1 resource)
DEADLOCK(4): MutualExcl, Hold&Wait, NoPreemption, CircularWait
  handle: Prevention | Avoidance(Banker's,safe state) | Detection | Ostrich
FRAGMENTATION: internal(inside block) external(scattered→compaction)
FIT: First/Best(smallest ok)/Worst(largest)
PAGING(fixed frames,no ext frag,TLB) vs SEGMENTATION(variable,ext frag)
VIRTUAL MEM: demand paging; PAGE FAULT; THRASHING(excess paging)
REPLACE: FIFO(Belady) LRU(recent) OPTIMAL(future,best) Clock
DISK: FCFS SSTF(starve) SCAN(elevator) C-SCAN(uniform) LOOK/C-LOOK
FILE ALLOC: contiguous/linked/indexed; inode=metadata+pointers
KERNEL: monolithic(Linux) micro(user space) hybrid(Win/mac)
SYSCALL: user→kernel mode; fork(child) exec(replace image)
```

# 🔁 Revision Notes
- TAT=CT−AT, WT=TAT−BT — practice Gantt-chart numericals.
- SJF min avg WT (starvation); RR fair (quantum); aging fixes starvation.
- Semaphore(signal/counting) vs Mutex(lock/ownership).
- Four deadlock conditions (MHNC); Banker's = avoidance/safe state.
- Paging(fixed, no external frag) vs segmentation(variable); TLB caches page table.
- Virtual memory via demand paging; page fault; thrashing.
- FIFO(Belady's anomaly), LRU, Optimal(best); practice counting page faults.
- Disk: FCFS/SSTF/SCAN/C-SCAN + head movement calc.
- System call switches user→kernel; fork vs exec.

---
*End of Volume 7. Next: Volume 8 — Computer Networks.*
