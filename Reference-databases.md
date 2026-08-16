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