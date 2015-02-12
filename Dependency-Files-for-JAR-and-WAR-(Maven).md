The SNP project is a Maven project, meaning Maven would build the project artifacts (JAR and WAR files) using its build script (pom.xml). When Maven builds the project, it would make sure that all the dependency JAR files are available in the local repository. If any dependency JAR files are not present in the local repository Maven would automatically download them from the internet and populate local repository. The dependency files are specified in the maven script file. For the SNP project there are several dependency JARs. Some key dependency files for the project are:

- spring-core  (For core spring functionality)

- spring-webmvc (For web application functionality such as web services deployment via WAR file)

- spring-boot (For automatic configuration of beans in the application, i.e., dynamically wiring up necessary beans and settings and applying them to your application context)

- mongo-java-driver  (For Mongo DB interfacing functionality)

- jackson-core (For conversion between JSON and Java objects to deal with MongoDB)

- log4j  (For logging functionality)

- junit (For automated testing during build)

- mockito (For mocking test data for automated testing during build)