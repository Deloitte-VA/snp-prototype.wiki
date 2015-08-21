Make sure your [requirements for RedHat](Requirements-(for-Redhat-Linux)) or [requirements for Debian](Requirements-(for-Debian-Linux)) are installed.

**Starting up a Server Container as an Administrator**

1. Open a terminal window
2. Run `sudo docker run -d -p 27017:27017 --name deloitte-mongodb deloitteva/docker-mongodb`

    _This will start up a server container and let it run in the background._

**Running MongoDB Queries**

1. Run `sudo docker run -it --name deloitte-mongodb-client --link deloitte-mongodb:mongo --rm deloitteva/docker-mongodb-client`

    _This will start up a client container that will be running Mongo Shell and allow you to interact with it._
2. Execute your Mongo shell queries

**Running Tomcat Application Container**

1. Run `sudo docker run -it -p 8080:8080 --rm --link deloitte-mongodb:mongo -v /mydata:/data deloitteva/docker-snp`

    _This will start up the tomcat application container with the web application loaded.  Note that it is assumed that you have downloaded the data files to the /mydata directory.  Please adjust this accordingly.  Once the system has started up (which can take a couple of minutes), REST points can then be accessed via the [REST API](REST-API-Documentation)_

**Exit/Stop/Cleanup Commands**

1. In the **Mongo shell**, type `exit` when you are done executing queries.

2. Run `sudo docker kill deloitte-mongodb`

    _This will stop the mongo server container._

3. run `sudo docker rm deloitte-mongodb` to cleanup

    _This will help to cleanup and avoid issues starting another container with the same name going forward._