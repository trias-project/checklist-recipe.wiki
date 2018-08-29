Following a recipe usually ends up with a hopefully tasty dinner: our dinner is a bunch of text files containing [checklist Darwin Core data](https://www.gbif.org/dataset-classes). In this recipe we focus on producing the two most important components of 

Any Darwin Core-compliant checklist is composed of: 
1. Taxon Core (required)
2. Extensions (distribution extension, description extensions, ...)

## Taxon Core

Taxon Core is the only mandatory file. It contains: 

> The category of information pertaining to taxonomic names, taxon name usages, or taxon concepts.

Typical fields are

The full list of terms with definitions and examples can be found [here](https://tools.gbif.org/dwca-validator/extension.do?id=dwc:Taxon).

## Distribution extension

Distribution extension contains the geographic distribution of the taxa.

In addition to `taxonID`, which is essential to link distribution information to the taxa in `taxon core`, the typical terms in distribution extension are:
1. `locality`
2. `countryCode`
3. `occurrenceStatus`
4. `threatStatus` (in case of endangered species)
5. `establishmentMeans`

The full list of terms with definitions and examples can be found [here](https://tools.gbif.org/dwca-validator/extension.do?id=gbif:Distribution).