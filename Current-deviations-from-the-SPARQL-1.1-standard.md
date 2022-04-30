QLever aims to support the full SPARQL 1.1 standard, but we are not quite there yet. Roughly speaking there are three groups of features missing:

1. Trivial features, which could be added in a day's work (and for which there are workarounds already now).
2. Features, which require more work, but where we already know exactly how to realize them.
3. Features, for which we have a promising plan, but not all the details are worked out yet.

This page is work in progress. As a start, here is an incomplete list of "Group 1" features:

# Deviations from the SPARQL 1.1 standard with easy workarounds

Qlever does not yet support the shorthand `a`, but you can simply and equivalently write `rdf:type` instead.

Qlever supports raw literals like `true` or `42` in the input data, but in the SPARQL query you have to write them with quotes and the correct type, as in `"true"^^xsd:boolean` or `"42"^^xsd:int`.

Subqueries currently require a pair of curly braces around them. That is, you have to write them as `{ SELECT ... }`.

QLever does not yet support `FILTER NOT EXISTS`, but for most queries, this is exactly equivalent to `MINUS`. The subtle differences are explained [here, in the SPARQL 1.1 standard](https://www.w3.org/TR/sparql11-query/#neg-notexists-minus).

QLever does not yet support most built-in functions as defined [here](https://github.com/ad-freiburg/qlever/blob/master/src/parser/sparqlParser/generated/SparqlAutomatic.g4#L421-L471) . However, the code supporting their implementation is all there already and we just need to implement them. If you urgently need one of these functions, please let us know or consider implementing it yourself and share the pull request with us. Here is a simple example with step-by-step instructions for [how to add a missing function to QLever](https://github.com/ad-freiburg/qlever/wiki/Implementing-missing-SPARQL-functions-in-QLever).

QLever does not yet support the `BOUND` function. However, you can easily simulate the condition `BOUND(?x)` by writing `?x <= "<Z"`. Explanation: internally, the undefined value is larger than any "real" value and IRIs usually start with `<http...`, which is lexicographically smaller than `"<Z"`.

QLever does not yet support `FILTER` with arbitrary expressions. As a workaround, just `BIND` your complex expression to a variable and then use this variable in a simple expression. For example, instead of `FILTER((?x + ?y) / 2 > 42)` write `BIND((?x + ?y) / 2 AS ?avg) FILTER(?avg > 42)`.

Qlever currently requires a `.` in places where it is not required in the SPARQL standard. For example, before a `FILTER`.

QLever does not yet support the `IN` keyword inside a `FILTER`, but you can always replace it with an equivalent `REGEX`. For example: https://qlever.cs.uni-freiburg.de/wikidata/IGe6yS . However, this is currently not very efficient because the REGEX FILTER is evaluated too early in the query processing. This can be fixed with an explicit hint as follows: https://qlever.cs.uni-freiburg.de/wikidata/nNBxvo . It's very efficient, if you can make do with a pure prefix matching `REGEX` as in https://qlever.cs.uni-freiburg.de/wikidata/FZ6sHB because prefix matches can be implemented using binary search in QLever.

QLever currently only supports `GET` queries, no `POST` queries. That would be easy to add. If you need it urgently, please let us know or consider creating a suitable pull request yourself. The relevant code is in [util/HttpServer](https://github.com/ad-freiburg/qlever/tree/master/src/util/HttpServer).


