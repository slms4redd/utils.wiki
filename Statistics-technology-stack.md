### Input types
The SLMS Statistics engine work only on Raster data.
Since the platform supports Vector timeseries layers the ingestion flow performs a rasterization of the input dataset.

### Raster algebra computation
The statistics process performs raster-algebra operations on the Data and Classification layers using the Operator **ClassifiedStats** provided by the **JAI-tools** library that is a collection of advanced **JAI** Operators

The Statistic document is used to allow the administration to generate configurations for the ClassifiedStats operation runs from a web interface.
The document also act as a facade over the ClassifiedStats operation complexity

### Resources

1. **JAI**
1. **JAI-tools**
1. **ClassifiedStats operator**