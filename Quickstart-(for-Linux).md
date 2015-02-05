1. Make sure your [requirements for RedHat](Requirements-(for-Redhat-Linux)) or [requirements for Debian](Requirements-(for-Debian-Linux)) are installed.
2. Open a terminal window
5. Run `sudo docker run -d -p 27017:27017 --name snp-mongodb jlgrock/snp-prototype-mongodb`

    _This will start up a server container and let it run in the background._
6. Run `sudo docker run -it --name snp-mongodb-client --link snp-mongodb:mongo --rm jlgrock/snp-prototype-mongodb-client`

    _This will start up a client container that will be running Mongo Shell and allow you to interact with it._
7. Execute your Mongo shell queries
8. In the **Mongo shell**, type `exit` when you are done executing queries.
9. Run `sudo docker kill snp-mongodb`

    _This will stop the mongo server container._
10. run `sudo docker rm snp-mongodb` to cleanup

    _This will help to cleanup and avoid issues starting another container with the same name going forward._