## Introduction

You have likely started to change the content of this repository in order to use it for mapping your own checklist. Saving the changes on your computer is important but unfortunately will not change the content of the GitHub repository online. All what you need is to _commit_ and _push_ the changes via `git` pane in RStudio. In this page you will learn shortly how to do it.

## Commit your changes

All changes to the original repository are listed in the `git` pane. In the example below the input checklist `my_checklist.xlsx` in `data/raw` has been added and the mapping file `dwc_mapping.Rmd` in `src` has been modified.

![image_it_step1.png](https://farm2.staticflickr.com/1880/42463365410_6202e346e9_z.jpg)

It is strongly suggested to commit often and make sure each commit links to a specific change/problem. In our example, we make two commits: one for adding the checklist file, one for modifying the Darwin Core mapping.

### Add new file 

1. Stage the new file with checkbox and click `Commit`.

    ![Add image git_step2.png](https://farm2.staticflickr.com/1888/44271251591_34c74e8ef7_z.jpg)

2. Add a commit message and click `Commit`. The commit message is composed of a title and an optional description, divided by an empty line.

    ![Add image git_step3.png](https://farm2.staticflickr.com/1859/42463365620_55811c7d16_z.jpg)

### Change existing file

1. Stage the changed file and click `Commit`.

    ![Add image git_step4.png](https://farm2.staticflickr.com/1851/42463365730_ed925b7beb_z.jpg)

2. Add a commit message and click `Commit`.

    ![Add image git_step5.png](https://farm2.staticflickr.com/1850/42463366240_4c39feedd0_z.jpg)

## Push the changes to GitHub

Our changes are still saved locally: they are not visible on GitHub! We have to `push` our changes to GitHub. To do so, click `Push` in the `git` pane.

![Add image git_step6.png](https://farm2.staticflickr.com/1846/42463366490_78898b8ffc_z.jpg)

A pop-up window appears showing the message from `git`.

![Add image git_step7.png](https://farm2.staticflickr.com/1854/44271252551_c7d5bc6022_z.jpg)

Close it and go to your repository on GitHub to verify everything is updated. You set up the very first steps in the world of version control. We maintained it expressly basic. To know more, we suggest [this introduction to Git and how to use it with RStudio](https://r-bio.github.io/intro-git-rstudio/).