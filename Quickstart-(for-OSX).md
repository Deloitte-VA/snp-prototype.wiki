1. Make sure your [requirements](Requirements-(for-OSX)) are installed.
2. open a terminal
3. run `boot2docker init`
4. run `boot2docker up`
5. run `docker run -d -p 27017:27017 --name snp-mongodb jlgrock/snp-prototype-mongodb`
6. run `docker run -it --link snp-mongodb:mongo --rm mongo sh -c 'exec mongo "$MONGO_PORT_27017_TCP_ADDR:$MONGO_PORT_27017_TCP_PORT/test"'`
7. Execute your Mongo shell queries
8. type `exit` when you are done.
9. run `docker kill snp-mongodb` to stop the server
10. run `docker rm snp-mongodb` to cleanup