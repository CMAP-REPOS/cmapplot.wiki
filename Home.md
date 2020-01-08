Welcome to the CMAP-R-Cookbook project wiki!
There is also a Microsoft Teams page for this project for CMAP staff. 

_See table of contents on the right for sub-pages of this wiki!_

### General R coding guidelines

* [The tidyverse style guide](https://style.tidyverse.org/index.html)
* [R Packages](https://r-pkgs.org/) book -- a full workflow for creating, testing, sharing and maintaining an R package


### Models/examples to borrow from, and platforms to build on:
Goal of this project is to create something like the BBC has: https://bbc.github.io/rcookbook/ ([package code](https://github.com/bbc/bbplot))

Another package including themes, color palettes, etc.: https://easystats.github.io/see/ (and the [actual code](https://github.com/easystats/see))

Useful package may be ggthemr: https://www.shanelynn.ie/themes-and-colours-for-r-ggplots-with-ggthemr/


### Representing recessions on time series graphs
This would be a cool goal. There's some sample code on the BLS API package page that seems to make this pretty easy. 
 https://github.com/mikeasilva/blsAPI

```
## Beginning and end dates for the Great Recession (used in shaded area)
gr.start <- as.POSIXct(strptime('1December2007', '%d%B%Y'))
gr.end <- as.POSIXct(strptime('1June2009', '%d%B%Y'))

## Plot the data
ggplot(df) + 
    geom_rect(aes(xmin = gr.start, xmax = gr.end, ymin = -Inf, ymax = Inf), alpha = 0.4, fill="#DDDDDD") + 
    geom_line(aes(date, unemployment.rate*100)) + ylab('Percent of labor force')  + 
    xlab('Great Recession shaded in gray') + 
    ggtitle('Unemployment Rate for Manhattan, NY (Jan 2007 to Dec 2010)') + 
    theme_bw()
```
