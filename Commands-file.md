Multi-raxml runs in parallel a set of parallel programs called commands. 
Each line of the commands file begins with a unique command ID and the command to run. 
For instance, if you have a program mpi_prime that computes all the prime numbers between two integers and store them in an output file:
```
c1 mpi_prime 0 50000 /path/to/output_0_50000
c2 mpi_prime 50000 100000 /path/to/output_50000_100000
c3 mpi_prime 100000 1000000 /path/to/output_100000_1000000
```

By default, multi-raxml will run each of these programs on one core.


