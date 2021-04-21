In this tutorial, we describe how to configure the Suricate application before running it.

## 📙 Default configuration
With the default Spring profile, the Back-End :

* Uses a H2 in memory database by activating the _application-h2.yml_ configuration file. 
* Uses database for the user's authentication.

## 🛢 Database configuration 
It is possible for the Back-End to run with different DBMS. The DBMS currently supported are :
* H2
* PostgreSQL

You can define the DBMS that you want to use in the _application.yml_ with the `spring.profiles.active` parameter :

```YAML
spring:
  profiles:
    ### Provider should be 'h2' or 'postgresql'
    active: 
```

The matching _application-DBMS.yml_ file will be picked up.

In the matching _application-DBMS.yml_, fill the datasource properties : 

```YAML
spring:
  datasource:
    url:
    username:
    password:
```

🗒 Note : The _application-DBMS.yml_ files will activate Flyway to automatically set up the database structure (tables, constraints, etc) and the minimum required functional data.

## 📘 Authentication configuration
Two types of authentication can be used : LDAP or DATABASE.
Authentication mode is defined by the following Spring property : 

```YAML
application:
  authentication:
    ### Provider should be 'database' or 'ldap'
    provider:
```

If the authentication mode is :
* `database`: it's ready to use. No additional configuration is required. 
* `ldap`: the following additional Spring parameters are required :

```YAML
application:
  authentication:
    ldap:
      url:
      userSearchFilter:
      firstNameAttributName:
      lastNameAttributName:
      mailAttributName:
      username:
      password:
      userSearchBase:
```

## 📓 Custom configuration (recommended)
You can override the Spring properties by creating your own _application-custom.yml_ properties file then by activating your custom file with the following JVM options : 

```
-Dspring.profiles.active=default,postgresql,custom
```

This will pick up the _application.yml_ file, the _application-postgresql.yml_ file and finally your _application-custom.yml_ file with your overriding properties.

This method is recommended so you do not have to modify the _application.yml_ and the _application-postgresql.yml_ files from the sources, but only your own _application-custom.yml_ file.
