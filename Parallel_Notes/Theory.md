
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

Approximate communication time:
- Sending size n message will be latency + inverse of bandwidth (seconds per byte).
- "Hockney model" or pingpong model.
- Hockneys experiment: Start clock, repeat a lot of iterations of; sending message a to b, and b to a, then stop clock, and divide time difference by 2, and number of messages. 
- Can extract latency and bandwidth by varying size of message and number of messages.
![[{EC37E60F-90B4-410B-A138-296791659F75}.png|275]]


GPU history:
- Display adapter → Hardware acceleration → Programmable shaders → General-purpose GPU.
- GPUs evolved from displaying images to performing massive parallel computations.
- The need for flexible graphics programming eventually enabled modern GPU computing.


GPU example specs (5090):
- 21760 cores total.
- 170 SMs (streaming multiprocessors).
- SMs contain each (4 partitions with 32 cores) 128  Cuda cores.
- 16 resident threads per core.
- 512 registers per core. 
- Gives 32 registers per thread.


GPU memory system:
- GPU has shared L2 cache.
- Each SM has its own L1 cache and, and each partition has seperate instruction cache.
- VRAM: Bandwidth optimized GDDR. Latency is bad and 1000s of threads trying to access all the time. Solution: Fast and often context switching.


Similarities CPU / GPU:
- Superscalar architecture.
- General purpose processor cores.
- Out-of-order execution.

Warps:
- Each induvidual thread is executed in order.
- Threads are executed in groups of 32, with the same instructions. This makes it only need one decode for 32 threads.
- Single Instruction Multiple Threads (SIMT).


Thread divergence:
- All threads in a warp must participate in the same branch path, for example in loops or if statements. Doesnt have to execute instruction, but cant do anything else either. 


Thread hierarchy:
- Grid: Three dimentional grid, gridDim.x, gridDim.y and gridDim.z.
- For example one thread per pixel in an image.
- Block: Chunk of the grid that can fit within an SM; blockDim.x, blockDim.y and blockDim.z.
- Blocks should be dimentioned so that they contain multiples of 32 threads (n warps), and to fit as many warps as possible on the SM. 
- For example: A sm that supports 48 warps, can have 4 block with 12 warps each (384 threads).
- Block queue: Queue of block created after kernel is lauched. Blocks run until all threads/warps within are finished.
![[Screenshot 2026-11-09 at 13.31.46.png]]

Occupancy:
- Useful execution slots / total execution slots.


Barrier:
- `_syncthreads();`
- Barrier for all threads/warps in block.
- `__syncwarp()` syncs threads within one warp.


Shared memory:
- Each SM has its own L1 Cache (upto 100 KB).
- `__shared__ int blockBuffer[20];` creates array of 20 integers in shared memory in the same SM.
- Can be accessed within the block.
- Atomics: Only mechanism for avoiding race conditions is atomic instructions


Kernel variables:
- `threadIdx.x` thread index inside block
- `blockIdx.x` block index inside grid
- `blockDim.x` How many threads are in each block
- `gridDim.x` How many blocks are in the grid


Typical SM limits:
- Threads per block. A block must stay within the GPU’s maximum block size.
- Resident blocks and warps per SM. An SM can hold only so many blocks and warps at once, including warps waiting for memory.
- Registers. The kernel uses some number of registers per thread. The more registers each thread needs, the fewer blocks may fit in the SM’s register budget.
- Shared memory. Each block reserves its own shared memory. Larger allocations can leave room for fewer blocks on the same SM.


Block size tradeoffs:
- Larger blocks: More cooperative ability between threads, better reuse of shared memory.
- Smaller blocks: Less waiting for all warps in block to finish, may but not always improve occupancy by allowing more warps to to fit in execution.


Cooperative groups:
- Partitions threads in blocks and warps and partitions them into groups that can work together.
- Most collaboration stems from communication between threads in the same warp being cheap.



Cooperative group types:
- Coalsced group: the threads in the current warp, that are currently executing.
- Block group: a group with all threads in the current block.
- Grid group: A group of all threads in a grid.
- Cluster group: Union of multiple thread blocks, unavailable to consumers. 


Cooperative groups:
- num_threads() and thread_rank() are thin abstractions over threadIdx, blockDim, blockIdx, and gridDim.
- Advantages of groups: group partitioning, selective synchronization and somewhat simplified warp communication.
- Must contain thread count that is power of 2.
- Members of groups do not change.
- Need groups to sync in branch.


Memory (coalesced memory reads):
- Cache lines in GPU: usually 128 bytes per line (32 threads 4 bytes each).
- Memory allocated with cudaMalloc() is always aligned so byte 0 is the start of a cache line.
- If needing a single byte from VRAM, the 128 byte region is loaded into L2/L1 cache.
- Coalesced memory reads: Threads read sequential memory so that we require less fetched cache lines, better bandwidth utilization and more optimized cache use. 



Memory (atomic write contention):
- When multiple threads are working with the same atomic variable, their operations become serialized. 
- Solution: Do seperate calculations then a single thread do the atomic operation (reduction).


Struct of arrays:
- Instead of storing each struct sequentially in memory in an array, store an array of each struct property, for better read sequences.


Memory tips:
- Vectorized loads: If struct/datatype is exactly 4, 8 or 16 bytes, the memory system guarantees your data is loaded in one operation. So if your struct is 4 floats and you need all 4 properties per struct, you dont need struct of arrays.
- Using smaller data types: Less data to through the memory system reduces load on it, eg. short instead of int.


Thread divergence:
- This happens when threads inside the same warp take different execution paths, such as loops or if statements, leading to inactive lanes.
- Solution: Try to arrange warps so that each thread in a warp perform the same work/path.

Register spilling:
-  Temporarily write som register values to memory.
- Upside: More threads can run simultaneously.
- Downside: More memory transactions.
- The compiler will spill registers when it believes it will improve overall performance.
- How to resolve: Consider recomputing values if doing so is cheaper than memory fetch. Also can cut fields from structs that are not realted to the kernel.


PCIe bandwidth:
 - PCIe is bus for moving data between RAM and VRAM (cpu / gpu).
- Very slow compared to other memory buses.
- Avoid passing to much data back and forth.


Misc performance pitfalls:
- Dont use double: All double operations are emulated in software on most cards, only supported in hardware on enterprise GPUs.


Shuffle shenanigans:
- Exchanges of values within a single warp.
- Each thread provides one value.
- Each thread reads a value provied by one of the threads.
- Threads must be in same block.
- They must also be in same warp or cooperative group with max 32 threads.
- Cheap instruction (1 cycle).

```c++
T __shfl_sync(unsigned mask, T var, int srcLane);

// mask is 32 bit hex mask of what lanes participating. Eg. 0xFFFFFFFF or FULL_MASK for all threads.

// var is the calling threads contribution.

// which lanes contribution this thread wants


// --- Four variants ---

//Read from any thread (index specified by srcLane):
T __shfl_sync(unsigned mask, T var, int srcLane);

//Read from thread (laneid – delta):
T __shfl_up_sync(unsigned mask, T var, unsigned int delta);

//Read from thread (laneid + delta):
T __shfl_down_sync(unsigned mask, T var, unsigned int delta);

//Read from thread (laneid XOR laneMask):
T __shfl_xor_sync(unsigned mask, T var, int laneMask);

```

Shuffle instructions with lanemask = 16, 8, 4, 2 ,1:
![[{0E041D4D-C1EA-494C-AF7F-A81D268A76FB} 1.png]]
![[{3AE9BA68-7FEF-45C0-B58D-F72D4B1AE220}.png]]
Sum off all threads value in a warp, sum in each thread:
![[{610B516A-7923-405B-9219-ACC8CA062275}.png]]
Shuffle misc:
- If the mask says a thread will call that shuffle, it must call it either in same or different branch.
- If a thread executes shuffle but not in the mask, the results are undefined.


Broadcasting:
![[{BBA94FBD-0B90-416B-B249-EB4348A93462}.png]]
Bandwidth saving:
![[{9C9C01E3-C12C-4631-BAEC-4BBA7C90AB1C}.png]]
![[{B468F9CC-0BD1-4DED-AE12-68BB7E0D3F76}.png]]

Broadcast + bandwidth saving:
![[{F6BC8559-B3DB-4D5C-8610-51A892A7B1C5}.png]] 


Warp voting:

![[{0D6C8522-4FC6-478F-9CA0-78A53726B152}.png]]

Warp voting example use cases:
![[{F5C15E0F-A27F-427B-BE7C-5A181AD974B1}.png]]
![[{F6AE56C8-98DC-4EB2-921C-5030446C76E5}.png]]
Warp reductions:
- Reduction support in hardware, added in RTX 3000 series cards.
- Integers only, if float use XOR reduction mode from before.

![[{41FCA0D1-04F8-4BE7-B8D8-24D56904C354}.png]]

 Thread cooperation:
![[{987BE944-18B0-48CA-BAB4-3AF71DFECF33}.png]]

### Cuda built in types:

- Also supports 16-bit float, half precision.
```c++
#include <cuda_fp16.h>

__half x = __float2half(1.5f); // Convert float to half
float y = __half2float(x);    // Convert back to float

// Pack two floats into each half2.
__half2 a = __floats2half2_rn(1.0f, 2.0f);
__half2 b = __floats2half2_rn(10.0f, 20.0f);

// Add corresponding components.
__half2 c = __hadd2(a, b);

// Convert the result to two ordinary floats.
float2 result = __half22float2(c);

// result.x == 11.0f
// result.y == 22.0f
```
![[{FDE73759-6D2F-4B80-9641-5387BE5C2839}.png]]
```c++
float3 position = make_float3(1.5f, 2.0f, 7.0f);

position.x;  // 1.5
position.y;  // 2.0
position.z;  // 7.0
```


### Misc Functions:
- Either very efficient of hardware implemented.
```c++
// Compute the sum of absolute differences: |x – y| + z
unsigned int __sad(int x, int y, int z);


// Compute the average of two integers
// Guaranteed to not overflow
unsigned int __uhadd(unsigned int x, unsigned int y);

// --float--

// The remainder of a/b
float remainder(float a, float b);

// Computes sqrt(a*a + b*b + c*c)
float norm3df(float a, float b, float c);

// Calculate a x y + z
// Useful because it only rounds at the end
float ___fmaf_rz(float a, float y, float z);



// --- bit ops ---

// Find the index with the first bit set to 1
int __ffs(int x);


// Count leading zeroes (starting from the least significant bit)
int __clz(int x);


// Find the position of the {offset}th bit set to 1
// Counting starts at index base
unsigned int __fns(unsigned int x, unsigned int base, int offset);

```


