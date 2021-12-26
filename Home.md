# Welcome to the pkwscraper wiki!

Here are the main project information.

***

# Requirements

Let us collect some requirements. I choose the hierarchical requirement-like list of statements above user-stories, as a try for a traditional approach and train analytical skills. The list is flexible - it both acts like a todo-list and the analysis of requirements to break them into doable small tasks.

## Top level:

* **R-01** must download data from the Internet
* **R-02** must work in human scale time
* **R-03** must preprocess raw data to easily accessible form
* **R-04** must make plots with geographical areas colored in a way to represent election results
* **R-05** must provide API for users to write custom scripts


## Intermediate level:

* **R-01.1** data must contain all information about given votes, turn-out, all-level administration areas with its geographical shape, committees, candidates and given mandates
* **R-01.2** data in most raw form must be stored

===
* **R-02.1** run of whole program from scratch must not exceed few hours (2 hours); it would be nice to be less than 5 minutes
* **R-02.2** making single visualization must not exceed few minutes (10 minutes); it would be nice to be less than 1 second

===
* **R-03.1** preprocessed data must be stored in DB

===
* **R-04.1** must offer a choice of sub-area to be visualized (only single voivodship/constituency/disctric/commune)
* **R-04.2** must offer a choice of level of granularity in plot (whole country/voivodships/constituencies/districts/communes)
* **R-04.3** must have the possibility to set custom colormap

===
* **R-05.1** API must offer abillity to write scripts that allows custom operations on data
* **R-05.2** user must be able to write function that will have given all data for single granular unit of visualization (for example a median, a number of polling ares where number of votes is a prime number, and so on...)
* **R-05.3** user defined functions must return single value that will be represented on given unit of visualization as color
* **R-05.4** API must provide abillity to scale result within single unit of visualization to the range of other units on plot

## Detailed level:

* **R-02.1.1** must cache the downloadable data ([issue #2](https://github.com/msmiglo/pkwscraper/issues/2))

***





