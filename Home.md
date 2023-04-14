# Introduction Knowledge Graph Lab SS 2023
## CEUR-WS
* [CEUR-WS homepage](http://ceur-ws.org/)
* [CEUR-WS Wikidata Entry](https://www.wikidata.org/wiki/Q27230297)
* [CEUR-WS Volume browser](http://ceur-ws-browser.bitplan.com)
* [CEUR-WS Wikidata Queries](https://cr.bitplan.com/index.php/List_of_Queries)
* [CEUR-WS Single Point of Truth Server](http://ceurspt.wikidata.dbis.rwth-aachen.de/index.html)
* [CEUR-WS Single Point of Truth Server github project](https://github.com/ceurws/ceur-spt)
* [CEUR-WS Semantic Mediawiki prototype](https://ceur-ws.bitplan.com/index.php/List_of_Volumes)
* [CEUR-WS Entry in ConfIDent RQ wiki](https://rq.bitplan.com/index.php?title=CEUR-WS)


## ConfIDent Project
* [ConfIDent Requirements and Use Cases Wiki](https://rq.bitplan.com/index.php/Goals)
* [ConfIDent goals](https://rq.bitplan.com/index.php/Goals)
* [ConfIDent Technical Blueprint](https://rq.bitplan.com/index.php/ConfIDent_Technical_Blueprint)
* [ConfIDent server at RWTH Aachen i5](https://confident.dbis.rwth-aachen.de/)
* [ConfIDent Semantic MediaWiki at TIB](https://www.confident-conference.org/index.php/Main_Page)
* [OpenResearch](https://www.openresearch.org/wiki/Main_Page)

## Conference Corpus
* [Conference Corpus documentation](https://wiki.bitplan.com/index.php/ConferenceCorpus)
* [Conference Corpus online](http://cc.bitplan.com)

# Tasks
## Task Colocation
Academic workshops are often colocated with a conference but this information is not systematically and semantically available. 
For trend detection, recommendation and exploring conferences and their workshops it is necessary that this relation is semantified and queryable. 
Thus, knowing (and querying) all workshops of a conference is important but currently only available for a handful of workshop and conference pairs (see [WDQS Query](https://w.wiki/6aeN)).

* Input: Workshop proceedings title (with [colocated with (P11633)](https://www.wikidata.org/wiki/Property:P11633)  information)
  * e.g. "Proceedings of the 3rd Wikidata Workshop 2022 **co-located with** the 21st International Semantic Web Conference (ISWC2022)" 
  * find workshop
  * find conference
  
* Starting Point: CEUR-WS Volume e.g. [Volume 2065](https://ceur-ws.org/Vol-3262/) [Volume 3262 in Volume Browser](http://cvb.bitplan.com/volume/3262) (for all 3000+ Volumes)
* Check whether volume is a workshop event and  if it is colocated with a conference
* Find Workshop + Conference
   * all workshops for ceur-ws should exist in wikidata conferenecs might be missing
   * e.g. via ceurspt api http://ceurspt.wikidata.dbis.rwth-aachen.de/Vol-3262.html
   * e.g. via wikidata [The Third Wikidata Workshop (Q112055391)](https://www.wikidata.org/wiki/Q112055391) -- [colocated with (P11633)](https://www.wikidata.org/wiki/Property:P11633) --> [The 21th International Semantic Web Conference (Q109296593)](https://www.wikidata.org/wiki/Q109296593)
*  Add relation (create conference entry if not present)
   * e.g. create conference entry if missing
   * e.g. create Wikidata statement for workshop linked to conference
## Task Event Series Completion
* Starting Point: CEUR-WS Volume e.g. 
  * [Volume 2065](http://ceur-ws.org/Vol-2065/) 
  * [Volume 2065 in Volume Browser](http://cvb.bitplan.com/volume/2065) 
  * [Volume 2065 in Single Point of Truth Server](http://ceurspt.wikidata.dbis.rwth-aachen.de/Vol-2065.html)
  (for all 3000+ Volumes)
* Check whether volume is a workshop event (maybe colocated) or a standalone conference event
* Try to find series via information from: dblp, wikidata, wikicfp using the dblp/wikidata SPARQL endpoints and or the Conference Corpus wikicfp event table eg. in Wikidata KG navigate from Proceedings e.g. [Proceedings of Workshops and Tutorials of the 9th International Conference on Knowledge Capture ](http://www.wikidata.org/entity/Q113543753) to Workshop [Workshops and Tutorials of the 9th International Conference on Knowledge Capture ](https://www.wikidata.org/wiki/Q113618667)
*  Find Conference + Series
   * e.g. via [DBLP  K-CAP 2017](https://dblp.org/db/conf/kcap/kcap2017w.html) → [DBLP K-CAP Series](https://dblp.org/db/conf/kcap/index.html)
   * e.g. [Conference Corpus RESTFul Query for K-CAP](https://conferencecorpus.bitplan.com/eventseries/K-CAP)
   * e.g. [K-CAP Conference Wikidata(Scholia) Entry](https://scholia.toolforge.org/event-series/Q64852380)
*  Apply Event Series Completion as per past KG Lab results
   * e.g. create Wikidata statement for Event linked to series using [Property P179 part of the series](https://www.wikidata.org/wiki/Property:P179)


## Research Questions
* How often can the algorithm be successfully applied?
* Which obstacles have to be overcome to increase the success rate?
* How can the success rate be improved by overcoming obstacles?

# Technology Stack
* Open Source projects with proper documentation, testing and CI
* Python

* SPARQL backend, justpy/nicegui/fastapi frontend
* Caching with JSON, RDF Dumps, Sqlite or similar
* existing libraries available e.g. for crawling (see e.g. Wiki-CFP crawler for ConferenceCorpus)

# Workshop and Conference Relation Example
![workshop_and_conference_relation](https://user-images.githubusercontent.com/45004115/232038167-e61dd901-9b2a-484e-aada-f06dd1f3fe83.png)
> :information_source: workshops of a series are not necessarily colocated with the same conference series, the conference might change/alternate. 
>
>Research Questions: 
>* Does a workshop changes its conference? (how often is it the case)
>* Is it related to the quality of the workshop?

# Previous KGL Project Solutions
* [Event Series Completion 2021](https://github.com/Paul-469/SPP-Knowledge-Graphs)
* [Event Prediction 2022](https://github.com/thislarz/KLab-22-23-ConfIdent)
* [Event Prediction 2022](https://github.com/jamchu1/KGLab_WS2022)