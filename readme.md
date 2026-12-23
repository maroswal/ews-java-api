# Getting Started with the EWS Java API

[![Gitter](https://badges.gitter.im/JoinChat.svg)](https://gitter.im/OfficeDev/ews-java-api?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

[![Build Status](https://travis-ci.org/OfficeDev/ews-java-api.svg)](https://travis-ci.org/OfficeDev/ews-java-api) [![codecov.io](https://codecov.io/github/OfficeDev/ews-java-api/coverage.svg?branch=master)](https://codecov.io/github/OfficeDev/ews-java-api?branch=master)

The Exchange Web Services (EWS) Java API provides a managed interface for developing Java applications that use EWS.
By using the EWS Java API, you can access almost all the information stored in an Office 365, Exchange Online, or Exchange Server mailbox. However, this API is in sustaining mode, the recommended access pattern for Office 365 and Exchange online data is [Microsoft Graph](https://graph.microsoft.com)

## Support statement

Starting July 19th 2018, Exchange Web Services (EWS) will no longer receive feature updates. While the service will continue to receive security updates and certain non-security updates, product design and features will remain unchanged. This change also applies to the EWS SDKs for Java and .NET. More information here: https://developer.microsoft.com/en-us/graph/blogs/upcoming-changes-to-exchange-web-services-ews-api-for-office-365/


## Jakarta EE 11 / WildFly 42 version (`2.1-EE11`)

This branch (`jakarta-ee-11-wildfly-42`) is a fork build targeting Jakarta EE 11 and WildFly 42. It is derived from the `2.1-EAP6` build for JBoss EAP 6.

Changes compared to `2.1-EAP6`:

* **Java 17 or later is required** (compiled with `--release 17`).
* `javax.xml.bind` and `javax.xml.ws` were migrated to `jakarta.xml.bind` and `jakarta.xml.ws` (API 4.0.x). Both APIs are declared with `provided` scope, so WildFly supplies them at runtime. Outside an application server you must add `jakarta.xml.bind-api` and `jakarta.xml.ws-api` yourself.
* The remaining `javax.*` imports (`javax.xml.stream`, `javax.net.ssl`, `javax.naming`, ...) are part of the JDK and are unchanged.
* Apache HttpClient was updated to 4.5.14 (HttpCore 4.4.16).
* Added Olson to Windows time zone mappings for newer JDK time zones (e.g. `America/Ciudad_Juarez`, `Europe/Kyiv`).
* The animal-sniffer Java 1.6 signature check was removed.

Maven coordinates:

```xml
<dependency>
    <groupId>com.microsoft.ews-java-api</groupId>
    <artifactId>ews-java-api</artifactId>
    <version>2.1-EE11</version>
</dependency>
```

Build the JAR (code, sources and javadoc) with:

```
mvn clean package
```

## Getting started resources

Please see the [Getting Started Guide](https://github.com/OfficeDev/ews-java-api/wiki/Getting-Started-Guide) on our wiki for an introduction to this library.

## Using the library
Please see [this wiki-entry](https://github.com/OfficeDev/ews-java-api/wiki/Getting-Started-Guide#using-the-library) on how to include the library in your project

### Maven / Gradle
For Documentation on how to use _ews-java-api_ with maven or gradle please refer to [this section in our wiki](https://github.com/OfficeDev/ews-java-api/wiki#maven--gradle-integration). 

### Building from source
To build a JAR from the source yourself, please see [this page](https://github.com/OfficeDev/ews-java-api/wiki/Building-EWS-JAVA-API).


This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information, see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.
