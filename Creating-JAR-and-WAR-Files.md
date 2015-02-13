Note: Pre-requirements (listed below) are needed before creating the JAR/WAR files.

### Pre-requirements:
- Connecting to the MongoDB Instance
- Managing Docker Images
- Managing Docker Containters
- Managing the MongoDB Instance
- Requirements 

### Steps:
- Execute the following commands (in order):


```
cd docker/snp-prototype-mongodb
```

```
docker build -t jlgrock/snp-prototype-mongodb:0.1 .
```

```
docker push jlgrock/snp-prototype-mongodb:0.1
```

```
cd ..
```

```
cd snp-prototype-mongodb-client
```

```
docker build -t jlgrock/snp-prototype-mongodb-client:0.1 .
```

```
docker push jlgrock/snp-prototype-mongodb-client:0.1
```

```
cd ../../snp
```


- The next command will prompt version number (0.2, 0.3, etc) and tag (snp-0.1, snp-0.2, etc):
```
mvn clean deploy release:clean release:prepare release:perform
```

- Log into: __https://oss.sonatype.org/index.html#stagingRepositories__

- Make sure that all release artifacts are validated by clicking on the "Close" button (Nexus repository will check with Maven Central)

- Once completed, click the "Release" button (This will allow world access (via Maven)

- In order to upload artifacts, click on the following links:
_https://oss.sonatype.org/content/repositories/releases/com/github/jlgrock/snp/core/0.1/_
_https://oss.sonatype.org/content/repositories/releases/com/github/jlgrock/snp/web/0.1/_

