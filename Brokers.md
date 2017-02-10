This page contain description for input brokers and output brokers.

##Input brokers

###Portal for ArcGIS
  * _**Title:**_ 
  * _**URL:**_ Example: http://www.arcgis.com, https://gpt1.esri.com/arcgis
  * _**Folder:**_ Name or id of a folder in Portal for ArcGIS/ArcGIS Online
  * _**User name:**_
  * _**User password:**_

###Catalogue Service For The Web (CSW)
  * _**Title:**_
  * _**URL:**_ Example: https://gis.ncdc.noaa.gov/geoportal/csw
  * _**User name:**_
  * _**User password:**_
  * _**Profile:**_
  
###CKAN
  * _**Title:**_
  * _**URL:**_ Example: http://opendata.aragon.es/
  * _**API Key:**_
  
###UNC Path
  * _**Title:**_
  * _**Root Folder:**_ Example: \\servername\metadatat\iso19115
  * _**Pattern:**_
  
###ArcGIS Server Services
  * _**Title:**_
  * _**URL:**_ Example: http://maps.vcgi.org/arcgis
  * _**User name:**_
  * _**User password:**_
  * _**Enable layers:**_
  
###Web Accessible Folder
  * _**Title:**_
  * _**URL:**_ Example: https://thor-f5.er.usgs.gov/ngtoc/metadata/waf/elevation/1-9_arc-second/img/
  * _**Pattern:**_
  * _**User name:**_
  * _**User password:**_
  
###Geoportal Server 2.x
  * _**Title:**_
  * _**URL:**_ Example: http://gpt1.esri.com:8080/geoportal
  * _**User name:**_
  * _**User password:**_
  * _**Index:**_

##Output brokers

###Portal for ArcGIS
  * _**Title:**_
  * _**URL:**_ Example: http://www.arcgis.com, https://gpt1.esri.com/arcgis
  * _**Folder:**_  Name or id of a folder in ArcGIS Portal/ArcGIS Online
  * _**User name:**_
  * _**User password:**_
  * _**Perform cleanup:**_
  
  * **Note:** 
    * The Portal for ArcGIS site need to be registered with the Java keystore on the harvester server.
    * Only those metadata with valid url(s) inside will be harvested to Portal for ArcGIS.
  
###Geoportal Server 2.x
  * _**Title:**_
  * _**URL:**_ Example: http://gpt1:8080/geoportal
  * _**User name:**_
  * _**User password:**_
  * _**Index:**_
  * _**Perform cleanup:**_
        
###Folder
  * _**Title:**_
  * _**Root folder:**_ Example: \\servername\outputfolder
  * _**Perform cleanup:**_
  
  * **Note:**
     * The folder need to have write permission for Tomcat.
