## Statistics description as XML document
The statistics are defined in a single XML document so multiple software components could use it:

**GeoBatch**

GeoBatch will use the stats configuration to 

1. find out which are the fixed statistic that should be computed, 
1. how they should be computed and 
1. where the computed data has to be stored.

**Client UI**

The client will use the configuration to

1. find out which fixed statistics are available
1. find out how the statistics can be grouped
1. how to retrieve a given statistic
1. how to make a WPS request for a dynamic statistic

## A step-by-step XML explanation

All the document is wrapped between the tags

```xml
<statistics>
   <statistics>
     ...
   </statistics>
</statistics>
```

## An example of complete XML document
```xml
<statistics>
   <statistic>
      <!-- internal name, used as key -->
      <name>samplestat01</name>
      <title>Sample stat</title>
      <description>A sample test statistic</description>
      <topic>admin1</topic>
      <topic>Forest change</topic>

      <!-- the requested stats (SUM, COUNT, MIN, MAX) -->
      <stats>
         <stat>SUM</stat>
         <stat>COUNT</stat>
      </stats>

      <!-- The name of the layer holding the data that will be used in statistics -->
      <dataLayer>
         <file>full/path/to/file</file>
         <nodata>double</nodata>
         <!-- used if dataLayer is vectorial -->
         <attribute>drc:area</attribute>
      </dataLayer>

      <!-- this is the zonal classificator -->
      <classificationLayer zonal=”true”>
         <file>full/path/to/file</file>
         <nodata>double</nodata>
         <!-- used iff layer is vectorial -->              
         <!--attribute>drc:area</attribute-->
      </classificationLayer>

      <classificationLayer pivot=”true”>
         <!-- layer name for classification -->
         <name>drc:forestchange</name>
         <file>full/path/to/file</file>
         <!-- used iff layer is vectorial: the name of the field holding the data
              to be used for classification-->              
         <attribute></attribute>
          
         <pivot>
		<value>1.0</value>
		<value>2.0</value>
		<value>3.0</value>
		<value>4.0</value>
          </pivot>

          <!-- 0..n ranges A value range forms a single class -->
          <range>
          	<range>(;0]</range>   <!-- means x <= 0 -->
          	<isAnExcludeRange>true</isAnExcludeRange>
          </range>
          <range>
          	<range>(0;10]</range>   <!-- means 0 < x <= 10 -->
          </range>
          <range>
          	<range>(10;)</range>   <!-- means 10 < x -->
          </range>
      </classificationLayer>

      <output>
         <format>CSV<format>
         <separator>,</separator>
         <missingValue>_EMPTY_</missingValue>
         <NaNValue></NaNValue>
         <file>full/path/to/output/file</file>
      </output>
   <statistic>
</statistics>
```