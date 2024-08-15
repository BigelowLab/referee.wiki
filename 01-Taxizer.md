This very small workflow intakes a list of binomial species names and outputs a "taxized" list that includes an NCBI identifier as well as the known taxonomy. We make extensive use of the [taxizdb](https://ropensci.github.io/taxizedb/) R package.

## Input

The input must consist of a data frame with a user-specified column name that contains the binomial species name.  Here is an example where the user specifies in the configuration that the column of interest is `SpeciesBinomial`.

```
,SpeciesBinomial,SourceList
1,Seiurus aurocapilla,(29, 27)
2,Molothrus ater,(29, 5, 27)
3,Zenaida macroura,(29, 5, 27)
4,Myiarchus crinitus,(29, 5, 27)
5,Calidris bairdii,(29, 27)
6,Mimus polyglottos,(29, 27)
7,Charadrius vociferus,(29, 5, 27)
8,Passer domesticus,(29, 5, 27)
9,Tachycineta bicolor,(29, 5, 27)
```

## Output

Two compressed text CSV files may be output: `<version>-taxa.csv.gz` and `<version>-taxa-lost.csv.gz`. `<version>` is drawn for the version info in the configuration (see below).  The latter file lists the input values that found no match in the database; of course, it is not written if no records are lost.  The former file is the part used in downstream steps. Below is a glimpse of its output...

```
Rows: 18,039
Columns: 17
$ tax_query       <chr> "Acanthis hornemanni", "Accipiter striatus", "Agelaius…
$ superkingdom    <chr> "Eukaryota", "Eukaryota", "Eukaryota", "Eukaryota", "E…
$ superkingdom_id <chr> "2759", "2759", "2759", "2759", "2759", "2759", "2759"…
$ kingdom         <chr> "Metazoa", "Metazoa", "Metazoa", "Metazoa", "Metazoa",…
$ kingdom_id      <chr> "33208", "33208", "33208", "33208", "33208", "33208", …
$ phylum          <chr> "Chordata", "Chordata", "Chordata", "Chordata", "Chord…
$ phylum_id       <chr> "7711", "7711", "7711", "7711", "7711", "7711", "7711"…
$ class           <chr> "Aves", "Aves", "Aves", "Aves", "Aves", "Aves", "Aves"…
$ class_id        <chr> "8782", "8782", "8782", "8782", "8782", "8782", "8782"…
$ order           <chr> "Passeriformes", "Accipitriformes", "Passeriformes", "…
$ order_id        <chr> "9126", "2558200", "9126", "8826", "9126", "8826", "88…
$ family          <chr> "Fringillidae", "Accipitridae", "Icteridae", "Anatidae…
$ family_id       <chr> "9133", "56259", "164646", "8830", "1729112", "8830", …
$ genus           <chr> "Acanthis", "Accipiter", "Agelaius", "Aix", "Ammodramu…
$ genus_id        <chr> "37604", "8956", "9190", "8831", "69261", "8835", "883…
$ species         <chr> "Acanthis hornemanni", "Accipiter striatus", "Agelaius…
$ species_id      <chr> "90719", "56330", "39638", "8833", "135422", "28680", …
``` 

## Configuration

The configuration file is a text based YAML formatted file as shown in the example below. Most of the items are self-explanatory, but a number deserve special mention.

+ **subsample** for development purposes, if might be useful to run just a sample of say 1000 of the input records.  Set `subsample` to the desired subsample size.  Otherwise, set it to `~` to indicate you want to run the script on the entire input. 

+ **sentence_case** and **deduplicate** set these to modify the input to "Sentence case" and to remove duplicates (which are not counted in the lost taxa output file).  (Note that TRUE = True = true = yes and FALSE = False = false = no.)

+ **chunk** to optimize the requests, we divide the task into chunks of records of this size.  We found 100 per file was sufficiently quick without bogging down.

+ **sleep** typical of remote requests, rapidly firing requests will annoy the server.  Adding a momentary pause is a good way to not be annoying, so a 2-second sleep is what we suggest.  

+ **taxa** here you are specifying the taxonomic details you want to retrieve.

```
version: taxizer.002
verbose: true
input:
  filename: /mnt/storage/data/edna/mednaTaxaRef/egrey/input/GNRMaineSpecies_May2024.csv
  name: species
  sentence_case: yes
  deduplicate: yes
  subsample: ~   # for development or ~ to use full list
tax_db:
  db: ncbi
  overwrite: false
  chunk: 100
  sleep: 2
  taxa:
  - superkingdom
  - kingdom
  - phylum
  - class
  - order
  - family
  - genus
  - species
output:
  path: /mnt/storage/data/edna/mednaTaxaRef/egrey/data/taxa
```

## Invocation

```
$ Rscript /path/to/taxizer.R /path/to/configuration.yaml
```

If you have access to a PBS_style scheduler, you can use the `taxizer.sh` script as an example to run in that environment.