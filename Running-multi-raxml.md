After [building](https://github.com/BenoitMorel/multi-raxml/wiki/Getting-and-building-multi-raxml) multi-raxml, you can run it from a terminal. Please note that you should always run it with `mpirun -np 1`. Multi-raxml will then spawn other MPI ranks itself.

Syntax:
```
mpirun -np 1 ./build/multi-raxml --spawn-schedule commands_file output_dir available_ranks chunk_size
```

* commands_file: The [commands file](https://github.com/BenoitMorel/multi-raxml/wiki/Commands-file) contains the commands to run.
* output_dir: The directory in which multi-raxml will output informations. This directory should already exist. multi-raxml might erase existing files in this directory.
* available_ranks: the number of available ranks for this run. Multi-raxml uses one master rank (created with `mpirun -np 1`) and will then spawn `available_ranks - 1` ranks to execute the input commands.
* chunk_size: Number of commands per chunk sent to a processes. Should be set to 1, unless your commands are all very quick and will run on a single process each, with 'nompi' mode.

Since the project is under development, this syntax is very likely to change!


