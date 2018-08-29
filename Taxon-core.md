The taxon core is the _core_ of any checklist. It is [defined](http://rs.gbif.org/core/dwc_taxon_2015-04-24.xml) as:

> The category of information pertaining to taxonomic names, taxon name usages, or taxon concepts.

It contains _record-level_ and _Taxon_ Darwin Core terms. Depending on the source data, we recommend to use the following terms:

term | mapping | example
--- | --- | ---
[language](http://rs.tdwg.org/dwc/terms/dcterms:language) | [vocabulary](https://en.wikipedia.org/wiki/ISO_639-1), static | `en`
[license](http://rs.tdwg.org/dwc/terms/dcterms:license) | URL, static | `http://creativecommons.org/publicdomain/zero/1.0/`
[rightsHolder](http://rs.tdwg.org/dwc/terms/dcterms:rightsHolder) | abbreviation, static | `INBO`
[datasetID](http://rs.tdwg.org/dwc/terms/datasetID) | DOI, static | `https://doi.org/10.15468/xvuzfh`
[institutionCode](http://rs.tdwg.org/dwc/terms/institutionCode) | abbreviation, static (inclusion of this term is [pending](https://github.com/gbif/rs.gbif.org/issues/20)) | `INBO`
[datasetName](http://rs.tdwg.org/dwc/terms/datasetName) | title, static | `Checklist of non-native freshwater fishes in Flanders, Belgium`
[taxonID](http://rs.tdwg.org/dwc/terms/taxonID) | unique identifier (see [[Taxon IDs]]) | `alien-fishes-checklist:taxon:dec8ee68b3fae146c056b4972e3e6b83`
[scientificName](http://rs.tdwg.org/dwc/terms/scientificName) | well-formed name (see [[Scientific names]]) | `Acipenser baeri`
[kingdom](http://rs.tdwg.org/dwc/terms/kingdom) | one of the kingdoms | `Animalia`
[taxonRank](http://rs.tdwg.org/dwc/terms/taxonRank) | [vocabulary](https://rs.gbif.org/vocabulary/gbif/rank_2015-04-24.xml) (see [[Taxon ranks]]) | `species`
[nomenclaturalCode](http://rs.tdwg.org/dwc/terms/nomenclaturalCode) | abbreviation, static | `ICZN`

For the full list of terms and definitions, see [Darwin Core Taxon](https://rs.gbif.org/core/dwc_taxon_2015-04-24.xml). For detailed information on how to publish a Darwin Core Archive checklist, see the GBIF [Best Practices in Publishing Species Checklists](https://github.com/gbif/ipt/wiki/BestPracticesChecklists).
