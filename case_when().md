While `recode()` allows us to alter _specific_ values from an input variable, the tidyverse package provides another useful function with a broader application range: `case_when()`. `case_when()` allows us to map Darwin Core terms based on a **conditional statement** rather than a fixed value which is the case for `recode()`. This implies that `case_when()` can be used in the following mapping situations:

- when _more than one_ value of an input variable need to be mapped to a single value in the DwC term (many-to-one mapping) 
- when the content of the DwC term depends on the content of _multiple_ input variables

Some examples using our checklist recipe:

- **If** the information in `input_end_year` is empty or equals `now`, **then** use the current year as an end date for Darwin Core field `eventDate`. This conditional statement selects multipele values from one input variable `input_end_year` at once (` ` and `now`) and alters them to a single value (here e.g. `2018`).
- **If** information for `input_locality` is provided (i.e. the fields are not empty), **then** copy this information to the DwC term `locality`. **If** `input_locality` is empty, **then** use the information contained in `input_country` for `locality`. In this example, we use the content of multiple input variables to map the content of one DwC term.

Here, `case_when()` stand outs from `recode()` as the latter is limited to a one-to-one mapping using one single variable as input. In a similar way as for `recode()`, we combine `case_when()` with `mutate()`. This means that we never replace the original content of the input variable(s). 

The basic code for mapping altered values using `case_when()` and `mutate()` looks like this:
```
input_dataframe %<>% mutate(darwin_core_term = case_when(
    conditional_statement_1 ~ "dwc_value_1",
    conditional_statement_2 ~ "dwc_value_2"))
```

You can read this as following: **if** `conditional_statement_1` is true, **then** map the Darwin Core term to `dwc_value_1`. **If** `conditional_statement_2` is true, **then** map the darwin core term to `dwc_value_2`. To build on our checklist recipe example, the code looks like this:


```
provide example for eventDate
```

```
distribution %<>% mutate(locality = case_when(
  !is.na(input_locality) ~ input_locality,          # !is.na selects all rows for which `input_locality` is not empty
  input_country_code == "BE" ~ "Belgium",
  input_country_code == "GB" ~ "United Kingdom",
  input_country_code == "MK" ~ "Macedonia",
  input_country_code == "NL" ~ "The Netherlands",
  TRUE ~ "" # In other cases leave empty
))
```

In this case, we specify that content of the Darwin Core term `locality` depends on both input variables `input_locality` and `input_country_code`. Here, you specify that `locality` information can be used from `input_locality` when information in this field is provided. If this is not the case, then `locality` contains information from `input_country_code` and changes the ISO 3166 code to the full name.  
