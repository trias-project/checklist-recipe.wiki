Over the whole mapping process, you will mainly use the following three functions from the tidyverse package:

- `mutate()`: basic function for the mapping of **all** Darwin Core fields
- `recode()` and `case_when()`: specifically for the mapping of **altered** Darwin Core fields

In this section, we will discuss these tidyverse functions in detail. This should allow you to comprehend and efficiently apply these function during the mapping process.

## mutate()

For **each of the three** types of Darwin Core mapping discussed in the [mapping rationale](https://github.com/trias-project/checklist-recipe/wiki/Instructions%3A-R-Markdown#mapping-process-rationale) (static, unaltered and altered terms), you will need `mutate()` as the basic function. `mutate()` adds a new variable (here: Darwin Core term) to the dataset and preserves the existing ones. This function is essential in the sequential mapping process, where you add the Darwin Core terms one by one to the input data frame without changing the content of the original input variables.

The basic code using `mutate()` looks like this:

```r
input_dataframe %<>% mutate(new_column_name = ...)
```

- `input_dataframe`: the input data, in this case the raw checklist
- `%<>% mutate()`: a statement to add a new variable to the input data using `mutate()` and the [compound assignment pipe operator](https://cran.r-project.org/web/packages/magrittr/vignettes/magrittr.html) `%<>%` from the package magrittr 
- `new_column_name`: name of the new column to add to the dataset, in this case a Darwin Core field

### static Darwin Core fields

In its most basic application, `mutate()` adds a **static** Darwin Core terms to the checklist, i.e. the content of this term remains constant over the whole checklist. This is especially relevant for mapping record-level terms (metadata) in the taxon core. This is how you use the function in our recipe:

```r
input_dataframe %<>% mutate(darwin_core_term = "static value" )  # Note that the static term has been put between double quotes
```

Some examples, applicable to metadata fields:

```r
taxon %<>% mutate(language = "en")
```

```r
taxon %<>% mutate(rightsHolder = "Research Institute for Nature and Forest")
```

```r
taxon %<>% mutate(license = "http://creativecommons.org/publicdomain/zero/1.0/")
```

We can also use this function for other, non-metadata fields:

```r
taxon %<>% mutate(kingdom = "Animalia")
```

```r
taxon %<>% mutate(nomenclaturalCode = "ICZN")
```

### Unaltered Darwin Core fields

Another way to use `mutate()` is to map **unaltered** Darwin Core terms. In this case, the content of the Darwin Core term is an exact copy of the content of one input variable. To code is very similar to the code for mapping static variables, with the only difference that the second part of the expression refers to the name of the input variable you want to map rather than refering to a specific value:

```r
input_dataframe %<>% mutate(darwin_core_term = input_variable)  # Note that in this case, we don't use double quotes
```

Some examples

```r
taxon %<>% mutate(taxonID = input_taxon_id)
```

```r
taxon %<>% mutate(scientificName = input_scientific_name)
```

Next to mapping static and unaltered fields, we want to show you how to map **altered** Darwin Core fields. For altered values, we use one or multipele variables from the input dataset as a _basis_ for the mapping process, but the content needs to be standardized, transformed or corrected for obvious mistakes. For the mapping of these fields, we need to introduce two new functions, both used in combination with `mutate()`: `recode()` and `case_when`.

## recode()

The `recode()` function replaces one specifc value of the input variable with a new, altered value. This is a one-to-one mapping. The use of `recode()` is especially interesting in the following cases:

- Correction of typo's
- Change abbreviations to full names or vice versa.

In the mapping process, we always combine `recode()` with `mutate()`. This means that we **never** replace the original content of the input variable, but instead, we first make a copy of the input variable and then change its content. This is because we want to keep the original variables unchanged (here refer to previous section). 

The code for mapping altered values using `recode()` and `mutate()` looks like this:

```r
input_dataframe %<>% mutate(darwin_core_term = recode(input_variable,
    "input_value_1" = "dwc_value_1",
    "input_value_2" = "dwc_value_2"))
```

In this case, you specify the value of the input variable you want to recode between quotes in the left-hand side of the equation, and the replacement value of the mapped Darwin Core (dwc) term in the right-hand side of the equation. In our checklsit recipe, we use recode() for:

- correcting a typo in `input_scientific_name`
- changing the abbreviations in `input_rankmarker` to their full names
- abbreviating `input_threat_status`

An example using `input_rankmarker`:

```r
taxon %<>% mutate(taxonRank = recode(input_rankmarker,
  "infrasp."  = "infraspecificname",
  "sp."       = "species",
  "var."      = "variety",
  .missing    = ""
))
```

In this example, the abbreviations in the input variable `input_rankmarker` are recoded to their full names in the Darwin Core field `taxonRank`. In the statement `.missing`, we indicate that all unspecified values from `input_rankmarker`(in this case the abbreviation `agg.`) will be mapped to empty values in the Darwin Core field `taxonRank`. This specifciation is optional and can be omitted from the code. 

Some more examples (not specific to our checklist recipe):

```r
taxon %<>%  mutate(order = recode(input_order, 
    "Veneroidea" = "Venerida"))                           # Correct typo: Veneroida --> Venerida
```

```r
taxon %<>% mutate (phylum = recode(input_phylum, 
   "Crustacea" = "Arthropoda"))                           # Crustacea is not a phylum; recoded to Arthropoda
```

```r
distribution %<>% mutate(description = recode(input_description,
  "Ext.?"     = "Ext.",
  "Ext./Cas." = "Cas.",
  "Cas.?"     = "Cas.",
  "Nat.?"     = "Nat.",
  .missing = ""))
```

## case_when()

While `recode()` allows us to alter _specific_ values from an input variable, the tidyverse package provides another useful function with a broader application range: `case_when()`. `case_when()` allows us to map Darwin Core terms based on a **conditional statement** rather than a **fixed value** which is the case for `recode()`. This implies that `case_when()` can be used in the following mapping situations:

- when _more than one_ value of an input variable needs to be mapped to a single value in the DwC term (many-to-one mapping) 
- when the content of the DwC term depends on the content of _multiple_ input variables

Some examples using our checklist recipe:

- **If** the information in `input_end_year` is empty or equals `now`, **then** use the current year as an end date for Darwin Core field `eventDate`. This conditional statement selects multipele values from one input variable `input_end_year` at once (` ` and `now`) and alters them to a single value (here e.g. `2018`).
- **If** information for `input_locality` is provided (i.e. the fields are not empty), **then** copy this information to the DwC term `locality`. **If** `input_locality` is empty, **then** use the information contained in `input_country` for `locality`. In this example, we use the content of multiple input variables to map the content of one DwC term.

Here, `case_when()` stand outs from `recode()` as the latter is limited to a one-to-one mapping using one single variable as input. In a similar way as for `recode()`, we combine `case_when()` with `mutate()`. This means that we never replace the original content of the input variable(s). 

The basic code for mapping altered values using `case_when()` and `mutate()` looks like this:

```r
input_dataframe %<>% mutate(darwin_core_term = case_when(
    conditional_statement_1 ~ "dwc_value_1",
    conditional_statement_2 ~ "dwc_value_2"))
```

You can read this as following: **if** `conditional_statement_1` is true, **then** map the Darwin Core term to `dwc_value_1`. **If** `conditional_statement_2` is true, **then** map the darwin core term to `dwc_value_2`. To build on our checklist recipe example, the code looks like this:


```r
provide example for eventDate
```

```r
distribution %<>% mutate(locality = case_when(
  !is.na(input_locality) ~ input_locality,          # !is.na selects all rows for which `input_locality` is not empty
  input_country_code == "BE" ~ "Belgium",
  input_country_code == "GB" ~ "United Kingdom",
  input_country_code == "MK" ~ "Macedonia",
  input_country_code == "NL" ~ "The Netherlands",
  TRUE ~ "" # In other cases leave empty
))
```
(This part below needs to be rephrased, unclear now)

In this case, we specify that content of the Darwin Core term `locality` depends on both the input variables `input_locality` and `input_country_code`. Here, you specify that information from `input_locality` can be used to map `locality` only when the information in the former is provided. If this is not the case, then `locality` contains information from `input_country_code`. The code also specifies to change the ISO 3166 code to the full name.  

