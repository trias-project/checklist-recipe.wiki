The checklist template is the **basic ingredient** for our checklist recipe and can be downloaded from the [raw data folder](https://github.com/trias-project/checklist-recipe/tree/master/data/raw). You can use this template to fill in your species presence/absence data. The completed checklist will then serve as the **raw data file**.

```
checklist template + species presence/absence data = raw data file
```

**It is extremely important to always preserve your raw data file, i.e. raw data should remain raw! This is your core and most important document to start the mapping process.**

The template is an Excel file (`checklist.xlsx`). We decided to use this format as it is most often used to manage datasets, despite its limitations (not open access, limited import options in R, etc.). The checklist template can be found in the worksheet `checklist`, the guidlines to complete this checklist can be found in the worksheet `README`. The checklist template now contains presence data for 12 species. This basic checklist will be used as an example to guide you through the whole checklist recipe. Of course, when generating your own checklist, you can remove the content of these rows.

Although the specification in the README worksheet should suffice to help you filling in your data, we here provide some extra guidance:

### Structure of the template:

The checklist is a **tidy** document. This means that:
- Each variable forms a column. 
- Each observation forms a row. 
- Each type of observational unit forms a table.

Every deviation from this structure will hinder the further mapping process

### Content of the checklist

- For each variable, the following information is provided in the README:
  - `specifications`: a detailed description of the content of the variable
  - `number of values allowed`: 1 or more
  - `obligatory`: whether inclusion of the variable in the final checklist is obligatory. This is the case for `scientific_name`, which is highlighted in yellow
  - `controlled vocabulary`: whether the content of the variable should comply to a certain controlled vocabulary. These variables are highlighted in orange. For these variables, a dropdown menu is created in the template to present you with the different options to choose from
  - `URL`: when applicable, the link to the controlled vocabulary
- One observation refers to one distribution per taxon 
- Empty values in the checklist are allowed (except for scientific_name)

