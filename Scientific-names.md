The full scientific name of a species could be lengthy (e.g. `Bassia laniflora (S.G. Gmel.) A.J. Scott`). Mistakes could easily be made when entering the names in the template. One way to screen for potential errors is by using the [GBIF nameparser](https://www.gbif.org/tools/name-parser). It disects the scientific name in its different components and checks them against the [GBIF taxonomic backbone](https://www.gbif.org/dataset/d7dddbf4-2cf0-4f39-9b2a-bb099caae36c).

The following information returned by the nameparser function indicates that the scientific name could be correct:

- `type` is `SCIENTIFIC`
- `parsed` is `TRUE`
- `parsedpartially` is `FALSE`

Information deviating from these criteria could imply that the scientific name is incorrect.

The `type` field indicates whether or not the scientific name is truly scientific (`type = SCIENTIFIC`) or e.g. whether it is not a scientificname of any kind (`type = NO_NAME`). It is important to understand that scientific names deviating from the above criteria are not necessarily incorrect scientific names: name parser just gives you a (very) good idea about which names could be wrong.

The `parsed` and `parsedpartially` field indicates whether or not the name parser has parsed the full scientific name, which is not alwas the case. This could be due to spelling errors or when taxonomic, nomenclatural or identification notes are added to the end of the name. In these cases the name will only be parsed partially (`parsedpartially = TRUE`) or not at all (`parsed = FALSE`).

Some examples:

1. Applying `nameparser` to `Acmella agg.` would return the following information:

scientificname | type | genusorabove | parsed | parsedpartially | canonicalname | canonicalnamewithmarker | canonicalnamecomplete | rankmarker
--- | --- | --- | --- | --- | --- | --- | --- | ---
Acmella agg. | INFORMAL | Acmella | TRUE | FALSE | Acmella | Acmella | Acmella | agg.

Here, the output indicates that `Acmella agg.` is a scientific name with some informal addition (`type = "INFORMAL"`). The decision whether or not to implement changes for this name is up to the author of the checklist.

2.  In the case of the species `AseroÙ rubra`, the nameparser returns:

scientificname | type | genusorabove | parsed | parsedpartially | canonicalname | canonicalnamewithmarker | canonicalnamecomplete | rankmarker
--- | --- | --- | --- | --- | --- | --- | --- | ---
AseroÙ rubra | SCIENTIFIC | Asero | Ù | TRUE | TRUE | Asero | Asero | Asero Ù

which indicates that it was parsed only partially. This is due to a spelling error, i.e. the species name should be `Asero rubra`. There are two options to correct the scientific name in this case:

1. Correct the scientific name in the raw data file (recommended)
2. Apply a cleaning function in R

Although we recommend to clean the scientific name in the raw data file, here below you can see how to do it in R by applying the recode() function from `dplyr` library to a data.frame containing the checklist data:

```r
input_data %<>% mutate(variable = recode(scientific_name_column,
  "Asero rubra" = "AseroÙ rubra"
))
```
