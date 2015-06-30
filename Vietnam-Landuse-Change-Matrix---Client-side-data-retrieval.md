
# WIP

## Overview

This document explain how the SLMS frontend has to interact with the backend system in order to retrieve a specific **L**and **U**se **C**hange **M**atrix ( **LUCM** ).

Please note that a single **LUCM** stored on the system is a normal **StatData** Resource of the SLMS platform so although this document is "LUCM oriented" the described guidelines are valid to manage and render client-side any kind of SLMS StatsData.

See the [SLMS Stats and Charts system overview](https://github.com/slms4redd/utils/wiki/SLMS-Stats-and-Charts-system-overview) For more information about the StatsData Resource.

## Test server

In order to support the parallel developments of the LUCM backend and frontend system a test database has been created following the guidelines highlighted in the chapter of this document *Load data LUCMs in geostore*.

The test database has been created only to support the developments and it will be turned off in the future.

## How to interact with GeoStore 

The **GeoStore API reference** and the **usage examples** can be found [here](https://github.com/geosolutions-it/geostore/wiki/REST-API) and [here](https://github.com/geosolutions-it/geostore/wiki/REST-API-examples) .

### Load data LUCMs in geostore

The LUCMs loading on GeoStore is performed by the SLMS backend, this chapter anyway shows how to manually load a LUCM resource for the following reasons:

* Provide the information needed in order to manage/fix the test database during the development
* Introduce a formal specification of a LUCM using XML describing its main properties with a concrete example

Here is a curl command to add a resource which represents a LUCM in GeoStore:

```
curl -u admin:*** -XPOST -H "Content-type: text/xml" -d @C:\work\data\Vietnam\resource1.xml http://178.33.8.123/diss_geostore/rest/resources
```

* ``-u admin:***`` The insert operation requires, of course, authentication
* ``-d @C:\work\data\Vietnam\resource1.xml`` the link on the filesystem where the resource stored as xml is

Here below an example of LUCM as a geostore resource, contained in ``C:\work\data\Vietnam\resource1.xml``:

```
<Resource>
	<Attributes>
		<attribute>
			<name>zone_type</name>
			<type>STRING</type>
			<value>province</value>
		</attribute>
		<attribute>
			<name>zone_name</name>
			<type>STRING</type>
			<value>Nghe An</value>
		</attribute>
                <attribute>
			<name>period</name>
			<type>STRING</type>
			<value>2000-20015</value>
		</attribute>
		<attribute>
			<name>version</name>
			<type>NUMBER</type>
			<value>1</value>
		</attribute>
		<attribute>
			<name>last_update</name>
			<type>DATE</type>
			<value>2015-06-29 16:28:27.551</value> <!-- or timestamp? -->
		</attribute>
	</Attributes>
	<description>description of this resource</description>
	<metadata>variuos metadata</metadata>
	<name>resource</name>
	<category>
		<name>StatsData</name> <!-- Yes, A LUCM is just a normal StatsData in the SLMS context-->
	</category>
	<store>
		<data>
			2323,3232,23232,2323,2323
			2323,3232,23232,2323,2323
			2323,335,23232,2323,223
			2323,3232,23232,2323,2323
			23,3232,23452,2389,2323
		</data>
	</store>
</Resource>
```

here is the description of attributes:

* **zone_type** the zone type indicate the area which the LUCM cover, it could take the following values: 

*country*, *province*, *ecoregion*

* **zone_name** the name of the zone, so **vietnam** if the zone_type=*country* a vietnam province or ecoregion name (or code? see issues) if the zone_type is *ecoregion* or *province*.

* **period** the LUCM compared years, so *1990-2015*, *1995-2015*, *2000-2015*, *2005-2015*, *2010-2015* 

* **version, last_update** fields used to keep track of the updates performed

The store data represents the raw results of a LUCM

* The format will be a CSV
* The header could be explicit or implicit (implicit in this example) 
* The meaning is the classification of the different 16 landuse classes (only 5 in this example for semplicity)
* The number of rows is the same of the column (so a 16x16 matrix)


### Retrieve LUCMs from geostore

```
curl -XPOST -H "Content-type: text/xml" -d @D:\work\data\Vietnam\searchFilter.xml "http://178.33.8.123/diss_geostore/rest/resources/search/list?page=0&entries=10&includeAttributes=true&includeData=true"
```

The search filter contained in ``D:\work\data\Vietnam\searchFilter.xml`` is:

```
<AND>
   <ATTRIBUTE><name>zone_type</name><operator>EQUAL_TO</operator><type>STRING</type><value>province</value></ATTRIBUTE>
   <ATTRIBUTE><name>zone_name</name><operator>EQUAL_TO</operator><type>STRING</type><value>Nghe An</value></ATTRIBUTE>
   <ATTRIBUTE><name>period</name><operator>EQUAL_TO</operator><type>STRING</type><value>2000-20015</value></ATTRIBUTE>
</AND>
```

## Client workflow

1.  WMS Get features info 

    sssss

1.  GeoStore: Search for LUCMs related to the selected point

    ssss

1.  GeoStore: Search for a specified LUCM
    
    ssss

## Issues
1.  Capmpo last update con data String
1.  Encoding dei caratteri vietnamiti per le ricerche
1.  Quale VM/geostore usare per test?
1.  Classificazione armonizzata e conversione da vavere ASAP
1.  Output json: servizi extjs?