For **each of the three** abovementioned types of Darwin Core mapping (static, unaltered and altered terms), you will use `mutate()` as the basic function. `mutate()` is a function that adds a new variable (here: Darwin Core term) to the dataset and preserves the existing ones. This function is thus essential in the sequential mapping process, where you add the Darwin Core terms one by one to the input data frame without changing the content of the original input variables.

The basic code using `mutate()` looks like this:

```
input_dataframe %<>% mutate(new_column_name = ... )
```

- `input_dataframe`: the dataframe containing the input data
- `%<>% mutate()`: indicating the addition of a new variable to the input data using `mutate()` and the [compound assignment pipe operator](https://cran.r-project.org/web/packages/magrittr/vignettes/magrittr.html) `%<>%` from the package magrittr 
- `new_column_name`: name of the new column, in our case a Darwin Core field

### Static Darwin Core fields

In its most basic application, `mutate()` adds a new Darwin Core terms to the checklist for which the content remains unchanged over the whole checklist, i.e. the Darwin Core terms is **static**. This is especially relevant for mapping record-level terms (metadata) in the taxon core. This is how you use the function in our recipe:

```
input_dataframe %<>% mutate(darwin_core_term = "static value" )  # Note that the static term has been put between double quotes
```

Some examples, applicable to metadata fields:

```
taxon %<>% mutate(language = "en")
```

```
taxon %<>% mutate(rightsHolder = "Research Institute for Nature and Forest")
```

```
taxon %<>% mutate(license = "http://creativecommons.org/publicdomain/zero/1.0/")
```

We can also use this function for other, non-metadata fields:

```
taxon %<>% mutate(kingdom = "Animalia")
```

```
taxon %<>% mutate(nomenclaturalCode = "ICZN")
```

In our mapping recipe, we use this approach for the following Darwin Core terms: `language`, `license`, `rightsHolder`, `datasetID`, `institutionCode` and `datasetName`(see Table x)

### Unaltered Darwin Core fields

Another way to use `mutate()` is to map **unaltered** Darwin Core terms. In this case, the content of the Darwin Core term is an exact copy of the content of one input variable. To code is very similar to the code for mapping static variables, with the only difference that the second part of the expression refers to the name of the input variable you want to map rather than refering to a specific value:

```
input_dataframe %<>% mutate(darwin_core_term = input_variable)  # Note that in this case, we don't use double quotes
```

Some examples

```
taxon %<>% mutate(taxonID = input_taxon_id)
```

```
taxon %<>% mutate(scientificName = input_scientific_name)
```

In our mapping recipe, we use this approach for the following Darwin Core terms:`taxonID`, `scientificName`, `kingdom`, `countryCode` and `occurrenceStatus`.

Next to mapping static and unaltered fields, we want to show you how to map **altered** Darwin Core fields. For the mapping of these fields, we need to introduce two new functions, both used in combination with `mutate()`: `recode()` and `case_when`.
