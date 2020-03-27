# 👩🏻‍🍳 Welcome to the checklist recipe

## Rationale

Standardizing biodiversity data to Darwin Core can be hard. 😅 [Templates](https://www.gbif.org/dataset-classes) and the [GBIF Integrated Publishing Toolkit](https://www.gbif.org/ipt) facilitates standardization, but only caters for the most basic use cases.

To solve this, we have developed **a template GitHub repository for standardizing thematic species checklist data to Darwin Core using R**. This checklist recipe contains all the ingredients to make your data standardization open, repeatable, customizable and documented. The core functionality is an [[R Markdown]] file that makes use of the widely adopted [[tidyverse R packages|Tidyverse functions]] to automatically transform a [[source data file|Source data]] to a [[Darwin Core checklist|Darwin Core data]]. Any user with a basic knowledge of R can customize the code to their own needs and explain specific data mapping decisions. In combination this makes the standardization process repeatable and transparent.

Our recipe is based on experience we gained by publishing checklist data for the [TrIAS project](http://trias-project.be/). We hope it helps you standardize and publish your own checklist. Happy cooking!

### ☞ [[Getting started]] 

## Related material

- [Introduction video](https://www.youtube.com/watch?v=9PyNIUeAsqM) created for the [2018 Ebbe Nielsen Challenge](https://www.gbif.org/news/1GQURfK5jS4Iq4O06Y0EK4/2018-gbif-ebbe-nielsen-challenge-seeks-open-data-innovations-for-biodiversity).
- [Announcement](https://www.gbif.org/news/4TuHBNfycgO4GEMOKkMi4u/six-winners-top-the-2018-ebbe-nielsen-challenge) of the checklist recipe **winning the 2018 Ebbe Nielsen Challenge**.
- [Blog post](https://ropensci.org/blog/2018/11/20/checklist-recipe/) written for the rOpenSci blog, highlighting some of the techniques and tools we used for the recipe.

## Citation

> Reyserhove L, Oldoni D, Desmet P (2018) Checklist recipe: a template for reproducible standardization of species checklist data. https://github.com/trias-project/checklist-recipe/wiki

## License

Content in this wiki is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).