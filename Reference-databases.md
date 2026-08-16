StrainMake needs a number of reference databases. Each one is declared
independently in the `databases:` section, because in practice they may not be kept
together:

```yaml
databases:
  gtdbtk: /shared/refdata/gtdb/release220
  bakta: /scratch/$USER/bakta
  checkm2: ""            # left empty: defaults to data/databases/checkm2
  bowtie2_index: false   # declared unused: this run never reads it
```

An entry can be:

* **a path**: use the copy that is already there, wherever it is;
* **empty**: fall back to a default under `data/databases/`, which is also
  where `strainmake fetch-databases` will put it;
* **`false`**: declare that this run does not use that database at all, so it
  is neither downloaded nor checked for.

Nothing in these directories is project-specific, so pointing several projects
at the same copy is normal.

Download everything the configuration calls for with:

```sh
strainmake fetch-databases --config path/to/config.yaml
```

StrainScan publishes its prebuilt databases only as per-species Google Drive
links, which cannot be downloaded unattended. Pick the one for your species from
[the StrainScan README](https://github.com/liaoherui/StrainScan#pre-built-databases-download), 
or build it, and put it at the `databases: strainscan:` path.

If you do not use a given tool, delete its section from the configuration
(`taxonomic_profiling: strainscan:`, for example). StrainMake then stops
checking for, and downloading, its database.

### Coming from an earlier version

Reference databases used to live in a few different places: inside `results/`
for the ones the pipeline downloaded, and at paths written into the conda
environment files for the ones you provided. They are now all declared in the
`databases:` section instead, one entry each. If you already have them, point
the configuration at where they are rather than downloading them again:

| Database | Where it used to be | Configuration key |
| :------- | :------------------ | :---------------- |
| bowtie2 host index | `results/02_preprocess/bowtie2/index` | `databases: bowtie2_index:` |
| CheckM2 | `results/06_binning_qc/checkm2/database` | `databases: checkm2:` |
| Bakta | `results/08_bins_postprocessing/bakta/database` | `databases: bakta:` |
| GTDB-Tk | `GTDBTK_DATA_PATH` in `workflow/envs/gtdb_tk.yaml` (default `data/gtdb_tk/release220`) | `databases: gtdbtk:` |
| Meteor | `REFERENCE` in `workflow/envs/meteor.yaml` (default `data/meteor_db`) | `databases: meteor:` |
| StrainScan | `REFERENCE` in `workflow/envs/strainscan.yaml` (default `data/strainscan`) | `databases: strainscan:` |
| MetaPhlAn | inside the conda environment | `databases: metaphlan:` |

The Gurobi licence CarveMe uses moved the same way, from `GRB_LICENSE_FILE` in
`workflow/envs/carveme.yaml` to `bins_postprocessing: carveme: gurobi_license:`
(same default, `config/gurobi.lic`).

StrainMake lists what it will use, and what is missing, before a run starts, so
a misconfigured path will show up immediately.