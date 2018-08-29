The distribution extension is [defined](https://rs.gbif.org/extension/gbif/1.0/distribution.xml) as:

> Geographic distribution of a taxon

It allows to express where a species occurs (on a broad geographic scale, e.g. for a country) and what status it has there. A single taxon can have multiple distribution records. The extension contains a mix of Darwin Core and other terms. Depending on the source data, we recommend to use the following terms:

term | mapping | example
--- | --- | ---
[taxonID](http://rs.tdwg.org/dwc/terms/taxonID) | foreign key to the [[Taxon core]] | `alien-fishes-checklist:taxon:dec8ee68b3fae146c056b4972e3e6b83`
[locality](http://rs.tdwg.org/dwc/terms/locationID) | free form | `Flemish Region`
[countryCode](http://rs.tdwg.org/dwc/terms/countryCode) | [vocabulary](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) | `BE`
[occurrenceStatus](http://rs.tdwg.org/dwc/terms/occurrenceStatus) | [vocabulary](https://rs.gbif.org/vocabulary/gbif/occurrence_status.xml) | `present`
threatStatus | [vocabulary](http://rs.gbif.org/vocabulary/iucn/threat_status.xml) (mainly for red list species) | `endangered`
[establishmentMeans](http://rs.tdwg.org/dwc/terms/establishmentMeans) | [vocabulary](http://rs.gbif.org/vocabulary/gbif/establishment_means.xml) (mainly for alien species) | `introduced`
[source](http://purl.org/dc/terms/source) | a citation | `Verreycken et al. 2018`
[occurrenceRemarks](http://rs.tdwg.org/dwc/terms/occurrenceRemarks) | free form | `based on citizen science observations`

For the full list of terms and definitions, see [Species Distribution](https://rs.gbif.org/extension/gbif/1.0/distribution.xml). For detailed information on how to publish a Darwin Core Archive checklist, see the GBIF [Best Practices in Publishing Species Checklists](https://github.com/gbif/ipt/wiki/BestPracticesChecklists).