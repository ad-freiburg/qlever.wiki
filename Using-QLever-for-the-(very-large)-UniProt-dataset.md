Here is a log of building a QLever for the complete UniProt data (version from 17.11.2021, 94 billion triples).

I used the [qlever script](https://github.com/ad-freiburg/qlever-control) with the following Qleverfile (showing only the relevant sections):

```
# Indexer settings
DB               = uniprot.full
RDF_FILES        = ttl.2021-11-17/*.ttl.xz
CAT_FILES        = "( ls ${RDF_FILES} | while read TTL; do xzcat \${TTL} | head -50 | grep ^@prefix; done | sort -u && ls ${RDF_FILES} | while read TTL; do xzcat \$TTL | grep -v ^@prefix; done )"
PSO_AND_POS_ONLY = 1
STXXL_MEMORY_GB  = 80

# Server settings
MEMORY_FOR_QUERIES             = 80
CACHE_MAX_SIZE_GB              = 50
CACHE_MAX_SIZE_GB_SINGLE_ENTRY = 10
CACHE_MAX_NUM_ENTRIES          = 100 

# Docker settings
USE_DOCKER              = 0
``` 

Here are the stats (produced by `qlever index-stats`) of the index building on an AMD Ryzen 9 5900X PC (12 cores) with 128 GB of RAM:

```
Parse input             :  22.6 h
Build vocabularies      :  28.2 h
Convert to global IDs   :   4.6 h
PSO & POS permutations  :  29.9 h

TOTAL index build time  :  85.3 h
```