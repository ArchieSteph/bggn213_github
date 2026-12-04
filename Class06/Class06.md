# Class 06: R Functions
Kayden Ye

## Background

All functions in R have at least 3 things:

- a *name* (we pick this and use it to call the function)
- input *arguments* (one or more comma separated inputs) \_ the *body*
  (the lines of R code that do the work of the function)

## A First Function

Let’s write a function to add some numbers y is set to 0 by default.

``` r
add <- function(x, y=0) {
  x + y
}
```

We can test it out:

``` r
add(1, 100)
```

    [1] 101

``` r
add(c(1,2,10), 100)
```

    [1] 101 102 110

``` r
add(100)
```

    [1] 100

Function arguments can be *required* or *optional*. This just means they
have a default fall back value that is used if the user does not supply
one (like our `y` input above). Giving the argument with a default value
it would also run without actually giving an input.

What if we wanted to run our `add()` function on three inputs?

``` r
add <- function(x, y=0, z=0) {
  ans <- x + y + z
  x
  return(ans)
}
```

``` r
add(1, 100, 1)
```

    [1] 102

We can explicitly output or **return** a value from a function with the
special function`return()`. It is often a good idea to use this even
though we might not need it.

**Side-note** R has the ability to take a via any number of inputs that
you don’t have to spell out like our `x`, `y`, and `z` via `...` called
“dots” or “elipses” input argument.

## A DNA sequence generator

Write a wee funtion to generate random nucleotide sequences of a user
specified length.

A useful function to get us started here is the base R `sample()`
function.

``` r
sample(x=1:10, size=1)
```

    [1] 6

Let’s make a random di-nucleotide sequence:

``` r
sample(x=c("A","T","C","G"), size=100, replace=TRUE)
```

      [1] "G" "G" "A" "G" "T" "A" "A" "A" "A" "G" "T" "T" "G" "A" "C" "T" "T" "T"
     [19] "T" "C" "G" "C" "A" "G" "A" "C" "A" "C" "C" "C" "G" "T" "A" "G" "G" "C"
     [37] "C" "T" "G" "T" "A" "T" "G" "C" "T" "T" "G" "T" "T" "A" "T" "A" "C" "G"
     [55] "G" "T" "C" "A" "T" "A" "A" "T" "T" "T" "C" "T" "T" "T" "G" "G" "A" "C"
     [73] "A" "T" "C" "A" "G" "C" "C" "C" "T" "G" "A" "C" "C" "C" "T" "T" "C" "G"
     [91] "T" "C" "G" "A" "A" "T" "G" "G" "T" "C"

This is our working “snipet” of code that does what we want so lets make
it a function.

``` r
generate_dna <- function(seqlength=25){
  sample(x=c("A","T","C","G"), size=seqlength, replace=TRUE)
}
```

``` r
x <- generate_dna(6)
x
```

    [1] "A" "T" "T" "A" "T" "A"

### Optional Format Switch

At the mnut our lovely function returns sequences like this: “T” “G” “T”
“C” “T” “T” i.e. a multi element character vectr with one nucleotide per
element of the vector.

We may want it to look like this “TGTCTT”, which will likely to be more
useful.

A base R function that might help us here s `paste()`

``` r
paste(generate_dna(3), collapse = "")
```

    [1] "TGG"

``` r
generate_dna <- function(seqlength=25){
  n <- sample(x=c("A","T","C","G"), size=seqlength, replace=TRUE)
  paste(n, collapse="")
}
generate_dna()
```

    [1] "ACTGCCACCAAGTGTTCGTTGGCGT"

We want to allow the user to pick the format, for this we can use a
TRUE/FALSE kind of input argument…

``` r
generate_dna <- function(seqlength=25, fasta=TRUE){
  n <- sample(x=c("A","T","C","G"), size=seqlength, replace=TRUE)
  cat("Hello...")
  
  if(fasta){
    cat("... is it me your looking for...")
    n <- paste(n, collapse="")
  }
  return(n)
}
```

``` r
generate_dna(6, fasta=TRUE)
```

    Hello...... is it me your looking for...

    [1] "TGAAAA"

``` r
x <- generate_dna(6, fasta=TRUE)
```

    Hello...... is it me your looking for...

``` r
x
```

    [1] "TCGTAG"

We want FASTA format like the rest of the world uses.

> len6 AGTCAT

``` r
generate_dna <- function(seqlength=25, fasta=TRUE){
  
  n <- sample(x=c("A","T","C","G"), size=seqlength, replace=TRUE)
  
  if(fasta){
    id <- paste(">len", seqlength, sep = "")
    n <- paste(n, collapse="")
    cat(id, n, sep = "\n")
  }
  return(n)
}
```

``` r
x <- generate_dna(6)
```

    >len6
    TCAGAC

> Q. Write a function called `generate_protein()` that makes random
> peptide sequences of a user specified length in FASTA format?

## A Protein Sequence Generator

``` r
aa <- c("A", "R", "N", "D", "C", "Q", "E", "G", "H", "I", 
                   "L", "K", "M", "F", "P", "S", "T", "W", "Y", "V")
generate_protein <- function(seqlength=100, fasta=TRUE){
  
  n <- sample(x=aa, size=seqlength, replace=TRUE)
  
  if(fasta){
    id <- paste(">len", seqlength, sep = "")
    n <- paste(n, collapse="")
    cat(id, n, sep = "\n")
  }
  return(n)
}
```

``` r
x <- generate_protein()
```

    >len100
    EREHIHMSLEWNVENGVSHDQCMDQHKTPNFPNLYIRYLQMIAFYTMWINRNHTFKCDDGHNTRKSYFWNHEDPMGNAFWGCVKNMPDLECPWVLQQVQW

## Generate Protein

> Q. Use our new `generate_protein()` function to make a series of
> random protein sequences ranging from 6 to 13 amino acids in length

``` r
for (x in 6:13) {
  i <- generate_protein(x)
}
```

    >len6
    GHWWFI
    >len7
    IHFEDYV
    >len8
    DRPAAMLV
    >len9
    TANHIPECF
    >len10
    HQQQRVAVIG
    >len11
    HTFKYFRLTTY
    >len12
    MTYMDPVIIERY
    >len13
    ESMYVAIYPAYFD

Another very R specific way to do this is with the `sapply()` function:

``` r
x <- sapply(6:13, generate_protein)
```

    >len6
    HVRSEH
    >len7
    KGFFKEI
    >len8
    QLCWYHSL
    >len9
    RTVHRYNDN
    >len10
    GHCHRKQTGP
    >len11
    SLIWSSHCTRD
    >len12
    MITNQNGRSSVG
    >len13
    DPARQGPTKETDK

> Q. Are these sequences unique in Nature? To test this we will BLASTp
> all of them against the NR database.

| Length | %Cov | %Ide  | Unique |
|--------|------|-------|--------|
| 6      | 100  | 100   | No     |
| 7      | 100  | 100   | No     |
| 8      | 100  | 87.5  | Yes    |
| 9      | 100  | 88.89 | Yes    |
| 10     | 80   | 100   | Yes    |
| 11     | 91   | 90    | Yes    |

> Q. Connecting the findings to Immunology:

MHC proteins present 8-9 aa to the immune cells because lower than 8 it
is not unique anymore. Unique proteins starts with 8 aa random
combination as what we found here.
