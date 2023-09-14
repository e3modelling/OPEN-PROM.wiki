# Loading Input Data Files
In this tutorial, you will find a brief guide about loading input data files to the OPEN-PROM model. This is accomplished by utilizing the complementary `mrprom` R package, also developed by E3-Modelling. To install this package, you'll need a recent version of the R language, available to [download here](https://www.r-project.org/). Furthermore, R should be added to the PATH variable of your OS, so check the instructions for [Windows](https://www.bbminfo.com/r/r-programming-environment-setup.php) and [Linux](https://www.digitalocean.com/community/tutorials/how-to-view-and-update-the-linux-path-environment-variable), if necessary. After making sure that R is correctly set up on your system, launch the R console and execute the following commands:

```
options(repos = c(CRAN = "@CRAN@", pik = "https://rse.pik-potsdam.de/r/packages"))
devtools::install_github("GAMS-dev/gdxrrw/gdxrrw")
devtools::install_github("https://github.com/e3modelling/mrprom")
```

Those commands will install the `mrprom` package, as well as additional dependencies that are necessary for its functionality. Please note, that you may be prompted to install the RBuildTools utility, so proceed in doing that too. 

