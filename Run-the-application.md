In this tutorial, we describe how to quickly run the Suricate application from the released archives.

## 📜 Requirements

To run the released archives of Suricate, you need to have:

* Java 8. You can download the AdoptOpenJDK distribution [here](https://adoptopenjdk.net/).
* The latest released archive of Suricate. You can download it [here](https://github.com/michelin/suricate/releases/latest).
* A PostgreSQL database if needed (although the app boots with an embedded H2 database by default)

Or

* A docker environment to run the application as a container

## 💨 Launch as JAR

Suricate is released as a JAR archive containing the both Front-End and Back-End parts, so it is possible to run the whole application in just one time.

```bash
java -jar suricate.jar
```

The application is accessible on http://localhost:8080/.

You can sign up to the application, then configure a widgets repository by following [the guide](https://github.com/michelin/suricate/wiki/Startup#-step-4--repositories-configuration).

## 🐳 Launch as container

Starting from Suricate v2.5.0, the application is deployed as Docker image on [Docker Hub](https://hub.docker.com/r/michelin/suricate).

The application can be run using `docker run -p 80:8080 michelin/suricate` or by using the [provided docker compose file](https://github.com/michelin/suricate/blob/dev/docker-compose.yml).