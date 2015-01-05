1. Make sure your [requirements](Requirements-(for-OSX)) are installed.
2. Open an OSX terminal window
3. Run `boot2docker init`

    _This will create a lightweight Linux Virtual Machine image within VirtualBox.  If this has already been created, it will throw an error which can be ignored._ 
4. run `boot2docker up`

     _This will start the virtual machine within VirtualBox._
5. run `docker run -d -p 27017:27017 --name snp-mongodb jlgrock/snp-prototype-mongodb`

    _This will start up a server container and let it run in the background._
6. run `docker run -it --link snp-mongodb:mongo --rm mongo sh -c 'exec mongo "$MONGO_PORT_27017_TCP_ADDR:$MONGO_PORT_27017_TCP_PORT/test"'`

    _This will start up a client container that will be running Mongo Shell and allow you to interact with it._
7. Execute your Mongo shell queries
8. In the **Mongo shell**, type `exit` when you are done executing queries.
9. Run `docker kill snp-mongodb`

    _This will stop the mongo server container._
10. Run `docker rm snp-mongodb`

    _This will help to cleanup and avoid issues starting another container with the same name going forward._