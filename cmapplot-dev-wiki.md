Welcome to the **cmapplot** package wiki! Members of the cmapplot dev team use this wiki to store useful guidance and frameworks for development.

## Semantic versioning, cmapplot style
Adopted from Noel's comment [here](https://github.com/CMAP-REPOS/cmapplot/pull/100#issuecomment-740204189):
* Major release (e.g. v2.0.0): reserved for when truly major changes are introduced, especially if they cause compatibility issues with older versions (i.e. the same code would produce different results with the two versions, or old code would no longer work). I'm not sure cmapplot will ever get to this point, unless we decide to expand it to include mapping functionality.
* Minor release (e.g. v1.1.0): used to indicate significant new functionality. For cmapplot, I think this would be appropriate if we add a set of new geoms, for example. I think this would also be appropriate for changes to the CMAP design guidelines, where we need to overhaul the appearance of our plots.
* Patch release (e.g. v1.0.1): bug fixes and minor new functionality. Essentially any new published version of the code that doesn't warrant a minor or major release number.

## Other/older resources
### General R coding guidelines/resources

* [`tidyverse` style guide](https://style.tidyverse.org/index.html)
* [R Markdown: The Definitive Guide](https://bookdown.org/yihui/rmarkdown) book -- generate HTML/PDF/markdown/etc. files with R code
* [R Packages](https://r-pkgs.org) book -- a full workflow for creating, testing, sharing and maintaining an R package
* [`pkgdown`](https://pkgdown.r-lib.org/index.html) -- automatically generate a documentation website from an R package


### Models/examples to borrow from, and platforms to build on:
Goal of this project is to create something like the BBC has: https://bbc.github.io/rcookbook/ ([package code](https://github.com/bbc/bbplot))

Another package including themes, color palettes, etc.: https://easystats.github.io/see/ (and the [actual code](https://github.com/easystats/see))

Useful package may be ggthemr: https://www.shanelynn.ie/themes-and-colours-for-r-ggplots-with-ggthemr/
