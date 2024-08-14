The [restez](https://docs.ropensci.org/restez/) package provides backbone functionality for this workflow.  It provides tools for downloading segments of the GenBank database, building a local [duckdb](https://duckdb.org/) database for each segment, and query tools for searching and selecting elements from each of the local databases. The R users doesn't need to know any of the underlying details as the package exposes a number of simple wrapper functions.  These functions, in turn, are folded into a series of scripts that we have developed to facilitate the species-list to reference sequence database workflow.

## Fetching and Building

The `restez_fetch_and_build_db.R` script is used to both fetch and the build one or more databases.  This can be a very long process (depending upon your system if may take days.)  

It's invocation is simple...

```
$ Rscript /path/to/restez_fetch_and_build_db.R /path/to/configuration.yaml
```

Note that the script can be run using a PBS-style scheduler, see the companion shell script `restez_fetch_and_build_db.sh` for an example.

Below is an example of a configuration (YAML format required) that is used to download and build 5 databases for which we have provided short names (programmatic friendly). `restez` identifies databases by order number, not by name.  To get the current listing of available databases use the `restez::download_db()` function with preselecting an order number. The function will print a full listing, and then provide you with a way to cancel. 
```
version: restez_fetch_and_build.000
restez:
  root_path: /mnt/storage/data/edna/refdb/restez
  overwrite: yes
  max_tries: 3
  max_length: 10^15
  # the following are subject to change by restez, be sure to check using `restez::db_download()`
  # these are configured as `shortname: database_id`
  dbs:
   invertebrate: "1"
   plant: "2"
   vertebrate: "6"
   mammalian: "7"
   rodent: "8"
```

A log file will be output at `{cfg$root_path}/{cfg$version}-log.txt`, but it only updates occasionally.

Each database is stored in `{cfg$root_path}/{cfg$dbs[1,2,...,n]}` but you don't need to look in there.  We just let the `restez` package manage the contents.

## Just Building or Rebuilding

We also provide a script to allow you to simply rebuild the database segment previously downloaded.  `restez::db_create`, which builds the database from the downloaded segment, provides a small set of arguments to control the build.  This script allows one to try building databases with varying configurations.  It's invocation is similar to that for `restez_fetch_and_build_db.R` 

```
$ Rscript /path/to/restez_build_db.R /path/to/configuration.yaml
```

And its configuration is identical to that above.

```
version: restez_build.000
restez:
  root_path: /mnt/storage/data/edna/refdb/restez
  overwrite: yes
  max_tries: 3
  max_length: 2000
  # the following are subject to change by restez
  dbs:
   invertebrate: "1"
   plant: "2"
   vertebrate: "6"
   mammalian: "7"
   rodent: "8"
```

We provide an example companion shell script `restez_build_db.sh` if you are operating on a system that provides scheduling services.
