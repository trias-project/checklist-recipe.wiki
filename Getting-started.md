So you want to use the _Checklist recipe_ to kickstart your own checklist Darwin Core mapping? Awesome! This page has all the information to get you started. To learn more about the concepts of the recipe, browse the other sections of the wiki.

## The workflow

The basic idea behind the Checklist recipe is:

> source data → Darwin Core mapping script → generated Darwin Core files

By changing the source data and/or the mapping script, you can alter the generated Darwin Core files. The main advantage is **repeatability**: once you have done the mapping, you don't have to start from scratch if your source data has been updated. You just run the mapping script again (with a little tweak here and there) and upload the generated files to a GBIF Integrated Publishing Toolkit for publication. And by having a mapping script, your mapping is also **documented**.

To know which files to adapt, you need to understand the structure of the recipe.

## Structure

The structure of the recipe is based on [Cookiecutter Data Science](http://drivendata.github.io/cookiecutter-data-science/). Files and directories indicated with `GENERATED` should not be edited manually.

```
├── README.md              : Description of this repository
├── LICENSE                : Repository license
├── checklist-recipe.Rproj : RStudio project file
├── .gitignore             : Files and directories to be ignored by git
│
├── data
│   ├── raw                : Source data, input for mapping script
│   └── processed          : Darwin Core output of mapping script GENERATED
│
├── docs                   : Repository website GENERATED
│
└── src
    ├── dwc_mapping.Rmd    : Darwin Core mapping script, core functionality of this repository
    ├── _site.yml          : Settings to build website in /docs
    └── index.Rmd          : Template for website homepage
```

### Files for the workflow

The recipe has a functional workflow out of the box:

> `data/raw/checklist.xlsx` → `src/dwc_mapping.Rmd` → `data/processed/taxon.csv` & `data/processed/distribution.csv`

* `checklist.xlsx` contains some dummy source data to show the functionality of the workflow. It will only be useful if you update it with your own data or replace it with another file (Excel or other). Note that updating or replacing the source data (file) will have consequences for the `dwc_mapping.Rmd` script: both are closely interlinked. See [[source data]].
* `dwc_mapping.Rmd` contains functional mapping code, but the output files `data/processed/taxon.csv` & `data/processed/distribution.csv` are mostly nonsense. Only by adapting the mapping script you will get proper Darwin Core files. See [[R Markdown]].

### Files for GitHub

The files `README.md`, `LICENSE` and `.gitignore` are used for versioning and to have a proper repository on GitHub. Open the Markdown file `README.md` in RStudio or another text editor to see the hidden instructions on how to adapt it for _your_ checklist.

If you are not planning to make your checklist mapping available on [[GitHub]] (which would be a pity), you can delete these files.

### Files for the website

The files `src/_site.yml`, `src/index.Rmd` and the directory `docs` are used to transform your `README.md` and mapping script into a RMarkdown website that can be hosted on GitHub, like [this one](https://trias-project.github.io/alien-fishes-checklist/). This is a bit more advanced, but you can get started with [how to generate the website](https://rmarkdown.rstudio.com/lesson-13.html) and [how to host it on GitHub](https://help.github.com/articles/configuring-a-publishing-source-for-github-pages/#publishing-your-github-pages-site-from-a-docs-folder-on-your-master-branch).

If you are not planning to create a website, you can delete these files.

## Setup

Convinced? Here's how to setup the recipe on your computer.

## What you need first

- **GitHub account**: [create one](https://github.com) if don't have one yet
- **RStudio**: [download](https://www.rstudio.com/products/rstudio/download/#download) and install it on your computer
- **git**: [install and use it with RStudio](https://jennybc.github.io/2014-05-12-ubc/ubc-r/session03_git.html)

### Create your checklist repository

1. Go to <https://classroom.github.com/a/qyBa92QS> to create a repository based on the [`checklist-recipe`](https://github.com/trias-project/checklist-recipe).

    Note: Although the repository will be created under the organization [trias-project](https://github.com/trias-project), you will have full admin rights to it. That means you will be able to [transfer](https://help.github.com/articles/transferring-a-repository-owned-by-your-personal-account/#transferring-a-repository-to-another-user-account-or-to-an-organization) it to your own GitHub account if you want.

2. Once done, copy the URL of your repository, e.g. `https://github.com/trias-project/checklist-peterdesmet`

### Download and open your repository in RStudio

1. Open RStudio on your computer
2. From the menu, go to `File > New Project...`
3. Choose `Version Control > Git`
4. Fill out:
    - `Repository URL`: paste your URL
    - `Project directory name`: type `checklist-recipe`
    - `Create project as subdirectory of`: browse to where you want to download your repository
5. And `Create Project`

Note: to later open the project in RStudio, browse to the repository directory on your computer and open `checklist-recipe.Rproj`.

### Run code

1. You will use a number of R packages, which you will need to install first. Copy/paste the following in your R Studio Console:

    ```r
    install.packages(c("tidyverse", "magrittr", "here", "janitor", "readxl", "digest", "rgbif"))
    ```

   Note: if you get a `Updating Loaded Packages` warning, click `No` to not restart the R session.

2. Then in `Files` pane, go to `src` directory and open `dwc_mapping.Rmd`
3. In the header menu of the open file, click `Run > Run All` to run the mapping code.

    ![RMarkdown_run_all](https://farm2.staticflickr.com/1863/30422108388_c0f7fc7835_z.jpg)

If the script was able to run without problems, you are all set! 🎉 Nothing has changed in the output data though (you just overwrote it with the same data), because neither the [[script|R Markdown]] or [[source data]] were adapted. To understand the basics and the different sections of the mapping script, take a look at the other sections of this wiki.

Happy cooking!