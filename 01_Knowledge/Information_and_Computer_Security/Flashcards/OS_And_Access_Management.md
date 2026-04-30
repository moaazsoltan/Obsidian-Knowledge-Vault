---
tags:
  - "#flashcards/ics/os_and_access_management"
aliases: f93307fe-65db-4a36-b156-c18974042632
created: 2025-11-24 13:11:11
modified: 2026-01-09 05:24:23
visit-later: true
parent:
uid: e9cb1f0b-dbf4-4719-be9b-ea1790df4423
updated: 2025-11-25T01:03
---
## Section: Core OS Concepts

What is an operating system (OS) and what is its main role?
?
An operating system is system software that manages hardware resources and provides services and abstractions for user programs, acting as an intermediary between applications and the hardware.
<!--SR:!2026-01-11,2,205-->

What are the two main roles of an operating system when interacting with hardware and applications?
?
The OS acts as:
- A **resource manager**, allocating CPU, memory, I/O devices, and files.
- A **virtual machine provider**, offering higher-level abstractions such as processes, virtual memory, and files.
<!--SR:!2026-01-10,1,185-->

What is meant by the “virtual machine” abstraction provided by an operating system?
?
The virtual machine abstraction means that the OS hides low-level hardware details and presents applications with convenient, uniform interfaces such as processes, virtual address spaces, and files instead of raw devices and physical memory.
<!--SR:!2026-01-10,1,185-->

Which of the following best describes Linux?
+++
A) A single application that runs directly on hardware
B) A family of open-source Unix-like operating systems
C) A hardware architecture for embedded systems
D) A programming language used to write kernels
?
B — Linux is a family of open-source Unix-like operating systems that run on many types of hardware.
<!--SR:!2026-01-10,1,184-->

What is the difference between system programs and application programs?
+++
A) System programs provide OS services; application programs solve user tasks
B) System programs are always graphical; application programs are always text-based
C) System programs cannot be updated; application programs can
D) System programs run in user mode; application programs run in kernel mode
?
A — System programs support the OS and provide general services, while application programs focus on specific user tasks.
<!--SR:!2026-01-10,1,184-->

The mode in which the OS kernel executes with full hardware privileges is called ==kernel mode==.
<!--SR:!2026-01-10,1,184-->

The mode in which regular user programs execute with restricted privileges is called ==user mode==.
<!--SR:!2026-01-10,1,172-->

A special hardware instruction that transfers control from user mode to kernel mode to request an OS service is called a ==system call==.
<!--SR:!2026-01-10,1,172-->


## Section: Processes, Threads, and Scheduling

What is a process in the context of an operating system?
?
A process is a running program with its own address space, execution state (registers, program counter, stack), and associated resources such as open files.
<!--SR:!2026-01-10,1,172-->

What is stored in a process control block (PCB)?
?
A PCB typically stores the process ID, CPU registers and program counter, scheduling information, memory management info, accounting data, and I/O status such as open file descriptors.
<!--SR:!2026-01-10,1,185-->

How does a thread differ from a process?
?
Threads share a process’s address space and resources but have their own execution state (program counter, registers, stack), making them lighter weight than processes.
<!--SR:!2026-01-10,1,184-->

Which of the following best describes context switching?
+++
A) Switching from one OS to another
B) Saving the state of one process/thread and restoring the state of another
C) Upgrading the OS kernel
D) Switching the CPU from user mode to kernel mode
?
B — A context switch saves the CPU state of the current process/thread and restores the state of another so the CPU can resume its execution.
<!--SR:!2026-01-11,2,192-->

Why does an operating system use scheduling algorithms?
?
Scheduling algorithms decide which process or thread gets the CPU next to improve performance metrics such as throughput, response time, fairness, and CPU utilization.
<!--SR:!2026-01-10,1,184-->

Which scheduling algorithm always selects the ready process with the smallest total CPU burst time?
+++
A) First-Come, First-Served (FCFS)
B) Round Robin (RR)
C) Shortest Job First (SJF)
D) Priority scheduling
?
C — Shortest Job First chooses the process with the smallest predicted CPU burst.
<!--SR:!2026-01-10,1,172-->

In round-robin scheduling, the fixed amount of time a process can run before being preempted is called the ==time quantum==.
<!--SR:!2026-01-10,1,185-->

A process that is ready to run but is waiting for CPU time is in the ==ready== state.
<!--SR:!2026-01-10,1,185-->

A process that is waiting for I/O or some event to complete is in the ==blocked== (or ==waiting==) state.
<!--SR:!2026-01-10,1,184!2026-01-10,1,185-->


## Section: Synchronization and Deadlocks

What is the main purpose of synchronization mechanisms like locks or semaphores?
?
They coordinate concurrent access to shared data so that race conditions are prevented and data remains consistent when multiple threads or processes access it.
<!--SR:!2026-01-10,1,172-->

What is a race condition?
?
A race condition occurs when the outcome of concurrent execution depends on the timing or interleaving of operations on shared data, potentially leading to inconsistent or unexpected results.
<!--SR:!2026-01-10,1,185-->

Which of the following is NOT typically considered a primitive for synchronization?
+++
A) Mutex (lock)
B) Semaphore
C) Condition variable
D) Stack pointer
?
D — The stack pointer is a CPU register, not a synchronization primitive.
<!--SR:!2026-01-10,1,185-->

A lock that allows only one thread to enter a critical section at a time is called a ==mutual exclusion lock== (or ==mutex==).
<!--SR:!2026-01-10,1,172!2026-01-10,1,190-->

A section of code that must not be executed by more than one thread at a time is called a ==critical section==.
<!--SR:!2026-01-10,1,185-->

What is deadlock in operating systems?
?
Deadlock is a situation where a set of processes are blocked forever because each is waiting for a resource that another in the set holds, so none can proceed.
<!--SR:!2026-01-10,1,185-->

The four Coffman conditions for deadlock are
?
- Mutual exclusion
- Hold and wait
- no preemption
- circular wait
<!--SR:!2026-01-10,1,185-->

A strategy that ensures at least one of the deadlock conditions cannot hold (for example by preventing circular wait) is called ==deadlock prevention==.
<!--SR:!2026-01-10,1,184-->


## Section: Memory Management and Virtual Memory

What is the main goal of memory management in an operating system?
?
To provide processes with the illusion of large, private memory spaces while efficiently and safely sharing the physical memory among all running processes.
<!--SR:!2026-01-10,1,185-->

What is virtual memory?
?
Virtual memory is an abstraction that gives each process its own large, contiguous address space, which the OS maps onto physical memory and possibly disk using mechanisms such as paging.
<!--SR:!2026-01-10,1,185-->

In paging, how is a virtual address translated into a physical address?
?
The OS and hardware split the virtual address into a page number and an offset, look up the page number in the page table to find the corresponding frame number, and then combine the frame number with the offset to form the physical address.
<!--SR:!2026-01-11,2,204-->

Which data structure maps virtual pages to physical frames?
+++
A) Ready queue
B) Page table
C) File allocation table
D) Process control block
?
B — A page table stores the mapping from virtual page numbers to physical frame numbers.
<!--SR:!2026-01-10,1,185-->

What is a page fault?
?
A page fault occurs when a process accesses a virtual page that is not currently in physical memory, causing the OS to load the page from disk or swap space and update the page table.
<!--SR:!2026-01-10,1,185-->

The hardware cache that speeds up virtual-to-physical address translation by storing recent mappings is called the ==Translation Lookaside Buffer (TLB)==.
<!--SR:!2026-01-10,1,185-->

Bringing into memory only the pages that are actually needed by a process at runtime is known as ==demand paging==.
<!--SR:!2026-01-10,1,184-->

A high rate of page faults causing the system to spend most of its time swapping pages in and out instead of doing useful work is called ==thrashing==.
<!--SR:!2026-01-10,1,184-->


## Section: File Systems and I/O

What is the purpose of a file system in an operating system?
?
A file system organizes, stores, and retrieves data on storage devices by providing abstractions such as files and directories, and managing metadata like permissions and timestamps.
<!--SR:!2026-01-10,1,172-->

What is the difference between a file and a directory?
?
A file is a named collection of data, while a directory is a special file that contains entries mapping names to files or other directories, forming a hierarchical structure.
<!--SR:!2026-01-10,1,172-->

Which of the following is typically NOT part of file metadata?
+++
A) File size
B) File permissions
C) File owner
D) Actual file contents
?
D — The actual data is separate from metadata, which describes attributes like size, permissions, and owner.
<!--SR:!2026-01-10,1,190-->

Sequential access and random access refer to how ==data in a file== can be accessed.
<!--SR:!2026-01-10,1,185-->

The data structure used to represent a file’s metadata in many Unix-like systems is called an ==inode==.
<!--SR:!2026-01-10,1,185-->

What is buffering in the context of I/O?
?
Buffering is the use of temporary memory areas to hold data while it is being transferred between devices and processes, smoothing differences in speed and data size between producer and consumer.
<!--SR:!2026-01-10,1,185-->

The OS component responsible for hiding the details of specific hardware devices behind a uniform interface is called a ==device driver==.
<!--SR:!2026-01-10,1,184-->

The technique where the OS uses a dedicated controller to move data between memory and devices without involving the CPU for each word is called ==Direct Memory Access (DMA)==.
<!--SR:!2026-01-10,1,184-->


## Section: Protection and Security in OS

What is the goal of protection mechanisms in an operating system?
?
Protection mechanisms aim to control access to resources so that processes cannot interfere with each other or the OS, enforcing safety and isolation policies.
<!--SR:!2026-01-10,1,185-->

What is the principle of least privilege?
?
It is the security principle that each process or user should be granted only the minimum set of privileges necessary to perform their tasks, reducing potential damage from bugs or attacks.
<!--SR:!2026-01-10,1,184-->

Which of the following best describes an access control matrix?
+++
A) A table mapping users to passwords
B) A table that records physical memory usage
C) A conceptual table of which subjects can access which objects with which rights
D) A list of running processes
?
C — An access control matrix conceptually lists subjects (users/processes), objects (files/resources), and allowed operations.
<!--SR:!2026-01-10,1,190-->

In user–kernel isolation, hardware support such as ==privileged instructions== and ==mode bits== help enforce that user code cannot directly perform dangerous operations.
<!--SR:!2026-01-10,1,184!2026-01-10,1,172-->

A list attached to each object specifying which subjects have which permissions on that object is called an ==Access Control List (ACL)==.
<!--SR:!2026-01-10,1,172-->

What is a system call interface from a security perspective?
?
It is a controlled entry point into the kernel that validates arguments and enforces access control before performing privileged operations on behalf of user programs.
<!--SR:!2026-01-11,2,204-->

A bit in the CPU state that indicates whether the processor is running in privileged kernel mode or restricted user mode is called the ==mode bit==.
<!--SR:!2026-01-10,1,172-->

The mechanism in Unix-like systems where an executable runs with the file owner’s privileges instead of the caller’s is called the ==setuid== mechanism.
<!--SR:!2026-01-10,1,184-->
