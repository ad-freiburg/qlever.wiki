# Get the data

Scripts for collecting compressed Turtle of PubChemRDF can be found in [Section 7](https://pubchemdocs.ncbi.nlm.nih.gov/rdf$_7) of the PubChemRDF documentation. The total size of the `.ttl.gz' files in the 2022-06-09 release (excluding the 2D/3D similarity triples) is 81 GB. See [1] for the sizes of the individual subdirectories.

# Build the index

As described in [Issue #711](https://github.com/ad-freiburg/qlever/issues/711), first compute the list of all prefixes contained in the `.ttl.gz` files. See [2] for the list of prefixes of the 2022-06-09 release.

```for F in $(ls *.ttl.gz); do zcat -f $F | \grep ^@prefix; done | sort -u > pubchem.prefix-definitions```

Then a QLever index can be built as follows:

```ulimit -Sn 1048576; zcat -f pubchem.prefix-definitions $(ls *.ttl.gz) | IndexBuilderMain -F ttl -f - -i pubchem-test -s pubchem.settings.json```

Use the following `pubchem.settings.json`. The setting for `languages-internal` makes sure that the (large number of) literals with a language tag are stored on disk and not in memory. The settings for `prefixes-external` makes sure that the (huge number of) objects of the `has-attribute` predicate are stored on disk and not in memory; see https://pubchem.ncbi.nlm.nih.gov/rest/rdf/compound/CID60823.html for an example. If the index builder runs out of memory with these settings, reduce the value for `num-triples-per-batch` further, for example, to `1000000` (one million).

```
{ "languages-internal": [""], "prefixes-external": ["http://rdf.ncbi.nlm.nih.gov/pubchem/"], "ascii-prefixes-only": false, "num-triples-per-batch": 5000000 }
```

# References

[1] Size of the files in the subdirectories of the 2022-06-09 release of https://ftp.ncbi.nlm.nih.gov/pubchem/RDF (without `compound/nbr2d` and `compound/nbr3d`).

```
$ du -h
13M     ./protein
2.3G    ./endpoint
27M     ./gene
4.4M    ./conserveddomain
7.9G    ./compound/general
7.9G    ./compound
64K     ./source
52M     ./bioassay
12G     ./synonym
12K     ./reaction
3.8M    ./patent/ipc
18M     ./patent/cpc
16G     ./patent
25G     ./descriptor/compound
1.6G    ./descriptor/substance
26G     ./descriptor
156K    ./concept
500K    ./disease
4.1G    ./inchikey
2.7G    ./reference
1.2G    ./measuregroup
11G     ./substance
6.7M    ./pathway
6.9M    ./taxonomy
81G     .
```

[2] Full list of prefixes of the 2022-06-09 release:

```
@prefix bao:	<http://www.bioassayontology.org/bao#> .
@prefix bioassay:	<http://rdf.ncbi.nlm.nih.gov/pubchem/bioassay/> .
@prefix bp:	<http://www.biopax.org/release/biopax-level3.owl#> .
@prefix chemblchembl:	<http://linkedchemistry.info/chembl/chemblid/> .
@prefix chembl:	<http://rdf.ebi.ac.uk/resource/chembl/molecule/> .
@prefix cito:	<http://purl.org/spar/cito/> .
@prefix compound:	<http://rdf.ncbi.nlm.nih.gov/pubchem/compound/> .
@prefix concept:	<http://rdf.ncbi.nlm.nih.gov/pubchem/concept/> .
@prefix conserveddomain:	<http://rdf.ncbi.nlm.nih.gov/pubchem/conserveddomain/> .
@prefix dcterms:	<http://purl.org/dc/terms/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix descriptor:	<http://rdf.ncbi.nlm.nih.gov/pubchem/descriptor/> .
@prefix disease:	<http://rdf.ncbi.nlm.nih.gov/pubchem/disease/> .
@prefix endpoint:	<http://rdf.ncbi.nlm.nih.gov/pubchem/endpoint/> .
@prefix ensembl:	<http://rdf.ebi.ac.uk/resource/ensembl/> .
@prefix fabio:	<http://purl.org/spar/fabio/> .
@prefix foaf:	<http://xmlns.com/foaf/0.1/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix freq: <http://purl.org/cld/freq/> .
@prefix gene:	<http://rdf.ncbi.nlm.nih.gov/pubchem/gene/> .
@prefix : <http://rdf.ncbi.nlm.nih.gov/pubchem/void.ttl#> .
@prefix inchikey:	<http://rdf.ncbi.nlm.nih.gov/pubchem/inchikey/> .
@prefix measuregroup:	<http://rdf.ncbi.nlm.nih.gov/pubchem/measuregroup/> .
@prefix mesh:	<http://id.nlm.nih.gov/mesh/> .
@prefix nci:	<http://ncicb.nci.nih.gov/xml/owl/EVS/Thesaurus.owl#> .
@prefix ns0:	<http://data.epo.org/linked-data/def/patent/> .
@prefix ns100:	<http://www.mycomagic.com.tw/> .
@prefix ns101:	<https://www.nature.com/> .
@prefix ns102:	<http://www.gene.com/scientists/our-scientists/> .
@prefix ns103:	<https://www.inserm.fr/> .
@prefix ns104:	<https://www.ed.ac.uk/> .
@prefix ns105:	<https://www.expasy.org/resources/> .
@prefix ns106:	<https://lincsproject.org/LINCS/data/> .
@prefix ns107:	<http://lincsportal.ccs.miami.edu/dcic-portal/#/> .
@prefix ns108:	<https://www.hiv.gov/about-us/> .
@prefix ns109:	<https://www.marinespecies.org/about.php#> .
@prefix ns10:	<https://www.novartis.com/our-science/> .
@prefix ns110:	<https://ecmdb.ca/> .
@prefix ns111:	<https://www.alliancegenome.org/> .
@prefix ns112:	<http://www.hmdb.ca/> .
@prefix ns113:	<https://commonfund.nih.gov/molecularlibraries/> .
@prefix ns114:	<https://www.thesgc.org/> .
@prefix ns115:	<https://www.tcichemicals.com/US/> .
@prefix ns116:	<https://horizondiscovery.com/products/custom-synthesis/> .
@prefix ns117:	<https://www.guidetopharmacology.org/about.jsp#> .
@prefix ns118:	<https://www.nist.gov/srd/> .
@prefix ns11:	<https://www.petermac.org/research/core-facilities/> .
@prefix ns12:	<http://www.petermac.org/research/enabling-research/> .
@prefix ns13:	<http://cmld.ku.edu/> .
@prefix ns14:	<http://identifiers.org/wikipathways/> .
@prefix ns14:	<https://www.ucl.ac.uk/wolfson-institute-biomedical-research/> .
@prefix ns15:	<https://biochem.unl.edu/> .
@prefix ns16:	<http://plantreactome.gramene.org/content/detail/> .
@prefix ns16:	<https://www.vttresearch.com/> .
@prefix ns17:	<http://pathbank.org/view/> .
@prefix ns17:	<https://www.epa.gov/> .
@prefix ns18:	<https://www.fda.gov/industry/structured-product-labeling-resources/> .
@prefix ns18:	<https://www.pharmgkb.org/pathway/> .
@prefix ns19:	<http://identifiers.org/biocyc/HUMANCYC:> .
@prefix ns19:	<https://www.fda.gov/drugs/drug-approvals-and-databases/> .
@prefix ns1:	<http://data.epo.org/linked-data/def/patent/> .
@prefix ns1:	<http://rdf.ncbi.nlm.nih.gov/pubchem/patentassignee/> .
@prefix ns1:	<http://rdf.ncbi.nlm.nih.gov/pubchem/patentinventor/> .
@prefix ns1:	<http://rdf.ncbi.nlm.nih.gov/pubchem/taxonomy/> .
@prefix ns20:	<http://identifiers.org/biocyc/METACYC:> .
@prefix ns20:	<https://www.ncbi.nlm.nih.gov/> .
@prefix ns21:	<http://identifiers.org/biocyc/ECOCYC:> .
@prefix ns21:	<https://en.wikipedia.org/wiki/> .
@prefix ns22:	<http://identifiers.org/biocyc/YEASTCYC:> .
@prefix ns22:	<https://www.niaid.nih.gov/research/> .
@prefix ns23:	<http://identifiers.org/biocyc/ARACYC:> .
@prefix ns23:	<https://www.cancer.gov/policies/> .
@prefix ns24:	<http://identifiers.org/biocyc/LEISHCYC:> .
@prefix ns24:	<https://www.drugbank.ca/legal/> .
@prefix ns25:	<http://identifiers.org/biocyc/TRYPANOCYC:> .
@prefix ns25:	<https://www.epa.gov/privacy/> .
@prefix ns26:	<http://identifiers.org/biocyc/VCHOCYC:> .
@prefix ns26:	<https://www.fda.gov/about-fda/about-website/website-policies#> .
@prefix ns27:	<http://identifiers.org/biocyc/SHIGELLACYC:> .
@prefix ns27:	<https://www.dol.gov/general/aboutdol/> .
@prefix ns28:	<http://identifiers.org/biocyc/PLASMOCYC:> .
@prefix ns28:	<https://echa.europa.eu/web/guest/> .
@prefix ns29:	<http://identifiers.org/biocyc/MTBH37RVCYC:> .
@prefix ns2:	<http://data.epo.org/linked-data/def/cpc/> .
@prefix ns2:	<http://data.epo.org/linked-data/def/ipc/> .
@prefix ns2:	<http://data.epo.org/linked-data/def/patent/> .
@prefix ns2:	<http://purl.bioontology.org/ontology/NDFRT/> .
@prefix ns2:	<http://rdf.ncbi.nlm.nih.gov/pubchem/patentassignee/> .
@prefix ns2:	<http://rdf.ncbi.nlm.nih.gov/pubchem/patentinventor/> .
@prefix ns30:	<http://identifiers.org/biocyc/MTBCDC1551CYC:> .
@prefix ns30:	<https://www.targetmol.com/> .
@prefix ns31:	<http://identifiers.org/biocyc/HPYCYC:> .
@prefix ns31:	<https://uk.linkedin.com/in/> .
@prefix ns32:	<http://biochemistry.med.uky.edu/users/> .
@prefix ns32:	<http://identifiers.org/biocyc/ECOO157CYC:> .
@prefix ns33:	<http://biomed.skku.edu/> .
@prefix ns33:	<http://identifiers.org/biocyc/ECOL199310CYC:> .
@prefix ns34:	<http://identifiers.org/biocyc/CAULOCYC:> .
@prefix ns34:	<https://unidirectory.auckland.ac.nz/profile/> .
@prefix ns35:	<http://identifiers.org/biocyc/ANTHRACYC:> .
@prefix ns35:	<https://www.cancer.gov/about-cancer/treatment/drugs/> .
@prefix ns36:	<http://identifiers.org/biocyc/MOUSECYC:> .
@prefix ns36:	<https://www.ams.usda.gov/datasets/> .
@prefix ns37:	<http://identifiers.org/biocyc/SMANCYC:> .
@prefix ns37:	<https://www.usgs.gov/centers/> .
@prefix ns38:	<http://identifiers.org/biocyc/SCOCYC:> .
@prefix ns38:	<https://www.phmsa.dot.gov/hazmat/erg/> .
@prefix ns39:	<http://identifiers.org/biocyc/BSUBCYC:> .
@prefix ns39:	<https://www.ed.ac.uk/cancer-centre/research/> .
@prefix ns40:	<http://identifiers.org/biocyc/FLYCYC:> .
@prefix ns40:	<https://ncats.nih.gov/> .
@prefix ns41:	<http://identifiers.org/biocyc/PCHRCYC:> .
@prefix ns41:	<https://www.nist.gov/> .
@prefix ns42:	<http://identifiers.org/biocyc/SYNELCYC:> .
@prefix ns42:	<https://www.usgs.gov/centers/nmic/> .
@prefix ns43:	<http://identifiers.org/biocyc/ECOL316407CYC:> .
@prefix ns43:	<https://www.wikipathways.org/index.php/> .
@prefix ns44:	<http://identifiers.org/biocyc/ECOL413997CYC:> .
@prefix ns44:	<https://b-u.ac.in/19/> .
@prefix ns45:	<http://identifiers.org/biocyc/CAULONA1000CYC:> .
@prefix ns45:	<https://www.cancer.gov/about-cancer/treatment/> .
@prefix ns46:	<http://identifiers.org/biocyc/MOB3BCYC:> .
@prefix ns46:	<https://www.hopaxfc.com/> .
@prefix ns47:	<http://identifiers.org/biocyc/10403SCYC:> .
@prefix ns47:	<https://www.grapeking.com.tw/en/rd/> .
@prefix ns48:	<http://identifiers.org/biocyc/THAPSCYC:> .
@prefix ns48:	<https://medicine.iu.edu/research-centers/> .
@prefix ns49:	<http://identifiers.org/biocyc/CLOSSACCYC:> .
@prefix ns49:	<https://www.who.int/about/policies/publishing/> .
@prefix ns4:	<http://identifiers.org/glytoucan/> .
@prefix ns4:	<http://purl.bioontology.org/ontology/NDFRT/> .
@prefix ns4:	<http://rdf.ncbi.nlm.nih.gov/pubchem/taxonomy/> .
@prefix ns4:	<https://www.lsi.umich.edu/science/centers-technologies/> .
@prefix ns50:	<http://identifiers.org/biocyc/CALBICYC:> .
@prefix ns50:	<https://www.usgs.gov/> .
@prefix ns51:	<http://identifiers.org/biocyc/BTHECYC:> .
@prefix ns51:	<https://www.uniprot.org/help/> .
@prefix ns52:	<http://identifiers.org/biocyc/ERECCYC:> .
@prefix ns52:	<https://omim.org/help/> .
@prefix ns53:	<http://identifiers.org/biocyc/CORYNECYC:> .
@prefix ns53:	<https://clinicaltrials.gov/ct2/about-site/terms-conditions#> .
@prefix ns54:	<http://identifiers.org/biocyc/DESPIGERCYC:> .
@prefix ns54:	<https://bard.nih.gov/BARD/about/> .
@prefix ns55:	<http://identifiers.org/biocyc/MSMI420247CYC:> .
@prefix ns55:	<https://www.jlab.org/> .
@prefix ns56:	<https://www.nist.gov/pml/> .
@prefix ns57:	<http://www.dgidb.org/> .
@prefix ns58:	<https://www.rcsb.org/pages/> .
@prefix ns59:	<http://pfam.xfam.org/> .
@prefix ns5:	<http://rdf.ncbi.nlm.nih.gov/pubchem/cell/> .
@prefix ns5:	<http://rdf.ncbi.nlm.nih.gov/pubchem/reaction/> .
@prefix ns5:	<http://rdf.ncbi.nlm.nih.gov/pubchem/taxonomy/> .
@prefix ns5:	<https://www.mpi-dortmund.mpg.de/> .
@prefix ns60:	<https://scholars.uab.edu/display/> .
@prefix ns61:	<https://www.epa.gov/risk/> .
@prefix ns62:	<https://www.ugent.be/we/orgchem/nmr-structure-analysis/> .
@prefix ns63:	<http://www.cvmbs.colostate.edu/DirectorySearch/Search/MemberProfile/cvmbs/3484/Belisle/> .
@prefix ns64:	<https://www.ibch.ru/en/structure/groups/> .
@prefix ns65:	<https://www.ema.europa.eu/> .
@prefix ns66:	<https://www.cancer.umn.edu/for-researchers/shared-resources/> .
@prefix ns67:	<https://www.dea.gov/> .
@prefix ns68:	<https://www.researchgate.net/profile/> .
@prefix ns69:	<https://med.nyu.edu/faculty/> .
@prefix ns6:	<https://www.catalogueoflife.org/data/taxon/> .
@prefix ns6:	<https://www.niddk.nih.gov/research-funding/research-programs/> .
@prefix ns70:	<https://dehs.umn.edu/department-environmental-health-safety/> .
@prefix ns71:	<http://chemical.milliken.com/categories/> .
@prefix ns72:	<https://wwwen.uni.lu/lcsb/research/> .
@prefix ns73:	<https://www.wikidata.org/wiki/Wikidata:> .
@prefix ns74:	<https://icahn.mssm.edu/profiles/> .
@prefix ns75:	<https://medicine.temple.edu/> .
@prefix ns76:	<http://www.hanmipharm.com/ehanmi/handler/> .
@prefix ns77:	<https://www.funakoshi.co.jp/> .
@prefix ns78:	<https://lnv293.wixsite.com/> .
@prefix ns79:	<https://mona.fiehnlab.ucdavis.edu/documentation/> .
@prefix ns7:	<http://rdf.ncbi.nlm.nih.gov/pubchem/taxonomy/> .
@prefix ns7:	<https://www.epa.gov/chemical-research/> .
@prefix ns80:	<https://www.ema.europa.eu/en/about-us/> .
@prefix ns81:	<https://reactome.org/> .
@prefix ns82:	<http://pathbank.org/> .
@prefix ns83:	<https://plantcyc.org/downloads/> .
@prefix ns84:	<https://www.pharmgkb.org/page/> .
@prefix ns85:	<https://www.justice.gov/> .
@prefix ns86:	<https://www.rhea-db.org/help/> .
@prefix ns87:	<https://www.npatlas.org/> .
@prefix ns88:	<https://glycosmos.org/> .
@prefix ns89:	<https://creativecommons.org/licenses/by/4.0/> .
@prefix ns8:	<http://rdf.ncbi.nlm.nih.gov/pubchem/taxonomy/> .
@prefix ns8:	<http://www.thermofisher.com/> .
@prefix ns90:	<https://publications.iarc.fr/> .
@prefix ns91:	<https://b-u.ac.in/users/> .
@prefix ns92:	<https://case.edu/medicine/pathology/faculty/> .
@prefix ns93:	<https://www.fda.gov/science-research/liver-toxicity-knowledge-base-ltkb/> .
@prefix ns94:	<https://www.who.int/groups/expert-committee-on-selection-and-use-of-essential-medicines/> .
@prefix ns95:	<https://abdn.pure.elsevier.com/en/equipments/> .
@prefix ns96:	<https://medicine.iu.edu/faculty-labs/> .
@prefix ns97:	<https://www.biosustain.dtu.dk/Research/Application-Areas/> .
@prefix ns98:	<https://www.fda.gov/animal-veterinary/products/> .
@prefix ns99:	<https://clinicalinfo.hiv.gov/en/> .
@prefix ns9:	<http://www.kahedu.edu.in/academic/faculty-of-arts-science-and-humanities/> .
@prefix obo:	<http://purl.obolibrary.org/obo/> .
@prefix owl:	<http://www.w3.org/2002/07/owl#> .
@prefix patentcpc:	<http://rdf.ncbi.nlm.nih.gov/pubchem/patentcpc/> .
@prefix patent:	<http://rdf.ncbi.nlm.nih.gov/pubchem/patent/> .
@prefix patentipc:	<http://rdf.ncbi.nlm.nih.gov/pubchem/patentipc/> .
@prefix pathway:	<http://rdf.ncbi.nlm.nih.gov/pubchem/pathway/> .
@prefix pav:	<http://purl.org/pav/> .
@prefix pav: <http://purl.org/pav/2.0/> .
@prefix pdbo:	<http://rdf.wwpdb.org/schema/pdbx-v40.owl#> .
@prefix protein:	<http://rdf.ncbi.nlm.nih.gov/pubchem/protein/> .
@prefix rdf:	<http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs:	<http://www.w3.org/2000/01/rdf-schema#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix reactome:	<http://identifiers.org/reactome/> .
@prefix reference:	<http://rdf.ncbi.nlm.nih.gov/pubchem/reference/> .
@prefix sio:	<http://semanticscience.org/resource/> .
@prefix skos:	<http://www.w3.org/2004/02/skos/core#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix source:	<http://rdf.ncbi.nlm.nih.gov/pubchem/source/> .
@prefix substance:	<http://rdf.ncbi.nlm.nih.gov/pubchem/substance/> .
@prefix synonym:	<http://rdf.ncbi.nlm.nih.gov/pubchem/synonym/> .
@prefix uniprot:	<http://purl.uniprot.org/uniprot/> .
@prefix up:	<http://purl.uniprot.org/core/> .
@prefix vcard2006:	<http://www.w3.org/2006/vcard/ns#> .
@prefix voag: <http://voag.linkedmodel.org/schema/voag#> .
@prefix vocab:	<http://rdf.ncbi.nlm.nih.gov/pubchem/vocabulary#> .
@prefix void: <http://rdfs.org/ns/void#> .
@prefix wikidata:	<http://www.wikidata.org/entity/> .
@prefix xsd:	<http://www.w3.org/2001/XMLSchema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
```


