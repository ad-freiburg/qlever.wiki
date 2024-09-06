SPARQL 1.1 Update was always on QLever's agenda. 

A first proof of concept for SPARQL 1.1 Update was implemented in **March 2023**, see https://github.com/ad-freiburg/qlever/pull/916. It supported updates via a special syntax. The goal of that first version was to evaluate the efficiency of various design choices. In the following months, many preparatory changes deep down in QLever's index data structures and index processing routines were made.

A first functional version for SPARQL 1.1 Update (with standard-conform syntax) has been available since **May 2024**, see https://github.com/ad-freiburg/qlever/pull/1351. It supports the four principle ways to add or delete triples: `INSERT DATA`, `DELETE DATA`, `INSERT ... WHERE`, and `DELETE ... WHERE`.

What we are currently working on (as of 06.09.2024):

1. So far, the implementation of SPARQL 1.1 Update is still in a separate branch and under review (see above). We are in the process of integrating this code into QLever's main (master) branch.

2. So far, SPARQL 1.1 Update works for all triples in the default graph. We are working on extending this to arbitrary named graphs. Note that for Wikidata, all triples are in the default graph.

3. The SPARQL 1.1 Update operations are already reasonably efficient, but not yet as efficient as they could be. Our goal is to be able to support thousands (possibly millions) of updates per second, with a negligible effect on query processing times. For example, [Wikidata receives around 20 million edits per month](https://stats.wikimedia.org/#/wikidata.org/contributing/edits/normal|bar|2-year|~total|monthly).

4. We would love to test our current code on Wikidata and provide a SPARQL endpoint that is in sync with https://query.wikidata.org . However, Wikidata currently provides only weekly dumps of their data and no publicly available update streams. We are currently working on obtaining the updates indirectly via other means.

