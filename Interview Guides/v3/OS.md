# 🖥️ Operating Systems: SDE Interview Prep (Top 100)

**How this guide is organised** (sorted by interview importance, no question repeats across tiers)

| Tier | Questions | Focus |
|------|-----------|-------|
| **Part 1: Top 10** | Q1 to Q10 | Must-know fundamentals asked in almost every interview |
| **Part 2: Top 25 (continuation)** | Q11 to Q25 | Very common follow-ups and deeper fundamentals |
| **Part 3: Top 50 (continuation)** | Q26 to Q50 | Strong-candidate material: internals, I/O, file systems, Linux |
| **Part 4: Top 100 (continuation)** | Q51 to Q100 | Depth, edge topics, security, virtualization, coding and system-design links |

**Highlight legend** (Markdown has no real text colours, so emoji markers are used instead)

- 🔴 **Interview trap:** a common mistake or favourite follow-up
- 🟡 **Remember:** a fact or number worth memorising
- 🟢 **Pro tip:** something that makes your answer stand out

**Each question uses this layout:** Question, Polished answer, TL;DR, Key mappings.

---

# 🔥 PART 1: TOP 10 (Q1 to Q10)

---

### **Q1: What is the difference between a process and a thread? What do threads share, and why is a thread context switch cheaper?**

**Polished answer:**

A **process** is a running instance of a program. It owns a private virtual address space (code, data, heap, stack), a file descriptor table, a PID, credentials and other kernel resources. The kernel tracks it with a **Process Control Block (PCB)**, called `task_struct` in Linux.

A **thread** is the unit of CPU scheduling *inside* a process.

**Threads of the same process share:**

- Code (text) segment, global/static data, and the heap
- Open files and sockets (the file descriptor table)
- Signal handlers, current working directory, user and group IDs
- The same virtual address space and page table

**Each thread has its own:**

- Stack (local variables and call frames)
- Registers, including program counter and stack pointer
- Thread ID, scheduling priority, `errno`, signal mask
- Thread-local storage (TLS)

| Aspect | Process | Thread |
|--------|---------|--------|
| Address space | Private | Shared with siblings |
| Creation cost | High (copy or COW page tables, file table) | Low |
| Context switch | Heavy: switch page table (CR3), TLB effects, cache pollution | Light: same address space, so no page-table switch |
| Communication | IPC needed (pipes, sockets, shared memory) | Direct, via shared memory (needs locks) |
| Fault isolation | Strong: a crash affects only that process | Weak: one bad thread can kill the whole process |
| Use case | Isolation and security (Chrome tabs, nginx workers) | Shared-state parallelism (web server thread pools) |

**Why is a thread switch cheaper?** The kernel saves and restores only registers and the stack pointer. It does *not* change the address space, so the TLB is not flushed (on x86 without PCID, a process switch flushes the TLB) and the CPU caches stay warm.

> 🟡 **Remember:** In Linux, processes and threads are both "tasks" created by `clone()`. Flags such as `CLONE_VM`, `CLONE_FILES` and `CLONE_SIGHAND` decide how much is shared. `fork()` is just `clone()` with few sharing flags.

> 🔴 **Interview trap:** "Do threads have their own heap?" No. Heap memory is shared (allocators like glibc may use per-thread arenas internally, but the memory is still accessible by all threads).

**TL;DR:** A process is an isolated container with its own address space. Threads are lightweight execution paths inside it that share memory but have their own stack and registers. Threads are cheaper to create, switch and communicate between, but they need synchronization and offer no fault isolation.

**Key mappings:**

| Concept | Maps to |
|---------|---------|
| Process | PCB / `task_struct`, own page table |
| Thread | TCB, own stack + registers, shared page table |
| Linux creation | `fork()` / `clone()` / `pthread_create()` |
| Shared state danger | Race conditions, need mutex/atomics |
| Isolation need | Choose processes |

---

### **Q2: Explain the process lifecycle (states), what a PCB contains, and exactly what happens during a context switch.**

**Polished answer:**

**Process states (5-state model):**

1. **New:** the process is being created.
2. **Ready:** it is runnable and waiting for a CPU.
3. **Running:** instructions are executing on a CPU.
4. **Waiting / Blocked:** it waits for an event (I/O completion, lock, signal).
5. **Terminated:** it has finished, but the PCB may remain until the parent reads the exit status.

**Transitions:** New → Ready (admitted), Ready → Running (scheduler dispatch), Running → Ready (time slice expired or preempted), Running → Waiting (I/O request or blocking call), Waiting → Ready (event completed), Running → Terminated (exit). Many OSes add **Suspended** states (swapped out to disk).

**PCB contents:**

- Process ID, parent ID, state, priority
- Saved CPU registers and program counter
- Memory-management info (page table pointer, segment info)
- Open file table, I/O status
- Accounting info (CPU time used), credentials, signal state

**Context switch, step by step:**

1. A trigger occurs: timer interrupt, blocking syscall, or a higher-priority task becomes ready.
2. The CPU enters kernel mode and saves the current task's registers (PC, SP, general registers, flags) into its PCB.
3. The scheduler picks the next task and updates both task states.
4. The kernel switches the address space (loads the new page-table base, e.g. CR3 on x86) if the next task belongs to a different process.
5. It restores the next task's registers from its PCB and returns to user mode, resuming where that task left off.

**Cost:** *direct* cost is a few microseconds (save/restore, scheduler). *Indirect* cost is larger: cold CPU caches, TLB misses and branch-predictor pollution.

> 🔴 **Interview trap:** a context switch is **pure overhead**. No useful work happens during it, which is why a tiny time quantum hurts throughput.

**TL;DR:** A process moves between New, Ready, Running, Waiting and Terminated. The PCB stores everything needed to resume it. A context switch saves one task's CPU state into its PCB and loads another's, a pure-overhead operation that also pollutes caches and the TLB.

**Key mappings:**

| Event | State change |
|-------|--------------|
| `read()` on slow device | Running → Waiting |
| Timer interrupt | Running → Ready |
| I/O complete interrupt | Waiting → Ready |
| Scheduler dispatch | Ready → Running |
| `exit()` | Running → Terminated (zombie until `wait()`) |

---

### **Q3: What is a deadlock? State the four necessary conditions and explain prevention, avoidance, detection and recovery.**

**Polished answer:**

A **deadlock** is a situation where a set of processes/threads are each blocked forever, each holding a resource and waiting for a resource held by another in the set.

**Four Coffman conditions (all must hold simultaneously):**

1. **Mutual exclusion:** a resource can be held by only one process at a time.
2. **Hold and wait:** a process holds at least one resource while waiting for others.
3. **No preemption:** resources cannot be forcibly taken away.
4. **Circular wait:** there is a cycle P1 → P2 → ... → Pn → P1 of waiting.

**Classic example:** Thread A locks `m1` then wants `m2`. Thread B locks `m2` then wants `m1`. Both block forever.

**Handling strategies:**

| Strategy | Idea | Example |
|----------|------|---------|
| **Prevention** | Break at least one of the 4 conditions by design | Impose a global lock ordering (breaks circular wait). Request all resources up front (breaks hold-and-wait). Allow preemption (breaks no-preemption) |
| **Avoidance** | Grant a request only if the system stays in a *safe state* | **Banker's algorithm** (needs max demands in advance) |
| **Detection and recovery** | Let deadlocks occur, detect them, then fix | Cycle detection in the resource-allocation / wait-for graph. Recover by killing processes, rolling back, or preempting resources |
| **Ignore (Ostrich)** | Assume it is rare and reboot if it happens | Linux and Windows for most kernel resources |

**Practical advice for application code:** always acquire locks in the same order, use `tryLock` with a timeout, keep critical sections small, and avoid calling unknown code while holding a lock.

> 🔴 **Interview trap:** distinguish **deadlock** (blocked forever), **livelock** (threads keep changing state but make no progress) and **starvation** (a thread is indefinitely denied a resource, others still progress).

> 🟢 **Pro tip:** mention that a *wait-for graph* (resources collapsed out) is used for detection when each resource has a single instance, while multi-instance resources need a Banker-like detection algorithm.

**TL;DR:** Deadlock needs mutual exclusion, hold-and-wait, no preemption and circular wait. Break one condition (prevention), steer around unsafe states (avoidance, Banker's), detect and recover, or ignore it. In code, global lock ordering is the standard fix.

**Key mappings:**

| Condition broken | Technique |
|------------------|-----------|
| Circular wait | Total lock ordering |
| Hold and wait | Acquire all locks atomically / release before waiting |
| No preemption | `tryLock`, timeouts, rollback |
| Mutual exclusion | Make resource shareable (read-only, lock-free) |

---

### **Q4: What is a race condition and a critical section? Compare mutex, semaphore, spinlock, monitor and condition variable.**

**Polished answer:**

A **race condition** occurs when the result depends on the unpredictable timing or interleaving of threads accessing shared data. For example, `counter++` compiles to load, add, store, so two threads can both load 5 and both store 6, losing an update.

A **critical section** is the code that accesses shared state. A correct solution must provide:

1. **Mutual exclusion:** only one thread inside at a time.
2. **Progress:** if nobody is inside, a waiting thread must be allowed in without indefinite delay.
3. **Bounded waiting:** no thread waits forever (no starvation).

**Primitives:**

| Primitive | Description | Key points |
|-----------|-------------|-----------|
| **Mutex** | Lock with *ownership*: only the locker can unlock | Blocks (sleeps) when contended. Used for mutual exclusion |
| **Semaphore** | Integer counter with atomic `wait/P` (decrement, block if 0) and `signal/V` (increment, wake one) | No ownership. **Binary** (0/1) or **counting** (N resources). Good for signaling and resource pools |
| **Spinlock** | Busy-waits in a loop until the lock is free | No context switch. Good only for very short critical sections on multicore (the kernel uses it a lot) |
| **Monitor** | Language-level construct bundling data + mutex + condition variables | Java `synchronized` plus `wait/notify` |
| **Condition variable** | Lets a thread sleep until some *predicate* becomes true | Always used with a mutex. Always re-check the predicate in a `while` loop (spurious wakeups) |

**Hardware support:** atomic instructions such as **test-and-set**, **compare-and-swap (CAS)** and **fetch-and-add** are the foundation of all locks.

> 🔴 **Interview trap (mutex vs binary semaphore):** a mutex has an owner and is for *mutual exclusion*. A semaphore has no owner and is a *signaling* mechanism (one thread can `signal` what another `wait`s on). Mutexes can also support priority inheritance.

> 🟡 **Remember:** use spinlocks when the expected wait is shorter than a context switch. Otherwise use blocking locks.

**TL;DR:** Races come from unsynchronized shared access. Mutexes guarantee exclusive access with ownership, semaphores count resources and signal events, spinlocks busy-wait for tiny critical sections, and monitors and condition variables let threads wait for conditions safely.

**Key mappings:**

| Need | Use |
|------|-----|
| Protect shared variable | Mutex |
| Limit N concurrent users (connection pool) | Counting semaphore |
| Wait for an event or queue not empty | Condition variable + mutex |
| Nanosecond-scale kernel critical section | Spinlock |
| Lock-free counter | Atomic fetch-and-add |

---

### **Q5: Explain virtual memory, paging, page tables, the TLB and what happens on a page fault.**

**Polished answer:**

**Virtual memory** gives each process the illusion of a large, private, contiguous address space, independent of physical RAM. **Benefits:** isolation and protection, running programs larger than RAM, sharing (libraries, COW), simpler programming and linking, and lazy allocation.

**Paging:** the virtual address space is divided into fixed-size **pages** (commonly 4 KB) and physical memory into **frames** of the same size. A virtual address splits into **Virtual Page Number (VPN)** and **offset**. The **page table** maps VPN → frame number and holds flags in each Page Table Entry (PTE): *present, read/write, user/supervisor, accessed, dirty, no-execute*.

**Example (32-bit, 4 KB pages):** 12 offset bits, 20 VPN bits, so 2^20 entries. At 4 bytes each, a flat table costs 4 MB per process, which is why **multi-level page tables** exist: unused regions need no inner tables.

**TLB (Translation Lookaside Buffer):** a small, fast hardware cache of recent VPN → frame translations. A **hit** avoids a page-table walk (extra memory accesses). On a context switch to another process the TLB is flushed, or entries are tagged with an ASID/PCID.

**Effective Access Time:** EAT = hit_ratio x (TLB + mem) + (1 - hit_ratio) x (TLB + 2 x mem) for a single-level table.

**Page fault handling:**

1. The CPU raises an exception because the PTE is not present or the access is not permitted.
2. The kernel checks whether the address is valid (inside a VMA). If not, it sends **SIGSEGV** (segmentation fault).
3. If valid, it finds a free frame (evicting a victim via the replacement algorithm if needed, writing it to swap if dirty).
4. It loads the page from disk (swap or the executable file), or allocates a zeroed page.
5. It updates the PTE and the TLB, then **restarts the faulting instruction**.

> 🟡 **Remember:** a page fault is not always an error. **Minor** faults are served without disk I/O (e.g. first touch of an allocated page), while **major** faults need disk I/O.

**TL;DR:** Virtual memory maps per-process virtual pages to physical frames through (multi-level) page tables, accelerated by the TLB. A page fault is a trap that lets the OS lazily load or fix a mapping, or kill the process if the access is illegal.

**Key mappings:**

| Term | Meaning |
|------|---------|
| VPN + offset | Virtual address parts |
| PTE | Frame number + control bits |
| MMU | Hardware doing translation |
| TLB miss | Page-table walk |
| Page fault | Trap to kernel handler |

---

### **Q6: Describe the major CPU scheduling algorithms, their metrics, trade-offs, and how starvation is handled.**

**Polished answer:**

**Metrics:** CPU utilization, throughput, **turnaround time** (completion - arrival), **waiting time** (time spent in the ready queue), **response time** (arrival to first run), and fairness.

| Algorithm | Preemptive? | Strengths | Weaknesses |
|-----------|-------------|-----------|-----------|
| **FCFS** | No | Simple, no starvation | **Convoy effect**: short jobs stuck behind a long one |
| **SJF** (shortest job first) | No | **Provably minimal average waiting time** | Needs burst-length prediction. Starves long jobs |
| **SRTF** (shortest remaining time first) | Yes | Optimal for avg waiting time among preemptive | Starvation, overhead |
| **Round Robin (RR)** | Yes | Good response time, fair | Quantum too big becomes FCFS, too small causes switch overhead |
| **Priority** | Either | Honors importance | **Starvation**, fixed with **aging** (raise priority over time) |
| **MLFQ** (multi-level feedback queue) | Yes | Adapts without knowing burst lengths. Favors interactive jobs | Needs tuning. Gaming risk |
| **CFS (Linux)** | Yes | Fair share using virtual runtime in a red-black tree | Complexity |

**Worked example:** bursts P1=24, P2=3, P3=3, all arriving at t=0.

- FCFS (P1, P2, P3): waits are 0, 24, 27, so average = **17**.
- SJF (P2, P3, P1): waits are 0, 3, 6, so average = **3**.

**Burst prediction (SJF):** exponential averaging, tau(n+1) = alpha x t(n) + (1 - alpha) x tau(n).

> 🔴 **Interview trap:** "Which algorithm is best?" There is none. Batch systems favor throughput (SJF/FCFS), interactive systems favor response time (RR/MLFQ), and real-time systems need deadline-driven scheduling.

> 🟢 **Pro tip:** mention that practical schedulers (Linux CFS, Windows) are MLFQ- or fair-share-style hybrids with priorities and aging.

**TL;DR:** FCFS is simple but suffers convoys. SJF/SRTF minimize average wait but starve long jobs. RR gives fairness and good response with a well-chosen quantum. Priority scheduling needs aging. MLFQ and CFS are the practical choices.

**Key mappings:**

| Goal | Algorithm |
|------|-----------|
| Min avg waiting time | SJF / SRTF |
| Good interactive response | RR / MLFQ |
| Avoid starvation | Aging |
| Fair CPU share (Linux) | CFS (vruntime) |

---

### **Q7: Explain page replacement algorithms (FIFO, Optimal, LRU, Clock) and Belady's anomaly.**

**Polished answer:**

When memory is full and a page fault occurs, the OS must choose a **victim page**. The goal is to minimize page faults.

| Algorithm | Rule | Notes |
|-----------|------|-------|
| **FIFO** | Evict the oldest-loaded page | Simple. Can evict hot pages. Suffers **Belady's anomaly** |
| **Optimal (OPT / MIN)** | Evict the page not used for the longest *future* time | Lowest possible faults. Impossible to implement, used as a benchmark |
| **LRU** | Evict the least recently used page | Good approximation of OPT. Exact version needs a counter or stack per access (costly) |
| **Second chance / Clock** | Circular list with a *reference bit*: if 1, clear it and skip, if 0, evict | Cheap LRU approximation, widely used |
| **LFU / MFU** | Count-based | Rare in practice |
| **NRU / Aging** | Use reference and dirty bits periodically | Approximations |

**Belady's anomaly:** with FIFO, *increasing* the number of frames can *increase* faults. With reference string `1 2 3 4 1 2 5 1 2 3 4 5`, FIFO gives **9 faults with 3 frames but 10 faults with 4 frames**. LRU and OPT are **stack algorithms** (the set of pages in N frames is always a subset of those in N+1 frames), so they never show the anomaly.

**Replacement scope:** **global** (any frame in the system can be evicted) vs **local** (only the process's own frames).

> 🟡 **Remember:** prefer evicting *clean* pages (no write-back) over dirty ones. The dirty bit helps here.

**TL;DR:** OPT is the theoretical best, LRU approximates it well but is costly, Clock gives a cheap LRU-like behaviour, and FIFO is simple but can suffer Belady's anomaly (more frames, more faults).

**Key mappings:**

| Concept | Meaning |
|---------|---------|
| Reference bit | Used by Clock / second chance |
| Dirty bit | Page must be written back before eviction |
| Stack algorithm | No Belady's anomaly (LRU, OPT) |
| Victim | Page chosen for replacement |

---

### **Q8: What are user mode and kernel mode? How does a system call work, and how do interrupts, traps and exceptions differ?**

**Polished answer:**

The CPU has at least two privilege levels, controlled by a **mode bit** (x86 uses rings, with ring 0 for the kernel and ring 3 for user code). **Kernel mode** can execute privileged instructions (I/O, page-table changes, halting the CPU) and touch all memory. **User mode** cannot. This separation protects the OS and other processes from buggy or malicious programs.

**How a system call works (x86-64 Linux):**

1. The program calls a libc wrapper, e.g. `write()`.
2. The wrapper places the **syscall number** in a register (`rax`) and the arguments in other registers.
3. It executes the `syscall` instruction, which switches the CPU to ring 0 and jumps to the kernel entry point (set up by the OS at boot).
4. The kernel saves user state, validates arguments (never trust user pointers), looks up the handler in the **syscall table**, and runs it.
5. The result goes back in `rax`, and `sysret` returns to user mode.

**Types of control transfer into the kernel:**

| Type | Cause | Synchronous? | Example |
|------|-------|--------------|---------|
| **Interrupt** | External hardware event | Asynchronous | Timer tick, disk or network completion |
| **Trap** | Deliberate software request | Synchronous | System call (`int 0x80`, `syscall`) |
| **Exception / fault** | Error during an instruction | Synchronous | Page fault, divide by zero, illegal instruction |

> 🟢 **Pro tip:** frequently called, read-only calls like `gettimeofday` use the **vDSO** (a kernel-provided page mapped into user space) to avoid the syscall cost. Mention that syscall cost is hundreds of nanoseconds or more, higher with Spectre/Meltdown mitigations, so batching I/O matters.

**TL;DR:** User mode is restricted, kernel mode is privileged. System calls are the controlled gateway: put the syscall number and args in registers, execute a trap instruction, and the kernel validates and performs the service. Interrupts are asynchronous hardware events, while traps and exceptions are synchronous.

**Key mappings:**

| Item | Maps to |
|------|---------|
| libc `read()` | Syscall number + `syscall` instruction |
| Mode bit / ring | Privilege level |
| IDT / syscall table | Kernel dispatch tables |
| Page fault | Exception (fault) |

---

### **Q9: Compare paging and segmentation. What are internal and external fragmentation?**

**Polished answer:**

| Feature | **Paging** | **Segmentation** |
|---------|------------|------------------|
| Unit | Fixed-size pages | Variable-size logical segments (code, stack, heap) |
| Visible to programmer? | No (transparent) | Yes (logical view) |
| Fragmentation | **Internal** | **External** |
| Address | (page number, offset) | (segment number, offset) with base and limit |
| Sharing and protection | Per-page bits | Natural per segment (e.g. shared code segment) |
| Table | Page table | Segment table |

**Internal fragmentation:** wasted space *inside* an allocated block. For example, a process needing 10 KB with 4 KB pages gets 3 pages (12 KB), wasting 2 KB. On average, half a page per region is wasted.

**External fragmentation:** enough *total* free memory exists, but it is scattered in holes too small for a request. It affects variable-size allocation (segmentation, contiguous allocation, heaps). It can be reduced by **compaction** (expensive), best-fit/first-fit strategies, or by using paging.

**Modern systems:** x86-64 effectively uses a *flat* segmentation model and relies on **paging**. Some architectures combine segmentation with paging (**paged segmentation**) to get logical protection plus no external fragmentation.

> 🔴 **Interview trap:** paging has *no* external fragmentation, but it does have internal fragmentation. Choosing page size is a trade-off: larger pages mean fewer page-table entries and TLB misses but more internal waste.

**TL;DR:** Paging uses fixed blocks (no external fragmentation, some internal waste) and is invisible to programs. Segmentation uses logical variable-size blocks (natural protection and sharing) but suffers external fragmentation. Modern OSes use paging.

**Key mappings:**

| Problem | Appears in |
|---------|-----------|
| Internal fragmentation | Paging, fixed partitions, slab/buddy rounding |
| External fragmentation | Segmentation, contiguous allocation, malloc heaps |
| Fix for external | Paging, compaction |

---

### **Q10: What are the Inter-Process Communication (IPC) mechanisms, and when would you use each?**

**Polished answer:**

Processes have isolated address spaces, so the OS must provide explicit channels.

| Mechanism | How it works | Best for | Notes |
|-----------|--------------|----------|-------|
| **Pipe (anonymous)** | Unidirectional byte stream between related processes | Shell pipelines (for example, ls piped into grep) | Parent-child only. Kernel buffer |
| **Named pipe (FIFO)** | Pipe with a name in the file system | Unrelated processes on one machine | `mkfifo` |
| **Message queue** | Kernel-managed queue of discrete messages | Structured messages, decoupling | POSIX or System V |
| **Shared memory** | Same physical pages mapped into several processes | **Fastest** bulk data sharing | Needs your own synchronization (semaphores, mutexes) |
| **Memory-mapped file** | File mapped with `mmap()` | Shared data plus persistence | Page cache backed |
| **Sockets** | Network or Unix-domain endpoints | Client-server, across machines | Unix-domain sockets are faster for local use |
| **Signals** | Asynchronous notifications | Simple events (SIGTERM, SIGCHLD) | Carries almost no data |
| **Semaphores** | Counter-based coordination | Synchronization only | Not a data channel |

**Two models:** *message passing* (kernel copies data, simpler and safe, slower for big data) and *shared memory* (zero-copy after setup, fast, but you must synchronize).

**Minimal pipe example (C):**

```c
int fd[2]; pipe(fd);
if (fork() == 0) {            // child: writer
    close(fd[0]);
    write(fd[1], "hi", 2);
} else {                      // parent: reader
    close(fd[1]);
    char buf[8]; read(fd[0], buf, 8);
}
```

> 🟢 **Pro tip:** in microservice-style answers, relate it back: Unix-domain sockets for same-host sidecars, shared memory for high-throughput (e.g. databases, Redis-like caches), and sockets or message queues for networked communication.

**TL;DR:** Pick pipes and FIFOs for simple streams, message queues for discrete messages, shared memory for the highest speed (with locking), sockets for networked or flexible communication, and signals for lightweight notifications.

**Key mappings:**

| Need | Choose |
|------|--------|
| Parent-child stream | Anonymous pipe |
| Highest throughput | Shared memory + semaphore |
| Cross-machine | TCP socket |
| Notify only | Signal |

---

# ⚡ PART 2: TOP 25, CONTINUATION (Q11 to Q25)

---

### **Q11: Explain the classic synchronization problems (Producer-Consumer, Readers-Writers, Dining Philosophers) and their solutions.**

**Polished answer:**

**1. Producer-Consumer (bounded buffer).** Producers add items to a buffer of size N and consumers remove them. Use three semaphores: `empty = N` (free slots), `full = 0` (filled slots), and `mutex = 1` (buffer access).

```
Producer: wait(empty); wait(mutex); add item; signal(mutex); signal(full);
Consumer: wait(full);  wait(mutex); remove item; signal(mutex); signal(empty);
```

> 🔴 **Trap:** swapping the order (`wait(mutex)` before `wait(empty)`) can deadlock. A producer holding the mutex on a full buffer blocks the consumer from ever entering.

**2. Readers-Writers.** Many readers may read together, but a writer needs exclusive access.

- *Reader-preference:* readers never wait unless a writer is already writing, so **writers can starve**.
- *Writer-preference:* new readers wait if a writer is waiting, so **readers can starve**.
- Fair variants use a queue or turnstile. Modern code uses read-write locks (`pthread_rwlock_t`).

**3. Dining Philosophers.** Five philosophers share five forks and each needs two to eat. If all grab the left fork, they deadlock. Fixes:

- Allow at most N-1 philosophers to sit at once.
- **Resource hierarchy:** number the forks and always pick up the lower-numbered one first (breaks circular wait).
- Use an **arbiter/waiter** or acquire both forks atomically.
- Asymmetric: odd philosophers pick up left first, even ones pick up right first.

**TL;DR:** Producer-consumer uses empty/full counting semaphores plus a mutex. Readers-writers trades off reader vs writer starvation. Dining philosophers shows deadlock, solved by breaking circular wait (ordering, limiting, arbiter).

**Key mappings:** Bounded buffer → semaphores (empty, full, mutex) · Shared read, exclusive write → RW lock · Circular resource dependency → lock ordering.

---

### **Q12: What is thrashing? How do the working set model and locality of reference help prevent it?**

**Polished answer:**

**Thrashing** happens when a process (or the whole system) spends more time swapping pages in and out than executing. It occurs when the total memory demand of active processes exceeds physical RAM, so each fault evicts a page that is needed again immediately. CPU utilization *drops*, and a naive scheduler may then admit *more* processes, making it worse.

**Locality of reference:** programs access a small set of pages at any time (temporal and spatial locality). Thrashing means a process lacks enough frames for its current locality.

**Working set model (Denning):** the working set WS(t, delta) is the set of pages referenced in the last delta references. If the sum of all working-set sizes is greater than the number of frames, the OS should **suspend (swap out) a process** instead of letting everyone thrash.

**Other remedies:**

- **Page-Fault Frequency (PFF)** control: add frames when the fault rate is above an upper bound, remove them when below a lower bound.
- Use *local* replacement so one process cannot steal frames from others.
- Add RAM or reduce the degree of multiprogramming.

> 🟢 **Pro tip:** in production, a high `si/so` (swap-in/out) rate in `vmstat` with high I/O wait and low CPU is the signature of thrashing.

**TL;DR:** Thrashing means constant paging because processes do not have enough frames for their working sets. Control it by tracking working sets or fault frequency and reducing the number of active processes.

**Key mappings:** Locality → working set · Too many processes → low CPU, high paging → reduce multiprogramming · PFF → dynamic frame allocation.

---

### **Q13: Compare monolithic kernels, microkernels and hybrid kernels. Where does Linux fit?**

**Polished answer:**

| Design | Description | Pros | Cons | Examples |
|--------|-------------|------|------|----------|
| **Monolithic** | All OS services (scheduler, memory, FS, drivers, networking) run in one kernel address space in kernel mode | Fast (function calls, no IPC) | Large trusted code base. A driver bug can crash the whole system | Linux, traditional Unix, BSD |
| **Microkernel** | Only minimal services in the kernel (IPC, basic scheduling, memory). Drivers, file systems and servers run in user space | Modularity, fault isolation, security | IPC overhead | Minix, QNX, L4, seL4 |
| **Hybrid** | Microkernel-like structure but with many services moved back into the kernel for speed | Compromise | Complexity | Windows NT, macOS (XNU) |

**Linux** is monolithic but **modular**: it supports *loadable kernel modules* (drivers, file systems) that can be inserted and removed at runtime without rebooting.

Other approaches: **exokernel** (minimal abstractions, apps manage hardware via libraries), **unikernel** (app plus a minimal OS compiled into one image).

**TL;DR:** Monolithic means fast but less isolated. Microkernel means safer and modular but slower due to IPC. Hybrid mixes both. Linux is a modular monolithic kernel.

**Key mappings:** Monolithic → Linux · Microkernel → QNX, seL4 · Hybrid → Windows NT, XNU · Loadable modules → `insmod` / `modprobe`.

---

### **Q14: Explain `fork()`, `exec()` and `wait()`. What are zombie and orphan processes?**

**Polished answer:**

- **`fork()`** creates a child as a near-copy of the parent. It returns **twice**: the child's PID to the parent, `0` to the child, and `-1` on failure. The address space is copied lazily using **copy-on-write**.
- **`exec()` family** replaces the current process image (code, data, heap, stack) with a new program. The PID stays the same, and open file descriptors survive unless marked close-on-exec.
- **`wait()` / `waitpid()`** lets the parent block until a child terminates and collect its exit status.

**Shell pattern:** `fork()` → child calls `exec()` → parent calls `wait()`. Redirection and pipes are set up in the child between `fork` and `exec` using `dup2()`.

**Zombie:** a child that has terminated but whose parent has not yet called `wait()`. Its PCB entry stays only to hold the exit status. It uses no CPU or memory but occupies a PID slot. Fix: the parent calls `wait()` or handles `SIGCHLD`. Killing a zombie directly does nothing because it is already dead.

**Orphan:** a child whose parent exited first. It is **adopted by `init`/`systemd` (PID 1)**, which reaps it when it ends, so orphans are harmless.

> 🔴 **Trap:** "How many processes does `fork(); fork(); fork();` create?" The answer is 2^3 = 8 total, so 7 new children.

**TL;DR:** `fork` clones, `exec` replaces the program, `wait` reaps the child. A zombie is dead but unreaped, an orphan is alive but parentless (adopted by init).

**Key mappings:** Zombie → state `Z` in `ps` · `SIGCHLD` → child exit notification · Orphan → reparented to PID 1.

---

### **Q15: Compare user-level threads, kernel-level threads and the threading models (many-to-one, one-to-one, many-to-many). Where do green threads, goroutines and coroutines fit?**

**Polished answer:**

| Type | Managed by | Pros | Cons |
|------|-----------|------|------|
| **User-level threads** | A user-space library, kernel sees one process | Very fast creation and switching, no syscalls | A blocking syscall blocks *all* threads. No true multicore parallelism |
| **Kernel-level threads** | The OS kernel | True parallelism, a blocked thread does not block others | Heavier (syscalls, kernel structures) |

**Mapping models:**

- **Many-to-one:** many user threads mapped to one kernel thread (the downsides above).
- **One-to-one:** each user thread has a kernel thread (**Linux pthreads, Windows**). Simple and parallel, but one kernel thread per user thread limits scale.
- **Many-to-many (M:N):** user threads multiplexed onto a pool of kernel threads. It is flexible but complex.

**Modern runtimes:** **Go goroutines** use M:N scheduling with tiny growable stacks (a few KB), enabling millions of goroutines. **Java virtual threads** and **Python asyncio/Kotlin coroutines** are lightweight, cooperatively scheduled units on top of OS threads. They excel at I/O-bound work and do not help CPU-bound work beyond the number of cores.

> 🟢 **Pro tip:** explain *why* coroutines are cheap. A switch is just saving a few registers in user space, with no kernel involvement or full stack.

**TL;DR:** Kernel threads give real parallelism but cost more. User threads are cheap but can block together. Modern runtimes use M:N scheduling of lightweight tasks on a pool of OS threads.

**Key mappings:** pthreads → 1:1 · Goroutines → M:N · Blocking syscall in many-to-one → blocks all.

---

### **Q16: How does the OS allocate memory? Cover contiguous allocation strategies, the buddy system, the slab allocator and how `malloc` works.**

**Polished answer:**

**Contiguous allocation placement policies** (variable partitions):

- **First fit:** first hole that is big enough (fast, good in practice).
- **Best fit:** smallest sufficient hole (leaves tiny, useless fragments, needs a search).
- **Worst fit:** largest hole (rarely best).
These suffer **external fragmentation**.

**Buddy system:** memory is managed in power-of-two blocks. A request is rounded up and a larger block is split into two "buddies" until it fits. On free, buddies merge back if both are free. Merging is fast (buddy address = address XOR size), but it has **internal fragmentation** from power-of-two rounding. Linux uses it for physical page allocation.

**Slab allocator:** the kernel caches pre-initialized objects of fixed types (inodes, `task_struct`) in slabs, avoiding repeated init and reducing fragmentation. Linux uses SLUB/SLAB for `kmalloc`.

**User-space `malloc`:** it gets memory from the kernel via `brk/sbrk` (grows the heap) or `mmap` (large requests), then manages free lists/bins itself (glibc ptmalloc, jemalloc, tcmalloc). `free` usually returns memory to the allocator, *not* immediately to the OS.

**TL;DR:** Fit policies handle variable-size allocation but fragment. The buddy system allocates physical pages with fast merging. Slab caches kernel objects. `malloc` sits on `brk/mmap` and manages its own bins.

**Key mappings:** Buddy → page frames · Slab → kernel objects · `malloc` → `brk` / `mmap` · External fragmentation → fit policies.

---

### **Q17: Go deeper on address translation: multi-level page tables, inverted page tables, and calculating Effective Access Time (EAT) with a TLB.**

**Polished answer:**

**Multi-level page tables:** the VPN is split into indices into successive tables. **x86-64** uses 4 levels (9+9+9+9 index bits + 12 offset = 48-bit virtual addresses), with a 5-level option for 57 bits. Only the tables for used regions are allocated, saving memory, but a TLB miss costs up to 4 extra memory accesses.

**Inverted page table:** one entry *per physical frame* (storing process ID + VPN), so table size scales with RAM, not with virtual space. Lookup needs a **hash table**. Used by PowerPC and IA-64 variants. It makes sharing pages harder.

**EAT with TLB (worked example):**

- TLB access = 10 ns, memory access = 100 ns, hit ratio = 98%
- Hit: 10 + 100 = 110 ns
- Miss (single-level): 10 + 100 (page table) + 100 (data) = 210 ns
- EAT = 0.98 x 110 + 0.02 x 210 = 107.8 + 4.2 = **112 ns**

With demand paging: EAT = (1 - p) x memory_time + p x page_fault_time, where even p = 0.001 with an 8 ms fault service time dominates (about 8 microseconds average), showing why the fault rate must be tiny.

> 🟡 **Remember:** **huge pages** (2 MB / 1 GB) cut TLB pressure and walk depth for big-memory workloads (databases, JVMs).

**TL;DR:** Multi-level tables save memory at the cost of deeper walks, which the TLB hides. Inverted tables scale with RAM. EAT is a weighted average of hit and miss paths, and page faults dominate if they are not extremely rare.

**Key mappings:** 4 levels x 9 bits + 12 offset (x86-64) · TLB hit ratio → performance · Huge pages → fewer TLB misses.

---

### **Q18: What is the difference between preemptive and non-preemptive scheduling? What is priority inversion, and how is it solved?**

**Polished answer:**

**Non-preemptive:** once a process gets the CPU, it keeps it until it blocks or terminates. This is simple and has less overhead, but responsiveness suffers.

**Preemptive:** the OS can take the CPU away (timer interrupt, higher-priority arrival). It gives better responsiveness but needs careful synchronization of shared kernel data (hence preemptible kernels need preemption control).

**Priority inversion:** a high-priority task H waits for a lock held by a low-priority task L, while a medium-priority task M preempts L. Effectively M (medium) runs ahead of H (high), and H is delayed for an unbounded time.

**Solutions:**

- **Priority inheritance:** L temporarily inherits H's priority while holding the lock, so M cannot preempt it.
- **Priority ceiling protocol:** a lock has a ceiling equal to the highest priority of any task that may use it, and the holder runs at that ceiling.
- Avoid shared locks between priority classes, or use lock-free structures.

> 🟡 **Remember:** the famous real-life case is the **Mars Pathfinder (1997)** reset bug, fixed by enabling priority inheritance on a mutex via a remote patch.

**TL;DR:** Preemptive scheduling can interrupt running tasks. Priority inversion lets a medium task indirectly block a high one, and priority inheritance or ceilings fix it.

**Key mappings:** Inversion → H blocked by L, M runs · Fix → inheritance (`PTHREAD_PRIO_INHERIT`) · Real-time systems → care about this most.

---

### **Q19: Walk through the Banker's algorithm with an example, and explain resource-allocation graphs.**

**Polished answer:**

The **Banker's algorithm** (deadlock avoidance) keeps the system in a **safe state**, meaning there exists an order in which all processes can finish. Data: `Available`, `Max`, `Allocation`, and `Need = Max - Allocation`.

**Safety algorithm:** set `Work = Available`. Repeatedly find a process whose `Need <= Work`, "finish" it, and add its `Allocation` to `Work`. If all finish, the state is safe.

**Example:** resources A, B, C total 10, 5, 7. Available = (3, 3, 2).

| Process | Allocation | Max | Need |
|---------|-----------|-----|------|
| P0 | 0 1 0 | 7 5 3 | 7 4 3 |
| P1 | 2 0 0 | 3 2 2 | 1 2 2 |
| P2 | 3 0 2 | 9 0 2 | 6 0 0 |
| P3 | 2 1 1 | 2 2 2 | 0 1 1 |
| P4 | 0 0 2 | 4 3 3 | 4 3 1 |

Run: Work (3,3,2) → P1 fits → (5,3,2) → P3 → (7,4,3) → P4 → (7,4,5) → P0 → (7,5,5) → P2 → (10,5,7). **Safe sequence: P1, P3, P4, P0, P2.**

**Resource request:** pretend to grant it, then run the safety algorithm. If unsafe, make the process wait.

**Resource-Allocation Graph (RAG):** vertices are processes and resources, a request edge P → R, an assignment edge R → P. With single-instance resources, a **cycle means deadlock**. With multiple instances, a cycle is necessary but not sufficient.

> 🔴 **Trap:** an unsafe state does *not* mean deadlock has occurred. It only means deadlock is possible.

**TL;DR:** Banker's grants a request only if a safe completion order still exists. The graph view: a cycle means deadlock for single-instance resources only.

**Key mappings:** Safe state → exists a safe sequence · Need = Max - Allocation · RAG cycle → deadlock (single instance).

---

### **Q20: Explain file system basics: inodes, directories, hard vs soft links, and the file descriptor, open file and inode tables.**

**Polished answer:**

An **inode** stores a file's metadata: type, permissions, owner, size, timestamps, link count and pointers to data blocks, but **not the filename**. A **directory** is a special file mapping *names to inode numbers*.

**Hard link:** another directory entry pointing to the *same inode* (link count increases). Data is deleted only when the link count reaches 0 *and* no process has it open. It cannot cross file systems and cannot link directories.

**Soft (symbolic) link:** a small file containing a *path*. It can cross file systems and point to directories, and it **dangles** if the target is removed.

**Three-level kernel structure for open files:**

1. **Per-process file descriptor table:** small integers (0 = stdin, 1 = stdout, 2 = stderr) pointing to
2. the **system-wide open file table:** current offset, access mode (shared after `fork` or `dup`), pointing to
3. the **inode table** (in-memory inodes).

> 🟢 **Pro tip:** this explains why a parent and forked child share the file offset, and why you can delete an open file yet still read it until you close it.

**TL;DR:** Names live in directories, metadata and block pointers in inodes. Hard links share an inode, soft links store a path. File descriptors index a per-process table that points to system-wide open file entries.

**Key mappings:** `ln` → hard link · `ln -s` → symlink · `stat` → inode info · fd 0/1/2 → stdin/stdout/stderr.

---

### **Q21: Explain disk scheduling algorithms (FCFS, SSTF, SCAN, C-SCAN, LOOK) and how SSDs change the picture.**

**Polished answer:**

On HDDs, access time = **seek time** + **rotational latency** + transfer time, and seek dominates. Disk scheduling reorders requests to minimize head movement.

| Algorithm | Behavior | Notes |
|-----------|----------|-------|
| **FCFS** | In arrival order | Fair but lots of seeking |
| **SSTF** | Closest request next | Good throughput, **starvation** of far requests |
| **SCAN (elevator)** | Sweep one direction to the end, then reverse | Better fairness. Middle tracks are served more often |
| **C-SCAN** | Sweep one way, jump back, sweep again | More uniform wait times |
| **LOOK / C-LOOK** | Like SCAN/C-SCAN but turn around at the last request | Less wasted travel, commonly used |

**SSDs** have no moving parts, so seek-based scheduling matters little. Linux uses simple schedulers (`none`, `mq-deadline`, `kyber`, `bfq`). SSD concerns are instead write amplification, wear leveling, the **TRIM** command and aligned I/O.

**TL;DR:** For HDDs, elevator-style algorithms (SCAN/LOOK) balance throughput and fairness. For SSDs, scheduling is minimal and the focus shifts to write patterns and wear.

**Key mappings:** Seek-minimizing → SSTF/SCAN · Starvation → SSTF · Uniform wait → C-SCAN · SSD → TRIM, FTL.

---

### **Q22: How are interrupts handled? Explain the interrupt vector, ISR, and top-half vs bottom-half processing.**

**Polished answer:**

When a device raises an interrupt:

1. The CPU finishes the current instruction and saves minimal state.
2. It looks up the handler in the **interrupt descriptor table (IDT) / vector table** using the interrupt number.
3. It runs the **Interrupt Service Routine (ISR)** in kernel mode, usually with the same interrupt line masked.
4. It returns from the interrupt and resumes the interrupted code.

ISRs must be **fast** because interrupts are disabled or limited meanwhile. So Linux splits work into:

- **Top half (hard IRQ):** acknowledge the device and do the minimum, then schedule deferred work.
- **Bottom half (deferred):** the heavy work runs later with interrupts enabled, using **softirqs, tasklets, workqueues** (workqueues run in process context and may sleep).

**Related:** interrupts can be **masked** (disabled) briefly. **Interrupt latency** matters for real-time. Interrupt controllers (APIC) route interrupts across cores. High-rate devices use **polling / NAPI / interrupt coalescing** to avoid interrupt storms.

> 🔴 **Trap:** interrupt handlers cannot sleep or block, since they have no process context.

**TL;DR:** The CPU jumps through the interrupt vector to an ISR. Do the bare minimum in the top half and push the rest to a bottom half to keep latency low.

**Key mappings:** IDT → handler lookup · Top half → ack + schedule · Bottom half → softirq/tasklet/workqueue · NAPI → polling under load.

---

### **Q23: Explain copy-on-write (COW) and demand paging, and why `fork()` is cheap.**

**Polished answer:**

**Demand paging:** pages are loaded into memory only when first accessed (page fault), not at program start. This speeds up startup and saves memory because untouched pages are never loaded.

**Copy-on-write:** on `fork()`, the kernel does **not** copy the parent's memory. Parent and child page tables point to the *same physical frames*, marked **read-only** and flagged COW. When either process *writes*, a protection fault occurs, and the kernel allocates a new frame, copies that single page, updates the writer's mapping to read-write, and resumes.

**Benefits:**

- `fork()` becomes cheap (copy page tables only), and `fork()` + `exec()` avoids copying memory that is about to be discarded.
- Shared read-only pages (libraries, code) save RAM.
- Also used for zero-page mapping: newly allocated anonymous memory initially maps a shared zero page.

> 🟢 **Pro tip:** COW is why `fork()` in Redis for snapshotting (RDB) is cheap but memory use can balloon if the parent keeps writing heavily during the snapshot.

**TL;DR:** Demand paging loads pages on first touch, and COW defers copying shared pages until one side writes, making `fork()` fast and memory-efficient.

**Key mappings:** Read-only + COW bit → write fault → copy one page · Demand paging → page fault on first access.

---

### **Q24: How do atomic operations, compare-and-swap, memory barriers and lock-free programming work? What is the ABA problem?**

**Polished answer:**

**Atomic instructions** (test-and-set, compare-and-swap, fetch-and-add, load-linked/store-conditional) execute indivisibly even with other cores active, and are the basis for locks and lock-free structures.

**Compare-and-swap (CAS):** `CAS(addr, expected, new)` atomically writes `new` only if `*addr == expected`, and reports success. A lock-free increment loops: read value, compute value+1, CAS, and retry on failure.

**Spinlock via CAS:** `while (!CAS(&lock, 0, 1)) { /* spin */ }` and release by `lock = 0`.

**Memory barriers (fences):** CPUs and compilers **reorder** memory operations for speed. Barriers enforce ordering (acquire on lock, release on unlock). C11/C++ `std::atomic` memory orders (`relaxed`, `acquire`, `release`, `seq_cst`) express this. `volatile` in C/C++ does **not** give atomicity or ordering for threads (unlike Java `volatile`).

**ABA problem:** a thread reads A, another changes A to B and back to A, and the first thread's CAS succeeds although the structure changed in between (dangerous in lock-free stacks, with pointer reuse). Fixes: version tags/counters (double-width CAS), hazard pointers, epoch-based reclamation.

**Lock-free vs wait-free:** lock-free guarantees *system-wide* progress, wait-free guarantees *every* thread finishes in bounded steps.

**TL;DR:** CAS enables lock-free algorithms, barriers prevent harmful reordering, and ABA is the classic CAS pitfall, fixed with version counters or safe memory reclamation.

**Key mappings:** CAS → lock-free counters/stacks · Fence → ordering · ABA → tagged pointers/hazard pointers.

---

### **Q25: Describe the boot process of a computer, from power-on to a login prompt.**

**Polished answer:**

1. **Power on / reset:** the CPU starts at a fixed reset vector in firmware.
2. **Firmware (BIOS or UEFI)** runs the **POST** (power-on self test), initializes hardware, and finds a boot device. UEFI reads a bootloader from the EFI System Partition (and supports GPT disks and Secure Boot). BIOS reads the **MBR** (first 512-byte sector).
3. **Bootloader (GRUB, systemd-boot, Windows Boot Manager)** loads the kernel image (and an initial RAM disk, `initramfs`) into memory, passes parameters, and jumps to it.
4. **Kernel initialization:** sets up memory management, interrupts, scheduler and drivers, mounts the root file system (using the initramfs for needed drivers), and starts the first user process.
5. **Init system (`systemd`, PID 1)** starts services, mounts other file systems, sets up networking, and brings up a login manager or shell.

> 🟡 **Remember:** Secure Boot verifies a signed chain: firmware → bootloader → kernel.

**TL;DR:** Firmware does POST and finds the bootloader, which loads the kernel, which mounts the root file system and launches PID 1 (init/systemd), which starts everything else.

**Key mappings:** BIOS → MBR · UEFI → ESP + GPT · initramfs → early root FS · PID 1 → init/systemd.

---

# 🚀 PART 3: TOP 50, CONTINUATION (Q26 to Q50)

---

### **Q26: How does multiprocessor scheduling work? Explain processor affinity, load balancing and NUMA.**

**Polished answer:**

On multicore systems the scheduler must decide *which core* runs which task. Two designs exist: a **single shared run queue** (simple, but a lock bottleneck) and **per-core run queues** (scalable, used by Linux), balanced periodically.

- **Processor (CPU) affinity:** keeping a task on the same core preserves warm caches and TLB. *Soft affinity* is a preference, *hard affinity* is enforced (`taskset`, `sched_setaffinity`).
- **Load balancing:** *push migration* (a busy core pushes tasks away) and *pull migration* (an idle core steals work). It conflicts with affinity: balancing moves tasks and cools caches.
- **NUMA (Non-Uniform Memory Access):** each CPU socket has local memory, and remote memory is slower. The OS tries to allocate memory on the node where the task runs (first-touch policy) and schedule tasks near their memory. Tools: `numactl`, `numastat`.
- **SMT / hyper-threading:** two logical CPUs share one core's resources, so the scheduler prefers spreading work to separate physical cores first.

**TL;DR:** Per-core run queues scale, affinity preserves caches, load balancing evens utilization, and NUMA-awareness keeps tasks near their memory.

**Key mappings:** Affinity → cache warmth · Work stealing → idle core pulls tasks · NUMA → local vs remote memory.

---

### **Q27: How does the Linux Completely Fair Scheduler (CFS) work? What are nice values and real-time policies?**

**Polished answer:**

**CFS** aims to give each runnable task a fair share of CPU. Each task tracks **vruntime** (virtual runtime, the CPU time it has used, scaled by weight). Runnable tasks sit in a **red-black tree** ordered by vruntime, and the scheduler always picks the **leftmost (smallest vruntime)** node, in O(log n). Tasks that have used little CPU (like interactive ones that sleep a lot) naturally get picked soon.

**Nice values** range from -20 (highest priority) to +19 (lowest). Each nice level maps to a **weight**: a lower nice value means a higher weight, so vruntime grows slower and the task gets more CPU. There is no fixed time slice. The slice is derived from the target latency divided among runnable tasks (with a minimum granularity).

**Real-time policies:** `SCHED_FIFO` (runs until it blocks or yields), `SCHED_RR` (round-robin among equal priorities), and `SCHED_DEADLINE` (EDF-based). RT tasks always preempt normal (`SCHED_OTHER`) tasks. Newer Linux kernels replaced CFS with **EEVDF**, which keeps the fairness idea but adds better latency handling.

**TL;DR:** Linux picks the task with the least weighted CPU time used, kept in a red-black tree. Nice values change weights, and real-time classes override fairness.

**Key mappings:** vruntime → fairness measure · nice → weight · RB-tree → O(log n) pick.

---

### **Q28: What is `mmap`? Compare memory-mapped files with `read`/`write`, and explain anonymous and shared mappings.**

**Polished answer:**

`mmap()` maps a file (or anonymous memory) into the process's virtual address space. Accessing the memory triggers **page faults** that load file pages through the **page cache**, with no explicit `read()` calls.

**Types:**

- **File-backed, private:** writes are COW and not saved to the file.
- **File-backed, shared (`MAP_SHARED`):** writes go to the page cache and eventually to the file (`msync` forces it), and other processes mapping the same file see changes, which makes it an IPC mechanism.
- **Anonymous:** not backed by a file, used for large `malloc` and for shared memory between related processes.

**Advantages:** avoids copying between kernel and user buffers, lets the OS manage caching, convenient random access, and sharing. **Disadvantages:** page-fault overhead for small or sequential reads, error handling through signals (`SIGBUS` if the file is truncated), and less control over I/O timing.

**TL;DR:** `mmap` turns files into memory with lazy loading through page faults. It gives zero-copy access and easy sharing, but suits random access better than small sequential reads.

**Key mappings:** `MAP_SHARED` → visible to others + written back · `MAP_PRIVATE` → COW · `MAP_ANONYMOUS` → no file.

---

### **Q29: What is swapping, swap space and swappiness? How does the Linux OOM killer work?**

**Polished answer:**

**Swapping** moves memory pages (classically whole processes) to disk (swap partition or file) to free RAM, and brings them back when needed. Modern kernels do **paging-level** swapping of anonymous pages (file-backed pages are simply dropped or written back).

**`vm.swappiness`** (0 to 100, default 60) tunes how aggressively the kernel prefers swapping out anonymous memory vs reclaiming page cache.

**OOM (out-of-memory) killer:** Linux allows **overcommit**, meaning `malloc` can succeed beyond available memory because pages are only committed when touched. If memory and swap are truly exhausted, the kernel's OOM killer chooses a victim using `oom_score` (based on memory use, adjusted by `oom_score_adj`) and sends it `SIGKILL`. In containers, cgroup memory limits can trigger a per-cgroup OOM.

> 🔴 **Trap:** "malloc returned non-NULL, so memory is guaranteed" is false under overcommit.

**TL;DR:** Swap extends RAM at a large performance cost. When memory runs out entirely, Linux's OOM killer kills the highest-scoring process.

**Key mappings:** `swappiness` → swap vs cache preference · `oom_score_adj` → protect or sacrifice a process · Overcommit → lazy commit.

---

### **Q30: Describe a process's memory layout (text, data, BSS, heap, stack). Compare stack and heap, and explain stack overflow and memory leaks.**

**Polished answer:**

From low to high addresses: **Text** (code, read-only) → **Data** (initialized globals) → **BSS** (uninitialized globals, zero-filled) → **Heap** (grows upward) → *(memory-mapped regions, shared libraries)* → **Stack** (grows downward), with the kernel mapped at the top.

| | **Stack** | **Heap** |
|--|-----------|----------|
| Allocation | Automatic (function calls) | Manual (`malloc/free`, `new/delete`) or GC |
| Speed | Very fast (move the stack pointer) | Slower (allocator work) |
| Lifetime | Until the function returns | Until freed |
| Size | Small and fixed (about 8 MB default per thread) | Large, limited by memory |
| Problems | **Stack overflow** (deep recursion, big locals) | **Leaks, fragmentation, dangling pointers** |

**Stack overflow:** exceeding the stack limit hits a guard page and raises `SIGSEGV`. **Memory leak:** allocated memory that is never freed and no longer referenced. **Related bugs:** use-after-free, double free, buffer overflow. Detect with Valgrind, AddressSanitizer.

**TL;DR:** Code, data and BSS are static. The heap grows up and holds dynamic data, while the stack grows down with call frames. Stack is fast and small, heap is flexible but needs management.

**Key mappings:** BSS → zero-initialized globals · Guard page → stack overflow detection · ASan/Valgrind → memory bug tools.

---

### **Q31: Explain the memory hierarchy, cache write policies and cache coherence (MESI). How does the OS interact with caches?**

**Polished answer:**

**Hierarchy:** registers → L1 → L2 → L3 → RAM → SSD → HDD: each level is bigger, slower and cheaper. It works because of **locality** (temporal and spatial). Data moves in **cache lines** (typically 64 bytes).

**Write policies:** **write-through** (write to cache and memory together: simple, slower) and **write-back** (write to cache, mark dirty, write on eviction: faster). *Write-allocate* vs *no-write-allocate* decides whether write misses load the line.

**Cache coherence:** with per-core caches, the same line may be cached in several cores. Protocols such as **MESI** (Modified, Exclusive, Shared, Invalid) track line states with bus snooping or directories so cores see a consistent view.

**OS interaction:** the OS flushes TLB (not data caches) on address-space switches, uses **page coloring** and NUMA awareness, schedules for cache affinity, handles DMA coherence (cache flushes or coherent DMA), and keeps a **page cache** in RAM for disk data, which is a software cache on top of the hardware hierarchy.

**TL;DR:** Caches exploit locality. Coherence protocols keep multicore caches consistent. The OS adds a software cache (page cache) and tries to keep tasks near their cached data.

**Key mappings:** Cache line 64 B · MESI → coherence states · Page cache → OS disk cache.

---

### **Q32: What is journaling in file systems? Explain crash consistency, ext4 journaling modes and copy-on-write file systems.**

**Polished answer:**

A file operation (e.g. create a file) updates several structures (bitmap, inode, directory). A crash in the middle leaves the file system **inconsistent**. The old fix was `fsck`, a slow full scan.

**Journaling (write-ahead logging):** first write the intended changes to a **journal**, then **commit**, then apply them in place (**checkpoint**). After a crash, replay committed transactions and discard incomplete ones, so recovery takes seconds.

**ext4 modes:**

- **`journal`:** both data and metadata are journaled (safest, slowest).
- **`ordered` (default):** only metadata is journaled, but data blocks are written *before* the metadata commit.
- **`writeback`:** only metadata is journaled and data ordering is not enforced (fastest, least safe).

**Alternatives:** **log-structured FS (LFS)** treats the whole disk as a log, and **copy-on-write file systems** (Btrfs, ZFS, APFS) never overwrite live blocks: they write new blocks and atomically switch a root pointer, giving consistency, cheap snapshots and checksums. **Soft updates** order writes to keep consistency (BSD).

**TL;DR:** Journaling logs changes before applying them so crash recovery is a quick replay. CoW file systems avoid in-place overwrites entirely.

**Key mappings:** WAL → journal · `ordered` → ext4 default · ZFS/Btrfs → CoW + checksums.

---

### **Q33: Compare file allocation methods (contiguous, linked, FAT, indexed/inode) and free-space management techniques.**

**Polished answer:**

| Method | Idea | Pros | Cons |
|--------|------|------|------|
| **Contiguous** | A file occupies consecutive blocks | Fast sequential and random access, simple | External fragmentation, hard to grow |
| **Linked** | Each block points to the next | No external fragmentation, easy growth | Slow random access, pointer overhead, fragile |
| **FAT** | The linked pointers moved into one table in memory | Faster random access than plain linked | The table grows with the disk. Simple, limited reliability |
| **Indexed (Unix inode)** | An index block lists block addresses | Good random access, no external fragmentation | Index overhead. Large files need multi-level indirection |

**Unix inode layout:** about 12 **direct** pointers, then single, double and triple **indirect** blocks, so small files stay fast and huge files are supported. Modern file systems (ext4, XFS, NTFS) use **extents** (start block + length) to describe contiguous runs compactly.

**Free-space management:** **bitmap** (1 bit per block, fast to find contiguous runs), **linked free list**, **grouping/counting**, and **B-tree-based** free space (XFS, Btrfs).

**TL;DR:** Inodes with indirect blocks (or extents) are the standard answer. Bitmaps track free blocks.

**Key mappings:** Direct/indirect pointers → inode · Extents → modern FS · Bitmap → free-space tracking.

---

### **Q34: Explain RAID levels and their trade-offs.**

**Polished answer:**

**RAID** combines multiple disks for performance and/or redundancy.

| Level | Technique | Capacity | Fault tolerance | Notes |
|-------|-----------|----------|-----------------|-------|
| **RAID 0** | Striping | 100% | None | Max speed, any disk loss kills data |
| **RAID 1** | Mirroring | 50% | 1 disk (per mirror) | Simple, fast reads |
| **RAID 5** | Striping + distributed single parity | (N-1)/N | 1 disk | Good balance. Write penalty and slow rebuilds |
| **RAID 6** | Striping + double parity | (N-2)/N | 2 disks | Safer for big arrays |
| **RAID 10** | Mirror of stripes | 50% | 1+ per mirror | Fast and resilient, costlier |

> 🔴 **Trap:** RAID is **not a backup**. It does not protect against deletion, corruption or ransomware. Also note the **RAID 5 write hole** and long rebuild windows on large disks.

**TL;DR:** RAID 0 is speed, RAID 1 is mirroring, RAID 5/6 give parity-based space-efficient redundancy, and RAID 10 combines speed with redundancy.

**Key mappings:** Parity → rebuild data via XOR · Striping → performance · Mirroring → redundancy.

---

### **Q35: Explain I/O handling methods: polling, interrupt-driven I/O, DMA, and blocking vs non-blocking vs asynchronous I/O.**

**Polished answer:**

**How the CPU talks to devices:**

- **Polling (programmed I/O):** the CPU repeatedly checks a status register. This is simple and low-latency for very fast devices, but it wastes CPU time.
- **Interrupt-driven I/O:** the device interrupts the CPU on completion, so the CPU does other work meanwhile. There is overhead per interrupt.
- **DMA (Direct Memory Access):** a DMA controller moves blocks between device and memory without CPU involvement, interrupting only when done. It is essential for disks and NICs.

**Application-level I/O models:**

- **Blocking:** the call sleeps until data is ready.
- **Non-blocking:** returns immediately (e.g. `EAGAIN`), the app retries or polls.
- **I/O multiplexing:** `select/poll/epoll` wait on many descriptors (see Q36).
- **Asynchronous I/O:** the kernel performs the operation and notifies on completion (Linux `io_uring`, Windows IOCP).

**Supporting techniques:** **buffering** (smooth speed mismatches), **caching**, **spooling** (printer queues).

> 🔴 **Trap:** non-blocking is *not* the same as asynchronous. In non-blocking mode you still have to ask "is it ready?", while in async mode the kernel completes the work for you.

**TL;DR:** DMA plus interrupts offloads the CPU. Applications choose between blocking, non-blocking, multiplexed and truly async I/O.

**Key mappings:** DMA → bulk transfer without CPU · EAGAIN → non-blocking not ready · io_uring/IOCP → true async.

---

### **Q36: Compare `select`, `poll`, `epoll` and `io_uring`. What is the reactor pattern?**

**Polished answer:**

These let one thread monitor many file descriptors, the basis of high-concurrency servers (nginx, Redis, Node.js).

| API | Mechanism | Scalability |
|-----|-----------|-------------|
| **select** | Bitmask of fds, limited to `FD_SETSIZE` (1024). Kernel and user copy and scan the full set each call | O(n) per call |
| **poll** | Array of fds, no hard limit | Still O(n) per call |
| **epoll (Linux)** | Register fds once (`epoll_ctl`), `epoll_wait` returns only **ready** fds. Level- or edge-triggered | O(ready events), scales to 100k+ connections |
| **kqueue (BSD/macOS)** | Similar to epoll | Scales |
| **io_uring** | Shared submission/completion rings with the kernel, batched async I/O, few or no syscalls | Highest throughput, supports files too |

**Level-triggered vs edge-triggered:** level reports "still ready" every time, while edge reports only on *state change* (you must drain the fd until `EAGAIN`).

**Reactor pattern:** an event loop waits for readiness events and dispatches handlers (non-blocking). The **proactor** pattern waits for *completion* of async operations (IOCP, io_uring).

**TL;DR:** `select/poll` scan everything, `epoll` returns only ready descriptors, and `io_uring` goes further with true batched async I/O. Event loops (reactors) scale servers without a thread per connection.

**Key mappings:** C10K → epoll/kqueue · Edge-triggered → read until `EAGAIN` · Reactor vs proactor → readiness vs completion.

---

### **Q37: Explain the page cache, buffered vs direct I/O, `fsync`, and zero-copy techniques like `sendfile`.**

**Polished answer:**

**Page cache:** the kernel caches file data in RAM. Reads hit the cache if possible, and writes go to the cache first (dirty pages) and are flushed later by background writeback threads (**write-back caching**). It greatly boosts performance but means "write succeeded" does not equal "data is on disk".

**Buffered I/O (default)** uses the page cache. **Direct I/O (`O_DIRECT`)** bypasses it (used by databases that manage their own cache).

**Durability:** `fsync(fd)` forces a file's data and metadata to stable storage, `fdatasync` skips non-essential metadata. Databases call these on commit. Also fsync the *directory* after creating or renaming a file when durability matters.

**Zero-copy:** a naive file-to-socket send copies disk to kernel buffer, then to a user buffer, then to a socket buffer (4 copies and 2 syscalls). **`sendfile()`** (and `splice`) moves data kernel-side between file and socket, skipping the user-space copies. Kafka and nginx use this.

**TL;DR:** The page cache makes I/O fast and `fsync` makes it durable. Zero-copy cuts needless copies between kernel and user buffers.

**Key mappings:** Dirty page → pending write-back · `O_DIRECT` → bypass cache · `sendfile` → zero-copy.

---

### **Q38: Compare virtual machines and containers. What are Linux namespaces and cgroups?**

**Polished answer:**

| | **Virtual Machine** | **Container** |
|--|---------------------|---------------|
| Isolation | Full guest OS on virtual hardware via a **hypervisor** | Processes sharing the **host kernel**, isolated by kernel features |
| Startup | Seconds to minutes | Milliseconds to seconds |
| Overhead | Higher (each has its own kernel) | Low |
| Security isolation | Stronger | Weaker (shared kernel) |
| Image size | GBs | MBs |

**Hypervisors:** Type 1 (bare metal: Xen, ESXi, KVM) and Type 2 (hosted: VirtualBox, VMware Workstation).

**Linux container building blocks:**

- **Namespaces** limit what a process can *see*: PID, network, mount, UTS (hostname), IPC, user, cgroup.
- **cgroups** limit what a process can *use*: CPU, memory, I/O, PIDs.
- **Union / overlay file systems** provide layered images. Docker adds image packaging and tooling on top.

**TL;DR:** VMs virtualize hardware and run their own kernel. Containers are isolated processes on a shared kernel using namespaces (visibility) and cgroups (resource limits).

**Key mappings:** Namespace → isolation of view · cgroup → resource limits · KVM → Linux hypervisor.

---

### **Q39: Explain OS protection and security: access control, privilege rings, ASLR, NX, stack canaries and buffer overflows.**

**Polished answer:**

**Access control:** Unix permission bits (`rwx` for user, group, other), **ACLs**, and **capabilities** (splitting root's power into fine-grained privileges). `setuid` programs run with the owner's privileges, so they are high-risk.

**Principle of least privilege:** give each process only the permissions it needs.

**Memory protection mechanisms:**

- **Rings / mode bit:** user vs kernel separation.
- **NX/DEP (No-eXecute):** data pages are not executable, which blocks classic shellcode on the stack.
- **ASLR:** randomizes stack, heap and library addresses so attackers cannot predict targets.
- **Stack canaries:** a guard value before the return address detects stack smashing.
- **RELRO, PIE, CFI** harden binaries further.

**Buffer overflow:** writing beyond a buffer overwrites adjacent data, including the saved return address, which can hijack control flow. Defenses combine the above, and the proper fix is memory-safe code and bounds checking. Attackers counter NX with **return-oriented programming (ROP)**.

**TL;DR:** The OS enforces permissions, separates privilege levels and hardens memory with NX, ASLR and canaries to make exploitation harder.

**Key mappings:** NX → no code execution in data · ASLR → randomized layout · Canary → detects stack smash.

---

### **Q40: How do Unix signals work? What are the common signals and what is async-signal safety?**

**Polished answer:**

A **signal** is an asynchronous notification sent to a process. A process may **terminate, ignore, catch (handler)** or let the default action apply. `SIGKILL` and `SIGSTOP` cannot be caught or ignored.

| Signal | Meaning |
|--------|---------|
| `SIGINT` | Ctrl+C interrupt |
| `SIGTERM` | Polite termination request (default for `kill`) |
| `SIGKILL` | Forced kill (uncatchable) |
| `SIGSEGV` | Invalid memory access |
| `SIGCHLD` | A child process changed state |
| `SIGHUP` | Terminal hangup, often "reload config" |
| `SIGPIPE` | Write to a pipe with no reader |
| `SIGUSR1/2` | User-defined |

**Async-signal safety:** a handler can interrupt the program at *any* instruction, even inside `malloc` or `printf`. If the handler calls a non-reentrant function (like `printf` or `malloc`), it can deadlock or corrupt state. Handlers should do the minimum (set a `volatile sig_atomic_t` flag or call `write`) and do the real work in the main loop. Use `sigaction` instead of the legacy `signal`, and `sigprocmask` to block signals during critical sections.

**TL;DR:** Signals are lightweight async events. Keep handlers tiny and use only async-signal-safe calls.

**Key mappings:** `kill -9` → SIGKILL · `kill` → SIGTERM · `sigaction` → install handler.

---

### **Q41: Explain condition variables and monitors in detail. Why do spurious wakeups happen and why use `while` instead of `if`?**

**Polished answer:**

A **condition variable** is a queue where threads wait until some *condition on shared state* becomes true. Operations: `wait(cv, mutex)` atomically releases the mutex and sleeps, then re-acquires the mutex on wake. `signal/notify_one` wakes one waiter and `broadcast/notify_all` wakes all.

**Canonical pattern:**

```c
pthread_mutex_lock(&m);
while (!condition)              // always loop, never "if"
    pthread_cond_wait(&cv, &m);
/* use shared state */
pthread_mutex_unlock(&m);
```

**Why `while`:**

1. **Spurious wakeups:** implementations may wake a waiter without a signal.
2. **Stolen wakeups:** another thread may consume the resource between the signal and your re-acquiring the mutex (Mesa semantics).
3. Multiple conditions may share one variable.

**Mesa vs Hoare monitors:** Mesa (used by pthreads and Java) means the signaler continues and the waiter only becomes *ready*, so the condition must be re-checked. Hoare means control passes to the waiter immediately.

**Monitor:** an object where only one thread is active at a time (an implicit mutex) plus condition variables. Java: `synchronized`, `wait()`, `notify()`.

**TL;DR:** Wait on a condition variable while holding its mutex, and always re-check the condition in a `while` loop because wakeups may be spurious or stolen.

**Key mappings:** `wait` → unlock + sleep + relock · Mesa semantics → recheck · `notify_all` → safer but costlier.

---

### **Q42: What is a memory consistency model? Explain instruction reordering, false sharing and the role of `volatile` vs atomics.**

**Polished answer:**

Compilers and CPUs **reorder** instructions and buffer writes for performance. A **memory model** defines which reorderings are visible to other threads. x86 is relatively strong (TSO: stores can be delayed past later loads), while ARM/POWER are weaker and need explicit barriers. Without synchronization, thread B may see writes from thread A in a different order or not at all (the classic broken *double-checked locking*).

**Happens-before:** locks, atomics with acquire/release semantics and thread start/join create ordering guarantees. Correct programs rely on these, not on timing.

**False sharing:** two threads write *different variables* that sit on the same **cache line** (64 B). The coherence protocol bounces the line between cores, killing performance even though there is no logical sharing. Fix: pad or align per-thread data to cache-line boundaries (`alignas(64)`).

**`volatile`:** in C/C++ it only prevents the compiler from optimizing away accesses (useful for memory-mapped I/O). It gives *no* atomicity and no inter-thread ordering, so use `std::atomic`. In Java, `volatile` *does* give visibility and ordering (but not compound atomicity like `i++`).

**TL;DR:** Reordering means you need proper synchronization or atomics, not luck. False sharing is a hidden performance killer. `volatile` is not a threading tool in C/C++.

**Key mappings:** Acquire/release → ordering · Cache line padding → fix false sharing · `std::atomic` → thread-safe access.

---

### **Q43: What is a Real-Time Operating System (RTOS)? Compare hard and soft real-time, and explain Rate Monotonic and EDF scheduling.**

**Polished answer:**

An **RTOS** guarantees that tasks meet **deadlines** with predictable latency. **Hard real-time:** missing a deadline is a failure (airbags, pacemakers, flight control). **Soft real-time:** occasional misses degrade quality only (video streaming, audio).

**Key properties:** bounded interrupt latency and dispatch latency, priority-based preemptive scheduling, priority inheritance, minimal jitter, and no unbounded blocking (avoid page faults and unbounded allocations in critical paths).

**Scheduling:**

- **Rate Monotonic (RMS):** static priorities, with a shorter period meaning a higher priority. The schedulability test is CPU utilization <= n x (2^(1/n) - 1), about 69% for large n.
- **Earliest Deadline First (EDF):** dynamic priority, where the nearest deadline runs first. It is optimal on a single CPU (up to 100% utilization) but harder to predict under overload.

**Examples:** FreeRTOS, VxWorks, QNX, Zephyr, and Linux with the `PREEMPT_RT` patch set.

**TL;DR:** An RTOS prioritizes *predictability* over throughput. RMS uses fixed priorities by period, EDF uses nearest deadlines.

**Key mappings:** Hard RT → deadline miss is failure · RMS → static · EDF → dynamic.

---

### **Q44: Describe page-fault handling in detail, the types of faults, and what causes a segmentation fault.**

**Polished answer:**

**Step by step:** the CPU raises a fault, saving the faulting address (CR2 on x86) → the kernel looks up the address in the process's **VMAs** (virtual memory areas) → checks permissions → depending on the type, resolves it → updates the page table → returns and re-executes the instruction.

**Fault types:**

| Type | Cause | Outcome |
|------|-------|---------|
| **Minor (soft)** | Page is in memory but not mapped yet (first touch of anonymous memory, shared page not yet mapped) | Fast fix, no disk I/O |
| **Major (hard)** | Page must be read from disk (swap or file) | Slow (milliseconds) |
| **COW fault** | Write to a shared COW page | Copy the page, retry |
| **Invalid** | Address not in any VMA, or a permission violation | **SIGSEGV** to the process |

**Common causes of `SIGSEGV`:** null or dangling pointer dereference, writing to read-only memory (string literals, code), stack overflow, accessing unmapped memory, or executing data (NX violation). `SIGBUS` indicates bad alignment or access past the end of a mapped file.

**TL;DR:** Valid faults are resolved transparently (minor, major, COW), while invalid accesses turn into `SIGSEGV`.

**Key mappings:** CR2 → faulting address · VMA → valid region · `perf stat` / `ps -o min_flt,maj_flt` → fault counts.

---

### **Q45: How does x86-64 virtual memory work in practice? Cover 4-level paging, canonical addresses, huge pages and the kernel/user split.**

**Polished answer:**

**x86-64 uses 48-bit virtual addresses** (sign-extended to 64 bits, so *canonical* addresses). Translation walks four levels: **PML4 → PDPT → PD → PT**, each indexed by 9 bits, then a 12-bit offset for 4 KB pages. The root is held in **CR3**. A 5-level mode extends to 57 bits.

**Address space split (Linux):** the lower half is user space and the upper half is kernel space, mapped into every process so syscalls need no page-table switch (modified by **KPTI** after Meltdown, which separates kernel mappings and adds overhead).

**Huge pages:** 2 MB (skip the PT level) or 1 GB (skip PD) mappings reduce page-table memory and TLB misses. Linux offers **HugeTLB** (explicit reservation) and **Transparent Huge Pages (THP)** (automatic, but can cause latency spikes through compaction, so some databases advise disabling it).

**PTE bits:** Present, R/W, U/S, Accessed, Dirty, NX. **PCID/ASID** tags avoid full TLB flushes on context switches.

**TL;DR:** 4 levels x 9 bits + 12-bit offset covers 48-bit addresses. Huge pages shrink TLB pressure and PCIDs reduce flush costs.

**Key mappings:** CR3 → page table root · THP → automatic huge pages · NX bit → non-executable pages.

---

### **Q46: How is synchronization done inside the kernel? Explain kernel spinlocks, disabling interrupts, kernel preemption and RCU.**

**Polished answer:**

Kernel code runs concurrently on many CPUs and can be interrupted, so shared kernel data needs protection.

- **Spinlocks:** busy-wait locks for short critical sections. Code holding one **must not sleep**. Used with interrupt-disabling variants (`spin_lock_irqsave`) when an interrupt handler may take the same lock, which prevents self-deadlock.
- **Mutexes / semaphores:** sleeping locks for longer sections in process context only.
- **Disabling interrupts / preemption:** protects per-CPU data (`preempt_disable`).
- **Atomic operations** and **per-CPU variables** avoid locking entirely.
- **RCU (Read-Copy-Update):** readers run lock-free and never block. Writers make a *copy*, update it, atomically swap the pointer, and wait for a **grace period** (all pre-existing readers finished) before freeing the old version. Ideal for read-mostly data (routing tables, dentries).
- **Seqlocks:** readers retry if a writer interfered, good for small frequently-read data (time).

**TL;DR:** Use spinlocks for tiny non-sleeping sections, mutexes where sleeping is allowed, and RCU or per-CPU data for scalable read-mostly structures.

**Key mappings:** Spinlock → no sleep · RCU → lock-free readers · Grace period → safe to free.

---

### **Q47: How does Linux represent and manage processes? Explain `task_struct`, PIDs, process groups, sessions and daemons.**

**Polished answer:**

Every process and thread is a **`task_struct`** containing state, PID/TGID, scheduling info, memory descriptor (`mm_struct`), file table, signal info, credentials and parent/child links. A "process" is a *thread group* sharing a **TGID**, which is what `getpid()` returns. The per-thread ID is the TID.

**Hierarchy:** all processes descend from **PID 1** (`init` / `systemd`). Processes belong to **process groups** (a job such as a pipeline) and **sessions** (tied to a controlling terminal). The terminal sends `SIGHUP` to its session on close, and Ctrl+C sends `SIGINT` to the *foreground* process group.

**Daemons:** background services with no controlling terminal. Classic creation: `fork`, parent exits, `setsid()` to start a new session, fork again (so it cannot reacquire a terminal), `chdir("/")`, reset `umask`, close or redirect standard fds. Modern systems let `systemd` manage services instead.

**Useful tools:** `ps`, `top`, `pstree`, `/proc/<pid>/` (status, maps, fd, limits).

**TL;DR:** Linux tracks everything as `task_struct` entries. Process groups and sessions manage job control, and daemons detach from terminals (or run under systemd).

**Key mappings:** PID 1 → root of the tree · `setsid` → new session · `/proc/<pid>` → runtime introspection.

---

### **Q48: What is the Virtual File System (VFS) layer? Explain the superblock, inode, dentry and file objects, plus mounting.**

**Polished answer:**

The **VFS** is a kernel abstraction giving applications one uniform API (`open`, `read`, `write`, `stat`) regardless of the underlying file system (ext4, XFS, NFS, tmpfs, procfs). Each concrete FS implements a set of function-pointer tables (operations).

**Core objects:**

- **Superblock:** describes a mounted file system (type, size, state).
- **Inode:** a file's metadata and operations.
- **Dentry (directory entry):** a cached name → inode mapping used for **path resolution**. The **dentry cache** speeds lookups hugely.
- **File:** an open file instance (offset, flags), created by `open()`.

**Mounting:** `mount` attaches a file system to a directory (the mount point) in the single directory tree. Unix has one tree, unlike Windows drive letters. **Pseudo file systems:** `/proc` (process and kernel info), `/sys` (device and kernel objects), `/dev` (devices), `tmpfs`.

**Path lookup:** resolve `/a/b/c` component by component through dentries and permission checks, crossing mount points and following symlinks.

**TL;DR:** VFS is the plug-in layer that makes every storage type look like files and directories to applications.

**Key mappings:** Dentry cache → fast path lookup · `/proc` → kernel state as files · Mount → graft FS into tree.

---

### **Q49: Which Linux commands do you use to diagnose CPU, memory, disk and network problems?**

**Polished answer:**

A practical triage flow (the "USE method": Utilization, Saturation, Errors):

| Area | Commands | What to look for |
|------|----------|------------------|
| **Overall** | `top`, `htop`, `uptime` | Load average vs core count, top consumers |
| **CPU** | `mpstat -P ALL`, `pidstat`, `perf top` | High `us/sy`, `wa` (I/O wait), `st` (steal in VMs) |
| **Memory** | `free -h`, `vmstat 1`, `/proc/meminfo`, `smem` | Available memory, swap in/out (`si/so`), page cache |
| **Disk** | `iostat -x 1`, `iotop`, `df -h`, `du` | `%util`, `await`, queue size, full disks |
| **Network** | `ss -tulpn`, `ip a`, `sar -n DEV`, `tcpdump`, `netstat` | Open ports, connection states, drops and errors |
| **Per process** | `ps aux`, `lsof -p`, `/proc/<pid>/`, `strace -p` | Open files, threads, syscalls |
| **Logs** | `dmesg`, `journalctl` | OOM kills, hardware errors |

> 🟡 **Remember:** load average counts *runnable and uninterruptible* tasks, so high load with low CPU often means I/O or lock waits.

**TL;DR:** Start with `top`/`vmstat`/`iostat`, find the saturated resource, then drill into the process with `strace`, `lsof` and `perf`.

**Key mappings:** `wa` high → disk bottleneck · `si/so` > 0 → swapping · `st` high → noisy VM neighbors.

---

### **Q50: Compare Windows, Linux and macOS internals (kernel, process model, file system, executable format).**

**Polished answer:**

| Aspect | **Linux** | **Windows (NT)** | **macOS (XNU)** |
|--------|-----------|------------------|-----------------|
| Kernel | Monolithic (modular) | Hybrid NT kernel | Hybrid (Mach microkernel + BSD) |
| Process creation | `fork` + `exec` (or `posix_spawn`) | `CreateProcess` (one call, no fork) | `fork/exec`, `posix_spawn` |
| Executable format | ELF | PE (`.exe`, `.dll`) | Mach-O |
| Native file systems | ext4, XFS, Btrfs | NTFS, ReFS | APFS |
| Dynamic libraries | `.so` | `.dll` | `.dylib` |
| Configuration | Text files in `/etc` | **Registry** | plist files |
| Everything is a... | File (mostly) | Object (handles) | File + Mach ports |
| IPC | Pipes, sockets, shm, signals | Named pipes, COM, messages, events | Mach ports, XPC |
| Services | `systemd` daemons | Services (SCM) | `launchd` |

**Other differences:** Windows uses **handles** to kernel objects, path separator `\`, case-insensitive by default, and the Win32 API vs POSIX syscalls. Windows lacks `fork()`, which makes process creation heavier and is one reason WSL exists.

**TL;DR:** Linux is a modular monolithic POSIX kernel, Windows NT is a hybrid object-based kernel with `CreateProcess` and the registry, and macOS is a Mach+BSD hybrid with launchd and APFS.

**Key mappings:** ELF / PE / Mach-O · `fork` vs `CreateProcess` · systemd / SCM / launchd.

---

# 🎯 PART 4: TOP 100, CONTINUATION (Q51 to Q100)

---

### **Q51: How is a semaphore implemented? Compare busy-waiting and blocking implementations, and binary vs counting semaphores.**

**Polished answer:**

A semaphore is an integer `S` with atomic `wait(P)` and `signal(V)`. A **busy-waiting** version spins while `S <= 0`, wasting CPU. The **blocking** version keeps a waiting queue: `wait` decrements `S`, and if `S < 0` the caller is added to the queue and put to sleep. `signal` increments `S`, and if `S <= 0` it wakes one waiter. The semaphore operations themselves must be atomic (a short spinlock or disabled interrupts inside the kernel, or atomic instructions).

A **binary** semaphore (0/1) behaves like a lock without ownership. A **counting** semaphore models N identical resources (connection pool, bounded buffer slots). A negative value, in this implementation style, equals the number of waiting processes.

**TL;DR:** Real semaphores block waiters in a queue instead of spinning, and `wait/signal` are atomic.

**Key mappings:** `sem_wait/sem_post` (POSIX) · Counting → resource pool · Binary → lock-like signaling.

---

### **Q52: Explain software-based mutual exclusion: Peterson's algorithm, Dekker's algorithm and the Bakery algorithm.**

**Polished answer:**

**Peterson's algorithm** solves mutual exclusion for two threads using two shared variables: `flag[2]` (interest) and `turn`. A thread sets `flag[i] = true`, gives priority away with `turn = j`, then waits while `flag[j] && turn == j`. It guarantees mutual exclusion, progress and bounded waiting. **Dekker's algorithm** was the first correct 2-thread solution. **Lamport's Bakery algorithm** generalizes to N threads using "ticket numbers" like a bakery queue.

> 🔴 **Trap:** these break on modern CPUs unless memory barriers or sequentially consistent atomics are used, since the hardware reorders memory operations. In practice, use hardware atomics or OS locks.

**TL;DR:** Peterson, Dekker and Bakery show mutual exclusion is possible with only loads and stores, but real systems use atomics plus fences.

**Key mappings:** `flag + turn` → Peterson · Ticket numbers → Bakery · Reordering → needs fences.

---

### **Q53: Distinguish deadlock, livelock and starvation, and explain how you would detect each in a running system.**

**Polished answer:**

- **Deadlock:** threads are blocked forever in a cycle. CPU use is low and thread dumps show threads waiting on locks held by each other. *Detect:* thread dumps (`jstack`, `gdb thread apply all bt`), lock-order analysis tools (ThreadSanitizer, lockdep in the Linux kernel).
- **Livelock:** threads are *active* but keep reacting to each other without progress (two people in a corridor both stepping aside). CPU is high with no useful output. *Fix:* randomized back-off, a tie-breaker.
- **Starvation:** one thread is perpetually denied a resource while others proceed (unfair locks, priority scheduling). *Fix:* aging, fair locks, queueing.

**TL;DR:** Deadlock means nobody moves, livelock means everybody moves but nothing progresses, and starvation means somebody never gets a turn.

**Key mappings:** Deadlock → lock cycle · Livelock → back-off randomization · Starvation → aging.

---

### **Q54: Discuss lock granularity, contention, lock convoys, reader-writer locks and when lock-free structures help.**

**Polished answer:**

**Coarse-grained** locking (one big lock) is simple and safe but limits parallelism. **Fine-grained** locking (per bucket, per node) scales better but is more complex and deadlock-prone. **Lock contention** is the real cost: threads queue or context-switch on a hot lock.

A **lock convoy** forms when threads repeatedly queue behind a lock, causing constant context switches that reduce throughput. **Reader-writer locks** help read-heavy loads, but writer starvation and extra overhead can erase gains for short critical sections.

**Alternatives:** sharding/striping (e.g. `ConcurrentHashMap`), thread-local data, copy-on-write, RCU, and lock-free queues. They are useful where contention is the bottleneck but are harder to get right (ABA, memory reclamation).

> 🟢 **Pro tip:** measure first. Profile lock wait time before redesigning.

**TL;DR:** Reduce lock hold time and shared data first, then shard locks, and only then consider lock-free designs.

**Key mappings:** Sharding → reduce contention · RW lock → read-mostly · Lock-free → CAS-based.

---

### **Q55: Explain the Sleeping Barber and Cigarette Smokers problems and what they teach.**

**Polished answer:**

**Sleeping Barber:** one barber, a waiting room with N chairs. The barber sleeps if there are no customers, and customers leave if the room is full. Solution: semaphores `customers = 0`, `barber = 0`, a mutex protecting the waiting count. It teaches **coordinating producer-consumer-like roles with bounded queues and wake-up signaling**, and avoiding lost wakeups.

**Cigarette Smokers:** three smokers each have one of {tobacco, paper, matches}, and an agent places two random ingredients on the table. The missing-ingredient smoker must proceed. It teaches the difficulty of expressing **complex conditions with only semaphores** and the use of "pusher" helper threads.

**TL;DR:** These puzzles train you to reason about signaling, lost wakeups and the limits of simple semaphore patterns.

**Key mappings:** Barber → bounded queue + signaling · Smokers → multi-condition synchronization.

---

### **Q56: What are thread safety, reentrancy and thread-local storage? How do they differ?**

**Polished answer:**

**Thread-safe:** a function or object behaves correctly when called from multiple threads concurrently (typically using locks or immutability). **Reentrant:** a function can be safely re-entered while a previous invocation is still in progress (for instance from a signal handler or recursion). It uses no static or global state and no non-reentrant callees. Reentrant implies thread-safe (for independent data), but thread-safe does *not* imply reentrant (a lock-using function called from a signal handler may deadlock).

**Thread-local storage (TLS):** each thread has its own copy of a variable (`thread_local`, `__thread`, `pthread_key_create`). It is useful for `errno`, per-thread buffers and contexts, and avoids locks.

**Immutability** is the simplest route to thread safety.

**TL;DR:** Reentrant means no hidden shared state. Thread-safe means correct under concurrency. TLS gives per-thread copies.

**Key mappings:** `strtok` (not safe) vs `strtok_r` (reentrant) · `errno` → thread-local.

---

### **Q57: Why use thread pools? How should you size one, and what is work stealing?**

**Polished answer:**

Creating a thread per task is expensive (stack allocation, scheduling) and risks resource exhaustion. A **thread pool** keeps a fixed set of workers consuming tasks from a queue, bounding concurrency and reusing threads.

**Sizing heuristics:** CPU-bound tasks use about the number of cores (N or N+1). I/O-bound tasks use roughly N x (1 + wait time / compute time), or use async I/O instead. Always use a **bounded queue** and a rejection policy to apply back-pressure.

**Work stealing:** each worker has its own deque, and idle workers steal tasks from other workers' deques, which improves load balance with little contention (Java `ForkJoinPool`, Go scheduler, Tokio).

> 🔴 **Trap:** running blocking calls in a small pool of CPU workers can stall everything. Separate pools for blocking work.

**TL;DR:** Pools bound concurrency and reuse threads. Size by workload type, bound the queue, and use work stealing for balance.

**Key mappings:** CPU-bound → ~cores · Bounded queue → back-pressure · Work stealing → per-worker deques.

---

### **Q58: What is a fork bomb? How do you handle `SIGCHLD`, avoid zombies and limit processes (`ulimit`, cgroups)?**

**Polished answer:**

A **fork bomb** recursively forks until the process table or memory is exhausted (a classic denial of service). Defenses: per-user process limits (`ulimit -u`, `/etc/security/limits.conf`, `RLIMIT_NPROC`) and cgroup `pids.max`.

**Avoiding zombies:** call `wait/waitpid` in a `SIGCHLD` handler (looping with `WNOHANG`), or set `SIGCHLD` to `SIG_IGN` (or use `SA_NOCLDWAIT`) so the kernel auto-reaps children. **Double-fork** makes a grandchild adopted by init so the original parent need not wait.

**Other limits:** `ulimit -n` (open files), `-s` (stack size), `-v` (address space), `-c` (core dump size).

**TL;DR:** Reap children via `SIGCHLD`, and cap processes with rlimits and cgroups to survive runaway forking.

**Key mappings:** `WNOHANG` → non-blocking reap · `pids.max` → cgroup limit · `ulimit -u` → per-user cap.

---

### **Q59: Compare `fork`, `vfork`, `clone` and `posix_spawn`. When would you use each?**

**Polished answer:**

- **`fork()`:** duplicates the process (COW). It is a general-purpose, portable POSIX call, but with large address spaces and multithreading it carries overhead (page-table copy) and safety concerns (only the calling thread is duplicated, so locks held by other threads stay locked in the child).
- **`vfork()`:** the child *shares* the parent's address space and the parent is suspended until the child calls `exec` or `_exit`. It is faster, but the child must do nothing else, otherwise memory is corrupted.
- **`clone()`:** Linux's low-level primitive with flags selecting what to share (VM, files, signal handlers, namespaces). It underlies both threads and containers.
- **`posix_spawn()`:** a portable "create and run new program" call, efficient and safer in multithreaded programs (often implemented via `vfork`/`clone`).

**TL;DR:** Use `posix_spawn` to launch programs, `fork` when you really need a copy of the process, and `clone` for fine-grained control (threads, namespaces).

**Key mappings:** `CLONE_VM` → shared memory (threads) · `CLONE_NEWPID` → new PID namespace · vfork → child borrows parent's memory.

---

### **Q60: How does a shell execute a command and a pipeline like `cat file | grep x > out`?**

**Polished answer:**

For a simple command, the shell `fork`s, the child calls `execvp` with the program, and the shell `wait`s (unless the command is backgrounded with `&`). **Built-ins** (`cd`, `export`) run in the shell process itself, because a child cannot change the parent's directory or environment.

**Pipeline:** the shell creates a `pipe()` for each `|`, forks a child per stage, and in each child uses `dup2` to connect `stdout` of one stage to the pipe's write end and `stdin` of the next to its read end. It closes unused ends (so readers see EOF) and then `exec`s each program. `> out` opens the file and `dup2`s it onto fd 1 before `exec`. The shell waits for all children. Job control uses process groups and terminal control for `fg/bg` and Ctrl+Z (`SIGTSTP`).

**TL;DR:** fork, rewire file descriptors with `dup2`, exec, wait. Pipes and redirections are just fd plumbing done between `fork` and `exec`.

**Key mappings:** `dup2` → redirect fd · `pipe` → connect stages · `cd` → must be built-in.

---

### **Q61: Compare anonymous pipes and named pipes (FIFOs). How do file descriptor redirection and `dup2` work?**

**Polished answer:**

An **anonymous pipe** (`pipe(fd)`) is a kernel buffer (default 64 KB on Linux) with a read end and a write end, shared via inheritance, so only related processes can use it. A **named pipe** (`mkfifo path`) appears in the file system, so unrelated processes can `open` it. An `open` of a FIFO blocks until the other end is opened.

**Semantics:** a `read` on an empty pipe blocks (EOF if all writers have closed), a `write` to a full pipe blocks, and a write with no readers raises `SIGPIPE`. Writes up to `PIPE_BUF` (4096 bytes on Linux) are atomic.

**`dup2(old, new)`** makes `new` refer to the same open file as `old`, closing `new` first. That is how `2>&1` and `> file` are implemented.

**TL;DR:** Pipes are kernel byte-stream buffers with blocking semantics, and `dup2` is the tool for redirection.

**Key mappings:** `SIGPIPE` → no readers · `PIPE_BUF` → atomic write size · `2>&1` → `dup2(1, 2)`.

---

### **Q62: Compare Unix domain sockets and TCP sockets, and explain the basic socket API flow.**

**Polished answer:**

**Server flow:** `socket()` → `bind()` → `listen()` → `accept()` → `read/write` → `close()`. **Client flow:** `socket()` → `connect()` → `read/write` → `close()`. UDP skips `listen/accept` and uses `sendto/recvfrom`.

**Unix domain sockets** (`AF_UNIX`) communicate within one machine via a file system path. They skip the network stack (no TCP/IP processing), so they are faster, support passing **file descriptors** and credentials (`SCM_RIGHTS`, `SO_PEERCRED`), and are used by Docker, databases and systemd. **TCP sockets** (`AF_INET`) work across machines with reliable ordered streams, congestion control and a heavier protocol stack.

**TL;DR:** Same API, different transport. Use Unix sockets for local IPC and TCP for networked communication.

**Key mappings:** `listen` backlog → pending connections queue · `SCM_RIGHTS` → pass fds · `AF_UNIX` → local.

---

### **Q63: Message passing vs shared memory: what are the trade-offs, and how do you synchronize shared memory safely?**

**Polished answer:**

| | **Message passing** | **Shared memory** |
|--|--------------------|-------------------|
| Speed | Slower (kernel copies, syscalls per message) | Fastest after setup (plain memory access) |
| Synchronization | Implicit in send/receive | You must add locks, semaphores or atomics |
| Safety | Easier, no shared mutable state | Races, visibility and ordering issues |
| Scalability | Works across machines | Same machine only |
| Debugging | Simpler | Harder |

**Safe shared memory:** place process-shared mutexes or semaphores (`PTHREAD_PROCESS_SHARED`) *inside* the shared region, use lock-free ring buffers with proper atomics and fences, avoid raw pointers (map addresses may differ per process, so use offsets), and handle crashed processes holding a lock (robust mutexes).

**TL;DR:** Shared memory is fast but demands careful synchronization. Message passing is safer and distributes naturally.

**Key mappings:** `shm_open` + `mmap` → POSIX shared memory · Robust mutex → survives owner death · Offsets, not pointers.

---

### **Q64: Work through a scheduling numerical: compute average waiting and turnaround time for SJF, SRTF and Round Robin.**

**Polished answer:**

**Data:** P1 (arrival 0, burst 8), P2 (1, 4), P3 (2, 9), P4 (3, 5).

**SRTF (preemptive SJF):** t=0 P1 runs. At t=1, P2 (4) < P1 remaining (7), so P2 runs until t=5. Then P4 (5) < P1 (7) < P3 (9), so P4 runs until 10, then P1 until 17, then P3 until 26.

- Completion: P1=17, P2=5, P4=10, P3=26.
- Turnaround = completion - arrival: P1=17, P2=4, P3=24, P4=7 (average = 13).
- Waiting = turnaround - burst: P1=9, P2=0, P3=15, P4=2 (average = **6.5**).

**Formulas to state:** turnaround = completion - arrival, waiting = turnaround - burst, response = first run - arrival.

**Round robin tip:** draw the Gantt chart, keep the ready queue order (a newly arriving process enters the queue *before* a pre-empted one if both happen at the same instant, a common convention to state explicitly).

**TL;DR:** Draw the Gantt chart first, then apply the formulas. Always state your tie-break assumptions.

**Key mappings:** WT = TAT - BT · TAT = CT - AT · RT = first run - AT.

---

### **Q65: What is the convoy effect? Compare multilevel queue and multilevel feedback queue scheduling.**

**Polished answer:**

**Convoy effect:** under FCFS, one long CPU-bound process holds the CPU while short or I/O-bound processes wait behind it, leaving I/O devices idle and lowering utilization.

**Multilevel queue (MLQ):** the ready queue is split into fixed classes (system, interactive, batch), each with its own algorithm (e.g. RR for interactive, FCFS for batch), scheduled by strict priority or time slicing between queues. Processes never move between queues, so it is inflexible and lower queues may starve.

**Multilevel feedback queue (MLFQ):** processes **move** between queues based on behavior. New jobs start at the top, those that use their whole quantum are demoted, and those that block early stay high (interactive). Periodic **priority boosts** prevent starvation, and accounting for total time at a level prevents gaming. It approximates SJF without knowing burst lengths.

**TL;DR:** MLQ is static classes, MLFQ is adaptive. MLFQ learns which jobs are interactive and favors them, with boosts against starvation.

**Key mappings:** Demotion → used full quantum · Boost → anti-starvation · Convoy → FCFS pitfall.

---

### **Q66: Briefly explain lottery, stride and fair-share scheduling, and compare the Windows scheduler with Linux's.**

**Polished answer:**

- **Lottery scheduling:** each process holds tickets, and a random draw picks the winner, so CPU share is probabilistic and proportional to tickets (easy to implement priorities and currencies).
- **Stride scheduling:** a deterministic version where each process advances by `stride = large_number / tickets` and the one with the lowest "pass" value runs.
- **Fair-share:** allocates CPU by user or group rather than by process (also cgroups in Linux).

**Windows scheduler:** priority-based, preemptive, with 32 priority levels (0 to 15 variable, 16 to 31 real-time), round-robin within a level, and dynamic priority boosts (for example after I/O completion or for the foreground window). **Linux:** CFS/EEVDF fairness with weights, plus real-time classes.

**TL;DR:** Lottery and stride give proportional share. Windows is strict priority + boosts, Linux is weighted fair.

**Key mappings:** Tickets → share · Stride → deterministic proportional · Windows boost → interactive responsiveness.

---

### **Q67: How do cooperative multitasking, event loops and `async/await` relate to OS scheduling?**

**Polished answer:**

**Preemptive multitasking:** the OS can forcibly switch tasks using the timer interrupt. **Cooperative multitasking:** tasks yield voluntarily, so a misbehaving task that never yields freezes everything (early Windows 3.x, Mac OS 9).

An **event loop** (Node.js, Python `asyncio`, browsers) runs on one OS thread. It waits for I/O readiness (epoll/kqueue) and runs callbacks. `async/await` is syntax that turns functions into **state machines** whose `await` points are cooperative yield points, scheduled by a user-space runtime, not the OS.

**Implications:** excellent for many concurrent I/O-bound tasks with low memory per task, but **CPU-bound** work or an accidental blocking call blocks the whole loop, so offload it to threads or processes.

**TL;DR:** Async runtimes do cooperative scheduling in user space on top of the OS's preemptive scheduling and I/O multiplexing.

**Key mappings:** `await` → yield point · Event loop → epoll + callbacks · Blocking call → stalls the loop.

---

### **Q68: How does the OS keep time? Explain timer interrupts, jiffies, tickless kernels and the difference between monotonic and wall-clock time.**

**Polished answer:**

A hardware timer (HPET, APIC timer, TSC-deadline) raises periodic interrupts, the **tick** (frequency `HZ`, e.g. 250 or 1000 Hz in Linux, counted in **jiffies**). On each tick the kernel updates time, accounts CPU usage, and may trigger a reschedule. **Tickless (NO_HZ)** kernels stop the periodic tick on idle (or single-task) CPUs to save power and reduce jitter, using one-shot timers instead.

**Clocks:** **`CLOCK_REALTIME`** is wall-clock time (can jump with NTP adjustments or manual changes). **`CLOCK_MONOTONIC`** only moves forward (use it for measuring durations and timeouts). The CPU **TSC** register gives cheap high-resolution counters but needs care across cores and frequency scaling.

> 🔴 **Trap:** never use wall-clock time to measure elapsed time.

**TL;DR:** The OS drives scheduling and timeouts from timer interrupts. Use the monotonic clock for durations and the real-time clock for timestamps.

**Key mappings:** `HZ` → tick rate · NO_HZ → tickless · `CLOCK_MONOTONIC` → intervals.

---

### **Q69: What are the trade-offs in choosing a page size? When do huge pages help or hurt?**

**Polished answer:**

**Larger pages:** smaller page tables, fewer TLB misses (one entry covers more memory), more efficient disk transfers. But there is more **internal fragmentation**, more data moved per fault, and coarser protection and sharing granularity.

**Smaller pages:** less waste, finer-grained memory use, but bigger page tables and more TLB pressure. The classic optimum minimizing (page table overhead + internal fragmentation) is about sqrt(2 x process size x entry size).

**Huge pages (2 MB / 1 GB)** help big-memory, sequential-access workloads (databases, JVM heaps, ML). They can hurt through memory bloat, latency stalls from compaction (THP), and difficulty finding contiguous physical memory after fragmentation.

**TL;DR:** Big pages trade internal waste for TLB efficiency. Use them deliberately for large, long-lived working sets.

**Key mappings:** Bigger page → fewer TLB misses, more waste · THP → automatic, risky for latency.

---

### **Q70: Explain frame allocation policies, global vs local replacement and the working-set approach to allocation.**

**Polished answer:**

**Frame allocation:** every process needs a **minimum** number of frames (determined by the instruction set's worst-case memory references). Beyond that: **equal** allocation (simple), **proportional** (by process size), or **priority-based**.

**Global replacement:** a process may evict any frame in the system. This gives better overall throughput, but one process's behavior affects others (a memory hog steals frames). **Local replacement:** only the process's own frames, so performance is predictable but memory may be underused.

**Dynamic approaches:** the **working-set** model and **page-fault frequency (PFF)** adjust frames per process to track demand, and suspending processes when total demand exceeds RAM prevents thrashing (see Q12).

**TL;DR:** Allocate a minimum per process, then adapt via working set or PFF. Global replacement maximizes throughput, local gives isolation.

**Key mappings:** Global → shared pool · Local → per-process quota · PFF → dynamic tuning.

---

### **Q71: How is LRU implemented in practice? Explain the counter, stack and approximation methods (second chance, NFU, aging) and relate it to the LRU Cache coding problem.**

**Polished answer:**

**Exact LRU in hardware/OS** is costly: a **counter** (timestamp each access, evict the smallest) or a **stack/linked list** (move the page to the top on every access) both need updates on *every memory reference*, which is impractical.

**Approximations:** **reference bit** + **second chance/Clock**, **NFU (not frequently used)** counters, and **aging** (shift reference bits into a counter each tick, so the smallest value is the best victim). Linux uses **active/inactive lists** with reference bits (a two-queue approximation, with multi-generational LRU in newer kernels).

**Coding interview link:** the "LRU Cache" problem uses a **hash map + doubly linked list**, giving O(1) `get/put`. The map finds the node, and the list orders recency (move to the head on access, evict from the tail).

**TL;DR:** True LRU is too expensive for page replacement, so kernels approximate it with reference bits. For software caches, hash map + doubly linked list gives O(1) LRU.

**Key mappings:** Aging → shift register of reference bits · Clock → circular + ref bit · LRU cache → HashMap + DLL.

---

### **Q72: How does segmentation work on x86 (GDT/LDT, selectors, descriptors), and how does it combine with paging?**

**Polished answer:**

In 32-bit protected mode, a **logical address** is a (segment selector, offset) pair. The selector indexes a **descriptor** in the **GDT** (Global) or **LDT** (Local) containing base, limit and access rights. Linear address = base + offset (limit and privilege checked). If paging is enabled, the **linear address** is translated to physical via page tables.

**Modern practice:** Linux and Windows set up **flat segments** (base 0, limit 4 GB) so segmentation is effectively disabled, and rely on paging for protection. In **x86-64**, base and limit are mostly ignored (except the `FS`/`GS` bases, used for thread-local storage), and segment registers mainly determine the privilege level.

**TL;DR:** x86 has segmentation + paging, but modern OSes use flat segments and use paging for memory management.

**Key mappings:** GDT/LDT → descriptor tables · `FS/GS` → TLS base · Flat model → segmentation off.

---

### **Q73: What hardware and software mechanisms provide memory protection? Explain base/limit registers, protection bits and guard pages.**

**Polished answer:**

- **Base and limit registers** (simple systems): each process's addresses are checked against its allowed range, with a violation causing a trap.
- **MMU + page tables:** each PTE carries **read/write, user/supervisor, and execute (NX)** bits, enforced on every access. A violation raises a page fault, and the kernel turns it into `SIGSEGV`.
- **Guard pages:** unmapped pages placed at the ends of stacks or allocations to catch overflows immediately. Heap-debugging tools (Electric Fence, ASan) use them.
- **Separation of address spaces** isolates processes, while the kernel is protected by the supervisor bit.
- **W^X policy:** a page is writable *or* executable, never both (important for JITs, which toggle permissions with `mprotect`).

**TL;DR:** The MMU enforces per-page permissions on every access, and guard pages and W^X harden memory further.

**Key mappings:** NX bit → no execution · `mprotect` → change permissions · Guard page → catch overflow.

---

### **Q74: Explain linking and loading: static vs dynamic linking, shared libraries, relocation, PLT/GOT and the ELF format.**

**Polished answer:**

**Static linking** copies library code into the executable at build time (self-contained, larger, no runtime dependency, needs a rebuild to update). **Dynamic linking** resolves libraries at load or run time (`.so`/`.dll`), so executables are smaller, libraries are shared in memory across processes, and security fixes can be deployed centrally, but there is a risk of version mismatch ("DLL hell").

**ELF** (Linux executable format) has headers, sections (`.text`, `.data`, `.bss`, `.rodata`, symbol tables) and segments for loading. The dynamic loader (`ld.so`) maps libraries and performs **relocations**. Shared libraries are compiled **position-independent (PIC)**. Calls to external functions go through the **PLT (procedure linkage table)** and **GOT (global offset table)**, enabling **lazy binding**: the first call resolves the address, later calls jump directly.

**TL;DR:** Dynamic linking saves memory and eases updates via PIC code, PLT and GOT, at the cost of load-time work and dependency management.

**Key mappings:** `ldd` → show dependencies · PIC → shareable code · `LD_PRELOAD` → interpose libraries.

---

### **Q75: Trace what happens from `gcc main.c` to a running process: compile, link, `execve`, loader and `main`.**

**Polished answer:**

1. **Preprocess** (macros, includes) → **compile** to assembly → **assemble** to object files (`.o`) with unresolved symbols.
2. **Link:** the linker merges objects and libraries, resolves symbols, assigns addresses and produces an executable (ELF) with an entry point (`_start`).
3. **Run:** the shell forks and the child calls **`execve`**. The kernel reads the ELF headers, **maps segments** into a fresh address space (text, data, BSS, stack), sets up `argv/envp/auxv` on the stack, loads the **dynamic loader** if needed, and sets the instruction pointer.
4. The loader maps shared libraries and relocates, then jumps to `_start`, which initializes the C runtime and calls **`main`**.
5. Pages are loaded **lazily** on demand through page faults. When `main` returns, `exit()` runs cleanup handlers and the process terminates, becoming a zombie until reaped.

**TL;DR:** Compile → link → `execve` maps the ELF → loader resolves libraries → `_start` → `main`, with demand paging throughout.

**Key mappings:** `_start` → real entry point · `execve` → loads the program · Auxiliary vector → kernel-to-loader info.

---

### **Q76: What are common memory bugs (leak, dangling pointer, double free, use-after-free, buffer overflow) and how are they detected?**

**Polished answer:**

| Bug | Description | Consequence |
|-----|-------------|-------------|
| **Leak** | Allocated memory never freed | Growing memory use, eventual OOM |
| **Dangling pointer / use-after-free** | Using memory after it was freed | Corruption, crashes, security exploits |
| **Double free** | Freeing twice | Heap corruption |
| **Buffer overflow / out-of-bounds** | Writing or reading past the allocation | Corruption, code execution |
| **Uninitialized read** | Using memory before setting it | Non-deterministic bugs |

**Detection tools:** Valgrind (memcheck), **AddressSanitizer / LeakSanitizer / MSan / UBSan** (compile-time instrumentation), static analyzers, fuzzers and `mtrace`. **Prevention:** RAII and smart pointers in C++, ownership and borrowing in Rust, bounds-checked containers, and setting pointers to NULL after free.

**TL;DR:** Most memory bugs come from lifetime and bounds errors. Use sanitizers during testing and memory-safe patterns by design.

**Key mappings:** ASan → out-of-bounds/UAF · LSan → leaks · RAII → automatic cleanup.

---

### **Q77: How do heap allocators (ptmalloc, jemalloc, tcmalloc) work? Explain `brk`/`sbrk` vs `mmap` and allocator fragmentation.**

**Polished answer:**

Allocators request big chunks from the OS and carve them up. **`brk/sbrk`** moves the end of the heap segment (contiguous, can only shrink from the top). **`mmap`** creates independent regions, which `malloc` uses for **large** requests (glibc threshold around 128 KB by default), so they can be returned to the OS individually with `munmap`.

**glibc ptmalloc:** uses **arenas** (per-thread to cut lock contention), **bins** (fast, small, large, unsorted) of free chunks, and coalesces neighbors on free. **jemalloc / tcmalloc:** thread-local caches and size classes, lower fragmentation and better multithread scaling. They are common in servers, browsers and databases.

**Fragmentation:** long-running programs with mixed lifetimes suffer external fragmentation, where RSS stays high even though live data is small. Fixes include arena or pool allocators, size-class allocators, and `malloc_trim`.

**TL;DR:** `malloc` is a user-space manager on top of `brk/mmap`. Thread caches and size classes are what make modern allocators fast and fragmentation-resistant.

**Key mappings:** Small → bins/arenas · Large → `mmap` · tcmalloc/jemalloc → thread-caching.

---

### **Q78: Explain memory overcommit, cgroup memory limits, and how containers get OOM-killed.**

**Polished answer:**

**Overcommit:** Linux lets processes reserve more virtual memory than physical RAM + swap, because many allocations are never touched. `vm.overcommit_memory` modes: heuristic (0, default), always allow (1), and strict accounting (2).

**cgroup memory limits:** `memory.max` (v2) caps a group's memory (RSS + page cache + kernel memory). When it is exceeded, the kernel first reclaims cache, then invokes a **cgroup OOM killer** that kills a process *inside that cgroup*. This is the `OOMKilled` status (exit code 137 = 128 + SIGKILL) seen in Kubernetes.

**Practical tips:** set requests and limits sensibly, remember that page cache counts toward the limit (but is reclaimable), watch RSS growth (leaks), and size JVM or Go heaps with container-aware options.

**TL;DR:** Allocation success is not a memory guarantee. In containers, exceeding the cgroup limit gets the process SIGKILLed (exit code 137).

**Key mappings:** `memory.max` → hard limit · Exit 137 → SIGKILL (often OOM) · Overcommit → lazy commit.

---

### **Q79: Compare memory-mapped I/O (MMIO) and port-mapped I/O, and explain how device registers are accessed.**

**Polished answer:**

**Port-mapped I/O (isolated I/O)** uses a separate address space accessed with special instructions (`in`/`out` on x86). **Memory-mapped I/O (MMIO)** maps device registers into the ordinary physical address space, so normal load/store instructions control the device (the dominant approach today: PCIe BARs, GPUs, NICs).

**Care needed with MMIO:** accesses must not be cached (pages mapped uncacheable) and must not be reordered or optimized away (hence `volatile` and memory barriers, or kernel accessors like `readl/writel`). Drivers get a virtual mapping through `ioremap`.

**TL;DR:** MMIO makes devices look like memory but demands uncached, ordered, non-optimized accesses.

**Key mappings:** `in/out` → port I/O · `ioremap` → map device registers · `volatile` + barriers → correctness.

---

### **Q80: What are device drivers? Explain character vs block devices, `/dev`, and loadable kernel modules.**

**Polished answer:**

A **device driver** is kernel code that translates generic OS requests into hardware-specific operations. Linux classes: **character devices** (byte streams: terminals, `/dev/null`, serial ports), **block devices** (fixed-size blocks with random access and caching: disks, SSDs), and **network devices** (packet interfaces, not under `/dev`).

User space reaches devices through special files in **`/dev`**, identified by *major* (which driver) and *minor* (which device) numbers, managed by `udev`. Driver code can be built in or loaded as a **kernel module** (`insmod`, `modprobe`, `lsmod`), which adds functionality without a reboot.

> 🔴 **Trap:** driver bugs run in kernel mode, so they can crash the whole system. This is the argument for microkernels and user-space drivers (VFIO, FUSE).

**TL;DR:** Drivers are the hardware-specific kernel layer, exposed as device files and loadable as modules.

**Key mappings:** Major/minor → device identity · `udev` → dynamic `/dev` nodes · FUSE → user-space file systems.

---

### **Q81: How are interrupts routed on multicore systems (IRQ, APIC), and what are interrupt latency, interrupt storms and NAPI?**

**Polished answer:**

The **I/O APIC** routes device interrupts to **Local APICs** on CPUs (IRQ affinity can pin an IRQ to specific cores: `/proc/irq/*/smp_affinity`). Modern devices use **MSI/MSI-X**, where the device writes a message to memory instead of using a shared wire, enabling many vectors (per-queue interrupts on a NIC).

**Interrupt latency** is the delay between the signal and the first ISR instruction, and is affected by masking and other handlers. An **interrupt storm** happens when interrupts arrive too fast to process, consuming all CPU. **NAPI** (Linux networking) switches from interrupts to **polling** under heavy load, and **interrupt coalescing** batches multiple events per interrupt.

**TL;DR:** Spread IRQs across cores, and mix interrupts with polling at high rates to avoid livelock.

**Key mappings:** MSI-X → per-queue vectors · `smp_affinity` → IRQ pinning · NAPI → poll under load.

---

### **Q82: How do SSDs work from the OS's perspective (FTL, TRIM, wear leveling, write amplification), and how does the Linux block layer handle I/O?**

**Polished answer:**

NAND flash is written in **pages** but erased in larger **blocks**, and cells wear out. The SSD's **Flash Translation Layer (FTL)** maps logical blocks to physical flash, performs **wear leveling**, **garbage collection** and bad-block handling. Rewriting data causes **write amplification** (more physical writes than logical ones).

**TRIM/discard** tells the SSD which blocks the file system no longer uses, so it can garbage-collect efficiently (`fstrim` periodically). Alignment and avoiding tiny random writes help. NVMe devices have many deep parallel queues.

**Linux block layer:** requests flow VFS → page cache → file system → block layer (multi-queue **blk-mq**, with schedulers like `none`, `mq-deadline`, `bfq`, `kyber`) → driver (NVMe, SATA). For NVMe SSDs, `none` is typically best.

**TL;DR:** The FTL hides flash quirks, TRIM helps garbage collection, and fast NVMe drives need minimal scheduling and many parallel queues.

**Key mappings:** FTL → logical-to-physical mapping · TRIM → free-block hint · blk-mq → multi-queue block layer.

---

### **Q83: How are directories implemented, and how does path resolution work? Explain the dentry cache.**

**Polished answer:**

A directory is a file whose contents are (name → inode) entries. Implementations: a **linear list** (simple, O(n) lookup), a **hash table**, or a **B-tree / HTree** (ext4 and XFS use indexed directories so huge directories stay fast).

**Path resolution** of `/home/user/a.txt`: start at the root inode, look up `home` in the root directory, check search (execute) permission, move to its inode, and repeat for each component, handling **mount points** and **symlinks** (with a loop limit). Doing this on disk each time would be slow, so the **dentry cache** keeps recent name → inode mappings (including *negative* dentries for non-existent names). `openat` with a directory fd avoids re-resolving long prefixes and is safer against races.

**TL;DR:** Directories map names to inodes, and the dentry cache makes repeated path lookups fast.

**Key mappings:** Negative dentry → cached "doesn't exist" · HTree → indexed dirs · `x` bit on dirs → traverse permission.

---

### **Q84: Compare common file systems: ext4, XFS, Btrfs, ZFS, NTFS, FAT32 and exFAT.**

**Polished answer:**

| FS | Highlights | Limits and notes |
|----|-----------|------------------|
| **ext4** | Journaling, extents, mature default on Linux | No built-in snapshots or checksums |
| **XFS** | Excellent for large files and parallel I/O, scalable | Cannot shrink |
| **Btrfs** | CoW, snapshots, checksums, subvolumes, RAID | Some RAID modes less mature |
| **ZFS** | CoW, end-to-end checksums, snapshots, pooled storage, RAID-Z | Licensing, RAM-hungry |
| **NTFS** | Windows default: journaling, ACLs, compression, encryption | Limited native write support on other OSes |
| **FAT32** | Universal compatibility | 4 GB file-size limit, no permissions or journaling |
| **exFAT** | Large files, flash-friendly, cross-platform | No journaling |

**TL;DR:** ext4/XFS for general Linux servers, Btrfs/ZFS when snapshots and integrity matter, NTFS on Windows, and FAT32/exFAT for removable media.

**Key mappings:** CoW + checksums → Btrfs/ZFS · 4 GB limit → FAT32 · Journaling → ext4/NTFS/XFS.

---

### **Q85: Explain file locking: advisory vs mandatory locks, `flock` vs `fcntl`, and lock files.**

**Polished answer:**

**Advisory locks** only work if all cooperating processes check them (the usual Unix model), while **mandatory locks** are enforced by the kernel (rare, deprecated on Linux). `flock()` locks a whole file tied to the open file description, and **POSIX `fcntl` locks** can lock byte ranges but are tied to the *process* (closing *any* fd to the file drops them, a classic gotcha). Linux also has **open file description locks** (`F_OFD_SETLK`) that fix this.

**Lock files** (creating `app.pid` with `O_CREAT|O_EXCL`) are a common single-instance trick but can leave stale locks after crashes. Prefer `flock` on a file, which the kernel releases automatically when the process dies. Network file systems (NFS) make locking less reliable.

**TL;DR:** File locks are cooperative. Prefer `flock` or OFD locks for auto-release on process death.

**Key mappings:** `LOCK_EX/LOCK_SH` → exclusive/shared · `fcntl` → byte ranges · `O_EXCL` → atomic create.

---

### **Q86: Why can `write()` succeed but data still be lost on power failure? Explain write-back caching, `fsync`, `fdatasync` and `O_SYNC`.**

**Polished answer:**

`write()` normally copies data into the **page cache** and returns, with the kernel flushing it later. Drives also have volatile caches. Data is only durable after being flushed to stable media.

- **`fsync(fd)`:** flush file data and metadata to disk (and ask the device to flush its cache).
- **`fdatasync(fd)`:** flush data and only the metadata needed to read it (often faster).
- **`O_SYNC` / `O_DSYNC`:** each write is synchronous (slow).
- **`sync_file_range`, `msync`** for mapped files, plus an `fsync` on the *parent directory* after create or rename.

**Atomic-update pattern:** write a temp file → `fsync` it → `rename()` over the target (atomic) → `fsync` the directory. Databases use a **write-ahead log** with `fsync` at commit.

> 🔴 **Trap:** group commit batches many transactions per `fsync` to amortize its high cost.

**TL;DR:** Success from `write()` means "in the cache". Call `fsync` (and sync the directory) when durability matters.

**Key mappings:** Page cache → delayed write · `rename` → atomic replace · WAL + fsync → durable commits.

---

### **Q87: Explain disk partitioning (MBR vs GPT), LVM, and mounting concepts like `/etc/fstab`.**

**Polished answer:**

**MBR:** the legacy scheme with a 512-byte first sector, supporting up to 4 primary partitions and disks up to 2 TB. **GPT:** the UEFI-era scheme with 128+ partitions, 64-bit addressing (huge disks), CRC checks and a backup header.

**LVM (Logical Volume Manager):** layers **physical volumes → volume groups → logical volumes**, allowing resizing, spanning disks, snapshots and thin provisioning without repartitioning. **`/etc/fstab`** lists file systems to mount at boot (use UUIDs rather than device names that can change). Tools: `lsblk`, `blkid`, `mount`, `fdisk/parted`, `mkfs`.

**TL;DR:** GPT replaces MBR for large disks, and LVM adds flexible resizable volumes on top.

**Key mappings:** GPT → UEFI · LVM: PV → VG → LV · `fstab` → boot-time mounts.

---

### **Q88: What are distributed file systems (NFS, HDFS)? Compare stateless vs stateful servers and consistency semantics.**

**Polished answer:**

**NFS** lets clients mount remote directories transparently. Early NFS servers were **stateless** (each request carries all needed information, so crash recovery is trivial and requests are idempotent), while later versions (NFSv4) are **stateful** (locks, delegations). Client caching creates **consistency** questions: NFS offers *close-to-open* consistency, while some systems (AFS) use callbacks.

**HDFS/GFS-style** systems are built for huge files and throughput: files split into large blocks (e.g. 128 MB), **replicated** (usually 3x) across nodes, with a central **metadata server (NameNode/master)**. They are optimized for write-once-read-many and sequential access, not small random writes.

**TL;DR:** Distributed file systems trade transparency, caching and consistency. NFS suits general sharing, while HDFS is for big-data throughput with replication.

**Key mappings:** Stateless → easy recovery · Replication → fault tolerance · Close-to-open → NFS consistency.

---

### **Q89: Which distributed-systems concepts show up in OS interviews: RPC, clock synchronization and logical clocks?**

**Polished answer:**

**RPC (Remote Procedure Call):** makes a remote call look like a local one using stubs, marshalling and a transport. Complications: partial failure, timeouts, retries (needs **idempotency**), and "at-most-once / at-least-once / exactly-once" semantics.

**Time:** physical clocks drift, and synchronization uses NTP/PTP, so ordering events across machines by timestamp is unreliable. **Lamport logical clocks** give a consistent ordering consistent with causality (increment on events, take the max on message receipt). **Vector clocks** can *detect concurrency* (not just order).

**Other topics:** mutual exclusion in distributed settings (token-based, Ricart-Agrawala), election algorithms (Bully, Ring), consensus (Paxos, Raft).

**TL;DR:** Distributed OS ideas center on failures and the absence of a global clock, handled with idempotent RPC and logical clocks.

**Key mappings:** Lamport → causal ordering · Vector clock → concurrency detection · Raft/Paxos → consensus.

---

### **Q90: What are Linux capabilities, SELinux/AppArmor and seccomp, and how do they sandbox processes?**

**Polished answer:**

- **Capabilities:** split root's omnipotence into ~40 units (`CAP_NET_BIND_SERVICE`, `CAP_SYS_ADMIN`, ...). A process gets only what it needs (for example, a web server binding port 80 without full root).
- **SELinux / AppArmor (MAC, Mandatory Access Control):** system-wide policies restrict what processes can access *regardless of Unix owner* (SELinux uses labels and types, AppArmor uses path-based profiles). Even a compromised root-owned service stays confined.
- **seccomp(-bpf):** filters the **system calls** a process may make (used by Docker, Chrome sandbox, systemd).
- Combined with **namespaces** and **cgroups**, these form the container security model.

**TL;DR:** Defense in depth: least privilege through capabilities, MAC policies for confinement, and seccomp for shrinking the kernel attack surface.

**Key mappings:** `CAP_*` → fine-grained root powers · SELinux → labels · seccomp → syscall allowlist.

---

### **Q91: How do authentication and privilege management work in an OS (PAM, `sudo`, setuid, least privilege)?**

**Polished answer:**

**Authentication:** the system verifies identity (password hashes in `/etc/shadow` stored with salted slow hashes, keys, MFA). **PAM** (Pluggable Authentication Modules) lets services share configurable authentication stacks. **Authorization** then checks permissions via UID/GID, ACLs and capabilities.

**Privilege elevation:** `sudo` grants specific commands with logging (configured in `sudoers`), while **setuid** binaries run with the file owner's UID (e.g. `passwd`), so they must be minimal and carefully audited. **Best practices:** least privilege, drop privileges after startup, avoid running services as root, use separate service accounts, and keep an audit trail.

**TL;DR:** Authenticate with salted hashes and PAM, authorize with UIDs and capabilities, and escalate privileges sparingly and audibly.

**Key mappings:** `/etc/shadow` → hashes · setuid → run as owner · `sudo` → audited elevation.

---

### **Q92: What were Meltdown and Spectre, and how did operating systems mitigate them?**

**Polished answer:**

Both exploit **speculative execution**: the CPU executes instructions ahead of knowing whether it should, and although results are discarded, they leave traces in the **cache**, observable through timing side channels.

**Meltdown:** user code speculatively reads *kernel memory* before the permission check completes, then leaks the value through a cache side channel. **Mitigation: KPTI (kernel page-table isolation)**, which unmaps most kernel memory while in user mode, at some performance cost (extra CR3 switches and TLB flushes, reduced by PCID). **Spectre:** tricks the branch predictor to speculatively execute victim code paths and leak data across security boundaries (variants for bounds-check bypass and indirect branches). Mitigations: **retpolines**, IBRS/IBPB/STIBP, array-index masking and compiler or browser hardening.

**TL;DR:** Speculation can leak data via cache timing. KPTI isolates kernel memory, and Spectre needs layered software and microcode mitigations.

**Key mappings:** Meltdown → KPTI · Spectre → retpoline, IBRS · Side channel → cache timing.

---

### **Q93: Explain container internals in depth: the types of namespaces, cgroups v2 and overlay file systems.**

**Polished answer:**

**Namespaces** give each container its own view: **PID** (processes appear as PID 1...), **NET** (interfaces, routing, ports), **MNT** (mount table), **UTS** (hostname), **IPC**, **USER** (UID mapping: root in the container is unprivileged outside, the basis of rootless containers), **CGROUP** and **TIME**. Created with `clone`/`unshare` flags, entered with `setns`.

**cgroups v2** is a unified hierarchy with controllers for `cpu` (`cpu.max`, `cpu.weight`), `memory` (`memory.max`, `memory.high`), `io`, and `pids`. CPU limits are enforced by throttling and memory limits by reclaim/OOM.

**OverlayFS** stacks a read-only lower image layers with a writable upper layer (copy-up on modification), so many containers share image layers. A container runtime (runc) combines these with `chroot`/`pivot_root`, capabilities and seccomp.

**TL;DR:** A container is just a process with namespaces (what it sees), cgroups (what it uses), a layered root file system, and a restricted security profile.

**Key mappings:** `unshare` → new namespaces · `memory.max` → hard memory cap · overlayfs → layered images.

---

### **Q94: How does a hypervisor work? Explain trap-and-emulate, hardware-assisted virtualization (VT-x/AMD-V), EPT/shadow page tables and paravirtualization.**

**Polished answer:**

**Classical trap-and-emulate:** the guest OS runs in a less-privileged mode, privileged instructions trap to the hypervisor, which emulates them against virtual hardware state. Early x86 was not cleanly virtualizable (some sensitive instructions did not trap), solved by **binary translation** or by hardware extensions.

**Hardware-assisted (Intel VT-x, AMD-V):** adds a root/non-root mode so the guest runs natively and exits (VM exit) to the hypervisor only for sensitive events. **Memory virtualization:** **shadow page tables** (software, costly) vs **nested paging (EPT/NPT)**, where hardware walks both guest and host tables (a TLB miss costs a two-dimensional walk). **Paravirtualization** (Xen, virtio drivers) makes the guest cooperate through hypercalls and paravirtual devices for speed. **KVM** turns Linux into a Type-1-style hypervisor, with QEMU emulating devices.

**TL;DR:** Hypervisors use hardware modes, nested page tables and paravirtual drivers so guests run near-native speed with isolation.

**Key mappings:** VM exit → trap to hypervisor · EPT → two-level translation · virtio → paravirtual I/O.

---

### **Q95: What are exokernels, unikernels and capability-based microkernels (L4, seL4)?**

**Polished answer:**

- **Exokernel:** exposes raw hardware resources securely and lets applications (via library OSes) implement their own abstractions, for maximal performance and flexibility.
- **Unikernel:** an application compiled together with only the OS libraries it needs into a single-address-space image that runs directly on a hypervisor. Benefits: tiny footprint, fast boot, small attack surface. Drawbacks: harder debugging, limited tooling.
- **L4 family / seL4:** minimal microkernels with very fast IPC, with servers and drivers in user space. **seL4** has a machine-checked **formal proof** of functional correctness and uses **capabilities** for all access control.

**TL;DR:** These are alternatives to the monolithic design, trading generality for speed, size and security guarantees.

**Key mappings:** Library OS → exokernel · Single-address-space image → unikernel · Formal verification → seL4.

---

### **Q96: How do Android and iOS differ architecturally from desktop OSes (Linux kernel, Binder, ART, Zygote, sandboxing)?**

**Polished answer:**

**Android** runs on a modified **Linux kernel** (with wakelocks, low-memory killer, Binder IPC). Apps are written for the **ART** runtime (ahead-of-time and JIT compilation of bytecode), each in its own **Linux UID sandbox**. **Zygote** is a pre-initialized process that forks to start apps quickly (sharing preloaded classes via COW). **Binder** is the main IPC mechanism between apps and system services. A permission model gates sensitive resources.

**iOS** uses the XNU (Darwin) kernel with strict **app sandboxing**, code signing and entitlements. Both aggressively manage the app lifecycle and memory: background apps are suspended or killed under memory pressure rather than swapped (iOS has no swap to disk).

**TL;DR:** Mobile OSes emphasize sandboxing, fast app start (Zygote), battery-aware scheduling and killing background apps instead of swapping.

**Key mappings:** Zygote → fork-based app launch · Binder → Android IPC · Entitlements → iOS permissions.

---

### **Q97: What are the key Windows internals: NT kernel objects, handles, the registry, services and DLLs?**

**Polished answer:**

The **Windows NT** architecture is layered: user-mode subsystems and **Win32 API** (`kernel32.dll`, `ntdll.dll`) call into the **executive** and **kernel** (`ntoskrnl.exe`), with the **HAL** abstracting hardware. Everything is an **object** (process, thread, file, event, mutex, section) accessed via **handles** with access-check security descriptors.

Notable features: the **registry** (hierarchical configuration database), **services** (background processes managed by the Service Control Manager), **DLLs** for shared code, **structured exception handling**, **IOCP** for scalable async I/O, **Windows Event Log**, and **Windows Defender/UAC** for security. Processes are created by `CreateProcess` (no `fork`).

**TL;DR:** Windows is an object-based, layered NT kernel system with handles, a registry, services and DLLs.

**Key mappings:** Handle → reference to kernel object · SCM → services · IOCP → async I/O.

---

### **Q98: How do you debug and trace OS-level problems: `strace`, `ltrace`, `gdb`, core dumps, `perf`, `ftrace` and eBPF?**

**Polished answer:**

- **`strace`:** traces **system calls** and signals (`strace -f -p PID`, `-c` for a summary), great for "why is it hanging, which file is it opening?".
- **`ltrace`:** library calls. **`lsof`:** open files and sockets.
- **`gdb`:** breakpoints, stack traces, `thread apply all bt` for deadlocks. **Core dumps** (`ulimit -c unlimited`, `coredumpctl`) allow post-mortem analysis of crashes.
- **`perf`:** CPU profiling, flame graphs, cache misses and hardware counters (`perf top`, `perf record`).
- **`ftrace` / `trace-cmd`:** in-kernel function tracing. **eBPF** (`bpftrace`, BCC): safe, programmable, low-overhead tracing of kernel and user events in production.
- **`dmesg`/`journalctl`** for kernel messages, and `/proc` and `/sys` for live state.

**Method:** reproduce, observe symptoms (CPU, memory, I/O), narrow to a process, then trace syscalls or profile.

**TL;DR:** `strace` for syscalls, `gdb` for crashes and hangs, `perf` for CPU hotspots, and eBPF for deep production observability.

**Key mappings:** `strace -c` → syscall summary · Flame graph → CPU hotspot view · eBPF → safe kernel tracing.

---

### **Q99: How do OS concepts shape the design of high-concurrency servers? Cover C10K, thread-per-request vs event-driven, file-descriptor limits and back-pressure.**

**Polished answer:**

**Thread-per-request** is simple, but each thread costs stack memory (about 1 MB virtual by default), scheduler load and context switches, which limits scale to thousands of connections. **Event-driven** designs (epoll/kqueue reactors, as in nginx, Redis and Node.js) handle tens of thousands of idle connections with a few threads. Hybrid models use one event loop per core (shared-nothing), and **virtual threads/goroutines** restore the simple blocking style on top of M:N scheduling.

**OS knobs to remember:** the **file descriptor limit** (`ulimit -n`, `fs.file-max`), TCP backlog (`somaxconn`), ephemeral ports, `TIME_WAIT` handling, `SO_REUSEPORT`, **CPU pinning**, NUMA, and zero-copy I/O.

**Back-pressure:** bounded queues, timeouts, load shedding and connection limits keep the server from collapsing when overloaded. Avoid unbounded buffering that hides overload until memory runs out.

**TL;DR:** Pick the concurrency model by workload (I/O-bound vs CPU-bound), raise OS limits deliberately, and always bound queues.

**Key mappings:** C10K → epoll · `ulimit -n` → fd limit · Bounded queue → back-pressure.

---

### **Q100: Which OS coding and design exercises should you practice? (Thread-safe structures, mutex from primitives, allocator, mini-shell, LRU cache.)**

**Polished answer:**

Practice these and be able to explain correctness (safety, liveness, no deadlock):

1. **Bounded blocking queue** with a mutex plus two condition variables (`not_full`, `not_empty`), using `while` loops.
2. **Semaphore from mutex + condition variable**, and the reverse.
3. **Reader-writer lock** with a chosen preference and starvation discussion.
4. **Thread-safe singleton** (static local initialization or `std::call_once`, the pitfalls of double-checked locking).
5. **Print odd/even or ABC in order** with N threads (condition variables or semaphores).
6. **Dining philosophers** with resource ordering.
7. **LRU cache** (hash map + doubly linked list, then make it thread-safe with sharding).
8. **Simple memory allocator** (free list, first-fit, splitting and coalescing, alignment) and a **buddy allocator**.
9. **Mini shell** (`fork/exec/wait`, pipes, redirection, `cd`, signals).
10. **Page-replacement and scheduling simulators** (FIFO, LRU, SJF, RR) with Gantt charts.
11. **Rate limiter / thread pool / producer-consumer** designs, with graceful shutdown.

**Interview technique:** state invariants, identify shared data, choose the lock granularity, discuss failure modes (deadlock, starvation, spurious wakeups) and test with stress loops and sanitizers (ThreadSanitizer).

**TL;DR:** Build the classics by hand (bounded queue, semaphore, allocator, shell, LRU) and be ready to prove them correct.

**Key mappings:** Bounded queue → mutex + 2 condvars · Allocator → free list + coalescing · TSan → race detection.

---

# ✅ Quick Revision Cheat Sheet

| Topic | One-liner |
|-------|-----------|
| Process vs thread | Isolated address space vs shared memory, own stack and registers |
| Deadlock | Mutual exclusion + hold-and-wait + no preemption + circular wait. Fix with lock ordering |
| Scheduling | SJF is optimal for waiting time, RR for response, MLFQ and CFS in practice |
| Virtual memory | Page tables + TLB, demand paging, page faults |
| Page replacement | OPT is the benchmark, LRU is the practical ideal, Clock is the cheap approximation, FIFO has Belady's anomaly |
| Sync | Mutex = ownership, semaphore = counter/signal, condvar needs a `while` loop |
| IPC | Pipes, queues, shared memory (fastest), sockets, signals |
| File systems | Inodes, journaling, page cache, `fsync` for durability |
| I/O | DMA + interrupts, epoll for scale, io_uring for async |
| Security | NX, ASLR, canaries, least privilege, namespaces + cgroups + seccomp |

**Good luck with your interviews! 🚀**

