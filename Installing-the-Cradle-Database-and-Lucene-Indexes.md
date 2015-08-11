## OSX/Linux

via curl

```
sh -c "$(curl -fsSL https://raw.github.com/Deloitte-VA/snp-prototype/master/download.sh)"
```

via wget

```
sh -c "$(wget https://raw.github.com/Deloitte-VA/snp-prototype/master/download.sh -O -)"
```

## Install the Ochre Database with Newton's Cradle and Indexes
Note that we are using v1.11 in these instructions.

1. Create a top level directory (e.g. "C:\data")

1. Create a directory (of your choosing) for the file uploads. (e.g. _C:\data\uploads_)

1. Create a directory (of your choosing) for the database and make sure that you are in this directory. (e.g. _C:\data\object-chronicles_)

1. Create a directory (of your choosing) for the indexes and make sure that you are in this directory. (e.g. _C:\data\search_)

1. Download the cradle database using the following command:
  ```
  mvn org.apache.maven.plugins:maven-dependency-plugin:2.10:get \
      -DremoteRepositories=http://myrepo.com/ \
      -DgroupId=gov.vha.solor.modules \
      -DartifactId=snomed \
      -Dclassifier=all.cradle \
      -Dversion=1.11 \
      -Dpackaging=zip
  ```

1. Download the Lucene indexes using the following command:
  ```
  mvn org.apache.maven.plugins:maven-dependency-plugin:2.10:get \
      -DremoteRepositories=http://myrepo.com/ \
      -DgroupId=gov.vha.solor.modules \
      -DartifactId=snomed \
      -Dclassifier=all.lucene \
      -Dversion=1.11 \
      -Dpackaging=zip
  ```

1. Extract the cradle database from your .m2 repository to your database folder and copy the object-chronicles data to your folder.

1. Extract the lucene indexes from your .m2 repository to your indexes folder.
