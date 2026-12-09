
## 1 - Trends and performance


### Computers and parallelism

What types of parallelism exist?
- Task level parallelism: Divide work into tasks that execute in parallel.
- Data level parallelism: Work can be diveded into same operation but on multiple sets of data.

Which sources of paralellism?
- Instruction level parallelism ILP: Independent instructions that can be executed in parallel (Can provide TLP and DLP).
- Vector processing (SIMD): Single instructions applied to multiple data elements, usually using multiple values in same registers. (DLP).
- Thread-level Parallelism (TLP): Software organized as different threads that can operate mostly in parallel. Either communcicating to eachother or dividing a domain. Can support DLP and TLP.
- Request-level Parallelism: Parallel request-response server systems. Can handle many users with multiple requests. Supports mostly TLP.
- Memory-level Parallelism: Processor memory requests (loads and stores) can be issued in parallel to hide some of the latency. Supports either by overlapping independent memory accesses

### Computer architecture

Describe how a C program is transformed into a representation that can be executed by a computer:
- The compiler translates the high-level C program into assembly, and the assembler encodes those instructions as the bits the processor executes.

Which three operations does a computer need to be able to perform to be capable of general computation?
- Arithmetic, Control: Conditional or unconditional, Memory access: Read or write to memory hierarchy.


### The quantatative approach

Explain the three principles of quantitative design:
1. Taking advantage of parallelism: Instructions, memory, threads, requests.
2. Leverage locality, both spatial and temporal.
3. Focus on the common case, optimize for the frequent instruction types and patterns. 

A program runs for 100 seconds and consists of two procedures A and B. It takes the computer 20 seconds to execute procedure A. Say that you implement a great optimization that doubles the performance of procedure A. How much does overall execution time improve?
- Only 10 seconds / 10 percent. Speedup of 1,11.

Your boss wants you to double the performance of the application of question 2 by optimizing only procedure A. How much must procedure A’s performance improve by to make this happen?
- Not possible, max performance increase is 1,25x when A takes 0 time.

### Measuring and Reasoning about Performance

A has an IPC of 1.5 on architecture A and an IPC of 1.75 on architecture B. Which architecture is faster and by how much?
- B is 16.66% faster than A. 

Computer A has a 2GHz clock frequency and uses 10s to execute benchmark X. The design goal of computer B is to get execution time down to 6s. We assume that the faster clock results in benchmark X requiring 20% more clock cycles. What does the clock frequency of Computer B need to be?
- Computer B needs to have a clock frequency of 4GHz.

Computer A has a cycle time of 250 pico-seconds and a CPI of 2.0 while Computer B has a cycle time of 500 pico seconds and a CPI of 1.2. Both computers have the same ISA and run the same application binary. Which computer is faster and by how much?
- Computer A is 1,2 times as fast as B, when measuring relative to B. A has 16% less execution time. 


## 2 - Instruction Set Architectures (ISAs)


### ISA Overview

Assume that you want to compare two values that are stored in memory and branch based on the result. How would you accomplish this in a (i) stack, (ii) accumulator, (iii) register-memory, and (iv) register-register ISA?
- Stack
```
PUSH [A]
PUSH [B]
CMP
BEQ label
```
- Accumulator
```
LOAD [A]
CMP [B]
BEQ label
```
- Register-memory
```
LOAD r1, [A]
CMP r1, [B]
BEQ label
```
- Register-register
```
LOAD r1, [A]
LOAD r2, [B]
BEQ r1, r2, label
```


What do you need to consider when choosing the number of registers for a load-store ISA?
- More registers let the compiler keep more intermediate values in registers, so it needs fewer loads and stores to spill and reload them.
- More registers also need larger register fields. Naming 16 registers takes 4 bits per operand, while naming 32 takes 5 bits. In a fixed-width instruction, that leaves fewer bits for other fields.
- A larger register file can also cost more area and power and take longer to access.
### Memory addressing

Explain the different addressing modes:
- Register: Use value in register.
- Immediate: Use the constant encoded in the instruction itself.
- Displacement: 	Add a constant offset to a base register.
- Register indirect: Use address in register.
- Indexed: Indexed is like displacement, except the offset comes from a second register.
- Direct: Direct means the instruction gives the memory address itself.
- Memory indirect: adds a second memory read
- Autoincrement: It adds or subtracts 4 from the address held in the register.
- Autodecrement: It adds or subtracts 4 from the address held in the register.
- Scaled: converts an element index into a byte offset, useful for arrays. 

Explain how a 32 bit immediate can be loaded into a register. Why is this sometimes more favorable than loading a constant from memory?
- lui sets the upper 20 bits and addi adds the signed lower 12 bits. If the lower 12 bits start with 1, increase the upper part by one to compensate for the negative addi immediate.
- Building the constant in the register avoids a separate data-memory load, which can save time if the load would miss in cache.

### Control flow

### Encoding and Compilers

Describe the trade-offs involved with choosing a fixed or variable length instruction format? How does hybrid instruction formats capture the best of both worlds?
- Fixed length
	- Pro: Instruction boundaries are predictable, which makes fetching and decoding simpler.
	- Con: Simple instructions take the same space as instructions with more operands or larger immediates.
- Variable length
	- Pro: Common instructions can be short, while more complex ones can use extra bytes. This improves code density.
	- Con: The CPU has to determine each instruction’s length to find where the next one starts, which complicates decoding.
- Hybrid
	- Pro: 	A small set of lengths gives compact encodings for common operations while keeping instruction lengths easy to identify.
	- Con: The decoder still has to distinguish the lengths, and short encodings have less room for register numbers and immediates.

Draw the overall structure of a compiler. Which properties should an ISA have to be a good compilation target?
- Regularity. Similar instructions follow consistent operand and addressing rules, so the compiler has fewer special cases to handle.
- Simple, reusable instructions. The compiler can combine operations like loads, adds, and shifts to implement many language constructs.
- Clear trade-offs. The compiler can choose between equivalent instruction sequences based on execution cost and code size.
- Support for compile-time constants. Immediates and constant offsets let the compiler encode values it already knows directly in instructions.


## 3 - Single cycle datapath and Pipelining:

#### Program dependences:

- The three types are data dependences through registers, data dependences through memory, and control dependences. Register and memory dependences can lead to read-after-write (RAW), write-after-read (WAR), and write-after-write (WAW) hazards. In the simple five-stage pipeline, memory accesses happen in program order, and register reads and writes already respect WAR and WAW ordering. Register RAW hazards need extra handling. A control hazard occurs when the CPU needs to fetch the next instruction before it knows the outcome of a branch.


#### Forwarding: 

- Forwarding sends a result directly from a later pipeline stage to the ALU input of a younger instruction. For example, if an add produces a result at the end of EX and the next instruction needs it, the ALU input mux selects the result from the EX/MEM pipeline register. This lets the younger instruction use the new value in its EX stage, even if it read the old value from the register file in ID.

#### Load-use hazard:

- A load produces its value at the end of MEM, too late for the next instruction to use it in EX in that same cycle. Stall for one cycle by holding the PC and IF/ID register and inserting a bubble into ID/EX. The load continues through MEM. On the next cycle, forward its value from MEM/WB to the younger instruction’s ALU input.

#### Always-not-taken prediction:

- Fetch from PC + 4 while the branch is being resolved. If the branch turns out to be taken at the end of EX, flush the two younger instructions in IF and ID and fetch from the branch target on the next cycle. That costs two cycles per misprediction. If \(f_b\) is the fraction of instructions that are branches and \(p_t\) is the fraction of branches that are taken, the CPI is \(1+2f_bp_t\), assuming no other stalls. A perfect predictor that supplies the correct target in time brings CPI to 1, giving a speedup of \(1+2f_bp_t\). The theoretical maximum is 3×, and the actual speedup depends on the branch frequency and taken rate.

## 4 - Out-of-order execution

#### What are the three key limitations of scalar pipelines?

- The scalar pipeline in Lecture 4 has three limits. First, unifying instruction types forces fast integer operations and slower operations to fit the same stage timing. Second, it can issue at most one instruction per cycle, so its maximum IPC is 1. Third, it issues in order, so a stalled instruction can hold up younger instructions even when they’re independent and ready.

#### What are the differences and similarities between interrupts and exceptions?

- An interrupt is typically an asynchronous event from outside the running instruction stream, such as a timer or I/O device. The CPU can stop fetching, drain the pipeline, and handle the interrupt at an instruction boundary. An exception is synchronous and caused by a particular instruction, such as a load that triggers a page fault. Both transfer control to a handler and save the architectural state needed to resume execution

#### How can you guarantee precise exceptions in a superscalar pipeline?

- For a precise fault, all older instructions have taken effect, and the faulting instruction and all younger instructions have yet to take effect. A superscalar processor can guarantee this by allowing instructions to finish execution out of order while making their effects official in program order. If an instruction faults, the CPU marks its ROB entry. When that entry reaches the head, the CPU handles the fault and discards the faulting instruction and younger work. A recoverable fault can then restart at the faulting instruction.

#### Explain the purpose and functionality of (i) the register renaming stage and (ii) the dispatch stage.

- Register renaming looks up the physical registers for an instruction’s source operands and allocates a fresh physical register for its destination. Separate physical slots for different writes remove WAR and WAW register dependences. RAW remains because the consumer still needs the producer’s value. Dispatch then puts the renamed instruction into an issue buffer and allocates a ROB entry, both in program order.

#### Explain the purpose and functionality of (i) the completion and retirement stages and (ii) the issue buffers and the reorder buffer.

- The issue buffer holds instructions waiting for operands and an available functional unit. A ready younger instruction can issue ahead of an older waiting one. The ROB tracks all dispatched instructions until they complete, and they leave its head in program order. In the lecture’s terminology, completion makes an instruction’s effect architectural. For a register instruction, completion and retirement coincide. A store completes when it moves from the store queue to the store buffer and retires when it writes to the memory hierarchy.

#### Explain how the register mapping before a certain instruction is recreated for an (i) exception and (ii) a mispredicted branch.

- For an exception, restore the mapping from just before the faulting instruction. Walk the ROB from youngest to oldest, using the saved previous mappings to undo the faulting instruction’s rename and all younger renames. For a mispredicted branch, restore the mapping from just after the branch. You can undo just the younger instructions’ renames the same way, or restore a checkpoint saved when the branch was renamed.


## 5 - Branch prediction



#### Explain how rule-based, program-based, and profile-based static branch prediction works.

- Rule based: Simple term for every branch instruction such as always taken, always not taken, forwared not taken with backwards taken and so on.
- Program based: The compiler looks at the code to collect data about which branches should be predicted taken and not taken, records as hints.
- Run an instrumented program on training inputs and count each branch’s outcomes. If a branch was taken 80 out of 100 times, the compiler recompiles the program with a taken hint for that branch (>50%).


#### What is the main advantage and the main disadvantage of static branch prediction compared to dynamic branch prediction? 

- Advantage: Static prediction needs less hardware. Each branch follows a fixed rule or compiler hint, so the CPU doesn’t need prediction counters that it updates at runtime.
- Disadvantage: A fixed prediction can’t adapt when the same branch behaves differently as the program runs.
- Example: Suppose one branch is taken 100 times, then not taken 100 times, and this pattern repeats. A static predictor picks one direction and gets 50% accuracy. After warm-up, a dynamic 2-bit saturating predictor misses the first two outcomes each time the direction changes, then gets the next 98 right. That’s about 98% accuracy.


#### Explain how a Branch Target Buffer (BTB) and a Return Address Stack (RAS) works.

- Branch Target Buffer (BTB). The BTB is a small cache that maps a branch instruction’s address to its predicted target address. During IF, the CPU looks up the current PC in the BTB while fetching the instruction.
- Return Address Stack (RAS). The RAS is a small hardware stack for predicting function returns. On a call, it pushes the address of the instruction after the call. On a return, it pops the top address and uses it as the predicted target.

#### Explain how the BTB and RAS can be integrated into the pipeline. How do we deal branch instructions that miss in the BTB?


- Pipeline integration. In IF, the BTB uses the current PC to look up a predicted branch target for the next fetch. The RAS pushes the address after a function call and pops it on return to predict where fetch should resume.
- BTB miss. IF fetches from PC + 4. In ID, the CPU can calculate a direct branch’s target from its offset. If the branch is predicted taken, fetch redirects there and discards the one sequential instruction. EX verifies the outcome, and the CPU can save the target in the BTB for next time.


#### Explain how we can support predicting across multiple branches.

- The CPU can predict branch B2 before branch B1 has resolved. It follows B1’s predicted path, encounters B2, and predicts that branch too. It gives each unresolved branch a tag and marks younger instructions with the tags they depend on. If B1 was predicted correctly, the CPU clears B1’s tag, while instructions after B2 can still be speculative. If B1 was mispredicted, the CPU discards the instructions on B1’s wrong path, including B2, and restarts fetch on B1’s correct path.


#### What happens in the ROB when (i) a branch is resolves and the prediction is found to be correct, and (ii) a branch resolves and the prediction was incorrect:

- Correct prediction. The ROB marks the branch finished, and the CPU clears that branch’s speculation tag from younger instructions. Those instructions stay in the ROB and can keep executing. The branch and the younger instructions still complete in program order.
- Incorrect prediction. The ROB keeps the branch and all older instructions, then discards the younger wrong-path entries and moves its tail back to just after the branch. The CPU restores the register mapping from just after the branch and redirects fetch to the correct path.




## 6 - The memory system

#### Consider a system with a two-level cache hierarchy where 90% of the accesses hit in the L1 and 60% of the accesses hit in the L2 cache. The L1 access latency is 1 clock cycle, the L2 access latency is 10 cycles, and the memory access latency is 100 clock cycles. What is the average memory latency?

100% \* 1 cycle + \* 10% \*  10 cycles + 4% \* 100 = 6 cycles

#### Assume that you need to partition a 32b memory address for a 4-way set associative 32KB L1 cache with 32B blocks. How many blocks does the cache contain? How many address bits are used for the tag, index, and block offset? What is the overall storage overhead of the tags?

Blocks: 32 times 1024/32 = 1024
Block offset: 32 bytes per block → 5 bits
Set index: 256 sets → 8 bits
Tag: 32 - 8 - 5 = 19 bits

#### Assume that a 4-way set associative cache is accessed by addresses A, B, C, and D (in the provided order) and that these accesses all map to the same set under LRU. What is the reuse order after access D? What will happen when access E arrives and maps to the same set as the previous accesses?

A will be kicked out du to being last accessed.


#### What are the three key advantages of implementing a non-blocking cache?

Hit under miss: Serve cache hits while an earlier miss is still pending.
Miss under miss: Start additional misses while earlier ones are pending, so their memory latencies can overlap.
Miss merging: Fetch a missing block once and use it to satisfy all pending requests for that block, saving memory bandwidth.


#### Explain how TLB is used to translate a virtual address to a physical address.

The TLB is a small cache of page-table entries. It speeds up translation in three steps:
1. Split virtual address into virtual page number and offset.
2. Use page number to look in the tlb for the current process. If hit, give physical page number and access permissions. On miss, look in page table, and cache in tlb.
3. Build the physical address by combining the physical page number with the same offset.

#### Explain how a virtually indexed, physically tagged cache reduces the latency of address translation and cache lookup. How does implementing this optimization constrain cache size and what can you do about it?

The cache uses the virtual address to select a set and starts reading that set while the TLB translates the address. Once translation finishes, the cache compares the physical tag with the tags in the selected set. This overlaps the set lookup with translation.

In a simple VIPT cache, the set index and block offset must both fit inside the page offset. Those bits survive translation, so two virtual addresses that refer to the same physical block select the same set. That limits the cache to one page’s worth of data per way. Max cache capacity = page size \* number of ways


## 7 - The interval model

#### Name the three main evaluation methods within computer architecture

Analytical modeling, simulation, experiments on hardware.

#### What are their main strengths and weaknesses

Analytical modeling:
- Pro: Fast and cheap, makes it possible to try out a range of designs.
- Con: Simplifying assumptions can miss important interactions

Simulation:
- Pro: 	Can model interactions between hardware units and collect detailed measurements before the hardware exists.
- Con: Accuracy depends on the simulator. It can be hard to validate against real hardware across many designs.

Hardware: 
- Pro: Measure the actual implementation, including details a model might miss.
- Con: New hardware is expensive to build, and experiments can be hard to control, reproduce, and interpret.

#### What do we mean when we say that a processor is balanced?

A balanced processor has a large enough instruction window to find independent work and enough execution units to keep up with the front end. When there are no miss events, it can sustain close to its maximum IPC.


#### Is lack of Instruction Level Parallelism a limiting factor of out-of-order processor performance?

A balanced out-of-order processor has a large enough instruction window and enough execution units to find and run independent instructions close to its maximum IPC between miss events.

The model attributes most of the lost throughput to branch mispredictions, instruction-cache misses, and long data-cache misses that cannot overlap.


#### Explain how an instruction cache miss affects performance, and how long does dispatch stall for?

An instruction-cache miss stalls fetch while the missing block is retrieved. Dispatch can keep going for a few cycles using instructions already in the front end. Once those run out, dispatch stalls until the block arrives and the front end refills.

In the interval model, dispatch stalls for approximately the cache miss latency. For example, if the miss takes 20 cycles and the front end takes 4 cycles to drain and refill, dispatch starts stalling at cycle 4 and resumes at cycle 24. That’s 20 stalled cycles. The initial drain and the later refill roughly cancel out.


#### Explain how a branch misprediction affects performance , and how long does dispatch stall for?

A branch misprediction costs approximately branch resolution time + front-end refill time in the interval model.
- Resolution time: From when the branch enters the instruction window until it executes. Dispatch may continue during this time, but it’s sending in wrong-path instructions that will be discarded.
- Refill time: Once the branch resolves, the CPU squashes the wrong path and redirects fetch. Dispatch then waits for the first correct-path instructions to pass through the front end and reach the window.



#### Explain how Memory Level Parallelism (MLP) is beneficial for performance. How long does dispatch stall for? Compare the length of the dispatch stall and the total memory latency (i.e., the sum of the latencies of all requests). What can you conclude from this comparison?

Memory-level parallelism (MLP) lets several independent cache misses be outstanding at once. Their memory waits can overlap, so later loads can already be on their way back while the oldest load is still waiting.

Dispatch stalls once the instruction window fills behind a miss that blocks completion at the head of the ROB. Dispatch can resume when that load returns and completion frees entries. For example, if two 100-cycle misses overlap fully and the window fills 10 cycles after they start, dispatch stalls for roughly 90 cycles. The sum of the two request latencies is 200 cycles.

The conclusion is that adding up request latencies overestimates the stall when misses overlap. The interval model charges roughly one miss latency for a group of fully overlapping, equal-latency misses.


## 8 - Microarchitectural design options


### Scoreboard
#### Explain how a scoreboard deals with RAW, WAR, and WAW hazards.

Hazard handling. For WAW, the scoreboard blocks Issue while an older instruction is still writing the same destination register. For RAW, it blocks Operand Fetch until the older instruction supplies the needed value. For WAR, it blocks Writeback until any older instruction that needs the old register value has read it.


#### Explain how a scoreboard can be used to implement precise exceptions. 

Require architectural writeback in program order. A younger instruction can finish early, but its result waits in a functional-unit pipeline register. If an older instruction faults, the CPU can discard the younger results and give the handler the state from just before the fault. The lecture also requires in-order issue within each functional unit so a younger instruction holding a result cannot block an older one from using that unit.


### In-order versus out-of-order
#### What are the key advantages of an in-order microarchitecture relative to an out-of-order architecture?

In-order advantages. More of the scheduling is left to the compiler, so the hardware can be simpler, smaller, and lower-power. Simpler hardware can also allow a higher clock frequency.
#### What are the key reasons why out-of-order processors outperform in-order processors?

Why out-of-order can be faster. An in-order core can stall behind one instruction waiting for an operand. An out-of-order core can execute younger, independent instructions during that wait. This exploits more ILP, hides some execution and cache-access latency, and can overlap independent cache misses through MLP.
### Load slice
#### What is a dependency chain?
A sequence in which each instruction needs a result from an earlier one.


#### How can register renaming be used to simplify instruction scheduling in a scoreboard-based architecture?

Give each destination write a fresh physical register. This removes WAR and WAW, so Issue and Operand Fetch can be combined. The scoreboard can issue an instruction when its operands are ready and its functional unit is free.
#### What are the overheads of adding register renaming in such an architecture?

The core needs more physical registers and logic to maintain the register mappings, allocate and free registers, and track which version becomes architectural. This adds area and register-management complexity.
#### Which instruction pattern does the Load Slice Core optimize for?

The Load Slice Core targets loops where loads and their address-generating instructions (AGIs) from later iterations can run ahead of older computation. Loads and AGIs go to the Bypass queue (B), other instructions go to queue A, and stores go to both to preserve memory ordering. Each queue executes in order, and instructions can go out of order across the two queues.

#### What are the costs of the Load Slice Core compared to an in-order core and an out-of-order core?

Compared with a basic in-order core, it adds register renaming, a bypass queue, and tables and logic to identify load slices. Compared with a fully out-of-order core, its scheduling hardware is simpler because it can consider the heads of the two queues. A ready instruction can still get stuck behind an older instruction in its own queue.

#### What are the benefits of the Load Slice Core compared to an in-order core and an out-of-order core?

Compared with an in-order core, it starts loads sooner and overlaps more memory requests, reducing stalls. Compared with a fully out-of-order core, it can capture much of that memory-level parallelism with less scheduling hardware, especially in loops where memory latency dominates.