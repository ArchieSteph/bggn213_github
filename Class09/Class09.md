# Class 09: Structural Bioinformatics (pt.1)
Kayden

## Background

The [PDB database](www.rcsb.org) is the main repository of biomolecular
data:

We can “script” the PDB statistics data from
https://www.rcsb.org/statistics/summary with the **datapasta** package.

               Molecular.Type   Xray    EM   NMR Integrative Multiple.methods
    1          Protein (only) 184948 25926 12907         365              232
    2 Protein/Oligosaccharide  10729  4048    34           8               11
    3              Protein/NA   9345  7539   288          27                8
    4     Nucleic acid (only)   3222   347  1599           3               15
    5                   Other    178    27    35           4                0
    6  Oligosaccharide (only)     11     1     6           0                1
    7                   Total 208433 37888 14869         407              267
      Neutron Other  Total
    1      86    32 224496
    2       1     0  14831
    3       0     0  17207
    4       3     1   5190
    5       0     0    244
    6       0     4     23
    7      90    37 261991

> Q1: What percentage of structures in the PDB are solved by X-Ray and
> Electron Microscopy?

``` r
total.ind <- pdb$Molecular.Type == "Total"
n.Xray <- pdb$Xray[total.ind]
n.EM <-  pdb$EM[total.ind]
n.total <- pdb$Total[total.ind]
n.Xray/n.total*100
```

    [1] 79.55731

``` r
n.EM/n.total*100
```

    [1] 14.46157

> Q2: What proportion of structures in the PDB are protein?

``` r
total.mol <- pdb$Molecular.Type == "Protein (only)"
n.protein <- pdb$Total[total.mol]
n.protein/n.total *100
```

    [1] 85.68844

> Q3. What percent of known protein sequences have a known protein
> structures?

``` r
round(224496/149430635 *100, 2)
```

    [1] 0.15

## Mol-start viewer

An image from Mol-star of HIV-protease(or HIV-PR)

![HIV-PR is a homo-dimer with two chains](1HSG.png)

> Q4: Water molecules normally have 3 atoms. Why do we see just one atom
> per water molecule in this structure?

Because the resolution is 2 angstrom and the hydrogen is too small to be
detected. So only oxygen is showing.

> Q5: There is a critical “conserved” water molecule in the binding
> site. Can you identify this water molecule? What residue number does
> this water molecule have

The water molecule number is HOH 308

> Q6: Generate and save a figure clearly showing the two distinct chains
> of HIV-protease along with the ligand. You might also consider showing
> the catalytic residues ASP 25 in each chain and the critical water (we
> recommend “Ball & Stick” for these side-chains). Add this figure to
> your Quarto document.

Discussion Topic: Can you think of a way in which indinavir, or even
larger ligands and substrates, could enter the binding site?

They got in before the dimerization of this protease.

![HIV-PR with Highlighted 25D on both chains and the critical water
molecule interaction in relaion to the
inhibition](1HSG2.png){**?@fig-surf**}

![Surface display showing active site cavity](1HSG-surf.png)

## Reading structural data in R.

We can use the **bio3d package** to work with structural data in R

``` r
library(bio3d)
hiv <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

``` r
hiv
```


     Call:  read.pdb(file = "1hsg")

       Total Models#: 1
         Total Atoms#: 1686,  XYZs#: 5058  Chains#: 2  (values: A B)

         Protein Atoms#: 1514  (residues/Calpha atoms#: 198)
         Nucleic acid Atoms#: 0  (residues/phosphate atoms#: 0)

         Non-protein/nucleic Atoms#: 172  (residues: 128)
         Non-protein/nucleic resid values: [ HOH (127), MK1 (1) ]

       Protein sequence:
          PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYD
          QILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFPQITLWQRPLVTIKIGGQLKE
          ALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPTP
          VNIIGRNLLTQIGCTLNF

    + attr: atom, xyz, seqres, helix, sheet,
            calpha, remark, call

``` r
head(hiv$atom)
```

      type eleno elety  alt resid chain resno insert      x      y     z o     b
    1 ATOM     1     N <NA>   PRO     A     1   <NA> 29.361 39.686 5.862 1 38.10
    2 ATOM     2    CA <NA>   PRO     A     1   <NA> 30.307 38.663 5.319 1 40.62
    3 ATOM     3     C <NA>   PRO     A     1   <NA> 29.760 38.071 4.022 1 42.64
    4 ATOM     4     O <NA>   PRO     A     1   <NA> 28.600 38.302 3.676 1 43.40
    5 ATOM     5    CB <NA>   PRO     A     1   <NA> 30.508 37.541 6.342 1 37.87
    6 ATOM     6    CG <NA>   PRO     A     1   <NA> 29.296 37.591 7.162 1 38.40
      segid elesy charge
    1  <NA>     N   <NA>
    2  <NA>     C   <NA>
    3  <NA>     C   <NA>
    4  <NA>     O   <NA>
    5  <NA>     C   <NA>
    6  <NA>     C   <NA>

``` r
hiv$seq
```

        A     A     A     A     A     A     A     A     A     A     A     A     A 
    "PRO" "GLN" "ILE" "THR" "LEU" "TRP" "GLN" "ARG" "PRO" "LEU" "VAL" "THR" "ILE" 
        A     A     A     A     A     A     A     A     A     A     A     A     A 
    "LYS" "ILE" "GLY" "GLY" "GLN" "LEU" "LYS" "GLU" "ALA" "LEU" "LEU" "ASP" "THR" 
        A     A     A     A     A     A     A     A     A     A     A     A     A 
    "GLY" "ALA" "ASP" "ASP" "THR" "VAL" "LEU" "GLU" "GLU" "MET" "SER" "LEU" "PRO" 
        A     A     A     A     A     A     A     A     A     A     A     A     A 
    "GLY" "ARG" "TRP" "LYS" "PRO" "LYS" "MET" "ILE" "GLY" "GLY" "ILE" "GLY" "GLY" 
        A     A     A     A     A     A     A     A     A     A     A     A     A 
    "PHE" "ILE" "LYS" "VAL" "ARG" "GLN" "TYR" "ASP" "GLN" "ILE" "LEU" "ILE" "GLU" 
        A     A     A     A     A     A     A     A     A     A     A     A     A 
    "ILE" "CYS" "GLY" "HIS" "LYS" "ALA" "ILE" "GLY" "THR" "VAL" "LEU" "VAL" "GLY" 
        A     A     A     A     A     A     A     A     A     A     A     A     A 
    "PRO" "THR" "PRO" "VAL" "ASN" "ILE" "ILE" "GLY" "ARG" "ASN" "LEU" "LEU" "THR" 
        A     A     A     A     A     A     A     A     B     B     B     B     B 
    "GLN" "ILE" "GLY" "CYS" "THR" "LEU" "ASN" "PHE" "PRO" "GLN" "ILE" "THR" "LEU" 
        B     B     B     B     B     B     B     B     B     B     B     B     B 
    "TRP" "GLN" "ARG" "PRO" "LEU" "VAL" "THR" "ILE" "LYS" "ILE" "GLY" "GLY" "GLN" 
        B     B     B     B     B     B     B     B     B     B     B     B     B 
    "LEU" "LYS" "GLU" "ALA" "LEU" "LEU" "ASP" "THR" "GLY" "ALA" "ASP" "ASP" "THR" 
        B     B     B     B     B     B     B     B     B     B     B     B     B 
    "VAL" "LEU" "GLU" "GLU" "MET" "SER" "LEU" "PRO" "GLY" "ARG" "TRP" "LYS" "PRO" 
        B     B     B     B     B     B     B     B     B     B     B     B     B 
    "LYS" "MET" "ILE" "GLY" "GLY" "ILE" "GLY" "GLY" "PHE" "ILE" "LYS" "VAL" "ARG" 
        B     B     B     B     B     B     B     B     B     B     B     B     B 
    "GLN" "TYR" "ASP" "GLN" "ILE" "LEU" "ILE" "GLU" "ILE" "CYS" "GLY" "HIS" "LYS" 
        B     B     B     B     B     B     B     B     B     B     B     B     B 
    "ALA" "ILE" "GLY" "THR" "VAL" "LEU" "VAL" "GLY" "PRO" "THR" "PRO" "VAL" "ASN" 
        B     B     B     B     B     B     B     B     B     B     B     B     B 
    "ILE" "ILE" "GLY" "ARG" "ASN" "LEU" "LEU" "THR" "GLN" "ILE" "GLY" "CYS" "THR" 
        B     B     B 
    "LEU" "ASN" "PHE" 

> Q7: How many amino acid residues are there in this pdb object?

198 amino acids.

> Q8: Name one of the two non-protein residues?

HOH (127), MK1 (1)

> Q9: How many protein chains are in this structure?

2, chain A and B

``` r
library(bio3dview)

#view.pdb(hiv, backgroundColor="lightblue")
```

``` r
library(bio3dview)
#asp <- atom.select(hiv, resno=25)
#view.pdb(hiv,
      #   highlight = asp,
       #  highlight.style = "spacefill",
       #  backgroundColor="lightblue")
```

## Predict protein dynamics

Let’s predict the internal dynamics and flexibility of ADK:

``` r
adk <- read.pdb("6s36")
```

      Note: Accessing on-line PDB file
       PDB has ALT records, taking A only, rm.alt=TRUE

``` r
adk
```


     Call:  read.pdb(file = "6s36")

       Total Models#: 1
         Total Atoms#: 1898,  XYZs#: 5694  Chains#: 1  (values: A)

         Protein Atoms#: 1654  (residues/Calpha atoms#: 214)
         Nucleic acid Atoms#: 0  (residues/phosphate atoms#: 0)

         Non-protein/nucleic Atoms#: 244  (residues: 244)
         Non-protein/nucleic resid values: [ CL (3), HOH (238), MG (2), NA (1) ]

       Protein sequence:
          MRIILLGAPGAGKGTQAQFIMEKYGIPQISTGDMLRAAVKSGSELGKQAKDIMDAGKLVT
          DELVIALVKERIAQEDCRNGFLLDGFPRTIPQADAMKEAGINVDYVLEFDVPDELIVDKI
          VGRRVHAPSGRVYHVKFNPPKVEGKDDVTGEELTTRKDDQEETVRKRLVEYHQMTAPLIG
          YYSKEAEAGNTKYAKVDGTKPVAEVRADLEKILG

    + attr: atom, xyz, seqres, helix, sheet,
            calpha, remark, call

``` r
m <- nma(adk)
```

     Building Hessian...        Done in 0.02 seconds.
     Diagonalizing Hessian...   Done in 0.461 seconds.

``` r
plot(m)
```

![](Class09_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
mktrj(m, file="adk_dynamics.pdb")
```

``` r
#view.nma(m)
```
