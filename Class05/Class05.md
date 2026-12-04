# Class 05: Data Viz with ggplot
Kayden (200477712)

- [Background](#background)
  - [Comparing base graphics with
    ggplot](#comparing-base-graphics-with-ggplot)
- [Gene Expression Plot](#gene-expression-plot)
- [The GapMinder Data](#the-gapminder-data)

## Background

Today we are going to learn all about the **ggplot2** package in R.

There are tones of graphics packages in R. These include “base R
graphics” (like the `plot()` function we used last day) and ad on
packages like **ggplot2**.

### Comparing base graphics with ggplot

We can use the in-build data frame `cars` to play with plotting:

``` r
head(cars)
```

      speed dist
    1     4    2
    2     4   10
    3     7    4
    4     7   22
    5     8   16
    6     9   10

``` r
plot(cars)
```

![](Class05_files/figure-commonmark/unnamed-chunk-2-1.png)

Now with the ggplot: First we need to install the package with
`install.packages()`.

> I do not want to run `install.packages("ggplot2")` in my quarto
> document as this will result me reinstalling the package everytime
> when I render my report. – just run the code in the console.

Every time I want to use a function from a given package I need to load
up with a `library()` call:

``` r
library(ggplot2)
ggplot(cars)
```

![](Class05_files/figure-commonmark/unnamed-chunk-3-1.png)

Every ggplot needs at least 3 things.

- the **data** (data.frame we want to plot from)
- the **aes** (how colums of the data map to the plot)
- the **geom** (how you want the plot drawn, points, lines, etc.)

``` r
ggplot(data=cars) +
  aes(x=speed, y=dist) +
  geom_point() +
  geom_smooth(method="lm") +
  theme_bw() +
  labs(x="Speed (MPH)",
       y="Stopping Distance (ft)",
       title= "Sily Plot of Stopping Distances")
```

    `geom_smooth()` using formula = 'y ~ x'

![](Class05_files/figure-commonmark/unnamed-chunk-4-1.png)

## Gene Expression Plot

Read the data from outline:

``` r
url <- "https://bioboot.github.io/bimm143_S20/class-material/up_down_expression.txt"
genes <- read.delim(url)
head(genes)
```

            Gene Condition1 Condition2      State
    1      A4GNT -3.6808610 -3.4401355 unchanging
    2       AAAS  4.5479580  4.3864126 unchanging
    3      AASDH  3.7190695  3.4787276 unchanging
    4       AATF  5.0784720  5.0151916 unchanging
    5       AATK  0.4711421  0.5598642 unchanging
    6 AB015752.4 -3.6808610 -3.5921390 unchanging

``` r
ggplot(data=genes) +
  aes(x=Condition1, y=Condition2) +
  geom_point() +
  labs(x= "Control",
       y= "Drug")
```

![](Class05_files/figure-commonmark/unnamed-chunk-6-1.png)

> Q: How many gnes are in this dataset?

``` r
nrow(genes)
```

    [1] 5196

> Q: How many are “up” regulated?

``` r
sum(genes$State == "up")
```

    [1] 127

``` r
table(genes$State)
```


          down unchanging         up 
            72       4997        127 

> Q: What perdentage of genes are “down” regulated?

``` r
sum(genes$State=="down")
```

    [1] 72

``` r
nrow(genes)
```

    [1] 5196

``` r
downgene <- sum(genes$State=="down")
totalgenes <- nrow(genes)
ans <- round(downgene/totalgenes*100, 4)
ans
```

    [1] 1.3857

The percentage of down genes is 1.3857% and that is that…

``` r
myplot <- ggplot(genes) +
  aes(x=Condition1, y=Condition2, col=State) +
  geom_point() +
  scale_colour_manual(values=c("blue", "gray", "red")) +
  labs(x= "Control",
       y= "Drug Treatment",
       title = "Just Another Scater Plot Made with ggplot",
       subtitle = "GLP-1 inhibitor from Novo")
```

``` r
myplot + theme_classic()
```

![](Class05_files/figure-commonmark/unnamed-chunk-12-1.png)

We can instal extra packages with `install.packages()` like theme
packages for spongebob colors or actually useful ones line **patchwork**
for combining plots:

``` r
library(patchwork)
p1 <- ggplot(mtcars) + geom_point(aes(mpg, disp))
p2 <- ggplot(mtcars) + geom_boxplot(aes(gear, disp, group = gear))
p3 <- ggplot(mtcars) + geom_smooth(aes(disp, qsec))
p4 <- ggplot(mtcars) + geom_bar(aes(carb))

# Use patchwork to combine them here:
(p1 | p2) / 
(p3 | p4)
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](Class05_files/figure-commonmark/unnamed-chunk-13-1.png)

``` r
p1 / (p2|p3|p4)
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](Class05_files/figure-commonmark/unnamed-chunk-14-1.png)

> Looking at parts of the data/doing multi-pannels. Separating the whole
> graph.

``` r
myplot +
  facet_wrap(~State)
```

![](Class05_files/figure-commonmark/unnamed-chunk-15-1.png)

## The GapMinder Data

The gapminder dataset is rather famous and has lot of stuff we can plot.

``` r
# File location online
url <- "https://raw.githubusercontent.com/jennybc/gapminder/master/inst/extdata/gapminder.tsv"

gapminder <- read.delim(url)
```

Have a wee peak:

``` r
head(gapminder)
```

          country continent year lifeExp      pop gdpPercap
    1 Afghanistan      Asia 1952  28.801  8425333  779.4453
    2 Afghanistan      Asia 1957  30.332  9240934  820.8530
    3 Afghanistan      Asia 1962  31.997 10267083  853.1007
    4 Afghanistan      Asia 1967  34.020 11537966  836.1971
    5 Afghanistan      Asia 1972  36.088 13079460  739.9811
    6 Afghanistan      Asia 1977  38.438 14880372  786.1134

> Q: How many data entries are there in this dataset?

``` r
nrow(gapminder)
```

    [1] 1704

> Q: How many countries in this dataset?

``` r
countries <- unique(gapminder$country)
length(countries)
```

    [1] 142

``` r
myplot <- ggplot(gapminder) +
  aes(gdpPercap, lifeExp, col=continent) +
  geom_point(alpha=0.4)
myplot
```

![](Class05_files/figure-commonmark/unnamed-chunk-20-1.png)

add some color…

``` r
myplot + facet_wrap(~continent)
```

![](Class05_files/figure-commonmark/unnamed-chunk-21-1.png)

``` r
ggplot(gapminder) +
  aes(lifeExp, fill=continent)+
  geom_histogram()
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](Class05_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
ggplot(gapminder) +
  aes(lifeExp, continent, fill=continent)+
  geom_boxplot()
```

![](Class05_files/figure-commonmark/unnamed-chunk-23-1.png)
