Overview
--------

#### Proposed By
Damiano Giampaoli

#### Assigned to Release
Vietnam SLMS official release

#### State
* [ ] Draft
* [ ] Under Discussion
* [ ] Accepted
* [x] Rejected

### August2015: rejected motivations:
#####This proposal has been rejected and substituted wit a new one after a deeper understanding of the requirements and the datasets available.

> The quoted text in the rest of this document represents the old requirements have been changed.
>
> *In italic is reported a description of the requirement change.*

Read [this documents](https://github.com/slms4redd/utils/wiki/Landcover-Change-Matrix-generation) as the new proposal.

Motivation
----------
The Vietnam statistics requirements need for the implementation of a new major [SLMS](http://slms4redd.org/) feature:

* The implementation of a process which compute a **LandUse Change Matrix** ( described [here](https://github.com/slms4redd/utils/wiki/Forest-Change-Matrix) ) aggregating the data by 3 kind of classificators: **country**, **provinces** and 

> **ecoregion zones**.
*August2015 ecoregion zones are not necessary anymore*

In the rest of this document the acronym **LUCM** will be used for a single computation of the **L**and**U**se **C**hange **M**atrix using a classificator and a single year.

Will be used **LUCMs** to indicate a set of **LUCM** calculate on a different combination of classificators and years.

Input dataset
-------------

The inputs of the process come from 2 different organizations:

> * The [JICA](http://www.jica.go.jp/english/) dataset
>   A set of **shapefiles**, one for each year available, representing the Vietnam landuse, country based.
>   At the moment **5** shapefiles are available for the years: 1990(?), 1995, 2000, 2005, 2010.
>
>**No** * , the dataset is called **NFI** and is provided already rasterized. In case of an update of one of them (but it shouldn't never happens) the raster will be replaced manually and all the statistics recomputed using the provided GUI facilities. The years are 1995, 2000, 2005, 2010*

|
>* The NFI dataset provided by the [Ministry of Agricolture and Rural Development (http://www.mard.gov.vn/en/Pages/default.aspx).
>
>
>* The *NFI* dataset, a mixed set of **shapefiles** and **mapinfo** files, representing the Vietnam landuse in 2015, Provinces based. 
>*At the moment **59** shapefiles/mapinfo are available, one for each province.
>
> **NFIS** not NFI, that is the name of the previous dataset
>
>  **No** *Only two (August2015) are available: Backan e HaTinh (but HaTinh data seems still not complete)*

* JICA and NFIS datasets **CRS** is **VN2000**

> * The original imagery from which this landcovers have been has a spatial resolution of 30 meters. This must > be take into account in order to properly perform a rasterization.
> The rasters provided have a spatial resolution of 100 meters

Requirements
------------

Starting from the Input dataset described above the process will have to create a LUCM:

* For each of the Vietnam provinces, ecoregions and country levels.
* For each of the combination between the 2015 NFIS and the JICA data for all of the available years 1990(?), 1995, 2000, 2005, 2010

in total the process will compute 

[ ``NUM_VIETNAM_PROV(NFI)`` * ``( NUM_VIETNAM_PROV(JICA) * NUM_JICA_YEARS )`` ] + 

[ ``NUM_VIETNAM_ECOREG(NFI)`` * ``( NUM_VIETNAM_ECOREG(JICA) * NUM_JICA_YEARS )`` ] + 

[ ``1 * NUM_JICA_YEARS`` ]


different matrices.

Compute LUCM: Raster or Vector?
------------------------------------

Each single LUCM can be computed using a **raster approach** or a **vector approach**. 

* **Raster approach** the statistics are computed using a java raster algebra engine. *Pros*: most of the SLMS statistic engine can be reused; No relevant performance issues; *Cons*: The original input dataset requires a rasterization that could introduce an offset with the other official data results.


* **Vector approach** the statistics are computed performing topological and geometrical computations using the input features of the vector inputs datasets. *Pros*: harmonized computation method with the existing Vietnam forest statistics *Cons*: An integration with the SLMS engine is required at least to provide GUI to control the execution and the configuration of the process; performance issues can be relevant.

The Process
-----------

The process is subdivided in 2 different stages, this give more flexibility to the process in case of need for data update / reprocessing:

* Each single matrix can be computed/recomputed independently by the other keeping track of the number of recomputation and last update date.

* If rasterization is needed the raster artifacts can be easily reused

The diagrams below can be shown [here](https://docs.google.com/drawings/d/1xMMJO_g32XNFsvccrwUK8pLZnKNmIaNZ1EUHIk8UOHk/edit) for a better visualization.

![Step 1- Data Import / Update](https://raw.githubusercontent.com/wiki/slms4redd/utils/img/change_matrix/step1_LUCM.png)

* **The first stage** is related to the import of the input data (shapefile or mapinfo) into a PostGIS database, in this stage some more attributes will be added to the features in order to simplify the following steps.

***

![Step 2 - Landuse Change Matrix computation](https://raw.githubusercontent.com/wiki/slms4redd/utils/img/change_matrix/step2_LUCM.png)

* **The second stage** will compute the statistics using the data previously stored in the PostGIS instance

The diagram above shows both the Raster and Vector approaches, suggesting 2 different implementation for each of the approach:

* **R1** Compute Raster Statistics using the [SLMS portal statistic engine](https://github.com/slms4redd/utils/tree/master/appstats). Fastest solution in terms of developments, most of the code Reuse the existing SLMS platform software.

* **R2** Compute Raster Statistics using the geotools Correlation Matrix process. Fastest solution in terms of performances but requires more work to be integrated in the SLMS portal

> ERROR: we are refferring here to the [jai-ext ChangeMatrix process](https://github.com/geosolutions-it/jai-ext)

* **V1** Compute Vector Statistics using [this](https://github.com/geotools/geotools/blob/83e50a7ca63f11227d5840463c105ddf6a44330a/modules/unsupported/process-feature/src/main/java/org/geotools/process/vector/IntersectionFeatureCollection.java) geotools vector process in a same way as done [in this](https://github.com/openfigis/figis-geobatch/blob/master/main/geobatch/ie-actions/intersection/src/main/java/it/geosolutions/geobatch/figis/intersection/IntersectionAction.java) fishery project: Slowest solutions in term of performances, a good codebase available to start the developments, require an integration in the SLMS system similar to R2

* **V2** Compute Vector Statistics using Low level PostGIS functions: Fastest solutions in term of performances, NO good codebase available to start the developments, production of data-specific software more difficult to reuse than a pure java approach.

**Important**
`August2015: since NFI dataset is provided as a Raster timeseries the **R2** solution seems to be the best option.`

Integration with the SLMS portal
--------------------------------

**Work In Progress**

Once the statistics computation approach will be decided this chapter will explain how to integrate this new process in the existing SLMS batch import system.

###Output interface - web dissemination of the LUCMs

All the the generated LUCMs will be stored in a geostore instances.
Geostore is a core component of the SLMS platform, see the details [here](https://github.com/geosolutions-it/geostore/wiki).

GeoStore provides a REST interface in order to save and search Resources, the GeoStore requests and WMS (GeoServer) request which the client side of the portal have to perform are described in [this](https://github.com/slms4redd/utils/wiki/Vietnam-Landuse-Change-Matrix---Client-side-data-retrieval) document.