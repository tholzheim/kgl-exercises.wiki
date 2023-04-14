# Introduction
## CEUR-WS
* [CEUR-WS homepage](http://ceur-ws.org/)
* [CEUR-WS Wikidata Entry](https://www.wikidata.org/wiki/Q27230297)
* [CEUR-WS Volume browser](http://ceur-ws-browser.bitplan.com)
* [CEUR-WS Wikidata Queries](https://cr.bitplan.com/index.php/List_of_Queries)
* [CEUR-WS Single Point of Truth Server](http://ceurspt.wikidata.dbis.rwth-aachen.de/index.html)
* [CEUR-WS Single Point of Truth Server github project](https://github.com/ceurws/ceur-spt)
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
## Task Event Series Completion
* Starting Point: CEUR-WS Volume e.g. [Volume 2065](http://ceur-ws.org/Vol-2065/) (for all 3000+ Volumes)
* Check whether volume is a colocated workshop event or a standalone conference event
* Try to find series via information from: dblp, wikidata, wikicfp using the dblp/wikidata SPARQL endpoints and or the Conference Corpus wikicfp event table eg. in Wikidata KG navigate from Proceedings e.g. [Proceedings of Workshops and Tutorials of the 9th International Conference on Knowledge Capture ](http://www.wikidata.org/entity/Q113543753) to Workshop [Workshops and Tutorials of the 9th International Conference on Knowledge Capture ](https://www.wikidata.org/wiki/Q113618667)
*  Find Conference + Series
   * e.g. via [DBLP  K-CAP 2017](https://dblp.org/db/conf/kcap/kcap2017w.html) → [DBLP K-CAP Series](https://dblp.org/db/conf/kcap/index.html)
   * e.g. [Conference Corpus RESTFul Query for K-CAP](https://conferencecorpus.bitplan.com/eventseries/K-CAP)
   * e.g. [K-CAP Conference Wikidata(Scholia) Entry](https://scholia.toolforge.org/event-series/Q64852380)
*  Find (past) Announcements
   * e.g. via [K-CAP 2021 Wikidata entry](https://www.wikidata.org/wiki/Q109467200) → [K-CAP 2021 Website](https://www.k-cap.org/2021/)
   * previous [K-CAP 2019 Wikidata entry](https://www.wikidata.org/wiki/Q109471275) → [K-CAP 2019 Website](https://www.k-cap.org/2019/)
   * previous [K-CAP 2017 Wikidata entry](https://scholia.toolforge.org/event/Q109471273) → [K-CAP 2017 Website](https://k-cap2017.org/)
*  Apply Event Series Completion as per past KG Lab results
   * e.g. create Wikidata statement for Event linked to series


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
