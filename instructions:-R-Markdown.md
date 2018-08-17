```
Should contain the following information:

- Where to find the code (i.e. refer to the .Rmd file)
- Discuss the structure of the document
  - General settings
  - Preliminary cleanup steps (mise-en-place)
  - Mapping process rationale: explain general principle (!!) 
```
# General settings
# Preliminary clean-up (mise-en-place)
# Mapping process rationale 

The goal of this checklist recipe is to transform your input checklist to a Darwin Core Archive. For each generated file (taxon core or distribution extension; see _this section_ (refer to section)), you can choose which Darwin Core terms you will integrate, depending on the scope and the content of your checklist. The process of assigning the content to each of these Darwin Core terms is what we call **mapping**. The content of these mapped terms could be:

- **Static**: the value of this Darwin Core field is independent of the record in the checklist, i.e. the content of this field remains unchanged over the whole checklist. This mostly concerns metadata fields in the taxon core; 
- **Unalterd** (relative to the input data): the value of this Darwin Core field is an exact copy of the corresponding field in the input data
- **Altered** (relative to the input data): the value of this Darwin Core field is based on one ore multipele fields in the input data. Altered values are used for Darwin Core terms for which the content in `input data` is used as a basis, but it needs to be standardized or corrected.

In this checklist recipe, the mapping process is **sequential**:

1. You always start the mapping process from a _copy of_ the original raw checklist to generate the core or extension file. This is good practise as you leave the original raw dataframe untouched and it allows you to return to the orginal data whenever needed. For each file you generate, you make a new copy. In this recipe, this implicates that you need two copies of `input_data`: one for the mapping of the taxon core (`taxon.csv`), and one for the mapping of the distribution extension (`distribution.csv`).

2. You add the Darwin Core terms to the copied data frame one by one, using the `mutate()` function from the tidyverse package. In this way, the generated core or extension file is prolongued with one Darwin Core term for each mapping step. In this stage, the core or extension is a combination of the input data and the newly mapped Darwin Core terms.

3. When all DwC terms have been added to the file, you remove the variables from the input data, which leaves you with the mapped terms only. This file is now ready to be published!

**Add figure**

