### Input types
The SLMS Statistics engine work only on Raster data.
Since the platform supports Vector timeseries layers the ingestion flow performs a rasterization of the input dataset.

### Raster algebra computation
The statistics process performs raster-algebra operations on the Data and Classification layers using the Operator **ClassifiedStats** provided by the **JAI-tools** library that is a collection of advanced **JAI** Operators

The Statistic document is used to allow the administration to generate configurations for the ClassifiedStats operation runs from a web interface.

That document act as a facade over the **ClassifiedStats** operator capabilities

### Resources

#### ClassifiedStats operator

The best resource to know how the Classified stats works is the [javadoc](https://github.com/mbedward/jaitools/blob/master/operator/classifiedstats/src/main/java/org/jaitools/media/jai/classifiedstats/ClassifiedStatsDescriptor.java) of the operator descriptor.


#### JAITools

The [JAITools project](http://jaitools.org/) is a collection of operators to the JAI built-in operators.

#### JAI

JAI stands for Java Advanced Imaging and it is an implementation of the Java2D API. This is the official [website](http://www.oracle.com/technetwork/java/javase/overview/jai-142803.html).

It is the framework which [geoserver](http://geoserver.org/) and [geotools](http://www.geotools.org/) use to manage raster data.



