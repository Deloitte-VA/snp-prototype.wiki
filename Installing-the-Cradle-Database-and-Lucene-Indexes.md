Note that we are using v1.8 in this script.  Please adjust it to make it match the version specified in the solor.version property in the [pom.xml file](https://github.com/Deloitte-VA/snp-prototype/blob/master/pom.xml).

1. Create a top level directory (e.g. "/data")

1. Create a directory (of your choosing) for the file uploads. (e.g. _/data/uploads_)

1. Create a directory (of your choosing) for the database and make sure that you are in this directory. (e.g. _/data/object-chronicles_)

1. Create a directory (of your choosing) for the indexes and make sure that you are in this directory. (e.g. _/data/search_)

1. Download the cradle database using the following command:
  ```
  mvn org.apache.maven.plugins:maven-dependency-plugin:2.10:get \
      -DremoteRepositories=http://myrepo.com/ \
      -DgroupId=gov.vha.solor.modules \
      -DartifactId=snomed \
      -Dclassifier=all.cradle \
      -Dversion=1.8 \
      -Dpackaging=zip
  ```

1. Download the Lucene indexes using the following command:
  ```
  mvn org.apache.maven.plugins:maven-dependency-plugin:2.10:get \
      -DremoteRepositories=http://myrepo.com/ \
      -DgroupId=gov.vha.solor.modules \
      -DartifactId=snomed \
      -Dclassifier=all.lucene \
      -Dversion=1.8 \
      -Dpackaging=zip
  ```

1. Extract the cradle database from your .m2 repository to your database folder and copy the object-chronicles data to your folder. This will be a command something like the following:

    ```
    cd /data && unzip ~/.m2/repository/gov/vha/solor/modules/snomed/1.8/snomed-1.8-all.cradle.zip -d /data/ && mv /data/snomed-1.8-all.data/object-chronicles/* /data/object-chronicles && rm -rf /data/snomed-1.8-all.data/
    ```

1. Extract the lucene indexes from your .m2 repository to your indexes folder. This will be a command something like the following:

    ```
    cd /data && unzip ~/.m2/repository/gov/vha/solor/modules/snomed/1.8/snomed-1.8-all.lucene.zip -d /data/ && mv /data/snomed-1.8-all.data/search/* /data/search && rm -rf /data/snomed-1.8-all.data
    ```


1. If you plan on developing with this code, utilizing the maven jetty plugin, you will need to add the following to your [settings.xml](https://maven.apache.org/settings.html) (replacing the paths with the ones you picked earlier):
  ```
  ...
    <profiles>
      ...
      <profile>
        <id>snp-development-config</id>
        <properties>
          <default.dir.location>/Your/Upload/Location/Here</default.dir.location>
          <default.chronicle.location>/Your/Chronicle/Location/Here</default.chronicle.location>
          <default.index.location>/Your/Upload/Index/Here</default.index.location>
        </properties>
      </profile>
      ...
    </profiles>
    ...
    <activeProfiles>
      ...
      <activeProfile>snp-development-config</activeProfile>
      ...
    </activeProfiles>
  ...
  ```