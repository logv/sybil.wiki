Sybil is a free, simple and fast append only column store DB written in Go with an emphasis on roll-up analytics. The motivation behind sybil is the desire for a fast query engine that runs full table scans and aggregations as fast as possible (using parallelized threads) on any mixed dataset. 

## Guide

* [[Installation | wiki/Guide/Install]]
* [[Importing Data | wiki/Guide/Usage]]
* [[Querying | wiki/Guide/Queries]]
* [[Novelties & Bad Decisions | wiki/Guide/Quirks]]
* [[Advanced Queries | wiki/Guide-Advanced]] (experimental)

## Implementation

* [[Ingestion | wiki/Impl/Ingestion]]
* [[Digestion | wiki/Impl/Digestion]]
* [[Histograms | wiki/Impl/Histograms]]
* [[Aggregation Engine | wiki/Impl/Queries]]
* [[Sessionization Engine | wiki/Impl/Sessions]]
* [[Performance|wiki/Impl/Performance]]


