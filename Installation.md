## Backend application

1. Download and install [maven](https://maven.apache.org/download.cgi)
2. Run the following commands

```bash
### Under "suricate" folder
## Switch to backend project
$ cd backend

## Create the binary
$ mvn package

## Run project
# Default environment
$ java -jar ./target/monitoring.jar
# Dev environment
$ java -jar -Dspring.profiles.active=dev ./target/monitoring.jar
```
### Configuration

With the default Spring profile the backend

* use an H2 in memory database
* load all widgets from GitHub
* Use Database user access

## Frontend application (using YARN)

1. Download and install [Yarn](https://yarnpkg.com/latest.msi) (this soft allow you to use NPM packages)
2. Run the following commands

```bash
### Under "suricate" folder
## Switch to frontend project
$ cd frontend

## import dependencies
$ yarn install

## Run the project
$ yarn start
```

The application is accessible on <http://localhost:4200/>  
If you have no access create a new account on the application.

## Frontend application (using NPM)

1. Download and install [NodeJs](https://nodejs.org/en/download/) (this soft allow you to use NPM packages)
2. Run the following commands

```bash
### Under "suricate" folder
## Switch to frontend project
$ cd frontend

## import dependencies
$ npm install

## Run the project
$ npm start
```

The application is accessible on <http://localhost:4200/>  
If you have no access create a new account on the application.