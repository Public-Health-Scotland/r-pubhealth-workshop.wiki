# Intructions before workshop
Make sure you have installed the following packages:
* General data manipulation and plotting packages: `install.packages(c("ggplot2", "dplyr", "tidyr"))`
* For session 1: `install.packages(c("epiR", "epitools", "dsr", "PHEindicatormethods", "dsrTest", "popEpi"))`
* For session 2: `install.packages(c("readr", "shiny", "gridExtra))`


* `install.packages(devtools) # if not installed before` # I've actually submitted it to cran now, so hopefully will be up!!!
  ` devtools::install_github("m-allik/SocEpi") # not in CRAN`

These packages may have further dependencies and R will prompt you to install these also. After installation you can load packages using `library()`, e.g. `library(ggplot2)`.

**Note!** Packages can be build under different R versions and depend on other packages that only work with certain versions of R. For example, that package `dsr` depends of package `doBy` which requires R version 3.6. If you are using an earlier version of R you either need to reinstall a new R version or skip the exercises that use `dsr`.

Clone/download this GitHub repository.