The ParGenes script is located [here](https://github.com/BenoitMorel/multi-raxml/blob/master/pargenes/pargenes.py). Please make sure that you compiled the source beforehand (with the install script at the root directory).

ParGenes needs an input directory containing MSAs files, and some additional parameters. The script will treat each MSA file simultaneously and independently.

## Main features:
For each MSA in a directory:
* Finding the best-fit model with model-test-ng
* ML tree search with raxml-ng, from one or more starting trees, and keep the best one
* Bootstraps trees and branch support values computation






## Results

RAxML maximum likelihood trees can be found in `mlsearch_run/results/`. This folder contains one folder per MSA, with RAxML logs, best tree and best model. 

If you required several starting trees, the folder contains the RAxML outputs from the starting tree that lead to the best likelihood tree. The other RAxML runs can be found in a subfolder of this folder.

Then, depending on the type of analysis:
* ModelTest outputs can be found in `modeltest_run/results/`
* Bootstraps trees are in `concatenated_bootstraps/`. Each file contains all the bootstrap trees for one MSA.
* Best trees with support values can be found in `supports_run/results/`, in the files with the extension `.support`
