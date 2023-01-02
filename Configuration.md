# 📙 Default configuration
With the default Spring profile, the Back-End :

* Uses a H2 file database by activating the _application-h2.yml_ configuration file. 
* Uses database for the user's authentication.

No additional configuration is required to run with this mode. It's run ready !

# 🛢 Database configuration 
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

# 📘 Authentication configuration

Multiple types of authentication are available and can be activated or deactivated depending on your requirements.

## LDAP vs Database

It is possible to log in either with a LDAP or a database (after a sign up step).

These authentication modes are defined by the following property: 

```YAML
application:
  authentication:
    ### Provider should be 'database' or 'ldap'
    provider:
```

If the authentication mode is :
* `database`: it's ready to use. No additional configuration is required. 
* `ldap`: the following additional properties are required:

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

## Social login

Suricate supports authentication with GitHub and GitLab.

Social login configuration is carried by the "application-social-login.properties" file that can be activated by running the application with the `social-login` profile.

When activated, it is possible to activate/deactivate a social login mode by adding/removing it from the property.

```properties
application.authentication.socialProviders=gitlab,github
```

### GitHub

The login with GitHub requires the following properties:

```properties
spring.security.oauth2.client.registration.github.client-id=<github_client_id>
spring.security.oauth2.client.registration.github.client-secret=<github_client_id>
```

### GitLab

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

### Redirection to Front-End

The social login relies on OAuth2/OIDC and is held by the Back-End. 
After a successfull or failed authentication with a social network, the Back-End redirects to the Front-End.

The Back-End uses the following methods to redirect to the Front-End, in this order:
- a given _redirect_uri_ query parameter given by the Front-End to the Back-End in the authorization request (e.g http://localhost:8080/api/oauth2/authorization/github?redirect_uri=localhost:4200/login).
- the referer in this authorization, but it can be hidden or lost after a redirection to the ID provider.
- a default target URL, defined in the Back-End

The first option is currently used. 

The other options are defined by the following properties:

```properties
application.authentication.oauth2.defaultTargetUrl=http://localhost:4200/login
application.authentication.oauth2.useReferer=false
```

### Name Parsing Strategy

By default, the user first name and last name is parsed from the ID provider considering the format "Firstname Lastname".

Suricate is also able to parse the first name and last name based on the case (upper/lower) with the following property: 

```properties
application.authentication.socialProvidersConfig.<provider>.nameCaseParse=true
```

## Personal Access Token

It is possible to generate personal access tokens from the application. The following properties are used for the generation and verification:

```properties
application.authentication.pat.prefix=sup
application.authentication.pat.checksumSecret=changeit
```

Update the _checksumSecret_ with a different secret per environment.

The _prefix_ is used by the application to identify the token type and parse it.

# 📓 Custom configuration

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