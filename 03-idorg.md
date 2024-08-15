Here we start with the compile databases, and build a simple tally of **id**entifiers and **org**anism names in one or more databases. (Did you catch the origin of the name "idorg"?) The overarching point is that while we have the complete database in hand, we also have a curated list of species for a particular species (Maine eDNA study are in this development case.)  Eventually, we will want to winnow the complete database to those matching the curated list.  First we need a simple tally of what is in the database.  You may be asking why we don't just query the complete database for the organisms listed in the curated list?  The answer lies in a combined need to explore the contents of the complete database with the need to be agile in our selection of species to include in the reference database.  

## Output

We output the tally of ids and orgs in two forms  - a raw form and a compact form (where multiple ids are joined into a single string.)  Below is the long (raw) form.  You can see that some organism names are associated with multiple IDs.

```
   id       org                        
   <chr>    <chr>                      
 1 MT172431 Physarum plicatum          
 2 KT703092 Timema poppensis           
 3 MN134725 Timema poppensis           
 4 EU753220 Timema poppensis           
 5 KR257426 Timema poppensis           
 6 OD548947 Timema poppensis           
 7 KR877058 Timema poppensis           
 8 OE113011 Timema poppensis           
 9 AB763510 Timema poppensis           
10 LK622461 Spirometra erinaceieuropaei
```
The compact form collapses the data frame to more densely store the IDs.

```
   org                 id 
   <chr>               <chr>  
1 "Physarum plicatum"  "MT172431"
2 "Timema poppensis"   "KT703092 MN134725 ... AB763510"
```

Both are readable with any CSV reader.

## Configuration

The configuration below introduces two new programmatic tricks.  The first is the ability to randomly subsample the complete database. This is strictly for testing things out without having to wait long times. For general use, setting the subsample value to `~` tells the script to use the query the entire database.  The second is now we can abandon the database order number in favor of the short names we assigned when downloaded and built the databases. 

```
version: idorg.000
verbose: true
input:
  subsample: ~   # for development or ~ to use full list
output:
  path: /mnt/storage/data/edna/mednaTaxaRef/egrey/data/idorg
restez:
  dbpath: /mnt/storage/data/edna/refdb/restez
  dbs:
     - invertebrate
     - plant
     - vertebrate
     - mammalian
     - rodent
```

## Invocation

Invocation of the script is easy.

```
$ Rscript /path/to/idorg.R /path/to/configuration.yaml
```

We can also leverage a PBS-style scheduler if available.  In this case we have built in the ability to trigger concurrent processing sessions to save time. We can do this by adding a second argument, `shortname`, to the calling sequence. In our prototype session `shortname` could be one of "invertebrate", "plant", "vertebrate", "mammalian" or "rodent".  Like this...

```
$ Rscript /path/to/idorg.R /path/to/configuration.yaml rodent
```

In lieu of doing this, you can simply make one configuration file for each database.  Pick you laziness joy.
