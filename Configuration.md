In this tutorial, we describe how to configure the Suricate application before running it.

## 📙 Default configuration
With the default Spring profile, the Back-End :

* Uses a H2 file database by activating the _application-h2.yml_ configuration file. 
* Uses database for the user's authentication.

No additional configuration is required to run with this mode. It's run ready !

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

Multiple types of authentication are available and can be activated or deactivated depending on your requirements.

### LDAP vs Database

In Suricate, it is possible to log in either with a LDAP or a database after signing up.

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

### Social login

Suricate supports authentication with GitHub and GitLab through the following property : 

```properties
application.authentication.socialProviders=gitlab,github
```

It is possible to activate/deactivate a social login mode by adding/removing it from the property.

#### GitHub

The login with GitHub requires the following properties:

```properties
spring.security.oauth2.client.registration.github.client-id=<github_client_id>
spring.security.oauth2.client.registration.github.client-secret=<github_client_id>
```

#### GitLab

The login with GitLab requires the following properties:

With OIDC

```properties
spring.security.oauth2.client.registration.gitlab.client-id=<gitlab_client_id>
spring.security.oauth2.client.registration.gitlab.client-secret=<gitlab_client_secret>
spring.security.oauth2.client.registration.gitlab.authorization-grant-type=authorization_code
spring.security.oauth2.client.registration.gitlab.redirect-uri=http://localhost:8080/login/oauth2/code/gitlab
spring.security.oauth2.client.provider.gitlab.issuer-uri=https://gitlab.com
spring.security.oauth2.client.registration.gitlab.scope=read_user,openid,profile,email
```

With OAuth2

```properties
spring.security.oauth2.client.registration.gitlab.client-id=<gitlab_client_id>
spring.security.oauth2.client.registration.gitlab.client-secret=<gitlab_client_secret>
spring.security.oauth2.client.registration.gitlab.authorization-grant-type=authorization_code
spring.security.oauth2.client.registration.gitlab.redirect-uri=http://localhost:8080/login/oauth2/code/gitlab
spring.security.oauth2.client.provider.gitlab.issuer-uri=https://gitlab.com
spring.security.oauth2.client.registration.gitlab.scope=read_user
spring.security.oauth2.client.provider.gitlab.user-info-uri=https://gitlab.com/api/v4/user
spring.security.oauth2.client.provider.gitlab.user-name-attribute=username
```

## 📓 Custom configuration

To not modify the _application.yml_ file and the _application-DBMS.yml_ from the sources, it is recommended to create your own _application-custom.yml_ file outside of the project.

With this _application-custom.yml_ file, you can override the Spring properties that you want, such as the database properties or the authentication properties:

```YAML
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/myDatabase?currentSchema=mySchema
    username: myUsername
    password: myPassword

application:
  authentication:
    provider: ldap
    ldap:
      url: ldap://myLdapUrl.com:8080
      userSearchFilter: (&(uid={0})(objectclass=inetOrgPerson))
      firstNameAttributName: givenName
      lastNameAttributName: sn
      mailAttributName: mail
```

You need to specify to the application the path where to find the _application-custom.yml_ file with the following JVM option:

```
-Dspring.config.location=classpath:\,file:C:\MyCustomConfigurationFolder\
```

You need to activate the _application-custom.yml_ file with the following JVM option:

```
-Dspring.profiles.active=default,postgresql,custom
```

This will pick up the _application.yml_ file, the _application-postgresql.yml_ file and finally your _application-custom.yml_ file which will override the properties of both previous files.