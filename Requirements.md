### OSX
* XCode Development tools - Install XCode development tools with the command `xcode-select --install`.  This includes Ruby and Python.  This command is idempotent, so you can run it multiple times to the same effect.
* Homebrew - The easiest way to install Docker (as well as the majority of development tools on OSX) is to use a package manager.  Install [HomeBrew](http://brew.sh/) using the ruby command at the bottom of the screen.
* Git - To access the code in this repository, make sure to install Git.  For a simple package install, you must first install Homebrew, then run the installation command `brew install git`
* VirtualBox - Download and run the installer from [VirtualBox](https://www.virtualbox.org/wiki/Downloads).
* Docker - Docker is used for Linux Container Management and Boot2docker is used for managing a tiny linux container in VirtualBox. This allows you to spool up a preconfigured machine with a simple command.  Docker requires Virtualbox to be installed.  For a simple package install, you must first install Homebrew, then run the installation command `brew install docker boot2docker`.  For detailed installation instructions, go to the [Docker Installation pages](https://docs.docker.com/installation/).
* MongoDB - You will need the mongo shell client tools to connect to the MongoDB instance. For a simple package install, you must install Homebrew first, then run the installation command `brew install mongodb`

### Debian Linux
* Git - To access the code in this repository, make sure to install Git.  For simple package install, run the installation command `sudo apt-get install git`
* Docker - Docker and Boot2Docker are used for Linux Container Management. This allows you to spool up a preconfigured machine with a simple command.  For simple package install, you must first install Homebrew, then run the installation command `sudo apt-get install docker.io`.  For detailed installation instructions, go to the [Docker Installation pages](https://docs.docker.com/installation/).
* MongoDB - You will need the mongo shell client tools to connect to the MongoDB instance. For simple package install, run the installation command `sudo apt-get install mongodb-org-shell`

### Redhat Linux
* Git - To access the code in this repository, make sure to install Git.  For simple package install, run the installation command `sudo yum install git`
* Docker - Docker and Boot2Docker are used for Linux Container Management. This allows you to spool up a preconfigured machine with a simple command.  For simple package install, you must first install Homebrew, then run the installation command `sudo yum install docker`.  For detailed installation instructions, go to the [Docker Installation pages](https://docs.docker.com/installation/).
* MongoDB - You will need the mongo shell client tools to connect to the MongoDB instance. For simple package install, run the installation command `sudo rpm install mongodb-org-shell`

### Windows
* Git and MSYS-Git (a.k.a. Git Shell) - Install using the [Microsoft Installer (MSI)](http://git-scm.com/download/win)
* VirtualBox - Download and run the installer from [VirtualBox](https://www.virtualbox.org/wiki/Downloads).
* Boot2Docker and Docker - Install using the newest [Microsoft Installer (MSI)](https://github.com/boot2docker/windows-installer/releases).
* MongoDB - You will need the mongo shell client tools to connect to the MongoDB instance.  To do this, install the MongoDB using the appropriate installer from the [10gen downloads page](http://www.mongodb.org/downloads)



