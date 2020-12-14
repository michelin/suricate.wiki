In this tutorial, we describe how to setup your local development environment

## Requirements 

To set up a local development environment, you need to have:
* Java 11. You can download the AdoptOpenJDK distribution of the JDK 11 [here](https://adoptopenjdk.net/).
* Maven. Download it from [the official website](https://maven.apache.org/download.cgi) and follow [this tutorial](https://maven.apache.org/guides/getting-started/windows-prerequisites.html) to install it
* Node.js (10.13.x/12.11.x or later minor version) and npm on your machine. Follow [this tutorial](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) to install them.

## Back-End application

1. Download and install [maven](https://maven.apache.org/download.cgi)
2. From the <em>Suricate</em> folder, run the following commands

```bash
# Build the archive
$ mvn package

# Run project
$ java -jar ./target/monitoring.jar
```

## Front-End application
### Using YARN

1. Download and install [Yarn](https://yarnpkg.com/latest.msi)
2. From the <em>Suricate</em> folder, run the following commands

```bash
# Import dependencies
$ yarn install

# Run the project
$ ng serve --open
```

## Frontend application
### Using NPM

1. Download and install [NodeJs](https://nodejs.org/en/download/)
2. From the <em>Suricate</em> folder, run the following commands

```bash
# Import dependencies
$ npm install

# Run the project
$ ng serve --open
```

The application is accessible on <http://localhost:4200/>  
If you have no access create a new account on the application.