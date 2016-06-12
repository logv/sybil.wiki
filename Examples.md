
example queries that sybil can run
==================================

page visits & page load times
------------------------------

Let's say we had a dataset that represents client page loads and has the
fields: session\_id, page, browser, country and load time. with sybil, you could
run all the following queries:

* make a time series of the avg (or median) page load time (grouped by browser or country)
* show a table of visitor counts by browser and country
* show the distribution (and percentiles) of page load times grouped by country
* show how many unique visitors are visiting my site per hour, day, week, etc


other possibilities
====================

Sybil is not limited to only page load datasets - it's useful for modeling and
understanding any scenario that involves multi-dimensional data , for example:
advertising impressions and funnels, content popularity, ops monitoring, site
performance, bug tracking, and more . As long as your data can be modeled as
events in time, it's possible to store and analyze through sybil
