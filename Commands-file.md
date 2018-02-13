Multi-raxml runs in parallel a set of parallel programs called commands. 
Each line of the commands file consists in:
* the command ID (unique)
* the number of ranks that should be allocated to run this command (must be a power of 2)
* the estimated sequential computational cost of the command (can be set to 1 if unknown) 
* the command to run. 

For instance, if you have a program mpi_prime that computes all the prime numbers between two integers and store them in an output file:
```
c1 1 1 mpi_prime 0 50000 /path/to/output_0_50000
c2 1 1 mpi_prime 50000 100000 /path/to/output_50000_100000
c3 8 9 mpi_prime 100000 1000000 /path/to/output_100000_1000000
```
