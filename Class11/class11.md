# Class 11: AlphaFold structure prediction
Kayden

## Background

We ran AlphafFold2 from
[colabfold](https://colab.research.google.com/github/sokrypton/ColabFold/blob/main/AlphaFold2.ipynb)

We will:

1.  Read all model AF2 files
2.  Calculate RMSD between all models
3.  Calculate RMSF between all residues of all models
4.  Examine AF2 scores pLDDT and PAE
5.  Calculate residue conservation scores for all residues

## HIV-Pr Monomer

We get a zip archive file from colabfold that I hve moved and unziped in
my project directory

### 1. Read all model AF2 files

``` r
model_dir <- "hiv_monomer_94b5b/"
```

``` r
pdb.files <- list.files(model_dir, pattern=".pdb", full.names = T)
```

``` r
library(bio3d)

pdbs <- pdbaln(pdb.files, fit=T, exefile="msa")
```

    Reading PDB files:
    hiv_monomer_94b5b//hivprdimer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    hiv_monomer_94b5b//hivprdimer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    hiv_monomer_94b5b//hivprdimer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    hiv_monomer_94b5b//hivprdimer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    hiv_monomer_94b5b//hivprdimer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: hiv_monomer_94b5b//hivprdimer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: hiv_monomer_94b5b//hivprdimer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: hiv_monomer_94b5b//hivprdimer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: hiv_monomer_94b5b//hivprdimer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: hiv_monomer_94b5b//hivprdimer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

### 2. RMSD

``` r
rd <- rmsd(pdbs)
```

    Warning in rmsd(pdbs): No indices provided, using the 99 non NA positions

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](class11_files/figure-commonmark/unnamed-chunk-5-1.png)

### 3. RMSF per residue

``` r
rf <- rmsf(pdbs$xyz)

plot(rf, type="h")
```

![](class11_files/figure-commonmark/unnamed-chunk-6-1.png)

### 4. Examine AF2 scores pLDDT and PAE

``` r
plot(pdbs$b[1,], typ="l")
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="lightblue")
points(pdbs$b[4,], typ="l", col="yellow")
points(pdbs$b[5,], typ="l", col="lightgreen")
```

![](class11_files/figure-commonmark/unnamed-chunk-7-1.png)

### 5. Score Residue conservation

``` r
aln_file <- list.files(model_dir, pattern=".a3m", full.name=T)
```

``` r
aln <- read.fasta(aln_file, to.upper = T)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
s <- conserv(aln)
```

``` r
plot(s, typ="h")
```

![](class11_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
consensus(aln, cutoff=0.9)$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
library(bio3dview)

#view.pdbs(pdbs, colorScheme = "bfactor")
```
