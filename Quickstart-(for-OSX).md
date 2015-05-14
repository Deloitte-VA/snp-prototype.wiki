Make sure your [requirements](Requirements-(for-OSX)) are installed.


**Running Boot2Docker:**

1. Open an OSX terminal window

2. Run `boot2docker init`

    _This will create a lightweight Linux Virtual Machine image within VirtualBox.  If this has already been created, it will throw an error which can be ignored._ 

3. Run `boot2docker up`
     _This will start the virtual machine within VirtualBox._

4. Run `eval "$(boot2docker shellinit)"`
     _This will set the necessary environment variables._

**Starting MongoDB**

1. Run `docker run -d -p 27017:27017 --name snp-mongodb jlgrock/snp-prototype-mongodb`

    _This will start up a server container and let it run in the background._

**Running MongoDB Queries**

1. Run `docker run -it --name snp-mongodb-client --link snp-mongodb:mongo --rm jlgrock/snp-prototype-mongodb-client`

    _This will start up a client container that will be running Mongo Shell and allow you to interact with it._

2. Execute your Mongo shell queries

**Running Tomcat Application Container**

1. Run `docker run -it -p 8080:8080 --rm --link snp-mongodb:mongo jlgrock/snp-prototype-tomcat`

    _This will start up the tomcat application container with the web application loaded.  These can then be accessed via the [REST API](REST-API-Documentation)_

**Exit/Stop/Cleanup**

1. In the **Mongo shell**, type `exit` when you are done executing queries.
2. Run `docker kill snp-mongodb`
    _This will stop the mongo server container._
3. Run `docker rm snp-mongodb`
    _This will help to cleanup and avoid issues starting another container with the same name going forward._