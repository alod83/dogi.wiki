# Welcome to the Dogi-Linking Wiki!

This repository contains the scripts used by the DoGi project to extract links from the Linked Data cloud and connect them to the DoGi database.
The Linked Data sources are:
* **[DBpedia](http://dbpedia.org)**
* **[VIAF](http://viaf.org)**
* **[BPR](http://bpr.camera.it)**

All the linking process implements also a procedure for maintenance, able to search in the Linked Data cloud only new entries added to the DoGi database.

## Prerequisites
* PHP >= 5.5
* MySQL
* Current version of the DoGi database
* Previous version of the DoGi database

**WARNING** All the scripts are implemented using the following parameters for MySQL: user: _root_ password _no_password_
At the moment you must change them file by file. **TODO** add a single point.

## License
[Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0.html)

## Getting the source
Get the code by forking the GitHub repository and cloning your fork, or directly clone the main repository:

`git clone git@github.com:alod83/dogi.git`

## DBpedia
The software is contained in the folder "dbpedia". In order to extract and filter new links, you should invoke the script `run_dbpedia.sh` from a shell. The script must be executed within the folder with the following parameters:

`./run_dbpedia.sh -o old_database -n new_database`

where `old_database` is the name of the previous version of the DoGi database and `new_database` is the current version of the DoGi database.

## VIAF
TBD

## BPR
TBD