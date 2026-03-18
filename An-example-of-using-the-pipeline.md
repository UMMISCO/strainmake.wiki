This page contains an example of setting up and using the pipeline to perform hybrid assembly, contig binning, bins postprocessing, among others.

# What you should have

* [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html). This example has been tested with snakemake 8.24.1.
* [Conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html).

## Using Docker

You can use the Docker image, and run everything via a Docker container (`strainmake` is the entrypoint):

```sh
docker pull bapt931894/strainmake:latest
# show CLI help
docker run --rm bapt931894/strainmake --help
```

Note that you should mount [volumes](https://docs.docker.com/engine/storage/volumes/) for keeping the generated data.
See the [README](https://github.com/UMMISCO/strainmake/edit/master/README.md) for an example.

Configuration, paths, etc., should also be consistent with the container file context.

# Data

In this example we will use two samples of the [CAMI II](https://www.nature.com/articles/s41592-022-01431-4)'s `strain-madness` dataset, simulated in short- and long-read by the authors of this challenge.

```sh
curl -O https://frl.publisso.de/data/frl:6425521/strain/short_read/strmgCAMI2_sample_0_reads.tar.gz
curl -O https://frl.publisso.de/data/frl:6425521/strain/short_read/strmgCAMI2_sample_1_reads.tar.gz
tar -xzf strmgCAMI2_sample_0_reads.tar.gz 'short_read/2018.09.07_11.43.52_sample_0/reads/anonymous_reads.fq.gz'
tar -xzf strmgCAMI2_sample_1_reads.tar.gz 'short_read/2018.09.07_11.43.52_sample_1/reads/anonymous_reads.fq.gz'

curl -O https://frl.publisso.de/data/frl:6425521/strain/long_read/strmgCAMI2_sample_0_reads.tar.gz
curl -O https://frl.publisso.de/data/frl:6425521/strain/long_read/strmgCAMI2_sample_1_reads.tar.gz
tar -xzf strmgCAMI2_sample_0_reads.tar.gz 'long_read/2018.09.20_11.17.07_sample_0/reads/anonymous_reads.fq.gz'
tar -xzf strmgCAMI2_sample_1_reads.tar.gz 'long_read/2018.09.20_11.17.07_sample_1/reads/anonymous_reads.fq.gz'

rm *.gz

# short reads FASTQ are interleaved, we must deinterleave them
for sample in sample_0 sample_1; do
  dir="short_read/2018.09.07_11.43.52_${sample}/reads"
  seqtk seq -1 "$dir/anonymous_reads.fq.gz" | pigz > "$dir/R1.fq.gz"
  seqtk seq -2 "$dir/anonymous_reads.fq.gz" | pigz > "$dir/R2.fq.gz"
done

rm short_read/*/reads/anonymous_reads.fq.gz
```

# Step by step

## Setting up

We retrieve the code of the pipeline and install it.

```sh
git clone https://github.com/UMMISCO/strainmake.git
cd strainmake/
pip install -e .
```

Test it:

```sh
strainmake --version
```

To run the pipeline it needs a list of samples.
It is a TSV file, see an example [there](https://github.com/UMMISCO/strainmake/blob/79bd0be4ddeef65af8baee3f82b4a3ced496e5e2/data/config_data.tsv).

The following will work, but you must change the paths to the sample with your own situation:

```
sample	sample_id	type
<full_path>/short_read/2018.09.07_11.43.52_sample_0/reads/R1.fq.gz	sample_0	R1
<full_path>/short_read/2018.09.07_11.43.52_sample_0/reads/R2.fq.gz	sample_0	R2
<full_path>/long_read/2018.09.20_11.17.07_sample_0/reads/anonymous_reads.fq.gz	sample_0	long
<full_path>/short_read/2018.09.07_11.43.52_sample_1/reads/R1.fq.gz	sample_1	R1
<full_path>/short_read/2018.09.07_11.43.52_sample_1/reads/R2.fq.gz	sample_1	R2
<full_path>/long_read/2018.09.20_11.17.07_sample_1/reads/anonymous_reads.fq.gz	sample_1	long
```

The `type` column allows three values among `R1`, `R2` (for short-reads) and `long` (for long-reads).

If you use Docker, you should adapt the paths.

### Configuration

[`config/template_config.yaml`](https://github.com/UMMISCO/strainmake/blob/master/config/template_config.yaml) is the file to modify to adjust settings of the different tools.

In this example, we use simulated samples, so we will pass the preprocessing step. 
We want to perform hybrid assembly, gene catalogue building from the assemblies, binning, bins postprocessing (selecting best and dereplicating for having MAGs, taxonomical annotation, metabolic model reconstruction), strain profiling using inStrain.
So we will use the following configuration, you may want to adapt the `threads` values:

<details>

```yml
samples: <path_to_TSV_produced_beforehand>
lr_seq_format: fastq # depending on the format of the long reads to use (can be 'fastq', 'fasta')

################################################################################
#                                Preprocessing                                 #        
################################################################################ 

fastp:
  compression: 2 # --compression command of fastp
  minimal_read_length: 50 # --length_required command of fastp
  qualified_quality_phred: 15 # quality value (phred) that a base is qualified
  other_params: "" # other parameters to pass to fastp (e.g. "--nsplit 100")

# the same, but for long reads
fastp_long_read:
  compression: 2 # --compression command of fastp
  minimal_read_length: 1000 # --length_required command of fastp
  qualified_quality_phred: 12 # quality value (phred) that a base is qualified
  other_params: "" # other parameters to pass to fastplong (e.g. "--n_base_limit 100")

bowtie2:
  index_name: chm13v2.0 # for human. See others at https://bowtie-bio.sourceforge.net/bowtie2/manual.shtml
  threads: 4

# samples sequencing depth that will be used for hybrid assembly, binning, etc. (only)
# only fill it if you want to subsample those reads, if, for hybrid assembly, binning, you want to use the 
# same FASTA/FASTQ used for LR/SR assembly, let those values empty
downsizing_for_hybrid:
  sr:
  lr:

lr_technology: pacbio # can be 'pacbio', 'pacbio-hifi', 'nanopore'

################################################################################
#                                   Assembly                                   #        
################################################################################        

assembly:
  assembler: # to be implemented (megahit, metaspades, idbaud...)
  long_read_assembler:
  hybrid_assembler: # ensure you have long reads data for it to work
    - hybridspades
  hybridspades:
    threads: 20
    memory_limit: 50 # in GB
    min_contig_len: 1000
    other_params: "" # other parameters to pass to hybridspades

################################################################################
#                               Assembly quality                               #
################################################################################

quast:
  threads: 4

################################################################################
#                          Non redundant gene catalog                          #
################################################################################

mmseqs2:
  sequence_identity_threshold: 0.95 # --min-seq-id arg in mmseq
  alignment_coverage_shorter_sequence: 0.9 # -c arg in mmseq
  threads: 10
representative_genes:
  minimal_gene_length: 100 # minimal non redundant gene length to be kept in the produced catalog (use 0 to not filter)

################################################################################
#                                   Binning                                    #
################################################################################

binning:
  binner: # currently: metabat2, semibin2. Others to be implemented
    - metabat2 
    - vamb
  long_read_binner:
  # minimap2 configuration for reads mapping
  minimap2:
    threads: 20
  samtools:
    threads: 10
  # MetaBAT 2 configuration
  metabat2:
    min_contig_size: 1500 # minimun size of 1500 bp per the MetaBAT 2 doc
    minimum_mean_coverage: 1 # minimum mean coverage of a contig in each library for binning
    min_bin_size: 200000 # minimum size of a bin as the output
    threads: 20 # put 0 for using all cores
  vamb:
    minfasta: 200000 # minimum bin size to output as fasta
    gpu: "" # if you don't want to use GPU, just let a "", if you want put "--cuda"
    epochs: 240 # number of epochs for VAE training
    threads: 20
    batch_sizes: [25 75 150 225]
    start_batch_size: 10

################################################################################
#                                 Bins quality                                 #
################################################################################

checkm2:
  threads: 4

################################################################################
#                               Bins refinement                                #
################################################################################

bins_refinement:
  binette:
    threads: 20
    low_mem: "" # if you want to run DIAMOND in low memory mode replace "" by "--low_mem"

################################################################################
#                             Bins post-processing                             #
################################################################################

bins_postprocessing:
  gtdbtk:
    threads: 1
    other_args: "" # write there others params you'd want to use
  drep:
    ani:
      - 95 # species threshold
      - 97 # strain threshold
    comparison_algorithm: "ANImf" # comparison algorithm used by dRep (goANI, ANIn, gANI, ANImf, fastANI)
    other_args: "" # write there others params you'd want to use (for example "--SkipMash --completeness 90"...)
    threads: 4
  genomes_quality_filtration:
    checkm2:
      threads: 15
    filtration:
      min_completeness: 75
      max_contamination: 10
  genes_prediction:
    prodigal:
      threads: 5
      ani: 95 # which one of the "drep" -> "ani" dereplicated genomes to use
  profiling:
    checkm1:
      threads: 5
  carveme:
    threads: 5
    solver: gurobi # or scip. If using gurobi, ensure you have a valid license file at the path specified in the conda environment
  bakta:
    threads: 10
    parallel_jobs: 2 # number of Bakta processes to run in parallel

################################################################################
#                             Taxonomic profiling                              #
################################################################################

# no analysis

################################################################################
#                              Strains profiling                               #
################################################################################

strains_profiling:
  minimap2:
    threads: 20
  freebayes:
    min_alternate_count: 1
    min_alternate_fraction: 0.01
  instrain:
    profile:
      threads: 20
    compare:
      threads: 20
  floria:
    threads: 20
```

</details>

<details>

```diff
@@ -1,4 +1,4 @@
-samples: data/config_data.tsv
+samples: <path_to_TSV_produced_beforehand>
 lr_seq_format: fastq # depending on the format of the long reads to use (can be 'fastq', 'fasta')
 
 ################################################################################
@@ -26,8 +26,8 @@
 # only fill it if you want to subsample those reads, if, for hybrid assembly, binning, you want to use the 
 # same FASTA/FASTQ used for LR/SR assembly, let those values empty
 downsizing_for_hybrid:
-  sr: "5g"
-  lr: "5g"
+  sr:
+  lr:
 
 lr_technology: pacbio # can be 'pacbio', 'pacbio-hifi', 'nanopore'
 
@@ -37,37 +37,14 @@
 
 assembly:
   assembler: # to be implemented (megahit, metaspades, idbaud...)
-    - megahit 
-    - metaspades
   long_read_assembler:
-    - metaflye
   hybrid_assembler: # ensure you have long reads data for it to work
     - hybridspades
-  # MEGAHIT configuration
-  megahit:
-    threads: 4
-    min_contig_len: 500 # minimal contig length to be kept in the produced assembly
-    other_params: "" # other parameters to pass to megahit
-  # SPAdes configuration
-  metaspades:
-    threads: 4
-    memory_limit: 50 # in GB
-    min_contig_len: 500 # minimal contig length to be kept in the produced assembly
-    other_params: "" # other parameters to pass to metaspades
-  metaflye:
-    threads: 4
-    method: nanopore # or "pacbio"
-    min_contig_len: 500 # minimal contig length to be kept in the produced assembly
-    other_params: "" # other parameters to pass to metaflye
   hybridspades:
-    threads: 4
+    threads: 20
     memory_limit: 50 # in GB
-    min_contig_len: 500 # minimal contig length to be kept in the produced assembly
+    min_contig_len: 1000
     other_params: "" # other parameters to pass to hybridspades
-  hylight:
-    threads: 4
-    min_contig_len: 500 # minimal contig length to be kept in the produced assembly
-    other_params: "" # other parameters to pass to hylight (e.g. "--nsplit 100")
 
 ################################################################################
 #                               Assembly quality                               #
@@ -93,29 +70,26 @@
 
 binning:
   binner: # currently: metabat2, semibin2. Others to be implemented
-    # - metabat2 
-    - semibin2
-    # - vamb
+    - metabat2 
+    - vamb
   long_read_binner:
-    - semibin2
   # minimap2 configuration for reads mapping
   minimap2:
-    threads: 4
+    threads: 20
+  samtools:
+    threads: 10
   # MetaBAT 2 configuration
   metabat2:
     min_contig_size: 1500 # minimun size of 1500 bp per the MetaBAT 2 doc
     minimum_mean_coverage: 1 # minimum mean coverage of a contig in each library for binning
     min_bin_size: 200000 # minimum size of a bin as the output
-    threads: 4 # put 0 for using all cores
-  semibin2:
-    environment: ocean # (human_gut, dog_cut, ocean...) see https://semibin.readthedocs.io/en/latest/usage/#easy-single-binning-mode
-    threads: 4 # put 0 for using all cores
+    threads: 20 # put 0 for using all cores
   vamb:
     minfasta: 200000 # minimum bin size to output as fasta
     gpu: "" # if you don't want to use GPU, just let a "", if you want put "--cuda"
-    epochs: 50 # number of epochs for VAE training
-    threads: 10
-    batch_sizes: [5 10 30]
+    epochs: 240 # number of epochs for VAE training
+    threads: 20
+    batch_sizes: [25 75 150 225]
     start_batch_size: 10
 
 ################################################################################
@@ -131,7 +105,7 @@
 
 bins_refinement:
   binette:
-    threads: 4
+    threads: 20
     low_mem: "" # if you want to run DIAMOND in low memory mode replace "" by "--low_mem"
 
 ################################################################################
@@ -173,13 +147,7 @@
 #                             Taxonomic profiling                              #
 ################################################################################
 
-taxonomic_profiling:
-  metaphlan:
-    threads: 4
-  meteor:
-    threads: 10
-    downsize:
-      - 10000000 # number of reads to downsize to (in millions) (can pass more values)
+# no analysis
 
 ################################################################################
 #                              Strains profiling                               #
```

</details>

As seen in the YAML, for assembly we only added `hybridspades` since we want to only perform hybrid assembly using hybridSPAdes.
But it is possible to add several supported assemblers.
In this case, the analyzes (assembly, binning, etc.) will be performed in parallel.
It is useful if you want to perform benchmark for example.

#### CLI

Note that a subcommand can help to build the YAML configuration.
Check `strainmake init --help`.

### GTDB-Tk

If you need to run the GTDB-Tk step for annotating the MAGs, ensure you have downloaded the reference DB and put the path in [`workflow/envs/gtdb_tk.yaml`](https://github.com/UMMISCO/strainmake/blob/79bd0be4ddeef65af8baee3f82b4a3ced496e5e2/workflow/envs/gtdb_tk.yaml), under `GTDBTK_DATA_PATH`. See the [GTDB-Tk doc](https://ecogenomics.github.io/GTDBTk/installing/index.html#gtdb-tk-reference-data) for details on reference data.

### CarveMe

For using CarveMe, you must have a [Gurobi](https://www.gurobi.com) license file.
Gurobi licenses are free [for academics](https://www.gurobi.com/academia/academic-program-and-licenses/).
The path to the license file has to be added in [`workflow/envs/carveme.yaml`](https://github.com/UMMISCO/strainmake/blob/master/workflow/envs/carveme.yaml), under `GRB_LICENSE_FILE`.

### Structuring input data

Since we do not need to preprocess the data, we will organize the data already into the Snakemake `results` folder.
We do it to prevent Snakemake from wanting to regenerate them in `results`.
See [*Using preprocessed reads*](https://github.com/UMMISCO/strainmake?tab=readme-ov-file#using-preprocessed-reads).

```sh
cd strainmake/
strainmake prepare import-preprocessed --lr-format fastq path/to/data.tsv
```

We now have something like this:

```
# ls -l results/02_preprocess/*

results/02_preprocess/bowtie2:
sample_0_1.clean.fastq.gz  sample_0_2.clean.fastq.gz  sample_1_1.clean.fastq.gz  sample_1_2.clean.fastq.gz

results/02_preprocess/fastp_long_read:
sample_0_1.fastq.gz  sample_1_1.fastq.gz
```

### Snakefile

Use `strainmake build` to generate the Snakefile automatically from the config — no manual editing required.

By default every section present in the config is rendered. 
Use `--perform` to restrict to specific pipeline steps, and `--post-processing`, `--taxonomic-profiling`, or `--strain-profiling` for finer control within those steps:

```sh
# Only assembly + binning + postprocessing with specific tools:
strainmake build --config path/to/config.yaml --output workflow/Snakefile_example.smk \
    --perform assembly --perform binning --perform postprocessing \
    --post-processing gtdbtk --post-processing coverage --post-processing carveme --post-processing bakta \
    --strain-profiling instrain
```

Available `--perform` steps: `preprocessing`, `assembly`, `binning`, `postprocessing`, `taxo_profiling`, `strain_profiling`.
`--post-processing` tools: `gtdbtk`, `coverage` (checkm1), `carveme`, `bakta` — dRep + quality filtration are always included when postprocessing is active.
`--taxonomic-profiling` tools: `meteor`, `metaphlan`, `strainscan`.
`--strain-profiling` tools: `instrain`, `floria`.

This renders the pipeline's Jinja2 template and produces a `rule all` containing only the targets relevant to your selection.
For reference, the `rule all` generated for this example (assembly + binning + postprocessing + strain profiling with inStrain only) looks like:

<details>

```py
rule all:
        input:
            # assembly part
            expand("results/03_assembly/{assembler}/{sample}/assembly.fa.gz", 
                   assembler=ASSEMBLER + HYBRID_ASSEMBLER, sample=SAMPLES),
            expand("results/03_assembly/{assembler_long_read}/{sample_lr}/assembly.fa.gz", 
                   assembler_long_read=LONG_READ_ASSEMBLER, sample_lr=SAMPLES_LR),
            # assembly qc
            expand("results/04_assembly_qc/quast/{assembler}/{sample}/report.html", 
                   assembler=ASSEMBLER + HYBRID_ASSEMBLER, sample=SAMPLES),
            expand("results/04_assembly_qc/quast/{assembler_lr}/{sample_lr}/report.html", 
                   assembler_lr=LONG_READ_ASSEMBLER, sample_lr=SAMPLES_LR),
            # non redundant gene catalog
            expand("results/04_assembly_qc/gene_clustering/{assembler}/non_redundant_gene_catalog.fna.gz",
                   assembler = ASSEMBLER + HYBRID_ASSEMBLER + LONG_READ_ASSEMBLER),
            # binning (step 05) + bins qc (step 06)
            expand("results/05_binning/{binner}/bins/{assembler}/{sample}",
                   binner = SHORT_READ_BINNER, assembler=ASSEMBLER + HYBRID_ASSEMBLER, sample=SAMPLES),
            expand("results/05_binning/{binner_lr}/bins/{assembler_lr}/{sample_lr}",
                   binner_lr = LONG_READ_BINNER, assembler_lr=ASSEMBLER + HYBRID_ASSEMBLER, sample_lr=SAMPLES),
            expand("results/06_binning_qc/checkm2/samples/{sample}/all_quality_reports.pdf",
                   sample=SAMPLES),
            # bins refinement (only if multiple binning methods were used)
            expand("results/07_bins_refinement/binette/{assembler}/{sample}", 
                   assembler=ASSEMBLER + LONG_READ_ASSEMBLER + HYBRID_ASSEMBLER, sample=SAMPLES + SAMPLES_LR) if len(LONG_READ_BINNER) > 1 or len(SHORT_READ_BINNER) > 1 else [],          
            # bins post-processing — dRep and quality filtration always present
            expand("results/08_bins_postprocessing/dRep/{ani}/{assembler}",
                   assembler=ASSEMBLER + LONG_READ_ASSEMBLER + HYBRID_ASSEMBLER, ani = ANI_THRESHOLD),
            expand("results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/{ani}/{assembler}/bins",
                   assembler=ASSEMBLER + HYBRID_ASSEMBLER + LONG_READ_ASSEMBLER, ani = ANI_THRESHOLD),
            expand("results/08_bins_postprocessing/gtdb_tk/{ani}/{assembler}", 
                   assembler=ASSEMBLER + LONG_READ_ASSEMBLER + HYBRID_ASSEMBLER, ani = DEREPLICATED_GENOMES_THRESHOLD_TO_PROFILE),
            expand("results/08_bins_postprocessing/checkm1/{ani}/{assembler}/{sample}/profile.processed.tsv",
                   assembler=ASSEMBLER + HYBRID_ASSEMBLER, sample=SAMPLES, ani = DEREPLICATED_GENOMES_THRESHOLD_TO_PROFILE),
            expand("results/08_bins_postprocessing/carveme/community_model/{ani}/{assembler}/community.xml.gz",
                   assembler=ASSEMBLER + HYBRID_ASSEMBLER + LONG_READ_ASSEMBLER, ani = ANI_THRESHOLD),
            expand("results/08_bins_postprocessing/bakta/{ani}/{assembler}/genome_plots_processed",
                   assembler=ASSEMBLER + HYBRID_ASSEMBLER + LONG_READ_ASSEMBLER, ani = DEREPLICATED_GENOMES_THRESHOLD_TO_PROFILE),
            # strains profiling
            #      -> inStrain
            expand("results/10_strain_profiling/inStrain/{ani}/{assembler}/compare",
                   assembler = ASSEMBLER + HYBRID_ASSEMBLER + LONG_READ_ASSEMBLER, ani = DEREPLICATED_GENOMES_THRESHOLD_TO_PROFILE),
```

</details>

## Running the pipeline

Before running, check that no error is raised using the dry-run mode:

```sh
strainmake run --dry-run --snakefile workflow/Snakefile_example.smk
```

You should see no error and, among other, the number of jobs to be executed.

You can run the pipeline with the following command (adapt `JOBS` as needed):

```sh
JOBS=50
strainmake run --cores $JOBS --snakefile workflow/Snakefile_example.smk
```

Extra Snakemake flags can be passed after `--`:

```sh
strainmake run --cores $JOBS --snakefile workflow/Snakefile_example.smk -- --rerun-incomplete --keep-going
```

See the [Snakemake CLI reference](https://snakemake.readthedocs.io/en/stable/executing/cli.html#all-options) for all available options.

## Some outputs to check

Results are stored in a `results` folder in the pipeline directory.

### Assembly

The assemblies are always found at `results/03_assembly/<assembler>/<sample>/assembly.fa.gz`.
So in this example you can find the assemblies in `results/03_assembly/hybridspades/<sample>/assembly.fa.gz`.

```sh
seqkit stat results/03_assembly/hybridspades/*/assembly.fa.gz
```

| file                                                     | format | type | num_seqs | sum_len  | min_len | avg_len | max_len |
|----------------------------------------------------------|--------|------|----------|----------|---------|---------|---------|
| results/03_assembly/hybridspades/sample_0/assembly.fa.gz | FASTA  | DNA  | 6229     | 29373062 | 1000    | 4715.5  | 273884  |
| results/03_assembly/hybridspades/sample_1/assembly.fa.gz | FASTA  | DNA  | 7688     | 32712407 | 1000    | 4255.0  | 704375  |

Other files produced during the assembly process can be found in a compressed file at `results/03_assembly/<assembler>/<sample>/other_files.tar.gz`.

### Assembly quality check

You can find metaQUAST results in `results/04_assembly_qc/quast/<assembler>/<sample>/`.
This contains metrics of assembly, such as fragmentation, etc.
The `report.tsv` will contain several metrics (length of longest contig, N50...). An example for `sample_1`:

| Assembly                   | assembly |
|----------------------------|----------|
| # contigs (>= 0 bp)        | 7688     |
| # contigs (>= 1000 bp)     | 7688     |
| # contigs (>= 5000 bp)     | 968      |
| # contigs (>= 10000 bp)    | 380      |
| # contigs (>= 25000 bp)    | 145      |
| # contigs (>= 50000 bp)    | 71       |
| Total length (>= 0 bp)     | 32712407 |
| Total length (>= 1000 bp)  | 32712407 |
| Total length (>= 5000 bp)  | 19379117 |
| Total length (>= 10000 bp) | 15363611 |
| Total length (>= 25000 bp) | 11752610 |
| Total length (>= 50000 bp) | 9123766  |
| # contigs                  | 7688     |
| Largest contig             | 704375   |
| Total length               | 32712407 |
| GC (%)                     | 47.51    |
| N50                        | 8370     |
| N90                        | 1488     |
| auN                        | 75312.8  |
| L50                        | 488      |
| L90                        | 4993     |
| # N's per 100 kbp          | 310.84   |

### Gene catalogue

A non-redundant gene catalogue of the processed samples produced through assembly, Prodigal (gene calling) and MMseqs2 (dereplication) can be found at `results/04_assembly_qc/gene_clustering/<assembler>/non_redundant_gene_catalog.fna.gz`.

```sh
seqkit stat results/04_assembly_qc/gene_clustering/hybridspades/non_redundant_gene_catalog.fna.gz
```

| file                                                                                  | format | type | num_seqs | sum_len  | min_len | avg_len | max_len |
|---------------------------------------------------------------------------------------|--------|------|----------|----------|---------|---------|---------|
| results/04_assembly_qc/gene_clustering/hybridspades/non_redundant_gene_catalog.fna.gz | FASTA  | DNA  | 48115    | 36024402 | 102     | 748.7   | 13473   |

### Binning

Bins produced by each binner are found in `results/05_binning/<binner>/bins/<assembler>/<sample>`.

```
# ls results/05_binning/*/bins/*/*/bins

results/05_binning/metabat2/bins/hybridspades/sample_0/bins:
sample_0.1.fa.gz  sample_0.2.fa.gz  sample_0.3.fa.gz  sample_0.4.fa.gz  sample_0.5.fa.gz  sample_0.6.fa.gz  sample_0.7.fa.gz  sample_0.8.fa.gz  sample_0.BinInfo.txt.gz

results/05_binning/metabat2/bins/hybridspades/sample_1/bins:
sample_1.10.fa.gz  sample_1.11.fa.gz  sample_1.1.fa.gz  sample_1.2.fa.gz  sample_1.3.fa.gz  sample_1.4.fa.gz  sample_1.5.fa.gz  sample_1.6.fa.gz  sample_1.7.fa.gz  sample_1.8.fa.gz  sample_1.9.fa.gz  sample_1.BinInfo.txt.gz

results/05_binning/vamb/bins/hybridspades/sample_0/bins:
vae_1459.fa.gz  vae_1565.fa.gz  vae_3642.fa.gz  vae_626.fa.gz

results/05_binning/vamb/bins/hybridspades/sample_1/bins:
vae_159.fa.gz  vae_5291.fa.gz  vae_5414.fa.gz  vae_7351.fa.gz  vae_7352.fa.gz  vae_868.fa.gz
```

### Quality of the bins

CheckM2 assess quality of each of the produced bins.
The report result can be found at `results/06_binning_qc/checkm2/<binner>/<assembler>/<sample>/quality_report.tsv`.
For example for MetaBAT2 bins produced for `sample_1`:

| Name           | Completeness | Contamination | Completeness_Model_Used         | Translation_Table_Used | Coding_Density | Contig_N50 | Average_Gene_Length | Genome_Size | GC_Content | Total_Coding_Sequences | Total_Contigs | Max_Contig_Length | Additional_Notes |
|----------------|--------------|---------------|---------------------------------|------------------------|----------------|------------|---------------------|-------------|------------|------------------------|---------------|-------------------|------------------|
| sample_1.1.fa  | 11.13        | 0.08          | Neural Network (Specific Model) | 11                     | 0.0            | 10500      | 272.9763157894737   | 367551      | 0.36       | 380                    | 42            | 39221             | None             |
| sample_1.10.fa | 10.1         | 0.0           | Neural Network (Specific Model) | 11                     | 0.0            | 93189      | 298.1155462184874   | 496153      | 0.54       | 476                    | 9             | 108126            | None             |
| sample_1.11.fa | 41.71        | 0.63          | Neural Network (Specific Model) | 11                     | 0.0            | 2970       | 240.26419667590028  | 2298448     | 0.57       | 2888                   | 796           | 18874             | None             |
| sample_1.2.fa  | 89.15        | 0.03          | Neural Network (Specific Model) | 11                     | 0.0            | 130455     | 319.6632911392405   | 4683633     | 0.58       | 4345                   | 56            | 486197            | None             |
| sample_1.3.fa  | 58.15        | 3.85          | Neural Network (Specific Model) | 11                     | 0.0            | 3511       | 199.94266994266994  | 1757464     | 0.39       | 2442                   | 557           | 10517             | None             |
| sample_1.4.fa  | 51.16        | 4.24          | Neural Network (Specific Model) | 11                     | 0.0            | 3057       | 201.42902408111533  | 1120820     | 0.39       | 1578                   | 385           | 13981             | None             |
| sample_1.5.fa  | 83.26        | 0.17          | Neural Network (Specific Model) | 11                     | 0.0            | 15851      | 300.6990489130435   | 1543996     | 0.4        | 1472                   | 159           | 51036             | None             |
| sample_1.6.fa  | 100.0        | 0.11          | Neural Network (Specific Model) | 11                     | 0.0            | 572565     | 323.3019591141397   | 2528704     | 0.6        | 2348                   | 8             | 704375            | None             |
| sample_1.7.fa  | 90.84        | 4.12          | Neural Network (Specific Model) | 11                     | 0.0            | 8183       | 266.2099447513812   | 2401673     | 0.33       | 2534                   | 396           | 24738             | None             |
| sample_1.8.fa  | 94.06        | 5.54          | Neural Network (Specific Model) | 11                     | 0.0            | 39505      | 312.39275956284155  | 4700927     | 0.51       | 4392                   | 216           | 124085            | None             |
| sample_1.9.fa  | 31.57        | 1.82          | Neural Network (Specific Model) | 11                     | 0.0            | 2379       | 173.14610111396743  | 1546503     | 0.33       | 2334                   | 634           | 18496             | None             |

The results merged for all binners by sample is available at `results/06_binning_qc/checkm2/samples/<sample>/all_quality_reports.tsv`.
There is also a figure summarizing this table (`results/06_binning_qc/checkm2/samples/<sample>/all_quality_reports.pdf`):

![](https://drive.ird.fr/apps/files_sharing/publicpreview/SQ9kan5sySGiq6s?file=/&fileId=60556194&x=3456&y=2234&a=true&etag=e523f04a7d163d0b68fd52fd4c5771fc)

### Bins refinement

Better bins were produced by pooling SemiBin2's bins and MetaBAT2's bins by sample and refining using Binette.
These refined bins are stored in `results/07_bins_refinement/binette/<assembler>/<sample>/final_bins`.

```
# ls results/07_bins_refinement/binette/*/*/final_bins

results/07_bins_refinement/binette/hybridspades/sample_0/final_bins:
bin_2.fa  bin_36.fa  bin_4.fa  bin_6.fa  bin_8.fa

results/07_bins_refinement/binette/hybridspades/sample_1/final_bins:
bin_2.fa  bin_34.fa  bin_38.fa  bin_40.fa  bin_5.fa  bin_6.fa  bin_8.fa  bin_9.fa
```

There will be one TSV produced by Binette by sample, that summarizes the bins refinement.
They are at `results/07_bins_refinement/binette/<assembler>/<sample>/final_bins_quality_reports.tsv`.
Example of `sample_1`:

| bin_id | origin        | name              | completeness | contamination | score              | size    | N50    | contig_count |
|--------|---------------|-------------------|--------------|---------------|--------------------|---------|--------|--------------|
| 8      | metabat2;vamb | sample_1.6.fa.gz  | 99.97        | 0.15          | 99.67              | 2528704 | 572565 | 8            |
| 38     | union         | 12 | 1            | 99.6         | 0.09          | 99.41999999999999  | 5148159 | 115698 | 58           |
| 40     | union         | 14 | 3            | 86.21        | 0.19          | 85.83              | 1724317 | 15161  | 162          |
| 34     | diff          | 10 - 14           | 94.94        | 5.68          | 83.58              | 4698930 | 39505  | 215          |
| 9      | metabat2      | sample_1.7.fa.gz  | 90.03        | 3.96          | 82.11              | 2401673 | 8183   | 396          |
| 5      | metabat2      | sample_1.3.fa.gz  | 59.58        | 3.38          | 52.82              | 1757464 | 3511   | 557          |
| 6      | metabat2      | sample_1.4.fa.gz  | 50.9         | 4.61          | 41.68              | 1120820 | 3057   | 385          |
| 2      | metabat2      | sample_1.11.fa.gz | 41.52        | 0.49          | 40.540000000000006 | 2298448 | 2970   | 796          |

### Bins dereplication and filtration

The bins dereplication, performed by dRep, results can be found in `results/08_bins_postprocessing/dRep/<ani>/<assembler>`.
To have the final MAGs, these dereplicated bins are filtered based on CheckM2 quality metrics.
The MAGs are stored in `results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/<ani>/<assembler>/bins`.

```
# ls results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/*/hybridspades/bins/*.fa

results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/95/hybridspades/bins/bin_2.fa   results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/95/hybridspades/bins/bin_6.fa    results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/97/hybridspades/bins/bin_36.fa
results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/95/hybridspades/bins/bin_34.fa  results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/95/hybridspades/bins/bin_8_1.fa  results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/97/hybridspades/bins/bin_4.fa
results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/95/hybridspades/bins/bin_36.fa  results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/97/hybridspades/bins/bin_2.fa    results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/97/hybridspades/bins/bin_6.fa
results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/95/hybridspades/bins/bin_4.fa   results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/97/hybridspades/bins/bin_34.fa   results/08_bins_postprocessing/dereplicated_genomes_filtered_by_quality/97/hybridspades/bins/bin_8_1.fa
```

We see that we have the same number of MAGs at 95% and 97% ANI threshold. 
It is likely due to the small dataset of the example.
Increasing the number of samples should recover more MAGs at 97% ANI threshold than at 95%.

### Taxonomical annotation

Species-level MAGs are taxonomically annotated using GTDB-Tk.
The results can be found at `results/08_bins_postprocessing/gtdb_tk/<ani>/<assembler>/classify/*.summary.tsv`.
Depending of the metagenome and the presence of bacteria and/or archea, there would be a `gtdbtk.bac120.summary.tsv` and/or a `gtdbtk.ar53.summary.tsv` file.
An except of the annotation of the example (there are more columns):

| user_genome | classification                                                                                                                        | closest_genome_reference |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------|--------------------------|
| bin_2       | d__Bacteria;p__Bacillota;c__Bacilli;o__Lactobacillales;f__Streptococcaceae;g__Streptococcus;s__Streptococcus pneumoniae               | GCF_001457635.1          |
| bin_34      | d__Bacteria;p__Pseudomonadota;c__Gammaproteobacteria;o__Enterobacterales;f__Enterobacteriaceae;g__Escherichia;s__Escherichia coli     | GCF_003697165.2          |
| bin_36      | d__Bacteria;p__Pseudomonadota;c__Gammaproteobacteria;o__Enterobacterales;f__Enterobacteriaceae;g__Klebsiella;s__Klebsiella pneumoniae | GCF_000742135.1          |
| bin_4       | d__Bacteria;p__Bacillota;c__Bacilli;o__Staphylococcales;f__Staphylococcaceae;g__Staphylococcus;s__Staphylococcus aureus               | GCF_001027105.1          |
| bin_6       | d__Bacteria;p__Bacillota;c__Bacilli;o__Lactobacillales;f__Enterococcaceae;g__Enterococcus_B;s__Enterococcus_B faecium                 | GCF_029023785.1          |
| bin_8_1     | d__Bacteria;p__Actinomycetota;c__Actinomycetes;o__Propionibacteriales;f__Propionibacteriaceae;g__Cutibacterium;s__Cutibacterium acnes | GCF_003030305.1          |

### MAGs abundance

Species-level abundance derived from reads mapping on MAGs is estimated in the samples using CheckM.
You can find the results at `results/08_bins_postprocessing/checkm1/<ani>/hybridspades/<sample>/profile.processed.tsv`. 
This will look like it (here for `sample_1`):

| Bin Id  | Bin size (Mbp) | mapped reads | % mapped reads     | % binned populations | % community        |
|---------|----------------|--------------|--------------------|----------------------|--------------------|
| bin_2   | 1.769222       | 522894       | 23.116496720815032 | 41.498139287669645   | 41.498139287669645 |
| bin_34  | 4.69893        | 664365       | 29.37075457726476  | 19.85203655468516    | 19.85203655468516  |
| bin_36  | 4.849325       | 782251       | 34.582348767349174 | 22.649683220252005   | 22.649683220252005 |
| bin_4   | 2.720767       | 50982        | 2.2538511358336337 | 2.631011908996081    | 2.631011908996081  |
| bin_6   | 2.577321       | 38816        | 1.7160073298128422 | 2.114655194214333    | 2.114655194214333  |
| bin_8_1 | 2.528704       | 202687       | 8.960541468924555  | 11.254473834182775   | 11.254473834182775 |

### Metabolic models

Genome-level metabolic models built with CarveMe can be found at `results/08_bins_postprocessing/carveme/<ani>/<assembler>/<bin_name>.fa.xml.gz`. 
They are in SBML format (Systems Biology Markup Language).
Metabolic-level models can be found at `results/08_bins_postprocessing/carveme/<ani>/<assembler>/community.xml.gz`.

### Strain profiling

Strain profiling once performed by inStrain is available in `results/10_strain_profiling/inStrain/95/<assembler>`.
Results sample by sample are available in `results/10_strain_profiling/inStrain/95/<assembler>/<sample>`. 

Strain profiles have also been compared using inStrain.
It is available in `results/10_strain_profiling/inStrain/95/hybridspades/compare`.
For example, the `compare_genomeWide_compare.tsv` (see the [inStrain doc](https://instrain.readthedocs.io/en/latest/example_output.html) for details):

| genome    | name1               | name2               | coverage_overlap   | compared_bases_count | consensus_SNPs | population_SNPs | popANI             | conANI             | percent_compared   |
|-----------|---------------------|---------------------|--------------------|----------------------|----------------|-----------------|--------------------|--------------------|--------------------|
| bin_2.fa  | sample_0.sorted.bam | sample_1.sorted.bam | 0.9922109166743535 | 1716495              | 2833           | 3               | 0.9999982522524097 | 0.9983495436922333 | 0.9701976348926251 |
| bin_34.fa | sample_0.sorted.bam | sample_1.sorted.bam | 0.9962658071336433 | 4636948              | 18107          | 17              | 0.9999963337954189 | 0.9960950608029246 | 0.9868093374449076 |
| bin_36.fa | sample_0.sorted.bam | sample_1.sorted.bam | 0.9930491932717832 | 4781976              | 9343           | 112             | 0.9999765787197593 | 0.998046205167069  | 0.9861116753362581 |
| bin_4.fa  | sample_0.sorted.bam | sample_1.sorted.bam | 0.9252504553795092 | 2429634              | 14955          | 96              | 0.9999604878759517 | 0.9938447519255986 | 0.8929959823829089 |
| bin_6.fa  | sample_0.sorted.bam | sample_1.sorted.bam | 0.6681398566696966 | 1668312              | 1086           | 36              | 0.9999784213024902 | 0.9993490426251205 | 0.6473047012770237 |


## Information on run and logs

Information such as time or CPU usage by task are stored in `benchmark/`. For example, such information about the assembly of sample 0 is available at `benchmarks/03_assembly/hybridspades/sample_0.benchmark.txt` :

| s         | h:m:s   | max_rss  | max_vms  | max_uss  | max_pss  | io_in    | io_out   | mean_load | cpu_time |
|-----------|---------|----------|----------|----------|----------|----------|----------|-----------|----------|
| 3850.3290 | 1:04:10 | 23247.32 | 30747.06 | 23228.70 | 23234.82 | 28911.81 | 47521.96 | 1351.44   | 53780.53 |

The metrics are the metrics given by Snakemake's [benchmark](https://snakemake.readthedocs.io/en/stable/tutorial/additional_features.html#benchmarking) option.

Log for task can be found in `logs/`.

```
# ls logs/*

logs/03_assembly:
hybridspades

logs/04_assembly_qc:
gene_calling  gene_clustering  quast

logs/05_binning:
metabat2  minimap2  samtools  vamb

logs/06_binning_qc:
checkm2

logs/07_bins_refinement:
binette

logs/08_bins_postprocessing:
carveme  checkm1  checkm2  drep  genomes_filtration  genomes_list  gtdb_tk  prodigal

logs/10_strain_profiling:
inStrain  minimap2  refs
```

## MultiQC report

You can generate a [MultiQC](https://seqera.io/multiqc/) report of results generated by tools supported by MultiQC:

```sh
strainmake report --results results/ --logs logs/ --output multiqc_report/
```

> **Note:** `strainmake report` requires `multiqc` to be installed. If you haven't already: `conda install -c bioconda multiqc`.

If using the Docker version, use a command like:

```sh
docker run --rm -it \
  -v ... \
  --entrypoint /opt/conda/envs/snakemake8.24.1/bin/python3 \
  strainmake:latest \
  report --help
```

See also the [README](https://github.com/UMMISCO/strainmake/tree/master/workflow/scripts/multiqc_results#readme).
