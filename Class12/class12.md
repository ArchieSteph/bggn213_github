# Class 12: RNA Seq with DESeq2
Kayden

## Background

The data for this hands-on session comes from a published RNA-seq
experiment where airway smooth muscle cells were treated with
dexamethasone, a synthetic glucocorticoid steroid with anti-inflammatory
effects

``` r
library(DESeq2)
```

## Data Import

``` r
counts <- read.csv("airway_scaledcounts.csv", row.names=1)
metadata <- read.csv("airway_metadata.csv", row.names=1)
```

> Q1: How many genes are in this dataset?

``` r
nrow(counts)
```

    [1] 38694

> Q2: How many total samples (experiments) and of those how many
> “controls”?

``` r
ncol(counts)
```

    [1] 8

8 experiments and 4 controls

``` r
dim(metadata)
```

    [1] 8 3

``` r
nrow(metadata)
```

    [1] 8

``` r
table(metadata$dex)
```


    control treated 
          4       4 

``` r
sum(metadata$dex=="control")
```

    [1] 4

## Analysis

Let’s extract out just the “control” samples and then a separate
data.frame for the “treated” samples.

``` r
control.inds <- metadata$dex == "control"
control.counts <- counts[,control.inds]
```

``` r
head(control.counts)
```

                    SRR1039508 SRR1039512 SRR1039516 SRR1039520
    ENSG00000000003        723        904       1170        806
    ENSG00000000005          0          0          0          0
    ENSG00000000419        467        616        582        417
    ENSG00000000457        347        364        318        330
    ENSG00000000460         96         73        118        102
    ENSG00000000938          0          1          2          0

``` r
treated.inds <- metadata$dex == "treated"
treated.counts <- counts[,treated.inds]
```

> Q3. How would you make the above code in either approach more robust?
> Is there a function that could help here?

rowMeans

> Q4. Follow the same procedure for the treated samples (i.e. calculate
> the mean per gene across drug treated samples and assign to a labeled
> vector called treated.mean)

``` r
treated.mean <- rowMeans(treated.counts)
control.mean <- rowMeans(control.counts)

meancounts <- data.frame(control.mean, treated.mean)
head(meancounts)
```

                    control.mean treated.mean
    ENSG00000000003       900.75       658.00
    ENSG00000000005         0.00         0.00
    ENSG00000000419       520.50       546.00
    ENSG00000000457       339.75       316.50
    ENSG00000000460        97.25        78.75
    ENSG00000000938         0.75         0.00

> Q5 (a). Create a scatter plot showing the mean of the treated samples
> against the mean of the control samples.

``` r
plot(meancounts)
```

![](class12_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q5 (b).You could also use the ggplot2 package to make this figure
> producing the plot below. What geom\_?() function would you use for
> this plot?

``` r
library(ggplot2)
ggplot(meancounts) +
  aes(control.mean, treated.mean)+
  geom_point(alpha=0.3)+
  geom_abline(slope = 1, intercept = 0, color = "red")
```

![](class12_files/figure-commonmark/unnamed-chunk-11-1.png)

> Q6. Try plotting both axes on a log scale. What is the argument to
> plot() that allows you to do this?

``` r
plot(meancounts, log="xy")
```

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15032 x values <= 0 omitted
    from logarithmic plot

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15281 y values <= 0 omitted
    from logarithmic plot

![](class12_files/figure-commonmark/unnamed-chunk-12-1.png)

We often use the concept of “fold-change” this is just the log fraction
of treated over control.

``` r
log2(20/20)
```

    [1] 0

``` r
log2(40/20)
```

    [1] 1

``` r
log2(10/20)
```

    [1] -1

``` r
log2(5/20)
```

    [1] -2

``` r
meancounts$log2fc <- log2(meancounts$treated.mean/
                            meancounts$control.mean)
head(meancounts)
```

                    control.mean treated.mean      log2fc
    ENSG00000000003       900.75       658.00 -0.45303916
    ENSG00000000005         0.00         0.00         NaN
    ENSG00000000419       520.50       546.00  0.06900279
    ENSG00000000457       339.75       316.50 -0.10226805
    ENSG00000000460        97.25        78.75 -0.30441833
    ENSG00000000938         0.75         0.00        -Inf

The off NaN and -Inf values in here are all due to the zero count genes
that we need to remove before doing any real analysis - as we ca’t say
anything about them anyway (we have no data for them!)

``` r
to.keep <- rowSums(meancounts[,1:2]) > 10
mycounts <- meancounts[to.keep,]
```

> Q: How many genes do we have left after this filter?

``` r
nrow(mycounts)
```

    [1] 16490

> Q: How many genes are “up regulated” with a log2fc \>= +2?

``` r
mycounts$log2fc <- log2(mycounts$treated.mean/
                            mycounts$control.mean)

up.regulated <- mycounts$log2fc >= 2
down.regulated <-  mycounts$log2fc <= -2
sum(up.regulated)
```

    [1] 127

``` r
sum(down.regulated)
```

    [1] 142

## DESeq Analysis

OK lets do this properly and put some stats behind these numbers… For
DESeq we need to suply 3 things in a very specific data structure:

- countData (our counts)
- colData (our metadata)
- design (the setup of our experiments)

``` r
dds <- DESeqDataSetFromMatrix(countData = counts,
                              colData = metadata,
                              design = ~dex)
```

    converting counts to integer mode

    Warning in DESeqDataSet(se, design = design, ignoreRank): some variables in
    design formula are characters, converting to factors

``` r
dds <- DESeq(dds)
```

    estimating size factors

    estimating dispersions

    gene-wise dispersion estimates

    mean-dispersion relationship

    final dispersion estimates

    fitting model and testing

``` r
res <- results(dds)
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163017
    ENSG00000000005        NA
    ENSG00000000419  0.175937
    ENSG00000000457  0.961682
    ENSG00000000460  0.815805
    ENSG00000000938        NA

``` r
write.csv(res, file="my_results.csv")
```

## Summary results figure

A common summary figure combines log2 fold changes with adjusted
P-values, and is called a Volcano plot:

``` r
ggplot(res)+
  aes(log2FoldChange, -log(padj))+
  geom_point()+
  geom_vline(xintercept = c(+2, -2), col="red", lty=2)+
  geom_hline(yintercept=-log(0.05), col="red", lty=2)
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](class12_files/figure-commonmark/unnamed-chunk-22-1.png)

Let’s add some color

``` r
my_cols <- rep("gray", nrow(res))
my_cols[res$log2FoldChange>=2] <- "pink"
my_cols[res$log2FoldChange<=-2] <- "lightblue"
my_cols[res$padj > 0.05] <- "grey"

ggplot(res)+
  aes(log2FoldChange, -log(padj))+
  geom_point(col=my_cols)+
  geom_vline(xintercept = c(+2, -2), col="red", lty=2)+
  geom_hline(yintercept=-log(0.05), col="red", lty=2)
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](class12_files/figure-commonmark/unnamed-chunk-23-1.png)

``` r
x <- c(5,1,NA,NA,NA)
mean(x, na.rm=T)
```

    [1] 3

## Adding Annotation Data

``` r
library(AnnotationDbi)
library(org.Hs.eg.db)
```

``` r
columns(org.Hs.eg.db)
```

     [1] "ACCNUM"       "ALIAS"        "ENSEMBL"      "ENSEMBLPROT"  "ENSEMBLTRANS"
     [6] "ENTREZID"     "ENZYME"       "EVIDENCE"     "EVIDENCEALL"  "GENENAME"    
    [11] "GENETYPE"     "GO"           "GOALL"        "IPI"          "MAP"         
    [16] "OMIM"         "ONTOLOGY"     "ONTOLOGYALL"  "PATH"         "PFAM"        
    [21] "PMID"         "PROSITE"      "REFSEQ"       "SYMBOL"       "UCSCKG"      
    [26] "UNIPROT"     

``` r
res$symbol <- mapIds(org.Hs.eg.db,
                     keys= rownames(res), # current IDs
                     keytype = "ENSEMBL", # current ID format
                     column = "SYMBOL")   # the new format I want to map to
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$genename <- mapIds(org.Hs.eg.db,
                     keys= rownames(res), # current IDs
                     keytype = "ENSEMBL", # current ID format
                     column = "GENENAME")   # the new format I want to map to
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$entrez   <- mapIds(org.Hs.eg.db,
                     keys= rownames(res), # current IDs
                     keytype = "ENSEMBL", # current ID format
                     column = "ENTREZID")   # the new format I want to map to
```

    'select()' returned 1:many mapping between keys and columns

``` r
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 9 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj      symbol               genename      entrez
                    <numeric> <character>            <character> <character>
    ENSG00000000003  0.163017      TSPAN6          tetraspanin 6        7105
    ENSG00000000005        NA        TNMD            tenomodulin       64102
    ENSG00000000419  0.175937        DPM1 dolichyl-phosphate m..        8813
    ENSG00000000457  0.961682       SCYL3 SCY1 like pseudokina..       57147
    ENSG00000000460  0.815805       FIRRM FIGNL1 interacting r..       55732
    ENSG00000000938        NA         FGR FGR proto-oncogene, ..        2268

``` r
write.csv(res, file="my_results_annotated.csv")
```
