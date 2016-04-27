### Installation

    # check go path
    echo $GOPATH

    # if not set, you can set it with 'export'
    # (also put the below in your .bashrc to set it when you log in again)
    export GOPATH=~/go; 

    # mkdir the GOPATH if it doesn't exist
    mkdir $GOPATH
    
    # install sybil
    go get github.com/logV/sybil

### Data Format

  Sybil uses ordinary JSON notation to ingest records. An example sample looks like: 

    {
      // time is in seconds since the epoch and is the only required field
      time: 1461765374, 
      // sybil supports ints (up to int64)
      age: 28,
      // sybil supports string columns
      country: "USA",
      state: "NY",
      favorite_food: "ice cream",
      gym_membership: "no"
      // and sybil supports sets
      favorite_bands: [ "the doors", "talking heads" ]
    }


Sybil doesn't require that table schemas be defined beforehand, but it does prefer that if a column is defined, the type below does not get changed. It's very important to notice that `"0"` and `0` are not the same in JSON! One is a string, one is an integer. 

### Importing Data

the sybil binary is split into multiple subcommands. To import data, use the 'import' command and supply JSON samples on stdin, one per line this will create a new dir, 'db/my_first_table'

    sybil import -table my_first_table < json_samples.json

import from a mongo DB

    mongoexport -collection my_collection | sybil ingest -table my_table

import from a CSV file. requires that the first line be comma separated headers

    sybil ingest -csv -table my_csv_table < some_csv.csv

examine the db file structure

    ls -R db/
    # look at disk space usage
    du -ch db/
    
### Queries
### Advanced Queries (experimental)
### Novelties and Quirks
