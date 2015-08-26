### Git
To access the code in this repository, make sure to install Git.  For simple package install, run the installation command `sudo apt-get install git`, `sudo yum install git`, or `sudo dnf -y install git` (depending on your flavor of Linux).  For greater control, you can also install from source [using the following instructions](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

### Docker Machine
The platform for running Docker containers.  Please use the [Docker Machine Install Guide](https://docs.docker.com/machine/install-machine/#on-linux) for installation instructions.

### Docker
Docker is a set of tools used for Linux Container Management (LXC). This allows you to spool up a preconfigured container within a virtual machine with a simple command.  This gives consistency of environment.  Docker requires a virtual machine management tool to be installed, such as Virtualbox. For simple package install, run the installation command `sudo apt-get install docker.io`, `sudo yum install docker`, or `sudo dnf -y install docker`.  For detailed installation instructions, go to the [Docker Installation pages](https://docs.docker.com/installation/).

### MongoDB (Optional)
You will need the mongo shell client tools to connect to the MongoDB instance.  However, you can use Docker for this as well, which is why this is optional.  Please see the Quickstart instructions for using MongoDB client for an example. For simple package install, run the installation command `sudo apt-get install mongodb-org-shell`

### Install the Ochre Database with Newton's Cradle and Indexes

To choose a version, you should use the one that is listed in the property solor.version in the [pom.xml](https://github.com/Deloitte-VA/snp-prototype/blob/snp-0.3/pom.xml).  When it prompts you for a version, this should be `1.11` for snp version 0.3, for example.  Next, when you choose a path, the suggested path is `/data`, otherwise you may need to translate that path in the rest of the instructions.

via curl

```
sh -c "$(curl -fsSL https://raw.github.com/Deloitte-VA/snp-prototype/master/download.sh)"
```

via wget

```
sh -c "$(wget https://raw.github.com/Deloitte-VA/snp-prototype/master/download.sh -O -)"
```