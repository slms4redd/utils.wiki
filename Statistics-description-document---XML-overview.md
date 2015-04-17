## Overview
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

The **main XML elements** which compose the document are:

1. Statistic metadata
1. Statistic operation
1. data layer definition
1. Classifications and Zonal layers definition
1. Output definition

A Schema to programatically validate the document is not present so in case of syntax errors a runtime exception will be thrown when the statistic computation is started.

## A step-by-step XML explanation

All the elements must be wrapped into the tags:
```xml
<statistics>
   <statistics>
     ...
   </statistics>
</statistics>
```

**Element 1** A couple of elements are used to add metadata to the XML document, no wrapping element here
```xml
<!-- internal name, used as key -->
<name>samplestat01</name>

<!-- descriptive title to be presented to the user -->
<title>Sample stat</title>
<!-- detailed info about this stat, for presentation -->
<description>A sample test statistic</description>
      
<!-- 0..n topics
     a topic is a simple string, and will be only used on client side 
     to find out whether a stat is related to a given topic -->
<topic>admin1</topic>
<topic>Forest change</topic>
```

**Element 2** A list of statistic operation will be computed
```xml
<!-- the requested statistic (SUM, COUNT, MIN, MAX, SDEV) -->
<stats>
   <stat>SUM</stat>
   <stat>COUNT</stat>
</stats>
```

**Element 3** The name of the layer holding the data that will be used in statistics
```xml
<dataLayer>
   <!-- used iff dataLayer is a geoserver layer -->
   <name>drc:arealayer</name>
   <!-- used iff dataLayer is on filesystem -->
   <file>full/path/to/file</file>
   <!-- nodata value, if known -->
   <nodata>double</nodata>
</dataLayer>
```

**Element 4** 0..n classification layers elements.
The statistics will be computed on each classification intersection separately;
If we have 2 classifications, one on admin areas and the other one on forest type,
we’ll get the stats for every combination of admin area and forest type 
        
>         E.g.
>         clsA0, clsB0, ...stats
>         clsA0, clsB1, ...stats
>         clsA0, clsBNb,...stats
>         clsA1, clsB0, ...stats
>         clsA1, clsB1, ...stats
>         clsA1, clsBNb,...stats
>         …
>         clsANa, clsBNb,...stats

In case you only need to compute one stat, you may want to pivot one of the classification; for instance, pivoting on classification B:
          
>           clsA0, stat[clasA0,clsB0], stat[clasA0,clsB1], stat[clasA0,clsBNb]
>           clsA1, stat[clasA1,clsB0], stat[clasA1,clsB1], stat[clasA1,clsBNb]
>           ...
>           clsANa, stat[clasANa,clsB0], stat[clasANa,clsB1], stat[clasANa,clsBNb]

The pivotted values will always be put at the end of the output lines.

An example of zonal classification layer
```xml
<classificationLayer zonal=”true”>
   <!-- used iff dataLayer is a geoserver layer -->
   <name>drc:admin01</name>
   <!-- used iff dataLayer is on filesystem -->
   <file>full/path/to/file</file>
   <!-- nodata value, if known -->
   <nodata>double</nodata>
   <!-- used iff layer is vectorial: the name of the field holding the data to be used for classification-->              
   <!--attribute>drc:area</attribute-->
</classificationLayer>
```

A pivoted and ranged classification layer, both pivot and pixel values range specifications are optional.
```xml
<classificationLayer pivot=”true”>
   <!-- layer name for classification -->
   <name>drc:forestchange</name>
   <file>full/path/to/file</file>
   <!-- used iff layer is vectorial: the name of the field holding the data to be used for classification-->              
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
```

**Element 5** The last main element is the Output element, it describe the output format of the statistics process:
```xml
<output>
   <!-- only CSV supported at the moment -->
   <format>CSV<format>
   <separator>,</separator>
   <!-- translates empty pivot entries in the given string. 
            Special values: _EMPTY_ = empty string 
            default is empty string
   -->
   <missingValue>_EMPTY_</missingValue>

   <!-- translates NaN values if required
            Special values: _EMPTY_ = empty string 
            default is “NaN”
    -->
    <NaNValue></NaNValue>

   <!-- is file is specified, output will be written there, otherwise it will be printed on sysout -->
   <file>full/path/to/output/file</file>
</output>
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