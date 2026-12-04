# Class 15 Using AWS Instances
Kayden Ye

hi class15. This is just a very basic text editor.

Nano: a very basic text editor

pwd: print work directory

ls: list files and directories

cd: change directory

rm: remove (i.e. delete)

cp: copy files or dirs `cp SOURCE DESTINATION`

mv: move files or dirs `mv SOURCE DESTINATION` (rename)

less: view file (scrollable) q (quit/exit)

    KEY=~/Desktop/BGGN213/bggn213_kayden.pem
    SERVER=ubuntu@ec2-32-184-22-212.us-west-2.compute.amazonaws.com

    ssh -i $KEY $SERVER

    scp -i $KEY $SERVER:~/work/results.txt .

> Q1. What does the star character accomplish in gunzip \*.faa.gz
> command here?

The start sign just tell the program to ignore whatever is before the
.faa.gz and just look for all files that end with .faa.gz. So it will
gunzip all the files that end with .faa.gz in the current directory.

> Q2: How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

57055 sequences.

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

It just showed the first 11 lines of the mouse.1.protein.faa file in the
terminal window, but it did not create a new file called mm-first.fa.

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)? You can do less mm-first.fa to see the contents of that
> file (or more mm-first.fa). Type space-bar to move down and ‘q’ to get
> out of paging mode. Make sure you have run the correct command above
> with the one ‘\>’ symbol so you only have two sequences in your new
> file.

It copied the first 11 lines into the mm-first.fa file twice.

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

use the `grep -c` command and there are 95 sequences.

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total? Tip: Useful functions here will
> include read.delim() and colnames() to set the missing column names.
> Our TSV file has no header line, so we need header=FALSE (what happens
> to the first alignment if you leave this out?).

52447

``` r
res <- read.delim("results.txt", header=FALSE)

# Set the colnames
colnames(res) <- c("qseqid", "sseqid", "pident",
                   "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart",
                   "send", "evalue", "bitscore")
nrow(res)
```

    [1] 52447

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

``` r
library(package = "ggplot2")
ggplot(res) +aes(x=bitscore) + 
  geom_histogram(binwidth=10, fill="blue", color="black")
```

![](class15_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

``` r
ggplot(res, aes(x = pident, y = bitscore)) +
  geom_point() +
  labs(x = "Percent Identity", y = "Bitscore") +
  theme_minimal()
```

![](class15_files/figure-commonmark/unnamed-chunk-4-1.png)

They seem to have a positive relationship to each other.

> Q9. Finally, generate the following plot with associated trend line?
> Hint: The “alignment length” is in the length column. You could also
> estimate it from qend - qstart; why are these two not quite the same?

``` r
ggplot(res, aes(x = length*pident, y = bitscore)) +
  geom_point() +
  geom_smooth(method = "lm", color = "blue") +
  labs(x = "Percent Identity * Alignment Length", y = "Bitscore") +
  theme_minimal()
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-5-1.png)

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

``` r
ggplot(res, aes(x = length*pident, y = -log(evalue))) +
  geom_point() +
  geom_smooth(method = "lm", color = "blue") +
  labs(x = "Percent Identity * Alignment Length", y = "Bitscore") +
  theme_minimal()
```

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 284 rows containing non-finite outside the scale range
    (`stat_smooth()`).

![](class15_files/figure-commonmark/unnamed-chunk-6-1.png)

E-values can span many orders of magnitude. The log makes those
differences easier to see, and the minus sign puts smaller E-values
(stronger matches) higher on the plot.
