
## MPI

6 function mpi:

```c
#include <mpi.h>
#include <stdio.h>

int main(int argc, char **argv) {
    int rank, size, value = 0;

    MPI_Init(&argc, &argv); // 1
    
    MPI_Comm_rank(MPI_COMM_WORLD, &rank); // 2
    MPI_Comm_size(MPI_COMM_WORLD, &size); // 3

    if (size >= 2 && rank == 0) {
        value = 42;
        // (value*, count, Mpi_type, dest, tag, comm)
        MPI_Send(&value, 1, MPI_INT, 1, 7, MPI_COMM_WORLD); // 4
    } else if (rank == 1) {
        MPI_Status status;
         // (value*, count, Mpi_type, source, tag, comm, MPI_STATUS_IGNORE)
        MPI_Recv(&value, 1, MPI_INT, 0, 7, MPI_COMM_WORLD, &status); //5 
        printf("Rank %d received %d from rank %d\n",
               rank, value, status.MPI_SOURCE);
    }

    MPI_Finalize(); //6
    return 0;
}

```


Barrier:
- `MPI_Barrier(MPI_COMM_WORLD);`
- Synchronization feature of sorts, but not memory fence.

Broadcast:
- `MPI_Bcast (void *buffer, int count,MPI_Datatype datatype, int root, MPI_Comm comm)`
- `MPI_Bcast (&number, 1, MPI_Int, 0, comm);`

Reduce:
- `MPI_Reduce (const void *sendbuf, void *recvbuf, int count, MPI_Datatype datatype, MPI_Op op, int root, MPI_Comm comm);`
- `MPI_Reduce(&value, &total, 1, MPI_INT, MPI_SUM, 0, comm);`
- Other operations: MPI_MAX, MPI_MIN, MPI_PROD.

All reduce:
- `MPI_Allreduce (const void *sendbuf, void *recvbuf, int count, MPI_Datatype datatype, MPI_Op op, MPI_Comm comm);`
- `MPI_Allreduce(&value, &total, 1, MPI_INT, MPI_SUM, 0, comm);`
- Other operations: MPI_MAX, MPI_MIN, MPI_PROD.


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


Structured derived datatype:
```c
#include <stddef.h>  // offsetof

struct reading { int id; double values[3]; };
struct reading r = {7, {21.5, 22.0, 20.5}};

int count = 2;  // Two blocks: id and values
int blocklength_array[] = {1, 3};
MPI_Aint displ_array[] = {
    offsetof(struct reading, id),
    offsetof(struct reading, values)
};
MPI_Datatype oldtype_array[] = {MPI_INT, MPI_DOUBLE};
MPI_Datatype newtype;

MPI_Type_create_struct(count, blocklength_array, displ_array,
                       oldtype_array, &newtype);
MPI_Type_commit(&newtype);
MPI_Send(&r, 1, newtype, 1, 0, MPI_COMM_WORLD);
MPI_Type_free(&newtype);
```

Contiguous derived datatype:
```c
// Contiguous: (element count, element type, &new type)
MPI_Type_contiguous(3, MPI_INT, &type);
MPI_Type_commit(&type);
MPI_Send(&a[0][0], 1, type, 1, 10, comm);
MPI_Type_free(&type);

```

Vector derived datatype:
```c
// Vector: (block count, elements per block, stride in ints, element type, &new type)
MPI_Type_vector(4, 1, 5, MPI_INT, &type);
MPI_Type_commit(&type);
MPI_Send(&a[0][2], 1, type, 1, 11, comm);
MPI_Type_free(&type);

```

Subarray derived datatype:
```c
// Subarray: send a 2×2 tile starting at row 1, column 2.
// Subarray: (dimensions, full sizes, tile sizes, start indices, storage order, element type, &new type)
int sizes[] = {4, 5}, subsizes[] = {2, 2}, starts[] = {1, 2};
MPI_Type_create_subarray(2, sizes, subsizes, starts, MPI_ORDER_C, MPI_INT, &type);
MPI_Type_commit(&type);
MPI_Send(&a[0][0], 1, type, 1, 12, comm);  // Type already includes the offset
MPI_Type_free(&type);
```

Graphs:
- Can arrange ranks in a communicator into a directed graph, where each rank points at its neighbours.
- Heap: Parent = n/2, left = n\*2, right = n\*2 +1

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


Cartesian communicators:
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

```c
// Offset
MPI_Offset offset = (MPI_Offset)rank * sizeof(int);
MPI_File_write_at_all(file, offset, &rank, 1, MPI_INT, MPI_STATUS_IGNORE);

// View
MPI_File_set_view(file, 0, MPI_INT, MPI_INT, "native", MPI_INFO_NULL);
MPI_File_write_at_all(file, rank, &rank, 1, MPI_INT, MPI_STATUS_IGNORE);
```
## Pthreads

Setup:
- `#include <pthreads.h>`
- `-pthread` compiler flag

Creating and joining thread:

```c

// function must be of type void, and argument be void
// use struct if multiple arguments
void *double_number(void *argument) {
    int *number = (int *)argument;  // Must cast argument

    *number = *number * 2; 
    return argument; // Return a pointer 

int main(void) {
    int value = 21;
    
    // our thread
    // can also store in array if many
    pthread_t thread;
    

	// pthread_create(thread address, settings, function, argument)
    pthread_create(&thread, NULL, double_number, &value);
    
    void *result;
    pthread_join(thread, &result); // Wait and collect its returned pointer

    int *answer = (int *)result;
    printf("%d\n", *answer); 

    return 0;
}
```


Mutex:

```c
#include <pthread.h>

static pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
static double pi = 0.0;

void add_partial(double pi_local) {
    pthread_mutex_lock(&lock);
    pi += pi_local;
    pthread_mutex_unlock(&lock);
}
```


Barrier:

```c
#include <pthread.h>

pthread_barrier_t barrier;
pthread_barrier_init(&barrier, NULL, n_threads);  // Before starting workers

// Each worker does this after adding its contribution:
pthread_barrier_wait(&barrier);                  // All contributions are in
if (rank == 0) {
    printf("%f\n", pi);
    pi = 0;
}
pthread_barrier_wait(&barrier);                  // Reset is done

pthread_barrier_destroy(&barrier);     
```


Condition variables:

```c
// Worker waits for ready to become true.
pthread_mutex_lock(&lock);
while (!ready)
    pthread_cond_wait(&cond, &lock);
pthread_mutex_unlock(&lock);

// Producer sets ready and wakes a worker.
pthread_mutex_lock(&lock);
ready = 1;
pthread_cond_signal(&cond);
pthread_mutex_unlock(&lock);

```


## OpenMP

Usage:
- `#include <omp.h>`
- `-fopenmp` compile flag


Mutex:
```c
omp_lock_t lock; // should be global

omp_init_lock ( &lock ); // called before parallel  region

omp_set_lock ( &lock ); // called before critical section
omp_unset_lock ( &lock ); //called after critial code.

omp_destroy_lock ( &lock ); // called after parallel section
```


Barrier:
```c
#pragma omp barrier

// dont need after work directives as they have implicit barriers
```


Other common OpenMP directives:
- `#pragma omp parallel` parallel basic block.
- `#pragma omp for` divides for loop iterations among threads.
- `#pragma omp parallel for` Combines the above: starts a parallel region and divides the loop among its threads.
- `#pragma omp single` One thread executes the block; the others skip it.
- `#pragma omp critical` Allows only one thread at a time into the protected block. Every thread that reaches it gets a turn.
- `#pragma omp atomic` Protects a supported operation on one memory location, such as counter++.
- `#pragma omp master`, doesnt come with barrier

Thread information
-  `omp_get_max_threads();` return max number of possible threads outside of parallel region, 
- `omp_get_num_threads();` returns how many threads in team.
- `int tid = omp_get_thread_num();` to get id.

Sections:
- Can also use `#pragma omp parallel sections`

```c
#pragma omp parallel
{
	#pragma omp sections
	{
		#pragma omp section
		{ /* Section #1 */ }
		
		#pragma omp section
		{ /* Section #2 */ }
		
		#pragma omp section
		{ /* Section #3 */ }
		
	}
}
```

Schedule:
- clause that the for directive can use to direct how to partition the loop/iteration. `schedule(kind, blocksize)`
- Blocksize is optional, but decides the minimum amount of iterations to distribute to a thread at a time. Too small blocksize causes unecessary scheduling but greater flexibility, large blocksizes allows for more efficient scheduling/distribution but can limit parallelism if too large.
- Kind:
	- Automatic: Default, lets compiler/runtime choose a way to distribute. Good for nested loops / multidim arrays.
	- Runtime: Will search for shells environment variable "OMP_SCHEDULE" to choose what to use eg. "static, 4", "dynamic, 16" or "guided, 8".
	- Static: Predetermined partitioning, eg. roundrobin with chosen blocksize.
	- Dynamic: The next available thread gets next available work. Good pattern for load balancing the work, for web servers, transactional databases and other systems where there is an "infinite" stream of work. Can also be used with finiste streams if wanting load balancing.
	- Guided: Starts with big blocks abd gradually shrink down to given block size, to attempt making the different threads reach the end barrier at similar times.

Timing in OMP:
- `double start/end = omp_get_wtime(void);`
- Works like mpi timing.


Tasks:
- can use `#pragma omp task { task (); }`
- can also use `#pragma omp taskwait` to wait for all spawned tasks to finish.

```c
#pragma omp parallel
{
	#pragma omp single
	start_the_circus(); // one thread starts the recursive function, which will create enough parallel work/tasks
}
```

```c
// calling a function into a task
#pragma omp task
some_useful_function ( arg1, arg2, arg3 );

// can also define the function with omp task and then it will be ran as a task
#pragma omp task
void some_useful_function ( int arg1, int arg2, int arg3) { … }
```

```c
#pragma omp parallel
{
    #pragma omp single
    {
        for (int start = 0; start < 1200; start += 100) {
            #pragma omp task firstprivate(start)
            {
                // Ordinary function with a sequential inner loop.
                do_something(data + start, 100);
            }
        }

        #pragma omp taskwait
    }
}
```


## CUDA

Example function and call:
```c++
#include <cuda_runtime.h>
#include <stdio.h>

__global__ void hello()
{
    printf("Block (%u, %u, %u), thread (%u, %u, %u)\n",
           blockIdx.x, blockIdx.y, blockIdx.z,
           threadIdx.x, threadIdx.y, threadIdx.z);
}

int main()
{
    dim3 grid(2, 2, 2);   // 2 × 2 × 2 blocks in the grid
    dim3 block(2, 2, 2);  // 2 × 2 × 2 threads in each block

    hello<<<grid, block>>>();
    cudaDeviceSynchronize();  // Wait for the GPU before exiting
    return 0;
}
```

```c++
#include <cooperative_groups.h>
#include <cuda_runtime.h>
#include <stdio.h>

namespace cg = cooperative_groups;

__global__ void add_values()
{
    cg::thread_block group = cg::this_thread_block();
    int id = group.thread_rank();

    __shared__ int values[4];
    values[id] = id + 1;

    group.sync();  // Wait for all four threads to finish writing

    if (id == 0) {
        printf("Sum = %d\n", values[0] + values[1] + values[2] + values[3]);
    }
}

int main()
{
    add_values<<<1, 4>>>();
    cudaDeviceSynchronize();
    return 0;
}
```

