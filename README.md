# 🖥️ Simple Operating System Simulation

This repository contains a kernel-level simulation of a multi-tasking operating system, built to demonstrate core OS mechanisms including CPU scheduling, virtual memory management, and process synchronization.

> **📝 Note on Project Scope:** This project was developed as part of the Operating Systems course at Ho Chi Minh City University of Technology (HCMUT). **This specific repository highlights my individual contributions, specifically focusing on Physical Memory Management (`memphy`) and Hardware Abstraction.**

---

## 👨‍💻 My Role & Contributions: Physical Memory Engineer

In this project, my primary responsibility was to architect and implement the **Physical Memory Subsystem** using C. This involved simulating how an OS kernel interacts with underlying hardware resources (RAM and SWAP).

My key contributions include:

* **Physical Memory Allocation (`memphy.c` & `physical_memphy.c`):** Implemented the low-level logic to simulate RAM and SWAP storage behaviors, ensuring robust data read/write operations at the hardware abstraction layer.
* **Frame Management:** Developed the physical frame allocation and tracking mechanisms. This acts as the backbone for the Virtual Memory Manager (MMU), allowing it to map virtual pages to actual physical frames.
* **Support for 5-Level Paging:** Engineered the memory structures to directly support a complex 64-bit multi-level paging architecture, handling high-capacity virtual address spaces efficiently.
* **Concurrency & Synchronization:** Integrated the physical memory unit with system-level synchronization locks (Mutex) to safely handle concurrent memory access, page faults, and swap-in/swap-out execution under multi-process workloads without data race conditions.

---

## ⚙️ Core OS Features Simulated

1.  **Multi-Level Queue (MLQ) Scheduler:** A priority-based CPU scheduling algorithm combined with Round-Robin, simulating Linux's O(1) scheduling concepts.
2.  **Memory Management Unit (MMU):** Handles virtual-to-physical address translation, segmentation (Code, Data, Heap, Stack), and dynamic memory allocation (`alloc`/`free`).
3.  **Swapping Mechanism:** Simulates the page-out and page-in processes when physical RAM is exhausted, utilizing secondary SWAP storage to maintain system stability.

---

## 🚀 How to Run & Test the Simulation

To compile and execute the test scenarios (`sched`, `sched_0`, `sched_1`), you need to configure the simulation environment first.

### 1. Configuration
Open the configuration file located at:
```text
include/os-cfg.h
```
Ensure the following three lines are **uncommented** (remove the `//`):
```c
#define MM_FIXED_MEMSZ
#define VMDBG 1
#define MMDBG 1
```

### 2. Build the Project
Open your terminal in the root directory and run:
```bash
make all
```

### 3. Execute Tests
Run the generated executable with one of the predefined test cases. For example:
```bash
./os sched
```

---
*Created by Vũ Thành Đạt as part of the CO2018 Operating Systems coursework.*
