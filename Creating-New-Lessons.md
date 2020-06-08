## Choosing an Interface
Binder supports [several user interfaces](https://mybinder.readthedocs.io/en/latest/using.html#choose-from-multiple-user-interfaces).

### Jupyter Lab
Jupyter Lab should be used for lessons that involve Python or (only) shell commands (*exception: for "simple" lessons, [nteract](https://mybinder.readthedocs.io/en/latest/howto/user_interface.html?highlight=nteract#nteract) may provide a more visually-appealing---though less featureful---interface to ipynb files than Jupyter Lab.
See Danielle's [intro-to-awk tutorial using nteract](https://mybinder.org/v2/gh/harvardinformatics/bioinformatics-coffee-hour/2020-04-14_intro-to-awk?urlpath=nteract/tree/intro-to-awk/index.ipynb) as an example).

### RStudio
TODO

## Git Repo Protocol
TODO

## Data files
Any data files that are committed to the git repo should be at most KBs (not MBs).
To achieve this:
- Subset data sets
- Compress (maximally) where feasible (`gzip -9`, `bzip2`, `xz -9`)
    + Many tools can read various compressed file formats directly
- Download from external data sources at "run time" in a cell/code chunk
   - `wget` and `curl` are bundled in default binder image
   - [download.file()](https://stat.ethz.ch/R-manual/R-patched/library/utils/html/download.file.html) for R