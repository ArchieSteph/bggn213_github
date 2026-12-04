# Class 7: Machine Learning 1
Kayden

## Background

Today we will explore some unsupervised machine learning methods that
are very popular in bioinformatics, including clustering and
dimensionality reduction methods.

## K-means clustering

The main function in “base R” for K-means is called `kmeans()`.

Before going to deep let’s make up some data to cluster where we know
what the answer should be. For this we an use the `rnorm()` function:

``` r
rnorm(10)
```

     [1] -0.80083489 -1.17050483  1.26735163 -2.01935480  0.62733996  0.36750139
     [7]  0.02885237  1.20877682  0.23363470 -1.23572604

``` r
hist(rnorm(10000))
```

![](Class07_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q: Return 30 numbers centered at +3 and another 30 centered at -3

``` r
two3s <- c(rnorm(30, mean=3), rnorm(30, mean=-3))
two3s
```

     [1]  0.8635317  4.2567617  5.1875818  4.5787442  4.6027928  4.2989313
     [7]  1.4344025  3.1804458  1.1478530  1.6274502  1.1225577  4.2716885
    [13]  1.6767811  2.8417575  3.7547746  3.6330508  1.1913289  1.7136487
    [19]  1.8362810  3.7683201  2.9810116  2.8791769  1.1851907  5.2437826
    [25]  1.1872912  3.7470956  2.9404178  2.7151747  2.6427828  2.3938284
    [31] -3.4437616 -1.6278385 -1.9243326 -2.3885500 -4.4894872 -1.9717213
    [37] -2.7457721 -3.5597416 -2.7269931 -3.4166917 -4.5495450 -3.4496472
    [43] -2.2986992 -3.4513457 -3.6458818 -2.5950074 -3.2046125 -3.4632854
    [49] -4.5025480 -3.0079895 -2.5635643 -0.4958570 -2.4637545 -2.5541480
    [55] -3.5677930 -3.4639547 -3.5194144 -2.2887113 -1.1031946 -3.8722587

``` r
z <- cbind(x=two3s, y=rev(two3s))
z
```

                   x          y
     [1,]  0.8635317 -3.8722587
     [2,]  4.2567617 -1.1031946
     [3,]  5.1875818 -2.2887113
     [4,]  4.5787442 -3.5194144
     [5,]  4.6027928 -3.4639547
     [6,]  4.2989313 -3.5677930
     [7,]  1.4344025 -2.5541480
     [8,]  3.1804458 -2.4637545
     [9,]  1.1478530 -0.4958570
    [10,]  1.6274502 -2.5635643
    [11,]  1.1225577 -3.0079895
    [12,]  4.2716885 -4.5025480
    [13,]  1.6767811 -3.4632854
    [14,]  2.8417575 -3.2046125
    [15,]  3.7547746 -2.5950074
    [16,]  3.6330508 -3.6458818
    [17,]  1.1913289 -3.4513457
    [18,]  1.7136487 -2.2986992
    [19,]  1.8362810 -3.4496472
    [20,]  3.7683201 -4.5495450
    [21,]  2.9810116 -3.4166917
    [22,]  2.8791769 -2.7269931
    [23,]  1.1851907 -3.5597416
    [24,]  5.2437826 -2.7457721
    [25,]  1.1872912 -1.9717213
    [26,]  3.7470956 -4.4894872
    [27,]  2.9404178 -2.3885500
    [28,]  2.7151747 -1.9243326
    [29,]  2.6427828 -1.6278385
    [30,]  2.3938284 -3.4437616
    [31,] -3.4437616  2.3938284
    [32,] -1.6278385  2.6427828
    [33,] -1.9243326  2.7151747
    [34,] -2.3885500  2.9404178
    [35,] -4.4894872  3.7470956
    [36,] -1.9717213  1.1872912
    [37,] -2.7457721  5.2437826
    [38,] -3.5597416  1.1851907
    [39,] -2.7269931  2.8791769
    [40,] -3.4166917  2.9810116
    [41,] -4.5495450  3.7683201
    [42,] -3.4496472  1.8362810
    [43,] -2.2986992  1.7136487
    [44,] -3.4513457  1.1913289
    [45,] -3.6458818  3.6330508
    [46,] -2.5950074  3.7547746
    [47,] -3.2046125  2.8417575
    [48,] -3.4632854  1.6767811
    [49,] -4.5025480  4.2716885
    [50,] -3.0079895  1.1225577
    [51,] -2.5635643  1.6274502
    [52,] -0.4958570  1.1478530
    [53,] -2.4637545  3.1804458
    [54,] -2.5541480  1.4344025
    [55,] -3.5677930  4.2989313
    [56,] -3.4639547  4.6027928
    [57,] -3.5194144  4.5787442
    [58,] -2.2887113  5.1875818
    [59,] -1.1031946  4.2567617
    [60,] -3.8722587  0.8635317

``` r
plot(z)
```

![](Class07_files/figure-commonmark/unnamed-chunk-4-1.png)

``` r
kmeans(z, centers = 2)
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1 -2.945203  2.830148
    2  2.830148 -2.945203

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 78.57279 78.57279
     (between_SS / total_SS =  86.4 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
k <- kmeans(z, centers = 2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  2.830148 -2.945203
    2 -2.945203  2.830148

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 78.57279 78.57279
     (between_SS / total_SS =  86.4 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q: How do you get at the main clustering result (i.e. the “clustering
> vector”, a.k.a. membership vector)

``` r
k$cluster
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q: Make a results figure showing our data colored by cluster
> membership and bonus points add the cluster centers in a different
> color.

``` r
plot(z, col=k$cluster)
points(k$centers, col="blue", pch=15, cex=2)
```

![](Class07_files/figure-commonmark/unnamed-chunk-8-1.png)

> Q: Run K-means again and cluster into 4 groups and show the results
> figure as above. nstart let the kmeans run for certain times and take
> the best value.

``` r
k2 <- kmeans(z, centers=4, nstart=30)
plot(z, col=k2$cluster)
points(k2$centers, col="blue", pch=15, cex=1)
```

![](Class07_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q: Run kmeans with different values of `centers` between 1 and 10

``` r
ans <- NULL

for(i in 1:10) {
  #cat(i, "\n")
  k <- kmeans(z, centers=i)
  ans <- c(ans, k$tot.withinss)
}

ans
```

     [1] 1157.78605  157.14558  117.28023  104.73880   68.09356   59.31982
     [7]   49.95964   43.97517   47.82859   26.64487

``` r
plot(ans, type="o")
```

![](Class07_files/figure-commonmark/unnamed-chunk-11-1.png)

## Hierarchical Clustering

This main function for Hierarchical CLustering in base R is called
`hclust()`.

This function dors not take our “raw” data for clustering directly,
rather you must provide it with a “distance matrix” from your data.

``` r
d <- dist(z)
hc <- hclust(d)
hc
```


    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline(h=8, col="red")
```

![](Class07_files/figure-commonmark/unnamed-chunk-12-1.png)

We can “cut” our tree at a give height to yield grupings
(i.e. clusters). In R we do this with the `cutree()`

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 1 2 2 2 2 2 2 2 2

We can also run `cutree()` with `k=2` instead of a given `h=8` eight
value.

``` r
grps <- cutree(hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 1 2 2 2 2 2 2 2 2

> Q: Make a results figure of our data `z` colored by our Hierarchical
> Clustering results:

``` r
plot(z, col= grps)
points(grps, col="blue", pch=15, cex=1)
```

![](Class07_files/figure-commonmark/unnamed-chunk-15-1.png)

## Principal Component Anlysis (PCA)

Here we play with some silly data on the unhealthy eating habits of
folks from the UK

## Data Import

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names=1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

``` r
# Using base R
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](Class07_files/figure-commonmark/unnamed-chunk-17-1.png)

A plot that is somewhat useful is a pairs plot.

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class07_files/figure-commonmark/unnamed-chunk-18-1.png)

``` r
library(pheatmap)
pheatmap(x)
```

![](Class07_files/figure-commonmark/unnamed-chunk-19-1.png)

## PCA to the rescue

The main function in “base R” fro PCA is called `prcomp()`.

For this function we will want to take the transpose of our data so we
analyze the foods. t: transpose

``` r
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

``` r
t(x)
```

              Cheese Carcass_meat  Other_meat  Fish Fats_and_oils  Sugars
    England      105           245         685  147            193    156
    Wales        103           227         803  160            235    175
    Scotland     103           242         750  122            184    147
    N.Ireland     66           267         586   93            209    139
              Fresh_potatoes  Fresh_Veg  Other_Veg  Processed_potatoes 
    England               720        253        488                 198
    Wales                 874        265        570                 203
    Scotland              566        171        418                 220
    N.Ireland            1033        143        355                 187
              Processed_Veg  Fresh_fruit  Cereals  Beverages Soft_drinks 
    England              360         1102     1472        57         1374
    Wales                365         1137     1582        73         1256
    Scotland             337          957     1462        53         1572
    N.Ireland            334          674     1494        47         1506
              Alcoholic_drinks  Confectionery 
    England                 375             54
    Wales                   475             64
    Scotland                458             62
    N.Ireland               135             41

``` r
pca <- prcomp(t(x))
```

We can see how well our PCs are doing:

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -9.152022e-15
    Wales     -240.52915 -224.646925 -56.475555  5.560040e-13
    Scotland   -91.86934  286.081786 -44.415495 -6.638419e-13
    N.Ireland  477.39164  -58.901862  -4.877895  1.329771e-13

Let’s make our main PC plot results figure:

``` r
ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col=c("orange", "red", "blue", "darkgreen"))
```

![](Class07_files/figure-commonmark/unnamed-chunk-24-1.png)

Finally, let’s plot the variable “Loadings” i.e. how the original
variables contribute to the PC1.

``` r
pca$rotation
```

                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.409382587
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.729481922
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.331001134
    Fish                -0.084414983 -0.050754947  0.03906481  0.022375878
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.034512161
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.024943337
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248  0.021396007
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237  0.001606882
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.031153231
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902 -0.017379680
    Processed_Veg       -0.036488269 -0.045451802  0.05289191  0.021250980
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.227657348
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.100043319
    Beverages           -0.026187756 -0.030560542 -0.04135860 -0.018382072
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.222319484
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.273126013
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001890737

``` r
ggplot(pca$rotation) +
  aes(PC1, row.names(pca$rotation))+
  geom_col()
```

![](Class07_files/figure-commonmark/unnamed-chunk-25-1.png)
