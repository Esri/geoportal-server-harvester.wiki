This page contain description for input brokers and output brokers.

##Input brokers

###ArcGIS Portal
  * *Title:* 
  * *URL:* Example: http://www.arcgis.com, https://gpt1.esri.com/arcgis
  * *Folder:* Name or id of a folder in Portal for ArcGIS/ArcGIS Online
  * *User name: *
  * *User password: *

###Catalogue Service For The Web (CSW)
  * *Title: *
  * *URL: * Example: https://gis.ncdc.noaa.gov/geoportal/csw
  * *User name: *
  * *User password: *
  * *Profile: *
  
###CKAN
  * *Title: *
  * *URL: * Example: http://opendata.aragon.es/
  * *API Key: *
  
###UNC Path
  * *Title: *
  * *Root Folder: * Example: \\servername\metadatat\iso19115
  * *Pattern: *
  
###ArcGIS Server Services
  * *Title: *
  * *URL: * Example: http://maps.vcgi.org/arcgis
  * *User name: *
  * *User password: *
  * *Enable layers: *
  
###Web Accessible Folder
  * *Title: *
  * *URL: * Example: https://thor-f5.er.usgs.gov/ngtoc/metadata/waf/elevation/1-9_arc-second/img/
  * *Pattern: *
  * *User name: *
  * *User password: *
  
###Geoportal Server 2.x
  * *Title: *
  * *URL: * Example: http://gpt1.esri.com:8080/geoportal
  * *User name: *
  * *User password: *
  * *Index: *

##Output brokers

###ArcGIS Portal
  * *Title: *
  * *URL: * Example: http://www.arcgis.com, https://gpt1.esri.com/arcgis
  * *Folder: *  Name or id of a folder in ArcGIS Portal/ArcGIS Online
  * *User name: *
  * *User password: *
  * *Perform cleanup: *
  * **Note: ** 
    * The Portal for ArcGIS site need to be registered with the Java keystore on the harvester server.
    * Only those metadata with valid url(s) inside will be harvested to Portal for ArcGIS.
  
###Geoportal Server 2.x
  * *Title: *
  * *URL: * Example: http://gpt1:8080/geoportal
  * *User name: *
  * *User password: *
  * *Index: *
  * *Perform cleanup: *
        
###Folder
  * *Title: *
  * *Root folder: * Example: \\servername\outputfolder
  * *Perform cleanup: *
  * **Note: **
     * The folder need to have write permission for Tomcat.
