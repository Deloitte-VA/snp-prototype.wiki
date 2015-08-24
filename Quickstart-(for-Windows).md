Make sure your [requirements](Requirements-(for-Windows)) are installed.

**Running Docker Machine**

1. Once the applications have been installed, open MSYS-Git, also known as Git Bash.
2. In the **Docker Machine Terminal**, run the command `docker-machine create --driver virtualbox default --virtualbox-memory "6144"`.

    _This will create a lightweight Linux Virtual Machine image within VirtualBox.  You can adjust the driver to point to another virtual machine, such as VMWare Fusion, if you would like.  If this has already been created, it will throw an error which can be ignored._

3. In the **Docker Machine Terminal**, run the command `docker-machine start default`

    _This will start the virtual machine within VirtualBox._

4. In the **Docker Machine Terminal**, run the command `docker-machine ssh default` to connect to the **Docker Virtual Machine**

    _This will allow you to ssh into the Virtual Machine so that you can execute docker commands.  Please note that as soon as you ssh into the docker machine Virtual Machine, you will not be able to run additional docker machine commands.  You will need to open another Git Bash to do that._
5. In the **Docker Machine Terminal**, run the command `docker run -d -p 27017:27017 --name deloitte-mongodb deloitteva/docker-mongodb`

    _This will start up a server container and let it run in the background._ 

**Running MongoDB queries**

6. In the **Docker Machine Terminal**, run the command `docker run -it --name deloitte-mongodb-client --link deloitte-mongodb:mongo --rm deloitteva/docker-mongodb-client`

    _This will start up a client container that will be running Mongo Shell and allow you to interact with it._
7. Execute your Mongo shell queries.

**Running Tomcat Application Container**

1. Run `docker run -it -p 8080:8080 --rm --link deloitte-mongodb:mongo -v /c/mydata:/data deloitteva/docker-snp`

    _This will start up the tomcat application container with the web application loaded.  Note that it is assumed that you have downloaded the data files to the C:\mydata directory.  Please adjust this accordingly.  Once the system has started up (which can take a couple of minutes), REST points can then be accessed via the [REST API](REST-API-Documentation)_

**Exit/Stop/Cleanup**

1. In the **Mongo shell**, type `exit` when you are done executing queries.

    _This will both exit the mongo shell, as well as delete the container that was executing the mongo queries._
2. In the **Docker Virtual Machine**, run `docker kill deloitte-mongodb`

    _This will stop the mongo server container._
3. In the **Docker Virtual Machine**, run `docker rm deloitte-mongodb`

    _This will help to cleanup and avoid issues starting another container with the same name going forward._