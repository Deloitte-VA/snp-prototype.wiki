This repository houses the code for a simple proof of concept of ingesting and processing Health Ontologies into a mongoDB instance. The data included is not accurate, nor representative of the actual data stored in different Health organizations.

There are a number of prerequisites for testing the prototype, which slightly differs per operations system.  Please refer to the appropriate page to install the requisite programs:
* [Requirements for OSX](Requirements-(for-OSX))
* [Requirements for Debian](Requirements-(for-Debian-Linux))
* [Requirements for Redhat](Requirements-(for-Redhat-Linux))
* [Requirements for Windows](Requirements-(for-Windows))

First, [start your MongoDB instance](Starting-the-MongoDB-Instance).  Once this is running, you can test your data and queries.  To test the data, go to the article [Testing the Data](Testing-the-Data).

Once you are done, make sure to [kill](Managing-Docker-Containers#user-content-kill-the-container) and [remove](Managing-Docker-Containers#user-content-remove-the-container) the docker container