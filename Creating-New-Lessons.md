When creating a lesson:
* Any data files that are committed to the git repo should be at most KBs (not MBs).
    - Subset data sets
    - Compress (maximally) where feasible (`gzip -9`, `bzip2`, `xz -9`)
       + Many tools can read various compressed file formats directly
    - Download from external data sources at "run time" in a cell/code chunk
       - `wget` and `curl` are bundled in default binder image
       - [download.file()](https://stat.ethz.ch/R-manual/R-patched/library/utils/html/download.file.html) for R