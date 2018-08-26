The taxon core is the _core_ of any checklist. It is defined as 

> the category of information pertaining to taxonomic names, taxon name usages, or taxon concepts.

It contains _record-level_ terms with dataset metadata and specific taxonomic information. Depending on the content of the raw data, we suggest to use the following terms:

term | mapping | example
--- | --- | ---
[language](http://rs.tdwg.org/dwc/terms/dcterms:language) | static value | English
[license](http://rs.tdwg.org/dwc/terms/dcterms:license) | static value | http://creativecommons.org/publicdomain/zero/1.0/
[rightsHolder](http://rs.tdwg.org/dwc/terms/dcterms:rightsHolder) | static value | INBO
[accessRights](http://tdwg.github.io/dwc/terms/index.htm#dcterms:accessRights) | static value | http://www.inbo.be/en/norms-for-data-use
[institutionCode](http://rs.tdwg.org/dwc/terms/institutionCode) | static value | INBO
[datasetID](http://rs.tdwg.org/dwc/terms/datasetID) | static value | https://doi.org/10.15468/wtda1m
[datasetName](http://rs.tdwg.org/dwc/terms/datasetName) | static value | Checklist of non-native freshwater fishes in Flanders, Belgium
[taxonID](http://rs.tdwg.org/dwc/terms/taxonID) | unique identifier | alien-fishes-checklist:taxon:dec8ee68b3fae146c056b4972e3e6b83 
[scientificName](http://rs.tdwg.org/dwc/terms/scientificName) | free form | Acipenser baeri
[kingdom](http://rs.tdwg.org/dwc/terms/kingdom) | free form | Animalia
[taxonRank](http://rs.tdwg.org/dwc/terms/taxonRank) | [Taxonomic Rank GBIF Vocabulary](https://rs.gbif.org/vocabulary/gbif/rank.xml) recommended | species
[nomenclaturalCode](http://rs.tdwg.org/dwc/terms/nomenclaturalCode) | free form | ICZN

For the full list of terms with definition, examples and additional information, check the [GBIF Resources Taxon Core page](https://rs.gbif.org/core/dwc_taxon_2015-04-24.xml).
