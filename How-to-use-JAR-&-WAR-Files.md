This project delivers JAR (core-1.0-SNAPSHOT.jar) and WAR (web-1.0-SNAPSHOT.war) files.

JAR and dependency files are needed for applications that use this prototype APIs.
This is done by including the core JAR file into the Maven dependency section, as shown below:

```
     <dependency>
        <groupId>com.github.jlgrock.snp</groupId>
        <artifactId>core</artifactId>
        <version>0.1</version>
     </dependency>
```
### Sample Demo Programs

Sample demo programs in the source code (e.g., com.github.jlgrock.snp.core.sample.PocDemo2 Java program) refers to classes that are used in the core prototype JAR file.

The WAR file (web-1.0-SNAPSHOT.war) can be used to deploy the web application (REST web services) on an application server (e.g. Tomcat), so that external applications can invoke the deployed web services (via corresponding URL) to interact with the prototype. 

For example, if an external application retrieves specific patient data, it will invoke the following sample URL after the WAR file has been successfully deployed:

```
Format URL: http://<host>:<port>/web-1.0-SNAPSHOT/patient/<patientID>
Example URL: http://localhost:8080/web-1.0-SNAPSHOT/patient/10000001
```

