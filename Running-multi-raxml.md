After [building](https://github.com/BenoitMorel/multi-raxml/wiki/Getting-and-building-multi-raxml) multi-raxml, you can run it from a terminal. 

Syntax:
```
mpirun -np cores_number build/multi-raxml --split-scheduler library.so commands_file output_dir
```

* library.so: a shared library that contains the implementation of the function `exportable_main` that will be called on each command.
* commands_file: The [commands file](https://github.com/BenoitMorel/multi-raxml/wiki/Commands-file) contains the commands to run.
* output_dir: The directory in which multi-raxml will output informations. This directory should already exist. multi-raxml might erase existing files in this directory.
* cores_number: the number of computational cores. Multi-raxml uses one master rank and will then spawn `cores_number - 1` ranks to execute the input commands.


Since the project is under development, this syntax is very likely to change!


