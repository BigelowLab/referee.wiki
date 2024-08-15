In this step we filter to the idorg table (compact) using the user-provided curated species list which we make sentence case (optional) and deduplicate (optional). We try consecutive matching efforts to match organism names starting with exact matching using R's `match()`.  If that fails, we follow with approximate matching using R's `agrep()`. There maybe more powerful matching functionality available, but did not explore those options.

## Output 

We output two forms of the reduced-but-augmented idorg input.  Below is the compact form (IDs joined into a single string).  The long form simply splits the IDs and recodes with one ID per line, but we never used it.

The table includes...
  + *SpeciesBinomial* the only input in the user curated species list.
  + *group* related to the `shortname` database identifier
  + *exact* TRUE for `match()`, FALSE for `agrep()` and NA for unmatched
  + *org* the organism name in the the GenBank database (from `idorg` input)
  + *id* concatenated IDs for this organism (from `idorg` input)
```
   SpeciesBinomial        group        exact org                    id                                                  
   <chr>                  <chr>        <lgl> <chr>                  <chr>                                               
 1 Actias luna            invertebrate TRUE  Actias luna            KC170540 KC172105 KC172397 KC172398 KC172399 KC1772…
 2 Notodonta scitipennis  invertebrate TRUE  Notodonta scitipennis  KC189982 KC189983 KC196635 KF152637 KF153107 KF1535…
 3 Egira dolosa           invertebrate TRUE  Egira dolosa           KC193646 KC193647 KC193648 KC193649 KC193650 KC1936…
 4 Prionus laticollis     invertebrate TRUE  Prionus laticollis     KR204111 KR204209 KR204387 KR204556 KR209768 KX2931…
 5 Haploa clymene         invertebrate TRUE  Haploa clymene         KF158688 KF160062 KF160099 KF160159 KF160207 KF1602…
 6 Melanoplus bivittatus  invertebrate TRUE  Melanoplus bivittatus  LC214962 LC214963 LC214964 LC362308 LC362775 LC3848…
 7 Pasiphila rectangulata invertebrate TRUE  Pasiphila rectangulata JX836068 JX836189 KC205783 KC205784 KC209635 KC2096…
 8 Libellula pulchella    invertebrate TRUE  Libellula pulchella    JF681014 JF692810 KM224501 KT138840 LC153303 LC2003…
 9 Panthea acronyctoides  invertebrate TRUE  Panthea acronyctoides  KC175531 KC175532 KC175533 KC175534 KC175535 KC1755…
10 Argiope aurantia       invertebrate TRUE  Argiope aurantia       AB310501 AB310537 AB324119 AB324148 AB379149 AB3791…
```

## Configuration

The configuration provides no surprises: the input curated list and the input `idorg` files are explicitly identified.

```
version: idorg_reducer.000
verbose: true
input:
 species_list: /mnt/storage/data/edna/mednaTaxaRef/egrey/input/GNRMaineSpecies_May2024.csv
 name: species   # this provides the name of the column of interest - the binomial species name
 sentence_case: yes
 deduplicate: yes
 groupings: default  ## ignored for now
 idorg: 
   invertebrate: /mnt/storage/data/edna/mednaTaxaRef/egrey/data/idorg/idorg.000_invertebrate_compact.csv.gz
   plant: /mnt/storage/data/edna/mednaTaxaRef/egrey/data/idorg/idorg.000_plant_compact.csv.gz
   vertebrate: /mnt/storage/data/edna/mednaTaxaRef/egrey/data/idorg/idorg.000_vertebrate_compact.csv.gz
   mammalian: /mnt/storage/data/edna/mednaTaxaRef/egrey/data/idorg/idorg.000_mammalian_compact.csv.gz
   rodent: /mnt/storage/data/edna/mednaTaxaRef/egrey/data/idorg/idorg.000_rodent_compact.csv.gz
output:
  path: /mnt/storage/data/edna/mednaTaxaRef/egrey/data/idorg
```

## Invocation

```
$ Rscript /path/to/idorg_reducer.R /path/to/configuration.yaml
```

If you are using a PBS-style scheduler then you might want to adapt the `idorg_reducer.sh` script to suit you own needs.