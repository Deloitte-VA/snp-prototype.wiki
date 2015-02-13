### Build Tool: Maven
This prototype is a Maven project. The Maven build tool was used in order to develop the project's artifacts (JAR and WAR files) via a build script (pom.xml). 

As the project is being built, Maven ensures that all JAR file dependencies are available in the local repository. The dependency files are specified in a Maven script file; if any dependencies are not present within the local repository, they will be automatically be downloaded from Maven Central.

Listed below are the key JAR file dependencies for this prototype:

- spring-core  (For spring dependency injection functionality)

- spring-webmvc (For web application functionality such as web services deployment via WAR file)

- spring-boot (For automatic configuration of beans in the application, i.e., dynamically wiring up necessary beans and settings and applying them to your application context)

- mongo-java-driver  (For Mongo DB interfacing functionality)

- jackson-core (For conversion between JSON and Java objects to deal with MongoDB)

- slf4j and log4j  (For logging functionality)

- junit (For automated testing during build)

- mockito (For mocking test data for automated testing during build)