A Slacker project has the following structure:

    project_name
               |- database.yml
               |+ spec
               |+ sql
               |+ data
               |+ lib
               |- debug
                      |+ passed_examples
                      |+ failed_examples

* __database.yml__

A [YAML](http://en.wikipedia.org/wiki/Yaml) file which contains the information about a connection to a database:

    server: my_server
    database: my_database
    user: my_user
    password: my_password

At this point Slacker only supports SQL Server Authentication.  
If you are getting YAML-related errors after you modify database.yml, make sure that you have put a space between each property name and value.

* __spec__

This folder contains your specifications. A specification is a suite of tests (examples).  
When `slacker` is executed without command line parameters, it runs all the specifications in this folder and its sub-folders.

* __sql__

The __sql__ folder contains the SQL templates invoked by the specifications.  
An SQL template is a snippet of Transact-SQL code which performs DML operations and/or performs queries against the target database. A SQL template can optionally accept parameters. 

* __data__

The __data__ folder contains CSV files which are used for the purposes of storing data fixtures (seed data), expected resultsets and test matrices. These files are available to the specifications through a list of Slacker DSL operations.