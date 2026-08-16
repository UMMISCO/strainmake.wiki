Many HPC clusters allow their login nodes to reach the internet but not their
compute nodes. A default run fails there, because Snakemake creates its conda
environments on the node that executes the job.

An experimental fix is to do both network-dependent things (building the conda
environments and downloading the databases) ahead of time, from a machine that
does have access, into locations the compute nodes can read.

## 1. Point the configuration at shared storage

```yaml
deployment:
  # absolute path, on a filesystem the compute nodes can see
  conda_prefix: /shared/strainmake/envs

databases:
  # likewise: wherever each one lives, it has to be readable from the nodes
  gtdbtk: /shared/refdata/gtdb/release220
  checkm2: /shared/refdata/checkm2
  bakta: /shared/refdata/bakta
```

## 2. Prepare, from a node with internet access

```sh
strainmake run --config config.yaml --create-envs-only
strainmake fetch-databases --config path/to/config.yaml
```

The first builds every conda environment the pipeline uses into `conda_prefix`
and stops. The second downloads the reference databases. Both are one-off: they
are reusable by every subsequent run, and by other projects sharing the same
paths.

## 3. Run on the compute nodes

```sh
strainmake run --config path/to/config.yaml --offline --cores <CORES>
```

`--offline` reuses the prepared environments, tells the workflow it has no
network so that anything still trying to download fails immediately, and checks before
starting that the environments and every required database are actually there.

## Notes

- **`conda_prefix` must resolve to the same path on both sides.** Snakemake
  includes the *resolved* path of the environment directory in each
  environment's identity, so if it resolves differently on a compute node every
  environment is considered missing and rebuilt. 
  `strainmake run --create-envs-only` prints the resolved path.
  Compare it with `realpath /shared/strainmake/envs` on a compute node.
  Automounted or symlinked home and scratch directories are the usual culprits.
- **Prepare from a node of the same architecture** as the one that will run the
  jobs, because conda environments contain compiled binaries.
