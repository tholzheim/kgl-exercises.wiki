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
* in Wikidata KG navigate from Proceedings e.g. [Proceedings of Workshops and Tutorials of the 9th International Conference on Knowledge Capture ](http://www.wikidata.org/entity/Q113543753) to Workshop [Workshops and Tutorials of the 9th International Conference on Knowledge Capture ](https://www.wikidata.org/wiki/Q113618667)
*  Find Conference + Series
   * e.g. via [DBLP  K-CAP 2017](https://dblp.org/db/conf/kcap/kcap2017w.html) → [DBLP K-CAP Series](https://dblp.org/db/conf/kcap/index.html)
   * e.g. [Conference Corpus RESTFul Query for K-CAP](https://conferencecorpus.bitplan.com/eventseries/K-CAP)
   * e.g. [K-CAP Conference Wikidata(Scholia) Entry](https://scholia.toolforge.org/event-series/Q64852380)
*  Find (past) Announcements
   * e.g. via [K-CAP 2021 Wikidata entry](https://www.wikidata.org/wiki/Q109467200) → [K-CAP 2021 Website](https://www.k-cap.org/2021/)
   * previous [K-CAP 2019 Wikidata entry](https://www.wikidata.org/wiki/Q109471275) → [K-CAP 2019 Website](https://www.k-cap.org/2019/)
   * previous [K-CAP 2017 Wikidata entry](https://scholia.toolforge.org/event/Q109471273) → [K-CAP 2017 Website](https://k-cap2017.org/)
*  Guess Future Announcement - Find Trigger
   * e.g. [https://k-cap2023.org/](https://k-cap2023.org/) versus [https://www.k-cap.org/2023](https://www.k-cap.org/2023)
   * e.g. [Internet Search for K-CAP 2023](https://www.google.com/search?client=firefox-b-d&q=K-CAP+2023) → [Twitter message on K-CAP 2023](https://twitter.com/josemanuelgp/status/1530136348576841728) → [Anna Lisa Gentile on Twitter](https://twitter.com/AnLiGentile) → [Anna Lisa Gentile on Scholia](https://scholia.toolforge.org/author/Q54832532)
*  Apply Event Series Completion as per past KG Lab results
   * e.g. create Wikidata/ConfIDent/OpenResearch Entry for Event (K-CAP 2023 in our example)


# Research Questions
* How often can the algorithm be successfully applied?
* Which obstacles have to be overcome to increase the success rate?
* How can the success rate be improved by overcoming obstacles?

# Technology Stack
* Python
* SPARQL backend, justpy frontend
* existing libraries available e.g. for crawling (see e.g. Wiki-CFP crawler for ConferenceCorpus)
* correctness check by statistical analysis - likelihood for correctness depending on length of series so far