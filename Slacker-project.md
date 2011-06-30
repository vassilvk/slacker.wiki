[specs]: [[Slacker Tests]]
After Slacker is installed, you can create a new project by running:

    slacker_new project_name

This will create a new project populated with some sample test specifications, sql templates and data files.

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

    server: my_server
    database: my_database
    user: my_user
    password: my_password

At this point Slacker only supports SQL Server Authentication.  
If you are getting YAML-related errors after you modify database.yml, make sure you've put a space between each property name and value.

* __spec__ - Contains your [[Slacker tests]] (also known as specifications).
* __sql__ - Contains your SQL templates invoked by the specifications.  
* __data__ - Contains CSV data files which represent data fixtures (seed data), expected resultsets and test matrices.
* __lib__/__helpers__ - Optionally contains [[helper modules]].
* __debug__ - Contains the SQL scripts generated as a result of a Slacker execution.  
`debug/passed_examples` and `debug/failed_examples` contain the SQL script for all passed and failed examples in your specifications. The SQL script of a failed example is your way to debugging issues with your Slacker specifications.  
Every time Slacker is executed, it empties these folders and re-populates them with the new results.

> See [[Slacker Tests]] for more information.