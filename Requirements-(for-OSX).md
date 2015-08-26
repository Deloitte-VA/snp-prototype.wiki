### XCode Development tools
Install XCode development tools with the command `xcode-select --install`.  This includes Ruby, Python, the gcc compiler, as well as a number of other fun tools for development.  This command is idempotent, so you can run it multiple times to the same effect.

### Homebrew (optional)
The easiest way to install Docker (as well as the majority of development tools on OSX) is to use a package manager.  Install [HomeBrew](http://brew.sh/) using the ruby command at the bottom of the screen.

### Git
To access the code in this repository, make sure to install Git.  For a simple package install, you must first install Homebrew, then run the installation command `brew install git`.  For greater control, you can also install from source [using the following instructions](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

### VirtualBox (optional)
This is the suggested tool to run Linux Virtual Machines, though you can use whatever VM tool you want that is supported by Docker Machine.  To install VirtualBox, download and run the dmg installer from [VirtualBox](https://www.virtualbox.org/wiki/Downloads).

### Docker Machine
The platform for running Docker containers.  This creates and manages tiny linux containers in VirtualBox (or a number of other Virtual Machines).  Either use the [Docker Machine Install Guide](https://docs.docker.com/machine/install-machine/#os-x-and-windows) or just install via homebrew using the command `brew install docker-machine`.

### Docker
Docker is a set of tools used for Linux Container Management (LXC). This allows you to spool up a preconfigured container within a virtual machine with a simple command.  This gives consistency of environment.  Docker requires a virtual machine management tool to be installed, such as Virtualbox.  For a simple package install, you must first install Homebrew, then run the installation command `brew install docker`.  For detailed installation instructions, go to the [Docker Installation pages](https://docs.docker.com/installation/).

### MongoDB (Optional)
You will need the mongo shell client tools to connect to the MongoDB instance.  However, you can use Docker for this as well, which is why this is optional.  Please see the Quickstart instructions for using MongoDB client for an example.  For a simple package install, you must install Homebrew first, then run the installation command `brew install mongodb`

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