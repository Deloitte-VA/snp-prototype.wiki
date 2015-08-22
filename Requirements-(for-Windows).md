### Git and MSYS-Git (a.k.a. Git Bash)
Install using the [Microsoft Installer (MSI)](http://git-scm.com/download/win)

### VirtualBox
Download and run the installer from [VirtualBox](https://www.virtualbox.org/wiki/Downloads).

### Docker Machine
The platform for running Docker containers.  This creates and manages tiny linux containers in VirtualBox (or a number of other Virtual Machines).  Either use the [Docker Machine Install Guide](https://docs.docker.com/machine/install-machine/#os-x-and-windows) or just install via homebrew using the command `brew install docker-machine`.

### Docker
Install using the newest [Microsoft Installer (MSI)](https://docs.docker.com/windows/step_one/).

### MongoDB (optional)
You may want the mongo shell client tools to connect to the MongoDB instance.  However, you can use Docker for this as well, which is why this is optional. To install this, download and execute the appropriate installer from the [10gen downloads page](http://www.mongodb.org/downloads)

### Install the Ochre Database with Newton's Cradle and Indexes
Note that we are using v1.11 in this script.  Please adjust it to make it match the version specified in the solor.version property in the [pom.xml file](https://github.com/Deloitte-VA/snp-prototype/blob/master/pom.xml).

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