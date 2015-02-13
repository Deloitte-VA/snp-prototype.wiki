This project delivers JAR (core-1.0-SNAPSHOT.jar) and WAR (web-1.0-SNAPSHOT.war) files.

JAR and dependency files are needed for applications that use this prototype APIs.
This is done by including the core JAR file into the Maven dependency section, as shown below:

### Attaching the library to your Project
For Maven, add the following dependency:
```
     <dependency>
        <groupId>com.github.jlgrock.snp</groupId>
        <artifactId>core</artifactId>
        <version>0.1</version>
     </dependency>
```

For Gradle, add the following dependency:
```
     compile (group: "com.github.jlgrock.snp", name: "core", version: "${version}")
```

### Deploying the Web Archive

The prototype has a number of restful web services which can be accessed via the web application.  To deploy the web application, [download the WAR](https://oss.sonatype.org/content/repositories/releases/com/github/jlgrock/snp/core/) and place them in a web application server that supports the Servlet 3.0 API (e.g. [Tomcat 8]()).

Currently, there are three domain objects exposed that allow for querying via document id. These domain objects are encounter, patient, and PCE.  Each of these will follow the format `<domain object name>/<id>`.

For example, if an external application retrieves specific patient data, it will invoke the following sample URL after the WAR file has been successfully deployed to `snp-web-0.1`:

```
Example URL: http://localhost:8080/snp-web-0.1/patient/10000001
```

### Sample Demo Programs

In addition to the queries done by the web application, there are a number of manual queries defined.  Sample demo programs in the source code in the package `com.github.jlgrock.snp.core.sample`.


