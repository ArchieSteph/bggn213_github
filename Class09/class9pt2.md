# Class 9: Part 2, Comparative Structure Analysis
Kayden

## Background

Here we will perform PCA of protein structural data from the PDB.

## Setup

Load up the packages we will use

``` r
#library(bio3d)
#library(ggplot2)
```

``` r
#library(msa)
```

## Getting a sequence

We will start with single sequence ID

``` r
#id <- "1ake_A"
```

``` r
#aa <- get.seq(id)
```

``` r
#aa
```

> Q13. How many amino acids are in this sequence, i.e. how long is this
> sequence?

214

``` r
#Blast or hmmer search

#b <- blast.pdb(aa)
#hits <- plot(b)
```

``` r
#hits <- NULL
#hits$pdb.id <- c('1AKE_A','6S36_A','6RZE_A','3HPR_A','1E4V_A','5EJE_A','1E4Y_A','3X2S_A','6HAP_A','6HAM_A','4K46_A','3GMT_A','4PZL_A')
```

``` r
# Download releated PDB files
#files <- get.pdb(hits$pdb.id, path="pdbs", split=TRUE, gzip=TRUE)
```

``` r
# Align releated PDBs
#pdbs <- pdbaln(files, fit = TRUE, exefile="msa")
```

``` r
# library(bio3dview)

#view.pdbs(pdbs)
```

``` r
# Pak can install from multiple sources

#pak::pkg_install(c("bioboot/bio3dview"))
```

``` r
#pc.xray <- pca(pdbs)
#plot(pc.xray)
```

``` r
#plot(pc.xray, 1:2)
```

``` r
#view.pca(pc.xray)
```

Write a wee movie (called a trajectory) for viewing in Mol-star

``` r
#mktrj(pc.xray, file="pca_result.pdb")
```

``` r
#pdb <- read.pdb("4q21")
#cm <- cmap(pdb)
#plot.cmap(cm)
```
