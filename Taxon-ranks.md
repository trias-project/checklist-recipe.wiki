Taxon rank is not always easy to retrieve. The [GBIF nameparser](https://www.gbif.org/tools/name-parser) used for checking scientific names (see [scientific names](./Scientific-names.md)) can help to retrieve taxon rank information in case of species (sp.) and below. You can find the taxon rank in column `rankmarker`. For example:

```r
rgbif::parsenames(
    c("Leucosolenia botryoides", 
      "Leucosolenia botryoides var. variabilis (Haeckel, 1870)", 
      "Synchaeta lakowitziana", 
      "Synchaeta lakowitziana subsp. arctica De Smet, 1930") %>%
  select(rankmarker)
```

will return:

| rankmarker | 
| --- |
sp.
var.
sp.
subsp.

where `sp.`stands for species, `var.` for variety and `subsp.` for `subspecies`.
