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

### 2. Update hrv.properties

```    
  security.arcgis.clientId=${HRV_ARCGIS_CLIENTID:}
  security.arcgis.clientSecret=${HRV_ARCGIS_CLIENTSECRET:}
  security.arcgis.authorizationURI=${HRV_ARCGIS_AUTHORIZATIONURI:}
  security.arcgis.tokenURI=${HRV_ARCGIS_TOKENURI:}
  security.arcgis.userInfoURI=${HRV_ARCGIS_USERINFOURI:}
  security.arcgis.userNameAttr=${HRV_ARCGIS_USERINAMEATTR:username}
```  
Parameter Name | Description
-------------- | ------------
security.arcgis.clientId  |Client ID noted above
security.arcgis.clientSecret | Client secret noted above
security.arcgis.authorizationURI | Authorization URI for ArcGIS Portal/ Online, for ArcGIS Portal, it is https://servername/arcgis/sharing/rest/oauth2/authorize, for ArcGIS Online, it is https://www.arcgis.com/sharing/rest/oauth2/authorize
security.arcgis.tokenURI | Token URI for ArcGIS Portal/ Online, for ArcGIS Portal, it is https://servername/arcgis/sharing/rest/oauth2/token?f=json, for ArcGIS Online, it is https://www.arcgis.com/sharing/rest/oauth2/token?f=json
security.arcgis.userInfoURI | User info URI for ArcGIS Portal/ Online, for ArcGIS Portal, it is https://servername/arcgis/sharing/rest/community/users, for ArcGIS Online, it is https://www.arcgis.com/sharing/rest/community/users
security.arcgis.userNameAttr | The attribute in user info response to use as user name in Geoportal, default is "username", for ArcGIS Portal, it is "username", for ArcGIS Online, it is "preferredUsername"

### Update config.js to enable ArcGIS Portal/ Online authentication
```
Update harvester\hrv\config.js
  // Set to true to enable ArcGIS Portal/ Online authentication
  app: {
      secure: true, 
      arcGISAuthEnabled: true,
      localAccountAuthEnabled: false // set to false to disable local account authentication, optional to enable both local and ArcGIS Portal/ Online authentication
    }
```
                         
**Restart Tomcat.**
