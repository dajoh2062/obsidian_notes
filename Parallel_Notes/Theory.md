
What the Course Covers:
- MPI is used for message passing between processes.
- pthreads are used for thread-based programming.
- OpenMP is used for shared-memory parallelism.
- CUDA is used for GPU programming.


Von neumann architecture: 
- Shared memory or instructions and data. 
- Fetching instructions and data dcan therefore compete for memory bandwidth.
- Sequential execution.
- Bridging model.


Harvard architecture:
- Have separate memories and separate paths to the CPU.
- The CPU can fetch an instruction and access data at the same time.


Memory hierarchy:
- Registers: 16-64 registers (8 bytes), 1 cycle access time.
- L1 Cache: 16-64kB, 5-10 cycle access time.
- L2 Cache: 256kb-32mB, 50-100 cycle access time.
- RAM: 4gB-16gB. 500-1000 cycle access time.


Cache hierarchy:
- L1: Close to registers, usually divided into instructions and data.
- L2: Larger but slower, typically on each core.
- L3: Even larger but even slower, typically shared between the cores.
- L4: If used, usually sits outside the CPU chip.


Cache types:
- Fully assosiative: Tag + Offset. No index bits, because we search all cache lines. 
- N - way Set assosiative: Index bits select a set, and a memory block can be stored in any line within that set. Tag + Set Index + Offset. Index selects a set, and tags are compared within that set.
- Direct-mapped: Tag + Index + Offset. Index selects exactly one cache line.


Virtual memory:
- Divides the address space into pages.
- Address therefore consists of page number and page offset.
- Can translate to physical frame (page), and use same offset.
- The MMU lets each process behave as if it has its own large, continuous address space.
- Page table: Os table of page to frame mapping.
- Page protection: Pages that are not currently available.
- Page fault: Accessing a protected or unmapped page. The CPU pauses the program and lets the OS decide what should happen.
- TLB: Translation Lookaside Buffer stores recent page-to-frame mappings.
- Swap space:Rarely used pages can be moved from RAM to disk, giving illusion of more physical memory.


Out-order-execution:
- Data dependence: The result of an operation is an input to a following operation.
- Name dependence: When a name is re-used for a different purpose, its first use must be finished before the second can begin. Programmers usually dont reuse variable names, and compilers fix most of it anyway.  Loop iterations can create this effect.At the instruction level, the CPU has a limited number of registers to use, they have to be recycled every so often.
- Control dependence: Branches in the program make it impossible to start operations simultaneously.
- Superscalar computer: A processor that uses multiple execution units to execute multiple independent instructions in parallel during the same clock cycle.


Prefetching:
- The CPU starts loading upcoming data from memory before it is actually requested.


Branch Prediction:
- The CPU predicts whether a branch will be taken or not taken.
- A simple predictor may always guess taken or always guess not taken.
- Correct predictions keep the pipeline full and improve performance.
- Wrong predictions require incorrect instructions to be flushed from the pipeline.


 Vectorization:
- Performs the same operation on multiple values at once.
- Uses SIMD: Single Instruction, Multiple Data.


Flynns taxonomy:
- Way to classify parallel computers, old-fashioned.
- SISD: Regular von neumann machine. One instruction and one set of operands at a time, sequential execution.
- SIMD: Vector machine, single instruction on multiple set of operands.
- MISD: Not useful or interesting, one set of operands at a time but can apply different instructions to them simultaneously.
- MIMD: Multiple instructions and multiple operands at the same time. Meaning independent procsessors. Programs will make them work towards the same goal. Parallellism like threads, processes etc.


 Shared memory:
- Partitions the memory image of a process.
- Threads:
	- Dispatch concurrent function call until its result was required.
	- Requires additional stacks and IPs.
	- Multiple cores/processors with independent IPs and SP registers, make it so they can execute threads simultaneoulsy.
	- Can lead to race conditions.
- Pros: Only one copy of shared data which all can work on modifying, as long it is coordinated.
- Cons: Threads have to live inside the address space of a single process, so a single OS must manage their memory, and therefore theycan’t live on separate computers. We only get as many as we can fit into one machine.


Distributed memory:
- Two processes cant communicate directly as the page tables dont allow it. They cant overwrite each others memory locations.
- Instead we can give them each others ID numbers, and allow them to establish some shared workspace under supervision.
- Function calls can transmit data to and from it, but traffic as to be initiated by the process itself.
- Pros: Processes cant have their memory corrupted, as the only recieve what they want and where they want. Extra useful part: since address spaces are already completely distinct, the processes dont even have to be on the same computer. They can be connected via a network. 
- Con: After transmission there are two copies of the thing you want to communicate which occupies twice as much memory.


Interconnects:
- Crossbar: All processors to all memory models.
- Fat trees: Associate processors with memory modules that are their responsibility. Less expensive at scale but gives non-uniform memory access effects (NUMA). Higher bandwidth near root to compensate for structure.
- Mesh: Constant number of links per unit, message routed through several hops. Scalable but latency is linear with distance.
- Torus: Mesh that wraps around edges.
- Hypercube: 3D mesh. Requires log2 P linkes per processor for P processors. Good for d-cube algorithms like the Fast Fourier Transform.


Sequential execution time:
![[{C9313E53-F113-4152-BAD5-7E6651E1C0E3}.png]]


Parallel execution time:
![[{02AB5AF1-FBEA-4BED-8D41-8A5CD3B248CE}.png]]


Amdahls law (speedup and strong scaling):
- If we had as many processors as we wanted, it would mean we can only speed up the program a maximum of 1/f. 
- Slight flaw: Argument is based on solving the same, fixed problem on any computer. Assumes constant serial time.
-  Speedup: I can do the same amount of work in 1/x time.
- Strong scaling: how speedup changes with processor count.
![[{EF93969B-23B3-44C8-8CE3-D3176E83DF3D}.png]]

Gustafsons law (Scaled speedup and weak scaling):
- If we increase processor count, and problem size, how much more work can we do (depending on fraction of parallel operations).
-  Scaled speedup: I can do x times the work in the same amount of time.
- Weak scaling: how scaled speedup changes with processor count.
![[Screenshot 2026-09-28 at 13.18.38.png]]

Parallel efficiency: 
- Amount of speedup divided evenly among the processor count. Drops in practise with growing p.


Quality vs. quantity:
- Horizontal scaling: Upgrade system with more of the same components you had from before. Improves the parallel part of execution.
- Vertical scaling: Upgrade components with more powerful units. Improves sequential part of program.


Advection: 
- How to medium it is in carries it along when moving. 


 Diffusion: 
 - tendency to level out.
