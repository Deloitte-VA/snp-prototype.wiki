1. Make sure your [requirements for RedHat](Requirements-(for-Redhat-Linux)) or [requirements for Debian](Requirements-(for-Debian-Linux)) are installed.
2. open a terminal
5. run `sudo docker run -d -p 27017:27017 --name snp-mongodb jlgrock/snp-prototype-mongodb`
6. run `sudo docker run -it --link snp-mongodb:mongo --rm mongo sh -c 'exec mongo "$MONGO_PORT_27017_TCP_ADDR:$MONGO_PORT_27017_TCP_PORT/test"'`
7. Execute your Mongo shell queries
8. type `exit` when you are done.
9. run `sudo docker kill snp-mongodb` to stop the server
10. run `sudo docker rm snp-mongodb` to cleanup