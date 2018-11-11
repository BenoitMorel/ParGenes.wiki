The ParGenes script is located [here](https://github.com/BenoitMorel/multi-raxml/blob/master/pargenes/pargenes.py). Please make sure that you compiled the source beforehand (with the install script at the root directory).

ParGenes needs an input directory containing MSAs files, and some additional parameters. The script will treat each MSA file simultaneously and independently.

## Main features:
For each MSA in a directory:
* Finding the best-fit model with model-test-ng
* ML tree search with raxml-ng, from one or more starting trees, and keep the best one
* Bootstraps trees and branch support values computation




## Choosing the number of cores and the parallelization scheme

ParGenes provides an MPI (`--scheduler split`) and an OpenMP (`--scheduler openmp`) implementations.
 * Use MPI when running on a multiple nodes architecture (e.g. clusters).
 * Use OpenMP when running on your personal laptop or on a single node.
If you are not sure about which one to use, stay with MPI (the default one).

The number of cores should be at least 2!

When running ParGenes on a cluster, you might want to know the maximum number of cores you can request without wasting computational resources. To determine this optimal number of cores, you can first perform a dry run: set the number of cores to at least 2 (`-c 2` or more), and add `--dry-run` to your command line. In the dry run mode, ParGenes only reads the MSA files and tries to guess the optimal number of cores to use. This number is printed in the logs (for instance `Recommended number of cores: 14`). If

In general, do not exceed the number of physical cores your hardware has (ParGenes is not aware of this number).


## Monitoring ParGenes run

ParGenes will write the most important logs in `OUTPUT_DIR/pargenes_logs.txt`, where `OUTPUT_DIR` is specified with `-o`. At each step (parsing, modeltest, ML search etc.), ParGenes will redirect the logs to another file (indicated in `pargenes_logs.txt`). When opening this other log file, you will find how many jobs where already processed.

For instance, if `pargenes_logs.txt` contains:
```
[...]
Logs will be redirected to /home/you/pargenes/pargenes_run/mlsearch_run/logs.txt
```

Then you should open this file and see (for instance):
```
[...]
  End of msa150_fasta after 457720ms  (170/5885)
  ## Started msa171_fasta on [66:69]
  End of msa84_fasta after 221887ms  (171/5885)
  ## Started msa271_fasta on [154:157]
  End of msa53_fasta after 227789ms  (172/5885)
  ## Started msa12_fasta on [122:122]
  End of msa37_fasta after 458738ms  (173/5885)
```

`## Started msa171_fasta on [66:69]` means that ParGenes started to analyse the msa `msa171.fasta` on 4 cores (with ranks 66 to 69)`

`End of msa150_fasta after 457720ms  (170/5885)` Means that ParGenes finished to analysed the msa `msa150.fasta` after 457s, and that 170 commands out of 5885 finished.

ParGenes always tries to start with the longest jobs, and to finish with the shorter ones (although there is no way of knowing that for sure in advance).


## Results

RAxML maximum likelihood trees can be found in `mlsearch_run/results/`. This folder contains one folder per MSA, with RAxML logs, best tree and best model. 

If you required several starting trees, the folder contains the RAxML outputs from the starting tree that lead to the best likelihood tree. The other RAxML runs can be found in a subfolder of this folder.

Then, depending on the type of analysis:
* ModelTest outputs can be found in `modeltest_run/results/`
* Bootstraps trees are in `concatenated_bootstraps/`. Each file contains all the bootstrap trees for one MSA.
* Best trees with support values can be found in `supports_run/results/`, in the files with the extension `.support`
