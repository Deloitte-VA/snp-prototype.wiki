There are a number of actions that can be made on Docker images that can be used on a general basis.  This is not an exhaustive list of all of the items that can be done with Docker, but a general reference of the common tasks that will be executed on a regular basis.

If changes have been made to either the infrastructure or the bootstrapped data, it is suggested that you build a new image.  You can also delete unneeded images - mostly you do this to free up hard drive space.  Lastly, you can publish image changes to share with the general community.

## Building the Image
The image should be built with the same name as the previous one, however you can create new ones that suite your need.  An example of creating a new docker image is as follows:

```
docker build -t <DockerHub Username>/<Image Name> <Location of the Dockerfile>
```

For example, the standard way that is used to build the current image is the following:
```
docker build -t jlgrock/snp-prototype-mongodb .
```
## Deleting an Image

## Publishing the Image
```
docker push jlgrock/snp-prototype-mongodb
```