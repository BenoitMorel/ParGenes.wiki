The multi-raxml script is located [here](https://github.com/BenoitMorel/multi-raxml/blob/master/multi-raxml/multi-raxml.py). Please make sure that you have run the installation script.

Usage:
```
Usage: multi-raxml.py [options]

Options:
  -h, --help            show this help message and exit
  -f FASTA_DIR, --fasta-dir=FASTA_DIR
                        Directory containing the fasta files
  -o OUTPUT_DIR, --output-dir=OUTPUT_DIR
                        Output directory
  -r OPTIONS_FILE, --raxml-arguments-file=OPTIONS_FILE
                        A file containing the additional arguments to pass to
                        raxml
  -b BOOTSTRAPS, --bs-trees=BOOTSTRAPS
                        The number of bootstraps trees to compute
  -c CORES, --cores=CORES
                        The number of computational cores available for
                        computation
  -m, --use-modeltest   Autodetect the model with modeltest

```


For instance, you can run from the root of the repository:
```
python multi-raxml/multi-raxml.py -f examples/fasta_files/ -r examples/results examples/raxml_options.txt -c 4
```
to run raxml on the two fasta files located in `examples/fasta_file` with 4 cores and using a GTR model. The results will be generated in `examples/results`. 