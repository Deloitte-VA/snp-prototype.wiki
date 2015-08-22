Make sure your [requirements](Requirements-(for-OSX)) are installed.


**Running Docker Machine:**

1. Open an OSX terminal window

2. Run `docker-machine create --driver virtualbox default`

    _This will create a lightweight Linux Virtual Machine image within VirtualBox.  You can adjust the driver to point to another virtual machine, such as VMWare Fusion, if you would like.  If this has already been created, it will throw an error which can be ignored._

3. Map the directory `/data` to data and the virtual machine memory to at least 6GB, using VirtualBox, using the settings.
![Map Drive](map-drive.png)

4. Run `docker-machine start default`

     _This will start the virtual machine within VirtualBox._

5. Run `eval "$(docker-machine env default)"`

     _This will set the necessary environment variables._

6. Run `docker-machine ssh default`

     _This will connect the the docker virtual machine using SSH_

7. Run `sudo mkdir /data && mount -t vboxsf data /data/`

     _This mounts a directory on your local filesystem to the Linux virtual machine._

8. Run `exit`.

     _To exit the Virtual Machine_

**Starting MongoDB**

1. Run `docker run -d -p 27017:27017 --name deloitte-mongodb deloitteva/docker-mongodb`

    _This will start up a server container and let it run in the background._

**Running MongoDB Queries**

1. Run `docker run -it --name deloitte-mongodb-client --link deloitte-mongodb:mongo --rm deloitteva/docker-mongodb-client`

    _This will start up a client container that will be running Mongo Shell and allow you to interact with it._

2. Execute your Mongo shell queries

**Running Tomcat Application Container**

1. Run `docker run -it -p 8080:8080 --rm --link deloitte-mongodb:mongo -v /data:/data deloitteva/docker-snp`

    _This will start up the tomcat application container with the web application loaded.  Note that it is assumed that you have downloaded the data files to the /data directory.  Please adjust this accordingly.  Once the system has started up (which can take a couple of minutes), REST points can then be accessed via the [REST API](REST-API-Documentation).  Please note that the IP address can be determined by running `docker-machine ip default`.  For example, your full address will be something to the nature of `http://192.168.99.100:8080/snpweb/`_

**Exit/Stop/Cleanup**

1. In the **Mongo shell**, type `exit` when you are done executing queries.
2. Run `docker kill deloitte-mongodb`
    _This will stop the mongo server container._
3. Run `docker rm deloitte-mongodb`
    _This will help to cleanup and avoid issues starting another container with the same name going forward._