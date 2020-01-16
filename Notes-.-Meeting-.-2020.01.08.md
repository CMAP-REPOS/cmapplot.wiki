## General
**Top priority and focus of 'CMAPplot' R package:** Charts of all types. No maps, tables, or interactive graphics...yet.

**Group organization:** Bi-weekly meetings to collaborate. All development done via Github (this project). Project designed to be a repository users can download into R. Next meeting scheduled for Tuesday, 1/21. 

## Sub-categories of proposed work:
**Colors**
* Likely built using 'scale' files 
* 'see' package likely starting point
* likely palettes include race/ethnicity, ON TO 2050 chapter palettes (although these don't need to be used any more, per Nancy), peer region palettes (CMAP region has an established blue color), some color ramps, and a selection of non-specific palettes subselected from the larger CMAP color palette in coordination with Nancy.
* Greta expressed interest in working on this

**Graphic layout**
* Built as ggplot theme(s)
* BBplot likely starting point
* includes things like fonts, object placements, axes, grid-lines, etc
* This will likely need to be multiple (or stacked) themes for each style of CMAP output: for web, word, and ppt. Specifications for each are included in the graphic design guidelines/best practices
* _Note: Nancy will be updating the graphics design guidelines best practices by Jan 17. This should be our guide._

**Outputting**
* Build a function that exports the graph in the correct format
* May need multiple versions for each style of CMAP output: web, word, ppt.
* BBplot as likely starting point

**Special projects**
* An object that automatically adds recession boxes to time series charts
* An object that automatically highlights the most recent data point on a time series chart with a dot and a data label

## Next Steps
* Noel to send primer and instructions re GitHub installation and use. Our next meeting will be a workshop on collaborative programming
> You can download the GitHub Desktop app [here](https://desktop.github.com/). You should be able to install it yourselves, without needing IT to enter an admin password.
>
> Please read [this “Git Feature Branch Workflow” page](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) – I think this will be the best workflow for this particular project. Larger and/or more formal software development project are better served by the additional complexity of the “Gitflow Workflow” (the next page on that guide), but for our purposes I think it is probably overkill.
>
> There is a lot of other useful information for beginners in that guide, beyond just workflows, that would be very useful to know if you have time to peruse it – especially the “Beginner”, “Getting Started” and the remainder of the “Collaboration” sections. I haven’t read it in detail, but it looks like a pretty light read.

* Matt to initiate discussion with Nancy about color palettes; Greta to be point person with Noel for working with Nancy to develop the palettes
* Martin, Aseal, Matt to gather basic datasets that can be used to create samples of a variety of chart types (please claim and cross out as you find them: ~~line~~, stacked/filled line, ~~bar~~, ~~stacked bar~~, grouped bar, ~~grouped and stacked bar~~, scatterplot, ~~recessions~~, other?


And someone at some point should figure out what license we should apply to this...
