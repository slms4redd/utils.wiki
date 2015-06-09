Overview
--------

#### Proposed By
Damiano Giampaoli

#### Assigned to Release
Vietnam SLMS official release

#### State
* [x] Draft
* [ ] Under Discussion
* [ ] Accepted
* [ ] Rejected

Motivation
----------
The Vietnam statistics requirements need for the implementation of a new major [SLMS](http://slms4redd.org/) feature:

* The implementation of a process which compute a **Forest Matrix Change** ( described [here](https://github.com/slms4redd/utils/wiki/Forest-Change-Matrix) )

Input dataset
-------------

The inputs of the process come from 2 different organizations:

* The [JICA](http://www.jica.go.jp/english/) dataset
  A set of **shapefiles**, one for each year available, representing the Vietnam landuse, country based.
  At the moment **5** shapefiles are available for the years: 1990, 1995, 2000, 2005, 2010.

* The [NFIS](https://ca.nfis.org/index_eng.html) dataset
  A mixed set of **shapefiles** and **mapinfo** files, representing the Vietnam landuse in 2015, Provinces   based.
  At the moment **59** shapefiles/mapinfo are available, one for each province.

1. **QUESTION**: WHICH IS THE ORIGINAL SRS OF THIS DATASET?

2. **QUESTION**: WHICH IS THE ATTRIBUTES SCHEMA OF THESE FILES?

3. **QUESTION**: IN CASE OF RASTERIZATION, WHICH SPATIAL RESOLUTION MUST BE USED? ARE THERE INFORMATION ABOUT THE SPATIAL RESOLUTIONS OF THE ORIGINAL RASTER DATASET USED?

Requirements
------------

The Land 

The Process
-----------

See the [process diagram on google docs](https://docs.google.com/drawings/d/1xMMJO_g32XNFsvccrwUK8pLZnKNmIaNZ1EUHIk8UOHk/edit), comments are welcomed.

**TODO: report the diagram directly in this wiki once the process steps are agreed.**

Feedback
--------

Backwards Compatibility
-----------------------

TBD

Voting
------
Damiano Giampaoli
Gael Sola
Cosimo Togna