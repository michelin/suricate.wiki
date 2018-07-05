With the default Spring profile the backend

* use an H2 in memory database
* load all widgets from GitHub
* Use Database user access

### Dev Mode

In development you can override some configurations :

* Database
* Authentication provider
* Widget folder path

##### Using profiles

When launching the backend with *-Dspring.profiles.active=#env#* argument

1. If *widgets.local.folderPath* in *resources/application-#env#.yml* is not blank, the repository used is the local one
2. Else we get the repository from GitHub

### Database

With the default properties an H2-Console is available :

* URL : *<http://localhost:8080/h2-console>*
* Database access : *jdbc:h2:mem:dev;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE*
* Database Username : *sa*
* Database Password :

You can override database properties by uncommenting and filling the following lines (file : resources/application-dev.yml)

```YAML
# datasource:
#   url:
#   driverClassName:
#   username:
#   password:
```

### Authentication provider

Two types of authentication providers has been implemented : LDAP and DATABASE  
By default authentication is set to DATABASE

You can override these properties by changing *database* to *ldap* in the following lines (file : resources/application-dev.yml) and by uncommenting and filling the ldap properties

``` YAML
### Security (ldap | database) ###
provider: database
###   LDAP Authentication   ###
# ldap:
#  url:
#  userSearchFilter:
#  firstNameAttributName:
#  lastNameAttributName:
#  mailAttributName:
```

### Widgets Management

In development it could be easier to have the Widget repository in local follow the steps if you want to manage it locally :

1. Clone the repo from GitHub : *[Widget Repository](https://github.com/suricate-io/widgets)*
2. Open the file in backend project located at : *resources/application-dev.yml*
3. Add the Widget Repository path to the following line : *widgets.local.folderPath:*

```YAML
#### Example :
widgets.local.folderPath: C:\\my\\widget\\folder\\path
```