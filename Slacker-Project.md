[specs]: [[Slacker Tests]]
After Slacker is installed, you can create a new project by running:

    slacker_new project_name

A Slacker project has the following structure:

    project_name
               ├ database.yml
               ├+ spec
               ├+ sql
               ├+ data
               ├ lib
               │    └+ helpers
               └ debug
                      ├+ passed_examples
                      └+ failed_examples

* __database.yml__

A [YAML](http://en.wikipedia.org/wiki/Yaml) file which contains the information about a connection to a database:

    driver: tiny_tds # Optional - tiny_tds or odbc; Defaults to odbc.
    server: my_server
    port: 1433 # Optional and valid only for tiny_tds driver; Defaults to 1433.
    database: my_database
    user: my_user
    password: my_password

_Note_: At this point Slacker only supports SQL Server Authentication.  
If you are getting YAML-related errors after you modify database.yml, make sure you've put a space between each property name and value.

* __spec__ - Contains your [[Slacker tests]] (also known as specifications).
* __sql__ - Contains your [SQL templates](Slacker-Tests#sql) invoked by the specifications.  
* __data__ - Contains CSV data files which represent data fixtures (seed data), expected resultsets and test matrices.
* __lib__/__helpers__ - Optionally contains [[helper modules]].
* __debug__ - Contains the [[SQL trace scripts]] generated as a result of a Slacker execution.  

> See [[Slacker Tests]] for more information.