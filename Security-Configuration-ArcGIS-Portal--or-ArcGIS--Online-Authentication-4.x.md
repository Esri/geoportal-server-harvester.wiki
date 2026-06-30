## Configure Harvester to use ArcGIS Portal/ Online Authentication

### 1.  Add Harvester app in ArcGIS Enterprise / Online for oAuth Login

``` 
    ArcGIS Portal

      https://doc.arcgis.com/en/arcgis-online/manage-data/add-app-url.htm#REG_APP
      Follow the steps in section - Add and register an app with embedded OAuth 2.0 credentials

      1. For Redirect URI, add http://servername:8080/harvester/login/oauth2/code/arcgis
      2. Application Environment - default selection 
      3. URL - http://servername:8080/harvester
      4. Leave remaining settings as default.
      5. Fill title on last page and Save.
      6. Note the Client ID and Client Secret from Settings tab.
``` 
``` 
   ArcGIS Online

   https://doc.arcgis.com/en/arcgis-online/manage-data/add-app-url.htm#REG_APP
   Follow the steps in section - Add and register an app with embedded OAuth 2.0 credentials

   1. For Redirect URI, add http://servername:8080/harvester/login/oauth2/code/arcgis
   2. For Referrer URLs, http://servername:8080/harvester
   3. Application Environment - default selection 
   4. URL - Leave empty
   5. Leave remaining settings as default.
   6. Fill title on last page and Save.
   7. Note the Client ID and Client Secret from Settings tab.
``` 

### 2. Enable Security
Make sure that steps from [Security configuration](https://github.com/Esri/geoportal-server-harvester/wiki/Installation-guide-4.x#custom-configuration---security) are complete.
  
### 3. Client Registration settings
Open config/hrv.properties
```  
# To enable ArcGIS authentication, set HRV_ARCGIS_AUTH_ENABLED to true and provide the clientId, clientSecret, authorizationURI, tokenURI, userInfoURI and userNameAttr values.
security.arcgis.auth.enabled=${HRV_ARCGIS_AUTH_ENABLED:false}

# This is Client ID and Client Secret noted in step 1 
security.arcgis.clientId=${HRV_ARCGIS_CLIENTID:}
security.arcgis.clientSecret=${HRV_ARCGIS_CLIENTSECRET:}

# For ArcGIS Portal https://portal_hostname/portal_webadaptorname/sharing/rest/oauth2/authorize 
# For ArcGIS online  https://www.arcgis.com/sharing/rest/oauth2/authorize
security.arcgis.authorizationURI=${HRV_ARCGIS_AUTHORIZATIONURI:} 

# For ArcGIS Portal https://portal_hostname/portal_webadaptorname/sharing/rest/oauth2/token?f=json 
# For ArcGIS online https://www.arcgis.com/sharing/rest/oauth2/token?f=json
security.arcgis.tokenURI=${HRV_ARCGIS_TOKENURI:}

# For ArcGIS Portal https://portal_hostname/portal_webadaptorname/sharing/rest/community/users 
# For ArcGIS online https://www.arcgis.com/sharing/rest/community/users
security.arcgis.userInfoURI=${HRV_ARCGIS_USERINFOURI:}

security.arcgis.userNameAttr=${HRV_ARCGIS_USERINAMEATTR:username}
```
### 4. Enable ArcGIS Authentication
```
Open hrv/config.js
arcGISAuthEnabled: true
```
       
Restart Tomcat.
