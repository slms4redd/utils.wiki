Overview
--------

#### Proposed By
Damiano Giampaoli

#### Assigned to Release
Vietnam SLMS official release

#### State
* [ ] Draft
* [x] Under Discussion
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

* JICA and NFIS datasets **CRS** is **VN2000**

* The original imagery from which this landcovers have been has a spatial resolution of 30 meters. This must be take into account in order to properly perform a rasterization.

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

https://docs.google.com/drawings/d/1xMMJO_g32XNFsvccrwUK8pLZnKNmIaNZ1EUHIk8UOHk/edit

The process is subdivided in 2 stages

1. The first stage is related to the import of the input data (shapefile or mapinfo) into a PostGIS database, in this stage some more attributes will be added to the features in order to simplify the following steps.

2. The second will compute the statistics using the data previously stored in the PostGIS instance

This approach give more flexibility to the process in case of need for data update / reprocessing:

* Each single matrix can be computed/recomputed independently by the other keeping track of the number of recomputation and last update date.

* If rasterization is needed the raster artifacts can be easily reused



Integration with the SLMS portal
--------------------------------

This chapter explains how to integrate this new process in the existing SLMS system batch import system.

**To Be Done**

Feedback
--------


Voting
------

Damiano Giampaoli

Gael Sola

Cosimo Togna