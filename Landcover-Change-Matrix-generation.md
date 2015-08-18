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

* The implementation of a process which compute a **LandUse Change Matrix** ( described [here](https://github.com/slms4redd/utils/wiki/Forest-Change-Matrix) ) aggregating the data using the **country** and **provinces** classificators.

In the rest of this document the acronym **LUCM** will be used for a single computation of the **L**and**U**se **C**hange **M**atrix using a classificator and a single year.

Will be used **LUCMs** to indicate a set of **LUCM** calculate on a different combination of classificators and years.

Input dataset
-------------

Two datasets from different sources

* The **NFI** dataset
A Raster timeseries, representing the Vietnam landuse, country based.
At the moment **4** time istances are available: 1995, 2000, 2005, 2010.
**NB** It's still not clear if the spatial resolution is 30m or 100m

* The NFIS dataset 
The *NFI* dataset, a mixed set of **shapefiles** and **mapinfo** files, representing the Vietnam landuse in 2015, Provinces based.
At the moment only the Backan province is available, data for other countries will be produced through next year (2016)

* NFI and NFIS datasets **CRS** is **VN2000**

Requirements
------------

Starting from the Input dataset described above the process will have to create a LUCM:

* For each of the Vietnam provinces and for the whole country.
* For each of the combination between the 2015 NFIS and the NFI data for all of the available years 1995, 2000, 2005, 2010

in total the process will compute 

[ ``NUM_VIETNAM_PROV(NFI)`` * ``( NUM_VIETNAM_PROV(JICA) * NUM_JICA_YEARS )`` ] + 

[ ``1 * NUM_JICA_YEARS`` ]


different matrices.

Compute LUCM: Raster or Vector?
------------------------------------

* **Raster approach** the statistics are computed using a java raster algebra engine. *Pros*: most of the SLMS statistic engine can be reused; No relevant performance issues; *Cons*: The original input dataset requires a rasterization that could introduce an offset with the other official data results.

* **R2** Compute Raster Statistics using the geotools Correlation Matrix process. Fastest solution in terms of performances but requires more work to be integrated in the SLMS portal

Integration with the SLMS portal
--------------------------------

###Output interface - web dissemination of the LUCMs

All the the generated LUCMs will be stored in a geostore instances.
Geostore is a core component of the SLMS platform, see the details [here](https://github.com/geosolutions-it/geostore/wiki).

GeoStore provides a REST interface in order to save and search Resources, the GeoStore requests and WMS (GeoServer) request which the client side of the portal have to perform are described in [this](https://github.com/slms4redd/utils/wiki/Vietnam-Landuse-Change-Matrix---Client-side-data-retrieval) document.