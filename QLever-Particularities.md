# QLever Particularities

## Internalized and Externalized Vocabulary, interplay with ordering

For efficiency reasons, QLever has an internalized vocabulary (kept in memory, lower IDs) and an externalized vocabulary (kept on disk, higher IDs). There is no gap between the ID spaces. For efficiency reasons, *all* ordering in the processing of a SPARQL query is by ID. For results with a mix of literals from the internal and external vocabulary, the ordering can therefore be wrong. For example, the following query outputs a list of country names, first all the English names in lexicographical order and then all the German names

```
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?name WHERE {
  { ?country wdt:P31 wd:Q6256 . ?country @de@rdfs:label ?name }
  UNION
  { ?country wdt:P31 wd:Q6256 . ?country @en@rdfs:label ?name }
}
ORDER BY ASC(?name)
```