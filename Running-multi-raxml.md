The multi-raxml script is located [here](https://github.com/BenoitMorel/multi-raxml/blob/master/multi-raxml/multi-raxml.py). Please make sure that you [compiled](https://github.com/BenoitMorel/ParGenes/wiki/Building-the-project) the source beforehand.

Multi-raxml needs an input directory containing MSAs files, and some additional parameters. The script will simultaneously and independently treat each MSA file.

Main features:
* Finding the best-fit model with model-test-ng
* ML tree search with raxml-ng, from one or more starting trees, and keep the best one
* Bootstraps trees and branch support values computation

Usage:
```
usage: multi-raxml.py [-h] [--dry-run] [-a ALIGNMENTS_DIR] [-o OUTPUT_DIR]
                      [-c CORES] [--continue] [--msa-filter MSA_FILTER]
                      [-d {nt,aa}] [--scheduler {split,onecore}]
                      [--per-msa-raxml-parameters PER_MSA_RAXML_PARAMETERS]
                      [-s RANDOM_STARTING_TREES] [-p PARSIMONY_STARTING_TREES]
                      [-r RAXML_GLOBAL_PARAMETERS]
                      [-R RAXML_GLOBAL_PARAMETERS_STRING] [-b BOOTSTRAPS]
                      [--percentage-jobs-double-cores PERCENTAGE_JOBS_DOUBLE_CORES]
                      [-m]
                      [--modeltest-global-parameters MODELTEST_GLOBAL_PARAMETERS]
                      [--per-msa-modeltest-parameters PER_MSA_MODELTEST_PARAMETERS]
                      [--modeltest-criteria {AICc,AIC,BIC}]
                      [--modeltest-perjob-cores MODELTEST_CORES]


optional arguments:
  -h, --help            show this help message and exit
  --dry-run
  -a ALIGNMENTS_DIR, --alignments-dir ALIGNMENTS_DIR
                        Directory containing the fasta files
  -o OUTPUT_DIR, --output-dir OUTPUT_DIR
                        Output directory
  -c CORES, --cores CORES
                        The number of computational cores available for
                        computation
  --continue            Allow multi-raxml to continue the analysis from the
                        last checkpoint
  --msa-filter MSA_FILTER
                        A file containing the names of the msa files to
                        process
  -d {nt,aa}, --datatype {nt,aa}
                        Alignments datatype
  --core-assignment {high,medium,low}
                        Policy to decide the per-job number of cores (low
                        favors a low per-job number of cores)
  --valgrind            Run the scheduler with valgrind
  --per-msa-raxml-parameters PER_MSA_RAXML_PARAMETERS
                        A file containing per-msa raxml parameters
  -s RANDOM_STARTING_TREES, --random-starting-trees RANDOM_STARTING_TREES
                        The number of starting trees
  -p PARSIMONY_STARTING_TREES, --parsimony-starting-trees PARSIMONY_STARTING_TREES
                        The number of starting parsimony trees
  -r RAXML_GLOBAL_PARAMETERS, --raxml-global-parameters RAXML_GLOBAL_PARAMETERS
                        A file containing the parameters to pass to raxml
  -R RAXML_GLOBAL_PARAMETERS_STRING, --raxml-global-parameters-string RAXML_GLOBAL_PARAMETERS_STRING
                        List of parameters to pass to raxml (see also --raxml-
                        global-parameters)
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


For instance, from the root of the repository:
```
python multi-raxml/multi-raxml.py -f examples/fasta_files/ -r examples/results examples/raxml_options.txt -c 4
```
to run raxml on the two fasta files located in `examples/fasta_file` with 4 cores and using a GTR model. The results will be generated in `examples/results`. 

Much more examples of multi-raxml usage can be found [here](https://github.com/BenoitMorel/ParGenes/tree/master/examples).