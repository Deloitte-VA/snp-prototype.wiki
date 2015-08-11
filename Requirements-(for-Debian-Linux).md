### Git
To access the code in this repository, make sure to install Git.  For simple package install, run the installation command `sudo apt-get install git`
### Docker
Docker and Boot2Docker are used for Linux Container Management. This allows you to spool up a preconfigured machine with a simple command.  For simple package install, you must first install Homebrew, then run the installation command `sudo apt-get install docker.io`.  For detailed installation instructions, go to the [Docker Installation pages](https://docs.docker.com/installation/).
### MongoDB (Optional)
You will need the mongo shell client tools to connect to the MongoDB instance. However, you can use Docker for this as well, which is why this is optional. For simple package install, run the installation command `sudo apt-get install mongodb-org-shell`

### Install the Ochre Database with Newton's Cradle and Indexes

via curl

```
sh -c "$(curl -fsSL https://raw.github.com/Deloitte-VA/snp-prototype/master/download.sh)"
```

via wget

```
sh -c "$(wget https://raw.github.com/Deloitte-VA/snp-prototype/master/download.sh -O -)"
```