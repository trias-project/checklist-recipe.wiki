# 👩🏻‍🍳 Welcome to the checklist recipe

## Rationale

Standardizing biodiversity data to Darwin Core can be hard. 😅 [Templates](https://www.gbif.org/dataset-classes) and the [GBIF Integrated Publishing Toolkit](https://www.gbif.org/ipt) facilitates standardization, but only caters for the most basic use cases.

To solve this, we have developed **a template Github repository for standardizing thematic species checklist data to Darwin Core using R**. This checklist recipe contains all the ingredients to make your data standardization open, repeatable, customizable and documented. The core functionality is an [[RMarkdown file|Instructions: R-Markdown]]  that makes use of the widely adopted [[tidyverse R packages|Utensils: Tidyverse functions]] to automatically transform a [[source data file|Ingredients: raw data]] to a [[Darwin Core checklist|Dinner: Darwin Core data]]. Any user with a basic knowledge of R can customize the code to their own needs and explain specific data mapping decisions. In combination this makes the standardization process repeatable and transparent.

Our recipe is based on experience we gained by publishing checklist data in the [TrIAS project](http://trias-project.be/). We hope it helps you standardize and publish your own checklist. Happy cooking!

## [[Getting started]]

## Authors

- Lien Reyserhove
- Damiano Oldoni
- Peter Desmet