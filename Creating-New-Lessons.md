### Jupyter Lab
Jupyter Lab should be used for lessons that involve Python or (only) shell commands (*exception: nteract can be used for "simple" lessons to present ipynb files with a more visually-appealing---though less featureful---interface*).

### Data files
Any data files that are committed to the git repo should be at most KBs (not MBs).
To achieve this:
- Subset data sets
- Compress (maximally) where feasible (`gzip -9`, `bzip2`, `xz -9`)
    + Many tools can read various compressed file formats directly
- Download from external data sources at "run time" in a cell/code chunk
   - `wget` and `curl` are bundled in default binder image
   - [download.file()](https://stat.ethz.ch/R-manual/R-patched/library/utils/html/download.file.html) for R