The SNP project delivers JAR (core-1.0-SNAPSHOT.jar) and WAR (web-1.0-SNAPSHOT.war) files.

The application that wants to use  SNP APIs (to use SNP core functionalists) needs to put the JAR file and the dependency JARs. In order to do so you would include the core JAR file in the Maven dependency section as follows:

     <dependency>

        <groupId>com.github.jlgrock.snp</groupId>

        <artifactId>core</artifactId>

        <version> 1.0-SNAPSHOT</version>

     </dependency>

For sample usage of the classes in the core SNP JAR, one can refer to sample demo programs in the source code (e.g., com.github.jlgrock.snp.core.sample.PocDemo2 Java program)

The WAR file (web-1.0-SNAPSHOT.war) would be used to deploy the web application (REST web services), on an application server such as Tomcat, so external applications can invoke the deployed web service (via corresponding URL) to interact with the SNP. 

For example, if an external application wants to get certain patient data, it can invoke the following URL after the WSR file has been successfully deployed:

http://<host>:<port>/web-1.0-SNAPSHOT/patient/<patientID> 
(For example, http://localhost:8080/web-1.0-SNAPSHOT/patient/10000001)
