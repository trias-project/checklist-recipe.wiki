The code to transform your raw data file to a fully mapped Darwin Core checklist with taxon core and distribution extension is provided in the `dwc_mapping.Rmd`, located in the [src folder](https://github.com/trias-project/checklist-recipe/tree/master/src). This code is the core functionality of the mapping process and is now specifically written to map the examplary invasive species checklist. You can try it yourself by simply running the code! In the following sections of the checklist recipe, we will give you all the information needed to adapt the code yourself to make your own personalized Darwin Core checklist! 

The R Markdown file contains the following sections:

1. Setup
2. Read source data
3. Data preparation
4. Mapping

# Setup

This section includes the general settings in R, such as loading the packages required for the mapping process. We advise you not leave this part untouched as it sets the scene for the code to work.

# Read source data

In this section, you import the raw checklist as the dataframe `input_data`. The very first step is to do is to inspect whether the raw checklist has been imported correctly. The function `head()` returns the first lines of `input_data`, which will allow you to quickly screen the content of the dataset. 

# Data preparation

Before you can start the mapping process, a few more preparatory steps are needed. Some of these steps are required, while other steps are optional and are only suggested here to imporove the quality of your data. These steps include:

1. Basic cleaning of `input_data` (optional) (section Tidy data)
2. Basic cleaning of scientific names (optional) (section Scientific names)
3. Addition of taxon ranks (required) (section Taxon ranks)
4. Addition of taxon IDs (required) (section Taxon IDs)

These steps will be thoroughly discussed in the `Data preparation` section of this wiki

# Mapping

The ultimate goal of this checklist recipe is to transform your raw checklist to a Darwin Core Archive. For each both the taxon core and distribution extension, you can choose which Darwin Core terms you will integrate (although some terms are required, see [this section](add reference), depending on the scope and the content of your checklist. The process of assigning the content to each of these Darwin Core terms is what we call **mapping**. The content of these mapped terms can be:

- **Static**: the value of this Darwin Core field is independent of the record in the checklist, i.e. the content of this field remains unchanged over the whole checklist. This mostly concerns metadata fields in the taxon core; 
- **Unalterd** (relative to the input data): the value of this Darwin Core field is an exact copy of the corresponding field in the input data
- **Altered** (relative to the input data): the value of this Darwin Core field is based on one ore multipele fields in the input data. Altered values are used for Darwin Core terms for which the content in `input data` is used as a basis, but it needs to be standardized or corrected.

For each of these mapping steps, we offer you some [basic functions in R](link to Tidyverse section). 

In this checklist recipe, the mapping process is **sequential**:

1. You always start the mapping process from a _copy of_ the original raw checklist to generate the core or extension file. This is good practise as you leave the original raw dataframe untouched and it allows you to return to the orginal data whenever needed. For each file you generate, you make a new copy. In this recipe, this implicates that you need two copies of `input_data`: one for the mapping of the taxon core (`taxon.csv`), and one for the mapping of the distribution extension (`distribution.csv`).

2. You add the Darwin Core terms to the copied data frame one by one, using the `mutate()` function from the tidyverse package. In this way, the generated core or extension file is prolongued with one Darwin Core term for each mapping step. In this stage, the core or extension is a combination of the input data and the newly mapped Darwin Core terms.

3. When all DwC terms have been added to the file, you remove the variables from the input data, which leaves you with the mapped terms only. This file is now ready to be published!

**Add figure**

