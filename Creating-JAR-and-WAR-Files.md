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