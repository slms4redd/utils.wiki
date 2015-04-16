## Statistics technical definitions
We may want a single document describing the statistics, that will be used be multiple actors:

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

`<statistics>`
   `<statistic>`
      `<!-- internal name, used as key -->`
      `<name>samplestat01</name>`

      `<!-- descriptive title to be presented to the user -->`
      `<title>Sample stat</title>`
      `<!-- detailed info about this stat, for presentation -->`
      `<description>A sample test statistic</description>`
      
      `<!-- 0..n topics`
           `a topic is a simple string, and will be only used on client side `
           `to find out whether a stat is related to a given topic -->`
      `<topic>admin1</topic>`
      `<topic>Forest change</topic>`

      `<!-- the requested stats (SUM, COUNT, MIN, MAX) -->`
      `<stats>`
         `<stat>SUM</stat>`
         `<stat>COUNT</stat>`
      `</stats>`

      `<!-- The name of the layer holding the data that will be used in statistics -->`
      `<dataLayer>`
         `<!-- used iff dataLayer is a geoserver layer -->`
         `<name>drc:arealayer</name>`
         `<!-- used iff dataLayer is on filesystem -->`
         `<file>full/path/to/file</file>`
         `<!-- nodata value, if known -->`
         `<nodata>double</nodata>`
         `<!-- used iff dataLayer is vectorial: `
              `the name of the numeric field holding the data -->`
         `<attribute>drc:area</attribute>`
      `</dataLayer>`

      `<!-- An optional CQL expression to be applied on the data layer`
           `to select only a subset of the features. -->`
      `<datacql></datacql>`


      `<!-- An optional CQL expression to be applied on the zone layer`
           `to select only a subset of the features. -->`
      `<zonecql></zonecql>`

      `<!-- 0..n classification layers.`
         `The statistics will be computed on each classification intersection separately;`
         `If we have 2 classifications, `
         `one on admin areas and the other one `
         `on forest type,`
         `we’ll get the stats for every combination of admin area and forest type `
        `E.g.`
        `clsA0, clsB0, ...stats`
        `clsA0, clsB1, ...stats`
        `clsA0, clsBNb,...stats`
        `clsA1, clsB0, ...stats`
        `clsA1, clsB1, ...stats`
        `clsA1, clsBNb,...stats`
        `…`
        `clsANa, clsBNb,...stats`

	`In case you only need to compute one stat, you may want to pivot one of the `
       `classification; for instance, pivoting on classification B:`
          `clsA0, stat[clasA0,clsB0], stat[clasA0,clsB1], stat[clasA0,clsBNb]`
          `clsA1, stat[clasA1,clsB0], stat[clasA1,clsB1], stat[clasA1,clsBNb]`
          `...`
          `clsANa, stat[clasANa,clsB0], stat[clasANa,clsB1], stat[clasANa,clsBNb]`

	`The pivotted values will always be put at the end of the output lines.`
      `-->`
      `<!-- this is the zonal classificator.`
           `It’s a classificator, but it has to be single out because this layer will be`
           `replaced with a single polygon when computing stats dynamically.`
           `Only one classificator can have zonal=”true”`
       `-->`
      `<classificationLayer zonal=”true”>`
         `<!-- used iff dataLayer is a geoserver layer -->`
         `<name>drc:admin01</name>`
         `<!-- used iff dataLayer is on filesystem -->`
         `<file>full/path/to/file</file>`
         `<!-- nodata value, if known -->`
         `<nodata>double</nodata>`
         `<!-- used iff layer is vectorial: the name of the field holding the data`
              `to be used for classification-->              `
         `<!--attribute>drc:area</attribute-->`
      `</classificationLayer>`

      `<classificationLayer pivot=”true”>`
         `<!-- layer name for classification -->`
         `<name>drc:forestchange</name>`
         `<file>full/path/to/file</file>`
         `<!-- used iff layer is vectorial: the name of the field holding the data`
              `to be used for classification-->              `
         `<attribute></attribute>`
          
         `<pivot>`
		`<value>1.0</value>`
		`<value>2.0</value>`
		`<value>3.0</value>`
		`<value>4.0</value>`
          `</pivot>`

         `<!-- 0..n ranges`
              `A value range forms a single class -->`
  	  `<range>`
	`<range>(;0]</range>           <!-- means       x <= 0  →`
`<isAnExcludeRange>true</isAnExcludeRange>`
  `</range>`
  `<range>`
         	`<range>(0;10]</range>         <!-- means  0  < x <= 10 →`
         `</range>`
  `<range>`
         	`<range>(10;)</range>          <!-- means  10 < x       →`
  `</range>`

      `</classificationLayer>`

      `<output>`

         `<!-- only CSV supported at the moment -->`
         `<format>CSV<format>`
         `<separator>,</separator>`

         `<!-- translates empty pivot entries in the given string. `
              `Special values: _EMPTY_ = empty string `
              `default is empty string`
         `-->`
         `<missingValue>_EMPTY_</missingValue>`

         `<!-- translates NaN values if required`
              `Special values: _EMPTY_ = empty string `
              `default is “NaN”`
         `-->`
         `<NaNValue></NaNValue>`

         `<!-- is file is specified, output will be written there, otherwise it will be          `
              `printed on sysout -->`
         `<file>full/path/to/output/file</file>`
      `</output>`
   `<statistic>`
`</statistics>`