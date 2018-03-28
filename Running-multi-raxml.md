The multi-raxml script is located [here](https://github.com/BenoitMorel/multi-raxml/blob/master/multi-raxml/multi-raxml.py). Please make sure that you have run the installation script.

Run multi-raxml with:
```
python multi-ramxl.py --split-scheduler raxml_binary_dir fasta_dir output_dir additionnal_options_file bootstraps_number cores_number
```

* raxml_binary_dir: path to the directory that contains raxml-ng binaries.
* fasta_dir: path to the directory that contains the fasta files to process.
* output_dir: output directory.
* additionnal_options_file: a text file with the options to pass to raxml-ng.
* bootstraps_number: number of bootstraps to generate (0 if you do not want bootstraps).
* cores_number: number of available cores.

For instance, you can run from the root of the repository:
```
python multi-raxml/multi-raxml.py --split-scheduler raxml-ng/bin/ examples/fasta_files/ examples/results examples/raxml_options.txt 0 4
```
to run raxml-ng on the two fasta files located in `examples/fasta_file` with 4 cores and using a GTR model. The results will be generated in `examples/results`. 