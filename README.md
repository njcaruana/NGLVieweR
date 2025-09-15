<p align="center">
  <img src="man/figures/logo.png" height="150px" width="150px" align="right" alt="NGLVieweR Logo">
  <h1><strong>NGLVieweR</strong> - Visualize and interact with Protein Data Bank (PDB) and structural files in R and Shiny</h1>
</p>
<!-- badges: start -->

### [Click here](https://niels-van-der-velden.shinyapps.io/shinyNGLVieweR/) to view a Shiny application integrating most features of **NGLVieweR**.

## Description

**NGLvieweR** provides an R interface to the [NGL.js](http://nglviewer.org/ngl/api/) JavaScript library. It can be used to visualize and interact with protein data bank (PDB) and structural files in R and Shiny applications. It includes a set of API functions to manipulate the viewer after creation and makes it possible to retrieve data from the visualization into R.

**Please note:** This is a version of nveldens NGLVieweR with an updated NGL.js file due to compatibility issues with the removal of the PDB legacy files. 
This to ensure the package ShinyPDBPainter correctly works and this version of NGLvieweR will be removed once the original is updated. 


## Installation

This development version can be installed separately from [GitHub](https://github.com/) with:

``` {.r}
install.packages("remotes")
remotes::install_github("nvelden/NGLVieweR")
```


