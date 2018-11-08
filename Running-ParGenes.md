The ParGenes script is located [here](https://github.com/BenoitMorel/multi-raxml/blob/master/pargenes/pargenes.py). Please make sure that you compiled the source beforehand (with the install script at the root directory).

ParGenes needs an input directory containing MSAs files, and some additional parameters. The script will treat each MSA file simultaneously and independently.

## Main features:
For each MSA in a directory:
* Finding the best-fit model with model-test-ng
* ML tree search with raxml-ng, from one or more starting trees, and keep the best one
* Bootstraps trees and branch support values computation

## Minimum command line

Specify at least the directory containing the MSAs (`-a`), the output directory (`-o`), the number of cores (`-c`) and the type of the sequences (`-d` `aa` or `nt`).

In addition, you need to specify a model: either with modeltesting (`-m`), to automatically determine the best-fit model, or using raxml global parameter option (`-r` or `-R`).

example: `python pargenes/pargenes.py -a msa_dir -o output_dir -c 32 -d nt -R "--model GTR"`


## Global raxml (or modeltest) options
To specify some parameters to all raxml runs (for instance if you want to set the same model for all the MSAs), you can use `--raxml-global-parameters <file>`. The file should contain one unique line with all the raxml arguments you want to add. 

Example of the content of this file:
```--model GTR --brlen unscaled``` 

The same applies to modeltest options (`--modeltest-global-parameters`)

## Per-msa raxml (or modeltest) options

To apply different options to each MSA, please use the option`--per-msa-raxml-parameters <file>`. 
The file should contain one line per MSA for which you want to add options. Each line starts with the MSA file name (without its path!) followed with the arguments. 

For instance:
```
msa1.fasta --model partition1.part 
msa2.fasta --model partition2.part 
msa3.fasta --model partition3.part 
```

The same applies to modeltest options (`--per-msa-modeltest-parameters`) 

## Choosing the number of cores and the parallelization scheme

ParGenes provides an MPI (`--scheduler split`) and an OpenMP (`--scheduler openmp`) implementations.
 * Use MPI when running on a multiple nodes architecture (e.g. clusters).
 * Use OpenMP when running on your personal laptop or on a single node.
If you are not sure about which one to use, stay with MPI (the default one).

The number of cores should be at least 2!

When running ParGenes on a cluster, you might want to know the maximum number of cores you can request without wasting computational resources. To determine this optimal number of cores, you can first perform a dry run: set the number of cores to at least 2 (`-c 2` or more), and add `--dry-run` to your command line. In the dry run mode, ParGenes only reads the MSA files and tries to guess the optimal number of cores to use. This number is printed in the logs (for instance `Recommended number of cores: 14`). If

In general, do not exceed the number of physical cores your hardware has (ParGenes is not aware of this number).


## ParGenes arguments

Unless stated otherwise, we strongly recommend you to use absolute paths when giving a file or directory location.

### Common arguments

|    Command                |  Meaning  |
|---------------------------|-----------|
| `-a`, `--alignments-dir`     | Directory containing the input MSA files (fasta or phylip). ParGenes will try to parse all the files in this directory. |
| `-o`, `--output-dir`     | Output directory. If the directory does not exist, it ParGenes creates it. Else, ParGenes will abort unless you are running from a checkpoint (see `--continue` option) |
| `-c`, `--cores`     | Number of cores allocated for this job. Do not exceed the number of physical cores available. Should be at least 2. |
| `-d`, `--data-type`     | Alignments type: nucleotides or amino acids. Possible values: {`nt`,`aa`}. |
| `--dry-run`     | Special mode to parse the MSA, and compute some statistics without running the analysis. In particular, outputs an estimation of the maximum number of cores that a user could assign to this job without losing parallel efficiency. See also [this section](https://github.com/BenoitMorel/ParGenes/wiki/Running-ParGenes#choosing-the-number-of-cores-and-the-parallelization-scheme) |
| `--continue`     | Restart the analysis from the last checkpoint. Apart from this argument and the number of cores (̀`--cores`), please avoid changing any of the program inputs. For instance, use this option when your previous run stopped because of a hardware breakdown or a reached wall-time limit.  |
| `--scheduler`     | Defines the scheduling strategy. Possible values are: {`split`,`onecore`,`openmp`}. Please read [this section](https://github.com/BenoitMorel/ParGenes/wiki/Running-ParGenes#choosing-the-number-of-cores-and-the-parallelization-scheme) |
| `-r`, `--raxml-global-parameters`     | Path to a file containing one single line with the arguments to pass to all the raxml runs. For instance, the file can contain: `--model GTR --brlen unscaled`  |
| `-R`, `--raxml-global-parameters-string`   | Alternative to `--raxml-global-parameters`: a quoted string with the arguments to pass to all the raxml runs. For instance: `-R "--model GTR --brlen unscaled"`.   |
| `-a`, `--`     | todo |
| `-a`, `--`     | todo |

Other arguments (todo: move the to the upper array)

```
usage: pargenes.py 
  
  --msa-filter MSA_FILTER
                        A file containing the names of the msa files to
                        process
  --core-assignment {high,medium,low}
                        Policy to decide the per-job number of cores (low
                        favors a low per-job number of cores)
  --per-msa-raxml-parameters PER_MSA_RAXML_PARAMETERS
                        A file containing per-msa raxml parameters
  -s RANDOM_STARTING_TREES, --random-starting-trees RANDOM_STARTING_TREES
                        The number of starting trees
  -p PARSIMONY_STARTING_TREES, --parsimony-starting-trees PARSIMONY_STARTING_TREES
                        The number of starting parsimony trees
  -b BOOTSTRAPS, --bs-trees BOOTSTRAPS
                        The number of bootstrap trees to compute
  --percentage-jobs-double-cores PERCENTAGE_JOBS_DOUBLE_CORES
                        Percentage (between 0 and 1) of jobs that will receive
                        twice more cores
  -m, --use-modeltest   Autodetect the model with modeltest
  --modeltest-global-parameters MODELTEST_GLOBAL_PARAMETERS
                        A file containing the parameters to pass to modeltest
  --per-msa-modeltest-parameters PER_MSA_MODELTEST_PARAMETERS
                        A file containing per-msa modeltest parameters
  --modeltest-criteria {AICc,AIC,BIC}
                        Alignments datatype
  --modeltest-perjob-cores MODELTEST_CORES
                        Number of cores to assign to each modeltest core (at
                        least 4)

```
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


## Examples

See our examples of ParGenes usages: [here](https://github.com/BenoitMorel/ParGenes/tree/master/examples).