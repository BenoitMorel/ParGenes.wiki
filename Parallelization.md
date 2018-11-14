
## Choosing the parallelization scheme

**We recently found some instabilities in the OpenMP implementation. Please prefer using the MPI (default) implementation**

ParGenes provides an MPI (`--scheduler split`) and an OpenMP (`--scheduler openmp`) implementations.
 * Use MPI when running on a multiple nodes architecture (e.g. clusters).
 * Use OpenMP when running on your personal laptop or on a single node.
If you are not sure about which one to use, stay with MPI (the default one).

## Choosing the number of cores

Warning: the number of cores should always be at least 2.

### Find the recommended number of cores with ParGenes

When running ParGenes on a cluster, you might want to know the maximum number of cores you can request without wasting computational resources. To determine this optimal number of cores, you can first perform a dry run: set the number of cores to at least 2 (`-c 2` or more), and add `--dry-run` to your command line. In the dry run mode, ParGenes only reads the MSA files and tries to guess the optimal number of cores to use. This number is printed in the logs (for instance `Recommended number of cores: 14`). 

Please remember that this recommended number of cores is only a guess from ParGenes.

### Decide the number of cores to allocate

To decide how many cores to allocate to your ParGenes job:
* Do never exceed the number of physical cores your hardware has, even if ParGenes recommends more cores (ParGenes does not know anything about your hardware).
* Exceeding the recommended number of cores will not slow down ParGenes, but might be a waste of resource. 
* It is always ok to allocate less cores than recommended. If ParGenes recommends 100 cores but you only allocate 50 cores, the overall runtime is likely to be twice slower. But if you are working on a cluster, it might be worthed it querying 50 cores only to wait less time for the job to be started. 

