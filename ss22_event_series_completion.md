# Event Series Completion

## Motivation
* How to find a Scientific Conference?
* Information about conferences distributed
  * Data found on
    * Call for paper sites
    * Libraries (Proceedings of the event)
    * Conference homepage
  * Aggregation needed to determine the quality
## Task

Given a reference of a single scientific event such as _XIX International Mineral Processing Congress : San Francisco, 1995_ find the metadata for the complete event series and as many events of the series based on digital traces in the internet.

See e.g. https://www.tib.eu/en/search/id/TIBKAT%3A193749696/Proceedings-of-the-XIX-International-Mineral-Processing/ as a potential starting point

### Context of the Task

This task is the context of the [ConfIDent](https://github.com/SmartDataAnalytics/OpenResearch) project. See https://github.com/SmartDataAnalytics/OpenResearch/issues/184 for an acceptance criterion for this task.

### Examples
* [VPPC](https://github.com/SmartDataAnalytics/OpenResearch/discussions/190)


Please use [Proceedings Title Parser-Service](http://ptp.bitplan.com/parse?titles=Proceedings+of+the+5th+International+Workshop+on+Semantic+Sensor+Networks+%28SSN+2012%29%2CBoston%2C+Massachusetts%2C+USA%2C+November+%0D%0A&examples=example1&format=html&metadebug=on) for the first step. Even if it does not cover the concrete example above (yet).

## Approach
> ![](figures/event_series_completion_approach.png)
