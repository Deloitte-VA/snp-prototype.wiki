The SNP project delivers JAR (core-1.0-SNAPSHOT.jar) and WAR (web-1.0-SNAPSHOT.war) files.

JAR and dependency files are needed for applications that use Semantic Normalization (SN) Prototype APIs.
This id done by including the core JAR file into the Maven dependency section, as shown below:

```
     <dependency>
        <groupId>com.github.jlgrock.snp</groupId>
        <artifactId>core</artifactId>
        <version>0.1</version>
     </dependency>
```

In order to use classes in the core SN Prototype JAR file, refer to sample demo programs in the source code (e.g., com.github.jlgrock.snp.core.sample.PocDemo2 Java program)

The WAR file (web-1.0-SNAPSHOT.war) can be used to deploy the web application (REST web services), on an application server (e.g. Tomcat) so that external applications can invoke the deployed web services (via corresponding URL) to interact with the SN Prototype. 

For example, if an external application retrieves specific patient data, it will invoke the following sample URL after the WAR file has been successfully deployed:

```
http://<host>:<port>/web-1.0-SNAPSHOT/patient/<patientID>
```
Example URL: _http://localhost:8080/web-1.0-SNAPSHOT/patient/10000001_
