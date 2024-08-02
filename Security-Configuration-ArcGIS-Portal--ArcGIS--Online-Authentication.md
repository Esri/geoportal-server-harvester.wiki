## Configure Harvester to use ArcGIS Portal/ Online Authentication

### 1.  Add Harvester app in ArcGIS Enterprise for oAuth Login
      https://enterprise.arcgis.com/en/portal/latest/use/add-app-url.htm#REG_APP
      1. For Redirect URI, add http://servername:8080/harvester/login/oauth2/code/arcgis
      
      2. Note the Client ID and Client Secret from Settings tab

### 2. Uncomment the following line in hrv-context.xml to use app-security-arcgis.xml for authentication
```
  <!-- <import resource="app-security.xml" /> -->
   <import resource="app-security-arcgis.xml" />
Make sure that only one line (app-security-arcgis.xml) is uncommented. 
```         
### 3. Update app-security-arcgis.xml 

#### Client Registration settings
This section defines the settings for Client Registration
```  
- Update client-id, client-secret noted from Step 1
- Update hostname in redirect-uri if it is not localhost

<client-registration registration-id="arcgis"
   client-authentication-method="post"
   client-id=""
   client-secret=""							 
   authorization-grant-type="authorization_code" 
   redirect-uri="http://localhost:8080/harvester/login/oauth2/code/arcgis"  
   client-name="ArcGIS"                                                     
   provider-id="arcgis"                                     
/>
```    
#### Provider settings
```  
- Replace portal_hostname with ArcGIS Portal hostname
- Replace portal_webadaptorname with  ArcGIS Portal webadaptor name

<provider provider-id="arcgis"                               
	  authorization-uri="https://portal_hostname/portal_webadaptorname/sharing/rest/oauth2/authorize"
	  token-uri="https://portal_hostname/portal_webadaptorname/sharing/rest/oauth2/token?f=json"
	  user-info-uri="https://portal_hostname/portal_webadaptorname/sharing/rest/community/users"
	  user-info-user-name-attribute="username"                             
/>
```    
                           
Restart Tomcat
