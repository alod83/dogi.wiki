# Welcome to the DoGi-Linking Wiki!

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
To set the MySQL password, change it in the main script file (with extension `.sh`) for each Linked Data source.

## License
[Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0.html)

## Getting the source
Get the code by forking the GitHub repository and cloning your fork, or directly clone the main repository:

`git clone git@github.com:alod83/dogi.git`

In addition, clone the repository `templates` in the same directory of the dogi repository

`git clone git@github.com:alod83/templates.git`

The structure of folders must be the following:

`root directory`

-- `templates`

-- `dogi`

Finally, import in your DoGi database all the tables contained in the folder `table`.

## Run the code
Before running the code, you should set your mysql credential in the file `utilities/input.sh`.
Then, you can run the code through the following command:

`./run_linking.sh -o <old_db_name> -n <new_db_name`