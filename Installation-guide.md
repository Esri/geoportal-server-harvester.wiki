## Option 1 - As Web application

## Installation prerequisites
  * Install Java

    - Harvester is tested with JDK 25. There are several providers of JDK, including but not limited to [AdoptOpenJDK](https://adoptium.net/temurin/releases/?os=any&arch=any&version=25)

* Install Tomcat 11.x

  - Download link: https://dlcdn.apache.org/tomcat/tomcat-11/v11.0.22/bin/apache-tomcat-11.0.22.exe
  - Installation guide: https://tomcat.apache.org/tomcat-11.0-doc/setup.html
  - Harvester was tested with Tomcat 11.0.10

  
## Installation steps
  * Deploy harvester.war to Tomcat (e.g. drop harvester.war into Tomcat webapps folder)
  * Configure DB access.
  
    Create environment variables for DB access. Refer to harvester/WEB-INF/classes/config/hrv.properties

  ```
    jdbc.username=${HRV_JDBC_USER:}
    jdbc.password=${HRV_JDBC_PASSWORD:}
  ```

  * Restart Tomcat.
  * Open Harvester application (e.g. http://localhost:8080/harvester)
  * Run quick smoke test by following steps in [Quick start guide](https://github.com/Esri/geoportal-server-harvester/wiki/Quick-start-guide)  

## Custom configuration - security
Starting from 2.6.1, you can configure various authentication options such as simple, ArcGIS Portal and LDAP in Harvester. To turn on security
 * In harvester\WEB-INF\web.xml:20 – uncomment springSecurityFilterChain filter
 ```
   <filter>
    <filter-name>springSecurityFilterChain</filter-name>
    <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
    <async-supported>true</async-supported>
  </filter>
  <filter-mapping>
    <filter-name>springSecurityFilterChain</filter-name>
    <url-pattern>/*</url-pattern>
    <dispatcher>ERROR</dispatcher>
    <dispatcher>REQUEST</dispatcher>
  </filter-mapping>
 ```

  ### Configure Harvester Authorization Server

This is **mandatory** configuration and it is done in `WEB-INF/classes/config/hrv.properties`. It is recommended to use Environment variables. 
Replace localhost with Harvester Server hostname. 

```
  security.issuer=${HRV_ISSUER:http://localhost:9000}
  security.ui.redirectUri=${HRV_UI_REDIRECTURI:http://localhost:8080/harvester/callback.html}
```

### Configure client credentials for API Access.
- Admin client for API Access 
  
```
 security.api.admin.clientId=${HRV_API_ADMIN_CLIENTID:}
```

- Use the {bcrypt} prefix when storing a BCrypt-hashed secret, and {noop} when the value is stored in plain text. 
  
```
 security.api.admin.clientSecret=${HRV_API_ADMIN_CLIENTSECRET:}
 ```

- Read-only client for API Access
  
```
  security.api.read.clientId=${HRV_API_READ_CLIENTID:}
```

- Use the {bcrypt} prefix when storing a BCrypt-hashed secret, and {noop} when the value is stored in plain text 
  
```
  security.api.read.clientSecret=${HRV_API_READ_CLIENTSECRET:}
```
### Configure UI Authentication
 - In harvester\hrv\config.js, change app : secure = true
 - Enable local account Auth(Simple or LDAP) or Portal Auth or both by setting below properties in config.js

  ```  
    app: {
      secure: true, 
      arcGISAuthEnabled: true,
      localAccountAuthEnabled: true
    }
  ```

### Change access to API

In `hrv.properties`, in the various `security.secured-endpoints` lines, you will find the roles attribute. This attribute allows you to specify what role gets access to the specified URL pattern. The value of roles can take one of two forms:

permitAll - as expected, this allows any principal to access the endpoint, anonymous and authenticated. This is by default set for the read-only API endpoints.
a comma-separated list of roles values, where the roles are one of USER, PUBLISHER, or ADMIN. 
The roles are assigned to users either in authentication-simple.xml if simple authentication is used, or in LDAP/ArcGIS Enterprise if one those authentication providers are used.

 ### Select authentication provider 
 * To configure Harvester to use simple authentication, see [Security configuration simple](Security-configuration-Simple.md)
 * To configure Harvester to use ArGIS Portal authentication, see [Security configuration Portal](Security-Configuration-ArcGIS-Portal--or-ArcGIS--Online-Authentication.md)
 * To configure Harvester to use LDAP authentication, see [Security configuration LDAP](Security-configuration-LDAP.md)

## Configure harvester to work in a disconnected environment
* Setup a local instance of ArcGIS JavaScript API
  * Please visit https://developers.arcgis.com/javascript/3/jshelp/intro_accessapi.html for more information about the API, and download and installation instructions.
* Setup a local instance of ArcGIS geometry service that is shared with everyone
* Update ..\harvester\WEB-INF\classes\config\hrv.properties
  * Replace url for geometry service
```
geometry.service.url=http://servername/arcgis/rest/services/Utilities/Geometry/GeometryServer
```  
* Update ..\harvester\index.html
 ```
before:
	...
    <link rel="stylesheet" href="https://js.arcgis.com/4.30/esri/css/main.css">
    <link rel="stylesheet" href="https://js.arcgis.com/3.36/esri/themes/calcite/dijit/calcite.css">
    <link rel="stylesheet" href="https://js.arcgis.com/3.36/esri/themes/calcite/esri/esri.css">
    ...
    <script src="//js.arcgis.com/3.36/"></script>    
    ...
    <body class="calcite">
after:
	...
  <link rel="stylesheet" href="http://servername/arcgis_js_api/library/4.30/esri/css/main.css">
  <link rel="stylesheet" href="http://servername/arcgis_js_api/library/3.36/esri/themes/calcite/dijit/calcite.css">
  <link rel="stylesheet" href="http://servername/arcgis_js_api/library/3.36/esri/themes/calcite/esri/esri.css">
    ...
    <script src="//servername/arcgis_js_api/library/3.36/"></script>
    ...    
    <body class="calcite">    
    
```
## Option 2 - As stand alone application
### Prerequisites
  * [AdoptOpenJDK](https://adoptium.net/temurin/releases/?os=any&arch=any&version=25)
  
### Installation steps
  * Copy harvest.jar to a destination folder
  * Follow instructions in [Command line interface](https://github.com/Esri/geoportal-server-harvester/wiki/Command-line-interface) to run the tool.