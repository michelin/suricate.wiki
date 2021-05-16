In this tutorial, we describe how to setup your local development environment.

## 📜 Requirements 

To set up a local development environment, you need to have:
* Java 8. You can download the AdoptOpenJDK distribution [here](https://adoptopenjdk.net/).
* Maven. Download it from [the official website](https://maven.apache.org/download.cgi) and follow [this tutorial](https://maven.apache.org/guides/getting-started/windows-prerequisites.html) to install it
* Node.js (10.13.x/12.11.x or later minor version) and npm on your machine. Follow [this tutorial](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) to install them.

## 🔧 Step 1: Setup local environment

* Clone the repository
* Switch to [the latest released tag](https://github.com/michelin/suricate/releases/latest)
* Install the Back-End & Front-End dependencies.

```bash
git clone https://github.com/suricate-io/suricate.git
cd suricate
git checkout v2.x.x # The latest tag should be used
mvn package
npm install
```