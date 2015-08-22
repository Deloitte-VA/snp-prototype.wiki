This project delivers a number of build artifacts to help developers to use MongoDB queries.  

### Using the application
Although we make it very easy to use the web application independently, it is much easier to use the Docker containers to get started.  Should you decide to set up in your own environment, you can use the Docker environment as a template and modify to suit your needs.  To use the Docker environments, please see either the Quickstart guides (appropriate to your OS) or the entry on [Managing-Docker-Containers](Managing-Docker-Containers)

### Attaching the library to your Project
JAR and dependency files are needed for applications that use this prototype APIs.  The easiest way to do this is via a build tool, such as Maven or Gradle.

For Maven, add the following dependency:
```
<dependency>
    <groupId>com.github.jlgrock.snp</groupId>
    <artifactId>core</artifactId>
    <version>${snp-version}</version>
</dependency>
```

For Gradle, add the following dependency:
```
compile (group: "com.github.jlgrock.snp", name: "core", version: "${snp-version}")
```

For any other build tools, please refer to [Maven Central](http://search.maven.org/#artifactdetails%7Ccom.github.jlgrock.snp%7Csnp%7C0.1%7Cpom) for the details.

### Deploying the Web Archive

The prototype has a number of restful web services which can be accessed via the web application.  To deploy the web application, [download the WAR](https://oss.sonatype.org/content/repositories/releases/com/github/jlgrock/snp/core/) and place them in a web application server that supports the Servlet 3.0 API (e.g. [Tomcat 7+](http://tomcat.apache.org/whichversion.html)).

Currently, there are three domain objects exposed that allow for querying via document id. These domain objects are encounter, patient, and PCE.  Each of these will follow the format `<domain object name>/<id>`.

For example, if an external application retrieves specific patient data, it will invoke the following sample URL after the WAR file has been successfully deployed to `snp-web-0.1`:

```
Example URL: http://localhost:8080/snp-web-0.1/patient/10000001
```

For more information about the REST APIs, please refer to the entry [REST-API-Documentation](REST-API-Documentation)