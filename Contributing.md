Interested in learning [[how sybil works|Implementation]] or making sybil better?

## Ways to contribute

You can contribute by [reporting bugs and opening issues](https://github.com/logv/sybil/issues), adding new features (or feature requests), reporting [[performance numbers|Performance]] or even adding your [[use cases and example datasets|Examples]]

### Feature Ideas

* add snappy (or other in memory) string compression for string columns
* turn ingestion log into b-tree based append log that's robust & faster
* stand-alone ARIMA / Bayesian time series alerting server
* improve storage for high cardinality strings on disk
* add terminal printable time series info for time rollups
* better histogram approximation methods, like WARP (a fast KDE method) or [trapezoidal estimation](https://metamarkets.com/2013/histograms/)
* add process memory limits and fine grained memory controls
* add datetime column type (that can be read in as either integers or string based) and datetime ops like HOUR, DAY, MONTH that are fast to calculate
* add re-usable memory slabs for loading blocks off disk, so when one block is no longer in use it can be used again without a re-alloc