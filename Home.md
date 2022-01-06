# Welcome to the pkwscraper wiki!

Here are the main project information.

***

# Requirements

Let us collect some requirements. I choose the hierarchical requirement-like list of statements above user-stories, as a try for a traditional approach and train analytical skills. The list is flexible - it both acts like a todo-list and the analysis of requirements to break them into doable small tasks.

## Top level:

* **R-01** must collect election data in Poland from the Internet
* **R-02** must preprocess raw data to easily accessible form
* **R-03** must make plots with geographical areas, colored in a way to represent election results
* **R-04** must provide API for users to make visualizations with custom operations on values
* **R-05** must work in human scale time
* **R-06** must be developed in form of Python module or package
* **R-07** must be designed to be easily extensible for future elections and PKW websites/API design


## Intermediate level:

* **R-01.1** data must contain all information about given votes, turn-out, all-level administration areas with its geographical shape, committees, candidates and given mandates
* **R-01.2** data in most raw form must be stored
* **R-01.3** should differentiate between different kind of elections and year of elections; must at least 

===
* **R-02.1** preprocessed data must be stored in locally hosted DB
* **R-02.2** data bases should be arranged hierarchically, first level corresponds to the electing body name, the second corresponds to the year of elections; there may be arranged in single database if it is justified by computational efficiency

===
* **R-03.1** must offer a choice of sub-area to be visualized (for example single voivodship/constituency/disctric/commune)
* **R-03.2** must offer a choice of level of granularity in plot (whole country/voivodships/constituencies/districts/communes)
* **R-03.3** must have the possibility to set custom colormap
* **R-03.4** must provide abbility to scale all values for whole visualization to (0,1) range

===
* **R-04.1** call to main module functionality must take arguments: territorial unit to visualize, granularity level, function to compute values, colormap, title of plot
* **R-04.2** API must offer abillity to write functions that allows custom operations on data for single territorial unit (for example returning a median, a number of polling ares where number of votes is a prime number, and so on...)
* **R-04.3** API must provide Colormap class to define custom colormap

===
* **R-05.1** run of whole program with empty cache and data must not exceed few hours (2 hours); it would be nice to be less than 5 minutes
* **R-05.2** making single visualization must not exceed few minutes (10 minutes); it would be nice to be less than 1 second

===
* **R-06.1** must cointain classes for data processing and functions for running specific stages of data collecting and processing
* **R-06.2** public classes and functions must be possible to import from the module
* **R-06.3** python files containing main functions running stages of data processing must be possible to run as scripts

===
* **R-07.1** must deal with differences between data from different years of elections and write data in same DB arrangement

## Detailed level:

* **R-04.2.1** the function's argument must be table data for given territorial unit (slice of whole DB)
* **R-04.2.2** user defined function to compute values must return numerical value that will be mapped to color by colormap
* **R-04.2.3** the function may support returning vector of values to be mapped by multidimensional colormap
<br>

* **R-04.3.1** Colormap must be class containing RGB colors assigned to some levels of values
* **R-04.3.2** Colormap must interpolate colors between threshold values
* **R-04.3.3** Colormap may support multidimensional values (vectors)

===
* **R-05.1.1** must cache the downloadable data ([issue #2](https://github.com/msmiglo/pkwscraper/issues/2))

***





