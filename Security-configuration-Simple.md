## Configure Geoportal Harevster  to use simple authentication

### Uncomment the following line in hrv-context.xml to use file authentication-simple.xml for authentication
```
  <!-- <beans:import resource="authentication-simple.xml"/> -->
```
### Update authentication-simple.xml with parameters for simple

#### Authentication Manager settings
This section defines the settings for authentication manager  
```  
  <security:authentication-manager alias="authenticationManager">
    <security:authentication-provider>
      <security:user-service>
        <security:user name="gptadmin" password="{bcrypt}" authorities="ROLE_ADMIN,ROLE_PUBLISHER" />
        <security:user name="admin" password="{bcrypt}" authorities="ROLE_ADMIN,ROLE_PUBLISHER" />
        <security:user name="publisher" password="{bcrypt}" authorities="ROLE_PUBLISHER" />
        <security:user name="user" password="{bcrypt}" authorities="ROLE_USER" />
      </security:user-service>
    </security:authentication-provider>
  </security:authentication-manager>
```    
    
Parameter Name | Description
-------------- | ------------
security:user  |contains user entries for Geoportal, you will need one entry for each user
@name | User name
@password | Password for the user, Password can be stored with brypt hash. Generate hash using https://bcrypt-generator.com/. Make sure there is a prefix "{bcrypt}" in front of the hashed string. Not recommended, but plain text password can be stored with prefix "{noop}" in front of the actual password.
@authorities | A comma separated list of roles the user belongs to, ROLE_ADMIN is for Geoportal administrator, ROLE_PUBLISHER is for publisher who can publish metadata,  ROLE_USER is for regular users.



