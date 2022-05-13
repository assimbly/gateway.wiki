## Installation

### Prerequisites

[Java](https://adoptopenjdk.net/) (Version 11)

### Standalone

1) Get the latest [release](https://github.com/assimbly/gateway/releases).
2) Open a terminal.
3) CD to the directory which contains "gateway-[version].jar" (for example: cd C:\users\user\Download).
4) Start the application:

`java -jar gateway-[version].jar`

Assimbly can also be started by double-clicking the jar file. To use double-clicking the JAVA_HOME environment variable must be set. If you cannot double-click the jar file, you may try [jarfix](https://johann.loefflmann.net/de/software/jarfix/index.html#Download). 
When starting Assimbly by double-click the logs can only be viewed from the  file system (i.e. tail -f) or the GUI.

### Windows Powershell
 
Install Assimbly including Java using a Powershell script:

1) [Download](https://github.com/assimbly/documentation/releases/download/1.0.0/install_assimbly.ps1) the script.
2) Open a [Powershell](https://github.com/PowerShell/PowerShell) and cd  to download directory (for example cd "C:\users\myusername\Downloads").
3) Run the script:

`.\install_assimbly.ps1`

### Windows Service

Assimbly can also be installed as a Windows Service. 

1) Download [winsw](https://github.com/kohsuke/winsw/releases)
2) Rename "gateway-version.jar" to "gateway.jar"
3) Rename winsw file WinSW.NET4 to "gateway.exe"
4) Create a configuration XML file:

```xml
 <configuration>
	<!-- Mandatory fields -->
	<id>assimbly-gateway</id>
	<name>Assimbly Gateway</name>
	<description>Message gateway</description>
	<!-- Set alternative path to Java executable -->
    <!--<executable>D:\gateway\java\jdk11\bin\java.exe</executable>-->
	<executable>java</executable>
	<!-- Optional fields. For all options check: https://github.com/kohsuke/winsw -->
    <arguments>-Dserver.port=8090 -jar "gateway.jar"</arguments>	
	<startmode>Automatic</startmode>
	<logpath>%BASE%\logs</logpath>
	<log mode="roll-by-time">
	  <pattern>yyyyMMdd</pattern>
	</log>
 </configuration>
```
5) Open CMD as administrator and cd to the gateway directory then use following command:
   
`         gateway.exe install`

Note: Alternatively you can use [nssm](https://nssm.cc/) to install Assimbly as a Windows service.


### Docker

Note: The docker will start an older 1.x version of Assimbly (will be updated)

Assimbly can also be started from Docker:

docker run --name assimbly -p 8080:8080 skin27/assimbly:latest

When started, the gateway can be reached at the following URL:

[http://localhost:8080](http://localhost:8080)

[More info](https://github.com/assimbly/gateway/wiki/Docker)


