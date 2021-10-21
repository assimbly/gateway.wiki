This page describes how to set up and build Assimbly for developers.

## The project

Assimbly uses two Github repositories: 

* https://github.com/assimbly/connector/ 
* https://github.com/assimbly/gateway 

The **Connector** contains all integration logic (Apache Camel and Apache ActiveMQ) and the **Gateway** contains the web application to manage and configure Assimbly Connector from the browser. The main technologies of the Gateway are:

* Backend: Spring Boot
* Frontend: Angular 8+

You can develop it with any editor or IDE. We use [Spring Tools 4](https://spring.io/tools), but you can of course choose other IDE's like Intellij, Eclipse or Visual Studio Code. 

The project activity can be tracked here:

* [https://gitmemory.com/assimbly](https://gitmemory.com/assimbly)

## Prerequisites

Before you can build the project, you must install and configure the following prerequisites on your machine:

1) [JDK 11](https://adoptopenjdk.net)
2) [GIT](https://git-scm.com/downloads)
3) [Maven](https://maven.apache.org/download.cgi)
4) [NodeJS](https://nodejs.org/en/download/)
5) [YARN](https://classic.yarnpkg.com/en/docs/install/#windows-stable)

If you are on Windows you can also [download and run](https://github.com/assimbly/documentation/releases/download/1.0.0/setup_assimbly_dev_environment.ps1) a PowerShell script (Powershell v5 or higher is needed). This script will download and install all prerequisites.

### Optional install

Jhipster 6.8: (https://www.jhipster.tech/installation/)



# Building the project

## Assimbly connector

Here are the steps to setup [Assimbly Connector](https://github.com/assimbly/connector)

### git

```
git clone https://github.com/assimbly/connector.git
git fetch
git checkout -t origin/develop
```

### maven

```mvn clean install```

_Note 1:_ Assimbly uses the Oracle driver that is downloaded from Oracle's own Maven Repository. If you don't have the Oracle Maven repository configured, you can also uncomment the Oracle dependencies/plugin in the pom.xml of the connectorModule.

_Note 2:_ To compile with with a specifiek JDK we have a toolchains.xml in our .m2 directory. 


**Toolchains.xml Example:**


```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>

<toolchains>
	<!-- JDK toolchains -->
	<toolchain>
		<type>jdk</type>
		<provides>
			<version>8</version>
		</provides>
		<configuration>
			<jdkHome>C:\\Program Files\\Java\\jdk1.8.0_172</jdkHome>
		</configuration>
	</toolchain>
	<toolchain>
		<type>jdk</type>
		<provides>
			<version>11</version>
		</provides>
		<configuration>
			<jdkHome>C:\\Program Files\\AdoptOpenJDK\\jdk-11.0.9.101-hotspot</jdkHome>
		</configuration>
	</toolchain>
</toolchains>
```


## Assimbly gateway

Here are the steps to setup: [Assimbly Gateway](https://github.com/assimbly/gateway). The setup of the connector needs to be finished.

### git

```
git clone https://github.com/assimbly/gateway.git
git fetch
git checkout -t origin/develop
```

### Gradle

```./gradlew```


### Running backend and frontend seperately

When running in a separate terminal you can run the backend/frontend separately:

Backend: ```gradlew -x webpack```
Frontend: ```npm start```


## Building for production

To optimize the gateway application for production, run:

    ./gradlew -Pprod clean bootJar

For Windows use "gradlew.bat".

To only release the **connector** application for production, run:

    ./gradlew -Pconnector=true -Pprod clean bootJar

To only release the **broker** application for production, run:

    ./gradlew -Pbroker=true -Pprod clean bootJar

The jar file is place in /gateway/build/libs. The -Pprod flag will concatenate and minify the client CSS and JavaScript files. It will also modify `index.html` so it references these new files.

To ensure everything worked, run:

    java -jar build/libs/*.war

Then navigate to [http://localhost:8080](http://localhost:8080) in your browser.

## Testing

To launch your application's tests, run:

    ./gradlew test

## Using Docker to simplify development (optional)

You can use Docker to improve your JHipster development experience. A number of docker-compose configuration are available in the [src/main/docker](src/main/docker) folder to launch required third party services.

For example, to start a mysql database in a docker container, run:

    docker-compose -f src/main/docker/mysql.yml up -d

To stop it and remove the container, run:

    docker-compose -f src/main/docker/mysql.yml down

You can also fully dockerize your application and all the services that it depends on.
To achieve this, first build a docker image of your app by running:

    ./gradlew bootRepackage -Pprod buildDocker

Then run:

    docker-compose -f src/main/docker/app.yml up -d

For more information refer to [Using Docker and Docker-Compose][], this page also contains information on the docker-compose sub-generator (`jhipster docker-compose`), which is able to generate docker configurations for one or several JHipster applications.


## Add a new Camel component

Apache Camel has a lot more [components](https://github.com/apache/camel/tree/master/components) available than supported by Assimbly. To support an extra component there are two steps.

First is adding the maven dependencies to the pom.xml of [Assimbly Connector](https://github.com/assimbly/connector). Then rebuild the project with: mvn install.

The second step is to add the component to the gateway. This has to be added to the following files:

* In the backend: src\main\java\org\assimbly\gateway\domain\enumeration\EndpointType.java
* In the frontend (src\main\webapp\app\shared\camel\component-type.ts

Now rebuild the gateway as well and test the component. Some components work out-of-the-box other needs some extra requirements (which means some coding :) ).

## JHipster

Assimbly gateway was generated using JHipster 6.8.0, you can find documentation and help at [http://www.jhipster.tech/documentation-archive/v6.8.0](http://www.jhipster.tech/documentation-archive/v6.8.0).

[JHipster Homepage and latest documentation]: http://www.jhipster.tech