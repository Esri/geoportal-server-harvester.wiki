## Configure Geoportal Server to use simple authentication

Simple authentication is the default setting used by Geoportal.

### 1. Uncomment the following line in app-security.xml to use file authentication-simple.xml for authentication
```
  <!-- <beans:import resource="authentication-simple.xml"/> -->
```
### 2. Uncomment the following line in hrv-context.xml to use app-security.xml for authentication   
```
 <import resource="app-security.xml" /> -->
!--   <import resource="app-security-arcgis.xml" /> -->
Make sure that only one line (app-security.xml) is uncommented. 
```
### 3. Enable security in web.xml
```
<!-- Uncomment to secure application -->   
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
### 4. Update authentication-simple.xml with parameters for simple

#### Authentication Manager settings
This section defines the settings for authentication manager  
```  
  <security:authentication-manager alias="authenticationManager">
    <security:authentication-provider>
      <security:user-service>
        <security:user name="gptadmin" password="{noop}" authorities="ROLE_ADMIN,ROLE_PUBLISHER" />
        <security:user name="admin" password="{noop}" authorities="ROLE_ADMIN,ROLE_PUBLISHER" />
        <security:user name="publisher" password="{noop}" authorities="ROLE_PUBLISHER" />
        <security:user name="user" password="{noop}" authorities="ROLE_USER" />
      </security:user-service>
    </security:authentication-provider>
  </security:authentication-manager>
```    
    
Parameter Name | Description
-------------- | ------------
security:user  |contains user entries for Geoportal, you will need one entry for each user
@name | User name
@password | Password for the user, make sure there is an prefix "{noop}" in front of the actual password.
@authorities | A comma separated list of roles the user belongs to, ROLE_ADMIN is for Geoportal administrator, ROLE_PUBLISHER is for publisher who can publish metadata,  ROLE_USER is for regular users.



