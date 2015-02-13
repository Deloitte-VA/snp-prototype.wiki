Note: Pre-requirements (listed below) are needed before creating the JAR/WAR files.

### Pre-requirements:
- Connecting to the MongoDB Instance
- Managing Docker Images
- Managing Docker Containters
- Managing the MongoDB Instance
- Requirements 

### Steps:
- Execute the following commands In the [SNP](https://github.com/jlgrock/snp-prototype) Repository (in order):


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


- The next command will prompt for user interaction.  Set the version number (0.2, 0.3, 1.0, etc) and tag (snp-0.1, snp-0.2, snp-1.0, etc):
```
mvn clean deploy release:clean release:prepare release:perform
```

- Log into: _https://oss.sonatype.org/index.html#stagingRepositories_

- Make sure that all release artifacts are validated by clicking on the "Close" button (Nexus repository will check with Maven Central)

- Once completed, click the "Release" button (This will allow world access (via Maven)

- In order to download the published artifacts, click on the following links:
_https://oss.sonatype.org/content/repositories/releases/com/github/jlgrock/snp/core/_
_https://oss.sonatype.org/content/repositories/releases/com/github/jlgrock/snp/web/_

In the [wiki repository](https://github.com/jlgrock/snp-prototype/wiki), run the following:
```
git tag -a <version>
``` 
To push the tag:
```
git push origin <version>
```