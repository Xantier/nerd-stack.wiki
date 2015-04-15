This repository contains all source code for the actual implementation of the skeleton. To start using this, please refer to the installer [still under construction] which let's you choose few options, including your database implementation. 

####Environment ####
The tools of the trade for this application development stack are node.js, git and your preferred database implementation. 
You can install node.js for Windows or Mac from https://nodejs.org/download/
For Linux you can follow instructions on https://github.com/joyent/node/wiki/Installation

To install git you can download it from http://git-scm.com/downloads or use your package manager to install it.

####Databases####
The application contains multiple implementations of databases. After you have decided which database to use you need to have it running on your local machine to be able to start developing your next big web application with NERD stack. Installation instructions for different databases:

- [PostgreSql](https://wiki.postgresql.org/wiki/Detailed_installation_guides)
- [MySql](https://dev.mysql.com/doc/refman/5.1/en/installing.html)
- [SQLite3](http://www.tutorialspoint.com/sqlite/sqlite_installation.htm)
- [CouchDB](http://docs.couchdb.org/en/latest/install/)
- [MongoDB](http://docs.mongodb.org/manual/installation/#installation-guides)
- [Neo4j](http://neo4j.com/docs/stable/server-installation.html) 
- [Redis (Windows not officially supported)](http://redis.io/download)
- [RethinkDB (Not available on Windows)](http://rethinkdb.com/docs/install/)

###Configuration###
You can select your database implementation by modifying configuration file called config.json in app/config/ folder. In the file replace the db attribute with your chosen implementation. Actual DB settings are listed below under their respective names. Please make sure to setup your system how you have configured your database itself. Good things to change are hostname, database name and user credentials.