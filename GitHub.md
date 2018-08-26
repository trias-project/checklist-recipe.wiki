## Introduction

You have likely started to change the content of this repository in order to use it for mapping your own checklist. Saving the changes on your computer is important but unfortunately will not change the content of the GitHub repository online. All what you need is to _commit_ and _push_ the changes via `git` pane in RStudio. In this page you will learn shortly how to do it.

## Commit your changes

All changes to the original repository are listed in the `git` pane. In the example below the input checklist `my_checklist.xlsx` in `data/raw` has been added and the mapping file `dwc_mapping.Rmd` in `src` has been modified.

[Add image git_step1.png](<a data-flickr-embed="true"  href="https://www.flickr.com/photos/damiano-oldoni/9786060525/in/dateposted-public/" title="IDEA sensors"><img src="https://farm8.staticflickr.com/7375/9786060525_6273c7789b_b.jpg" width="1024" height="372" alt="IDEA sensors"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>)

It is strongly suggested to commit often and make sure each commit links to a specific change/problem. In our example, we make two commits: one for adding the checklist file, one for modifying the Darwin Core mapping.

### Add new file 

1. Stage the new file with checkbox and click `Commit`.

[Add image git_step2.png]

2. Add a commit message and click `Commit`. The commit message is composed of a title and an optional description, divided by an empty line.

[Add image git_step3.png]

### Change existing file

3. Stage the changed file and click `Commit`.

[Add image git_step4.png]

4. Add a commit message and click `Commit`.

[Add image git_step5.png]

## Push the changes to GitHub

Our changes are still saved locally: they are not visible on GitHub! We have to `push` our changes to GitHub. To do so, click `Push` in the `git` pane.

[Add image git_step6.png]

A pop-up window appears showing the message from `git`.

[Add image git_step7.png]

Close it and go to your repository on GitHub to verify everything is updated. You set up the very first steps in the world of version control. We maintained it expressly basic. To know more, we suggest [this introduction to Git and how to use it with RStudio](https://r-bio.github.io/intro-git-rstudio/).