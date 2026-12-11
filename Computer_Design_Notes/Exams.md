

## 2025

### 1
Factor of 3

### 2

All true

### 3

Pipelining reduces the clocks per instructions (CPI), hence execution time is also reduced

### 4

Write through

### 5

Pipelined

### 6
All true

### 7
Analytical modelling

### 8

All true

### 9

A biased profiler can NOT use statistical sampling to be more accurate.



### 10

Commit




### 11

a:
I3 has a true dependency to I1

I3 has a true dependency to I2

I4 as a true dependency to I3

I4 has a true dependency to I1

I5 has a true dependency to I4

I5 has a true dependency to I3

I4 has a output dependency to I2

I4 has a anti dependency to I3

I4 has a anti dependency to I1

I2 has a anti dependency to I1


b:
I3 has a true dependency to I1

I3 has a true dependency to I2

I4 as a true dependency to I3

I4 has a true dependency to I1

I5 has a true dependency to I4

I5 has a true dependency to I3

### 12

Decode: In order
Register rename: in order
Issue: Out of order:
Execution: Out of order.
Completion: In order



### 13

Yes, an instruction can reach the head of ROB without having finished its execution. Consider a long latency load that misses in the last level cache. It can take more than a hundred cycles before it gets its data from memory. While the load is waiting for data, it is likely that all the older instructions complete and leave the ROB, thus load reaches the head of ROB but without having
finished its execution.
Other examples: First instruction of a program entering an empty ROB. 
### 14

Direct mapped cache:
0x34 miss
0x74 miss
0x30 miss
0x10 miss
0x37 hit
0x70 miss
0x16 hit
0x34 miss
0x10 hit 
0x77 miss


2 way set assosiative cache:
0x34 miss
0x74 miss
0x30 hit
0x10  miss
0x37 hit 
0x70 miss
0x16 miss
0x34  miss
0x10 hit
0x77  miss

### 15

Temporal locality: Instructions and data used recently have a higher chance of being used close in time. For instructions this is usually the case due to loops using the a lot of same instructions in each loop iteration. For data this is usually the case because of loop iteration counter, and other loop variables (eg. constant variable used in each iteration).

Spatial locality means data and instructions close in memory are accessed close together in time. For instructions this is due to the fact  that instructions are often fetched in order, except for when the instructions is a branch, jump or return instruction. For data this is usually the case when working with arrays, or local variables stored close in a stack frame.  

### 16

Page offset: 11 bits

Physical page number: 1gb/2kb = 19 bits





















## 2024

### 1

Number of pipelines

### 2

Direct mapped do not need replacement policy


### 3

All? 


### 4

TLB hit -> cache miss -> memory

### 5

Pipeline

### 6

L1 instruction cache

### 7

LSC exploits more memory level parallelism (MLP).

### 8

Magnetic disc


### 9

Three principles of quantatative design:
- Exploit parallelity: Use different levels of paralellism to increase performance for independent tasks. This can be thread level parallelism (multiple cores running different threads/processes), instruction level parallelism (out of order execution with multiple functional units), Memory level parallism (decreasing memory waiting times by overlapping stores and loads), data level parallelism (Vector instructions / SIMD) and more.
- Leveraging locality, both in instructions and data. Temporal locality means instructions and data that have been used recently have a higher chance of being used again within a short time frame. Spatial locality is that instructions and data next to each other in memory are often used after eachother. 
- Common case optimizations: Instructions used often should be optimized for, such that we can improve overall performance by focusing on the instructions and patterns most used. 



### 10


TIME = InstructionCount \* CPI \* Clockperiod

10s = 1 000 000  \* CPI  \*  1/2 000 000 hz
CPI = (10s \*2 000 000) / 1000 000 inst = 20



### 11


Register rename: Allocates an available physical register for the output register, and looks up the current corresponding physical registers for the input. Separate physical slots let old and new versions of the same architectural register coexist, removing WAR (anti-dependences) and WAW (output dependences). RAW remains because the reader still needs the value produced by an earlier instruction. The CPU has more physical registers than the architectural registers visible to software so it can hold those multiple versions.


Operand fetch?: Reads source values that are already ready. For a value that hasn’t been produced yet (an older instruction writing to this architectural register of instruction), the instruction carries the physical register tag it’s waiting for, such as P21

Dispatch: Dispatch inserts instructions into the issue buffer of the appropriate functional unit and the reorder buffer in program order. It is hence the last in-order stage of the front-end.

Issue buffer: Issue buffers contain instructions that are ready to execute. They sit in the issue buffer from they are dispatched until their operands are ready. Then they are issued and eventually complete execution.


Reorder buffer: Tracks every instruction from dispatch to completion. New entries go at the tail. The head holds the oldest instruction. If it’s still waiting, younger instructions can finish executing but must wait to complete. A fault recorded in the ROB is handled when the faulting instruction reaches the head. The purpose is to enable in-order instruction completion.


Store queue:
Tracks stores before completion, holding their address and data once available. A wrong-path store can still be discarded here. 

Store buffer:
Holds completed stores until their writes can go to the memory hierarchy.


Complete: The instruction leaves the head of the ROB and its effect becomes official. For a register write, the new physical register becomes the committed home of the result, and the old physical register can be freed. A store completes by moving from the store queue to the store buffer.

Retire: In Lecture 4’s terminology, a store retires when it writes to the memory hierarchy and leaves the store buffer. For other instructions, completion and retirement happen togethe


### 12

1. A non branch instruction makes the IF fetch from PC+4 (assuming 32 bit instruction format). 
2. Conditional branch instructions: For a conditional branch instruction, the branch direction predictor predicts whether the branch will be taken or not. In case of a not-taken prediction, the PC is incremented by 4 to point to the sequentially next instruction. In case of a taken prediction, the branch target buffer provides the target address for the PC. If there is a miss in the branch target buffer, the PC is incremented to the sequentially next instruction by adding 4.
3. Call instruction: Call instructions are always taken, so there is no need to consult the branch direction predictor. The branch target buffer provides the target address for the PC. Further, branch PC + 4 is written to the return address stack, which will be used by the corresponding return instruction.
4. Return instruction: Return instructions are also always taken, so there is no need to consult the branch direction predictor. The target address is popped from the return address stack where the corresponding call pushed the correct return address.

The instruction type can be stored in branch target buffer along with the target address. When the branch target buffer is indexed with the PC, a hit would indicate that the PC corresponds to a branch instruction. The branch target buffer entry would provide the branch type (i.e., conditional, call, return, etc.) and the target address (except for return instructions)
### 13

1:
Offset = 6 bits (64 byte blocks)

32 KB / 16 = 2 KB (16 ways in a set)
2 KB / 64B = 32 (number of sets). 
Index = 5 bits

Tag = 21 bits. 

2:
21 bits \* (32KB/64B) lines = 21* 512 bits = 10752 bits = 1344 bytes.


























## 2023

### 1

- Instruction-level parallelism → pipelining overlaps stages of different instructions.
- Data-level parallelism → SIMD applies one operation to multiple data elements.
- Task-level parallelism → multiple cores or SMT run tasks concurrently.
- Thread-level parallelism → Simultaneous multithreading (SMT) lets one core issue instructions from multiple software threads in the same cycle.
- Request-level parallelism → Multiple cores or hardware threads let a server handle different requests concurrently, such as two web requests from different users.
- Memory-level parallelism (MLP) → A non-blocking cache with multiple MSHRs lets several cache misses be outstanding at once, so their waits can overlap.

### 2

a: Register indirect
b: Absolute
c: Immediate
d: Displacement


### 3

![[{AEE568F3-6320-4979-9C8D-0B9D983D506C}.png]]
IF: Responsible for keeping track of the PC and selecting the correct instruction from
instruction memory.
ID: Responsible for decoding fetched instructions, hosting the register file, and sign
extending any immediate value.
EX: Responsible for actually doing the actual computation. Has the necessary functional
unit to support all instructions present in the ISA.
MEM: Responsible for accessing memory.
WB: Responsible for writing results back to the register file

To ensure no bubbles from RAW dependencies data may need to be sourced/forwarded from the EX/MEM barrier, the MEM/WB barrier, or the register file. This should be done in the order previously listed to ensure that the most up to date result is always used.


### 4

![[{1B4B29D7-35DA-4668-B901-BACFEC2F832A}.png]]

### 5

#### a
Static branch predictors used fixed function logic, where the branch will always be predicted in a certain pattern. This can be very useful to cheaply predict an extremely well understood or biased branch, such as a loop trip counter. Dynamic branch predictors are useful when the direction of a branch changes overtime. If for instance a branch went
different directions depending on the iterator value of a loop, then a dynamic predictor with some kind of history should be able to easily track this pattern.

#### b
The RAS is a kind of branch target predictor used to predict the addresses for where to jump to when returning from function calls. It works by pushing addresses into a circular buffer when called and popping them when returned. Can be very useful if many function
calls are happening, such as with recursion.

#### c
Deep pipelines are nice, because the allow greater ILP, and higher frequencies. However, large pipelines also tend of high greater mispredict penalties are a larger number of instruction may be incorrectly fetched and then partially executed. This leads to more
expensive rollback if a mispredict happens.


#### d
A 2-bit branch predictor may have a very hard time with a branch that is perfectly balanced, but yoyos each direction on every instruction. A simple example of this would be a program that branches based on whether or not a loop iterator is even or odd. If this is the case then the 2-bit predictor could become mis-trained the wrong direction on each loop iteration such that the next one is always incorrect.

### 6

#### a
Caches can be made non-blocking by the implementation of MSHRs.
#### b
MSHRs enable caches to service hits when misses are resolved, can handle multiple misses at once based on the MSHR count, and all concurrent requests to the same cache block to be merged.
#### c
Adding MSHRs is expensive because they are content addressable memories. Each additional MSHR in a design requires an increasingly large number of comparators so that all MSHRs may be search concurrently.


### 7
![[{FBD620F4-FE5B-44D2-AD0F-1B5BAF1827B1}.png]]
For the interval analysis of branch mispredict initially IPC is at its max. Once a mispredict occurs, IPC appears to not drop right away as instructions are still being dispatched along the incorrect path. Once the branch has been resolved IPC drops immediately and then does not recover until the front-end fills again. The total cost of the mispredicted branch is the number of cycles instructions were dispatched for until the branch resovled, plus the amount of cycles to refill the front end.
### 8
#### a
Scoreboarding assumes that there is no register rename present.
#### b
Now that there is no register rename there are WAW and WAR hazards that must be dealt with.
#### c
WAW is taken care of in the issue stage. Instructions are only allowed to issue if the required functional unit is available AND no active instruction has the same destination register. WAR is taken care of in writeback, where writing is delayed if there is a previous
instruction that has not fetched its operand yet.

## 2022

### 1a

![[{162FF584-2265-4CE0-83C2-C39BFA124464}.png]]

- Add: Selects either register+register or register+imm input. No read or write to memory. No branch/jump. Register write is true, alu operation selected is addition. Write register is the RD of instruction. 
- Load: Input is register with address + offset. Alu op is addition, that calculates address. Memwrite is false and memread is true, which reads data from that location into destination register (regwrite is true).
- Branch equal: Input is PC and immediate offset, alu computes branch target, and is available to the IF. The two register values are routed to a comparator which sets branch signal taken or not. 


### 1b

```
lw x1, 8(x2)
add x2, x1, x1
```


Add a hazard detection unit that checks whether a load in EX writes a register used by the instruction in ID. If it does, hold the PC and IF/ID for one cycle and insert a bubble into ID/EX. The load continues to MEM. One cycle later, the add enters EX and gets the loaded value forwarded from MEM/WB.


### 2

![[{6BCC6AF0-02DF-46E5-8FC4-38BEAA99FD84}.png]]
1. Fetch. Fetch reads instructions from instruction memory at the current PC and supplies them to the front end. For 32-bit instructions, PC + 4 is the next sequential address. The branch predictor guesses whether a conditional branch is taken. If it predicts taken and the BTB hits, the next fetch uses the BTB’s target. On a BTB miss, the lecture’s pipeline initially fetches from PC + 4.
2. Register Rename. The CPU looks up the current physical register for each source and allocates a fresh physical register for each destination write. Separate physical slots let old and new versions of the same architectural register coexist, removing WAR (anti-dependences) and WAW (output dependences). RAW remains because the reader still needs the value produced by an earlier instruction. The CPU has more physical registers than the architectural registers visible to software so it can hold those multiple versions.
3. Dispatch: Puts each instruction in the issue buffer corresponding to the correct funtional unit, and makes an entry for the instruction in reorder buffer.
4. Issue buffer and functional units: Issue buffers contain instructions that are ready to execute. Instructions sit in the issue buffer from they are dispatched until their operands are ready. The results of completed instructions are broadcast to all issue buffers (either using tags or values). When all operands are ready the instruction is issued and executed by the functional unit attached to the issue buffer. Key functional units are integer units, floating point units and branch units.
5. Reorder buffer: An instruction enters the ROB when dispatched, and instructions enter the ROB in program order. Instructions commit when they have fully executed and are the oldest in-flight instruction(s), i.e., in-order commit. The ROB hence enables in-order commit and the key benefit of doing this is that it enables precise exceptions. The ROB also stores metadata for each instruction, e.g., its address, previous register mapping, if it is speculative, if it caused an exception, etc.


### 3a
![[{3E9EABC2-F2E9-4C6A-A829-AF3D82AB94FD}.png]]
Since no information is given for branches, I decide to balance the design. I hence allocate 512 bit to the PHT which yield 256 two-bit entries. To achieve a reasonable distribution among entries, I propose to have 4 bit histories in the BHT which then yields 512/4 = 128 entries. This yields the following address widths:
n is 7 since 2^7 = 128
h is 4 (we have 4 bit histories)
h + m needs to be 8 (2^8 = 256). m is hence 4


### 3b

A tournament predictor combines two branch predictors with a meta-predictor. The meta predictor tracks which of the predictors yield higher accuracy for each branch1. Both predictors make predictions in parallel and the meta-predictor selects the output of the predictor that has performed better over the last few branches (and updates its branch history table depending on the outcome of the current branch). One possible example is that a meta-predictor with a local-history-based predictor and a global-history-based predictor would yield better predictions when the application has some branches that depend on local history and others that depend on global history.



### 4
Raw hazard through memory. Solvd by letting loads run early, record what they read, and replay them if an older store proves they read the wrong value.




## 2021


### 1

I2 has a real dependency to I1

I2 has a anti dependency to I1

I3 has a real dependency to I1

I4 has a real dependency to I1

I4 has a real dependency to I2

I4 has a anti dependency to I3.


### 2

add x9, \[x8]:  Register indirect

add x3, 1798:  Immediate

add x3, 100\[x5]:  Displacement

add x5, \[1024]:  Direct


### 3

![[{ACD88AC5-2D1F-4654-B159-64CA06B2446D}.png]]


### 4

![[{66B3F7B5-19DB-48A1-85EB-5DB5C1F55063}.png]]

IF:
Reads instructions from address at current pc (then +4, and so on). If a branch isntruction, the processor uses the branch predictor (different types with global/local history, and either shared/per addrress PHT) to predict whether the next instruction is the sequential instruction (branch not taken) or the instruction at target address (branch taken). If branch is taken, it gets address from BTB. 

Decode:
Identifies the operation, registers, and immediate.

Register rename:
Looks up the physical registers for the sources and allocates a fresh physical register for the destination. If an add writes x5 into P21, a later read of that version of x5 gets P21 as its source. This removes WAR and WAW register hazards. RAW remains because the reader still needs the value from the writer.

Operand fetch:
Reads source values that are already ready. For a value that hasn’t been produced yet, the instruction carries the physical register tag it’s waiting for, such as P21

Dispatch:
Dispatch inserts instructions into the issue buffer of the appropriate functional unit and the reorder buffer in program order. It is hence the last in-order stage of the front-end

Issue buffers:
Issue buffers contain instructions that are ready to execute. They sit in the issue buffer from they are dispatched until their operands are ready. Then they are issued and eventually complete execution.

Reorder buffer:
Tracks every instruction from dispatch to completion. New entries go at the tail. The head holds the oldest instruction. If it’s still waiting, younger instructions can finish executing but must wait to complete. A fault recorded in the ROB is handled when the faulting instruction reaches the head.

Complete:
The instruction leaves the head of the ROB and its effect becomes official. For a register write, the new physical register becomes the committed home of the result, and the old physical register can be freed. A store completes by moving from the store queue to the store buffer.

Retire:
In Lecture 4’s terminology, a store retires when it writes to the memory hierarchy and leaves the store buffer. For other instructions, completion and retirement happen together.

Store queue:
Tracks stores before completion, holding their address and data once available. A wrong-path store can still be discarded here.

Store buffer:
Holds completed stores until their writes can go to the memory hierarchy.

### 5
![[{4166C59E-8D72-4558-BE11-7FACA4A1A6DA}.png]]

### 6

The latency cost of instruction cache misses are about the actual latency of fetching instruction data from higher level in memory, multiplied number of times it misses in IMEM. This is due to the fact that there are som instructions left in the frontend after a miss, but IF also have to refill the pipeline after the miss, so the effect cancels out. 

The cost of branch mispredicts is equal to branch resolution time, + cost of refilling the frontend. This is for each mispredict. Branch resolution time depends on depth of pipeline. 

Long latency cache misses: Short L1 data misses can often overlap with other useful work. A long miss can block completion at the head of the ROB until the window fills and dispatch stalls. An isolated miss costs roughly its memory access latency. The key correction is that overlapping misses aren’t charged separately at full cost. Two independent 100-cycle misses that overlap fully cost roughly 100 cycles together, not 200. That overlap is MLP, and it depends on the instruction window being large enough, plus sufficient MSHRs and memory bandwidth.

### 7

True statements:
- A tournament predictor uses a meta predictor to select the best performing predictor in a set of competing branch predictors.
- Global and local history can be tracked with a shift register
- Local history is the outcome of prior branch executions for this particular branch.
- Backward Taken Forward Not Taken (BTFNT) is a rule-based static branch prediction strategy. 
- Dynamic branch prediction is typically more accurate than static branch prediction