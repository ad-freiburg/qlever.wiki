# Index

By an "index" for an RDF dataset, we mean data structures that are pre-computed in order to be able to process SPARQL queries on the data fast. The main data structures of a QLever index are as follows:

## Vocabulary

The vocabulary is a list of *all* distinct IRIs and literals that occur in a triple from the dataset. Each IRI or literal from the vocabulary has a distinct IDs. The IDs are contiguous or almost contiguous.

All IRIs or literals of the same "type" have the property that if you order them by their ID, you also get their "natural" order. For example, for any two IRIs x and y, ID(x) < ID(y) if and only if x < y lexicographically. Similarly, for any two literals x and y of type integer (xsd:int), ID(x) < ID(y) if and only if x < y numerically. There are currently five such types: IRIs, integers, decimals, dates, and other literals. TODO: check.

The vocabulary is split into two parts: The "internal" vocabulary, which is stored in memory (limited space, fast access), and the "external" vocabulary, which is stored on disk ("unlimited" space, slower access). The rules for which word goes into which parts can be configured. For example, it can be specified that all IRIs with a particular prefix are in the external vocabulary. Or all literals over a specified length. Or all literals of a certain type. Or all literals of a certain language.