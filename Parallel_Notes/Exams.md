

## 2023

## 1

1. False
2. True
3. False
4. True
5. True
6. False
7. True
8. True
9. True
10. True?

### 2

1. Dynamic scheduling means the next available work, while guided starts with a big block chunk size, then scales the block size down toward the end of domain. This is to try make the different threads have even work all the way to end of domain, and to decrease overhead in the beginning.  
2. False sharing is when two cores both need the same cache line, and ownership of that line repeatedly moves between the two cares. This causes delay similar to full cache miss.

### 3

1. Superlinear speed is when we achieve a speedup of more than n times the sequential version when we parallelize it n processes or threads. This happens because the work and data is split amongst multiple processor cores, giving us more data and instruction cache. This makes a larger portion of data/instructions available at a lower latency. 
2. T(n) = n*(L + 512/B)

### 4

1. Thread divergence is when not all threads inside a executing warp take the same branch, and a lot of threads can end up having to wait for the rest of threads taking the branch (loop iteration, if statement and so on). This can cause a lot of threads to be idle and stall performance.
2. A thread block is a partition of the grid domain, and can consist of a different amount of threads than a warp. A warp is the group of threads that can execute on the functional unit simotaneously. A block can consist of multiple warps, or group of threads smaller than the warp size. Thread block vs. warp. A thread block is a programmer-defined group of threads in a grid. Its threads can cooperate through shared memory and block-wide synchronization. The GPU divides each block into 32-thread warps for scheduling. For example, a 48-thread block uses one full warp and one warp with 16 active lanes.
3. It is advantageous to have the thread blocks and warps of the same size (or block size a multiple of warp size) to make sure we get full utilization of the functinal units, who execute a warp at a time each. Also having the blocksize be same as warp size makes it so we get 100% residence. Occupancy measures how many warps are resident on a streaming multiprocessor (SM) relative to its maximum. The SM’s block limit, register usage, and shared memory usage can all limit occupancy, even with full warps

### 5

```OpenMP
#define _XOPEN_SOURCE 600
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <math.h>

#include <omp.h>

typedef struct {
	float x, y;
} point_t;

float distance ( point_t *a, point_t *b ) {
	float dx, dy;
	dx = a->x - b->x;
	dy = a->y - b->y;
	return sqrt ( dx*dx + dy*dy );
}

int main ( int argc, char **argv ) {

	int64_t N = (argc>1) ? strtol(argv[1],NULL,10) : (1<<8);
	point_t *list = malloc ( N*sizeof(point_t) );
	
	for ( int64_t n=0; n<N; n++ )
		scanf ( "%f %f\n", &(list[n].x), &(list[n].y) );


	float sum = 0.0;
	
	#pragma omp parallel
	{
		float partialsum = 0.0;
		
		#pragma omp for nowait
		for ( int64_t i=0; i<N; i++ )
			for ( int64_t j=i+1; j<N; j++ )
				partialsum += distance ( &list[j], &list[i] );
		
		#pragma omp atomic
		sum+=partialsum;
		
	}
	
	printf ( "Avg. distance %f\n", sum / (float)N );
	free ( list );
	exit ( EXIT_SUCCESS );
}


```


### 6


```MPI

/* TODO #1: Declare datatypes for border exchange */

MPI_Datatype border_col;
MPI_Datatype border_row;

/* TODO #2: Create and commit vector types for the border exchange */

MPI_Type_vector (img_slice[0], 1, img_slice[1] + 2, mpi_pixel, &border_col);
MPI_Type_commit (&border_col);

MPI_Type_vector (1, img_slice[1]+2, img_slice[1] + 2, mpi_pixel, &border_row);
MPI_Type_commit (&border_row);



/* TODO #3: Implement the border exchange */
void border_exchange ( void ) {
	height = img_slice[0];
	width  = img_slice[1];

	MPI_Sendrecv (
		&IMG(0, width-1, r), 1, border_col, east, 0, 
		&iIMG(0, -1, r), 1, border_col, west, 0,
		cart, MPI_STATUS_IGNORE
	);
	
	MPI_Sendrecv (
		&IMG(0, 0, r), 1, border_col, west, 1, 
		&IMG(0, width, r), 1, border_col, east, 1,
		cart, MPI_STATUS_IGNORE
	);
	
	MPI_Sendrecv (
		&IMG(0, -1, r), 1, border_row, north, 2, 
		&IMG(height, -1, r), 1, border_row, south, 2,
		cart, MPI_STATUS_IGNORE
	);
	
	MPI_Sendrecv (
		&IMG(height-1, -1, r), 1, border_row, south, 3, 
		&IMG(-1, -1, r), 1, border_row, north, 3,
		cart, MPI_STATUS_IGNORE
	);

	
	
	
	}

```




## 2023 Autumn


### 1

1. False, it will sync all threads in the block?
2. True.
3. True.
4. False.
5. True.
6. False.
7. True.
8. False.
9. False.
10. True.


### 2 

1. The ready communication mode assumes the receiver has already started receiving the communication, whiile synrhonized mode must wait for receiver to confirm communication before returning.
2. 

```

if ( rank = 0 ){
	arrived = 0
	while ( arrived < number_of_ranks ):
		receive id from any rank
		arrived = arrived + 1
	for all id > 0:
		send ack to rank id
}
else{
	send id to rank 0
	receive ack from rank 0
}

```

### 3

1. Posix threads are different threads within the same process that run on the CPU core(s), and the different threads have their own stack but share heap memory. CUDA threads are threads that run on the GPU. Another difference is that threads within the same warp (group of 32 threads typically) have to do the same form of computation at a give time, but pthreads can be doing completely different instructions.  

2. By shared memory spaces in CUDA we mean the L1 cache in each unit, where threads within the same block can share memory. Global memory is L2 cache and vram, where all threads in grid can access the same information, much larger and slower. Shared memory is explicitly managed with code, but global memory uses regular instructions.

### 4


S(p) = 1 / f = 1 / 0.8  = 12.5


### 5.1
A race condition occurs when several threads try the same resource/variable at the same time, leading to non-deterministic outcome such as:
- A variable being updated
- A file being written to
Two threads increment a shared counter without synchronization. The counter starts at 0. If both threads read 0 before either writes, they each compute 1 and write it back. The counter ends at 1 instead of 2, so one increment is lost.


### 5.2

In openMP, we can use the  `#pragma omp critcal` if we want to prevent race condition for instructions in a given code block, or `#pragma omp atomic` if the code we want to prevent race conditition for is just one line such as `i++`;
Another way to do this is to declare an omp lock t variable for the section, require entering threads to obtain it with omp set lock operations, and release it with omp unset lock operations

### 6

```
int rest = height % size;
int min_height = (height-rest)/size;

int local_height, local_origin;

if(rank < rest){
	local_height = min_height + 1;
	local_origin = rank*(min_height + 1);
}

else{
	local_height = min_height;
	local_origin = rest*(min_height+1) + (rank-rest) * (min_height); 
}

for( int r=1; r<size; r++ ) {
	int recv_height = height/size;
	if(r<(height%size))  recv_height ++;
	MPI_Recv (
		local_map, recv_height*width, MPI_FLOAT, r, 0,
		MPI_COMM_WORLD, MPI_STATUS_IGNORE
	);
	fwrite ( local_map, sizeof(float), recv_height*width, output );
}

```


### 7

1. Create a version of the write map function in the form of a CUDA kernel whichcan be called with thread blocks of size 4 × 4.

```c++
#include <cooperative_groups.h>
namespace cg = cooperative_groups;

__global__ void write_map(float *map){
	
	cg::thread_block block = cg::this_thread_block();
	
	int i = (int)(block.group_index().x * blockDim.x + 
	block.thread_index().x )
	
	int j = (int)block.group_index().y * blockDim.y + 
	block.thread_index().y;
	
	if( i>=rows || j>=cols)return;
	

	float y = (2*i-height) / (float)height;
	float x = (2*j-width) / (float)width;
	float rad = sqrt(y*y+x*x);
	if ( rad < 1.0 )
		MAP(i,j) = rad;
	else
		MAP(i,j) = 1.0;
		
	
}


```

```cuda
#define BLOCK 4
__global__ void write_map ( float *map ) {

	int i = blockIdx.y*BLOCK+threadIdx.y;
	int j = blockIdx.x*BLOCK+threadIdx.x;
	
	float y = (2*i-height) / (float)height;
	float x = (2*j-width) / (float)width;
	float rad = sqrt(y*y+x*x);
	
	if ( rad < 1.0 )
		MAP(i,j) = rad;
	else
		MAP(i,j) = 1.0;
}
```
2. Create a version of the main() function which
	- allocates the floating-point array in GPU device memory instead,
	- calls your write map kernel using 4 × 4 thread blocks, and
	- copies the result into a host memory buffer, before passing it to save imag

```c++
int main () {
	
	size_t size =  width*height*sizeof(float); 
	
	float *dmap;
	cudaMalloc((void**)&dmap, size);
	
	dim3 gridBlock(640/4,480/4,1);
	dim3 threadBlock(4,4,1);
	write_map<<<gridBlock,threadBlock>>>(dmap)
	
	
	
	float *map = malloc (size);
	cudaMemcpy(map, dmap, size, cudaMemcpyDeviceToHost);
	cudaDeviceSynchronize();
	save_image ( map );
	

	cudafree(dmap);
	free ( map );
	exit ( EXIT_SUCCESS );
}
```

```cuda
#define BLOCK 4
int main () {
	dim3 gridBlock(640/BLOCK,480/BLOCK);
	dim3 threadBlock(BLOCK,BLOCK);
	float *map;
	cudaMalloc ( (void **)&map, width*height*sizeof(float) );
	write_map<<<gridBlock,threadBlock>>>(map);
	
	float host_map[height*width];
	cudaMemcpy (
	host_map, map, 640*480*sizeof(float), cudaMemcpyDeviceToHost
	);
	
	cudaDeviceSynchronize();
	save_image ( host_map );
	cudaFree ( map );
	exit ( EXIT_SUCCESS );
}
```