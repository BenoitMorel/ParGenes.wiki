Reminder: ParGenes output directory is the one specified with the `-o` option. 

New! ParGenes now provides an export script to export the most relevant output files into a single directory. See more [Here](https://github.com/BenoitMorel/ParGenes/wiki/Exporting-relevant-files).

# Get the result trees

Without BS support values: `mlsearch_run/results/<MSA_NAME>/<MSA_NAME>.raxml.bestTree`
With BS support values (if enabled): `supports_run/results/<MSA_NAME>.support.raxml.support`

# General directory structure

* pargenes_logs.txt: main logs file. 
* invalid_msas.txt: list of MSAs that ParGenes filtered out.
* parse_run: run directory for the parsing step.
* modeltest_run: run directory for modeltest (if enabled).
* mlsearch_run: run directory for the tree searches (normal and bootstraps) step.
* supports_run: run directory for the support values step (if enabled).
* checkpoint: file used by the checkpoint mechanism.

# Run directories

Each run directory corresponds to a step in the pipeline (parsing, modeltest, maximum likelihood tree search, support values). Each step runs several jobs in parallel. Note that the BS replicates are computed in the ML tree search step, and the support values step only computes the support values from these replicates.

These directories contain the following files:
* logs.txt: log file.
* results: output of the runs (trees, models, etc.).
* per_job_logs: per-job logs.
* running_jobs: list of the jobs currently running.
* <step>_commands: description of the jobs to run
* checkpoint_commands: jobs that finished (used by the checkpoint mechanism).
* statistics.svg: a svg that shows which job was assigned to which CPU, and how long. 




