## Running Triti-Mapping

After successfully running `tritimap init` and modifying each configuration file, you can run the main Triti-Map program.

```sh
conda activate tritimap
cd /your/work/path
tritimap run -j 30 all
```

`tritimap run` supports a total of three analysis modes, corresponding to the following parameters and commands.

- **`only_mapping`**
  
  Running only the **Interval Mapping Module** for BSA analysis, which is used to identify trait association intervals and mutations.
  
  `tritimap run -j 30 only_mapping`
- **`only_assembly`**
  
  Running **Assembly Module** for sequence assembly only, used to identify new genes for trait associations.
  
  `tritimap run -j 30 only_assembly`
- **`all`**
  
  Running both the **Interval Mapping Module** and the **Assembly Module**.
  
  `tritimap run -j 30 all`

### Testing run and creating a DAG (directed acyclic graph) of jobs

Before the actual run, you can view all the proposed jobs via flag `-n`.

```
tritimap run -j 30 -n all
```

A message similar to the following can be seen.

```
Job counts:
	count	jobs
	2	AssembleMerge
	2	BlastAnnoEBI
	1	GATK4MergeVcf
	1	MergeCleanPoolFastq
	2	PfamAnnoEBI
	1	QTLseqr_plot
	2	Rawfastq2Cleanfastq
	2	STAR1Mapping
	2	STAR2Mapping
	1	all
	22	gatk4HC
	2	rnaFilter2Uniqmap
	2	rnaGATK4FixMateInfo
	2	rnaGATK4Markdup
	2	rnaGATK4ReplaceRG
	2	rnaGATK4SplitNCigar
	1	uniqScaffold
	2	unmap_BlastAnnoEBI
	2	unmap_PfamAnnoEBI
	1	vcf2tab
	1	vcfGenotypeFiltration
	1	vcfHardFiltration
	56
This was a dry-run (flag -n). The order of jobs does not reflect the order of execution.
```

You can create a visualization of the DAG using flag `--dag` and the `dot` command provided by [Graphviz](https://www.graphviz.org/).

```sh
tritimap run -j 30 -n all --dag | dot -Tpdf > tritimap.dag.pdf
```

![](https://kaopubear-1254299507.cos.ap-shanghai.myqcloud.com/picgo/20210401162907.png)

`tritimap run --help` show help message:

```sh
$ tritimap run -h
Usage: tritimap run [OPTIONS] [[all|only_mapping|only_assembly]]
                    [SNAKEMAKE_ARGS]...

  Triti-Map main command. The pipeline supports three execute modules: all,
  only_mapping and only_assembly. First, you need to fill in the
  configuration file correctly.

Options:
  -d, --working-dir PATH  Triti-Map running directory.
  -c, --config-file PATH  Triti-Map config file, generated with tritimap init.
  -j, --jobs INTEGER      Use at most N CPU cores/jobs in parallel.
  -n, --dryrun            Do not execute anything, and display what would be
                          done.  [default: False]

  --profile TEXT          Name of profile to use for configuring Snakemake.
  -h, --help              Show this message and exit.
```

Because a complete analysis can take a long time, we recommend that you can run Triti-Map to the background using `screen`（https://www.gnu.org/software/screen/) program.

### Viewing and handling error messages

If an error occurs during the analysis process, you can locate the error step through the error message, or you can find the cause of the error through the corresponding log file.

If an error occurs in the middle of the analysis process, you can directly run `tritimap run` again after modifying the correct parameters, and the steps that have already generated results will be automatically skipped and run directly from the unfinished steps.
