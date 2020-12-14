In this tutorial, we describe how to setup your local development environment.

## 📜 Requirements 

To set up a local development environment, you need to have:
* Java 8. You can download the AdoptOpenJDK distribution of the JDK 11 [here](https://adoptopenjdk.net/).
* Maven. Download it from [the official website](https://maven.apache.org/download.cgi) and follow [this tutorial](https://maven.apache.org/guides/getting-started/windows-prerequisites.html) to install it
* Node.js (10.13.x/12.11.x or later minor version) and npm on your machine. Follow [this tutorial](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) to install them.

## 🔧 Step 1: Setup local environment
Clone the repository, switch to the latest developer portal release, and install Back-End & Front-End dependencies.

Before you run the code below, check the current release tag in the Releases section of the repository and replace the sample v2.3.1 value below with it.

```bash
git clone https://github.com/suricate-io/suricate.git
cd suricate
git checkout v2.3.1
mvn package
npm install
```

The application is accessible on <http://localhost:4200/>  
If you have no access yet, create a new account on the application.