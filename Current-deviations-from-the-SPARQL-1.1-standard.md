QLever aims to support the full SPARQL 1.1 standard, but we are not quite there yet. Roughly speaking there are three groups of features missing:

1. Features that could be added in a day's work or that have easy workarounds
2. Features that require more work, but we already know exactly how to realize them
3. Features that require more work and for which we have a promising plan, but not all the details are worked out yet

# 1. Features that could be added in a day's work or that have easy workarounds

_NOTE: At the end of this section, we also list features that used to be in this category, but were addressed in the meantime_

**Feature:** QLever does not yet support `FILTER NOT EXISTS`.  
**Workaround:** for most queries, this is exactly equivalent to `MINUS`. The subtle differences are explained [here, in the SPARQL 1.1 standard](https://www.w3.org/TR/sparql11-query/#neg-notexists-minus).

**Feature:** QLever does not yet support `FILTER` with arbitrary expressions.  
**Workaround:** Just `BIND` your complex expression to a variable and then use this variable in a simple expression. For example, instead of `FILTER((?x + ?y) / 2 > 42)` write `BIND((?x + ?y) / 2 AS ?avg) FILTER(?avg > 42)`.

**Feature:** QLever does not yet support the `IN` keyword inside a `FILTER`.  
**Workaround:** You can replace it with an equivalent `VALUES` clause. For example, instead of `FILTER (?country_label IN ("Germany"@en, "France"@en, "Norway"@en))`, write `VALUES ?country_label { "Germany"@en "France"@en "Norway"@en }`. Here is [an example query](https://qlever.cs.uni-freiburg.de/wikidata/2BlKlk).

**Feature:** QLever does not yet support the `BOUND` function.  
**Workaround:** You can easily simulate the condition `BOUND(?x)` by writing `?x <= "<Z"`. This works because, internally in QLever, the undefined value is larger than any "real" value and IRIs usually start with `<http...`, which is lexicographically smaller than `"<Z"`.

**Feature:** QLever does not yet support most built-in functions as defined [here](https://github.com/ad-freiburg/qlever/blob/master/src/parser/sparqlParser/generated/SparqlAutomatic.g4#L421-L471).  
**Workaround:**: The code supporting their implementation is in place already and they just need to be implemented. If you urgently need one of these functions, let us know or consider implementing it yourself and share the pull request with us. Here is a simple example with step-by-step instructions for [how to add a missing function to QLever](https://github.com/ad-freiburg/qlever/wiki/Implementing-missing-SPARQL-functions-in-QLever).

SOLVED by [PR #669](https://github.com/ad-freiburg/qlever/pull/669): Allow the shorthand `a` for `rdf:type`.

SOLVED by [PR #726](https://github.com/ad-freiburg/qlever/pull/726): Allow to write `true` or `42` as a shorthand for `"true"^^xsd:boolean` or `"42"^^xsd:int`.

SOLVED by [PR #749](https://github.com/ad-freiburg/qlever/pull/749): Parse according to the official SPARQL 1.1 grammar. In particular: allow `{ ... }` around a group graph pattern (with the semantics that this part of a query is optimized independently) and don't require a dot before FILTER or OPTIONAL or MINUS. QLever's previous hand-written parser had all kinds of idiosyncrasies, which are all removed by this PR.

SOLVED by [PR #657](https://github.com/ad-freiburg/qlever/pull/657): Full support for not only `GET` requests, but also `POST` requests. In particular, support POST request with `Content-type: application/sparql-query`.

# 2. Features that require more work, but we already know exactly how to realize them

**Feature:** QLever currently does not support the `SERVICE` keyword.  
**Solution:** This is easy in principle. Just send the specified query to the specified SPARQL endpoint and put the result in a `VALUES` clause. We will implement a first version, which does exactly this, soon. The challenge will be to do this efficiently when the other endpoint returns a very large result. When the other endpoint also runs QLever, we can exchange results in [ID space](https://github.com/ad-freiburg/qlever/wiki/QLever's-IDs-for-IRIs-and-literals).

# 3. Features that require more work and for which we have a promising plan, but not all the details are worked out yet

**Feature:** QLever currently does not support `SPARQL 1.1 Update` operations.  
**Solution plan:** [There is an own page on the QLever Wiki about this](https://github.com/ad-freiburg/qlever/wiki/QLever-support-for-SPARQL-1.1-Update).


