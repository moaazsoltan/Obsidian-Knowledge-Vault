---
tags:
aliases: 8d9e2460-2ed8-4b58-aa18-eafec6b995ab
created: 2025-11-22 21:40:38
modified: 2026-02-09 20:58:27
visit-later: true
parent:
---
# Operating System Security and Access Control

## Main Takeaway

Operating system security fundamentally relies on robust **access control mechanisms** to protect resources (memory, files, I/O) from unauthorized access.  
Key concepts include:

- A **verifiable reference monitor**
- Different **access control models** (ACLs, capabilities, RBAC, MAC, etc.)
- **Memory protection** via virtual memory and hardware support
- Detailed **file system permissions** (e.g., Unix-style with setuid and inodes)

## 1. Introduction to Access Control

### 1.1. Core Idea

- **Access control** is the traditional center of gravity of computer security, where security engineering meets computer science.
- It ensures that only **authorized entities (subjects)** can perform specific **actions (access rights)** on **resources (objects)**.

### 1.2. Historical Context

- Emerged with **1960s time-sharing systems**, when multiple users/programs began sharing the same hardware.
- **1965–1975** was the “golden design age” for:
  - OS protection mechanisms
  - Hardware protection features
  - Address translation and memory protection

### 1.3. Core Components of Access Control

- **Policy**  
  - Defines *what is allowed*.  
  - Example: “Alice can read file X.”

- **Mechanism**  
  - Implements *how the policy is enforced*.  
  - Example: OS permission bits, authentication mechanisms, protocols.

- **Reference Point / Reference Monitor**  
  - The place where access decisions are actually enforced.

---

## 1.4. Access Control Matrix

- **Concept**: A theoretical model for access control.
  - Rows = **Subjects** (users, processes)
  - Columns = **Objects** (files, devices, etc.)
  - Cells = **Access rights** (e.g., read, write, execute)

- **Access Control Entries (ACEs)**  
  - Individual entries in the matrix specifying which rights a subject has over an object.

- **Policy Definition** involves:
  - Set of **subjects**
  - Set of **objects**
  - Set of **access rights** (e.g., read, write, execute, access time constraints)

### 1.5. General Types of Access Control

- **Discretionary Access Control (DAC)**
  - Permissions are under the control of the **resource owner**.
  - Example: Unix `chmod` for file permissions.

- **Mandatory Access Control (MAC)**
  - A **security policy administrator** defines permissions for every object.
  - Independent of the resource owner’s preferences.

---

## 1.6. Access Control Matrix Limitations & Alternatives

### 1.6.1. Scalability Problem

- Real systems may have:
  - Thousands/millions of **subjects**
  - Millions/billions of **objects**
- The matrix is:
  - Huge
  - Very **sparse**
  - Impractical to implement directly

### 1.6.2. Implementation Alternatives (Decomposition)

#### a) By Rows – Capabilities / C-Lists

- Represented per **subject**:
  - A list of all objects and rights that a subject holds.
  - Think of them like **tickets** or **bearer tokens**.

- **Properties**:
  - Must be **unforgeable** and **unpredictable**.
  - Digital signatures / cryptographic protection can ensure authenticity.

- **Challenge**:
  - Binding the capability securely to a specific **identity** or **principal** to prevent theft/misuse.

#### b) By Columns – Access Control Lists (ACLs)

- Represented per **object**:
  - A list of **subjects** and their corresponding **access rights**.

- **Disadvantages**:
  - Lists may be long → memory overhead.
  - Searching them can be inefficient.
  - Frequent changes to who can access the object require ACL updates.

### 1.6.3. Contextual Information in Access Decisions

Access control decisions can incorporate **extra context** beyond just subject/object identity:

- **Access Time**
  - Example: Only allow access during office hours.

- **Location**
  - Example: Only allow access from inside a corporate network.

This leads towards more flexible models like **Policy-Based Access Control (PBAC)**, but also increases rule complexity and management overhead.

---

## 2. Reference Monitor and Security Kernel

### 2.1. Reference Monitor

- **Function**:
  - Validates all references by **any program** to **any program, data, or device**.
  - Checks each reference against a list of authorized access types based on user and/or program identity and function.

- **Security Requirements**:

  1. **Tamper-proof**
     - Cannot be modified by unauthorized code or users.

  2. **Always Invoked**
     - Must intercept and mediate **every** access attempt.
     - Cannot be bypassed (e.g., by directly talking to hardware).

  3. **Verifiable**
     - Must be **small and simple enough** to be rigorously analyzed and tested.
     - Millions of lines of code are not realistically verifiable.

- These requirements motivated the concept of a **Security Kernel**.

### 2.2. Security Kernel

- **Idea**:
  - Centralize the **minimal** control structures and code required to enforce and verify:
    - Access control
    - Other core security functions
  - All within a small OS nucleus.

- **Design Philosophy**:
  - Separate core security-critical tasks into a **small, isolated component**.
  - Only this component runs in **privileged/kernel mode**.

### 2.3. Microkernel vs Monolithic Kernel (Torvalds–Tanenbaum Debate)

- **Minix (Andrew Tanenbaum)**:
  - Microkernel OS, used for teaching.
  - Emphasized **small, verifiable** kernel → good for security.

- **Linux (Linus Torvalds)**:
  - **Monolithic kernel**, focuses on **efficiency** and performance.

- **Debate**:
  - Trade-off between:
    - **Verifiability/security** (microkernel)
    - **Practical performance** (monolithic)

### 2.4. Why Security Kernels / Microkernels Are Rare in Mainstream OS

1. **Inefficiency**
   - More inter-process communication → performance overhead.

2. **Design Complexity**
   - Harder to design and correctly implement small kernels with strict isolation.

3. **Hybrid Approaches**
   - Modern OSs are often **not purely monolithic**:
     - They borrow microkernel ideas (modules, user-space services).
     - But are still largely monolithic in structure (e.g., Linux).

## 3. Other Fundamental Security Requirements

- **Authentication Requirements**
  - Access control is **meaningless** if subjects are not properly authenticated.
  - If impersonation is possible, permissions can be bypassed.

- **Hardware Security**
  - Physical access to hardware often allows attackers to bypass logical protections.
  - Physical security of:
    - Servers
    - Storage media
    - Network equipment
  - Is essential.

- **Communication Security**
  - The channels between:
    - Users ↔ System
    - System ↔ Other systems
  - Must be protected (e.g., against eavesdropping, tampering).

- **Supply Chain Security**
  - The full manufacturing and deployment chain must be trustworthy:
    - Hardware components
    - Firmware
    - OS and software
    - People involved in production and delivery

---

## 4. Memory Protection

### 4.1. Historical Context

- 1960s **time-sharing systems** introduced concurrency:
  - Many users/programs running concurrently on the same machine.
  - Immediately raised concerns about protecting users from each other.

- **Von Neumann architecture**:
  - Memory stores both **instructions** and **data**.
  - Protecting memory became a **core OS problem**.

- **Multics (1965–1975)**:
  - Influential project that introduced:
    - Segmented virtual addressing
    - Access control on segments
    - Protection rings
  - Heavily influenced later OS designs.

- **Process**:
  - A “running program” whose state includes:
    - Program counter
    - CPU registers
    - Memory mappings, etc.

### 4.2. Basic Memory Protection Scheme (Early Isolation)

- **Goal**:
  - Prevent one process from:
    - Writing into another process’s memory
    - Corrupting OS code/data

- **Three-Component Scheme**:

  1. **Descriptor Register**
     - Hardware register storing a **(base, bound)** pair.
     - Defines the **range** of memory addresses accessible to the current process.

  2. **Privileged Bit**
     - Must be set to allow modification of the descriptor register.
     - Only code running in **supervisor/kernel mode** can set it.

  3. **Supervisor**
     - OS component running in privileged mode.
     - Responsible for loading the descriptor register and enforcing access rules.

- **Limitations**:
  - “All-or-nothing” protection:
    - Good isolation between processes and OS.
    - But **coarse-grained**: difficult to have shared memory regions with different rights.
  - Cannot differentiate **read/write/execute** per region.

### 4.3. Modern Memory Management: Virtualization

#### 4.3.1. Segment Addressing

- Memory is divided into **segments**:
  - Each segment is a continuous block representing a logical unit (e.g., code, data, stack).

- A memory word is addressed as:
  - (**Segment number S**, **Offset W**)

- The OS maintains a **per-process descriptor segment**:
  - Contains a table of **segment descriptors** specifying:
    - Base address
    - Length
    - Access rights (R/W/X)

- **Benefit**:
  - Allows the same physical region to appear in different processes with:
    - Different segment numbers
    - Different access rights

#### 4.3.2. Virtual Memory

- **Concept**:
  - Each process has its own **virtual address space**, often larger than physical RAM.
  - A hardware component (MMU) + OS translate **virtual addresses → physical addresses**.

- **Benefits**:

  - **Protection**
    - Processes are isolated; one cannot directly access another’s memory or the OS.

  - **Flexibility**
    - Different virtual addresses in different processes can map to the same physical memory (e.g., shared libraries) with different permissions.

  - **Scalability**
    - Programs can use more apparent memory than physically exists:
      - Less-used pages are swapped to disk.
      - Access to those triggers a **page fault**.

  - **Ease of Use**
    - Programmers see a large, continuous address space instead of dealing directly with fragmented physical memory.

#### 4.3.3. Identities in the System

- **User ID (UID)**
  - Unique number for each user account.
  - Attached to processes to indicate which **user** they run on behalf of.

- **Process ID (PID)**
  - Unique identifier for each running process.
  - Used by the OS for scheduling, management, and signaling.

---

## 5. Unix File System Details

### 5.1. File System Structure

- Unix-like file systems form a **rooted tree**, starting at `/`.

#### 5.1.1. Inodes

- **Inode** = metadata container for a file or directory:
  - Stores:
    - Permissions
    - Owner UID and group GID
    - Flags
    - Timestamps
    - Number of hard links
    - Pointers to data blocks on disk

- Each file/directory has a unique **inode number** within its file system.

#### 5.1.2. Directories as Files

- A **directory** is a special type of file whose data contains:
  - A list of pairs `(d-name, d-inode)`:
    - `d-name` = file/directory name
    - `d-inode` = inode number

- **Path Resolution**:
  - When accessing `/a/b/c`:
    - Look up `a` in `/`’s directory data to get its inode.
    - Then read `a`’s directory content to find `b`.
    - Then from `b` find `c`, and finally the data blocks via `c`’s inode.

---

### 5.2. File and Directory Permissions (UGO Model)

- Each file/directory has:
  - **Owner**: user ID (UID)
  - **Group**: group ID (GID)

- Permissions are defined for:
  - **User** (owner)
  - **Group**
  - **Others** (everyone else)

- Permissions use **R, W, X** bits, but the semantics differ for files vs directories.

#### 5.2.1. Permissions for Regular Files

- **R (Read)**:
  - Can read file contents.

- **W (Write)**:
  - Can modify or truncate file contents.

- **X (Execute)**:
  - Can execute the file as a program or script.

#### 5.2.2. Permissions for Directories (LAT: List, Alter, Traverse)

- **R (List)**:
  - Can list the directory’s content (`ls`).

- **W (Alter)**:
  - Can change directory contents:
    - Create files
    - Delete files
    - Rename files
  - Often requires **X** as well.

- **X (Traverse/Search)**:
  - Can “enter” the directory:
    - Use it in a path (e.g., `cd dir`)
    - Access files if you know their names
  - Without **X**:
    - You may list the directory but cannot access its children, or vice versa depending on bit combinations.

---

### 5.3. Special Permission Bits

#### 5.3.1. Setuid Bit (Set User ID on Execution)

- Applied to **executable files**.

- When executed:
  - The process’s **effective UID (eUID)** becomes the **file owner’s UID**.
  - This is independent of the user’s **real UID (rUID)**.

- **Use Case**:
  - Allow ordinary users to run programs that need **elevated privileges**.
  - Example: `passwd`:
    - Needs root privileges to modify `/etc/shadow`.
    - Owned by root and marked setuid.

- **UID Types Tracked by OS**:
  - **rUID (Real UID)**:
    - Who started the process (used for accounting).
  - **eUID (Effective UID)**:
    - Used for **access control decisions**.
  - **sUID (Saved UID)**:
    - Allows temporarily dropping and re-acquiring privileges.

- **Security Risk**:
  - Vulnerabilities in setuid programs (e.g., buffer overflows) can lead to **privilege escalation** to root.

#### 5.3.2. Sticky Bit (t-bit)

- When set on a **directory**:
  - Users can only delete/rename files they **own**, even if the directory is **world-writable**.

- **Use Case**:
  - `/tmp`:
    - Everyone can create files there.
    - Sticky bit prevents users from deleting/renaming each other’s files.

---

### 5.4. Hard Links and Soft (Symbolic) Links

#### 5.4.1. Hard Links

- A **hard link**:
  - Creates another directory entry that points directly to the **same inode**.
  - Multiple names, one underlying file (one inode, one data).

- The inode’s **link count** tracks how many directory entries reference it.

- **Deletion Behavior**:
  - Deleting one hard link:
    - Decrements the inode’s link count.
    - Only when link count reaches **0** are the data blocks reclaimed.

- **Limitations**:
  - Usually cannot be used:
    - Across different file systems.
    - For directories (to avoid cycles and complexity).

#### 5.4.2. Soft Links (Symbolic Links / Symlinks)

- A **symlink**:
  - Is its own file with its **own inode**.
  - Its content is the **path** (string) of the target file/directory.

- **Deletion Behavior**:
  - Deleting the **target**:
    - Leaves a **dangling symlink** pointing to a non-existent path.
  - Deleting the symlink:
    - Does not affect the target.

- **Flexibility**:
  - Can point:
    - Across different file systems.
    - To files or directories.

---

## 6. Advanced Access Control Models

### 6.1. Role-Based Access Control (RBAC)

- **Concept**:
  - Users are assigned to **roles**.
  - Roles are assigned **permissions**.
  - A user’s effective permissions = union of permissions of their active roles.

- **Benefits**:
  - **Scalability**:
    - Easier to manage in large organizations:
      - Assign a role to a new employee instead of individual permissions.
  - **Stability**:
    - Role ↔ permission relationships change less frequently than user ↔ permission relationships.

- **Implementation**:
  - Often managed by centralized directory services:
    - e.g., Microsoft Active Directory, LDAP-based systems.

- **Challenge – Role Explosion**:
  - If every user has slightly different needs and you keep adding more roles:
    - You end up with nearly one role per user.
    - This negates RBAC’s management benefits.

---

### 6.2. Mandatory Access Control (MAC)

- **Philosophy**:
  - A central **security policy administrator** defines and enforces access.
  - Overrides discretionary choices by resource owners.

- **Example: Multi-Level Security (MLS)**

  - Each **subject (user)** has a **security clearance level**.
  - Each **object (document)** has a **classification level**.

  - Basic rule (simplified):
    - A subject may read a document if:
      - `clearance(subject) ≥ classification(object)`
    - Example:
      - “Top Secret” user can read “Secret” documents.
      - “Secret” user cannot read “Top Secret” documents.

- **Control**:
  - Users **cannot** change classification labels.
  - Only authorized administrators can modify labels according to policy.

- **Contrast with DAC**:
  - **DAC**:
    - Resource owners decide who can access their resources.
  - **MAC**:
    - Central administrator and policy determine access, not owners.

---

### 6.3. Other Advanced Models

- **ABAC (Attribute-Based Access Control)**:
  - Access decisions are based on attributes of:
    - Subject (e.g., department, job title)
    - Object (e.g., classification, resource type)
    - Environment (e.g., time, location, device)
    - Action (e.g., read, write, delete)

- **PBAC (Policy-Based Access Control)**:
  - Access determined by evaluating **policies/rules** over all relevant information.
  - Highly flexible and expressive.
  - Often used in large, complex systems where static role or ACL-based approaches are insufficient.

---
