Prerequisites: Installing R + RStudio
========================
Brown Institute Transparency Workshop with Harry Enten & Neil Paine of 538 (9/24/16)
--------------------

To participate in the workshop, you'll have to install some software on your computer _prior to the workshop_. It'll probably take about a half hour to get everything set up.

These instructions cover installation for Mac OS and Windows. If you're a Linux user, you have my admiration and esteem and can probably figure this out for yourself (be sure to install the plugins).

If you have any issues with this, don't hesitate to contact [David Riordan](mailto:david.riordan@columbia.edu), [Rosalie Yu](mailto:hy2514@columbia.edu), or [Michael Krisch](mkrisch@columbia.edu) for assistance.

# Overview
This tutorial will walk you through the installation of the following pieces of software:
* [The R Programming Language](https://www.r-project.org/)
* [RStudio](https://www.rstudio.com) - a powerful user interface that makes it easier to work with the R Programming Language
* The following plugins for R
    * [Tidyverse](https://cran.r-project.org/package=tidyverse) - a [whole suite of tools for R](http://multithreaded.stitchfix.com/blog/2015/03/17/grammar-of-data-science/) that do everything from give graphics a grammar (seriously), all the way to giving you tools to simplify data scraping.
    * [Clipr](https://github.com/mdlincoln/clipr) - for working with the clipboard
    * [Plotly](https://plot.ly/r/) - for working with the charting service Plotly

This will take place over 2 steps:
1. Installing R + RStudio, which is slightly different in OSX than Windows
2. Installing the plugins, which we will use RStudio for, making installation nearly identical

# Part 1 Installing R + RStudio
## For Apple Macintosh OS X
The following written instructions are from the UT Austin [Foundations of Data Analysis Course](https://courses.edx.org/courses/UTAustinX/UT.7.01x/3T2014/56c5437b88fa43cf828bff5371c6a924/). If you would prefer, MarinStatsLectures has a [video tutorial](https://www.youtube.com/watch?v=cX532N_XLIs) which covers the same material.

Once this is complete, be sure to jump ahead for instructions on installing the required plugins.
### 1.1 Install R Programming Language
1. Open an internet browser and go to www.r-project.org.
2. Click the "download R" link in the middle of the page under "Getting Started."
3. Select a CRAN location (a mirror site) and click the corresponding link.
4. Click on the "Download R for (Mac) OS X" link at the top of the page.
5. Click on the file containing the latest version of R under "Files."
6. Save the .pkg file, double-click it to open, and follow the installation instructions.

Now that R is installed, you need to download and install RStudio.

### 1.2 Install RStudio user interface
1. Go to www.rstudio.com and click on the "Download RStudio" button.
2. Click on "Download RStudio Desktop."
3. Click on the version recommended for your system, or the latest Mac version, save the .dmg file on your computer, double-click it to open, and then drag and drop it to your applications folder.

Once this is complete, be sure to jump ahead for instructions on installing the required plugins.

## For Windows
The following written instructions are from the UT Austin [Foundations of Data Analysis Course](https://courses.edx.org/courses/UTAustinX/UT.7.01x/3T2014/56c5437b88fa43cf828bff5371c6a924/). If you would prefer, OpenIntro has a particularly good [video tutorial](https://www.youtube.com/watch?v=eD07NznguA4) that covers the same instructions.

### Install R Programming Language
1. Open an internet browser and go to www.r-project.org.
2. Click the "download R" link in the middle of the page under "Getting Started."
3. Select a CRAN location (a mirror site) and click the corresponding link.  
4. Click on the "Download R for Windows" link at the top of the page.  
5. Click on the "install R for the first time" link at the top of the page.
6. Click "Download R for Windows" and save the executable file somewhere on your computer.  Run the .exe file and follow the installation instructions.  

Now that R is installed, you need to download and install RStudio.

### Install RStudio user interface
1. Go to www.rstudio.com and click on the "Download RStudio" button.
2. Click on "Download RStudio Desktop."
3. Click on the version recommended for your system, or the latest Windows version, and save the executable file.  Run the .exe file and follow the installation instructions.     

Once this is complete, be sure to jump ahead for instructions on installing the required plugins.

# For Everyone: Installing Plugins
1. Launch RStudio
2. In the top menubar click **TOOLS** -> **Install Packages**
3. type that you want to install `tidyverse, clipr, plotly`. _NOTE: Mac OSX may try to use autocorrect on these. Edit those autocorrect edits_
4. Click the **INSTALL** button and wait for all the plugins to install. Your computer will look like it's very busy. It's going to take a while (10-15 minutes) so consider making a cup of coffee.

![Installing plugins in RStudio](http://i.imgur.com/CuOJxPs.gif)