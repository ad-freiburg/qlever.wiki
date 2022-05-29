Setting up a QLever instance for a fresh copy of the complete Wikidata is very easy.

# Prerequisites

You need a machine with 64 GB of RAM and 2 TB of disk space (HDD or SSD are both fine), so nothing special. The instructions in the next section assume that you have installed the [qlever script](https://github.com/ad-freiburg/qlever-control) and that it's in your path. Concerning the QLever binaries, you can either compile them yourself following the instructions from `qlever help-install` or you can set `USE_DOCKER = true` in the Qleverfile produced by `. qlever wikidata` below.

# Get the data and build the index

The following three lines (1) create an empty directory (you can pick any name) and go there, (2) create a `Qleverfile` tailored for Wikidata, and (3) download the latest version of Wikidata and build a QLever index for it. If the data is already in the directory, just do `qlever index`. The action `index-stats` just shows some statistics.

```
mkdir wikidata-latest && cd wikidata-latest
. qlever wikidata
qlever download-data index index-stats
```

Once the index has been built, you can start the server with `qlever start` (edit the Qleverfile to change the hostname or port).

# Performance statistics

The following numbers are from a build on 28.05.2022, on a PC with an AMD Ryzen 9 5900X processor (12/24 cores), 128 GB RAM, and a Raid 5 HDD array.

Downloading the data (limited by the bandwidth of Wikidata's servers):

```
wget https://dumps.wikimedia.org/wikidatawiki/entities/latest-all.ttl.bz2 https://dumps.wikimedia.org/wikidatawiki/entities/latest-lexemes.ttl.bz2

latest-all.ttl.bz2       100%[================================================>]  88.28G  4.69MB/s  in 5h 48m  
latest-lexemes.ttl.bz2   100%[================================================>] 312.72M  4.58MB/s  in 68s     

Downloaded: 2 files, 89G in 5h 49m 38s (4.32 MB/s)
```

Total index build time, according to `qlever index-stats`:

```
Parse input             :   3.4 h
Build vocabularies      :   2.3 h
Convert to global IDs   :   1.4 h
PSO & POS permutations  :   3.3 h
SPO & SOP permutations  :   2.1 h
OSP & OPS permutations  :   1.7 h

TOTAL index build time  :  14.3 h
```

Disk usage, according to `qlever disk-usage`:

```
34G	wikidata-latest.index.ops
95G	wikidata-latest.index.ops.meta
33G	wikidata-latest.index.osp
95G	wikidata-latest.index.osp.meta
15G	wikidata-latest.index.patterns
53G	wikidata-latest.index.pos
61G	wikidata-latest.index.pso
34G	wikidata-latest.index.sop
84G	wikidata-latest.index.sop.meta
35G	wikidata-latest.index.spo
84G	wikidata-latest.index.spo.meta
4.0K	wikidata-latest.meta-data.json
8.0K	wikidata-latest.prefixes
146G	wikidata-latest.vocabulary.external
36G	wikidata-latest.vocabulary.external.idsAndOffsets.mmap
26G	wikidata-latest.vocabulary.internal
823G	total

313M	latest-lexemes.ttl.bz2
89G	latest-all.ttl.bz2
```