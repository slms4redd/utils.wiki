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

We have 2 dataset, coming from different sources, having the same **CRS** = **VN2000**

* The **NFI** dataset
A Raster timeseries, representing the Vietnam landuse, country based.
At the moment **4** time istances are available: 1995, 2000, 2005, 2010.

**NB** It's still not clear if the spatial resolution is 30m or 100m

* The **NFIS** dataset 
The *NFI* dataset, a mixed set of **shapefiles** and **mapinfo** files, representing the Vietnam landuse in 2015, Provinces based.
At the moment only the Backan province is available, data for other countries will be produced through next year (2016)

The NFIS provinces shapefiles can be found on the [Vietnam forest data sharing system website](http://maps.vnforest.gov.vn/) and the new data will be relased using this platform

![Forestry Data Sharing System](https://raw.githubusercontent.com/wiki/slms4redd/utils/img/ForestryDataSharingSystem.png)

*Search on http://maps.vnforest.gov.vn/ the province shapefiles using the keyword* **nfis** *or* **NFIS**

Requirements
------------

Starting from the Input dataset described above the process will have to create a LUCM:

* For each of the Vietnam provinces and for the whole country.
* For each of the combination between the 2015 NFIS and the NFI data for all of the available years 1995, 2000, 2005, 2010

in total the process will compute 

[ ``NUM_VIETNAM_PROV(NFI)`` * ``( NUM_VIETNAM_PROV(JICA) * NUM_JICA_YEARS )`` ] + 

[ ``1 * NUM_JICA_YEARS`` ]

different matrices.

Compute LUCM: Raster approach
------------------------------------

Since most of the data involved is provided in a raster format (GeoTiff) has been decided to rasterize the NFI dataset and compute the statistics using a image processing approach similar to the one adopted in the existing zonal statistics.

The (jai-ext)[https://github.com/geosolutions-it/jai-ext] library offers a ChangeMatrix operator that fits the VietnamSLMS requirements.

The Process
-----------

The process is subdivided in 2 different stages, this give more flexibility to the process in case of need for data update / reprocessing:

![Step 1- Data Import / Update](https://raw.githubusercontent.com/wiki/slms4redd/utils/img/NFI_ingestion.png)

* **The first stage** is related to the import of the **NFIS** dataset (shapefile or mapinfo) into a PostGIS database, in this stage some more attributes will be added to the features in order to simplify the following steps.

The **NFI** is imported using the SLMS standard Timeseries ingestion flow.

***

![Step 2 - Landuse Change Matrix computation](https://raw.githubusercontent.com/wiki/slms4redd/utils/img/change_matrix/LUCM_computation-August2015.png)

* **The second stage** will compute the statistics. 

The **Change Matrix Processing** step will be implemented using an ad-hoc JAI operator called ChangeMatrix.
The JAI library, **J**ava **A**dvanced **I**magining ([wikpedia link](https://en.wikipedia.org/wiki/Java_Advanced_Imaging)) is a high performance Raster image processing library that is used also by [geoserver for its raster processing](http://docs.geoserver.org/stable/en/user/webadmin/server/JAI.html). 

It is geospatial unaware and it compute the processing in the raster area.
The ChangeMatrix component implemented in the project [JAI-ext](https://github.com/geosolutions-it/jai-ext) compute exactly, in a generic way, the LandCoverChangeMatrix as required by the VietnamSLMS platform.

Integration with the SLMS portal
--------------------------------

###Output interface - web dissemination of the LUCMs

All the the generated LUCMs will be stored in a geostore instances.
Geostore is a core component of the SLMS platform, see the details [here](https://github.com/geosolutions-it/geostore/wiki).

GeoStore provides a REST interface in order to save and search Resources, the GeoStore requests and WMS (GeoServer) request which the client side of the portal have to perform are described in [this](https://github.com/slms4redd/utils/wiki/Vietnam-Landuse-Change-Matrix---Client-side-data-retrieval) document.