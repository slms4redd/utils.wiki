
## 27-04-2015 - The work on this proposal has been stopped since it's not clear if SLMS team has to work on it.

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
The Vietnam statistics requirements need for the implementation of 2 new major portal features:

1. Compute the statistics on an existing PostGIS database where the data are already stored, The layers can be accessed through **WFS protocol** and **JDBC direct connection**

1. The implementation of a **Forest Matrix Change** described [here](https://github.com/slms4redd/utils/wiki/Forest-Change-Matrix)

Proposal
--------

The point **1** can be addressed following 2 different approaches: 

1. performing a **rasterization** of the available data and then compute statistics on the produced raster

2. working directly on the 


Feedback
--------

Backwards Compatibility
-----------------------

Voting
------