### Project maintenance

1. [Build and modules import](https://github.com/slms4redd/utils/wiki/How-to-build-and-import-SLMS-Utils)

### Module **AppStats**

1. [Overview](https://github.com/slms4redd/utils/wiki/SLMS-Stats-and-Charts-system-overview)
1. [General concepts](https://github.com/slms4redd/utils/wiki/Statistics-General-Concepts)
1. [The statistic document](https://github.com/slms4redd/utils/wiki/The-Statistics-document)
1. [Technology stack](https://github.com/slms4redd/utils/wiki/Statistics-technology-stack)

#### *Land Use Change Matrix - Vietnam Documentation*

The requirements for the VietnamSLMS include the periodic computation of a [LandUse Change Matrix](https://github.com/slms4redd/utils/wiki/Forest-Change-Matrix) (originally called Forest-Change-Matrix)
Since this process is useful also for other countries the following country specific documents will become the generic documentation of a statistical portal feature.

The current (August 2015) statistic system is designed to support only Zonal statistics, a **LUCM** requires some more developments. The approaches identified are two:

1. Hacking the existing zonal stats engine, using as a data layer one of the two time instances involved in the LUCM computation [**PRO**: less stuff to develop - **CONS**: the system "hides" an interesting functionality and it's more difficult to mantain]

2. Implement a new component specific for the LUCM computation, relying on the libraries already used, and externalize its configuration in the adminGUI. [**PRO**: system acquires an interesting new functionality to expose out-of-the-box - **CONS**: more stuff to develop]

Seems wise to go through the second option.

1. [Forest Change Matrix](https://github.com/slms4redd/utils/wiki/Forest-Change-Matrix) Definition
1. [Landcover Change Matrix generation](https://github.com/slms4redd/utils/wiki/Landcover-Change-Matrix-generation)
1. [Landcover Change Matrix generation](https://github.com/slms4redd/utils/wiki/Vietnam-Landuse-Change-Matrix-%5BREJECTED%5D) **OLD-REJECTED**
1. [Landuse Change Matrix - Client side data retrieval](https://github.com/slms4redd/utils/wiki/Vietnam-Landuse-Change-Matrix---Client-side-data-retrieval)


(Please, Keep this page in synch with the right footer)