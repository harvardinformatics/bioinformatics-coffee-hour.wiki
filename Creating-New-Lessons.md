## Choosing an Interface
Binder supports [several user interfaces](https://mybinder.readthedocs.io/en/latest/using.html#choose-from-multiple-user-interfaces).

### JupyterLab
JupyterLab should be used for lessons that involve Python or (only) shell commands (*exception: for "simple" lessons, [nteract](https://mybinder.readthedocs.io/en/latest/howto/user_interface.html?highlight=nteract#nteract) may provide a more visually-appealing---though less featureful---interface to ipynb files than JupyterLab.
See Danielle's [intro-to-awk tutorial using nteract](https://mybinder.org/v2/gh/harvardinformatics/bioinformatics-coffee-hour/2020-04-14_intro-to-awk?urlpath=nteract/tree/intro-to-awk/index.ipynb) as an example).

### RStudio Server
[RStudio Server](https://mybinder.readthedocs.io/en/latest/howto/user_interface.html?highlight=nteract#rstudio) is the obvious choice for R lessons.

## Git Repo Protocol
1. (first time setup) Clone the git repo
```
git clone https://github.com/harvardinformatics/bioinformatics-coffee-hour.git
cd bioinformatics-coffee-hour
```
2. Create a new branch for the lesson (convention: YYYY-MM-DD_lesson-directory)
```
git checkout -b 2021-01-26_intro_data_science_1
```
3. Create a directory for the lesson
```
mkdir intro_data_science
```
If the lesson is the first in a multi-part lesson (especially if shared data sets are used), a subdirectory is suggested:
```
mkdir -p intro_data_science/part_1
```
4. Create a binder directory for the lesson; change the binder symlink in the root directory of the git working tree to point to this new directory
```
mkdir intro_data_science/part_1/binder
ln -sf intro_data_science/part_1/binder .
git add binder
```
If any additional software packages are needed, populate the binder directory with one or more of the following files: [environment.yml](https://mybinder.readthedocs.io/en/latest/using/config_files.html?#environment-yml-install-a-conda-environment) (Conda), [apt.txt](https://mybinder.readthedocs.io/en/latest/using/config_files.html?#apt-txt-install-packages-with-apt-get) (Ubuntu packages), [requirements.txt](https://mybinder.readthedocs.io/en/latest/using/config_files.html?#requirements-txt-install-a-python-environment) (Python/pip), [install.R](https://mybinder.readthedocs.io/en/latest/using/config_files.html?#install-r-install-an-r-rstudio-environment).
Alternatively, a [Dockerfile](https://mybinder.readthedocs.io/en/latest/using/config_files.html?#dockerfile-advanced-environments) may be used for advanced configurations (this may also bew beneficial to reduce image rebuild times for R packages that require long build times; see the [ggplot-basics Dockerfile](https://github.com/harvardinformatics/bioinformatics-coffee-hour/blob/master/ggplot-basics/binder/Dockerfile) for an example).

5. Populate the lesson directory with a .ipynb file (JupyterLab) or .Rmd file (RStudio)
```
ls intro_data_science/part_1/
binder
ds_part_1.ipynb
```

6. Update README.md, adding a link to the notebook & binder URL at the bottom of lessons table.
```
| Tues, January 19, 2021 | [Intro to Data Science - Part 1](/intro_data_science/part_1/ds_part_1.ipynb) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/harvardinformatics/bioinformatics-coffee-hour/2021-01-19_intro_data_science_1?urlpath=lab/tree/intro_data_science/part_1/ds_part_1.ipynb) |
```
For Rstudio, the URL is of the form:
```
| Tues, Aug 4, 2020 | [Intro to R](/intro-to-r/index.Rmd) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/harvardinformatics/bioinformatics-coffee-hour/2020-08-04_intro-to-r?urlpath=rstudio) |
```
Note that unless a Dockerfile is used to copy the lesson directory to the image, an RStudio session will be launched in the root of the git working tree, and the user will have to navigate to the appropriate lesson directory.

7. During development, commit/push/test:
```
git commit
git push origin 2021-01-26_intro_data_science_1
```

8. When development is complete, merge the new branch into master, and create a tag with the same name as the branch
```
git checkout master
git merge 2021-01-26_intro_data_science_1
git push origin master
git tag 2021-01-26_intro_data_science_1
git push origin --tags
```

9. Finally, delete the branch locally (optional) and in the remote:
```
git branch -d 2021-01-26_intro_data_science_1
git push origin :refs/heads/2021-01-26_intro_data_science_1
```

## Data files
Any data files that are committed to the git repo should be at most KBs (not MBs).
To achieve this:
1. (**preferred**) Download from external data sources at "run time" in a cell/code chunk
   - `wget` and `curl` are bundled in default binder image
   - [download.file()](https://stat.ethz.ch/R-manual/R-patched/library/utils/html/download.file.html) for R
2. Subset data to the minimal needed to demonstrate a concept
3. Compress (maximally) where feasible (`gzip -9`, `bzip2`, `xz -9`)
    + Many tools can read various compressed file formats directly (e.g., R `read.table()` function)
