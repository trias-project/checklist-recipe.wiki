We use the `recode()`function from the tidyverse package to map **altered** values (relative to the input data). For altered values, we use one or multipele variables from the input dataset as a _basis_ for the mapping process, but the content needs to be standardized, transformed or corrected for obvious mistakes.

The `recode()` function replaces one specifc value of the input variable with a new, altered value. This is a one-to-one mapping. The use of `recode()` is especially interesting in the following cases:

- Correction of typo's
- Change abbreviations to full names or vice versa.

In the mapping process, we always combine `recode()` with `mutate()`. This means that we **never** replace the original content of the input variable, but instead, we first make a copy of the input variable and then change its content. This is because we want to keep the original variables unchanged (here refer to previous section). 

The code for mapping altered values using `recode()` and `mutate()` looks like this:

```
input_dataframe %<>% mutate(darwin_core_term = recode(input_variable,
    "input_value_1" = "dwc_value_1",
    "input_value_2" = "dwc_value_2"))
```

In this case, you specify the value of the input variable you want to recode between quotes in the left-hand side of the equation, and the replacement value of the mapped Darwin Core (dwc) term in the right-hand side of the equation. In our checklsit recipe, we use recode() for:

- correcting a typo in `input_scientific_name`
- changing the abbreviations in `input_rankmarker` to their full names
- abbreviating `input_threat_status`

An example using `input_rankmarker`:

```
taxon %<>% mutate(taxonRank = recode(input_rankmarker,
  "infrasp."  = "infraspecificname",
  "sp."       = "species",
  "var."      = "variety",
  .missing    = ""
))
```

In this example, the abbreviations in the input variable `input_rankmarker` are recoded to their full names in the Darwin Core field `taxonRank`. In the statement `.missing`, we indicate that all unspecified values from `input_rankmarker`(in this case the abbreviation `agg.`) will be mapped to empty values in the Darwin Core field `taxonRank`. This specifciation is optional and can be omitted from the code. 

Some other examples (not specific to our checklist recipe):

```
taxon %<>%  mutate(order = recode(input_order, 
    "Veneroidea" = "Venerida"))                           # Correct typo: Veneroida --> Venerida
```

```
taxon %<>% mutate (phylum = recode(input_phylum, 
   "Crustacea" = "Arthropoda"))                           # Crustacea is not a phylum; recoded to Arthropoda
```

```
distribution %<>% mutate(description = recode(input_description,
  "Ext.?"     = "Ext.",
  "Ext./Cas." = "Cas.",
  "Cas.?"     = "Cas.",
  "Nat.?"     = "Nat.",
  .missing = ""))
```
  