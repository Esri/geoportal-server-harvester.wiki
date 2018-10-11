This page contains description for input brokers and output brokers.

## Input brokers

### Portal for ArcGIS
  * _Title:_ 
  * _URL:_ Example: http://www.arcgis.com, https://gpt1.esri.com/arcgis
  * _Folder:_ Name or id of a folder in Portal for ArcGIS/ArcGIS Online
  * _User name:_
  * _User password:_

  * **Note:** 
    * You can customize the type of records to be harvested by changing config.properties within C:\Program Files\Apache Software Foundation\Tomcat 8.0\webapps\harvester\WEB-INF\lib\geoportal-commons-agp-client-2.5.1-SNAPSHOT.jar, the list of item types is from http://resources.arcgis.com/en/help/arcgis-rest-api/index.html#/Items_and_item_types/02r3000000ms000000/
    * Start from 2.5.1, it supports harvesting anonymous/public items if no user name/password are specified.



### Sink Folder
  * _Title:_ 
  * _Drop Folder:_ It is the folder where the metadata is at, example: C:\sink. A good use of sink folder is to batch export all metadata in a geodatabase to the sink folder, then harvest/sync the metadata from the sink folder to geoportal using harvester.

### Catalogue Service For The Web (CSW)
  * _Title:_
  * _URL:_ Example: https://gis.ncdc.noaa.gov/geoportal/csw
  * _User name:_
  * _User password:_
  * _Profile:_
  
### CKAN
  * _Title:_
  * _URL:_ Example: http://opendata.aragon.es/
  * _API Key:_

### DATA.GOV
  * _Title:_
  * _URL:_ The default is https://catalog.data.gov/
  * _XML URL:_ The default is https://catalog.data.gov/harvest/object/
  * _Object Id:_ The default is harvest_object_id
  * _API Key:_

### Migration Tool
  * Title: frommygeoportal1
  * JNDI: the name of JNDI defined previously (e.g. jdbc/gpt)
    
### UNC Path
  * _Title:_
  * _Root Folder:_ Example: \\\servername\metadatat\iso19115
  * _Pattern:_
  
### ArcGIS Server Services
  * _Title:_
  * _URL:_ Example: http://maps.vcgi.org/arcgis
  * _User name:_
  * _User password:_
  * _Enable layers:_
  
### Web Accessible Folder
  * _Title:_
  * _URL:_ Example: https://thor-f5.er.usgs.gov/ngtoc/metadata/waf/elevation/1-9_arc-second/img/
  * _Pattern:_
  * _User name:_
  * _User password:_
  
### Geoportal Server 2.x
  * _Title:_
  * _URL:_ Example: http://gpt1.esri.com:8080/geoportal
  * _User name:_
  * _User password:_
  * _Index:_

### Geoportal Server 2.x
  * _Title:_
  * _URL:_ Example: http://www.wis-jma.go.jp/meta/oaiprovider.jsp
  * _Prefix:_iso19139
  * _Set:_WIS-CATALOGUE

## Output brokers

### Portal for ArcGIS
  * _Title:_
  * _URL:_ Example: http://www.arcgis.com, https://gpt1.esri.com/arcgis
  * _Folder:_  Name or id of a folder in ArcGIS Portal/ArcGIS Online
  * _User name:_
  * _User password:_
  * _Perform cleanup:_
  * **Note:** 
    * The Portal for ArcGIS site need to be registered with the Java keystore on the harvester server.
    * Only those metadata with valid url(s) inside will be harvested to Portal for ArcGIS.
  
### Geoportal Server 2.x
  * _Title:_
  * _URL:_ Example: http://gpt1:8080/geoportal
  * _User name:_
  * _User password:_
  * _Index:_
  * _Perform cleanup:_
        
### Folder
  * _Title:_
  * _Root folder:_ Example: \\\servername\outputfolder
  * _Perform cleanup:_
  * **Note:**
     * The folder need to have write permission for Java Application Server (e.g. Tomcat).
