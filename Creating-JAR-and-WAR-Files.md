Note: Pre-requirements (listed below) are needed before creating the JAR/WAR files.

### Pre-requirements:
- Connecting to the MongoDB Instance
- Managing Docker Images
- Managing Docker Containters
- Managing the MongoDB Instance
- Requirements 

### Steps:
Execute the following commands (in order):

1. 
```
cd docker/snp-prototype-mongodb
```

2. 
```
docker build -t jlgrock/snp-prototype-mongodb:0.1 .
```

3. 
```
docker push jlgrock/snp-prototype-mongodb:0.1
```

4. 
```
cd ..
```

5. 
```
cd snp-prototype-mongodb-client
```

6. 
```
docker build -t jlgrock/snp-prototype-mongodb-client:0.1 .
```

7. 
```
docker push jlgrock/snp-prototype-mongodb-client:0.1
```