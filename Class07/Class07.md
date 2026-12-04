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

     [1]  1.44956204  0.10056530  0.09174813 -0.49735587 -0.24888894  1.08749958
     [7] -0.07275959  0.36610243 -0.66837749  2.11494618

``` r
hist(rnorm(10000))
```

![](Class07_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q: Return 30 numbers centered at +3 and another 30 centered at -3

``` r
two3s <- c(rnorm(30, mean=3), rnorm(30, mean=-3))
two3s
```

     [1]  2.877624  1.940438  2.383085  1.907677  4.753840  3.896304  3.906129
     [8]  2.919079  4.327032  1.284217  2.336449  4.015112  2.083173  1.364468
    [15]  3.534303  3.268838  2.676865  1.392196  2.436324  2.834185  2.975299
    [22]  2.643360  3.577474  4.303274  1.893778  1.381849  2.400545  4.562560
    [29]  2.537558  3.383433 -2.948926 -1.706147 -3.853378 -3.831014 -1.288775
    [36] -2.814249 -2.436995 -1.205528 -1.961194 -1.777829 -3.065843 -4.011448
    [43] -2.459856 -3.466156 -2.875815 -1.914385 -3.109665 -3.652606 -3.773748
    [50] -2.451423 -4.763237 -2.710193 -1.368918 -2.330361 -3.211663 -3.459482
    [57] -3.303460 -3.042090 -2.485186 -4.318339

``` r
z <- cbind(x=two3s, y=rev(two3s))
z
```

                  x         y
     [1,]  2.877624 -4.318339
     [2,]  1.940438 -2.485186
     [3,]  2.383085 -3.042090
     [4,]  1.907677 -3.303460
     [5,]  4.753840 -3.459482
     [6,]  3.896304 -3.211663
     [7,]  3.906129 -2.330361
     [8,]  2.919079 -1.368918
     [9,]  4.327032 -2.710193
    [10,]  1.284217 -4.763237
    [11,]  2.336449 -2.451423
    [12,]  4.015112 -3.773748
    [13,]  2.083173 -3.652606
    [14,]  1.364468 -3.109665
    [15,]  3.534303 -1.914385
    [16,]  3.268838 -2.875815
    [17,]  2.676865 -3.466156
    [18,]  1.392196 -2.459856
    [19,]  2.436324 -4.011448
    [20,]  2.834185 -3.065843
    [21,]  2.975299 -1.777829
    [22,]  2.643360 -1.961194
    [23,]  3.577474 -1.205528
    [24,]  4.303274 -2.436995
    [25,]  1.893778 -2.814249
    [26,]  1.381849 -1.288775
    [27,]  2.400545 -3.831014
    [28,]  4.562560 -3.853378
    [29,]  2.537558 -1.706147
    [30,]  3.383433 -2.948926
    [31,] -2.948926  3.383433
    [32,] -1.706147  2.537558
    [33,] -3.853378  4.562560
    [34,] -3.831014  2.400545
    [35,] -1.288775  1.381849
    [36,] -2.814249  1.893778
    [37,] -2.436995  4.303274
    [38,] -1.205528  3.577474
    [39,] -1.961194  2.643360
    [40,] -1.777829  2.975299
    [41,] -3.065843  2.834185
    [42,] -4.011448  2.436324
    [43,] -2.459856  1.392196
    [44,] -3.466156  2.676865
    [45,] -2.875815  3.268838
    [46,] -1.914385  3.534303
    [47,] -3.109665  1.364468
    [48,] -3.652606  2.083173
    [49,] -3.773748  4.015112
    [50,] -2.451423  2.336449
    [51,] -4.763237  1.284217
    [52,] -2.710193  4.327032
    [53,] -1.368918  2.919079
    [54,] -2.330361  3.906129
    [55,] -3.211663  3.896304
    [56,] -3.459482  4.753840
    [57,] -3.303460  1.907677
    [58,] -3.042090  2.383085
    [59,] -2.485186  1.940438
    [60,] -4.318339  2.877624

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
    1 -2.853264  2.859882
    2  2.859882 -2.853264

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 53.32164 53.32164
     (between_SS / total_SS =  90.2 %)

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
    1 -2.853264  2.859882
    2  2.859882 -2.853264

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 53.32164 53.32164
     (between_SS / total_SS =  90.2 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q: How do you get at the main clustering result (i.e. the “clustering
> vector”, a.k.a. membership vector)

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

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

     [1] 1085.84435  106.64329   88.61504   71.71183   66.57708   64.46422
     [7]   33.60966   29.20659   26.45765   25.77352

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
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can also run `cutree()` with `k=2` instead of a given `h=8` eight
value.

``` r
grps <- cutree(hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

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
