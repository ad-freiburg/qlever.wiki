QLever aims to support the full SPARQL 1.1 standard and is not far away from it anymore. It makes sense to distinguish three groups of features:

1. SPARQL 1.1 features that are not yet implemented, but have an easy workaround
2. SPARQL 1.1 features that could be added in a day's work
3. SPARQL 1.1 features that require more work (days to weeks)

At the end of this section, we also list features that used to be in one of these groups, but have been implemented in the meantime_

# SPARQL 1.1 features that are not yet implemented, but have an easy workaround

**Feature:** QLever does not yet support `FILTER NOT EXISTS`.  
**Workaround:** For most queries, this is exactly equivalent to `MINUS`. The subtle differences are explained [in the SPARQL 1.1 standard](https://www.w3.org/TR/sparql11-query/#neg-notexists-minus).

**Feature:** QLever does not yet support the `IN` or `NOT IN` keyword inside a `FILTER`.  
**Workaround:** You can replace it with an equivalent `VALUES` clause. For example, instead of `FILTER (?country_label IN ("Germany"@en, "France"@en, "Norway"@en))`, write `VALUES ?country_label { "Germany"@en "France"@en "Norway"@en }`. Here is an [example query](https://qlever.cs.uni-freiburg.de/wikidata/2BlKlk).

**Feature:** QLever does not yet support the `BOUND` function.  
**Workaround:** You can easily simulate the condition `BOUND(?x)` by writing `?x <= "<Z"`. This works because, internally in QLever, the undefined value is larger than any "real" value and IRIs usually start with `<http...`, which is lexicographically smaller than `"<Z"`.

# 2. SPARQL 1.1 features that could be added in a day's work

**Feature:** QLever does not yet support most built-in functions as defined in [Section 9.8 of the SPARQL standard, grammar rule [121]](https://www.w3.org/TR/sparql11-query/#sparqlGrammar).   
**Solution:**: The built-in functions `STR`, `STRLEN`, `DAY`, `MONTH`, `YEAR`, and `RAND` are already implemented, see [PR #793](https://github.com/ad-freiburg/qlever/pull/793). Using these as template, it is now easy to implement more functions.

# 3. SPARQL 1.1 features that require more work (days to weeks)

**Feature:** QLever currently does not support `SPARQL 1.1 Update` operations.  
**Solution:** In principle, `UPDATE` operations can be simulated using the (by now implemented) `SERVICE` clause by having two additional indexes (one with the added triples and one with the subtracted triples) and for each triple pattern in the query, query the original index as well as each of these indexes via a `SERVICE` clause. When the additional indexes are small (millions of triples), they can be periodically rebuilt every few seconds. Moreover, this solution allows a choice between just asking the original index (maximum efficiency, rebuilt daily, so slightly out of date) or the original index plus the added indexes (up to date results, but slightly slower).

[Another idea for implementing `SPARQL 1.1 Update` is described on this page](https://github.com/ad-freiburg/qlever/wiki/QLever-support-for-SPARQL-1.1-Update).

# Features that used to be missing, but were added in the meantime

SOLVED by [PR #793](https://github.com/ad-freiburg/qlever/pull/793): Support the `SERVICE` clause. This required a variety of deeper changes, namely code for communicating with a remote server via `HTTP` or `HTTPS` (#823 and #900), as well as code for dealing with entities that are not contained in the vocabulary of the original index (#820, #822, #838, and #880). See the commit message of PR #793 for the restrictions.

SOLVED by [PR #793](https://github.com/ad-freiburg/qlever/pull/793): Implement the built-in functions `STR`, `STRLEN`, `DAY`, `MONTH`, `YEAR`, and `RAND`. Using these as templates, it will now be easy to implement more of them.

SOLVED by [PR #790](https://github.com/ad-freiburg/qlever/pull/790): Since this PR, the whole SPARQL query is parsed using ANTRL using [the SPARQL grammer from the standard](https://www.w3.org/TR/sparql11-query/#sparqlGrammar). That way, many idiosyncrasies of QLever's query parsing so far have disappeared.

SOLVED by [PR #749](https://github.com/ad-freiburg/qlever/pull/749): Parse according to the official SPARQL 1.1 grammar. In particular: allow `{ ... }` around a group graph pattern (with the semantics that this part of a query is optimized independently) and don't require a dot before FILTER or OPTIONAL or MINUS. QLever's previous hand-written parser had all kinds of idiosyncrasies, which are all removed by this PR.

SOLVED BY [PR #726](https://github.com/ad-freiburg/qlever/pull/810): Use arbitrary expressions in `FILTER` or `ORDER BY` claueses. Before this PR, a workaround was to `BIND` the expression to a variable and then use this variable in the `FILTER` or `ORDER BY`.

SOLVED by [PR #726](https://github.com/ad-freiburg/qlever/pull/726): Allow to write `true` or `42` as a shorthand for `"true"^^xsd:boolean` or `"42"^^xsd:int`.

SOLVED by [PR #669](https://github.com/ad-freiburg/qlever/pull/669): Allow the shorthand `a` for `rdf:type`.  

SOLVED by [PR #657](https://github.com/ad-freiburg/qlever/pull/657): Full support for not only `GET` requests, but also `POST` requests. In particular, support POST request with `Content-type: application/sparql-query`.