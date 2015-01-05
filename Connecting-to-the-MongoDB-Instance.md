 There are a couple of ways to connect to the MongoDB instance, depending on your environment.  If you have MongoDB installed locally, you can connect with your local shell.  However, if you don't have it installed or you don't want to use the one you have installed, you can run a MongoDB container with Docker.

# With MongoDB Installed Locally
If you have a MongoDB client installed, you can connect using your locally installed instance.  This is done using the `mongo` binary.  This will open a client shell.  With the current setup, no authentication information will be required.

## On OSX and Linux
On OSX, run the command `mongo $(boot2docker ip)`

## On Windows
In the windows command prompt, run the command `C:/path/to/mongo.exe <ip_address>` (Substituting `<ip_address>` with the actual ip address - e.g. `C:\mypath\bin\mongo 1.2.3.4`). As mentioned in [Managing the MongoDB Instance](Managing-the-MongoDB-Instance)), you can determine the IP address by typing `boot2docker ip` in the Git Bash.

# Without MongoDB Installed Locally
Running without MongoDB installed is just as easy with Docker containers.  Just run the following command and it will create another container, give you access to it, and remove the container when you are done with it.

## On OSX and Linux
Just run the command (this should be run as `sudo` for Linux):
```
docker run -it --link snp-mongodb:mongo --rm mongo sh -c 'exec mongo "$MONGO_PORT_27017_TCP_ADDR:$MONGO_PORT_27017_TCP_PORT/test"'
```

## On Windows
In the Git Bash, connect to your virtual machine using the command `boot2docker ssh`.

Then you can run the command:
```
docker run -it --link snp-mongodb:mongo --rm mongo sh -c 'exec mongo "$MONGO_PORT_27017_TCP_ADDR:$MONGO_PORT_27017_TCP_PORT/test"'
```
