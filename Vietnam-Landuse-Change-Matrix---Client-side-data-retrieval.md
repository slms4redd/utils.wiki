## Overview

This document explain how the SLMS frontend has to interact with the backend system in order to retrieve a specific **L**and **U**se **C**hange **M**atrix ( **LUCM** ).

Please note that a single **LUCM** stored on the system is a normal **StatData** Resource of the SLMS platform so although this document is "LUCM oriented" the described guidelines are valid to manage and render client-side any kind of SLMS StatsData.

See the [SLMS Stats and Charts system overview](https://github.com/slms4redd/utils/wiki/SLMS-Stats-and-Charts-system-overview) For more information about the StatsData Resource.

## Test server

In order to support the parallel developments of the LUCM backend and frontend system a test database has been created following the guidelines highlighted in the chapter of this document *Load data LUCMs in geostore*.

The test database has been created only to support the developments and it will be turned off in the future.

## How to manually interact with GeoStore 

The **GeoStore API reference** and the **usage examples** can be found [here](https://github.com/geosolutions-it/geostore/wiki/REST-API) and [here](https://github.com/geosolutions-it/geostore/wiki/REST-API-examples) .

This chapter explains through examples how to manually interact with geostore using ``curl``.

### Load data LUCMs in geostore

The LUCMs loading on GeoStore is performed by the SLMS backend, this section anyway shows how to manually load a LUCM resource for the following reasons:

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


### Retrieve a LUCM from geostore

```
curl -XPOST -H "Content-type: text/xml" -d @D:\work\data\Vietnam\searchFilter.xml "http://178.33.8.123/diss_geostore/rest/resources/search/list?includeAttributes=true&includeData=true"
```

The search filter contained in ``D:\work\data\Vietnam\searchFilter.xml`` is:

```
<AND>
   <ATTRIBUTE><name>zone_type</name><operator>EQUAL_TO</operator><type>STRING</type><value>province</value></ATTRIBUTE>
   <ATTRIBUTE><name>zone_name</name><operator>EQUAL_TO</operator><type>STRING</type><value>Nghe An</value></ATTRIBUTE>
   <ATTRIBUTE><name>period</name><operator>EQUAL_TO</operator><type>STRING</type><value>2000-20015</value></ATTRIBUTE>
</AND>
```

## Client backend calls workflow

After a click on the Map performed by the user (**1**) the portal GUI will show a list of statistics (shown as chart, table...) available for the point clicked (**2**). 
Each map location within the vietnam border could be related to several LUCMs:

* The country one

* One single LUCM related to the province (more than one results if the click is performed around the border of many provinces)

* 0,1,...,n LUCMs related to the ecoregions

Finally The user can select the LUCM he wants to see (**3**).

1.  **WMS Get features info**

    When the user clicks in the maps the client need to know if the click has been performed into the country borders, which province and which ecoregion zone. 

    This could be accomplished with a WMS getFeature info against the Country/Province/Ecoregion layers using the dedicated [OpenLayer controller](http://dev.openlayers.org/docs/files/OpenLayers/Control/WMSGetFeatureInfo-js.html) retriving from the results the fields which indicates the id of the zones to use as zone_type value.
    
    The decision If the 3 layers must be always activated to keep stats selection always available (playing with transparency or hiding them) or not (allowing stats selection only if the layer is selected) is left to the portal main developer.

1.  **GeoStore: Search for LUCMs related to the selected point**

    Once the zone_type values are retrieved, the client have to perform a REST call to GeoStore in order to retrieve the list of LUCMs available in the system corresponding to the individuated zones.
    
    ``curl -XPOST -H "Content-type: text/xml" -d @search2.xml "http://178.33.8.123/diss_geostore/rest/resources/search/list?includeAttributes=true"``
    
    as we seen [before](https://github.com/slms4redd/utils/wiki/Vietnam-Landuse-Change-Matrix---Client-side-data-retrieval#retrieve-a-lucm-from-geostore) we have to use a XML filter, here is an example of the filter to use:
    ```
<OR>
	<AND>
		<ATTRIBUTE><name>zone_type</name><operator>EQUAL_TO</operator><type>STRING</type><value>country</value></ATTRIBUTE>
		<ATTRIBUTE><name>zone_name</name><operator>EQUAL_TO</operator><type>STRING</type><value>vietnam</value></ATTRIBUTE>
		<ATTRIBUTE><name>period</name><operator>EQUAL_TO</operator><type>STRING</type><value>2005-2015</value></ATTRIBUTE>
	</AND>
	<AND>
		<ATTRIBUTE><name>zone_type</name><operator>EQUAL_TO</operator><type>STRING</type><value>province</value></ATTRIBUTE>
		<ATTRIBUTE><name>zone_name</name><operator>EQUAL_TO</operator><type>STRING</type><value>Nghe An</value></ATTRIBUTE>
		<ATTRIBUTE><name>period</name><operator>EQUAL_TO</operator><type>STRING</type><value>2005-2015</value></ATTRIBUTE>
	</AND>
	<AND>
		<ATTRIBUTE><name>zone_type</name><operator>EQUAL_TO</operator><type>STRING</type><value>ecoregion</value></ATTRIBUTE>
		<ATTRIBUTE><name>zone_name</name><operator>EQUAL_TO</operator><type>STRING</type><value>ecoregion_north</value></ATTRIBUTE>
		<ATTRIBUTE><name>period</name><operator>EQUAL_TO</operator><type>STRING</type><value>2005-2015</value></ATTRIBUTE>
	</AND>
</OR>
    ```

    Some comments on the filter:

    * If we want to retreive the list for a sigle period the attributer **period** must be removed, this depends on the implementation of the gui (the user select the period after the click?)

    * The values of **period** and **zone_name** will be replaced with the ones gathered after the WMS getFeatureInfo call (but if zone_type=**country** the value will be always *vietnam* of course)

    * the entries related to ecoregion and province could be multiple since the getFeatureInfo could return multiple values (user clicks around the border)

    the output will be like this:

    ```
    <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<ResourceList>
	<Resource>
		<Attributes>
			<attribute type="STRING">
				<name>zone_type</name>
				<value>ecoregion</value>
			</attribute>
			<attribute type="STRING">
				<name>zone_name</name>
				<value>ecoregion_north</value>
			</attribute>
			<attribute type="STRING">
				<name>period</name>
				<value>2000-2015</value>
			</attribute>
			<attribute type="NUMBER">
				<name>version</name>
				<value>1.0</value>
			</attribute>
			<attribute type="DATE">
				<name>last_update</name>
				<value>2015-06-30T14:44:39.262+0000</value>
			</attribute>
		</Attributes>
		<category>
			<id>4</id>
			<name>StatsData</name>
		</category>
		<creation>2015-06-30T15:06:21.492+00:00</creation>
		<description>description of this resource</description>
		<id>49</id>
		<name>resource</name>
	</Resource>
	<Resource>
		<Attributes>
			<attribute type="STRING">
				<name>zone_type</name>
				<value>province</value>
			</attribute>
			<attribute type="STRING">
				<name>zone_name</name>
				<value>Nghe An</value>
			</attribute>
			<attribute type="STRING">
				<name>period</name>
				<value>2000-2015</value>
			</attribute>
			<attribute type="NUMBER">
				<name>version</name>
				<value>1.0</value>
			</attribute>
			<attribute type="DATE">
				<name>last_update</name>
				<value>2015-06-30T14:44:39.262+0000</value>
			</attribute>
		</Attributes>
		<category>
			<id>4</id>
			<name>StatsData</name>
		</category>
		<creation>2015-06-30T15:06:33.059+00:00</creation>
		<description>description of this resource</description>
		<id>63</id>
		<name>resource</name>
	</Resource>
	<Resource>
		<Attributes>
			<attribute type="STRING">
				<name>zone_type</name>
				<value>country</value>
			</attribute>
			<attribute type="STRING">
				<name>zone_name</name>
				<value>vietnam</value>
			</attribute>
			<attribute type="STRING">
				<name>period</name>
				<value>2000-2015</value>
			</attribute>
			<attribute type="NUMBER">
				<name>version</name>
				<value>1.0</value>
			</attribute>
			<attribute type="DATE">
				<name>last_update</name>
				<value>2015-06-30T14:44:39.262+0000</value>
			</attribute>
		</Attributes>
		<category>
			<id>4</id>
			<name>StatsData</name>
		</category>
		<creation>2015-06-30T15:06:44.556+00:00</creation>
		<description>description of this resource</description>
		<id>77</id>
		<name>resource</name>
	</Resource>
</ResourceList>
    ```


1.  **GeoStore: Search for a specified LUCM**
    
    Once the LUCMs list will be created the retrieval of the LUCM will be easier than explained [before](https://github.com/slms4redd/utils/wiki/Vietnam-Landuse-Change-Matrix---Client-side-data-retrieval#retrieve-a-lucm-from-geostore) since we will know its id, so it would be enough to perform the following request

    ``curl -XGET -H "Content-type: text/xml" "http://178.33.8.123/diss_geostore/rest/data/49"``
    
    and only the data associated to that resource will be returned, so the CSV representing the LUCM

## Issues
1.  Encoding dei caratteri vietnamiti per le ricerche
1.  Quale VM/geostore usare per test?
1.  Classificazione armonizzata e conversione da vavere ASAP
1.  Output json: servizi extjs?