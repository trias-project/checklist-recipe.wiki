Next to the use of `recode()` to map altered values, the tidyverse package provides us with another function with different properties: `case_when()`. 
`case_when()` generates a new variable based on conditional statements using one or multiple input variables as a basis. This function is especially interesting if your goal is to:

- change the content of an input variable based on a predefined condition (e.g. the content of the input variable is not empty; many-to-one mapping)
-  map a specific Darwin Core term using multiple input variables as a basis

`case_when()`thus stand outs from `recode()` as the latter is limited to a one-to-one mapping using one single variable as input. `case_when()` can thus be applied to more complex cases.

The code for this function looks like this:

```
input_dataframe %<>% mutate(darwin_core_term = case_when(
    conditional_statement_1 ~ "dwc_value_1",
    conditional_statement_2 ~ "dwc_value_2"))
```

You can read this as following: if `conditional_statement_1` is true, then map the Darwin Core term to `dwc_value_1`. If `conditional_statement_2` is true, then map the darwin core term to `dwc_value_2`.
These conditional statement can be very diverse. Some examples:

1. The mapped value depends on the value of several input variables:

```
input_dataframe %<>% mutate(darwin_core_term = case_when(
`input_variable_1 == "a" & `input_variable_2 == "b  ~ "dwc_value_1"))   # IF the value of input_variable_1 equals "a" AND `input_variable_2` equals "b" THEN map dwc_value_1
```

2. The multipele values in the input variable are mapped to one single value in the Darwin Core field (many-to-one mapping):


In the checklist recipe, we use the `case_when()` function in several examples:

```
distribution %<>% mutate(locality = case_when(
  !is.na(input_locality) ~ input_locality,   # !is.na selects all rows for which `input_locality` is not empty
  input_country_code == "BE" ~ "Belgium",
  input_country_code == "GB" ~ "United Kingdom",
  input_country_code == "MK" ~ "Macedonia",
  input_country_code == "NL" ~ "The Netherlands",
  TRUE ~ "" # In other cases leave empty
))
```

In this case, we specify that `locality` can be mapped to:

- values from the variable `input_locality`, _only when_ this a value is given for this variable (i.e. `input_locality` is not empty)
- Countries `Belgium`, `United Kingdom`, `Macedonia` OR `The Netherlands` when `input_locality` is empty and `input_country_code` equals (respectively) `BE`, `GB`, `MK` OR `NL`.