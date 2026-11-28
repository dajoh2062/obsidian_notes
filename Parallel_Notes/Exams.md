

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


