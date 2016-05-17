Interested in learning [[how sybil works|Implementation]] or making sybil better?

## Ways to contribute

You can contribute by [reporting bugs and opening issues](https://github.com/logv/sybil/issues), adding new features (or feature requests), reporting [[performance numbers|Performance]] or even adding your [[use cases and example datasets|Examples]]

### Potential Feature Ideas

* add snappy (or other in memory) string compression
* turn ingestion log into b-tree based append log that's robust & faster
* stand-alone ARIMA / Bayesian time series alerting server
* compression for high cardinality strings on disk
* add terminal printable time series info for time rollups
* better histogram approximation methods, like WARP or [trapezoidal estimation](https://metamarkets.com/2013/histograms/)
* add datetime column type (that can be read in as either integers or string based) and datetime ops like HOUR, DAY, MONTH