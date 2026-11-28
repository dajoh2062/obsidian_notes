
## 1 - Introduction


First Parallel computing and HPC history:
- First the parallel "computers" were humans calculating different mathematical issues such as orbit of comet, trigonomic tables or nautical calculations. 
- In the 1800s the first mechanical calculator, difference engine #2. 
- Augusta Ada King writes about the translation of calculations into machine states for its successor (the Analytic Engine), and inadvertently invents programming.


Discoveries:
- Overclocking: Paying workers more to finish faster.
- Programambility and library functions: Preparing idiot-proof instructions and tables for the computes (non-mathematicians).
- Fault tolerance: Many moving parts in the first mechanical computers meant some parts broke down over time.

Computers at war:
- WW1 and WW2 led to more investments and demand for computers and research.
- Calculations were needed for maps, ballistics, navigation, also encryption/decryption (cryptanalysis).
- Konrad Zuse developed a programmable computer in 1941.
- IBM calculator pipelines were used for Manhattan Project calculations.


Computing After the Wars:
-  Electronic and electromechanical computers developed rapidly after WWII.
- John von Neumann studied how to build reliable systems from unreliable components.
- Robert Noyce integrated multiple switches onto silicon in 1959.
- Gordon Moore predicted continued transistor shrinking in 1965.


Clock race and computing boom:
- Processor performance increased very rapidly from about 1959 to 2003.
- Post-war investment and semiconductor improvements caused enormous growth in computing power.
- Computers became important to the global economy.
- Computing changed from a specialized resource into a widely available commodity (Walmart effect).
- New computing power creates new applications that demand even more performance.
- Today, parallelism has again become essential as single core performance increase as slowed duee to heat and power restrictions, frequency limits. 
- Modern systems continue adding more processors, cores, and accelerators.
- Software has not adapted as quickly as hardware.


What the Course Covers:
- MPI is used for message passing between processes.
- pthreads are used for thread-based programming.
- OpenMP is used for shared-memory parallelism.
- CUDA is used for GPU programming.

## 2 - The von Neumann computer



Simplified von neumann architecture:
![[Screenshot 2026-11-08 at 11.45.21.png]]



Abstract computer, sequential processing model:
- A program to run.
- A translation mechanism that separates data and instructions.
- An instruction-interpreting unit.
- A data-manipulating unit.

Strength - The von Neumann computer is a bridging model:
- Programmers can improve performance for every computer.
- Hardware designers can improve performance for every program.
- NB: No bridging model for parallel computing.

Weaknesses:
- Memory bottleneck (Von neumann bottleneck): Programs repeatedly read from and write to memory, so performance is limited by slow memory access even when the CPU is much faster.
- Sequential execution.
- Inefficient memory/program model: All memory is treated as one large address space, with no built-in distinction between active and inactive data, and the basic model only runs one program at a time.


## 3 - Cache and virtual memory


Memory hierarchy:
- Registers: 16-64 registers (8 bytes), 1 cycle access time.
- L1 Cache: 16-64kB, 5-10 cycle access time.
- L2 Cache: 256kb-32mB, 50-100 cycle access time.
- RAM: 4gB-16gB. 500-1000 cycle access time.

Cache types:
- Fully assosiative: Tag + Offset. No index bits, because we search all cache lines. 
- N - way Set assosiative: Index bits select a set, and a memory block can be stored in any line within that set. Tag + Set Index + Offset. Index selects a set, and tags are compared within that set.
- Direct-mapped: Tag + Index + Offset. Index selects exactly one cache line.

Cache hierarchy:
- L1: Close to registers, usually divided into instructions and data.
- L2: Larger but slower, typically on each core.
- L3: Even larger but even slower, typically shared between the cores.
- L4: If used, usually sits outside the CPU chip.

Virtual memory: 
- The MMU lets each process behave as if it has its own large, continuous address space.
- Virtual memory is divided into pages, while physical RAM is divided into equally sized frames.
- The OS maps virtual pages to physical frames.


Page protection:
- The OS keeps a page table that records which virtual page maps to which physical frame.
- Pages that are not currently available can be marked as protected.

Page faults:
- Accessing a protected or unmapped page causes a page fault.
- The CPU pauses the program and lets the OS decide what should happen.
- The OS may allocate a new frame or load the needed data from disk.

Mapping pages to frames:
- A virtual page can represent new empty memory or data from a memory-mapped file.
- The OS chooses a free physical frame and fills it with the correct data.
- The program does not need to know where that frame is physically located.

TLB:
- The Translation Lookaside Buffer stores recent page-to-frame mappings.
- This makes repeated virtual-to-physical address translation faster.

Address translation:
- CPU requests virtual address.
- Check TLB:
    - Hit: Use physical address.
    - Miss: Check page table.
- Check page table:
    - Valid: Update TLB → access RAM.
    - Invalid/not present: Page fault → OS handles it.
- If resolved, update page table and TLB → retry access.


Memory isolation and sharing:
- Several programs can share the same physical RAM.
- Only memory that is actually needed must be backed by physical frames.
- The OS prevents one process from accessing another process’s private frames.


Swap space:
- Rarely used pages can be moved from RAM to disk.
- This allows programs to use more memory than the available physical RAM.
- Heavy swapping is very slow and can make the system nearly unresponsive.

Page size:
- Large pages reduce page faults but may waste more memory.
- Small pages waste less space but cause more page faults.
- A common default page size is 4096 bytes.

Why virtual memory matters:
- It allows multiple programs to run efficiently on the same computer.
- Page faults can reduce program performance.
- Large allocations may reserve virtual memory immediately, while physical memory is assigned when accessed.

Page protection tricks:
- Programs can change protection settings on their own pages.
- They can register handlers for invalid memory accesses.
- This enables advanced techniques, but it is not important for this course.

### 4 - Instruction level parallelism

Pipelining:
- Improved switching frequencies made it tricky to complete one complex instruction each clock cycle.
- Early RISC architectures decided to break each operation into 5 stages to keep up:
	- IF -> ID -> EX -> MEM -> WB
- One instruction still takes 5 steps, but two instructions take 6, three takes 7 and so on.
- Stall = Stop and wait. Flush = Throw away and restart from the correct path.

![[{E495AF38-A333-4E1E-9983-B75FC1D581D2}.png|501]]

Out-order-execution:
- Data dependence: The result of an operation is an input to a following operation.
- Name dependence: When a name is re-used for a different purpose, its first use must be finished before the second can begin. Programmers usually dont reuse variable names, and compilers fix most of it anyway.  Loop iterations can create this effect.At the instruction level, the CPU has a limited number of registers to use, they have to be recycled every so often.
- Control dependence: Branches in the program make it impossible to start operations simultaneously.
- Superscalar computer: A processor that uses multiple execution units to execute multiple independent instructions in parallel during the same clock cycle.
- Bernstein's conditions: Two statements will produce  the same result no matter the order if: 
	- I1 doesnt read what I2 writes.
	- I1 doesnt write what I2 reads.
	- I1 and I2 doesnt write in the same place.


Prefetching:
- Regular memory access can cause cache misses when execution reaches the end of a cache line.
- Prefetching detects patterns such as repeatedly accessing addresses with the same stride.
- The CPU starts loading upcoming data from memory before it is actually requested.
- This can reduce waiting time caused by cache misses.
- If the prediction is wrong, the prefetched cache space can simply be reused later.

Branch Prediction:
- Branches such as if statements and loop conditions make it difficult to know which instructions should be loaded next.
- The CPU predicts whether a branch will be taken or not taken.
- A simple predictor may always guess taken or always guess not taken.
- Correct predictions keep the pipeline full and improve performance.
- Wrong predictions require incorrect instructions to be flushed from the pipeline.

More Advanced Branch Prediction:
- Branch predictors can use previous branch results to improve future predictions.
- A 2-state predictor can adjust its prediction based on the previous branch result.
- A 4-state predictor can use more branch history before changing its prediction.
- More states allow the CPU to respond more carefully to occasional unusual branch outcomes.
- CPUs can also store branch history and statistics associated with branch instruction addresses.

 Vectorization:
- Performs the same operation on multiple values at once.
- Uses SIMD: Single Instruction, Multiple Data.
- Common with arrays, matrices, graphics, and scientific calculations.
- Improves speed when many independent values need the same operation.

## Flynn’s taxonomy, shared & distributed memory

Flynns taxonomy:
- Way to classify parallel computers, old-fashioned.
- SISD: Regular von neumann machine. One instruction and one set of operands at a time, sequential execution.
- SIMD: Vector machine, single instruction on multiple set of operands.
- MISD: Not useful or interesting, one set of operands at a time but can apply different instructions to them simultaneously.
- MIMD: Multiple instructions and multiple operands at the same time. Meaning independent procsessors. Programs will make them work towards the same goal. Parallellism like threads, processes etc.

![[{70D877C1-2B32-4688-8A13-2A4065278A4B}.png]]

### Shared memory
- Partitions the memory image of a process.

Threads:
- Dispatch concurrent function call until its result was required.
- Requires additional stacks and IPs.
- Multiple cores/processors with independent IPs and SP registers, make it so they can execute threads simultaneoulsy.
- Can lead to race conditions.

![[{CB5CF4EE-C42B-4512-9504-1CB4230FA632}.png]]
Pros:
- Only one copy of shared data which all can work on modifying, as long it is coordinated.

Cons:
- Threads have to live inside the address space of a single process, so a single OS must manage their memory, and therefore theycan’t live on separate computers.
- We only get as many as we can fit into one machine.

### Distributed memory

- Two processes cant communicate directly as the page tables dont allow it. They cant overwrite each others memory locations.
- Instead we can give them each others ID numbers, and allow them to establish some shared workspace under supervision.
- Function calls can transmit data to and from it, but traffic as to be initiated by the process itself.
![[{3AC1FE8A-5525-475A-8CC9-967D104B0133}.png]]
Pros: 
- Processes cant have their memory corrupted, as the only recieve what they want and where they want.
- Extra useful part: since address spaces are already completely distinct, the processes dont even have to be on the same computer. They can be connected via a network. 
![[{7686B438-0A14-44A1-A984-A3CED6363266}.png]]

Con:
- After transmission there are two copies of the thing you want to communicate which occupies twice as much memory.

### Multi-computer paralellism

Interconnects:
- Crossbar: Connect all proccessorss to all memory modules. Efficient but impractial for large systems.
![[{4645315E-DD27-49AB-B121-433EBCB509A4}.png]]
- (Fat) trees: Associate processors with memory modules that are their responsibility. Less expensive at scale but gives non-uniform memory access effects (NUMA). Higher bandwidth near root to compensate for structure.
![[{E6A07B1E-F420-40A8-AF2A-B13C4F8D9F56}.png]]
- Mesh: Constant number of links per unit, message routed through several hops. Scalable but latency is linear with distance.
![[{32624791-F25B-40EF-9871-809A32EC5D83}.png]]
- Torus: Mesh that wraps around edges.
![[{C01BF956-89B1-4AD8-B09B-304382057019}.png]]
- Hypercube: 3D mesh. Requires log2 P linkes per processor for P processors. Good for d-cube algorithms like the Fast Fourier Transform.![[{E3DD4DC2-C170-4709-8351-18FE7740EDC4}.png]]

Interconnection fabrics:
- Several of these graph shapes can be found at various levels of granularity in a large computer.
- In combination we call them the interconnect fabric.
- Some parts are memory logic, som are network connections.
- To a suitably parallelized program, they can combine into how much it costs to send data from A to B.


# 6 - Speedup, efficiency and scalability 


Every parallel computation can be serialized:
- Steps S1-Sn need to be taken, where subset of steps si-sj can be evaluated simultaneously.
- The parallel patrs of a comutation cant be dependant on any particular order, thats what make them parallel.

Not every sequential computation can be parallelized (probably):
- Steps S1-Sn all need to be taken.
- The input data of every step Si contains an element from the ouput of its predecessor Si-1.
- This makes some computations inherently sequential.

Categories of computational problems:
- P: Can solve it efficiently. Polynomial time.
- NP: I can check the proposed solution efficiently. Easy to verify, even if not easy to find solution. P=NP? means does every problem with efficiently checkable solutions also have an efficient solving algorithm.
- NC: Can solve problem quickly using many processors.
- P-complete: Can solve it efficiently (P), but not yet found a very fast parallel solution, that would be a breakthrough. P=NC? means does every P problem have a very fast parallel solution. 

Research:
- On paper, we dont know if all computations can be parallelized or not (P=NC?).
- We know that simulating T steps of a von Neumann machine is P-Complete though. 
- Always at least one sequential dependency in any program.
- Parallelizing a program amounts to discriminating between the sequentially dependent and the parallelizable steps.

### Execution time

Total execution time:
- T is the sum of the time costs of all operations in the program.
- F is the fraction of sequential operations it requires.
- 1-f is the fraction of operations that can be parallelized.
- Ts is the time it takes to run all in sequence.
![[{C9313E53-F113-4152-BAD5-7E6651E1C0E3}.png]]
Parallel execution time:
- Assume the parallel operations are evenly distributed among p processors.
![[{02AB5AF1-FBEA-4BED-8D41-8A5CD3B248CE}.png]]
Speedup:
- Speedup of fast solution relative to the slow one. Eg. 4x.
![[{B4370E21-C833-4936-A051-ABF572E79BA2}.png]]


Comparing Ts and Tp:
![[{FC50D257-9EFF-44D0-A088-E30E46685E16}.png]]
- No sequential dependecies would lead to:
![[{72E1D5C8-0708-4BFB-A8A8-0845C0E198A8}.png]]
- Cant have this linear speedup, as f cant be exactly 0.

Amdahls law ( Speedup):
- If we had as many processors as we wanted, it would mean we can only speed up the program a maximum of 1/f. 
- Slight flaw: Argument is based on solving the same, fixed problem on any computer. Assumes constant serial time.
![[{EF93969B-23B3-44C8-8CE3-D3176E83DF3D}.png]]

Gustafsons law (Scaled speedup):
- If we increase processor count, and problem size, how much more work can we do (depending on fraction of parallel operations).
![[Screenshot 2026-09-28 at 13.18.38.png]]
Speedup vs scaled speedup:
- Speedup: I can do the same amount of work in 1/x time.
- Scaled speedup: I can do x times the work in the same amount of time.
- Parallel efficiency: Amount of speedup divided evenly among the processor count. Drops in practise with growing p.
![[Screenshot 2026-09-28 at 13.26.55.png|288]]

Modes of scalability:
- Strong scaling: how speedup changes with processor count.
- Weak scaling: how scaled speedup changes with processor count.

Quality vs. quantity:
- Horizontal scaling: Upgrade system with more of the same components you had from before. Improves the parallel part of execution.
- Vertical scaling: Upgrade components with more powerful units. Improves sequential part of program.

Theory vs. practise:
- We assume that the parallel part can always be evenly and easily distributed amongst any number of processor.
- Gustafson pretends we can grow the parallel workload without increasing the sequential.
- It means that sometimes, using \(p\) processors can make a program run more than \(p\) times faster than using one processor (superlinear speedup).

## 7 - The advection equation

Objectives:
- Numerically integrating various functions accounts for a lot of applications in parallel computing.

Advection and diffusion:
- Diffusion: tendency to level out.
- Advection: How to medium it is in carries it along when moving. 
- Spreading out from dense concentration to less concentrated. Eg.: Heat, gases, water pollution.
- Example: Heating apartment without a fan vs. with a fan next to heating source.

Advection terms:
- U: Amount of whatever is spreading out.
- t: time axis.
- x: space axis.
- du/dt: difference in u when time changes.
- du/dx: difference in u from left/right in space.
- v: how quickly the medium is moving, and therefore transporting some of the U in either direction. 

Equation:
- Integrating would give us a function U(t, x).
- du/dt tells us if we will find more U at this given point later/earlier in time, and du/dx tells us how the concentration moves through space.
![[Screenshot 2026-09-28 at 13.59.48.png|368]]
Taylor polynomial to solve f'(x) from f(x) and dx:
![[Screenshot 2026-09-28 at 14.27.08.png|604]]





![[Screenshot 2026-09-28 at 14.29.57.png]]

Expression for change in U in time:
![[Screenshot 2026-09-28 at 14.36.47.png|577]]
Advection equation looking forward in time, and left and right in space:
![[Screenshot 2026-09-28 at 14.57.46.png]]

Boundary conditions:
- Dirichlet: Outside points equal a constant.
- Neumann: Mirror inside points.
- Periodic: Outside points connect.


Small problem:
- Making small rounding errors for every time step.
- Replace one term on the right side adds some friction instead.
- New formula:

![[Screenshot 2026-09-28 at 16.44.57.png]]
Main stages of a simulation program:
- Initialize.
- Integrate with loop.
- Finalize.



## 8 - Concepts of MPI


What: 
- Multiple copies of the program are started through a launcher program that tracks how to make connections between them
- Single program multiple data (SPMD). Not flynn category, but programming style.
- Distributed memory.


Communicators:
- Communcation and parallel work is coordinated based on "Rank" which starts at 0 -> p-1, and world communicator "size".
- Can also divide world communicator into sub-communicators, with its own "rank" and "size.

Communication modes (blocking):
- Standard: Whatver mode is default. 
- Synchronized: Send-function will not return until reception is  acknowledged.
- Buffered: Explicitly manage the memory thats used for sending/receiving.
- Ready: Assume the receiver has already initiated the receive.


Collective operations:
- Operations every rank in communicator must call before completing.
- Broadcast: Distributing a value from one rank to all other.
- Scatter: Splitting large data sets into equal parts and distribute.
- Gather: Receiving a number of equal parts, and putting them back together into a large data set.
- Barrier: Makes all processes wait at the barrier.


Derived data types:
- MPI has a handful of built in data types: Integers, f loats, chars and so on.
- Can be combined into more elaborate structures.
- Lets you send structs, columns/rows, sub array and so on.


Parallel I/O:
- Common way to write/read is to have a master thread who organizes contents and writes/read the file.
- MPI has a feature to let ranks open and write to the same file in different parts, but only works if OS allows it.

Misc:
- MPI can do some one-sided communications as long as the receiver has a buffer for it.
- Its possible to receive from "anywhere".
- There are non-blocking collective operations.
- There is a performance profiling interface.

## 9 - Six function MPI

The six functions:
- `MPI_Init ( &argc, &argv );`
- `MPI_Comm_rank(MPI_COMM_WORLD, &rank);`
- `MPI_Comm_size(MPI_COMM_WORLD, &size);`
- `int MPI_Send(const void *buf, int count, MPI_Datatype datatype, int dest, int tag, MPI_Comm comm);`
- `MPI_Recv(const void *buf, int count, MPI_Datatype datatype, int src, int tag, MPI_Comm comm, MPI_Status *status)`
- `MPI_Finalize();`

## 10 -  Advection equation using six-function MPI


How to split domain:
- Divide problem size by rank count, then allocat seperate parts. Then you dont need to allocate full domain in each process, which saves memory.
- Later concatenate the domain.
- Can add extra boundary values if necessary.
- Every rank can get an array with everyones domain size in it. Local_size containg \[5, 5, 4 ,4]
- With this array can also obtain global index for each process.
![[{0D8CBFE2-54C9-4EB7-BA32-F8CA2325954E}.png]]

Concatenating results:
- Different ways:
	- Allocating an array with size of rank 0 array in rank 0, then writing the results from each rank.
	- Can let the ranks take turns opening and writing to the same file. Still sequential.
	- Can make each rank save its own file and then concatenate. 
	- Can let everyone write at the same time to different  areas of the file.

Border exchange:
- Halo: A subdomain + its "ghost points".
![[{C0835FC7-B58A-4B3F-9243-E0610F961FCC}.png]]

## 11 - Collective operations (MPI)


Barrier:
- `MPI_Barrier(MPI_COMM_WORLD);`
- Synchronization feature of sorts, but not memory fence.

Broadcast:
- `int MPI_Bcast (void *buffer, int count, MPI_Datatype datatype, int root, MPI_Comm communicator)`

Reduce:
- `MPI_Reduce(&x, &total, 1, MPI_INT, MPI_SUM, 0, MPI_COMM_WORLD);`
- Other operations: MPI_MAX, MPI_MIN, MPI_PROD.

All reduce:
- `MPI_Allreduce(&x, &total, 1, MPI_INT, MPI_SUM, MPI_COMM_WORLD);`


Scan:
- `MPI_Scan(&x, &running_total, 1, MPI_INT, MPI_SUM, MPI_COMM_WORLD);`
- Each rank gets the sum from rank 0 through itself, including its own value.
- Other operations: `MPI_MAX`, `MPI_MIN`, `MPI_PROD`.

Scatter:

- `MPI_Scatter(data, 1, MPI_INT, &x, 1, MPI_INT, 0, MPI_COMM_WORLD);`
- Rank 0 distributes its array `data`, giving one integer to each rank, stored in `x`.

Gather:

- `MPI_Gather(&x, 1, MPI_INT, results, 1, MPI_INT, 0, MPI_COMM_WORLD);`
- Collects one integer from each rank into `results` on rank 0, ordered by rank.

All gather:

- `MPI_Allgather(&x, 1, MPI_INT, results, 1, MPI_INT, MPI_COMM_WORLD);`
- Like gather, but every rank receives the complete array. No root argument.

All to all:

- `MPI_Alltoall(sendbuf, 1, MPI_INT, recvbuf, 1, MPI_INT, MPI_COMM_WORLD);`
- Each rank sends one integer to every rank: `sendbuf[j]` goes to rank `j`.
- `recvbuf[j]` holds the integer received from rank `j`. No root argument.


## 12 - Point to point communcation modes (MPI) 



Send and receive:
- For mutual exchanges, avoids deadlock.
```c
int MPI_Sendrecv (
	const void *sbuf, int scount, MPI_Datatype stype, int dest,
	void *rbuf, int rcount, MPI_Datatype rtype, int source,
	MPI_Comm communicator, MPI_Status *status
);
```


Communication modes:
- All blocking modes, meaning control doesnt return to caller before transmission can be guaranteed.

Standard mode:
- `MPI_Send`
- At liberty to do what is best on this machine and return control as soon as it can.

Synchronized mode:
- `MPI_Ssend`
- Same argument list.
- A bit slower, as call will not return to sender before receiver starts receiving.

Buffered mode:
- `MPI_Bsend`
- Lets you allocate the buffer yourself, so you can make it a one long contiguous memory range for sending many tiny messages.
```C
int buffer_size = n*sizeof(msgsize) + MPI_BSEND_OVERHEAD;
int *my_buffer = malloc ( buffer_size );
MPI_Buffer_attach ( my_buffer, buffer_size );

// ... MPI_Bsend

MPI_Buffer_detach ( &my_buffer, &buffer_size );
```

Ready mode:
- `MPI_Rsend`
- Has to be 100% sure the recveiving call has been made.


Non blocking communication:
- Very useful for overlapping communication with computation.
- An extra argument `MPI_Request *request`
- Returns immediatly.
- Frees program to do other stuff, then you can make sure the transfer has completed later.
- The modes are `MPI_Isend`, `MPI_Issend`, `MPI_Ibsend` and `MPI_Irsend`.
- Also: `MPI_Irecv`

```C
int MPI_Isend (
	const void *buffer,
	int count,
	MPI_Datatype type,
	int destination,
	int tag,
	MPI_Comm communicator,
	MPI_Request *request
);


// ... program
int MPI_Wait ( MPI_Request *req, MPI_Status *stat);
// can aslo put MPI_STATUS_IGNORE if it is not needed


// Can also make array to save these request
MPI_Request my_reqs[42];
// and wait for all
MPI_Waitall ( 42, my_reqs, MPI_STATUSES_IGNORE );

```


Persistent sending and receiving:

```C
int x;
MPI_Request req;

// Prepare once — on the sending rank
MPI_Send_init(&x, 1, MPI_INT, 1, 7, MPI_COMM_WORLD, &req);

for (int i = 0; i < 10; i++) {
    x = i;
    MPI_Start(&req);
    // Other work that does not modify x
    MPI_Wait(&req, MPI_STATUS_IGNORE);
}

MPI_Request_free(&req);

// On the receiving rank, use MPI_Recv_init instead:
// MPI_Recv_init(&x, 1, MPI_INT, 0, 7, MPI_COMM_WORLD, &req);
// Then use the same Start → Wait cycle before reading x.
```

```c
int x;
MPI_Request req;

// Prepare: receive one integer from rank 0, with tag 7
MPI_Recv_init(&x, 1, MPI_INT, 0, 7, MPI_COMM_WORLD, &req);

for (int i = 0; i < 10; i++) {
    MPI_Start(&req);                    // Start one receive
    MPI_Wait(&req, MPI_STATUS_IGNORE);  // Wait for its message
    printf("Received %d\n", x);         // Now safe to read x
}

MPI_Request_free(&req);
```


## 13 - Timing, scatter and gather



Timing:
```C
// Optionally you can use barrier here to isolate the section you want to time
//MPI_Barrier(MPI_COMM_WORLD);


double t_start = MPI_Wtime();

do_something_useful();

double t_end = MPI_Wtime();

printf ( “Something useful took %lf seconds!\n”, t_end – t_start );

// You will get p different timings
```

Approximate communication time:
- Sending size n message will be latency + inverse of bandwidth (seconds per byte).
- "Hockney model" or pingpong model.
- Hockneys experiment: Start clock, repeat a lot of iterations of; sending message a to b, and b to a, then stop clock, and divide time difference by 2, and number of messages. 
- Can extract latency and bandwidth by varying size of message and number of messages.
![[{EC37E60F-90B4-410B-A138-296791659F75}.png|275]]
Scatter:
- `MPI_Scatter` distributes domain to processes.

```c
// the four first elements are only needed in root.
// sendbuf must be p times the size of sendcount
int MPI_Scatter(
	const void *sendbuf, int sendcount, MPI_Datatype sendtype,
	void *recvbuf, int recvcount, MPI_Datatype recvtype,
	int root, MPI_Comm comm
);
```

Gather:
- `MPI_Gather` collects domain parts to root process.
- recvbuf has to be p times size of recvcount.

```C
int MPI_Gather(
const void *sendbuf, int sendcount, MPI_Datatype sendtype,
void *recvbuf, int recvcount, MPI recvtype, // only for root
int root, MPI_Comm comm
);

```



## 14 - Derived data types

Derived types:
- Can use derived types to be more elegant than packing.
- Combines some other types in a structure that describes their layout in memory.
- Derived types must be constructed and comitted to MPI for compiling and efficient representation, and then be used just as regular types.
- Consists of type signature tn and displacement dn.
- Displacement is memory offset compared to lower bound.
![[Screenshot 2026-10-09 at 17.45.49.png|606]]

Memory locations:
- MPI_Aint: A special integer type provided by MPI that is large enough to represent memory addresses.
- Displacements have this type.
- Wrapper for pointers.


Size of derived type:
- Size: Sum bytes required for the structure (example 6 bytes for 1 float and 2 chars).
- Extent: Sum bytes required for the structure if including spacing and gaps (example will be 9 bytes).
- Can increase extent manually and add padding. Example of two float in each struct with 4 bytes padding between.
![[Screenshot 2026-10-09 at 18.06.51.png]]

Resizing types:
```C
int MPI_Type_create_resized (
	MPI_Datatype old_type, // Type to start with
	MPI_Aint lower_bound, // New value for lower bound
	MPI_Aint extent, // New value for extent
	MIP_Datatype *new_type // Result comes out here
);

MPI_Datatype new_type;

MPI_Type_create_resized(
    MPI_INT64_T,
    0,
    8 * sizeof(int64_t),
    &new_type
);

MPI_Type_commit(&new_type);

// Sends data[0], data[8], data[16]
MPI_Send(data, 3, new_type, 1, 0, MPI_COMM_WORLD);

MPI_Type_free(&new_type);
```

MPI extent:
- Extent defines the distance in bytes between the starting positions of two consecutive instances of a datatype.
- Displacement defines where data is located within one instance of the datatype.
- Size is the number of bytes of actual data being sent, while extent can include gaps between elements.
- Example: A datatype contains two floats at offsets 0 and 8. Its default extent is 12 bytes (assuming 4-byte floats).
- Resizing the extent: Using MPI_Type_create_resized(), we can change the extent from 12 to 16 bytes without changing which floats belong to the datatype.
- Why is this useful? When sending multiple instances (count > 1), MPI uses the extent to determine where the next instance starts.
  - Extent = 12 → reads offsets 0, 8, 12, 20
  - Extent = 16 → reads offsets 0, 8, 16, 24
- Important: Changing extent does not change how much data is sent per instance or add padding to memory. It only changes the spacing between repeated instances.

Creating structured types:
```C
int MPI_Type_struct (
	int count, // How many parts do we have?
	int * array_of_blocklengths, // What are their block lengths?
	MPI_Aint *array_of_displacements, // What are their displacements?
	MPI_Datatype *array_of_types, // What are their types?
	MPI_Datatype *new_type // Output: a brand new type
);

int MPI_Commit_type ( MPI_Datatype *t );
// make the translation from MPI types into the native
//addressing mechanism of your computer


// in practise 
MPI_Datatype my_type;
MPI_Type_struct ( foo, bar, baz, &my_type);
MPI_Commit_type ( &my_type );
MPI_Send ( ptr, 2, my_type, dst, tag, MPI_COMM_WORLD )

struct Person {
    int age;
    float height;
};

struct Person people[2] = {
    {20, 1.80},
    {25, 1.75}
};

// Define the datatype
int block_lengths[2] = {1, 1};

MPI_Aint displacements[2] = {
    offsetof(struct Person, age),
    offsetof(struct Person, height)
};

MPI_Datatype types[2] = {MPI_INT, MPI_FLOAT};

MPI_Datatype person_type;

MPI_Type_struct(
    2,
    block_lengths,
    displacements,
    types,
    &person_type
);

MPI_Type_commit(&person_type);

MPI_Send(people, 2, person_type, dst, tag, MPI_COMM_WORLD);

```


Vector types:
- Useful when dealing with multidimetional arrays and more.
- Useful when collecting values with a common stride between.
- Consists of count, block length, common stride. 

```C
MPI_Datatype my_type;

// 5 blocks, 2 doubles per block, stride of 5 doubles
MPI_Type_vector(5, 2, 5, MPI_DOUBLE, &my_type);
MPI_Type_commit(&my_type);

// Send columns 0 and 1
MPI_Send(&ARRAY(0,0), 1, my_type, dst, tag, MPI_COMM_WORLD);

// Send columns 2 and 3
MPI_Send(&ARRAY(0,2), 1, my_type, dst, tag, MPI_COMM_WORLD);

MPI_Type_free(&my_type);
```

![[Screenshot 2026-10-12 at 14.07.55.png|221]]

Subarrays:

```C
double matrix[4][5] = {
    { 1,  2,  3,  4,  5},
    { 6,  7,  8,  9, 10},
    {11, 12, 13, 14, 15},
    {16, 17, 18, 19, 20}
};

MPI_Datatype my_type;

int sizes[2]    = {4, 5};  // Entire matrix: 4 rows, 5 columns
int subsizes[2] = {2, 3};  // Select 2 rows, 3 columns
int starts[2]   = {1, 1};  // Start at row 1, column 1

MPI_Type_create_subarray(
    2,
    sizes,
    subsizes,
    starts,
    MPI_ORDER_C, // C style order (row major), MPI_ORDER_FORTRAN for cmo
    MPI_DOUBLE,
    &my_type
);

MPI_Type_commit(&my_type);

// Send selected subarray
MPI_Send(&matrix[0][0], 1, my_type, dst, tag, MPI_COMM_WORLD);

MPI_Type_free(&my_type);
```


Other types:
```C
int MPI_Type_contiguous (int count, MPI_Datatype oldtype, MPI_Datatype *newtype);
// Block of memory

int MPI_Type_indexed (
int count, // Nr. of parts
int *block_lengths, // List of blocklengths for the parts
int *displacements, // List of their displacements
MPI_Datatype oldtype, // What kind of elements?
MPI_Datatype *newtype
);
// Similar to MPI_Type_struct just with all elements same type.

```

# 15 - Communicators (MPI)

Communicator:
- A set of ranks, with a size.
- Can be different structures.

Group:
- Set of ranks used to create a communicator.
```c
// int MPI_Comm_group ( MPI_Comm comm, MPI_Group *group );
//fetches the group of ranks in the communicator

// This gets us a group that contains all the ranks
MPI_Group everyone;
MPI_Comm_group ( MPI_COMM_WORLD, &everyone );

// Include
int keep[3] = {0, 2, 4};

MPI_Group A;
MPI_Group_incl(everyone, 3, keep, &A);

// Exclude
int remove[3] = {1, 3, 5};

MPI_Group evens;
MPI_Group_excl(everyone, 3, remove, &evens);

// Create another group example
int keep_B[3] = {2, 3, 5};

MPI_Group B;
MPI_Group_incl(everyone, 3, keep_B, &B);

// Now we have:
// A = [0, 2, 4]
// B = [2, 3, 5]

// Union
MPI_Group united;
MPI_Group_union(A, B, &united);

// Intersection
MPI_Group shared;
MPI_Group_intersection(A, B, &shared);

// Size
int size;
MPI_Group_size(A, &size);

// Create new communicator with the group
MPI_Comm subcomm;
MPI_Comm_create(MPI_COMM_WORLD, A, &subcomm);

```

Graphs:
- Can arrange ranks in a communicator into a directed graph, where each rank points at its neighbours.
- Heap: Parent = n/2, left = n\*2, right = n\*2 +1

Heap structure example :
```C
// Neighbours for ranks 0, 1, 2, 3, 4, 5, 6:
int edges[] = {1, 2,  0, 3, 4,  0, 5, 6,  1,  1,  2,  2};

// Cumulative neighbour counts:
int index[] = {2, 5, 8, 9, 10, 11, 12};

MPI_Comm tree;
MPI_Graph_create(MPI_COMM_WORLD, 7, index, edges, 0, &tree);


int rank, count;
MPI_Comm_rank(tree, &rank);

int neighbours[3]; // At most 3 neighbours in our binary tree

MPI_Graph_neighbors_count(tree, rank, &count);
MPI_Graph_neighbors(tree, rank, count, neighbours);
```



# 16 - Cartesian communicators and Parallel I/O (MPI)


### Cartesian communicators

- Special case of graph communicator.
- Left/right (1D), Up/Down(2D), in/out (3D).

```C
#include <mpi.h>
int main(int argc, char **argv)
{
    MPI_Init(&argc, &argv);

    // Get the total number of processes
    int size;
    MPI_Comm_size(MPI_COMM_WORLD, &size);

    // Choose a 2D process grid automatically: dims[0] = x, dims[1] = y
    int dims[2] = {0, 0};
    MPI_Dims_create(size, 2, dims);

    // No wraparound along either axis
    int periods[2] = {0, 0};

    // Allow MPI to assign different ranks in the new communicator
    int reorder = 1;

    // Create the Cartesian communicator
    MPI_Comm cart_comm;
    MPI_Cart_create(
        MPI_COMM_WORLD,  // Source communicator
        2,               // Number of dimensions
        dims,            // Number of processes along x and y
        periods,         // Wraparound settings for x and y
        reorder,         // Whether MPI may reorder ranks
        &cart_comm       // Output communicator
    );

    // Find this process's rank and coordinates in the Cartesian grid
    int rank;
    int coords[2];
    MPI_Comm_rank(cart_comm, &rank);
    MPI_Cart_coords(cart_comm, rank, 2, coords);
    // coords[0] = x, coords[1] = y

    // Find neighbouring ranks in cart_comm
    int left, right, down, up;

    //communicator, dimension, distance, source, destination
    MPI_Cart_shift(cart_comm, 0, 1, &left, &right);
    MPI_Cart_shift(cart_comm, 1, 1, &down, &up);

    // Use cart_comm and the neighbour ranks for communication here

    MPI_Comm_free(&cart_comm);
    MPI_Finalize();
    return 0;
}
```
    
### I/O

Sequential file I/O:
- Usually operating systems only provide system calls for:
	- Open files for reading/writing at the start.
	- Read/write the next n bytes.
	- Append n bytes.
	- <stdio.h> offers little random access.
- Even with random access, simultaneous writes to a shared storage device can become a bottleneck because the device has limited capacity to process them in parallel.

Parallel file systems:
- Data: the actual contents of the file, such as numbers from your simulation.
- Metadata: information describing the file, such as its name, directory, size, permissions, and how to locate its contents.
- The central idea is one logical file, with its contents distributed across storage devices for parallel access.

MPI_IO:
- All ranks can open the file simultaneously.
- View: Window where a rank can write without touching other ranks data.
- Wont actually get much speedup unless running on a machine with parallel disk arrays and the right file system.

Example use with indexing:
```c
#include <mpi.h>

int main(int argc, char **argv)
{
    MPI_Init(&argc, &argv);

    int rank;
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);

    // Declare an MPI file handle
    MPI_File file;

    // All processes open the same file
    MPI_File_open(
        MPI_COMM_WORLD,                     // Participating processes
        "results.bin",                      // File name
        MPI_MODE_CREATE | MPI_MODE_WRONLY,  // Create if missing; write only
        MPI_INFO_NULL,                      // No extra optimization hints
        &file                               // Store the file handle here
    );

    // Each process writes to a separate position
    MPI_Offset offset = (MPI_Offset)rank * sizeof(int);

    MPI_File_write_at_all(
        file,               // Open file handle
        offset,             // Position in bytes with the default file view
        &rank,              // Address of the value to write
        1,                  // Write one value
        MPI_INT,            // Value is an integer
        MPI_STATUS_IGNORE   // Ignore the returned status
    );

    // All processes close the file
    MPI_File_close(&file);

    MPI_Finalize();
    return 0;
}
```

Example with view:
```c
#include <mpi.h>

int main(int argc, char **argv)
{
    MPI_Init(&argc, &argv);

    int rank;
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);

    MPI_File file;
    MPI_File_open(
        MPI_COMM_WORLD,
        "results.bin",
        MPI_MODE_CREATE | MPI_MODE_WRONLY,
        MPI_INFO_NULL,
        &file
    );

    // Each process's view starts at a different byte position
    MPI_Offset displacement = (MPI_Offset)rank * sizeof(int);

    MPI_File_set_view(
        file,           // File handle
        displacement,   // Starting position in BYTES from file beginning
        MPI_INT,        // etype: unit used for offsets within this view
        MPI_INT,        // filetype: contiguous integers, with no gaps
        "native",       // Use the machine's native data representation
        MPI_INFO_NULL   // No extra optimization hints
    );

    // Write at the beginning of this process's view
    MPI_File_write_all(
        file,
        &rank,
        1,
        MPI_INT,
        MPI_STATUS_IGNORE
    );

    MPI_File_close(&file);
    MPI_Finalize();
    return 0;
}
```


