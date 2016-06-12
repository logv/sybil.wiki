## Storage

Sybil stores all data using the `encoding/gob` module for better (improved disk usage) or worse (slightly degraded performance due to reflection). Every table is just a directory on disk with an info.db file, an ingest log and sub-directories of records. Each sub-directory is known as a **block** and holds 65K records. Each field in a block is stored as a separate file on disk. To access any particular field in a block, the whole file for that field is read off disk and unpacked into row form. 

Because of sybil's design, there is no process for updating records, only appending new records. 

### Ingestion


When ingesting data from stdin, sybil stores the new records in row form inside the ingestion log (technically a directory) until a manual digestion is initiated. Whenever `sybil ingest` is run, a new row store file will be created (regardless of how many records are being written). 

In Row and Column form, string values are stored as int32 values and a separate StringTable is kept alongside each file.


### Digestion

When `sybil digest` is invoked, all the row store records that have been previously created for a table are loaded off disk and packed into Column form. In column form, records are stored in large blocks of column values. Depending on the column type and the cardinality of the column, the column can be stored as a bucketed value set (for low cardinality values) or as an array of values (for high cardinality columns: e.g. time column). When stored in bucket form, the record IDs are delta encoded. When stored in array form, the values themselves are delta encoded.

As an example, the table 'foo' might have the layout:

    db/
      foo/
        info.db
        block0000001/
          str_col_1.db
          int_col_2.db
          int_col_3.db
          set_col_4.db
          info.db
        block0000002/ 
        block0000003/
 



## Aggregation Engine

Using Go's lightweight threads and a map-reduce style execution, sybil loads blocks off disk and aggregates them in parallel, while keeping memory under control. Typical query execution looks like:

    for block in blocks:
      * load block info.db off disk
      * test the block extrema (from info.db) against filters to see block can be skipped
      * allocate records and load pertinent columns off disk using the LoadSpec
      * assemble columns into record form inside the block
      * filter the records in the block
      * group and aggregate the records into per block results
      * remove the block from the table's allocated block list (allowing the block to be collected at the next GC)

    combine and rollup block results into master result
    print results

### Histograms

Part of sybil's core is about using Histograms instead of Avgs or other lossy rollups. Using approximate histograms, sybil can calculate averages, percentiles and standard deviations for any rollup. By default, sybil tries to make 1,000 bucket histograms using the min and max values seen for each field, but the hist bucket can be overridden via command line args to sybil. 

### Performance

[[See the performance page|Performance]]

### Sessionization Engine

Some experimental queries that sybil supports are based around creating sessions of events per user and analyzing the sessions. Some example queries that are current in development are: 

* pathing & funneling: finding all paths that occur during sessions. this will provide an accurate user by user assessment of how people traverse through a sequence of events
* retention time : how often individuals visit during a calendar period on a daily basis 
* frequency / density of sessions & average session duration:  how much activity happens inside each session
* session samples: full session samples with all events for a session

