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
  At the moment **5** shapefiles are available for the years: 1990(?), 1995, 2000, 2005, 2010.

* The NFI dataset provided by the [Ministry of Agricolture and Rural Development](http://www.mard.gov.vn/en/Pages/default.aspx)
  A mixed set of **shapefiles** and **mapinfo** files, representing the Vietnam landuse in 2015, Provinces   based.
  At the moment **59** shapefiles/mapinfo are available, one for each province.

1. **QUESTION**: Which is the original SRS of these datasets?

2. **QUESTION**: Which is the attribute schema of these datasets?

3. **QUESTION**: In case a rasterization of the datasets is needed, Which spatial resolution must be used? Are there information about the spatial resolution of the original raster dataset used?

Requirements
------------

Starting from the Input dataset described above the process will have to create a set of Landuse Change matrices since we want a single matrix:

* For each of the Vietnam provinces
* For each of the combination between a 2015 NFI provinces and JICA provinces in the years 1990(?), 1995, 2000, 2005, 2010

in total the process will compute 

> **NUM_VIETNAM_PROV(NFI) * NUM_VIETNAM_PROV(JICA) * NUM_JICA_YEARS**

different matrices.

The Process
-----------

See the [process diagram on google docs](https://docs.google.com/drawings/d/1xMMJO_g32XNFsvccrwUK8pLZnKNmIaNZ1EUHIk8UOHk/edit), comments are welcomed.

**TODO: report the diagram directly in this wiki once the process steps are agreed.**

Integration with the SLMS portal
--------------------------------

This chapter explains how to integrate this new process in the existing SLMS system batch import system

Feedback
--------


Voting
------

Damiano Giampaoli

Gael Sola

Cosimo Togna