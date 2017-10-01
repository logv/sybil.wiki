### Implementation Notes

[See the implementation notes page](http://logv.org/sybil-implementation.html)

### Performance

[[See the performance page|Performance]]

### Sessionization Engine

Some experimental queries that sybil supports are based around creating sessions of events per user and analyzing the sessions. Some example queries that are current in development are: 

* pathing & funneling: finding all paths that occur during sessions. this will provide an accurate user by user assessment of how people traverse through a sequence of events
* retention time : how often individuals visit during a calendar period on a daily basis 
* frequency / density of sessions & average session duration:  how much activity happens inside each session
* session samples: full session samples with all events for a session

