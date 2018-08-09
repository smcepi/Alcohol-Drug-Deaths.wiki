R markdown is a file type used in R studio that is similar to a do-file in Stata. To use R Markdown, you must have R Studio. R Studio is free and instructions for downloading it are [here](https://www.rstudio.com/products/rstudio/download/).

Getting R Studio
-----
Once you have R Studio, go to File > New File > R Markdown. Give the document a name and click OK. Once you've read the text starting at line 12 (## R Markdown), delete it and paste in the code from any of the R files on this site. 

Running the code
-----
The code is divided into chunks. You can run the code couple ways:

* click the green triangle (or play button) at the far right of the line that starts with ```{r}
 * this runs all of the code in a given chunk at once
* you can run multiple chunks or single lines of code by highlighting the code and clicking ALT + ENTER

Syntax
-----
* a # in front of a line means R doesn't read the line. Comment lines start with a #
* the '<-' and '=' operators are used to create objects. The two symbols can be used interchangeably
* to get more information about a given function, just type a ? before it in the command line (ex: ?paste)

More resources at [CRAN-R project](https://cran.r-project.org/doc/contrib/Paradis-rdebuts_en.pdf)