

# 0 - Course introduction


What:
- Detailed discussion of simple pipelined CPUs.
- Introduction to advanced techniques such as:
	- Out of order execution.
	- Branch prediction.
	- Speculative execution.
- Instruction level parallelism - focused processor cores.

Curriculum:
- Exercise materials (8) .
- Lecture slides (8).
- Computer Architecture,A Quantitative Approach, 6th (or 7th) Edition.
	- Chapter 1
	- Chapter 2.1, 2.2  and 2.3 
	- Chapter 3 (except 3.2, 3.7, 3.11 and 3.12)
	- Appendix A
	- Appendix B
	- Appendix C (except C.6)


# 1 - Trends and performance

Chapter 1: Fundamentals of Quantatative design and analysis

### The computer revolution:

Moores law:
- is the observation that the number of transistors on a computer chip roughly doubles every two years.


### Classes of computers

Embedded computers:
- Components of systems.
- Restricted power/performance/cost constraints.
- Usually specific tasks and applications, and tailored to purpose.

Personal mobile devices (PMDs):
- Wireless devices. 
- Multimedia user interface such as cell phones, tablet computers.
- Stringent power/performance/cost constratins.

Desktop computers:
- General purpose.
- Variety of software.
- Cost/performance tradeoff.

Server computers:
- Network based.
- High capacity, throughput, reliability.
- Business applications.

Clusters/Warehouse - scale computers.
- Collections of desktop computers or servers connected by network to form a larger computer system.
- Price-performance oriented.

### Parallelism

Main way of improving computer performance.

Types of parallelism:
- Data-level parallelism (DLP); same operation on different data.
- Task-level parallelism (TLP); Divide work into tasks that can operate mostly in parallel.

Sources of parallelism:
- Instruction-level parallelism (ILP): Independent instructions that can be executed in parallel. Can support DLP and TLP.
- Vector processing / Single Instruction Multiple Data (SIMD): Single instruction being applied to multiple data elements at the same time. Supports mostly DLP.
- Thread-level Parallelism (TLP): Software organized as different threads that can operate mostly in parallel. Either communcicating to eachother or dividing a domain. Can support DLP and TLP.
- Request-level Parallelism: Parallel request-response server systems. Can handle many users with multiple requests. Supports mostly TLP.
- Memory-level Parallelism: Processor memory requests (loads and stores) can be issued in parallel to hide some of the latency. Supports either by overlapping independent memory accesses

Flynns Taxonomy:
- Way of categorizing computers.
- SISD: Single instruction stream, single data stream.
- SIMD: Single instructon stream, multiple data streams. Vector architectures, Graphic processor units (GPUs). 
- MISD: Multiple instruction streams, single data streams. No commercial implementation.
- MIMD: Multiple instruction streams, multiple data streams. Tightly coupled; multi-cores. Loosely coupled: Clusters, data senters.

### Computer architecture

Classical definition; The ISA:
- Instruction set architecture.
- Instruction set available to programmers and programming languages.
- How you get the computer to do stuff.
- RISC-V, x86, Arm and more.

ISA components and choices:
- Operand types. Typically registers, memory location or immediate.
- Memory addressing format. Typically an andress covers a 1 byte area.
- Addressing modes.
- Types and size of operands. (word, char, double word).
- Operations (data transfer, logical, control, floating point).
- Control flow execution (conditional branches, unconditional jumps, etc).
- Encoding (fixed or variable).

RISC-V instruction formats:
![[{FCAEF098-403E-404B-9FCC-9E8E9D97020B}.png]]

Genuine Computer Architecture definition:
- Design the organization and the hardware to meet objectives and functional requirements.
- Computer organization: High level aspects of computers design, such as memory system, interconnect design of CPU and more.
- Computer hardware: Detailed logic design and packaging of the computer.
- Computer architecture therefore cover the ISA, the organization and the hardware. 

### Software abstraction level

Application software:
- Written by programmer in High-level language.

System software:
- Compiler: Translates HLL to machine code.
- Operating system: Handling input/output, managing memory and storage, scheduling tasks, sharing resources.

Hardware:
- Processor, memory, I/O controllers.

Levels of program code:
- High level language: Provides productivity, portability and readability.
- Assembly language: Readable representation of compiled program into instructions.
- Hardware representation: Encoded instructions and data into bits.


CPU general requirements:
- Arithmetic.
- Control: Conditional or unconditional.
- Memory access: Read or write to memory hierarchy.

### Technology trends

Single core processor performance:
- Single-core performance growth has slowed dramatically, from roughly 52% per year during its fastest period to 3.5% per year near the graph’s end.

Latency vs. bandwidth:
- Bandwidth (how much work or data is handled per second) has improved much faster than latency (the time needed for one operation).

Clock frequency:
- CPU clock frequencies rose rapidly until the early 2000s, after which their growth largely flattened.

### Principles of quantitative design

Take advantage of parallelism:
- Memory, instructions, threads, request.

Leverage locality:
- Temporal locality: Programs tend to reuse same instruction/data close in time.
- Spatial locality: Programs tend to use close instructions/data to the previous.

Focus on the common case:
- Optimize for the frequent case, such as type of instruction or other pattern.
- Amdahls law: Massive improvement of infrequent case gives negligible total improvement.

Amdahls law:
- Dont expect proportional improvement in overall performance when improving one aspect (typically infrequent cases) of a computer.
- Time_improved = T_affected/ImprovementFactor + T_Unaffected.


### Measuring performance


What affects performance:
- Algorithm: Determines number of operations executed. 
- Programming language, compiler and architecture: Determine number of machine instructions per operation.
- Processor and memory system: Determine how fast the instructions are executed.
- I/O system (and OS): Determine how fast I/O operations are executed.

Response time:
- Turn around time (wall time): Time from issuing a command to completion, including waiting time.
- Response time alternate defintion: Time from issue to first response.

CPU execution time: 
- Time the processor spends executing work for the program, excluding time waiting for I/O or for CPU access.
	- User execution time: CPU time executing the program’s own code.
	- System execution time: CPU time executing operating-system code on the program’s behalf.
	- CPU time = user + system.

Throughput:
- Total work done per unit time.

Relative performance:
- P = 1 / T
- P_a / P_b = T_b / T_a = n
- A is n times faster than b.

Benchmarks:
- Should imitate or use collection of real applications.

CPU Clocking:
- Clock period: 250 ps = 0.25 ns = 250 \* 10 \^-12 s
- Clock frequency: 4.0 GHz = 4000 MHz = 4.0 \* 10\^9

CPU time:
- CPU_time = CPU_clock_cycles \* Clock_period
- CPU_time = CPU_clock_cycles / Clock_frequency
- CPU_time = Instruction_count \* CPI \* Clock_period
- CPU_time = (Instruction_count \* CPI) / clock_frequency

Performance improved by: 
- Reducing number of clock cycles.
- Increasing clock frequency.

Instruction count:
- Determined by program, ISA and compiler.

Average cycles per instruction (CPI):
- Determined by CPU hardware, and what instructions are used.
- Sometimes IPC is also used.

![[{530D64A8-249E-4CAF-A1D7-96BF88E18346}.png]]
![[{A4E3ADB8-5580-4745-84AE-2005F150D9C4}.png]]

The iron law:
- Cpu_time = \#Instructions \* CPI \* Clock_period
![[{7127B863-45A3-4EBA-AF3B-258B8CD451D6}.png]]
- Algorithm: Affects IC, Possibly CPI.
- Programming language: Affects IC, CPI.
- Compiler: Affects IC, CPI.
- Instruction set architecture: Affects IC, CPI, Clock cycle time.



# 2 - Instruction Set Architectures (ISAs)


Stored program Computers:
- Instructions are represented in binary just like data. Stored in memory.
- Programs can operate on and interact with other programs, such as compilers and linkers.
- Binary compatibility allows compiled programs to work on different computers. Standardized ISAs.

Instruction set:
- Collection of instructions a computer can execute.
- Both early and modern computers tend to have "simple" instruction sets.
- Differenct computers can have different isa but with common aspects.

RISC-V ISA:
- R-type: Two register inputs. *add, sub, and, or, xor, sll, srl, sra, slt, sltu*.
- I-type: One register and one immediate input. *addi, andi, ori, xori, slli, srli, srai, slti, sltiu, jalr* 
- S-type: Store type, store rs2 in rs1+imm address. *sw*.
- U-type: Can load upper 20 bits of a number into rd. 12 lower bits 0. *lui, auipc*.
- B-type: Branch type. *beq, bne, blt, bge, bltu, bgeu*
- J-type: Jump, optionally saving return address. *jal*
![[{FCAEF098-403E-404B-9FCC-9E8E9D97020B}.png]]
- Opcode: Identifies the instruction family, such as arithmetic, load, or store.
- funct3, funct 7: Identify specific operation together with opcode.
- rs1, rs2: Source register numbers.
- rd: Destionation register number.
- imm: Constant value, included in the instruction.


### Classifying ISAs


How many registers:
- Depends, but quite a few. 16-32 architectural general purpose registers, 100+ physical registers.


Load-store (Register-register) architecture:
- 0 memory addresses, max 3 register operands.
- Simple fixed length instructions.
- Instructions also take similar number of clocks to execute.
- Higher instruction count, as you need seperate instructions for loading and storing values from memory. Also may lead to less of the program fitting in instruction cache.
- E.g: ARM, MIPS, RISC-V.

```asm
LOAD  R1, [A]       ; R1 = value at A
LOAD  R2, [B]       ; R2 = value at B
ADD   R3, R1, R2    ; R3 = R1 + R2
STORE [C], R3       ; save result at C
```


Register-memory:
- Max 1 Memory address, max 2 operands.
- Data can be accessed without seperate load/store instruction.
- Tends to have easy encoding and good instruction density.
- Intel 80x86.
- Cons: Two operand format often leads to values being overwritten. Asøp execution time varies as operations involving memory access can be slow.

```asm
LOAD  R1, [A]       ; R1 = value at A
ADD   R1, [B]       ; R1 = R1 + value at B
STORE [C], R1       ; save result at C
```


Memory-memory:
- Either max 2/3 memory address, and max 2/3 operands allowed.
- Most compact, and doesnt waste registers.
- Cons: Large variation in instruction size, and large variation in work per instruction. The memory accesses create memory bottleneck.

```asm
ADD [C], [A], [B]   ; value at C = value at A + value at B
```


### Memory addressing


Big endian (numbers in natural order):
- Least significant byte first. 
- Double word: 0123 4567

Little endian (most common):
- Most significant byte first.
- Double word: 7654 3210

Alignment:
- An address `A` of an object with size `s` is alligned if `A mod s == 0`.
- Simplfies implementation. Improves speed by using some more storage.

Addressing modes:
- Register `add r1, r2, r3`.
- Immediate `addi r5, r4, 5`.
	- Immediate fields should be 8-16 bits.
- Displacement `lw x3, 8(x1)`.
	- Displacement should support 12-16 bits offset.
- Register indirect `lw x3, 0(x1)`.
- Pc relative `beq x1, x2, label`


### ISA operations:


Arithmetic and logical:
- Add, subtract, and, or, multiply, divide, xor, not.

Data transfer:
- Load, store.

Control:
- Branch, jumps, traps, procedure call and return.

System:
- Operating system call, virtual memory management instructions.

Floating point:
- Add, multiply, divide, compare.

Decimal:
- Add, multiply, decimal to character conversion.

String:
- Move, compare, search.

Graphics: 
- Pixel and vertex operations.


![[{F759E511-B99C-4829-95E6-23AAB9A56C02}.png]]


Operand type and size:
- Opcode in the instruction tells what operand types.
- Integer size: 32- or 64- bit (word size).
- Floating point, 32 (float) or 64 bit (double).
- Characters: 1 byte ASCII or 2byte+ unicode.
- Decimal: Accuracy for business applications.

Immediates:
- For the most part 16 bits is enough.
- For larger immediates: Use lui (20 bits upper) + ori for the 12 last bits.

Control flow:
- Conditional branches. `beq x1, x2, label`
- Jumps. `jal x0, label`
- Procedure calls (jump but saved address). `jal ra, function`
- Procedure returns (return to saved address). `jalr x0, 0(ra)`
- Branches are typically less than 10 bits of displacement away. Larger than 12 bit must use absolute address from register (lui with 12 bit offset in jump).

```
@ --- Registers ---

@ x10–x11 (a0–a1): Return values
@ x10–x17 (a0–a7): Parameters passed

@ x1 (ra): Caller saved
@ x5–x7, x28–x31 (t0–t6): Caller saved / temporaries
@ x10–x17 (a0–a7): Caller saved

@ x8–x9, x18–x27 (s0–s11): Callee saved
@ x2 (sp): Stack pointer; callee saved

@ x0 (zero): Always zero; writes are discarded
@ x1 (ra): Return address (like ARM's LR)
@ x3 (gp): Global pointer; reserved
@ x4 (tp): Thread pointer; reserved
@ x8 (s0/fp): Optional frame pointer; callee saved

@ PC: Separate program counter, not one of x0–x31
```

Comparisons in branches:
- Not equal.
- Equal.
- Greater than or equal.
- Greater than.
- Less than or equal.
- Less than.


Memory layout:
![[{3741CDF1-41C8-49A5-A19D-028BD076F98D}.png]]



### Encoding an ISA


Overall summary of requirements:
- Load store.
- Addressing modes: Displacement, immediate and register indirect addressing modes, register and pc relative.
- Support for 8/16/32 and 64 bit integers and 32/64 bit floating point.
- Need instructions for: 
	- Arithmetic.
	- Memory: Load store.
	- Pc relative conditionals.
	- Jump and link, with procedure return.


The encoding must balance:
- Many registers and addressing modes as possible.
- Instructions should be easy to decode.
- Fixed size instructions is preferred, 32 bits in riscv (for embedded devices, variable length instruction sets such as arm thumb are useful).



### The RISC-V ISA

Overall:
- General purpose register model, and load-store architecture.
- Supports displacement, immediate and register-indirect addressing.
- Supports 8-, 16-, 32- and 64-bit integers and 32- and 64-bit floating point data types.
- Focus on the simple, dominating instructions load, store, add, subtract, move register-register and shift.
- Branching and compare according to the analysis.
- At least 16 (preferably 32) registers. Orthogonal, minimalist ISA.

![[{69A33151-FE20-409F-9DE4-405F4A013C6F}.png]]
![[{FED2A542-E3FD-4D77-9039-D0819A596468}.png]]
![[{69E4BA7E-BAED-45E8-867A-5DEF1E4813C7}.png]]![[{F4D23D75-5116-4A22-842D-21622099A9EB}.png]]

# 3 - Single-cycle Datapath and Pipelining

CPU performance factors:
- Instruction count: ISA, Language/compiler, algorithm
- CPI: ISA, Language/compiler, algorithm, Hardware
- Cycle time: Hardware, Isa

Three example implementations:
- Single cycle. 
- In order pipelined.
- Out-of-order superscalar and pipelined.

Instruction Execution:
1. Pc -> instruction memory, fetch execution. Compute next PC (target address or PC + 4).
2. Register numbers -> register file, read registers.
3. Depending on instruction class:
	- Use ALU to calculate:
		- Memory address for load/store.
		- Branch target address.
		- Arithmetic result.
4. Access memory if necessary.
5. Write result to register file if necessary.


CPU overview:
![[{0510CB2E-D6C8-4BE1-89E0-452488EC9DAA}.png]]

### Logic design Repetition:

Information encoded in binary:
- Low voltage = 0, High voltage = 1.
- One wire per bit.
- Multi-bit data encoded on multi-wire buses.

Combinational element:
- Operate on data.
- Output is a function of input. 

State elements:
- Store information.
![[{D615E41E-8E4E-4A51-B263-AD2EA241D7F7}.png]]

Registers:
- Stores data in a circuit.
- Uses clock signal to determine when to update the stored value.
- Edge triggered: update when clock changes from 0 to 1.
- Register with write control: updates on clock edge when writ control is 1.
![[{9266D360-7850-474C-8991-887E705498D8}.png]]
![[{5FBCB519-E438-400C-B5F1-20A83F4E32B5}.png]]

Clocking methodology:
- Combinational logic transforms data during clock cycles.
- Between clock edges,
- Input from state elements, output to state element.
- Longest delay determines clock period.

### Building a Datapath:


Datapath:
- Elements that process data and addresses in the CPU; registers, ALUs, MUXs, memory and so on.

Instruction fetch:
![[{626288D1-7543-49A8-B860-F04F0B4ABBEA}.png]]

ALU instructions:
1. Read two register operands.
2. Perform arithmetic/logical operation.
3. Write register result.
![[{06A6EA8A-2AE3-4B73-993D-09C8844430FF}.png]]

Load/store instructions:
1. Read register operands.
2. Calculate address, use alu with sign extend offset. 
3. Finish instruction. 
	- Load: Read memory and update register.
	- Store: Write register value to memory.
![[{42CA4FCC-0694-4845-8ABC-FE0C1CDC2C58}.png]]

Branch instructions:
1. Read register operands.
2. Compare operands: Use ALU, subtract and check zero output.
3. Calculate target address:
	- Sign extend displacement.
	- Shift left by to places (word displacement).
	- Add to pc +4, already calculated by instruction fetch.

![[{8F8CED78-A9B6-48D7-A642-510B3F1DF15A}.png]]

### Composing the Elements

First cut data path does an instruction in one clock cycle:
- Each datapath element can only do one function at a time.
- Hence, we need seperate data and instruction memory.
- Use multiplexers where alternate data sources are use for different instructions.

![[{EAF278B3-B1EE-4B53-B117-6E88D098DF08}.png]]

### ALU control

ALU used for:
- Load/Store: F = add
- Branch: F = subtract
- R-type: F depends on the funct field

![[{258599EF-8008-4159-ACC1-EF10E611482C}.png]]![[{37F5CBB6-44D4-4E13-943E-0A8E8EA34F14}.png]]

![[{924DFE49-94AD-4C84-9623-AC6399D3C02A}.png]]![[{89F02C4F-0BEE-422C-9247-77F4C6A60299}.png]]

![[{40CDE784-2582-4796-B721-D3592045EDA5}.png]]

![[{1445763D-694D-4F37-9FAF-AB0BCAAD12D0}.png]]![[{9E6426FE-B8C9-4584-B6E8-86072A5E7C3F}.png]]
Implementing jumps:
- Jump uses word address.
- Update PC with conceatenation of top 4 bits of old PC, 26-bit jump address, 00.
- Need extra control signal decoded from opcode.

![[{46D1A031-FC17-4B40-948E-66D855BFB456}.png]]


### Single cycle performance issues

Longes delay determines clock period:
- Critical path: load instrucion.
- Instruction memory -> register file -> ALU -> data memory -> register file.

Not feasible to vary period for different instructions:
- Violates principle: "common case fast".

Possible improvments:
- A multi-cycle implementation (not so common).
- Pipelining (very common).

### Control Units

Combinatorial control units:
- Lacks state.
- The single cycle processor has a combinatorial control unit. State is determined by current instruction.

Sequential control units:
- Larger and more complex than combinatorial control units.
- Can use smaller combinatorial units internally. 

### Pipeling basics

Pipelining big picture:
- Does not improve latency.
- Increases throughput as long as enough instructions to fill the pipeline.


![[{0BDE58A2-360C-43F9-9E48-5425EDA683B3}.png]]
RISC-V Datapath:
![[{5AC5B183-AB3A-4A57-B134-64285E362002}.png]]
RISC-V Datapath with Pipeline registers:
![[{8B871C23-175F-4455-B568-9EBD2E4DBD6A}.png]]

### Pipelining hazards

![[{0FFB9ED1-DE3D-49DE-96B8-53395407F657}.png]]

Program dependences:
- Three dependeces:
	- Data dependence through memory.
	- Data dependence through registers.
	- Control dependence.
- A hazard is a result of not respecting program dependences.

Data Dependence:
- Real dependence = read after write (RAW).
- Anti dependence = write after read (WAR).
- Output dependence = write after write (WAW).

Hazards due to memory dependences: 
- Answer: No, because all access to memory executes sequentially (only the mem stage accesses memory). 


Hazards du to data dependences:
- WAW: No, only WB writes, so in program order and sequential.
- WAR: No, reading is done in OF/ID stage, writing is done in WB stage.
- RAW: Yes, may happen if instruction reads and old value from the register file.

RAW hazard naive solution:
- Pipeline stall: too much penalty.

RAW hazard better solution:
- Forwarding: Forwarding sends a result directly from a later pipeline stage to the next instruction that needs it, instead of waiting for the value to be written back to the register file first.



![[{93CFCD69-8F8F-45EE-9BAA-1650C7F7090D}.png]]

Hazard due to control dependence:
- Cpu reaches a branch and doesnt yet know which instruction to do next.
- Example: beq x1, x2, target

Naive solution to control dependence hazard:
- Stall/wait for instruction result.

Better solution:
- Branch prediction + speculative execution.
- Prediction is right: 0 cycle penalty.
- Prediction is wrong: Discard wrong path instructions and fetch from correct path. Cycle penalty depends on how many pipeline stages contain wrong-path instructions when the branch is resolved.

Optimal pipeline depth:
- A deeper pipeline means you split instruction execution into more, smaller stages. Because each stage does less work, each clock cycle can be shorter, so the CPU can use a higher clock frequency. Higher cost due to mispredictions.
- Also dynamic power increases with clock frequency.


## 4 - Out-of-order execution

Limitations of scalar pipelines:
- Unifying instruction types is a problem
- Maximum IPC = 1.
- In-order execution.

Diversified pipeline:
- Higher clock frequency than unified pipeline.
- Multiple EX paths, divided into type of operation (INT, MEM, FP, BR).
- Problems: Out-of-order completion and multiple write operations to the register file in the same clock cycle. Also exceptions.
- Can cause WAW hazard.
![[{D7D48086-5F76-42F6-81F6-E746CB27C81B}.png|511]]

Interrupts:
- Due to external factors.
- Processing: Stop fetchin instructions, drain pipeline, store state, handle interrupt, restore state and resume execution.

Exceptions:
- Result of program execution (division by zero, page fault, overflow).
- Store the state just before the instruction that caused exception, handle exception, resotre state and resume execution.

Superscalar pipeline:
- Parallelism in time, pipelining.
- Parallelism in space, superscalar execution.
- Still inorder issue, so causes stalls before indepenedent instructions.

![[{B0BA7E25-1256-4FA4-96D9-4A19336099A4}.png|437]]
### Out of order execution


Idea:
- Remove all output (WAW)- and anti depencences (WAR) from the dynamic instruction stream through register renaming.
- Only real data dependences (RAW) remain.
- Makes instructions execute as soon as their are available.

![[{8150C08D-B99E-4697-9846-0B0D7973C35A}.png]]

Superscalar OoO processor:
![[{FD57C987-978A-409A-A171-C780FF9F9A97}.png]]


Register renaming:
- Eliminates WAR and WAW register dependences (not RAW).

Dispatch:
- Inserts instructions in issue buffers and reorder buffer.

Issue buffer:
- Yet to execute instructions.
- Inserted in program order. 
- Execute on FU and leace the issue buffer possibly out of order

Reorder buffer:
- Keeps track of instructions currently under execution.
- Inserted in program order and leave the reorder buffer in program order.
- Maintains program order.

Complete:
- Architecture state updated, and to software the instruction appears to be fully executed.
- For non-stores: complete = retirement. 
- For stores: Moves data from store queue to store buffer.

Retire:
- For stores: Data written into memory hierarchy, leaving store buffer.

Sequentiality as an illusion:
- Software assumes instructions execute in program order.
- Hardware exploits instruction level parallelism.
- Parallelism in time: pipelining. 
- Parallelism in space: superscalar execution and out of order execution.


### Register renaming

![[{4BC1DBC7-75E1-4650-A0AE-2649BCC848D9}.png]]
![[{549A85B6-649D-4F8E-9BB4-EBF00C86ECD1}.png]]

![[{18B2B598-48B8-477D-9D5B-E48CED794440}.png]]


Implementation:
- Registers mapped to architectural registers are in the "architectural" register state, other physical are "available".
- Input operands: Read the physical register that corresponds with the architectural register.
- Output operand: Select an "available" physical register, and change state to "rename register, value not computed".
- In the case that there are no more available physical registers, stall the pipeline until physical registers become available.
- When an  instruction finishes its execution on a functional unit; finish. State changed to "rename register, value computed".
- When an instruction leaves the ROB; Complete. Change the state  of the physical register to "architectural register", and the physical regiser previously associated with the same architecture register changes its state to "available".

![[{6A6D2159-6192-46C1-B1D6-765C246A4E10}.png]]![[{B6F91782-CBF2-4CA0-A912-A7FAE851E24C}.png]]
![[{38687162-DD3D-4F39-81DE-FAE42E38B4B8}.png]]

### Data flow execution (OoO)

![[{8AE4BD2C-DDF6-4BC3-B5BA-E8F5B5A32A22}.png]]
WAR:
- Writing to a register that is to be read by a previous instruction.
- Solved by register renaming.

WAW:
- Writing to a register that a previous instruction is going to overwrite. 
- Solved by register renaming.

RAW:
- Read after write instruction. 
- Yet to be solved.

### Dispatch:

- Allocate space and insert instructions into issue buffers.
- Allocate space in ROB.
- If no space in issuebuffer or reorder buffer, stall pipeline in frontend.

### Issue buffer / reservation station:

- Buffering instructions waiting for input. 
- Once available, issue to functional unit.
- Decouples front-end from backend of the pipeline.
- How it works:
	- All input operands available-> ready = 1.
	- If ready and FU available; Issue.
	- When execution is done; Finish. Put the target register id and result on the forwarding bus.
	- Instructions watch the result bus for available registers.

![[{CC000FA5-FD89-464E-B917-4CDC0C6285D9}.png]]![[{CA021D98-6CA9-4CBC-BD82-1BCFD19A584C}.png]]
### Reorder buffer
- Contains all in-flight instructions.
- Includes all instructions between dispatch and before completion (issue buffer + ex).
- Circular buffer with head and tail pointer.
- Dispatch happens at tail,  new instructions per cycle is limited by dispatch width. In-order dispatch.
- Number of instructions leaving the ROB is limited by completion width. Happens at head, in-order completion.
![[{1526C6F0-0D95-46DB-BEF0-F9A1707FDCF3}.png]]

Instruction window:
- Combining the ROB and IB into one structure.
- Not common anymore, leads to large structure and HW complexity.

Exceptions:
- Recall: save architecture state prior to exception, handle exception restart execution from the faulty instruction.
- In OoO processors: Recall ROB. Instructions that generate exception set a flag in ROB entry, instructions prior to exeception can complete, exception is handled when exception instruction is about to complete.
![[{4039B2E4-EBFF-476B-A0AB-40ECEF55C3B8}.png]]

Mispredicted branches:
- Architectural and physical register mapping needs to be restored to state just after branch.
- More efficient solution:
	- Checkpointing: Snapshot of mapping table after each branch.
	- Restore to snapshot upon mispredicted branch.

Mispredicted branches:
- A branch prediction guesses which instructions the CPU should execute next.
- If the prediction is wrong, instructions from the incorrect path are discarded.
- Register mappings must be restored to the state just after the branch.
- Checkpointing: Save a snapshot of the mapping table after each branch.
- A wrong prediction can then be handled by restoring the saved snapshot.

Data captured scheduling:

- The reservation station holds instructions waiting to execute.
- It stores the actual input values when they become available.
- A functional unit (FU) broadcasts its result with a register tag.
- Tag = which register/result, such as `R1`. Data = its value, such as `6`.
- Waiting instructions recognize the tag and capture the value.
- Once their inputs are ready and a suitable FU is available, they can execute.

Non-data captured scheduling:

- The reservation station stores input register tags and readiness information, rather than actual input values.
- Actual values are stored in the physical register file.
- A tag notification tells waiting instructions that an input is ready.
- After selection, instructions obtain their values from the register file or bypass paths.

Advantages of non-data captured scheduling:
- A simpler reservation station because it does not store full input values.
- Register tags require fewer bits than actual register values.
- Less wiring is needed between functional units and reservation-station entries.

Pipelined organization:
- Scheduling, reading registers, and execution are divided into pipeline stages.
- Reservation station: Holds waiting instructions.
- Selected instructions: Instructions chosen to proceed toward execution.
- Register file: Supplies their input values.
- Opcodes + inputs: The operation to perform, such as addition, together with its inputs.
- Functional units: Perform the operations and produce results with destination tags.

Wakeup and bypassing:
- Wakeup: Notify a waiting instruction that an input is becoming available.
- With known execution timing, a selected instruction’s destination tag can wake dependent instructions before its result is produced.
- The actual result must arrive by the time the dependent instruction executes.
- Bypassing/forwarding: Send a result directly to a functional unit’s input, without waiting for another register-file read.
- The orange `=` symbols compare register tags to find the required result.
- Old results: Temporarily stored recent results that can also be forwarded.

Execution example:
- The instructions depend on one another in this order: `R1 = R0 × 2`, then `R2 = R1 × 2`, then `R3 = R2 + R1`.
- Cycle 0: All three instructions are waiting. `R0` is already available.
- Cycle 1: The instruction producing `R1` is selected. Its destination tag wakes the instruction needing `R1`.
- Cycle 2: The first instruction has its inputs and moves toward execution. The instruction producing `R2` is selected.
- Cycle 3: The `R1` result becomes available and reaches the second instruction through bypass path 1. The instruction producing `R3` is selected.
- Cycle 4: The third instruction receives the new `R2` result through bypass path 1 and the older `R1` result through bypass path 2.
- For example, if `R0 = 3`, the calculations produce `R1 = 6`, `R2 = 12`, and finally `R3 = 18`.
- Bypassing reduces waiting, but the instructions still need the correct results from earlier instructions.

Limits of dataflow execution:
- Register renaming removes WAR and WAW register dependencies.
- RAW dependencies remain: Some instructions need results produced by earlier instructions.
- Without predicting those results, dependent instructions must wait for them.
- These dependency chains limit how quickly the program can execute, even with many functional units.

Value prediction:
- Predict an instruction’s result before it has actually been calculated.
- Can be used for results from loads and arithmetic operations.
- Dependent instructions can start earlier using the predicted value.
- The prediction must later be checked against the actual result.
- If incorrect, the CPU must recover and re-execute the affected work.

Value locality:
- Value prediction works because some instructions repeatedly produce the same value or follow predictable patterns.
- Repeated value: Repeatedly loading an unchanged value from memory.
- Predictable pattern: A loop counter producing `0, 1, 2, 3, …`.
- The CPU can track previous values and their stride—the difference between successive values—to predict future results.

Lecture summary:
- Scalar pipelines have a maximum IPC of 1 and can stall independent instructions behind a blocked instruction.
- Different instruction types benefit from different execution paths.
- Register renaming removes WAR and WAW register hazards.
- Issue buffers allow ready instructions to execute out of order.
- The reorder buffer (ROB) ensures instructions commit in program order, supporting precise exceptions.
- Out-of-order execution improves performance at the cost of more complex hardware.

## 5 - Branch prediction



Instruction fetch:
- Want to fetch as many instructions per cycle as possible.
- Branch prediction tries to fill the pipeline with correct-path instructions.
- Importance increases with deeper pipelines.

Branch prediction goal:
- Predict direction and target address, start fetching and executing.
- Branches exhibit temporal locality. 
- Keep track of past history, and try to predict.
- Typically over 90% (90-99%) of dynamically executed branches are correct.


Static branch prediction:
- A single static policy for all branches is unlikely to work.


Branch history table (BHT):
- Hash the PC of a branch into small buffer which stores the branch outcome and use for making prediction.
- 2 bit predictor does not change its prediction when only wrong once.
- Pretty good score (80-99%), mean 90%.

![[{2C719654-0CC6-4BDE-B590-9464784ADC94}.png]]
Cost per mispredicted branch:
- Proportional to pipeline depth/stages.
- Early pipelines had 4-6 stages, now 12-15 (higher clock frequencies).


![[{E121ACBF-EC2A-45E9-9ECF-A7AB0086C2A7}.png]]![[{49388A75-E2D2-4A8B-A957-80902416BCC2}.png]]



### Static branch prediction

Static prediction:
- Before program execution.
- One prediction per static branch in the program binary.
- Via software, either compiler or programmer.

PRO:
- Easy to implement.
- Little needed HW.

CON:
- Provides same prediction regardsless of input or history.

Three flavors:
- Rule based.
- Program based.
- Profile based.

Rule based:
- Always not taken: Sequential fetch.
- Always taken: HW more complex becuase unknown branch target. May lead to lost cycle in pipeline.
- BTFNT: Backwards addresses taken, forward not taken.

Program based:
- Requires hint in instruction opcode.
- Estimated based on program structure.
- Examples: Predict loop branches to be taken, non-null-pointer path, non equal pointer path.
- Usually better than rulebased.

Profile based:
- Do a test-execution with training input to collect information and branch counts.
- Use profile during recompilation with hint-bits.
- Predict if >50%.
- Typically more accurate than program/rule.
![[{46D28C07-4BF7-4A80-BC3C-472DE112D7B3}.png|586]]
### Dynamic branch prediction

Dynamic prediction:
- During program execution.
- Muliple predictions per static branch, depending on history.
- Done in hardware.
- More accurate than static (80-97% vs. 50-80%).
- Some branching is hard to predict statically but easier dynamically: alternating taken/not taken, taken during second half.
- Takes into account branch context.

Bimodal predictor:
- Uses history of branch address only.
![[{C2B1F314-84A8-4202-AA96-FB6D99839CA2}.png|565]]
![[{8CFBCCF2-8975-4630-9617-450C93B9CED6}.png|559]]

![[{544BA485-4105-4445-B6A8-ECDFEB7D7A4F}.png]]
Two-level predictors:
- Uses branch address but also:
	- local history of particular branch or
	- global history of all branches
- works because some branche conditions depend on the same variable.
- branching can be correlated because of a connected variable.
![[{C1CBCCA6-62F7-4050-BA20-6B87392E4499}.png]]![[{7E20FD72-E833-4F7C-8776-A9ED5464C5BB}.png]]Two-level implementations:
- If m=0:
	- Global pattern history table, all branches share the same pht (gPHT).
- If m != 0:
	- per address pattern history table (pPHT).
	- Pht is partitioned based on branch address bits.
- Four variations:
	- GAg, GAp, PAg, PAp.
	- G global history, p per address.
	- A adaptive.
	- g = gPHT, p = pPHT.


Good configurations:
- GAg: BHR: 18 bits, PHT: 2^18 x 2 bits.
- PAg: BHT: 2^11 x 12 bits, PHT: 2^12 x 2 bits.
- PAp: BHT: 2^11 x 6 bits, PHT: 2^9 x 2^6 x 2 bits.
- Prediction accuracy of 97%.

GAp vs. gshare
- GAp concatenates history and address bits, requiring a choice of how many bits to use from each.
- gshare XORs history and address bits, using more information for the same PHT index size.

Why mispredictions happen
- Difficult branch behaviour or insufficient predictor training.
- Aliasing: branches with different behaviour share and interfere with the same PHT entry.
- Predictor type does not match the branch’s behaviour.

Hybrid and tournament predictors
- Combine predictors, typically local and global history, and learn which to trust.
- A 2-bit meta predictor selects P1 for values 0–1 and P2 for 2–3.
- Only P1 correct: decrement. Only P2 correct: increment.
- Both correct or both wrong: no meta-predictor update.
- Always update both component predictors, regardless of which was selected.

Processor examples
- Alpha 21264 combines PAg and GAg.
- PAg: 1K × 10-bit local histories; 1K × 3-bit prediction counters.
- GAg: 12-bit global history; 4K × 2-bit counters.
- Alpha’s meta predictor: 4K × 2-bit counters, indexed by global history.
- IBM POWER4 combines bimodal and gshare; each predictor and the meta predictor has 16K × 1-bit counters.
- POWER4 uses 11-bit global history and gshare indexing for the meta predictor.

Branch Target Buffer (BTB)
- Predicts the target address; direction prediction determines taken/not-taken.
- Small, typically set-associative cache mapping branch addresses to target addresses.
- Accessed alongside the instruction cache to supply the next cycle’s fetch address.
- Handles conditional and unconditional branches; also called BTAC.

Return Address Stack (RAS)
- Returns need special handling because a function can have different callers.
- Call: push the return address, i.e., the instruction after the call.
- Return: pop the address and use it as the predicted target.
- Limited capacity can cause mispredictions with deep nesting; Pentium 4 has 16 entries.

Prediction in the pipeline
- Illustrated design: fetch uses BTB/RAS; decode predicts direction and calculates PC-relative targets.
- Correct target: fetching continues without interruption.
- Wrong target: discard the incorrect instruction and redirect fetching, creating a one-cycle bubble in the example.

Speculation and misprediction recovery
- Fetch and execute along the predicted path, but do not commit speculative results.
- Multiple unresolved branches can coexist; tags track speculation dependencies.
- Branch outcomes become known during execution.
- Correct prediction: release its tag; instructions may still depend on other unresolved branches.
- Misprediction: squash wrong-path instructions and fetch from the correct path.

Key takeaways
- Prediction keeps the pipeline filled with useful instructions; deeper pipelines make accuracy more important.
- Typical accuracy given in the lecture: 90–99%.
- Static direction prediction: rule-, program-, and profile-based.
- Dynamic direction prediction: bimodal, two-level, and tournament.
- Target prediction: BTB and RAS.




## 6 - The memory system




The memory wall:
- Memory itself is too slow for the CPU, so have to try mitigate this.

Memory hierarchy goal:
- Hide latency of memory.
- Illusion of large capacity.
- Cost efficiency.

Hierarchy:
![[{C568EE9D-3DFE-4F02-B519-EF5087782F36}.png|517]]

Memory locality:
- The hierarchy exploits locality.
- Temporal locality: Accesses to same location is likely to occur close in time.
- Spatial locality: Accesses to nearby locations are likely to occur.
- Both for data and instructions.

Exploiting locality:
- Frequently used data and instructions are stored close to the processor.
- Either in registers (by compiler) or in cache L1/L2 (done by hardware).
- Rest is stored in memory or disk.

Memory layout:
![[{0D991A8D-4076-42B3-8FB5-35CA5433922A}.png]]

### Cache architecture:


What is cache:
- Number of equally sized cache locations.
- Each location holds a block size amount of data.
- 3 ways to organize locations:
	- Direct mapped.
	- set assosiative.
	- Fully assosiative.


Cache block:
- The memory address is made up of the block address and the block offset.
- Block address specifies which block in memory.
- Block offset specifies which bytes inside the block we are referencing.

![[{1D572269-6E78-40D6-A9D6-AD151B88E6CD}.png|618]]

Block size trade offs:
- Larger size gives better spatial locality.
- Too large blocks may result in a large part of the block is being unused.
- Larger blocks take longer to read into the cache though, which increases miss penalty.
- Also makes it fit less blocks.

Direct Mapped Cache:
- Each block address is mapped to exactly one cache location.
- index = blockAddress % blockCount
- Index: tells you which cache set to look in.
- Tag: identifies which memory block is stored there. Multiple memory blocks map to the same set, so the index alone isn’t enough.
- Offset: tells you which byte inside the block you want.

![[{20B3A054-5DAF-43D7-B7B2-0906A4AE9482}.png]]


Fully assosiative cache:
- No index, as each cache location must be searched. 
- Full block address must be stored as tag.
- Any block can be in any location.

N-Way Set assosiative cache:
- Each block address is mapped to exactly n cache locations.
- set_count = block_count / n
- index = block_addr mod set_count
- Less prone to location conflicts compared to direct mapped caches.
![[{576C184C-9A5C-4604-A7AB-ECF8D04BD1DC}.png]]

4-way assosiative cache:
![[{0F88DEB4-223A-4C85-A853-8D99BF7D01BF}.png]]

3C cache miss classification:
- Compulsary misses: misses that would occur even with a infinitly large cache, eg. first access.
- Capacity misses: misses that would occur even if the cache was fully assosiative.
- Conflict misses: are the misses that occur because the cache is not fully associative (i.e., a given block can only  be placed in n locations and n is not all blocks in the cache).


Seperate and unified caches:
- Seperate data and instuction L1 cache lets CPU fetch instruction and read data simultaniously.
- Else, unified caches most common.
- Seperate L1 cache also lets us: exploit knowledge about the data like instruction format, and exploit knowledge about accesses.

Write buffer:
- Writing to lower-level memory, such as L2, L3 or RAM—takes time because it is slower.
- Without a write buffer, the CPU may stall, meaning it pauses until the write finishes.
- A write buffer temporarily stores the data and its destination address, allowing the CPU to continue executing while the write completes in the background.
- A merging write buffer combines writes to consecutive memory locations into one larger transfer, which is usually more efficient than several small transfers.

### Cache design options


Cache design choices:
- Decide how to handle writes and when to allocate cache space.
- Decide which blocks to evict when space is needed.
- Decide whether blocks can appear in multiple cache levels.
- Decide how many cache misses can be handled simultaneously.

Write-back and write-through:
- Write-back: Update the cached copy. Write it to lower-level memory when the modified block is evicted.
- A dirty bit tracks whether a block has been modified.
- Write-back reduces writes to lower-level memory, but requires more complex hardware.
- Write-through: Every write is also sent to lower-level memory.
- Write-through is simpler, but uses more write bandwidth.

Write allocation:
- Determines what happens on a write miss.
- Write-allocate: Bring the block into the cache and update it there.
- No-write-allocate: Send the write to lower-level memory without bringing the block into this cache.
- Typical combinations are write-back + write-allocate and write-through + no-write-allocate.

Read allocation:
- Determines when a cache location is allocated for a missing block.
- Allocate-on-fill: Allocate the location when the requested block returns from lower-level memory.
- Existing blocks remain available while waiting, which may improve performance, but adds complexity.
- Allocate-on-miss: Reserve a cache location as soon as the miss occurs.

Replacement policy:
- When a new block needs space and all its possible locations are occupied, one existing block must be evicted.
- Random: Evict a randomly selected block. Simple to implement.
- FIFO: Evict the block inserted longest ago. Must track insertion order.
- LRU: Evict the least recently used block. Must track usage order on every access.
- LRU exploits temporal locality, but becomes expensive with high associativity.
- Pseudo-LRU: Approximates LRU with simpler hardware.

Inclusive and exclusive caches:
- Inclusive: Every block in a higher-level cache also exists in the next lower-level cache. For example, every L1 block is also in L2.
- Inclusivity helps track cached copies, but duplication reduces the total amount of unique data the hierarchy can hold.
- Maintaining inclusivity adds overhead, such as invalidating an L1 copy when its inclusive L2 copy is evicted.
- Exclusive: A block is kept in only one of the cache levels covered by the policy, allowing more unique data to fit.
- Another option is to enforce neither inclusion nor exclusion: copies may exist at multiple levels, but are not required.

Non-blocking caches:
- Allow cache hits to be serviced while an earlier miss is still being resolved.
- Can support multiple outstanding misses, overlapping their waiting times.
- This is called memory-level parallelism (MLP).
- Requests for different words in the same missing block can be merged into one block fetch.

MSHRs:
- Miss Status Holding Registers (MSHRs) track outstanding cache misses.
- Store the missing block’s address and information about the requests waiting for it.
- The number of MSHRs limits how many different missing blocks can be tracked simultaneously.
- When all MSHRs are occupied, a new miss requiring another entry must wait.
- Adjusting the available MSHRs can limit a core’s MLP and memory bandwidth consumption.

### Virtual memory

Virtual memory:
- Programs use virtual addresses, which are translated into physical addresses in RAM.
- Each process has its own virtual address space.
- The virtual address space can be much larger than the available physical memory.
- Only the currently needed portions must be present in RAM.

Address translation:
- Virtual memory is divided into fixed-size pages.
- Physical memory is divided into equally sized page frames.
- An address consists of a page number and a page offset.
- Translation changes the virtual page number into a physical frame number.
- The page offset stays unchanged because the byte’s position within the page stays the same.

Page tables:
- Store the mappings between virtual pages and physical frames.
- Forward page table: Look up a mapping using the virtual page number.
- Inverted page table: Has one entry per physical frame, recording which virtual page occupies it.

Translation lookaside buffer (TLB):
- A small hardware cache holding recently used address translations.
- Avoids looking up the page table in memory for every access.
- Instruction and data accesses can use separate I-TLBs and D-TLBs.
- TLB hit: The translation is available immediately from the TLB.
- TLB miss: Look up the translation in the page table, using hardware or software.
- A TLB miss does not necessarily mean a page fault: the page may already be in RAM.

Cache and TLB:
- In a straightforward physically addressed cache, the TLB first translates the virtual address.
- The resulting physical address supplies the cache’s tag, index and block offset.
- The cache then checks whether it contains the requested data.

Demand paging:
- Pages are brought into RAM when they are needed.
- Accessing a page that is not currently in RAM causes a page fault.
- The operating system handles the fault and loads the required page, potentially replacing another page.
- Disk access is slow, so the waiting process is paused while other processes can run.
- Once the page is available, the waiting process can resume.

Memory protection:
- Processes should not access or modify each other’s private memory.
- The same virtual address in two processes can map to different physical locations.
- Processes can intentionally share memory by mapping virtual pages to the same physical frames.
- Page permissions control allowed accesses, such as read-only or writable memory.

Virtually indexed, physically tagged cache (VIPT):
- Uses bits from the virtual address to select a cache set.
- Performs the cache lookup and TLB translation in parallel.
- Uses the translated physical tag to verify that the selected cache entry is the correct block.
- Typically takes the cache index from bits within the page offset, since these do not change during translation.
- Reduces access latency by overlapping cache lookup with address translation.

### Out-of-order loads and stores

Memory operation:
- Address calculation: Calculate the virtual address, often by adding a register value and an offset.
- Address translation: Translate the virtual address into a physical address using the TLB.
- Memory access: Read the value for a load, or arrange to write the value for a store.

Loads and stores in an out-of-order processor:
- A load needs the register values required to calculate its address.
- A store needs both its address and the value it will write.
- A load reads from the cache or memory and places the result in a register.
- A store first places its address and value in a store queue/buffer.
- Stores update the cache or memory later, once they are safe to make permanent.

Speculative execution:
- The processor can execute instructions before knowing whether their predicted execution path is correct.
- Speculative loads may bring data into the cache.
- A page fault from a speculative load is only acted on if that load belongs to the correct execution path.
- Speculative stores must not permanently change memory before they are confirmed as correct.
- Speculation can still change cache state, which can enable timing side-channel attacks.

Memory dependencies:
- RAW — read after write: A load needs a value produced by an earlier store.
- WAR — write after read: A later store must not overwrite a value before an earlier load reads it.
- WAW — write after write: Two stores to the same location must leave the value from the later store.
- In the processor organization described, in-order completion preserves WAR and WAW ordering.
- RAW is the main challenge for early loads: a load might read an old value before an earlier store has supplied the new one.

Why execute loads early?
- Loads often begin a chain of instructions that depend on their result.
- Executing a load earlier can allow all those dependent instructions to begin earlier.
- Memory dependencies are harder to identify than register dependencies because addresses must first be calculated.
- Two important techniques are load bypassing and load forwarding.

Load bypassing:
- Allows a load to execute before earlier stores when it does not depend on them.
- Example: an earlier store writes to address A, while a later load reads from a different address B.
- The load can proceed without waiting for the store.
- If an earlier store’s address is unknown, executing the load early requires speculation and a later correctness check.

Load forwarding:
- Supplies a load directly from an earlier store in the store queue/buffer.
- Example: a store writes A = 5, followed by a load from A.
- Even if the store has not reached the cache yet, the load can receive 5 directly from the buffered store.
- If several earlier stores write A, the load must receive the value from the most recent store before that load in program order.

Store queue and store buffer:
- Hold stores whose values have not yet been written to the cache or memory.
- In the slides, finished stores have calculated their addresses and values, but may still be speculative.
- A speculative store can be discarded if its execution path was incorrect.
- Completed stores are non-speculative and wait in the store buffer to be written to the cache or memory.
- Loads receive priority in the illustrated design because other instructions often depend on their results, while store delays can be buffered.

Searching the store queue/buffer:
- The newest value may be in a pending store rather than in the cache.
- A load therefore checks the store queue/buffer for a matching address.
- Uses associative comparisons, often implemented with content-addressable memory (CAM).
- Hardware must handle multiple matching stores and select the correct most recent older store.
- This makes the store queue/buffer complex.

Limitation of executing memory operations in order:
- Once all earlier stores have executed, their addresses and values are available for checking and forwarding.
- However, waiting for all earlier stores delays loads even when they access unrelated addresses.
- This limits instruction-level parallelism (ILP).

Problem with out-of-order loads:
- An earlier store may still be waiting to execute when a later load runs.
- Its value may not yet be in the store queue/buffer, and its address may still be unknown.
- The load could therefore read an outdated value from the cache.

Finished load buffer:
- Tracks loads that have executed but have not yet completed.
- Stores their addresses and loaded values.
- When an earlier store completes, its address is checked against younger loads in the buffer.
- If there is no matching address, those loads did not depend on that store.
- If a load ran too early and read the wrong value, it and the instructions after it must be discarded and re-executed.
- A load’s entry is removed when the load completes.

Memory dependence prediction:
- Predicts whether a load depends on an earlier store.
- Helps decide whether the load should wait or can execute early.
- Aims to preserve the performance benefit of early loads while reducing expensive re-execution.




















## 7 - The interval model


What is Computer science?
![[{FFDFC701-4A0D-4D85-91CD-0A8640BEB34E}.png]]
Evaluation requirements:
- Validity: How well are you measuring.
- Reliability: Are the result stable and consistent.
- Reproducibility: Do you provide enough information for your independent researchers to verify findings.
- Other issues: Implementation must be correct, and models must be sound.


Computer architecture Evaluation options:
- Analytical modeling: Early studies and large design spaces, black-box vs. white-box models. You can quickly explore thousands of possible combinations of cache size, processor width, and memory latency. These combinations form the design space.Uses knowledge of how the processor works to construct equations (white box) and Predicts performance from relationships between inputs and outputs, without explicitly describing the internal mechanisms (black box).
- Simulation: A simulator represents processor components and follows how instructions move through them. You change the simulated cache size and run a program to see what happens. Its advantage is capturing interactions. For example, a cache miss does not necessarily stop all execution: an out-of-order processor may execute other independent instructions while waiting. A detailed simulator can represent that overlap.
- Experiments on real hardware: Reliability: Background programs, temperature, and changing clock speeds can make repeated runs differ. Validity: An apparent cache benefit might actually come from another difference between the processors you compare. Effort: Testing a new cache design may require building new hardware.

Sum:
- Analytical model: Explore many ides and quickly identify promising designs.
- Simulation: Investigate selected designs and examine behaviour and interactions.
- Hardware experiments: Check physical behavior to see what happens in actual implementation.


Interval analysis:
- An analytical performance model for out-of-order processors.
- Mechanistic (white-box) and not empirical (black-box).
- Models the mechanisms in the processor that lead to performance realted behavior, such as cache miss and branch mispredict.
- Empirical models differ as they use a alot of data and program behaviour to use machine learning to find relationships in performance.
- Both can be accurate and used together (hybrid), but mechanistic modeling gives improved understanding of architecture.

Sniper simulator:
- Sniper uses interval modeling to simulate CPU performance.
- Predictions have up to about 25% error in the reported results.
- Simulation runs about 200× faster than detailed cycle-accurate simulation.
- Useful for quickly studying systems where CPU core details are not the main focus.
![[{4DF8BE3F-6E1F-4B7C-929F-0E5028C14C0A}.png]]

### Interval modeling


Alpha 21264 cpu example:
- Can fetch 4 IPC and execute upto 6 IPC.
- But SPEC benchmarks shows 1.5-2.5 useful IPC and Database application shows 0.5 useful IPC.
- Why the difference (possible factors)?
	- Limited ILP (instruction-level parallelism): Instructions depend on each other, so they cannot all execute together.
	- Instruction-cache misses: The CPU waits for instructions.
	- Branch mispredictions: The CPU follows the wrong path, discards that work, and restarts on the correct path.
	- Data-cache misses: Instructions wait for required data.

![[{3424ACFE-449A-419B-9D40-3B2C5F28BF17}.png]]

Is ILP limiting factor?:
- The instruction window holds instructions waiting to execute.
- With more instructions to choose from, the CPU is more likely to find independent work.
- The graph therefore shows potential IPC increasing as window size increases.
- The slide’s answer is no, assuming a balanced processor design with large enough window size, enough ALU and other resources and minimal cache miss/ branch penalties.
- Total execution time in cycles, assuming balanced design with B the width of  processors and N total instruction count: \[C] = \[N]/\[B]



Instruction cache misses?:
- If f4 is correctly predicted and next instruction therefore is g, but I-cache miss occurs, assume miss latency of 10 cycles. The instructions in pipleline and instruction window completes, then we wait for the g instruction to enter the frontend pipeline window / execution. 
- This makes extra execution time per I-cache miss similar to the rigid I-cache miss latency (shown in simulator).
- New equation: \[C] = \[N]/\[B] + \[M_IL1] \* \[L_IL1] + \[M_IL2] \* \[L_IL2]
- New equation: \[Cycles] = \[Number of instructions]/\[Width of processors] + \[Misscount I-L1] \* \[Penalty I-L1] + \[Misscount I-L2] \* \[Penalty I-L2]

![[{36EB1C5C-494A-4A0F-AF7D-279D8FD9D7F3}.png]]

Branch mispredictions?:
- If f4 is incorrectly predicted taken, the CPU fetches and may execute instructions from further loop iterations instead of g. When f4 executes, the CPU discovers the mistake and discards the instructions from the wrong path. It then fetches g, which must pass through the frontend pipeline before entering the instruction window / execution.
- This makes extra execution time per branch misprediction approximately branch resolution time + frontend pipeline refill time.
- Branch resolution time is the time from f4 entering the instruction window until it executes.
- New equation: \[C] = \[N]/\[B] + \[M_IL1] \* \[L_IL1] + \[M_IL2] \* \[L_IL2] + \[M_br] * (\[C_res] + \[L_fe]).
- New equation: \[Cycles] = \[Number of instructions]/\[Processor width] + \[Miss count I-L1] \* \[Penalty I-L1] + \[Miss count I-L2] * \[Penalty I-L2] + \[Branch misprediction count] * (\[Branch resolution time] + \[Frontend refill time]).
![[{C68AC694-B9B7-47C1-8ECE-0D181575E1A4}.png]]
Data cache miss?:
- Short-latency misses (L1 miss):
	- Short L1 D-cache miss delays can be mostly hidden through out-of-order execution.
	- This requires enough independent instructions and sufficient processor resources.
	- Therefore, the model does not add a separate penalty for short L1 D-cache misses

- Long-latency misses (L2/L3 miss):
	- If c2 also misses in L2, the CPU requests the data from DRAM, assuming a latency of 250 cycles. The outstanding request is tracked in an MSHR (Miss Status Holding Register). Independent instructions continue executing, but c2 blocks in-order completion, so later instructions cannot retire. The instruction window fills up, preventing new instructions from entering. When the data returns, c2 completes and execution can progress again.
	- Unlike an I-cache miss, which eventually empties the instruction window, a long D-cache miss causes it to fill up.
	- The CPU can hide only a small part of this long delay.
	- Extra execution time for one isolated L2 D-cache miss ≈ L2 miss latency, which is the DRAM access time here.
	- Memory-level parallelism (MLP) can help overlapping some of the waiting times for different data. Requires MSHR and DRAM bandwidth. The instructions must also be within W distance.
- New equation: \[C] = \[N]/\[B] + \[M_IL1] \* \[L_IL1] + \[M_IL2] \* \[L_IL2] + \[M_br] * (\[C_res] + \[L_fe]) + \[M_non-overlapping_DL2] \* \[L_DL2]
- New equation: \[Cycles] = \[Number of instructions]/\[Processor width] + \[Miss count I-L1] \* \[Penalty I-L1] + \[Miss count I-L2] \* \[Penalty I-L2] + \[Branch misprediction count] * (\[Branch resolution time] + \[Frontend refill time]) + \[Non-overlapping D-L2 miss count] * \[Penalty D-L2]
![[{56543D5D-CEA8-454C-9CE4-774CA2697AB5}.png]]

Complete analytical model:

![[{9FB9FAFE-83C0-4F36-AADB-6890C13DB29B}.png]]
CPI stack:
- Dividing every part by number of instructions gives a CPI stack, showing contribution of Cycles per instruction.

![[{809AFD97-E82A-4FA6-9EE4-F8F532DB9932}.png]]
Insights from interval modeling:
- Not limited by ILP: Assuming balanced processors, OOO execution hodes short latency I-cache misses.
- Limited by mispredicted branches: Cost equal to branch resolution time + front-end refill time.
- Limited by I-cache misses: Cost equal to access count and access time to next level in hierarchy. Independent of pipeline depth.
- Limited by D-cache misses: Only long latency misses, measured by non overlapped count and penalty. MLP helps performance as long as DRAM and MSHR is sufficient.

![[{2EF307CA-3AA4-409B-8740-D6AA5F956CD3}.png]]![[{C001CAB5-AC70-4D97-AFB0-3034D4571230}.png]]

OOO vs In-order Architectures:
- In order: execution follows program order, determined by software (programmer/compiler).
- Limitations: An instruction stall blocks entire pipeline.
- Examples: IBM Power6 (general purpose), Intel Atom (Embedded), Sun niagara (Application specific).
- Advantages: ILP analysis is done by compiler, analysis in hardware is limited. Hardware is less complex allowing higher frequency and less power consumption.

![[{2A0553B3-52C2-464E-A88A-2B48C93343B5}.png]]

Why is OOO better?
- Hides inter-dependences better.
- Hides short execution latencies better like L1 d-cache misses.
- Cost of mispredicted branch is higher though, because of branch resolution time.
- Cost of higher level cache is also smaller on OOO by using MLP.
- Cost for instruction cache misses is identical.

Sum:
- Interval modeling estimates performance from normal execution plus major delays.
- A balanced CPU needs enough backend resources to keep up with the frontend; buffer sizes must grow roughly with the square of pipeline width.
- Main delays: branch mispredictions, instruction-cache misses, and long data-cache misses.
















## 8 - Microarchitectural Design Options







Scoreboarding:
- Alternative to register renaming to hinder WAR and WAW hazards, but also RAW hazard.
- Stalls instructions more oftern than RR.
- Two stages needed for issue and operand fetch.
- Scoreboard keeps track of which registers are being used as RD in active instructions.
- Instructions in issue can issue if: required functional unit is available and no active instruction has same destination register. This takes care of WAW hazards.
- Instruction can fetch its operands when both operands are available. Meaning no in flight instructions are writing to the instructions input registers. Takes care of RAW.
- Functional unit executes instruction and notifies scoreboard when execution is complete.
- Instruction cannot write back to the register file if preceding instruction has yet to fetch operands, and one of the operands is this functions RD. Takes care of WAR hazards.
![[{B13DA078-B52F-4319-A3AB-52A5644B2CC9}.png]]
How Tomasulo works
- Instructions enter reservation stations.
- Operands are stored as values if ready, or tags identifying pending results.
- Instructions execute when their operands and an execution unit are ready.
- Results are broadcast to waiting instructions and registers.
- Register renaming removes WAR and WAW hazards; RAW dependencies require waiting.


Compared with scoreboarding:
- Scoreboarding: A central scoreboard tracks dependencies; Tomasulo distributes tracking across reservation stations.
- Scoreboarding: Stalls issue for WAW hazards and writeback for WAR hazards; Tomasulo avoids both through renaming.
- Both: Allow out-of-order execution while preserving RAW dependencies.

### Out-of-order vs. In-order performance


In-order cores still prevelant:
- Instruction execution in program order, determined by software (programmer/compiler).
- Limitation: An instruction stall blocks entire pipeline.
- Examples: IBM power 6 (general purpose), Intel atom (embedded), application specific (Sun Niagara).

In-order advantages:
- Less complex hardware.
- Higher clock frequency and less power consumption.
- ILP analysis is done by compiler and limited in HW.

Performance comparison:

![[{D9C36904-94BF-4A7E-9463-B2CC9B988C3E}.png]]
What makes OOO perform better:
- Hides instruction dependeces better using ILP.
- Hides non-unit execution latencies better such as short-latency D-cache misses.
- Cost of mispredicted branches is however bigger on OOO because of branch resolution time.
- Cost of L2/L3/LLC is smaller because of MLP.
- Cost for instruction cache misses are the same.


### Architectural design options:

Instruction ordering by stage:
- Issue, dispatch, execution and completion (commit/WB).
- The degree where instructions can deviate from program order is heavily dependent on the microarchitectural techniques implemented.
- Most important is that hazards are handled.

Processor design tricks, can be assembled in different ways:
- Dataflow execution (example Tomasulo).
- Scoreboarding.
- Prediction and speculation.
- Caching.
- Register renaming.

Alternative Scoreboard based Microarchitechture:
- Issue/OF: An instruction can issue when both ops are available and FU. Takes care of RAW hazards.
- WB: Result is written to rename register. Increases parallelism because register file is used for buffering and not the registers in FU. Rename register is promoted to arch register when the instruction is the oldest in-flight.
![[{97A1AF64-4C33-4ADD-8175-DCBB92C7D792}.png]]

Dependency chains:
- Sequence of dependent instructions.
- Many dependency chains follow this pattern: 
	- Some instruction compute address of a load (Address Generating Instructions / AGIs).
	- Data is loaded from memory.
	- Some computation.
	- Result is written back to register / memory.
- Within loops, we can overlap steps 3 and 4 of one iteration with steps 1 and 2 of later iterations. 

Performance potential:
- Observation 1: Memory hierarchy Parallelism is key to achieving performance.
- Observation 2: Allowing loads + AGIS to go out of order relativ to the rest of instruction stream  closes a significant part of performance gap between in-order stall-on-use and dataflow out-of-order.
![[{20219E2B-717B-46B3-9676-50E89B2E9E4E}.png]]

Iterative Backward Dependency Analysis (IBDA):
- Helps identify each loads AGI.
- When we see a load instruction or previosly identified AGI, mark the instruction that this instruction depends on as AGI.
- For each iteration of loop, the dependency chain grows by one instruciton.

The load Slice Core (ISCA 15):
- Loads and AGIs go to the Bypass (B) instruction queue.
- All other instructions go the A instruction queue.
- Stores go to both queues to avoid hazards though memory.
- Instructions are executed in order within each queue but (potentially) out-of-order across queues.
  ![[{032D3348-08AC-4CFE-BCB3-21E623CAE8DB}.png]]


Take aways:
- Computer design is a bag-of-tricks, and anything goes as long as program is executed correctly.
- Can use different combinatios of techniques to make different microarchitectures, with different strengths (performance, size, cost, efficiency).




## Arm - guest lecture




Why Out-of-order execution?
- More instruction level parallelism.
- Increase performance and efficiency.
- Limit blocking effect of instruction dependencies.
- Not waste energy and power.


![[{5435C271-034F-46FA-94E5-8534D5073376}.png]]
![[{0B671F8D-7C56-4AB6-99FD-34C676C26BA0}.png|221]]![[{936C46E4-2192-4630-BAE3-43EA5AE9AD0B}.png|229]]
#### Fetch:
- In order.
- Retrieves data from instruction cache.

Pre decode:
- Splits induvidual instructions (useful when variable length).
- Identifies branch instructions.

Fetch buffer:
- Queues instructions before next stage.

Return address stack:
- Quickly identify the target address of a return instruction.

Branch Target Buffer:
- A cache for branch prediction targets.

Branch History Table:
- An example of a predictor algorithm based on the taken/not taken history of a branch and its address.


#### Decode:
- In order.
- Decode maps the architectural instructions (machine instruction) to the implementation specific micro-operations (microOps).


#### Register rename
- In order.
- Instruction registers are architectural registers
- By mapping and replacing registers out of a pool of physical registers, dependencies can be resolved.
- A physical register file has often many more registers than the instruction set architecture.
- Eliminates anti dependencies and output dependencies.

#### Dispatch:
- In order.
- Each instruction goes to their respective issue queue and the Reorder Buffer.
- Also checks for full issue queue/reorder buffer, exceptions, mispredictions and fences.




#### Issue queue and execute:
- Out of order.
- Divided into type of instructions (FP, INT, MEM).
- Instruction executes when: Both operands ready, execution unit ready.


#### Reorder buffer.
- Head: Oldest instruction, next to commit.
- Tail: Where you insert the new instructions.
- Manages execeptions, keeps track of speculative instructions, and controls flushing/rolling back of state.
- Releases instructions in program order to the commit stage. 

#### Commit (Complete/retire)
- Final stage; Before, all instruction state is considered speculative. 
- Instruction register state is writte back to the register file.
- An instruction reaching this state marks the actual progress of the software running.




#### Statistical sampling and bias:
- Statistical sampling distributes the runtime over the number of collected samples.
- Time proportional sampling: The probability of sampling an instruction must be proportional to its contribution on overall runtime.
- Golden reference: Detailed baseline for comparison.

![[{FB2922C6-A5D7-4DBC-ADF1-661674A19E68}.png]]


Software profilers:
- Not time proportional due to systemic biases.
- The interrupted program’s saved PC can be ahead of the instruction actually blocking progress.


Frontend-Tagging Profilers:
- Not time proportional due to systemic biases.
- It picks an instruction before it executes. A back-end stall can back up the front end, making it more likely to tag an instruction stuck there than the instruction causing the stall.


Last committed instruction profilers:
- Not time proportional due to systemic biases.
- While a load blocks commit, the last instruction that already committed keeps getting credit for the wait.


Next committing Instruction profilers:
- Not time proportional due to systemic biases.
- During branch recovery, the first instruction to commit afterward can get credit for time lost to the branch.

![[{53D0B8EE-60AB-4E6B-8DE2-3BF20ED43D57}.png]]
#### TIP - Time proportional Instruction Profiling:
- looks at what’s happening at commit when the sample is taken.
- Commit state and who gets sample:
	- Computing: Split it among the \(n\) instructions committing that cycle. Each gets \(1/n\).
	- Stalled: The instruction blocking commit, such as a load waiting for memory.
	- Flushed: The instruction that caused the flush, such as a mispredicted branch.
	- Drained: The next instruction to arrive and commit. An instruction-cache miss can leave the pipeline waiting for it.

Golden reference:

![[{63C3AD88-557E-4482-8A06-EDA1061C2F12}.png]]


#### TEA - Time proportional Event Analysis:

- Time-Proportional Event Analysis uses commit-based sampling and also records which performance events account for the time, such as an L2 data-cache miss or a data-TLB miss. Each instruction carries a performance signature vector with event information. If an instruction is sampled while it’s blocking commit, TEA can wait until it commits to retrieve that record.

- TEA presents this information as per-instruction cycle stacks, which break an instruction’s attributed time down by cause. In the lecture’s LBM example, TEA identified a load slowed by exposed L2 misses. Software prefetching reduced that delay and produced a 1.28× application speedup.

![[{78FCBB33-7015-49F8-B903-264A3CB4B8F0}.png]] 

